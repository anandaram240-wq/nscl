# Module 2 Verified PYQ Numericals (23CS702)

All permutations, combinatorics, and bit-level calculations below were independently verified in Python.

---

## 1. Keyed & Double Columnar Transposition Ciphers *(Moved to Module 2 in 23CS702)*

### Formula & Inversion Rule
- **Keyed Block Transposition:** Strip spaces, pad trailing `'z'` to multiple of $m$ (key length), reorder positions inside each $m$-letter block according to $K = [k_1, k_2, \dots, k_m]$.
- **Double (Combined Columnar) Transposition (`Forouzan §3.3 Fig. 3.21`):**
  1. Write plaintext row-by-row into an $r \times m$ grid.
  2. Permute columns using key $K$.
  3. **Read the table column-by-column** (top-to-bottom, left-to-right).
- **Inverse Key:** For $K = [3, 1, 4, 5, 2]$ (pos 1 gets col 3, pos 2 gets col 1...), swap index & value and sort → **$K^{-1} = [2, 5, 1, 3, 4]$**.

### PYQ 1.1 — Jan/Feb 2020 Q2(c) (8M) & Feb/Mar 2023 Q2(c) (8M): `"enemy attacks tonight"`, Key `[3 1 4 5 2]`
- Clean = 19 letters (`enemyattackstonight`) + 1 pad `'z'` = 20 chars (`4 × 5`):
  - Block 1 `enemy` → pos `(3,1,4,5,2)` = **`EEMYN`**
  - Block 2 `attac` → **`TAACT`**
  - Block 3 `kston` → **`TKONS`**
  - Block 4 `ightz` → **`HITZG`**
- **Keyed Block Answer:** `EEMYN TAACT TKONS HITZG` $\checkmark$.
- **Double Transposition (Read Columns Top-to-Bottom):**
  Col 1 `ETTH` | Col 2 `EAKI` | Col 3 `MAOT` | Col 4 `YCNZ` | Col 5 `NTSG` → **`ETTHEAKIMAOTYCNZNTSG`** $\checkmark$.
- **Decryption Check:** Write 20 chars column-by-column into $4\times 5$ grid (`EEMYN / TAACT / TKONS / HITZG`), apply $K^{-1} = [2, 5, 1, 3, 4]$ per row → `enemy attack stoni ghtz` → `enemy attacks tonight` $\checkmark$.

### PYQ 1.2 — Dec 2023 Q2(b) (6M): Keyed Transposition `"meet me at night"`, Key `[3 1 4 5 2]`
- Clean = 13 letters + 2 `'z'` = 15 chars (`meetm | eatni | ghtzz`):
  - `meetm` → **`EMTME`**, `eatni` → **`TENIA`**, `ghtzz` → **`TGZZH`**.
- **Answer:** **`EMTMETENIATGZZH`** $\checkmark$.

### PYQ 1.3 — Dec 2023 Q2(c) (8M): Double Transposition `"attack at prataha kala"`, Key `[3 1 4 5 2]`
- Clean = 19 letters (`attackatpratahakala`) + 1 `'z'` = 20 chars (`attac | katpr | ataha | kalaz`):
- Apply `[3 1 4 5 2]` to each row:
  - `attac` → `TAACT`
  - `katpr` → `TKPRA`
  - `ataha` → `AAHAT`
  - `kalaz` → `LKAZA`
- **Read Columns Top-to-Bottom:** `TTAL | AKAK | APHA | CRAZ | TATA` → **`TTALAKAKAPHACRAZTATA`** $\checkmark$.
- **Decryption:** Fill 5 columns (`TTAL`, `AKAK`, `APHA`, `CRAZ`, `TATA`) into 4 rows, apply $K^{-1} = [2, 5, 1, 3, 4]$ → recovers `attac | katpr | ataha | kalaz` (`attack at prataha kala`) $\checkmark$.

### PYQ 1.4 — Feb/Mar 2023 Q2(b) (6M): `"engineering college"`, Key `[4 3 1 5 2]`
- Clean = 18 letters + 2 `'z'` = 20 chars (`engin | eerin | gcoll | egezz`):
- Key `[4 3 1 5 2]`:
  - `engin` → `IGENN`
  - `eerin` → `IRENE`
  - `gcoll` → `LOGLC`
  - `egezz` → `ZEEZG`
- **Keyed Transposition Answer:** **`IGENN IRENE LOGLC ZEEZG`** $\checkmark$ *(Double col-readout if asked: `IILZGROEEEGENNLZNECG`)*.

---

## 2. 3-Bit Block Substitution (`Jan 2021 Q3a` 6M · `Dec 2023 Q3a` 8M)
- **Model (`Forouzan Fig. 5.3`):** `3-bit Plaintext` → **`3×8` Decoder** (8-bit one-hot string with a single `1`) → **`8×8` Permutation Box** (`8! = 40,320` tables; key = $\lceil \log_2 40320 \rceil = \mathbf{16\text{ bits}}$) → **`8×3` Encoder** → `3-bit Ciphertext`.
- **Examples (Plaintext integer $0..7$ → Decoded 8-bit 1-hot):**
  - `0 (000)` → `00000001` (bit 1 = 1)
  - `5 (101)` → `00100000` (bit 6 = 1)
  - `7 (111)` → `10000000` (bit 8 = 1)

---

