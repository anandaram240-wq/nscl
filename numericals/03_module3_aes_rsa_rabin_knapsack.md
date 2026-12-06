# Module 3 Verified PYQ Numericals (23CS702)

Every intermediate byte, modular power, inverse, and CRT root below was verified independently in Python.

---

## 1. AES Transformations & Key Expansion (`Sep 2022` · `Feb 2023` · `Dec 2023`)

### 1.1 Block-to-State & State-to-Block (`Feb/Mar 2023 Q5a` 8M)
- **Rule:** Fill the $4\times 4$ State Matrix **column-by-column** (top-to-bottom, left-to-right).
- **Example (`"AES uses a matrix"` → pad 2 `'Z'`s → `"AESUSESAMATRIXZZ"`):**
  $$\text{Col 0: } [A,E,S,U]^T \quad \text{Col 1: } [S,E,S,A]^T \quad \text{Col 2: } [M,A,T,R]^T \quad \text{Col 3: } [I,X,Z,Z]^T$$
  $$S = \begin{pmatrix} A&S&M&I \\ E&E&A&X \\ S&S&T&Z \\ U&A&R&Z \end{pmatrix}$$
- **State-to-Block:** Read columns in order (`AESU` + `SESA` + `MATR` + `IXZZ`).

### 1.2 SubBytes (`Sep/Oct 2022 Q5c` 5M)
- **Rule:** Split hex byte `XY` → Row `X` (`0..F`), Col `Y` (`0..F`) in AES $16\times 16$ S-Box (computes $a^{-1}$ in $\mathrm{GF}(2^8)$ mod $x^8+x^4+x^3+x+1$, then affine transform).
- **Verified Examples:**
  - `0x53` → Row `5`, Col `3` → **`0xED`** $\checkmark$
  - `0xEA` → Row `E`, Col `A` → **`0x87`** $\checkmark$
  - `0x04` → Row `0`, Col `4` → **`0xF2`** $\checkmark$

### 1.3 MixColumns (`Dec 2023 Q5b` 6M · Fixed GF(2⁸) Calculation)
- **Rule:** Multiply each 4-byte State column by $C = \begin{pmatrix} 02&03&01&01 \\ 01&02&03&01 \\ 01&01&02&03 \\ 03&01&01&02 \end{pmatrix}$ over $\mathrm{GF}(2^8)$:
  - $02 \cdot x = (x \ll 1)$; if MSB was $1$, XOR with `0x1B` ($x^8+x^4+x^3+x+1$).
  - $03 \cdot x = (02 \cdot x) \oplus x$.
- **Verified Column Example (`[DB, 13, 53, 45]ᵀ`):**
  1. $02 \cdot \mathrm{DB}$ (`11011011`, MSB=1): `(10110110) ⊕ 00011011` = `10101101` = **`AD`** *(NOT `AC`!)*.
  2. $03 \cdot 13$ (`00010011`): $(02 \cdot 13) \oplus 13 = 26 \oplus 13 =$ **`35`** *(NOT `25`!)*.
  3. First output byte: $\mathrm{AD} \oplus 35 \oplus 53 \oplus 45 = \mathbf{8E}$ $\checkmark$.
  4. Full verified output column: **`[8E, 4D, A1, BC]ᵀ`** $\checkmark$.
- **Classroom Slide Example (`[87, 6E, 46, A6]ᵀ` from `Module 3 AES.pdf` p. 30–35):**
  1. $02 \cdot 87$ (`10000111`, MSB=1): `00001110 ⊕ 00011011` = `00010101` = **`15`**.
  2. $03 \cdot 6\mathrm{E}$ (`01101110`, MSB=0): `(11011100 = DC) ⊕ 6E` = **`B2`**.
  3. First output byte: $15 \oplus \mathrm{B2} \oplus 46 \oplus \mathrm{A6} = \mathbf{47}$ $\checkmark$.
  4. Full output column: **`[47, 37, 94, ED]ᵀ`** (Full State `[[87,F2,4D,97],[6E,4C,90,EC],[46,E7,4A,C3],[A6,8C,D8,95]]` → **`[[47,40,A3,4C],[37,D4,70,9F],[94,E4,3A,42],[ED,A5,A6,BC]]`**) $\checkmark$.

