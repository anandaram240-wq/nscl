# Module 1 Verified PYQ Numericals (23CS702)

All intermediate and final values below were independently verified in Python.

---

## 1. Negative Integer Division & Mod Shortcut (`Mathematics of Cryptography.pptx` + `M1 FINAL.pdf`)
- **Rule:** In modular arithmetic, $a = q \cdot n + r$ requires **$0 \le r < n$**.
- **Worked Case (`-255 mod 11`):**
  1. Calculator gives $-255 = (-23) \times 11 + (-2)$ (invalid negative remainder $-2$).
  2. Decrement quotient by 1 and add $n = 11$ to remainder:
     $$q = -23 - 1 = -24, \quad r = -2 + 11 = 9$$
  3. Verify: $(-24) \times 11 + 9 = -264 + 9 = -255 \checkmark$, so **$-255 \bmod 11 = 9$**.
- **Calculator Floor Shortcut (`M1 FINAL.pdf` Slides 125 & 138):**
  $$A \bmod B = A - \left(B \times \lfloor A/B \rfloor\right)$$
  - *Example (`77 mod 26`):* $\lfloor 77/26 \rfloor = 2 \Rightarrow 77 - (26 \times 2) = \mathbf{25}$.
  - *Example (`345 mod 26`):* $\lfloor 345/26 \rfloor = 13 \Rightarrow 345 - (26 \times 13) = \mathbf{7}$.

---

## 2. Extended Euclidean Algorithm (Appeared in 8/9 Papers — MUST MASTER)
**Formula & Initialization:**
- Identity: $s \cdot a + t \cdot b = \gcd(a, b)$
- Initialize: $r_1 = a, \; r_2 = b, \; s_1 = 1, \; s_2 = 0, \; t_1 = 0, \; t_2 = 1$
- Loop while $r_2 > 0$:
  $$q = \lfloor r_1 / r_2 \rfloor, \quad r = r_1 - q \cdot r_2, \quad s = s_1 - q \cdot s_2, \quad t = t_1 - q \cdot t_2$$
  Shift left: $(r_1, r_2) \leftarrow (r_2, r)$, $(s_1, s_2) \leftarrow (s_2, s)$, $(t_1, t_2) \leftarrow (t_2, t)$.
- Stop when $r_2 = 0$: **$\gcd = r_1, \; s = s_1, \; t = t_1$**.
- **For Multiplicative Inverse $b^{-1} \bmod n$:** Set $a = n, b = b$; inverse exists iff $\gcd = 1$, and equals $t_1 \bmod n$.

### PYQ 2.1 — Feb/Mar 2025 M1 Q1(b) (10M): `GCD(2740, 1760)` with `s` and `t`
| `q` | `r1` | `r2` | `r` | `s1` | `s2` | `s` | `t1` | `t2` | `t` |
|---|---|---|---|---|---|---|---|---|---|
| 1 | 2740 | 1760 | 980 | 1 | 0 | 1 | 0 | 1 | -1 |
| 1 | 1760 | 980 | 780 | 0 | 1 | -1 | 1 | -1 | 2 |
| 1 | 980 | 780 | 200 | 1 | -1 | 2 | -1 | 2 | -3 |
| 3 | 780 | 200 | 180 | -1 | 2 | -7 | 2 | -3 | 11 |
| 1 | 200 | 180 | 20 | 2 | -7 | 9 | -3 | 11 | -14 |
| 9 | 180 | 20 | 0 | -7 | 9 | -88 | 11 | -14 | 137 |
| — | **20** | **0** | — | **9** | -88 | — | **-14** | 137 | — |

- **Final Answer:** $\gcd(2740, 1760) = \mathbf{20}, \; s = \mathbf{9}, \; t = \mathbf{-14}$.
- **Verification:** $2740(9) + 1760(-14) = 24660 - 24640 = 20 \checkmark$.

