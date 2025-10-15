# PoCX Technical Details: Nonce Construction and Security

**Version**: 1.0.1
**Last Updated**: 2025-10-14

**Wiki Navigation**: [[Plotter Guide]] | [[Miner Guide]] | [[Plot Format]] | **Technical Details** *(you are here)*

---

## Table of Contents

- [Nonce Construction](#nonce-construction)
- [POC1 Flaw and POC2 Fix](#poc1-flaw-and-poc2-fix)
- [Helix Vulnerability](#helix-vulnerability)
- [References](#references)

---

## Nonce Construction

A nonce is a 256 KiB data structure containing 4,096 scoops × 64 bytes. Generated using Shabal-256 hash chaining.

### Core Constants

```
HASH_SIZE  = 32 bytes      (Shabal-256 output)
SCOOP_SIZE = 64 bytes      (2 hashes)
NUM_SCOOPS = 4,096         (2^12 scoops per nonce)
NONCE_SIZE = 262,144 bytes (256 KiB)
HASH_CAP   = 4,096 bytes   (dependency window)
```

### Input Parameters

1. **Address** (`[u8; 20]`): Account identifier
2. **Seed** (`[u8; 32]`): Random seed (PoCX enhancement)
3. **Nonce Number** (`u64`): Unique identifier (0 to 2^64-1)
4. **Compression** (`u32`): Proof-of-work scaling (X1, X2, X4, etc.)

### Generation Algorithm

**Phase 1: Forward Hash Chain** (8,192 hashes)

```rust
// Round 1: Create hash 0
buffer[262112..262144] = Shabal256([], None, [seed || payload || nonce_num])

// Rounds 2-128: First phase
for pos in (131104..262144).step_by(32) {
    hash = Shabal256(buffer[pos..262144], ...)
    buffer[pos-32..pos] = hash  // Hash depends on all data after it
}

// Rounds 128-8191: Main chain
for pos in (32..=131072).step_by(32) {
    hash = Shabal256(buffer[pos..pos+4096], ...)  // 4KB dependency window
    buffer[pos-32..pos] = hash
}
```

**Key properties**:
- Each hash depends on previous hashes (forward dependency)
- Hash[N] requires computing Hash[0] through Hash[N-1] first
- Creates computational imbalance: Hash[0] is cheap, Hash[4095] is expensive

**Phase 2: Final XOR** (verification)

```rust
final = Shabal256(buffer[0..262144], ...)  // Hash entire nonce
for i in 0..262144 {
    buffer[i] ^= final[i % 32]  // XOR ensures all computations performed
}
```

**Purpose**: Cryptographic commitment that prevents skipping hash chain computation.

**Phase 3: POC2 Shuffle** (balances PoW distribution)

```rust
for i in 0..8192 {
    scoop_index = if (i & 1) == 0 { 4095 - (i >> 1) } else { i >> 1 }
    // Reorganize into mirror pairs: Scoop[n] = [Hash_n, Hash_4095-n]
}
```

**Result**: Mirror-paired scoops with balanced computation:
```
Scoop 0:    [Hash_0    || Hash_4095]  ← Cheap + Expensive = Balanced
Scoop 1:    [Hash_1    || Hash_4094]
...
Scoop 4095: [Hash_4095 || Hash_0]     ← Expensive + Cheap = Balanced
```

**Phase 4: PoCX Helix Transformation** (prevents Helix vulnerability)

After POC2 shuffle, PoCX applies helix transformation during plotting:
```rust
// Cross-warp XOR: M (warp 0) with N (warp 1)
// For each scoop position (x,y):
transformed[x][y] = M[x][y] ⊕ N[y][x]
```

Where M and N are consecutive 4,096-nonce warps. Stored on disk in transformed form permanently.

**Code references**:
- Hash chain: `pocx_hashlib/src/noncegen_32.rs:85-143`
- POC2 shuffle: `pocx_hashlib/src/noncegen_common.rs:32-71`
- Helix transformation: `pocx_plotter/src/compressor.rs:216-255`

---

## POC1 Flaw and POC2 Fix

### The POC1 Computational Imbalance

**Problem**: Sequential hash chain creates unequal computation costs:

```
Hash[0] → Hash[1] → Hash[2] → ... → Hash[4095]
  ↓          ↓          ↓              ↓
Cheap    Cheap      Medium        Expensive
(1 hash) (2 hashes) (500 hashes) (4096 hashes)
```

- **Hash[0]**: Minimal dependencies, fast to compute
- **Hash[4095]**: Requires entire chain, slow to compute
- **Asymmetry**: Computing Hash[0] ≈ O(1), Hash[4095] ≈ O(n)

**Attack vector**: Miners could selectively compute cheap hashes and skip expensive ones to gain an advantage.

### The POC2 Solution: Scoop Pairing

**Fix**: Pair each cheap hash with an expensive hash:

```
Scoop[n] = [Hash_n, Hash_4095-n]
```

**Examples**:
- Scoop 0: Hash[0] (cheap) + Hash[4095] (expensive) = **balanced**
- Scoop 2047: Hash[2047] (medium) + Hash[2048] (medium) = **balanced**
- Scoop 4095: Hash[4095] (expensive) + Hash[0] (cheap) = **balanced**

**Result**: All 4,096 scoops require approximately equal computation time.

**Why it works**: During mining, the required scoop is unpredictable:
```rust
scoop = hash(generation_signature || block_height) % 4096  // Random 0-4095
```

Since miners don't know which scoop will be needed until the block arrives, they must compute all scoops. POC2 pairing ensures they're all equally expensive.

**Code reference**: `pocx_hashlib/src/noncegen_common.rs:42`

---

## Helix Vulnerability

### The Core Asymmetry

**Key insight**:
- ✅ **Row generation** (1 nonce) = **cheap** (8,192 hashes, ~1-2ms)
- ❌ **Column generation** (1 scoop across 4,096 nonces) = **expensive** (4,096 nonces, ~4-8 seconds)

**The problem**: Mining requires columns (one scoop from many nonces), but generating columns is 4,096× more expensive than generating rows.

### The Helix Attack (POC2 vulnerability)

**Step 1**: Organize 8,192 nonces as two 4,096×4,096 matrices

```
M (nonces 0-4095):       N (nonces 4096-8191):
        Scoop 0  ...           Scoop 0  ...
Nonce 0:  [S0]   ...    Nonce 4096: [S0]  ...
Nonce 1:  [S0]   ...    Nonce 4097: [S0]  ...
...                     ...
Nonce 4095:[S0]  ...    Nonce 8191: [S0]  ...
```

**Step 2**: Compress using cross-warp XOR

```rust
T[x][y] = M[x][y] ⊕ N[y][x]  // XOR across warp boundaries
```

Where:
- `M[x][y]` = scoop y from nonce x in first warp (0-4095)
- `N[y][x]` = scoop x from nonce y in second warp (4096-8191)

**Property**: T is a full 4,096×4,096 matrix (NOT symmetric), but we only store T instead of both M and N = **50% storage**

**Step 3**: Recovery during mining

When mining requires scoop S from nonces 0-4095 (need column S from M):

```rust
// 1. Generate row S from N (nonce 4096+S) - CHEAP: 1 nonce
N[S][0..4095] = generate_nonce(4096 + S)  // 8,192 hashes

// 2. Recover entire column S from M via XOR
for x in 0..4095 {
    M[x][S] = T[x][S] ⊕ N[S][x]
}
```

**The exploit**:
- Generate 1 nonce from N (row) to recover 4,096 scoops from M (column)
- Cost: 1 nonce generation instead of 4,096 = **4,096× reduction**
- Storage: 50% (one matrix instead of two)

**Code reference**: `pocx_plotter/src/compressor.rs:216-255`

```rust
pub fn helix_compress(...) {
    let offset = y * DIM * HASH_SIZE + (x + w * DIM * 2) * HASH_SIZE;
    let mirror_offset = x * DIM * HASH_SIZE + (w * DIM * 2 + DIM + y) * HASH_SIZE;

    // Cross-warp XOR: M[x][y] ⊕ N[y][x]
    target[target_offset] = source[offset] ^ source[mirror_offset];
}
```

### PoCX Defense: Pre-Applied Helix Transformation

**Critical distinction**: POC2 shuffle does NOT fix the Helix vulnerability. POC2 is still vulnerable to the 50% storage attack. PoCX introduces a new defense.

**PoCX's solution**: Store data **already in helix-transformed form** during plotting.

```rust
// During plotting: Apply helix transformation (pocx_plotter/src/compressor.rs:216-255)
pub fn helix_compress(...) {
    let offset = y * DIM * HASH_SIZE + (x + w * DIM * 2) * HASH_SIZE;
    let mirror_offset = x * DIM * HASH_SIZE + (w * DIM * 2 + DIM + y) * HASH_SIZE;

    // Store as T[x][y] = M[x][y] ⊕ N[y][x]
    target[target_offset] = source[offset] ^ source[mirror_offset];
}
```

**What this does**: Instead of storing raw M and N matrices, PoCX plot files store only the transformed matrix T = M ⊕ N on disk permanently.

**Why this prevents the attack**:

Original Helix attack on POC2:
1. Attacker stores: `T[x][y] = M[x][y] ⊕ N[y][x]` (50% storage)
2. During mining: Generate row from N to recover column from M

PoCX defense:
- **Plot files contain only T, never raw M or N**
- To recover M[x][S]: Need `T[x][S] ⊕ N[S][x]` (requires generating N)
- To recover N[y][x]: Need `T[x][y] ⊕ M[x][y]` (requires generating M)
- **Cannot compress what's already compressed**: The helix transformation is baked into the file format

**The transformation operates on 2-warp blocks** (8,192 nonces):
- Warp 0 (nonces 0-4095) XORed with warp 1 (nonces 4096-8191)
- XOR pairs span across warp boundaries: `M[x][y] ⊕ N[y][x]`
- Result is a single transformed warp stored on disk
- Attacker would need full storage and computation to extract usable data

**Result**: Recursive helix compression is possible (achieving further 50% storage reduction), but cannot be decompressed fast enough for practical mining. Recovering a single PoCX nonce (2 base nonces XOR'ed) requires generating another base nonce on-the-fly, eliminating the time-memory tradeoff that made the original attack viable (2:1 ratio vs. 4,096:1).

---

## Summary

### Nonce Construction
- **Forward hash chain**: 8,192 Shabal-256 hashes with dependencies
- **Final XOR**: Ensures all computations performed
- **POC2 shuffle**: Reorganizes into balanced scoop pairs

### POC1 → POC2 Evolution
- **POC1 flaw**: Hash[0] cheap, Hash[4095] expensive (O(1) vs O(n))
- **POC2 fix**: Pair Hash[n] with Hash[4095-n] for balanced computation
- **Result**: All 4,096 scoops equally expensive to generate

### Helix Vulnerability
- **Attack**: Exploit row/column cost asymmetry via cross-warp XOR (M ⊕ N)
- **Savings**: 50% storage + 4,096× computation reduction (on POC2)
- **Defense**: PoCX stores data already as T = M ⊕ N in plot file format
- **Result**: Cannot exploit what's already baked into storage format

---

## References

### External
- **[Burstcoin Mining](https://www.burstcoin.community/burstcoin-mining/)** - POC2 nonce construction
- **[Shabal-256 Spec](https://www.cs.rit.edu/~ark/20090927/Round2Candidates/Shabal.pdf)** - Hash function specification

### Internal Code
- **Nonce generation**: `pocx_hashlib/src/noncegen_32.rs:85-143`
- **POC2 shuffle**: `pocx_hashlib/src/noncegen_common.rs:32-71`
- **Helix compression**: `pocx_plotter/src/compressor.rs:216-255`

### Related Documentation
- **[[Plot Format]]** - Format specification and SIMD layout
- **[[Plotter Guide]]** - Plot file creation
- **[[Miner Guide]]** - Mining operations

---

**Document Version**: 1.0.1
**Last Updated**: 2025-10-14
**Maintained by**: Proof of Capacity Consortium