### 1.4 AES-128 Key Expansion (`Forouzan Ex. 7.6`, Backup)
- Produces **44 words** $w[0..43]$ (`11` round keys $K_0..K_{10}$):
  - If $i \bmod 4 \neq 0$: $w[i] = w[i-1] \oplus w[i-4]$
  - If $i \bmod 4 = 0$: $t = \mathrm{SubWord}(\mathrm{RotWord}(w[i-1])) \oplus \mathrm{Rcon}[i/4]$, then $w[i] = t \oplus w[i-4]$
  - `Rcon[1..10] = [01, 02, 04, 08, 10, 20, 40, 80, 1B, 36]000000`.
- **Example ($K_0 = \text{2475A2B3 34755688 31E21200 13AA5487}$):**
  - $\mathrm{RotWord}(13\text{AA}5487) = \text{AA}548713 \xrightarrow{\text{SubWord}} \text{AC}20177\text{D} \oplus 01000000 = \mathbf{\text{AD}20177\text{D}}$
  - $w_4 = \text{AD}20177\text{D} \oplus 2475\text{A2B3} = \mathbf{8955\text{B5CE}}$, $w_5 = \mathbf{\text{BD20E346}}$, $w_6 = \mathbf{8\text{CC2F146}}$, $w_7 = \mathbf{9\text{F68A5C1}}$ $\checkmark$.

---

## 2. RSA Cryptosystem (Appeared in 9/9 Papers — TOP NUMERICAL PRIORITY)
**Formulas:** $n = p \times q$, $\;\phi(n) = (p-1)(q-1)$, $\;\gcd(e,\phi(n))=1$, $\;d = e^{-1} \bmod \phi(n)$, $\;C = M^e \bmod n$, $\;M = C^d \bmod n$.

### PYQ 2.1 — Feb/Mar 2025 M3 Q6(a) (10M): `p = 7, q = 11, M = 5`
- $n = 7 \times 11 = \mathbf{77}$, $\;\phi(n) = 6 \times 10 = \mathbf{60}$.
- Choose smallest valid $e > 1$ coprime to $60$: **$e = 7$** ($\gcd(7, 60) = 1$).
- Find $d = 7^{-1} \bmod 60$: $7 \times 43 = 301 = 5(60) + 1 \Rightarrow \mathbf{d = 43}$.
  - Public Key $= \{7, 77\}$, Private Key $= \{43, 77\}$.
- **Encrypt:** $C = 5^7 \bmod 77 = 78125 \bmod 77$ ($78125 = 1014 \times 77 + 47$) $= \mathbf{47}$ $\checkmark$ *(NOT `10`!)*.
- **Decrypt:** $M = 47^{43} \bmod 77$:
  - $47^1 \equiv 47$, $47^2 = 2209 \equiv 53$, $47^4 \equiv 2809 \equiv 37$, $47^8 \equiv 1369 \equiv 60 \equiv -17$, $47^{16} \equiv 289 \equiv 58$, $47^{32} \equiv 3364 \equiv 53$.
  - $47^{43} = 47^{32} \cdot 47^8 \cdot 47^2 \cdot 47^1 \equiv 53 \cdot 60 \cdot 53 \cdot 47 \bmod 77 = \mathbf{5}$ $\checkmark$.
- *(Note: Textbook `AS_.ppt` Ex 10.5 chooses **`e = 13 → d = 37, C = 5¹³ mod 77 = 26, 26³⁷ mod 77 = 5`** — also 100% valid.)*

### PYQ 2.2 — Sep/Oct 2022 M3 Q6(a) (10M) & Jan 2021 Q5(a) (8M): `p = 17, q = 11, e = 7, M = 88`
- $n = 17 \times 11 = \mathbf{187}$, $\;\phi(n) = 16 \times 10 = \mathbf{160}$.
- $d = 7^{-1} \bmod 160 = \mathbf{23}$ ($7 \times 23 = 161 \equiv 1 \bmod 160$).
- **Encrypt (Square & Multiply):**
  - $88^1 \equiv 88$, $88^2 = 7744 \equiv 77$, $88^4 \equiv 77^2 = 5929 \equiv 132 \pmod{187}$
  - $C = 88^7 = 88^4 \cdot 88^2 \cdot 88^1 \equiv 132 \times 77 \times 88 \bmod 187 = \mathbf{11}$ $\checkmark$.