### PYQ 2.2 — Dec 2023/Jan 2024 M1 Q1(b) (10M): `GCD(24140, 16762)`
| `q` | `r1` | `r2` | `r` | `s1` | `s2` | `s` | `t1` | `t2` | `t` |
|---|---|---|---|---|---|---|---|---|---|
| 1 | 24140 | 16762 | 7378 | 1 | 0 | 1 | 0 | 1 | -1 |
| 2 | 16762 | 7378 | 2006 | 0 | 1 | -2 | 1 | -1 | 3 |
| 3 | 7378 | 2006 | 1360 | 1 | -2 | 7 | -1 | 3 | -10 |
| 1 | 2006 | 1360 | 646 | -2 | 7 | -9 | 3 | -10 | 13 |
| 2 | 1360 | 646 | 68 | 7 | -9 | 25 | -10 | 13 | -36 |
| 9 | 646 | 68 | 34 | -9 | 25 | -234 | 13 | -36 | 337 |
| 2 | 68 | 34 | 0 | 25 | -234 | 493 | -36 | 337 | -710 |
| — | **34** | **0** | — | **-234** | 493 | — | **337** | -710 | — |

- **Final Answer:** $\gcd(24140, 16762) = \mathbf{34}, \; s = \mathbf{-234}, \; t = \mathbf{337}$.
- **Verification:** $24140(-234) + 16762(337) = -5648760 + 5648794 = 34 \checkmark$.

### PYQ 2.3 — Feb/Mar 2023 M1 Q1(b) (6M): `GCD(1398, 324)`
| `q` | `r1` | `r2` | `r` | `s1` | `s2` | `s` | `t1` | `t2` | `t` |
|---|---|---|---|---|---|---|---|---|---|
| 4 | 1398 | 324 | 102 | 1 | 0 | 1 | 0 | 1 | -4 |
| 3 | 324 | 102 | 18 | 0 | 1 | -3 | 1 | -4 | 13 |
| 5 | 102 | 18 | 12 | 1 | -3 | 16 | -4 | 13 | -69 |
| 1 | 18 | 12 | 6 | -3 | 16 | -19 | 13 | -69 | 82 |
| 2 | 12 | 6 | 0 | 16 | -19 | 54 | -69 | 82 | -233 |
| — | **6** | **0** | — | **-19** | 54 | — | **82** | -233 | — |

- **Final Answer:** $\gcd(1398, 324) = \mathbf{6}, \; s = \mathbf{-19}, \; t = \mathbf{82}$.
- **Verification:** $1398(-19) + 324(82) = -26562 + 26568 = 6 \checkmark$.

### PYQ 2.4 — Jan/Feb 2020 Q1(c) (8M): `GCD(161, 28)` & `s, t`
- Steps: $161 = 5(28)+21 \to 28 = 1(21)+7 \to 21 = 3(7)+0$.
- **Final Answer:** $\gcd(161, 28) = \mathbf{7}, \; s = \mathbf{-1}, \; t = \mathbf{6}$.
- **Verification:** $161(-1) + 28(6) = -161 + 168 = 7 \checkmark$.

### PYQ 2.5 — Sep/Oct 2022 M1 Q1(c) (4M): `gcd(99, 78)` & Inverse Practice
- Steps: $99 = 1(78)+21 \to 78 = 3(21)+15 \to 21 = 1(15)+6 \to 15 = 2(6)+3 \to 6 = 2(3)+0$.
- **Final Answer:** $\gcd(99, 78) = \mathbf{3}, \; s = \mathbf{-11}, \; t = \mathbf{14}$.
- **Verification:** $99(-11) + 78(14) = -1089 + 1092 = 3 \checkmark$.
- **Inverse Practice (`7⁻¹ mod 26` & `11⁻¹ mod 26`):**
  - `gcd(26, 7) = 1`: $26 = 3(7)+5 \to 7 = 1(5)+2 \to 5 = 2(2)+1 \to t_1 = -11 \equiv \mathbf{15} \pmod{26}$ ($7 \times 15 = 105 = 4\times 26 + 1 \checkmark$).
  - `gcd(26, 11) = 1`: $t_1 = -7 \equiv \mathbf{19} \pmod{26}$ ($11 \times 19 = 209 = 8\times 26 + 1 \checkmark$).