## 3. D-Box Tables (`Feb/Mar 2023 Q3b` 6M · `Jan 2020 Q3c` 8M · `Dec 2023 Q3b` 6M)
- **All 6 Straight `3×3` D-Box Mappings ($3! = 6$):**
  `[1 2 3]`, `[1 3 2]`, `[2 1 3]`, `[2 3 1]`, `[3 1 2]`, `[3 2 1]`.
- **`64`-Bit Straight Permutation Example (`Feb/Mar 2023 Q3b`):**
  Every input bit $1..64$ maps uniquely 1-to-1 to output $1..64$ (no repetitions, no drops — invertible; e.g., DES IP table `[58, 50, 42, ..., 7]`).
- **`8×8` Middle-to-Ends Straight P-Box (`NSC-Module-2`):** `[4, 1, 2, 3, 6, 7, 8, 5]`.
- **Compression `32 → 24` Table Blocking Bits `(7, 8, 9, 15, 16, 23, 24, 25)` (`Jan 2020 Q3c`, `Dec 2023 Q3b`):**
  List remaining 24 valid pin indices in order:
  $$\mathbf{[1, 2, 3, 4, 5, 6, \; 10, 11, 12, 13, 14, \; 17, 18, 19, 20, 21, 22, \; 26, 27, 28, 29, 30, 31, 32]}$$

---

## 4. Trial-and-Error Combinatorics (`Jan/Feb 2020 Q3a` 6M · `Feb/Mar 2023 Q3a` 6M)
- **Given:** $n = 64$ bits, ciphertext contains exactly $10$ ones (`1`s) and $54$ zeros (`0`s).
  1. **If Substitution Cipher:** Output bits depend arbitrarily on inputs; attacker must test all $64$-bit plaintexts:
     $$2^{64} = \mathbf{18,446,744,073,709,551,616} \approx \mathbf{1.84 \times 10^{19}}$$
  2. **If Transposition Cipher:** Bit positions move, but exact count of `1`s (`10`) and `0`s (`54`) stays unchanged:
     $$\binom{64}{10} = \frac{64!}{10! \, 54!} = \mathbf{151,473,214,816} \approx \mathbf{1.51 \times 10^{11}}$$

---

## 5. Padding Numerical (`Feb/Mar 2022 M2 Q3a` 6M)
- **Given:** $100$ characters of $8$-bit ASCII, block size $n = 64$ bits.
- **Calculation:**
  - Message size = $100 \times 8 = \mathbf{800\text{ bits}}$
  - $800 \div 64 = 12$ full blocks ($768$ bits) with remainder $800 \bmod 64 = \mathbf{32\text{ bits}}$
  - Padding bits needed = $(64 - 32) \bmod 64 = \mathbf{32\text{ bits}}$ (making $13$ full $64$-bit blocks) $\checkmark$.

---

## 6. DES `IP / FP` Permutations (`Dec 2023 Q4a` 8M · Notes `64-bit` Example)

### PYQ 6.1 — Dec 2023/Jan 2024 M2 Q4(a) (8M): **16-bit** `IP` & `FP`
- **Given `IP` Table (row-by-row, 1-indexed):** `[14, 10, 6, 2,  16, 12, 8, 4,  13, 9, 5, 1,  15, 11, 7, 3]`
- **Given Input (bits $1..16$):** `1 1 0 0  1 1 0 1  1 0 1 0  0 1 1 0`
  - Positions: `b1=1, b2=1, b3=0, b4=0, b5=1, b6=1, b7=0, b8=1, b9=1, b10=0, b11=1, b12=0, b13=0, b14=1, b15=1, b16=0`.
- **Step 1 — Apply `IP` (read bit at each table index):**
  - Row 1 (`14,10,6,2`): `b14=1, b10=0, b6=1, b2=1` → **`1011`**
  - Row 2 (`16,12,8,4`): `b16=0, b12=0, b8=1, b4=0` → **`0010`**
  - Row 3 (`13,9,5,1`): `b13=0, b9=1, b5=1, b1=1` → **`0111`**
  - Row 4 (`15,11,7,3`): `b15=1, b11=1, b7=0, b3=0` → **`1100`**
  - **IP Output:** **`1011 0010 0111 1100`** $\checkmark$.
- **Step 2 — Construct Inverse Table `FP = IP⁻¹`:**
  - Since `IP[k] = p` puts input bit `p` into output position `k`, set `FP[p] = k`:
    `FP = [12, 4, 16, 8,  11, 3, 15, 7,  10, 2, 14, 6,  9, 1, 13, 5]`
- **Step 3 — Apply `FP` to `1011 0010 0111 1100`:**
  - Pos `12,4,16,8` → `1 1 0 0` | Pos `11,3,15,7` → `1 1 0 1` | Pos `10,2,14,6` → `1 0 1 0` | Pos `9,1,13,5` → `0 1 1 0`
  - **FP Output:** **`1100 1101 1010 0110`** (Restores original input 100% $\checkmark$).

### Reference 6.2 — Standard 64-bit `IP` / `FP` (`DES.ppt`) & S-Box `S1(100011)` (`Dec 2019 Q4b`)
- **64-bit IP:** `0x123456ABCD132536` → `IP` → **`0x14A7D67818CA18AD`** → `FP` → **`0x123456ABCD132536`** $\checkmark$.
- **S-Box Rule (`S1(100011)`):** Outer bits $b_1 b_6 = 11_2 = \mathbf{3}$ (Row 3), middle 4 bits $b_2 b_3 b_4 b_5 = 0001_2 = \mathbf{1}$ (Col 1) → `S1[3][1]` = **`12`** = **`1100`₂** $\checkmark$.