- **Decrypt:** $11^2=121$, $11^4 \equiv 55$, $11^8 \equiv 33$, $11^{16} \equiv 154$ → $M = 11^{23} = 11^{16}\cdot 11^4\cdot 11^2\cdot 11 \equiv 154\cdot 55\cdot 121\cdot 11 \bmod 187 = \mathbf{88}$ $\checkmark$.

### PYQ 2.3 — Dec 2019 Q5(b) (8M): `P = 11, Q = 3, M = 5`
- $n = 33$, $\;\phi(n) = 20$; choose $e = 3 \Rightarrow d = 7$ ($3 \times 7 = 21 \equiv 1 \bmod 20$).
- $C = 5^3 \bmod 33 = 125 \bmod 33 = \mathbf{26}$; $\quad M = 26^7 \bmod 33 = \mathbf{5}$ $\checkmark$.

### PYQ 2.4 — Dec 2018 Q5(b) (8M): `P = 5, q = 11, M = 18`
- $n = 55$, $\;\phi(n) = 40$; choose $e = 3$ ($\gcd(3, 40) = 1$) $\Rightarrow d = 27$ ($3 \times 27 = 81 \equiv 1 \bmod 40$).
- $C = 18^3 \bmod 55 = 5832 \bmod 55 = \mathbf{2}$; $\quad M = 2^{27} \bmod 55 = \mathbf{18}$ $\checkmark$.

### PYQ 2.5 — Feb/Mar 2023 M3 Q5(c) (6M): `P = 3, Q = 11, m = 2`
- $n = 33$, $\;\phi(n) = 20$; choose $e = 3 \Rightarrow d = 7$; $PU = \{3, 33\}, PR = \{7, 33\}$.
- $C = 2^3 \bmod 33 = \mathbf{8}$; $\quad M = 8^7 \bmod 33 = \mathbf{2}$ $\checkmark$. *(Alt: `e = 7, d = 3 → C = 29` is also valid.)*

### Notes GATE CS 2017 Erratum Fix (`Module 3 AES.pdf` p. 79–84): `p = 13, q = 17, e = 35`
- $n = 221, \;\phi(n) = 192 \Rightarrow 35 \times d \equiv 1 \pmod{192} \Rightarrow \mathbf{d = 11}$.
- **Keys:** $PU = \{35, \mathbf{221}\}$, $PR = \{11, \mathbf{221}\}$ *(Slide p. 84 erroneously prints `192` instead of modulus `n = 221` — NEVER copy `192` in the key tuple!)*.

---

## 3. Knapsack Cryptosystem (`Feb 23` · `Dec 23` · `Feb 25` — 3/3 Latest Papers!)

### PYQ 3.1 — Dec 2023 Q5(c) (8M) & Feb/Mar 2025 Q5(b) (10M): `inv_knapsackSum`
- **Given:** $a = (17, 25, 46, 94, 201, 400)$, sum $s = 272$.
- **Scan Right-to-Left ($i = 6$ down to $1$):** If $\text{rem} \ge a[i]$, set $x_i = 1$ and $\text{rem} \leftarrow \text{rem} - a[i]$, else $x_i = 0$.
  - $i=6$: $272 < 400 \Rightarrow x_6 = 0$, rem $= 272$
  - $i=5$: $272 \ge 201 \Rightarrow \mathbf{x_5 = 1}$, rem $= 272 - 201 = 71$
  - $i=4$: $71 < 94 \Rightarrow x_4 = 0$, rem $= 71$
  - $i=3$: $71 \ge 46 \Rightarrow \mathbf{x_3 = 1}$, rem $= 71 - 46 = 25$
  - $i=2$: $25 \ge 25 \Rightarrow \mathbf{x_2 = 1}$, rem $= 25 - 25 = 0$
  - $i=1$: $0 < 17 \Rightarrow x_1 = 0$, rem $= 0$
- **Final Tuple:** **$x = (0, 1, 1, 0, 1, 0)$** | **Check:** $25 + 46 + 201 = 272 \checkmark$.