### Notes 2.6 — `M1 FINAL.pdf` 7-Column Multiplicative Inverse Method (`Slides 40–51`: `3⁻¹ mod 5`)
When a question asks ONLY for the multiplicative inverse $B^{-1} \bmod A$ (`A > B`), your `M1 FINAL.pdf` classroom notes use the compact **7-column table** (`Q | A | B | R | T1 | T2 | T`, init `T₁ = 0, T₂ = 1`, formula `T = T₁ − T₂ × Q`, stop when `B = 0` → final **`T₁`** is the inverse; add `A` if negative):

| Iter | `Q` | `A` | `B` | `R` | `T1` | `T2` | `T` |
|---|---|---|---|---|---|---|---|
| 1 | 1 | 5 | 3 | 2 | 0 | 1 | -1 |
| 2 | 1 | 3 | 2 | 1 | 1 | -1 | 2 |
| 3 | 2 | 2 | 1 | 0 | -1 | 2 | -5 |
| 4 | — | 1 | **0** | — | **2** | -5 | — |

- **Answer:** $T_1 = \mathbf{2}$ ($3 \times 2 = 6 \equiv 1 \pmod 5 \checkmark$). *(Slide Erratum Note: `M1 FINAL.pdf` Slide 51 accidentally prints `T2 = 2`; Slides 41 & 49 correctly define final **`T1`** as the inverse!)* Also verified from Slide 33–35: $\gcd(48, 18) = \gcd(18, 12) = \gcd(12, 6) = \gcd(6, 0) = \mathbf{6}$.

---

## 3. Traditional Substitution Ciphers (`A=0, B=1, ..., Z=25`)

### 3.1 Additive / Shift Cipher (`Feb/Mar 2025 Q2a` 10M · `Jan/Feb 2020 Q2b` 6M · `Dec 2018 Q2a` 10M)
- **Formulas:** $C = (P + k) \bmod 26$, $\quad P = (C - k) \bmod 26$.
- **PYQ (Feb/Mar 2025 Q2a / Dec 2018 Q2a): Encrypt & Decrypt `"hello"` with `key = 15`**
  - `h(7) + 15 = 22 (W)`
  - `e(4) + 15 = 19 (T)`
  - `l(11) + 15 = 26 mod 26 = 0 (A)`
  - `l(11) + 15 = 0 (A)`
  - `o(14) + 15 = 29 mod 26 = 3 (D)`
  - **Ciphertext:** **`WTAAD`**
  - **Decryption (`-15 mod 26`):** `W(22)-15=7(h)`, `T(19)-15=4(e)`, `A(0)-15=-15 ≡ 11(l)`, `A(0)-15 ≡ 11(l)`, `D(3)-15=-12 ≡ 14(o)` → **`hello`** $\checkmark$.
- **PYQ (Jan/Feb 2020 Q2b): Encrypt `"MALNAD"` with `key = C` (`k = 2`)**
  - `M(12)+2=14(O)`, `A(0)+2=2(C)`, `L(11)+2=13(N)`, `N(13)+2=15(P)`, `A(0)+2=2(C)`, `D(3)+2=5(F)` → **`OCNPCF`** $\checkmark$.

### 3.2 Multiplicative Cipher (`Dec 2019 Q2a` 8M · `Dec 2023 Q2a` 6M)
- **Formulas:** $C = (P \times k) \bmod 26$, $\quad P = (C \times k^{-1}) \bmod 26$ (requires $\gcd(k, 26) = 1$).
- **PYQ (Dec 2019 Q2a): Encrypt `"hello"` with `k = 7`**
  - `h(7)×7=49≡23(X)`, `e(4)×7=28≡2(C)`, `l(11)×7=77≡25(Z)`, `l→Z`, `o(14)×7=98≡20(U)` → **`XCZZU`** $\checkmark$.
- **PYQ (Dec 2023 Q2a): Decrypt `"UVACLYFZLJBYL"` with `k = 7`**
  - Step 1: Find $7^{-1} \bmod 26 = \mathbf{15}$ (since $7 \times 15 = 105 \equiv 1 \bmod 26$).
  - Step 2: Multiply each letter by $15 \bmod 26$:
    - `U(20)×15 = 300 ≡ 14 (o)` | `V(21)×15 = 315 ≡ 3 (d)` | `A(0)×15 = 0 (a)`
    - `C(2)×15 = 30 ≡ 4 (e)` | `L(11)×15 = 165 ≡ 9 (j)` | `Y(24)×15 = 360 ≡ 22 (w)`
    - `F(5)×15 = 75 ≡ 23 (x)` | `Z(25)×15 = 375 ≡ 11 (l)` | `L(11) ≡ 9 (j)`
    - `J(9)×15 = 135 ≡ 5 (f)` | `B(1)×15 = 15 (p)` | `Y(24) ≡ 22 (w)` | `L(11) ≡ 9 (j)`
  - **Multiplicative Answer:** **`ODAEJWXLJFPWJ`** $\checkmark$.
  - *(Note: Forouzan Ch.3 printed `UVACLYFZLJBYL` using Additive/Shift `k=7`, which decrypts under Shift `-7` to `NOTVERYSECURE`; in Dec 2023 Q2a the question explicitly asks **Multiplicative Cipher `k=7`**, so write **`ODAEJWXLJFPWJ`** and optionally add that 1-line Shift note.)*

### 3.3 Playfair Cipher (`Sep/Oct 2022 Q2b` 8M · `Feb/Mar 2025 Q2b` 10M)
- **PYQ: Encrypt `"PAY MORE MONEY"` with standard key `MONARCHY` (`I=J`):**
  1. Matrix (`5×5`): Row 0: `M O N A R` | Row 1: `C H Y B D` | Row 2: `E F G I K` | Row 3: `L P Q S T` | Row 4: `U V W X Z`
  2. Digraphs: `PA | YM | OR | EM | ON | EY` (no repeated letter in a pair; even count = 12).
  3. Apply rules:
     - `PA` `(3,1),(0,3)` rectangle → `(3,3)=S, (0,1)=O` → **`SO`**
     - `YM` `(1,2),(0,0)` rectangle → `(1,0)=C, (0,2)=N` → **`CN`**
     - `OR` `(0,1),(0,4)` same row → right wrap → **`NM`**
     - `EM` `(2,0),(0,0)` same col → down wrap → **`LC`**
     - `ON` `(0,1),(0,2)` same row → right → **`NA`**
     - `EY` `(2,0),(1,2)` rectangle → `(2,2)=G, (1,0)=C` → **`GC`**
  4. **Final Ciphertext:** **`SOCNNMLCNAGC`** $\checkmark$.

### 3.4 Hill Cipher — `3×3` PYQ (`Dec 2019 Q2b` 12M) & `4×4` Classroom Notes (`Hill.pdf`)
- **PYQ (`Dec 2019 Q2b`): Plaintext `HCT` `[7, 2, 19]ᵀ`, Key `GYBNQKURP`**
  - $K = \begin{pmatrix} 6 & 24 & 1 \\ 13 & 16 & 10 \\ 20 & 17 & 15 \end{pmatrix}$
  - **Encryption ($C = K \cdot P \bmod 26$):**
    - $C_0 = (6\cdot 7 + 24\cdot 2 + 1\cdot 19) = 42+48+19 = 109 \bmod 26 = \mathbf{5 \; (F)}$
    - $C_1 = (13\cdot 7 + 16\cdot 2 + 10\cdot 19) = 91+32+190 = 313 \bmod 26 = \mathbf{1 \; (B)}$
    - $C_2 = (20\cdot 7 + 17\cdot 2 + 15\cdot 19) = 140+34+285 = 459 \bmod 26 = \mathbf{17 \; (R)}$
    - **Ciphertext:** **`FBR`** *(if using Forouzan row-vector $P \cdot K$, result is **`GDA`**; state convention clearly)*.
  - **Decryption ($P = K^{-1} \cdot C \bmod 26$):**
    - $\det(K) = 6(240-170) - 24(195-200) + 1(221-320) = 420+120-99 = 441 \equiv 25 \pmod{26}$; $25^{-1} \equiv 25 \pmod{26}$.
    - $K^{-1} = 25 \cdot \text{adj}(K) \bmod 26 = \begin{pmatrix} 8 & 5 & 10 \\ 21 & 8 & 21 \\ 21 & 12 & 8 \end{pmatrix}$.
    - $P = K^{-1} [5, 1, 17]^T \bmod 26 = [215, 470, 253]^T \bmod 26 = [7, 2, 19]^T \rightarrow \mathbf{HCT} \checkmark$.