### PYQ 3.2 — Feb/Mar 2023 M3 Q5(b) (6M): Key Gen & Encryption
- **Given:** Private superincreasing $b = \{1, 2, 4, 10, 20, 40\}$, $m = 110$, $n = 31$, Plaintext $= 100100\,111100\,101110$.
- *(Note: `19da7f0b.pdf` p. 100 calls this "RSA Knapsack"; its true name is **Merkle-Hellman Knapsack**.)*
- **Step 1 — Public Key $a_i = (b_i \times 31) \bmod 110$:**
  - $1\times 31 = \mathbf{31}$, $2\times 31 = \mathbf{62}$, $4\times 31 = 124 \equiv \mathbf{14}$, $10\times 31 = 310 \equiv \mathbf{90}$, $20\times 31 = 620 \equiv \mathbf{70}$, $40\times 31 = 1240 \equiv \mathbf{30}$.
  - **Public Key:** **$a = \{31, 62, 14, 90, 70, 30\}$**.
- **Step 2 — Encrypt Three 6-Bit Blocks:**
  - `100100`: $31 + 90 = \mathbf{121}$
  - `111100`: $31 + 62 + 14 + 90 = \mathbf{197}$
  - `101110`: $31 + 14 + 90 + 70 = \mathbf{205}$
- **Ciphertext:** **`(121, 197, 205)`** $\checkmark$.
- **Decrypt Verification:** $31^{-1} \bmod 110 = \mathbf{71}$; $121\cdot 71 \bmod 110 = 11 = 1+10 \rightarrow 100100 \checkmark$, $197\cdot 71 \bmod 110 = 17 \rightarrow 111100 \checkmark$, $205\cdot 71 \bmod 110 = 35 \rightarrow 101110 \checkmark$.

---

## 4. Rabin Cryptosystem Worked Example (`AS_.ppt` Ex. 10.9 & CRT)
- **Setup:** Pick primes $p, q \equiv 3 \pmod 4$: $p = 23$, $q = 7$. $n = 23 \times 7 = \mathbf{161}$. Public Key $= 161$, Private Key $= (23, 7)$.
- **Encrypt ($P = 24$):** $C = 24^2 \bmod 161 = 576 \bmod 161 = \mathbf{93}$.
- **Decrypt ($C = 93$):**
  - $a_1 = 93^{(23+1)/4} \bmod 23 = 93^6 \bmod 23 \equiv 1^6 = \mathbf{1}$; $\;a_2 = -1 \bmod 23 = \mathbf{22}$
  - $b_1 = 93^{(7+1)/4} \bmod 7 = 93^2 \bmod 7 \equiv 2^2 = \mathbf{4}$; $\;b_2 = -4 \bmod 7 = \mathbf{3}$
  - **CRT Setup:**
    - $q^{-1} \bmod p = 7^{-1} \bmod 23 = \mathbf{10}$ (since $7 \times 10 = 70 = 3(23)+1 \equiv 1 \pmod{23}$)
    - $p^{-1} \bmod q = 23^{-1} \bmod 7 = \mathbf{4}$ (since $23 \equiv 2 \pmod 7$ and $2 \times 4 = 8 \equiv 1 \pmod 7$; note `module3.js` mistakenly wrote `5`)
    - $x = (a \cdot 7 \cdot 10 + b \cdot 23 \cdot 4) \bmod 161 = (70a + 92b) \bmod 161$:
      - $(1, 4) \Rightarrow 70 + 368 = 438 \bmod 161 = \mathbf{116}$ ($116^2 \bmod 161 = 93 \checkmark$)
      - $(1, 3) \Rightarrow 70 + 276 = 346 \bmod 161 = \mathbf{24}$ ($\mathbf{P = 24} \checkmark$)
      - $(22, 4) \Rightarrow 1540 + 368 = 1908 \bmod 161 = \mathbf{137}$ ($137^2 \bmod 161 = 93 \checkmark$)
      - $(22, 3) \Rightarrow 1540 + 276 = 1816 \bmod 161 = \mathbf{45}$ ($45^2 \bmod 161 = 93 \checkmark$)
- **Final 4 Roots:** **`{24, 45, 116, 137}`** → Padding picks **`P = 24`** $\checkmark$.