- **Notes Backup (`Hill.pdf` / Forouzan Fig. 3.16): `CODE IS READY` (4×4 row-vector $C = P \cdot K \bmod 26$)**
  - Remove spaces, pad 1 `'Z'` → `CODE | ISRE | ADYZ` → $P = \begin{pmatrix} 2&14&3&4\\ 8&18&17&4\\ 0&3&24&25 \end{pmatrix}$, $K = \begin{pmatrix} 9&7&11&13\\ 4&7&5&6\\ 2&21&14&9\\ 3&23&21&8 \end{pmatrix}$.
  - Verified $C = P \cdot K \bmod 26 = \begin{pmatrix} 14&7&10&13\\ 8&7&6&7\\ 5&8&18&18 \end{pmatrix} \rightarrow \mathbf{OHKN\;IHGH\;FISS}$.
  - *Notes Print Erratum Warning:* `Hill.pdf` p. 4 (Forouzan Fig 3.16) misprints `11` instead of **`7`** at `C[1][3]` and `11` instead of **`5`** at `C[2][0]`. Using verified $K^{-1} = \begin{pmatrix} 2&15&22&3\\ 15&0&19&3\\ 9&9&3&11\\ 17&0&4&7 \end{pmatrix}$ ($\det(K) = -1973 \equiv 3 \bmod 26, \; 3^{-1}=9$), $C \cdot K^{-1} \bmod 26 = P$ exactly $\checkmark$.

### 3.5 Vigenère, Autokey, Affine, One-Time Pad, Rotor & Enigma (`M1 FINAL.pdf` Notes + `Jan 2021 Q2b`)
- **Vigenère (`Jan 2021 Q2b` & `Slides 362–379`):** $C_i = (P_i + K_i) \bmod 26$: Plaintext `HELLO` (`7,4,11,11,14`) + Key `KEYKE` (`10,4,24,10,4`) = `17, 8, 9, 21, 18` → **`RIJVS`**. *(Also note `Slides 79–96`: Caesar `"hello"` `k=3` → `KHOOR`; Shift `"NAME"` `k=2` → `PCOG`.)*
- **Affine Cipher (`Slides 130–138`):** Combines multiplicative $k_1$ and additive $k_2$:
  - **Formulas:** $C = (P \cdot k_1 + k_2) \bmod 26$, $\quad P = ((C - k_2) \cdot k_1^{-1}) \bmod 26$ ($\gcd(k_1, 26)=1$).
  - **Example (`"HELLO"`, `k1 = 7, k2 = 2`):** `H(7)→(49+2)≡25(Z)`, `E(4)→30≡4(E)`, `L(11)→79≡1(B)`, `L→B`, `O(14)→100≡22(W)` → **`ZEBBW`**.
  - **Decrypt (`k1⁻¹ = 15`):** `Z(25):(23×15)=345≡7(H)`, `E(4):2×15=30≡4(E)`, `B(1):(-1×15)≡11(L)`, `W(22):20×15=300≡14(O)` → **`HELLO`** $\checkmark$.
  - *(Slide Erratum Note: `M1 FINAL.pdf` Slide 122 misprints `C=(p+k) mod 26` on a Multiplicative slide; the true formula on Slide 119 & 124 is `C = (P × K) mod 26`.)*
- **Autokey Cipher (`Slides 142–145`):** Key starts with $k_0$, then appends plaintext letters ($K = k_0 \Vert P_{0..n-2}$).
  - **Example (`"WORLD"`, initial key `D = 3`):** Full Key = `D W O R L` (`3,22,14,17,11`); $P+K \bmod 26$ (`22+3=25(Z), 14+22=36≡10(K), 17+14=31≡5(F), 11+17=28≡2(C), 3+11=14(O)`) → **`ZKFCO`** $\checkmark$.
- **Additional `M1 FINAL.pdf` Playfair Examples (`Slides 163–198`):**
  - `"committee"` pair-splitting rule: `co | mm` → `co | mx | mi | tx | te | ex` (`add X` inside `mm` and `tt`, plus trailing `X`).
  - `"attack"` (`MONARCHY`, digraphs `at | ta | ck`) → **`RSSRDE`** $\checkmark$; `"mosque"` → **`ONTSML`** $\checkmark$; `"HELLO"` (`APLE`, `he|lx|lo`) → **`GBFLBM`** $\checkmark$.
- **Classroom Column-Vector Hill Examples (`M1 FINAL.pdf` Slides 199–361, $C = K \cdot P \bmod 26$):**
  - **`2×2` Example (`"attack"`, `K = [[2,3],[3,6]]`):** Split `AT(0,19), TA(19,0), CK(2,10)` → $C_1=[5,10]=FK$, $C_2=[12,5]=MF$, $C_3=[8,14]=IO$ → **`FKMFIO`**; $\det(K) = 12-9 = \mathbf{3}, \; D^{-1} = \mathbf{9}$ ($3\times 9 \equiv 1$), $\mathrm{adj}(K) = \begin{pmatrix}6&-3\\-3&2\end{pmatrix} \equiv \begin{pmatrix}6&23\\23&2\end{pmatrix} \Rightarrow K^{-1} = \begin{pmatrix}2&25\\25&18\end{pmatrix}$ → decrypts **`FKMFIO`** back to **`ATTACK`** $\checkmark$.
  - **`3×3` Example (`"safe messages"`, key `"ciphering"`):** $K = \begin{pmatrix}2&8&15\\7&4&17\\8&13&6\end{pmatrix}$; vectors `SAF, EME, SSA, GES` → **`HDSIOEYQOCAA`**; $\det(K) = \mathbf{1243} \equiv \mathbf{21} \pmod{26}, \; D^{-1} = \mathbf{5}$ ($21\times 5 = 105 \equiv 1$), $K^{-1} = 5\cdot\begin{pmatrix}-197&147&76\\94&-108&71\\59&38&-48\end{pmatrix}\bmod 26 = \begin{pmatrix}3&7&16\\2&6&17\\9&8&20\end{pmatrix}$ → decrypts back to **`SAFEMESSAGES`** $\checkmark$.
- **One-Time Pad (`Slides 380–384`):** Random key of same length as plaintext, used only once ($C=(P+K)\bmod 26$): `"ABC"` + key `"DFA"` (`0+3=3(D), 1+5=6(G), 2+0=2(C)`) → **`DGC`** $\checkmark$.
- **Rotor & Enigma Ciphers (`Slides 385–391`):**
  - **Rotor:** Stepwise wheel rotation alters substitution per letter (`"ABC"` under `A→D,B→G,C→J` successive rotor states → **`DGJ`**).
  - **Enigma (`8` components):** Keyboard → Plugboard → Fast Rotor → Middle Rotor → Slow Rotor → Reflector → Rotors (return) → Plugboard → Lampboard; rotor steps per keypress (`"CAT" → "FKP"`).
