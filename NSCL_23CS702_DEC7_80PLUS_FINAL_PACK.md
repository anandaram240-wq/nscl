# NSCL (`23CS702`) — December 7 Exam: 80+ Smart Study & Exam Execution Pack

> **Target Exam:** Network Security and Cyber Law (`23CS702`) — **7 December 2026, 2:00 PM – 5:00 PM**  
> **Prepared From (Direct Verification Only):** Official `23CS702` Syllabus (`NSCL NEW SYLLBUS.pdf`) vs `22CS702` (`NSCL SYLLABUS.pdf`), all **9 scanned PYQ papers** (`images/pyq-scans/pyq_page_01.png`–`09.png`: Dec 2018, Dec 2019, Jan/Feb 2020, Jan 2021, Feb/Mar 2022, Sep/Oct 2022, Feb/Mar 2023, Dec 2023/Jan 2024, Feb/Mar 2025), classroom notes (`M1 FINAL.pdf`, `Hill.pdf`, `m2 final.pdf`, `m3 final .pdf`, `Module_4_IT_Act final.pdf`, `IT_Act.ppt`), Python-verified numericals (`numericals/01`–`03`), and visually inspected SVG diagrams (`diagrams/01`–`12.svg`).  
> **Note on Exam Scheme:** PYQs on record (`CS703/18CS703/19CS703/20CS703`) are **100 marks** (`5 full questions × 20 marks`: **2 compulsory from Module 1** + **at least 1 each from Modules 2, 3, and 4**; or 1 per Part A–D in oldest `CS703`), while `NSCL NEW SYLLBUS.pdf` (`23CS702`) specifies **SEE = 50 Marks** (scaled/half-weightage or 5×10/5×20→50). Prepare **2 full questions from Module 1 + 1+ each from Modules 2, 3, 4**. No score is ever guaranteed, but complete mastery of **Section 2 + Section 4 + Section 5** removes almost every syllabus blind spot.

---

## SECTION 1: EMERGENCY STUDY TIMETABLE (`10:45 PM, Dec 6` → `2:00 PM, Dec 7`)

**Core Rule:** Study in strict **time-boxed blocks**, solve **1 representative problem per method** by hand on paper, draw the **`MUST DRAW` diagrams** twice, and **STOP ON TIME** so your brain is sharp at `2:00 PM`.

| Window | Duration | Exact Focus (What to Do & When to Stop) | Stop / Check Gate |
| :--- | :--- | :--- | :--- |
| **10:45 PM – 11:30 PM** *(Dec 6)* | 45 min | **Module 1 Core (Top 10 #1, #3, #9):** Memorize **7 Attack sub-answers** (Passive/Active/CIA/4 Cryptanalysis), CIA + Implementation Techniques, and practice **1 Extended Euclidean 7-column trace** `(161, 28)` + `(2740, 1760)`. | Stop at `11:30 PM` even if half-done on extra Euclid examples. |
| **11:30 PM – 12:15 AM** *(Dec 6–7)* | 45 min | **Module 1 Numericals (Top 10 #7 + Section 5):** Solve **1 each** of Additive (`hello, k=15`), Multiplicative (`hello, k=7` & inverse `k=15`), Affine (`ZEBBW`), Playfair (`PAY MORE MONEY`), Hill (`HCT` + `2×2` `attack`). | Memorize `A=0..Z=25` + mod-26 inverses `{1,3,5,7,9,11,15,17,19,21,23,25}`. |
| **12:15 AM – 1:15 AM** *(Dec 7)* | 60 min | **Module 2 Core (Top 10 #4, #6, #8):** Draw **Feistel 2-Round Final Design**, **DES General Structure**, **DES `F(R, K)` 4 Sections**, **DES Key Schedule (`1,2,9,16` shifts)**, **P/S/XOR/Shift/Swap/Split**, and **2-Round Non-Feistel Product Cipher**. Solve **1 Double Transposition** + `32×24` D-box + `n=64` trial-and-error. | **HARD STOP at 1:15 AM.** Do NOT open Blowfish/IDEA. |
| **1:15 AM – 6:45 AM** *(Dec 7)* | **5h 30m** | **MANDATORY SLEEP.** Memory consolidation fails without sleep; arithmetic slips in Euclid/RSA/Rabin cost `15–20` marks if sleep-deprived. | Alarm at `6:45 AM`. |
| **6:45 AM – 7:15 AM** | 30 min | Freshen up, hydrate, light breakfast/tea. | — |
| **7:15 AM – 8:30 AM** | 75 min | **Module 3 Core (Top 10 #2, #5, #10 + Tier-2 #12):** Draw **AES Structure & State Array**; solve **1 `MixColumns` byte**, **1 `SubBytes`**, **2 RSA problems** (`p=7,q=11,M=5` & `p=17,q=11,e=7,M=88`), **1 Rabin problem** (`p=23,q=7,P=24` CRT check), and **1 Knapsack** (`s=272` + `m=110,n=31`). | Check every answer back (`dec(enc(M)) == M`). |
| **8:30 AM – 10:15 AM** | 105 min | **COMPLETE Module 4 — IT Act, 2000 (Section 4):** Memorize Aims/Scope/Non-applicable docs, Sec `2–16` (`10A, 11–13, 14–16`), CA/Controller (`17–34`), DSC (`35–39`), Subscriber Duties (`40–42`), Penalties (`43, 43A, 44–47`), Tribunal (`48–64` → `TDSAT`), Offences (`65–74`, `66A` struck down, `71`), Sec `79` ISP safe-harbour (6 conditions), Misc (`77A, 78, 80, 81, 85, 87`). | Cover every single `5-mark` & `10-mark` Q on `Module_4_IT_Act final.pdf` p11. |
| **10:15 AM – 11:30 AM** | 75 min | **Tier-2 Backups (Section 3 #11–#15) + Diagram Sprint (Section 7):** Review ITU-T X.800 (`5 Services + 8 Mechanisms`), DES Weaknesses + `2-DES MitM` + `3-DES EDE`, Transposition conventions, Symmetric vs Asymmetric + Trapdoor. Redraw all **`MUST DRAW`** diagrams blank-page once. | Verify **Zero Overlap** with Top 10 & no mixing of `22CS702` skipped topics. |
| **11:30 AM – 12:30 PM** | 60 min | **Cold Mock Check + Section 8 Formula Sheet:** Without looking at notes, solve 1 Euclid, 1 Hill/Playfair, 1 RSA, 1 Rabin, 1 Knapsack, and recite IT Act `Sec 3–87` map + errata traps (`PU={35,221}`, `23^-1 mod 7 = 4`). | Finalize mental cheat-sheet. |
| **12:30 PM – 1:15 PM** | 45 min | Bath/dress, pack hall ticket, blue/black pens, pencil/scale, non-programmable calculator (if permitted by centre), **proper lunch (not too heavy)**. | Leave nothing missing. |
| **1:15 PM – 2:00 PM** | 45 min | **Travel + Hall Buffer:** Reach centre by `1:40 PM`; glance ONLY at **Section 8 Memory Sheet** outside hall; deep breath at `1:55 PM`. | — |
| **2:00 PM – 5:00 PM** | **180 min** | **EXAMINATION:** Execute **Section 9 Exam Strategy** (`10 min` Q-selection + `30 min × 5 full Qs` + `20 min` arithmetic/diagram check & diagonal cross-lines on blank pages). | Target `80+ / 100` (`40+ / 50`). |

---

## SECTION 2: TOP 10 EXACT QUESTIONS (MODULES 1, 2 & 3 COMBINED)

### Priority Scoring Formula & Ranked Comparison Table

To rank without guessing or fake "probabilities", each question is scored out of **100 points** from observed evidence across the **9 PYQ papers**:

$$\text{Priority Score} = \underbrace{\left(\frac{A}{9}\times 40\right)}_{\text{Distinct Papers }(0\text{–}40)} + \underbrace{\min(\bar{M}, 10)\times 2.0}_{\text{Avg Marks }(0\text{–}20)} + \underbrace{\text{Syllabus \& Recency }(0\text{–}20)}_{\text{Core }23\text{CS}702\text{ + }2022\text{–}25} + \underbrace{\text{Efficiency \& Repeatability }(0\text{–}20)}_{\text{Template/Diagram Yield}}$$

*(Balanced across current syllabus: **4 from Module 1, 3 from Module 2, 3 from Module 3**.)*

| Rank | Mod | Question Topic (`23CS702` Status: `GREEN`) | `A`/9 Papers | `B` Inst / `C` Var | Typical Marks | Recency (`22–25`) | Score (/100) |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **#1** | **M1** | **Security Attacks Classification (Non-Cryptanalytic Passive/Active & Cryptanalytic)** | **9/9** | 11 / 7 | 4–12 (`8M`) | 5/5 papers | **94** |
| **#2** | **M3** | **RSA Cryptosystem (Key Gen, Enc/Dec Numerical & Attacks)** | **9/9** | 10 / 4 | 5–10 (`8M`) | 5/5 papers | **93** |
| **#3** | **M1** | **Extended Euclidean Algorithm (`gcd(a,b)` & Inverse `s, t`)** | **8/9** | 8 / 3 | 4–10 (`8M`) | 5/5 papers | **87** |
| **#4** | **M2** | **DES General Structure, Round Function `F(R,K)` & Key Schedule** | **8/9** | 9 / 4 | 5–10 (`8M`) | 4/5 papers | **85** |
| **#5** | **M3** | **AES Encryption Cipher, Data Units, Criteria & 4 Transformations** | **7/9** *(8 w/ Dec18)* | 10 / 5 | 5–10 (`8M`) | 5/5 papers | **82** |
| **#6** | **M2** | **Modern Block Cipher Components (`P/S/XOR/Shift/Swap/Split`), Diffusion & Confusion** | **8/9** | 13 / 5 | 4–10 (`7M`) | 5/5 papers | **81** |
| **#7** | **M1** | **Traditional Substitution Ciphers (Additive, Mult, Affine, Playfair, Hill, Vigenère)** | **8/9** | 10 / 6 | 6–12 (`8.5M`) | 4/5 papers | **81** |
| **#8** | **M2** | **Two Classes of Product Ciphers (2-Round Feistel Final Design & Non-Feistel)** | **6/9** | 6 / 3 | 6–10 (`9M`) | 4/5 papers | **78** |
| **#9** | **M1** | **Security Goals (CIA Triad + Implementation Techniques)** | **5/9** | 6 / 3 | 3–10 (`6.5M`) | 3/5 papers | **71** |
| **#10** | **M3** | **Rabin Cryptosystem (Key Gen, Enc, CRT 4-Root Dec & Ambiguity)** | **5/9** | 5 / 2 | 5–12 (`8.5M`) | 4/5 papers | **70** |

---

### TOP 10 #1 — Module 1 (`GREEN`): Classification of Security Attacks (Non-Cryptanalytic & Cryptanalytic)

1. **Priority Rank:** `#1` | **Priority Score:** `94 / 100`
2. **Module:** `Module 1` | **Syllabus Status:** `GREEN` (`Introduction: Security goals, attacks...`)
3. **Exact PYQ Wordings & Variations:**
   - `Dec 2019 Q1b (12M)`: *"Explain the categories of attacks with respect to security goals."*
   - `Jan/Feb 2020 Q1a (6M)`: *"List and explain the different types of Cryptographic attacks."* + `Q2a (6M)`: *"...list the four common types of Cryptanalysis attacks."*
   - `Jan 2021 Q1b (4M)`: *"Differentiate between passive attack V/s active attacks."*
   - `Feb/Mar 2022 Q1b (10M)`: *"With a neat diagram explain different security attacks."*
   - `Sep/Oct 2022 Q1a (8M)`: *"Define cryptography. Explain various network security attacks."*
   - `Feb/Mar 2023 Q1a (8M)`: *"Categorize the different types of Non-Cryptanalytic attacks with relation to security goals."* + `Q1c (6M)`: *"Distinguish the Cryptanalysis attacks with neat diagram of their process."*
   - `Dec 2023/Jan 2024 Q1a (6M)`: *"Distinguish the different types of cryptographic attacks."*
   - `Feb/Mar 2025 Q1a (10M)`: *"Discuss three security goals. Describe the attacks with relation to security goals."*
   - `Dec 2018 Q1a (10M)`: *"Define attack. Write the differences between active attack and passive attacks. Describe the various attacks on integrity."*
4. **Years Appeared:** `Dec 2018, Dec 2019, Jan 2020, Jan 2021, Feb 2022, Sep 2022, Feb 2023, Dec 2023, Feb 2025` (**9 / 9 papers**)
5. **Marks Weightage:** `4–12` marks (`~8M` average; up to `14M` combined in `Feb 2023`)
6. **Recurrence:** `A = 9/9` distinct papers | `B = 11` subpart instances | `C = 7` distinct sub-variations
7. **Recency:** `5 / 5` recent papers (`2022–2025`)
8. **Diagram Requirement:** **`MUST DRAW`** — [02_security_attacks_taxonomy.svg](file:///Users/ananda/Downloads/NSCL%20TARGET/diagrams/02_security_attacks_taxonomy.svg) and CIA link in [01_cia_security_goals.svg](file:///Users/ananda/Downloads/NSCL%20TARGET/diagrams/01_cia_security_goals.svg)
9. **Examiner Expectation:** Clear tree separating **Non-Cryptanalytic (Passive vs Active)** and **Cryptanalytic**, **direct 1-to-1 mapping of all 7 attack types to C-I-A goals**, contrast table (`Passive` vs `Active`), and exact assumptions/power order for the **4 Cryptanalysis attacks**.

#### Exam-Ready Answer — Split into All 7 Separate Sub-Answers

> **Teacher-Exam Opening Line:** **Cryptography** is the science of secret writing (`plaintext` $\to$ `ciphertext`) to protect data; a **security attack** is any unauthorized attempt to compromise Confidentiality, Integrity, or Availability.

##### Sub-Answer 1A: Attacks Mapped to the Three Security Goals (CIA Mapping)
1. **Attacks Threatening Confidentiality:**
   - **Snooping:** Unauthorized access to or interception of transmitted/stored data (e.g., reading an unencrypted email or file).
   - **Traffic Analysis:** Observing communication patterns, frequencies, packet lengths, and source-destination pairs even when payloads are encrypted.
2. **Attacks Threatening Integrity:**
   - **Modification:** Altering, deleting, or inserting data in a captured message before forwarding (e.g., changing a bank transfer amount).
   - **Masquerading (Spoofing):** Impersonating an authorized user or entity to gain privileges or inject bogus messages.
   - **Replaying:** Recording a genuine transmission and re-sending it later to trigger a duplicate unauthorized action.
   - **Repudiation:** Denial by a sender of having sent a message, or by a receiver of having received a message.
3. **Attack Threatening Availability:**
   - **Denial of Service (DoS):** Exhausting CPU, memory, or network bandwidth so legitimate users cannot access the system or service.

##### Sub-Answer 1B: Passive Attacks vs Active Attacks

| Feature | Passive Attacks | Active Attacks |
| :--- | :--- | :--- |
| **Meaning** | Eavesdropping / monitoring transmissions without altering data. | Modifying, forging, delaying, replaying, or blocking data/services. |
| **Goal Violated** | **Confidentiality** | **Integrity** and **Availability** |
| **Detection vs Prevention** | **Very hard to detect** (no data trace); **focus on prevention** (encryption). | **Easier to detect** via integrity checks/logs; **hard to prevent completely**. |
| **Sub-types** | Snooping, Traffic Analysis | Modification, Masquerading, Replaying, Repudiation, DoS |

##### Sub-Answer 1C: Snooping vs Traffic Analysis (Passive Attacks)
- **Snooping:** Refers directly to **unauthorized reading or interception** of sensitive message content (e.g., packet sniffing on an open Wi-Fi network). Prevention: encrypt files and traffic.
- **Traffic Analysis:** Refers to **deducing intelligence from metadata** (sender/receiver identities, message rate, packet sizes, timing) when content itself is encrypted (e.g., sudden message bursts between military HQ and a depot). Prevention: traffic padding and dummy packets.

##### Sub-Answer 1D: Modification, Masquerading, Replaying & Repudiation (Active Integrity Attacks)
- **Modification:** Intercepting a message and altering its bytes/values to achieve an unlawful effect (e.g., changing `"Pay Alice ₹100"` to `"Pay Eve ₹10000"`).
- **Masquerading:** Pretending to be someone else (e.g., using a stolen bank PIN/card or forged IP header).
- **Replaying:** Capturing a valid authentication token or transaction packet and transmitting it again later.
- **Repudiation:** Performed by a communicating party (not a third party): a sender denies sending an order, or a buyer denies receiving digital goods. Prevented using **digital signatures** and trusted third-party logs.

##### Sub-Answer 1E: Denial of Service (DoS)
- **Definition:** An active attack on **Availability** that slows down or crashes a computer or network by flooding it with spurious requests (e.g., SYN flood, botnet DDoS) or saturating links, starving legitimate users.

##### Sub-Answer 1F: Non-Cryptanalytic vs Cryptanalytic Attacks (`Feb 2023 Q1a & Q1c`)
- **Non-Cryptanalytic Attacks:** Exploit protocols, humans, systems, or network links rather than breaking cipher math; categorized as **Passive (Snooping, Traffic Analysis)** and **Active (Modification, Masquerade, Replay, Repudiation, DoS)**.
- **Cryptanalytic Attacks:** Mathematical/statistical attacks that attempt to recover plaintext $P$ or the secret key $K$ by analyzing ciphertext $C$ and any accessible $(P, C)$ pairs without owning the key.

##### Sub-Answer 1G: Four Cryptanalysis Attacks (Ordered Least → Most Attacker Power)
1. **Ciphertext-Only Attack (COA):** Eve has only $C$ and knows the cipher algorithm. She tries statistical frequency analysis, brute force, or pattern matching. *(Weakest assumption; hardest for Eve — every cipher must resist this.)*
2. **Known-Plaintext Attack (KPA):** Eve holds previous $(P, C)$ pairs encrypted under the same key $K$ and uses them to deduce $K$ for decrypting future ciphertexts.
3. **Chosen-Plaintext Attack (CPA):** Eve selects custom plaintexts $P_1, P_2, \dots$ and obtains their corresponding ciphertexts $C_1, C_2, \dots$ from the encryption oracle (basis of **Differential Cryptanalysis**).
4. **Chosen-Ciphertext Attack (CCA):** Eve submits chosen ciphertexts $C_1, C_2, \dots$ to the decryption oracle and observes the decrypted results $P_1, P_2, \dots$ to deduce $K$ *(Strongest attacker model; classic threat against unpadded textbook RSA)*.

- **Common Mistakes & Errata Check:** Mixing up **Repudiation** (done by sender/receiver) with **Masquerade** (done by an outsider); forgetting that **Passive = hard to detect / prevent via encryption** while **Active = hard to prevent / detect via MAC/signatures**; omitting the CIA linkage when asked *"with respect to security goals"*.
- **30-Second Revision:** `CIA`: **C**=(Snooping, Traffic Analysis [Passive]); **I**=(Modification, Masquerade, Replay, Repudiation [Active]); **A**=(DoS [Active]). Cryptanalysis: `COA → KPA → CPA → CCA`.

---

### TOP 10 #2 — Module 3 (`GREEN`): RSA Cryptosystem (Algorithm, Numerical & Attacks)

1. **Priority Rank:** `#2` | **Priority Score:** `93 / 100`
2. **Module:** `Module 3` | **Syllabus Status:** `GREEN` (`RSA cryptosystem`)
3. **Exact PYQ Wordings & Variations:**
   - `Feb/Mar 2025 Q6a (10M)`: *"Encrypt and decrypt message 5 using the RSA algorithm, take p=7 and q=11."*
   - `Dec 2023/Jan 2024 Q6a (10M)`: *"With neat general diagram, illustrate the algorithms used in RSA."*
   - `Feb/Mar 2023 Q5c (6M)`: *"Determine the public and private keys for the given prime numbers (P=3, Q=11). Encrypt the message, m = 2 using RSA."*
   - `Sep/Oct 2022 Q6a (10M)`: *"Perform encryption and decryption using RSA algorithm for the given data p = 17, q = 11, e = 7 and Message = 88."* + `Q6c (5M)`: *"Mention and define different types of attacks vulnerable to RSA cryptosystem."*
   - `Feb/Mar 2022 Q6b (10M)`: *"Illustrate the RSA algorithm for encryption and decryption and key generation."*
   - `Jan 2021 Q5a (8M)`: *"Perform encryption and decryption... public key = {7, 187}, private key {23, 187} and M = 88."*
   - `Jan/Feb 2020 Q5b (6M)`: *"What are the potential attacks on RSA algorithm?"*
   - `Dec 2019 Q5b (8M)`: *"Perform RSA encryption and decryption using... P = 11, Q = 3, M = 5."*
   - `Dec 2018 Q5b (8M)`: *"Using RSA algorithm, find the encryption key and decryption key, and perform encryption and decryption using... P = 5, q = 11, M = 18."*
4. **Years Appeared:** `Dec 2018, Dec 2019, Jan 2020, Jan 2021, Feb 2022, Sep 2022, Feb 2023, Dec 2023, Feb 2025` (**9 / 9 papers**)
5. **Marks Weightage:** `5–10` marks (`8.1M` avg; `15M` total in `Sep 2022`)
6. **Recurrence:** `A = 9/9` distinct papers | `B = 10` instances | `C = 4` variations
7. **Recency:** `5 / 5` recent papers (`2022–2025`)
8. **Diagram Requirement:** **`MUST DRAW`** when asked for *"general diagram / illustrate algorithms used in RSA"* — [11_asymmetric_trapdoor_and_rsa.svg](file:///Users/ananda/Downloads/NSCL%20TARGET/diagrams/11_asymmetric_trapdoor_and_rsa.svg)
9. **Examiner Expectation:** 3 explicit blocks (**Key Generation**, **Encryption**, **Decryption**), verification that $1 < e < \phi(n)$ and $\gcd(e, \phi(n)) = 1$, computation of $d \equiv e^{-1} \pmod{\phi(n)}$, `PU = {e, n}`, `PR = {d, n}`, plus `4 RSA attack families` if theory/security is asked.

#### Exam-Ready Answer
**Definition:** **RSA** (Rivest–Shamir–Adleman) is a public-key cryptosystem whose security relies on the hardness of factoring a large composite integer $n = p \times q$.

**1. Key Generation Algorithm (Bob):**
1. Choose two large distinct prime numbers $p$ and $q$.
2. Compute modulus $n = p \times q$ and Euler's totient $\phi(n) = (p - 1)(q - 1)$.
3. Select public exponent $e$ such that $1 < e < \phi(n)$ and $\gcd(e, \phi(n)) = 1$.
4. Compute private exponent $d$ such that $e \cdot d \equiv 1 \pmod{\phi(n)}$ (using Extended Euclidean Algorithm).
5. Publish **Public Key** $PU = \{e, n\}$; keep **Private Key** $PR = \{d, n\}$ (and $p, q, \phi(n)$) secret.

**2. Encryption (Alice, using Bob's `{e, n}`):**
$$C = M^e \bmod n \quad (0 \le M < n)$$

**3. Decryption (Bob, using `{d, n}`):**
$$M = C^d \bmod n$$

**Verified Mini-Example (`Feb 2025 Q6a`: $p=7, q=11, M=5$):**
- $n = 7 \times 11 = 77$, $\phi(n) = 6 \times 10 = 60$. Choose smallest $e$ coprime to $60$: $e = 7$ ($\gcd(7,60)=1$).
- Solve $7d \equiv 1 \pmod{60}$: $7 \times 43 = 301 = 5(60) + 1 \implies d = 43$. So $PU=\{7,77\}$, $PR=\{43,77\}$.
- **Encrypt:** $C = 5^7 \bmod 77 = 5^4 \cdot 5^2 \cdot 5^1 \bmod 77 \equiv 9 \cdot 25 \cdot 5 = 1125 \bmod 77 = \mathbf{47}$ *(since $14\times 77 = 1078$)*.
- **Decrypt:** $M = 47^{43} \bmod 77 = \mathbf{5}$ *(full modular-squaring table in Section 5)*.

**4. Potential Attacks on RSA (`Jan 2020 Q5b`, `Sep 2022 Q6c`):**
1. **Brute-Force Attack:** Trying all possible private keys $d$; prevented by large key sizes ($n \ge 2048$ bits).
2. **Mathematical / Factorization Attacks:** Factoring $n$ into $p, q$, directly finding $\phi(n)$, or finding $d$ directly; prevented by choosing large random primes ($p, q \approx 1024+$ bits) without small difference $|p-q|$.
3. **Timing Attack (Side-Channel):** Measuring decryption time during square-and-multiply to infer bits of $d$; prevented by constant-time execution or blinding.
4. **Chosen Ciphertext Attack (CCA):** Exploits RSA's multiplicative property ($E(M_1)E(M_2) \equiv E(M_1M_2) \pmod n$) on unpadded messages; prevented by **OAEP (Optimal Asymmetric Encryption Padding)**.

- **CRITICAL PDF ERRATUM ALERT (`m3 final .pdf` p84):** Classroom PDF solves GATE 2017 (`p=13, q=17, e=35, \phi=192, d=11`) and prints `PU = {35, 192}`, `PR = {11, 192}` using $\phi(n)=192$ instead of **$n = 221$**! **Always write `{e, n}` and `{d, n}` (`{35, 221}` and `{11, 221}`), NEVER `Φ(n)` inside the key pair.** Also `m3 final .pdf` p74 prints `"20 raised to 37"` instead of `"25 raised to 37"` during decryption check of `p=5, q=11, e=13, M=20`.
- **30-Second Revision:** `n=pq`, `Φ=(p−1)(q−1)`, `gcd(e,Φ)=1`, `ed≡1(mod Φ)`, `PU={e,n}`, `PR={d,n}`, `C=M^e mod n`, `M=C^d mod n`. Attacks: Brute, Math/Factor, Timing, CCA (OAEP).

---

### TOP 10 #3 — Module 1 (`GREEN`): Extended Euclidean Algorithm (`gcd` & Multiplicative Inverse)

1. **Priority Rank:** `#3` | **Priority Score:** `87 / 100`
2. **Module:** `Module 1` | **Syllabus Status:** `GREEN` (`The Extended Euclidean Algorithm`)
3. **Exact PYQ Wordings & Variations:**
   - `Feb/Mar 2025 Q1b (10M)`: *"Apply the Extended Euclidean Algorithm find the GCD of 2740 and 1760 with s and t values."*
   - `Dec 2023 Q1b (10M)`: *"Apply the process of Extended Euclidean method to solve the GCD of (24140, 16762)."*
   - `Feb/Mar 2023 Q1b (6M)`: *"Construct the process of Extended Euclidean algorithm and demonstrate with GCD of (1398, 324)."*
   - `Sep/Oct 2022 Q1c (4M)`: *"Using Euclid algorithm compute gcd (99, 78)."*
   - `Feb/Mar 2022 Q2a (10M)`: *"Write and explain Euclidian algorithm."*
   - `Jan 2021 Q2a (10M)`: *"Write the extended Euclidean algorithm with example."*
   - `Jan/Feb 2020 Q1c (8M)`: *"Illustrate the process of Extended Euclidean Algorithm. Determine the greatest common divisor of 161 and 28. Also find the values of s & t for the same."*
   - `Dec 2018 Q1c (5M)`: *"Explain Euclidian algorithm to find the multiplicative inverse."*
4. **Years Appeared:** `Dec 2018, Jan 2020, Jan 2021, Feb 2022, Sep 2022, Feb 2023, Dec 2023, Feb 2025` (**8 / 9 papers**)
5. **Marks Weightage:** `4–10` marks (`~7.9M` average)
6. **Recurrence:** `A = 8/9` papers (`6` Extended + `2` Euclidean) | `B = 8` | `C = 3` (`gcd + s,t`, `inverse mod n`, `algorithm + example`)
7. **Recency:** `5 / 5` recent papers (`2022–2025`)
8. **Diagram Requirement:** **`DO NOT DRAW`** — Use the **7-column Forouzan trace table** (`q, r1, r2, r, s1, s2, s, t1, t2, t` or two clean tables).
9. **Examiner Expectation:** Explicit initialization (`r1=a, r2=b; s1=1, s2=0; t1=0, t2=1`), full step-by-step division table until `r2 = 0`, final equation $\gcd(a,b) = s \cdot a + t \cdot b$, plus **check substitution**!

#### Exam-Ready Answer
**Purpose:** Given two integers $a$ and $b$, the **Extended Euclidean Algorithm** finds $\gcd(a, b)$ and two integers $s, t$ satisfying **Bézout's Identity**:
$$s \cdot a + t \cdot b = \gcd(a, b)$$
If applied to $(n, b)$ with $\gcd(n, b) = 1$, then $t \cdot b \equiv 1 \pmod n$, so **$t \bmod n$ is the multiplicative inverse $b^{-1} \bmod n$**.

**Algorithm Steps (Forouzan / `M1 FINAL.pdf` 7-to-10 Column Table):**
1. Initialize: $r_1 = a,\; r_2 = b,\; s_1 = 1,\; s_2 = 0,\; t_1 = 0,\; t_2 = 1$.
2. While $r_2 > 0$:
   - $q = \lfloor r_1 / r_2 \rfloor$ and $r = r_1 - q \cdot r_2$
   - $s = s_1 - q \cdot s_2$ and $t = t_1 - q \cdot t_2$
   - Shift: $(r_1, r_2) \leftarrow (r_2, r)$,\; $(s_1, s_2) \leftarrow (s_2, s)$,\; $(t_1, t_2) \leftarrow (t_2, t)$
3. When $r_2 = 0$, **stop and output:** $\gcd = r_1$, $s = s_1$, $t = t_1$.

**Worked Verification (`Jan 2020 Q1c`: $a = 161, b = 28$):**

| $q$ | $r_1$ | $r_2$ | $r = r_1 - q r_2$ | $s_1$ | $s_2$ | $s = s_1 - q s_2$ | $t_1$ | $t_2$ | $t = t_1 - q t_2$ |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 5 | 161 | 28 | 21 | 1 | 0 | 1 | 0 | 1 | $-5$ |
| 1 | 28 | 21 | 7 | 0 | 1 | $-1$ | 1 | $-5$ | 6 |
| 3 | 21 | 7 | 0 | 1 | $-1$ | 4 | $-5$ | 6 | $-23$ |
| — | **7** | **0** | — | **$-1$** | 4 | — | **6** | $-23$ | — |

- **Result:** $\gcd(161, 28) = \mathbf{7}$, $s = \mathbf{-1}$, $t = \mathbf{6}$.
- **Check:** $s \cdot a + t \cdot b = (-1)(161) + (6)(28) = -161 + 168 = \mathbf{7}$ ✓ *(Full traces for `Feb25`, `Dec23`, `Feb23`, `Sep22` in Section 5)*.

- **CRITICAL CLASSROOM ERRATUM (`M1 FINAL.pdf` Slide 51 vs Slide 49):** Slide `51` wrongly labels `t2` as the multiplicative inverse (`b^-1 mod n`), whereas Slide `49` and `s*a + t*b = 1` prove it is **`t1`** (read when `r2 = 0`!). Always check `(t * b) mod n == 1`.
- **30-Second Revision:** `q = r1//r2`, `next = old1 - q*old2`; stop at `r2 = 0`; answer is `r1, s1, t1`; verify `s1*a + t1*b = gcd`.

---

### TOP 10 #4 — Module 2 (`GREEN`): DES General Structure, Round Function `F(R, K)` & Key Generator

1. **Priority Rank:** `#4` | **Priority Score:** `85 / 100`
2. **Module:** `Module 2` | **Syllabus Status:** `GREEN` (`Data Encryption Standard: History, DES Structure...`)
3. **Exact PYQ Wordings & Variations:**
   - `Feb/Mar 2025 Q4a (10M)`: *"Illustrate the key generation process in DES cipher."*
   - `Feb/Mar 2023 Q4a (6M)`: *"Justify the significances of function and round key generator of DES."*
   - `Sep/Oct 2022 Q3a (10M)`: *"With a block diagram explain DES algorithm."*
   - `Feb/Mar 2022 Q4a (5M)`: *"Explain the general structure of DES."*
   - `Jan 2021 Q4a (6M)`: *"With a neat diagram explain the structure of DES."*
   - `Jan/Feb 2020 Q4c (8M)`: *"Illustrate the four sections of DES function with a suitable example."*
   - `Dec 2019 Q4a (10M)`: *"Write general structure of DES and explain its elements."* + `Q4b (5M)`: *"List the sections of DES function and give example."*
   - `Dec 2018 Q3b (10M)`: *"Explain the round key generation algorithm in DES."*
4. **Years Appeared:** `Dec 2018, Dec 2019, Jan 2020, Jan 2021, Feb 2022, Sep 2022, Feb 2023, Feb 2025` (**8 / 9 papers**)
5. **Marks Weightage:** `5–10` marks (`7.8M` avg; `15M` in `Dec 2019`)
6. **Recurrence:** `A = 8/9` papers | `B = 9` subparts | `C = 4` (`Structure`, `F-function 4 sections`, `Key generation`, `Combined`)
7. **Recency:** `4 / 5` recent papers (`2022–2025`)
8. **Diagram Requirement:** **`MUST DRAW`** — [08_des_structure_and_f.svg](file:///Users/ananda/Downloads/NSCL%20TARGET/diagrams/08_des_structure_and_f.svg) and key-schedule top half of [09_des_key_schedule_and_3des.svg](file:///Users/ananda/Downloads/NSCL%20TARGET/diagrams/09_des_key_schedule_and_3des.svg)
9. **Examiner Expectation:** Exact bit widths (**64-bit block, 64→56-bit key, 16 Feistel rounds, 48-bit round keys**), IP & FP, the **4 stages of `F(R_{i-1}, K_i)`**, **S-box 6→4-bit row/col example**, and **PC-1 / Shift `(1,2,9,16)` / PC-2** key generation.

#### Exam-Ready Answer
**Definition:** **DES (Data Encryption Standard)** is a symmetric-key Feistel block cipher adopted by NIST (1977) that encrypts a **64-bit plaintext block** through **16 rounds** using a **56-bit effective cipher key** (input as 64 bits with 8 parity bits dropped) to produce a **64-bit ciphertext block**.

**1. General Structure of DES (Encryption Site):**
1. **Initial Permutation (`IP`):** Permutes the 64-bit plaintext bit-by-bit (does not alter security; hardware layout step).
2. **Split:** Divides output into 32-bit left half $L_0$ and 32-bit right half $R_0$.
3. **16 Feistel Rounds ($i = 1 \dots 16$):** Each round uses a unique 48-bit subkey $K_i$:
   - Rounds $1 \dots 15$ (Mixer + Swapper): $L_i = R_{i-1}$,\; $R_i = L_{i-1} \oplus F(R_{i-1}, K_i)$.
   - Round $16$ (Mixer only, **NO final swap** — or equivalently swap before `FP` cancels): ensures decryption uses the **exact same circuit** with keys in reverse order ($K_{16} \dots K_1$).
4. **Final Permutation (`FP = IP^{-1}`):** Reverses `IP` to output the 64-bit ciphertext.

**2. Four Sections Inside the DES Function $F(R_{i-1}, K_i)$ (`Dec 2019 Q4b`, `Jan 2020 Q4c`):**
1. **Expansion D-Box (`32 → 48` bits):** Splits 32 bits into eight 4-bit chunks; expands each chunk to 6 bits by duplicating its two boundary neighbor bits so $R_{i-1}$ matches the 48-bit round key size and adds diffusion.
2. **Whitener (`XOR`):** Bitwise XORs the 48-bit expanded right half with the 48-bit round key $K_i$.
3. **Eight S-Boxes (`48 → 32` bits):** Splits the 48-bit XOR result into eight 6-bit blocks ($S_1 \dots S_8$). Each S-box maps 6 bits to 4 bits using a non-linear lookup table:
   - **Example (`S1`, input `100011`):** Outer bits $b_1 b_6 = 11_2 = \text{Row } 3$; middle 4 bits $b_2 b_3 b_4 b_5 = 0001_2 = \text{Col } 1$. From NIST `S1`, $\text{S1}[3][1] = 12 = \mathbf{1100_2}$.
4. **Straight P-Box (`32 → 32` bits):** Permutes the 32 output bits from all eight S-boxes so bits spread across multiple S-boxes in the next round.

**3. DES Round Key Generator (`64 → 16 × 48` bits, `Dec 2018 Q3b`, `Feb 2025 Q4a`):**
1. **Parity Drop (`PC-1`):** Discards bits `8, 16, 24, 32, 40, 48, 56, 64` (8 parity bits) and permutes the remaining **56 bits**.
2. **Split & Left Circular Shift:** Splits into `C_0` (28 bits) and `D_0` (28 bits). In each round $i = 1 \dots 16$, both halves shift left by:
   - **1 bit** in rounds **1, 2, 9, 16**
   - **2 bits** in all remaining 12 rounds (`3–8, 10–15`) — total shifts $= 28$, so keys return to original position.
3. **Compression P-Box (`PC-2`):** Compresses the combined 56-bit `(C_i, D_i)` down to the **48-bit round key $K_i$**.

- **CRITICAL NOTES / PDF ERRATUM ALERT (`m2 final.pdf` p127):** An image of `S1` on `p127` swaps two 4-bit column labels (`1001/0101`) and prints `1100` under `(01, 1101)` where NIST `S1[1][13] = 0101 (5)`. In your exam example, use **`S1(100011) → Row 3 (11), Col 1 (0001) → 12 (1100)`**, which is 100% consistent with NIST `S1`!
- **30-Second Revision:** `64b → IP → 16×(F + K_i) → (No swap after R16) → FP → 64b`. `F`: `Exp(32→48) → XOR K_i → 8×S-Box(6→4=32) → Straight P(32)`. `KeyGen`: `PC-1(64→56) → Shift(1 in 1,2,9,16 else 2) → PC-2(56→48)`.

---

### TOP 10 #5 — Module 3 (`GREEN`): AES Encryption Structure, Data Units, Criteria & Four Transformations

1. **Priority Rank:** `#5` | **Priority Score:** `82 / 100`
2. **Module:** `Module 3` | **Syllabus Status:** `GREEN` (`Advanced Encryption Algorithm: introduction, Transformation used by AES`)
3. **Exact PYQ Wordings & Variations:**
   - `Feb/Mar 2025 Q5a (10M)`: *"Explain the general design of AES encryption cipher."*
   - `Dec 2023 Q5a (6M)`: *"Which are the criteria considered by NIST to select AES? Draw the general block diagram of AES encryption cipher."* + `Q5b (6M)`: *"With a suitable example, illustrate the Mixing Transformation in AES."*
   - `Feb/Mar 2023 Q5a (8M)`: *"Demonstrate the transformations of AES, block to state and state to block with a suitable example."*
   - `Sep/Oct 2022 Q5a (10M)`: *"Exemplify the steps involved in AES algorithm."* + `Q5b (5M)`: *"Illustrate different data units and used in AES."* + `Q5c (5M)`: *"With a suitable example illustrate subbyte transformation in AES."*
   - `Feb/Mar 2022 Q5a (8M)`: *"Explain the general structure of AES encryption cipher."*
   - `Jan/Feb 2020 Q5a (6M)`: *"List and explain data units used in AES."*
   - `Dec 2019 Q5a (8M)`: *"With a neat diagram, explain the general structure of each round of AES at the encryption site."*
4. **Years Appeared:** `Dec 2019, Jan 2020, Feb 2022, Sep 2022, Feb 2023, Dec 2023, Feb 2025` (**7 / 9 papers**, + `Dec 2018 Q4b` AES vs DES)
5. **Marks Weightage:** `5–10` marks (`~7.2M/subpart`, up to `20M` in `Sep 2022`)
6. **Recurrence:** `A = 7/9` (8 w/ Dec18) | `B = 10` subparts | `C = 5`
7. **Recency:** `5 / 5` recent papers (`2022–2025`)
8. **Diagram Requirement:** **`MUST DRAW`** — [10_aes_structure_and_state.svg](file:///Users/ananda/Downloads/NSCL%20TARGET/diagrams/10_aes_structure_and_state.svg)
9. **Examiner Expectation:** 3 versions `(128→10, 192→12, 256→14)`, pre-round `AddRoundKey`, rounds `1..Nr-1` with all 4 transforms, **final round `Nr` omits `MixColumns`**, column-major `4×4` State array, and numeric examples of `SubBytes/ShiftRows/MixColumns/AddRoundKey`.

#### Exam-Ready Answer
**Definition:** **AES (Advanced Encryption Standard)** is a **non-Feistel** symmetric-key block cipher standardized by NIST (FIPS 197, Rijndael) that encrypts a **128-bit (16-byte) block** using invertible transformations.

**1. NIST Selection Criteria (`Dec 2023 Q5a`):**
1. **Security:** Resistance to all known attacks (differential, linear, brute force), clean mathematical foundation.
2. **Cost / Performance:** High speed and low RAM/ROM footprint across 8-bit smart cards, 32/64-bit CPUs, and hardware.
3. **Algorithm & Implementation Characteristics:** Flexibility in key sizes (`128, 192, 256` bits), simplicity of design, no patent restrictions.

**2. AES Parameters & Data Units (`Jan 2020 Q5a`, `Sep 2022 Q5b`):**
- **Versions (`Key / Rounds`):** **AES-128** (`10` rounds, `11` round keys), **AES-192** (`12` rounds, `13` keys), **AES-256** (`14` rounds, `15` keys); block size is always **128 bits**.
- **Data Units:** **Bit** (`0/1`), **Byte** (`8` bits), **Word** (`4` bytes = `32` bits), **Block** (`16` bytes = `128` bits), and **State** (**`4 × 4` column-major matrix** of 16 bytes — `block-to-state` fills down Column 0, then Column 1, Column 2, Column 3!).
  - *Example (`Feb 2023 Q5a`):* Stream `00 01 02 ... 15` fills Column 0 = `(00,01,02,03)^T`, Column 1 = `(04,05,06,07)^T`, ..., then `state-to-block` reads down Column 0 to Column 3 back into a 16-byte stream.

**3. General Structure of Encryption Site:**
1. **Pre-Round Transformation:** `AddRoundKey` with $K_0$ (`16` bytes XORed with initial State).
2. **Rounds $1$ to $N_r - 1$:** Apply **4 transformations in order**: `SubBytes` $\to$ `ShiftRows` $\to$ `MixColumns` $\to$ `AddRoundKey(K_i)`.
3. **Final Round $N_r$:** Applies **3 transformations** (`SubBytes` $\to$ `ShiftRows` $\to$ `AddRoundKey(K_{Nr})`) — **`MixColumns` is omitted**.

**4. Four Transformations (with Exam Examples):**
1. **`SubBytes` (Substitution / Confusion):** Independently replaces each byte $xy_{16}$ using the fixed invertible **AES S-Box** (`x` = row, `y` = col). *Example:* `0xEA` (Row `E`, Col `A`) $\to$ **`0x87`**; `0x04` $\to$ **`0xF2`**; `0x53` $\to$ **`0xED`**.
2. **`ShiftRows` (Permutation / Inter-column Diffusion):** Circularly left-shifts Row $r$ by $r$ bytes ($r = 0, 1, 2, 3$):
   - Row 0: no shift | Row 1: left by 1 byte | Row 2: left by 2 bytes | Row 3: left by 3 bytes.
3. **`MixColumns` (Linear Mixing in $\text{GF}(2^8)$ / Intra-column Diffusion):** Multiplies each 4-byte state column by the constant matrix with coefficients `{02, 03, 01, 01}` (rotated rows) using polynomial $x^8 + x^4 + x^3 + x + 1$ (`0x1B`):
   - *Rule:* `01·b = b`; `02·b = (b << 1)` XOR `0x1B` if MSB of `b` was `1`; `03·b = (02·b) ⊕ b`.
   - *Example:* Input column `[DB, 13, 53, 45]^T → [8E, 4D, A1, BC]^T`; classroom PDF example `[87, 6E, 46, A6]^T → [47, 37, 94, ED]^T`.
4. **`AddRoundKey`:** Bitwise **XOR** of the 16-byte State with the 16-byte round key $K_i$ generated by **Key Expansion** (`RotWord`, `SubWord`, `Rcon`). *(Every AES operation has an exact inverse: `InvSubBytes`, `InvShiftRows`, `InvMixColumns`, `AddRoundKey`.)*

- **CRITICAL PDF ERRATUM ALERT (`m3 final .pdf` p12):** Page 12 wrongly writes `(substitution)` next to `MixColumns` and `AddRoundKey`. In your exam, clearly write: **`SubBytes` = substitution, `ShiftRows` = permutation, `MixColumns` = linear mixing over $\text{GF}(2^8)$, `AddRoundKey` = key XOR**.
- **30-Second Revision:** `128b → State(4×4 col-major) → AddRoundKey(K0) → (Nr−1)×[SubBytes, ShiftRows, MixColumns, AddRoundKey] → Final[SubBytes, ShiftRows, AddRoundKey]`. Versions: `128/10, 192/12, 256/14`.

---

### TOP 10 #6 — Module 2 (`GREEN`): Components of Modern Block Ciphers, Diffusion & Confusion

1. **Priority Rank:** `#6` | **Priority Score:** `81 / 100`
2. **Module:** `Module 2` | **Syllabus Status:** `GREEN` (`Components of modern block ciphers`)
3. **Exact PYQ Wordings & Variations:**
   - `Feb/Mar 2025 Q3a (10M)`: *"Illustrate the components of a modern block cipher."*
   - `Dec 2023 Q3a (8M)` & `Q3b (6M)`: *"Show the model and permutation tables for 3-bit block substitution..."* + *"Design the D-boxes for the plain text of 32 bits..."*
   - `Feb/Mar 2023 Q3b (6M)`: *"Design all six possible mappings of 3×3 D-box and a straight permutation table when n is 64."*
   - `Sep/Oct 2022 Q3b (5M)`: *"Illustrate with neat diagram components of modern block ciphers."*
   - `Feb/Mar 2022 Q3b (4M)` & `Q4b (6M)`: *"Illustrate the various components of modern block ciphers."* + *"Briefly discuss confusion and diffusion."*
   - `Jan 2021 Q3a (6M)`, `Q3b (8M)`, `Q3c (6M)`: 3-bit sub + *"Define diffusion box? Explain its types."* + *"Short note on diffusion and confusion."*
   - `Jan/Feb 2020 Q3b (6M)` & `Q3c (8M)`: *"8-bit word S-Box/component operations: circular shift, swap, split, combine."* + *"Illustrate Compression and Expansion D-boxes (`32×24`)..."*
   - `Dec 2019 Q3a (10M)`: *"What is block cipher? Explain the components of modern block cipher."*
4. **Years Appeared:** `Dec 2019, Jan 2020, Jan 2021, Feb 2022, Sep 2022, Feb 2023, Dec 2023, Feb 2025` (**8 / 9 papers**)
5. **Marks Weightage:** `4–10` marks (up to `20M` combined across subparts in `Jan 2021`!)
6. **Recurrence:** `A = 8/9` papers | `B = 13` subparts | `C = 5`
7. **Recency:** `5 / 5` recent papers (`2022–2025`)
8. **Diagram Requirement:** **`MUST DRAW`** — [05_3bit_sub_and_dboxes.svg](file:///Users/ananda/Downloads/NSCL%20TARGET/diagrams/05_3bit_sub_and_dboxes.svg)
9. **Examiner Expectation:** Definition of block cipher ($n$-bit in $\to$ $n$-bit out under $K$), **Diffusion vs Confusion (Shannon)**, **3 types of P-box / D-box** (invertibility rule!), **S-box**, **XOR / Circular Shift / Swap / Split & Combine** with 8-bit binary examples.

#### Exam-Ready Answer
**Definition:** A **modern symmetric block cipher** encrypts an **$n$-bit block of plaintext** at a time (e.g., 64 or 128 bits) into an **$n$-bit block of ciphertext** using a secret key and a combination of **diffusion** and **confusion** components.

**1. Claude Shannon's Two Fundamental Properties:**
- **Diffusion:** Hides the statistical relationship between **plaintext and ciphertext** so flipping 1 plaintext bit spreads across many ciphertext bits (**Avalanche Effect**). Implemented using **D-boxes / P-boxes** and permutations.
- **Confusion:** Hides the relationship between **key and ciphertext** so each ciphertext bit depends nonlinearly on multiple key bits. Implemented using **S-boxes**.

**2. Six Components of Modern Block Ciphers:**
1. **D-Box (Diffusion Box / P-Box):** Transposes/permutes bit positions without changing bit values:
   - **Straight D-Box ($n \to n$):** Same inputs and outputs; **Invertible**; has $n!$ possible mappings *(e.g., for $3\times 3$: $3!=6$ tables)*.
   - **Compression D-Box ($n \to m,\; m < n$):** Drops $(n-m)$ bits (e.g., DES `56→48` `PC-2`, `32→24`); **Not invertible** because dropped bits are lost.
   - **Expansion D-Box ($n \to m,\; m > n$):** Duplicates some input bits (e.g., DES `32→48`); **Not invertible** as a one-to-one mapping because extra outputs repeat bits.
2. **S-Box (Substitution Box):** Non-linear lookup unit mapping $n$ input bits to $m$ output bits. **Invertible** only if $n = m$ and bijection holds (e.g., AES `8→8` S-box is invertible; DES `6→4` S-boxes are non-invertible).
   - *3-bit Substitution Example (`Jan 2021 Q3a`, `Dec 2023 Q3a`):* A `3×8` decoder converts 3-bit input (`101`) to an 8-bit 1-hot vector (`00100000`), an `8×8` permutation swaps lines ($8! = 40,320$ tables, key $= \lceil\log_2(40320)\rceil = 16$ bits), and an `8×3` encoder outputs 3 bits.
3. **Exclusive-OR (XOR, $\oplus$):** Self-invertible component ($P \oplus K \oplus K = P$); mixes round keys and intermediate halves.
4. **Circular Shift:** Rotates an $n$-bit word left or right by $k$ positions *(Invertible: shift left by $k$ reverses shift right by $k$)*. Example on `10011011`: 2-bit left shift $\to$ `01101110`.
5. **Swap:** Exchanges the left $n/2$ bits and right $n/2$ bits *(Self-invertible)*. Example: `1001 1100` $\to$ `1100 1001`.
6. **Split & Combine:** **Split** divides an $n$-bit word into two $n/2$-bit halves; **Combine** concatenates two $n/2$-bit halves back into an $n$-bit word *(each is the inverse of the other)*.

- **Common Mistakes & Errata Check:** Writing "S-box is for diffusion" (WRONG: **S-box = Confusion**, **P/D-box = Diffusion**); writing Expansion D-box is invertible (WRONG: only **Straight D-box** is invertible).
- **30-Second Revision:** `Diffusion = D-Box (Straight inv; Comp/Exp non-inv) + Shift + Swap + Split/Combine`; `Confusion = S-Box (inv iff n=m bijection) + XOR`. `Jan20`: memorize 8-bit shift/swap/split examples.

---

### TOP 10 #7 — Module 1 (`GREEN`): Traditional Symmetric-Key Substitution Ciphers

1. **Priority Rank:** `#7` | **Priority Score:** `81 / 100`
2. **Module:** `Module 1` | **Syllabus Status:** `GREEN` (`Categories of traditional ciphers: substitution ciphers`)
3. **Exact PYQ Wordings & Variations:**
   - `Feb/Mar 2025 Q2a (10M)`: *"Describe the Additive Cipher. Using the same encrypt and de-encrypt the message 'hello' with key 15."* + `Q2b (10M)`: *"With an example explain playfair Cipher."*
   - `Dec 2023 Q2a (6M)`: *"Decrypt the message 'UVACLYFZLJBYL' with key 7 using multiplicative cipher."*
   - `Feb/Mar 2023 Q2a (6M)`: *"Illustrate the shift cipher and multiplicative cipher with suitable example."*
   - `Sep/Oct 2022 Q2b (8M)`: *"Compute cipher text for the given plain text P = 'PAY MORE MONEY' Using play-fair technique."*
   - `Jan 2021 Q2b (10M)`: *"Explain the vigenere cipher and the Hill cipher techniques with example."*
   - `Jan/Feb 2020 Q2b (6M)`: *"Design the process of Additive Cipher and encrypt the message 'MALNAD' with key=C."*
   - `Dec 2019 Q2a (8M)`: *"Using multiplicative cipher, encrypt 'hello' with key 7..."* + `Q2b (12M)`: *"Perform enc and dec using Hill cipher: Plaintext HCT, Key GYBNQKURP."*
   - `Dec 2018 Q2a (10M)`: *"Explain simplest monoalphabetic cipher... Use Caesar cipher key=15 to encrypt 'hello'."*
4. **Years Appeared:** `Dec 2018, Dec 2019, Jan 2020, Jan 2021, Sep 2022, Feb 2023, Dec 2023, Feb 2025` (**8 / 9 papers**)
5. **Marks Weightage:** `6–12` marks (`~8.6M` avg; `20M` total in `Dec 2019` and `Feb 2025`)
6. **Recurrence:** `A = 8/9` papers | `B = 10` subparts | `C = 6` cipher algorithms
7. **Recency:** `4 / 5` recent papers (`2022–2025`)
8. **Diagram Requirement:** **`MUST DRAW` (Grid/Diagram)** when Playfair (`5×5` grid) or Symmetric Model (`03_symmetric_cipher_general.svg`) is asked — [04_playfair_and_transposition.svg](file:///Users/ananda/Downloads/NSCL%20TARGET/diagrams/04_playfair_and_transposition.svg) & [03_symmetric_cipher_general.svg](file:///Users/ananda/Downloads/NSCL%20TARGET/diagrams/03_symmetric_cipher_general.svg)
9. **Examiner Expectation:** Show `A=0..Z=25` mapping, state exact formula, verify coprime key check ($\gcd(k,26)=1$ for Multiplicative / invertible $\det K \bmod 26$ for Hill), write all character-by-character intermediate numbers, and check decryption if requested.

#### Exam-Ready Answer
**Classification:** Traditional substitution ciphers replace each character (or symbol group) with another symbol using either **Monoalphabetic** (fixed 1-to-1 map: Additive, Multiplicative, Affine) or **Polyalphabetic / Polygraphic** (position- or block-dependent map: Autokey, Playfair, Vigenère, Hill, One-Time Pad).

| Cipher | Type | Encryption Formula ($\bmod 26$) | Decryption Formula ($\bmod 26$) | Valid Key Rule & Key Space | Quick Verified Example |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Additive / Shift (Caesar $k=3$)** | Mono | $C = (P + k) \bmod 26$ | $P = (C - k) \bmod 26$ | $k \in \{0..25\}$ (`26` keys) | `hello`, $k=15 \to$ **`WTAAD`** |
| **Multiplicative** | Mono | $C = (P \times k) \bmod 26$ | $P = (C \times k^{-1}) \bmod 26$ | $\gcd(k,26)=1$ (`12` keys in $\mathbb{Z}_{26}^*$) | `hello`, $k=7 \to$ **`XCZZU`** |
| **Affine** | Mono | $C = (P \times k_1 + k_2) \bmod 26$ | $P = ((C - k_2) \times k_1^{-1}) \bmod 26$ | $\gcd(k_1,26)=1$ (`12×26=312` keys) | `HELLO`, $k_1=7,k_2=2 \to$ **`ZEBBW`** |
| **Autokey** | Poly | $C_i = (P_i + k_i) \bmod 26$, $k_0=k_{\text{init}}, k_i=P_{i-1}$ | $P_i = (C_i - k_i) \bmod 26$ | Keystream depends on plaintext | `WORLD`, $k_0=D(3) \to$ **`ZKFCO`** |
| **Vigenère** | Poly | $C_i = (P_i + K_{i \bmod m}) \bmod 26$ | $P_i = (C_i - K_{i \bmod m}) \bmod 26$ | Repeating $m$-letter keyword | `ATTACK`, key `LEMON` $\to$ `LXFOPV` |
| **Playfair** | Digraph | `5×5` grid (`I/J` merged): **Same row** → right; **Same col** → down; **Rect** → swap cols | Opposite: left / up / swap cols | Keyword without repeats + remaining A–Z | `MONARCHY`, `PAY MORE MONEY` $\to$ **`SOCNNMLCNAGC`** |
| **Hill ($m\times m$)** | Block | $C = K P \bmod 26$ *(M1 notes col-vec)* or $P K \bmod 26$ *(Forouzan row-vec)* | $P = K^{-1} C \bmod 26$ | $\gcd(\det K, 26) = 1$ | `HCT` (`GYBNQKURP`) $\to$ **`FBR`** *(col)* / `GDA` *(row)* |

*(All complete worked step-by-step solutions are in Section 5.)*

- **CRITICAL CLASSROOM ERRATA (`M1 FINAL.pdf`):**
  1. Slide `122` prints a typo `+` instead of `×` in the Multiplicative Cipher formula ($C = P \times k \bmod 26$, **NOT `+`**!).
  2. Slide `60` prints `XLMW MW E QIEXL` as Caesar (`+4` decrypting to `"THIS IS A MEAL"`); true `+4` encryption of `MEAL` (`M=12, E=4, A=0, L=11`) is **`QIEP`** (`16, 8, 4, 15`), not `QIEXL`. Always compute `(C - k) mod 26` explicitly!
  3. Hill Cipher convention: `M1 FINAL.pdf` uses **column vectors ($C = KP \bmod 26$)** while `Hill.pdf` / Forouzan uses **row vectors ($C = PK \bmod 26$)** — state your convention explicitly at the top of your Hill solution!
- **30-Second Revision:** `Add (+k)`, `Mult (×k, coprime to 26)`, `Affine (k1·P+k2)`, `Playfair (5×5, I=J, pad X/Z for double letters/odd length)`, `Hill (K·P mod 26, det coprime to 26)`.

---

### TOP 10 #8 — Module 2 (`GREEN`): Two Classes of Product Ciphers — Two-Round Feistel & Non-Feistel

1. **Priority Rank:** `#8` | **Priority Score:** `78 / 100`
2. **Module:** `Module 2` | **Syllabus Status:** `GREEN` (`Two classes of Product Ciphers`)
3. **Exact PYQ Wordings & Variations:**
   - `Feb/Mar 2025 Q3b (10M)`: *"With a neat diagram describes the product cipher made of two rounds."*
   - `Dec 2023 Q3c (6M)`: *"Develop a simple product cipher with two rounds and three transformations at each round. Identify the functions of each round."*
   - `Feb/Mar 2023 Q3c (8M)`: *"Draw a simple product cipher with two rounds and three transformation at each round."*
   - `Feb/Mar 2022 Q3c (10M)`: *"Explain with neat diagram fiestel cipher design."*
   - `Dec 2019 Q3b (10M)`: *"With a neat diagram explain the final design of fiestal cipher with two rounds."*
   - `Dec 2018 Q3a (10M)`: *"Explain the final design of Fiestal cipher structure with two rounds."*
4. **Years Appeared:** `Dec 2018, Dec 2019, Feb 2022, Feb 2023, Dec 2023, Feb 2025` (**6 / 9 papers**)
5. **Marks Weightage:** `6–10` marks (`9.0M` avg)
6. **Recurrence:** `A = 6/9` papers | `B = 6` instances | `C = 3` (`Feistel Final 2-Round`, `Non-Feistel SP 2-Round`, `Classes Comparison`)
7. **Recency:** `4 / 5` recent papers (`2022–2025`)
8. **Diagram Requirement:** **`MUST DRAW`** — [07_feistel_two_round.svg](file:///Users/ananda/Downloads/NSCL%20TARGET/diagrams/07_feistel_two_round.svg) and/or [06_sp_product_cipher_2round.svg](file:///Users/ananda/Downloads/NSCL%20TARGET/diagrams/06_sp_product_cipher_2round.svg)
9. **Examiner Expectation:** Clear comparison of **Feistel vs Non-Feistel**; **2-round architecture diagram**, **algebraic decryption proof** (`f` doesn't need to be invertible for Feistel; XOR self-inversion + middle swap; no swap after last round so encrypt/decrypt share identical hardware), and **Diffusion+Confusion proof** (`1-bit flip -> 4 bits` in 2-round SP).

#### Exam-Ready Answer
**Definition:** A **product cipher** achieves both **confusion** and **diffusion** by cascading multiple simple operations (S-boxes, P-boxes, XOR, shifts) across multiple **rounds**. There are two classes:

**1. Class 1 — Feistel Cipher (`Final Design with Two Rounds`, used in DES):**
- Uses **both invertible and non-invertible components** inside a round function $f(R, K)$.
- Splits the $n$-bit block into equal left ($L_0$) and right ($R_0$) halves ($n/2$ bits each).
- **Round 1 (Mixer + Swapper):**
  $$L_1 = R_0, \qquad R_1 = L_0 \oplus f(R_0, K_1)$$
- **Round 2 (Mixer ONLY — NO final swap in standard final design):**
  $$L_2 = L_1 \oplus f(R_1, K_2), \qquad R_2 = R_1$$
- **Why this works (Decryption Algebraic Proof):** Feed $(L_2, R_2)$ into the exact same circuit with keys reversed ($K_2$, then $K_1$):
  1. Reverse Round 2 Mixer: $L_3 = L_2 \oplus f(R_2, K_2) = [L_1 \oplus f(R_1, K_2)] \oplus f(R_1, K_2) = L_1$; and $R_3 = R_2 = R_1$.
  2. Reverse Swapper (between R2 and R1): outputs $(R_1, L_1)$.
  3. Reverse Round 1 Mixer: The middle swap places $L_{\text{in}} = R_1$ and $R_{\text{in}} = L_1 = R_0$, so the XOR computes $L_{\text{in}} \oplus f(R_0, K_1) = [L_0 \oplus f(R_0, K_1)] \oplus f(R_0, K_1) = L_0$, recovering the exact original $(L_0, R_0)$! Thus **$f$ does not need to be invertible**, and encryption/decryption use **identical hardware**.

**2. Class 2 — Non-Feistel Product Cipher (`Two Rounds, Three Transformations`, used in AES):**
- Uses **only invertible components** across the **entire block** (no left/right Feistel split).
- **Three Transformations per Round (Forouzan Fig. 5.13, `Feb 2023 Q3c`, `Dec 2023 Q3c`):**
  1. **Key Mixing (`XOR`):** Whitens the 8-bit block with round key $K_i$ (**Confusion** + self-invertible).
  2. **Four `2×2` S-Boxes (Substitution):** Nonlinear lookup of every 2-bit nibble (**Confusion** + invertible).
  3. **Straight `8×8` P-Box (Permutation):** Scrambles the 8 output bits across different S-boxes for Round 2 (**Diffusion** + invertible).
- **Why Two Rounds Are Required:** A 1-bit plaintext change alters 1 bit entering S-boxes (affecting at most **2 bits** in Round 1), which the Round 1 P-box routes to two different S-boxes in Round 2 (spreading to **4+ bits**, proving **diffusion**). Decryption reverses the order: `Inv P-Box → Inv S-Boxes → XOR K_i`.

- **CRITICAL PDF CONVENTION BRIDGE (`m2 final.pdf` p136–138 vs Final Design):** Classroom PDF Fig 5.17 swaps after Round 2 too, and starts Decryption with a pre-swapper (reading bottom-to-top). In **DES / standard final design** (`Dec 2018 Q3a`, `Dec 2019 Q3b`), omit the swap after the final round so the encryption and decryption boxes match 1-to-1 with no extra external swapper. Write a 1-line note stating *"no swap after final round so encrypt/decrypt circuits match identically"*.
- **30-Second Revision:** **Feistel:** non-inv $f$ allowed, splits $L,R$, swap between rounds only, no final swap. **Non-Feistel:** all transforms strictly invertible on full block (`KeyMix XOR → S-Boxes → P-Box`).

---

### TOP 10 #9 — Module 1 (`GREEN`): Taxonomy of Security Goals (CIA Triad & Implementation Techniques)

1. **Priority Rank:** `#9` | **Priority Score:** `71 / 100`
2. **Module:** `Module 1` | **Syllabus Status:** `GREEN` (`Security goals, attacks... Techniques`)
3. **Exact PYQ Wordings & Variations:**
   - `Feb/Mar 2025 Q1a (10M)`: *"Discuss three security goals. Describe the attacks with relation to security goals."*
   - `Sep/Oct 2022 Q1b (8M)`: *"List and explain the security goals."*
   - `Feb/Mar 2022 Q1a (5M)`: *"Briefly discuss the taxonomy of security goals."*
   - `Jan 2021 Q1a (6M)`: *"Explain the taxonomy of security goals."*
   - `Dec 2019 Q1a (5M)`: *"Discuss the taxonomy of security goals with suitable example."* + `Q1c (3M)`: *"What are the techniques for security goals implementation?"*
4. **Years Appeared:** `Dec 2019, Jan 2021, Feb 2022, Sep 2022, Feb 2025` (**5 / 9 papers**)
5. **Marks Weightage:** `3–10` marks (`~6.2M` average; `8M` combined in `Dec 2019`)
6. **Recurrence:** `A = 5/9` papers | `B = 6` subparts | `C = 3`
7. **Recency:** `3 / 5` recent papers (`2022–2025`)
8. **Diagram Requirement:** **`MUST DRAW`** — [01_cia_security_goals.svg](file:///Users/ananda/Downloads/NSCL%20TARGET/diagrams/01_cia_security_goals.svg)
9. **Examiner Expectation:** Definitions + concrete real-world examples of **Confidentiality, Integrity, Availability (CIA Triad)**, plus **2 implementation techniques (`Cryptography` and `Steganography`)** if Q1c/techniques is asked.

#### Exam-Ready Answer
**Definition:** **Security Goals** define the three core properties (**CIA Triad**) required to protect organizational and personal information systems:

1. **Confidentiality:**
   - **Meaning:** Ensuring sensitive data is accessible **only to authorized users** (never disclosed to unauthorized parties), both during storage and during transmission across open networks.
   - **Example:** Bank customer balances, medical records, and military orders must be encrypted so eavesdroppers cannot read them.
   - **Threatened By:** Snooping and Traffic Analysis.

2. **Integrity:**
   - **Meaning:** Ensuring information is **accurate, trustworthy, and altered only by authorized entities** through authorized mechanisms (changes can occur accidentally due to hardware failure or maliciously by an attacker).
   - **Example:** A hospital patient's prescribed dosage or an online bank payment amount (`₹1,000`) must not be modified in transit without detection.
   - **Threatened By:** Modification, Masquerading, Replaying, and Repudiation.

3. **Availability:**
   - **Meaning:** Ensuring information and computing resources are **reliable and ready for authorized users whenever needed** without disruption.
   - **Example:** A university exam portal or bank server crashing under a flood of bogus traffic violates availability even though no secret data was read or modified.
   - **Threatened By:** Denial of Service (DoS).

**Techniques to Implement Security Goals (`Dec 2019 Q1c`):**
1. **Cryptography ("Secret Writing"):** Transforms readable plaintext into unreadable ciphertext (`Confidentiality`) and uses hashes/MACs/digital signatures (`Integrity` & Authentication). *Data exists openly, hidden by math.*
2. **Steganography ("Covered Writing"):** Conceals the **very existence** of a secret message inside harmless cover media (text whitespace, LSB bits of images, audio, video). *(In `M1 FINAL.pdf`, implementing security goals relies primarily on Cryptography and Steganography.)*

- **Common Mistakes:** Confusing **Security Goals (`CIA`)** with **X.800 Security Services (`Confidentiality, Integrity, Authentication, Non-Repudiation, Access Control`)**. Remember: **Goals = 3 (`C-I-A`)**, **X.800 Services = 5**!
- **30-Second Revision:** `CIA`: **C**=secret (vs Snooping/Traffic), **I**=unmodified (vs Mod/Masq/Replay/Repud), **A**=accessible (vs DoS). Techniques = **Cryptography + Steganography**.

---

### TOP 10 #10 — Module 3 (`GREEN`): Rabin Cryptosystem (Key Gen, Encryption, CRT Decryption & Ambiguity)

1. **Priority Rank:** `#10` | **Priority Score:** `70 / 100`
2. **Module:** `Module 3` | **Syllabus Status:** `GREEN` (`Rabin Cryptosystem`)
3. **Exact PYQ Wordings & Variations:**
   - `Feb/Mar 2025 Q6b (10M)`: *"Describe the Rabin cryptosystem encryption, decryption and key generation procedure."*
   - `Feb/Mar 2023 Q6a (6M)`: *"Illustrate with diagram the encryption, Decryption and Key generation process in the Rabin cryptosystem."*
   - `Sep/Oct 2022 Q6b (5M)`: *"Explain how Rabin cryptosystem works?"*
   - `Feb/Mar 2022 Q5b (12M)`: *"Illustrate Rabin crypto system for encryption, decryption and key-generation algorithm."*
   - `Jan 2021 Q5c (10M)`: *"Explain the algorithm for key generation, encryption, decryption using Rabin cryptosystem."*
4. **Years Appeared:** `Jan 2021, Feb 2022, Sep 2022, Feb 2023, Feb 2025` (**5 / 9 papers — 4 of the last 5 papers!**)
5. **Marks Weightage:** `5–12` marks (`8.6M` avg)
6. **Recurrence:** `A = 5/9` papers | `B = 5` | `C = 2`
7. **Recency:** `4 / 5` recent papers (`2022–2025`)
8. **Diagram Requirement:** **`OPTIONAL / DRAW IF ASKED`** (`Feb 2023 Q6a` asks *"with diagram"*) — top half of [12_rabin_and_digital_signature.svg](file:///Users/ananda/Downloads/NSCL%20TARGET/diagrams/12_rabin_and_digital_signature.svg)
9. **Examiner Expectation:** Must state prime condition **$p, q \equiv 3 \pmod 4$**, `C = P^2 mod n`, **all 4 square-root steps (`a1, a2, b1, b2`) + Chinese Remainder Theorem (CRT)** yielding **4 plaintext candidates**, and how Bob resolves ambiguity (padding/redundancy).

#### Exam-Ready Answer
**Definition:** The **Rabin Cryptosystem** (Michael Rabin, 1979) is an asymmetric-key cryptosystem that acts as a variation of RSA with exponent **$e = 2$** ($C = P^2 \bmod n$), whose breaking security is **mathematically proven as hard as factoring $n = p \cdot q$**.

**1. Key Generation (Bob):**
1. Choose two large primes **$p$ and $q$ satisfying $p \equiv 3 \pmod 4$ and $q \equiv 3 \pmod 4$** *(Blum primes, allowing fast modular square roots)*.
2. Compute **$n = p \times q$**.
3. **Public Key:** $n$ | **Private Key:** $(p, q)$.

**2. Encryption (Alice):**
$$C = P^2 \bmod n \quad (0 \le P < n)$$

**3. Decryption via CRT (Bob — Produces 4 Possible Plaintexts):**
1. Find the two square roots of $C$ modulo $p$ and two modulo $q$:
   $$a_1 = +C^{\frac{p+1}{4}} \bmod p, \qquad a_2 = (p - a_1) \bmod p$$
   $$b_1 = +C^{\frac{q+1}{4}} \bmod q, \qquad b_2 = (q - b_1) \bmod q$$
2. Combine the 4 pairs $(a_i, b_j) \in \{(a_1,b_1),(a_1,b_2),(a_2,b_1),(a_2,b_2)\}$ using **Chinese Remainder Theorem (CRT)**:
   - Compute $u = q^{-1} \bmod p$ and $v = p^{-1} \bmod q$. *(Equivalently find $x, y$ via Extended Euclid such that $x \cdot p + y \cdot q = 1$.)*
   - Compute each candidate root:
     $$P = (a \cdot q \cdot u + b \cdot p \cdot v) \bmod n$$
3. **Resolving the 4-Way Ambiguity:** Because Rabin produces 4 roots ($P_1, P_2, P_3, P_4$), Alice embeds known **redundancy/padding** (e.g., repeating the last bits or fixed tag) before encryption so Bob uniquely picks the single valid plaintext.

**Quick Check (`p=23, q=7, P=24`):**
$n=161$; $C = 24^2 \bmod 161 = 576 \bmod 161 = \mathbf{93}$. $(p+1)/4 = 6$, $(q+1)/4 = 2 \implies a_1=1, a_2=22$; $b_1=4, b_2=3$. CRT gives **`{24, 45, 116, 137}`** $\implies$ Bob identifies valid plaintext **`24`**.

- **CRITICAL PDF / CODE ERRATA ALERTS:**
  1. Legacy site JS previously had a bug writing `23^-1 mod 7 = 5`; true inverse is **$23 \equiv 2 \pmod 7 \implies 2^{-1} \bmod 7 = \mathbf{4}$** ($2\times 4 = 8 \equiv 1$). Already verified in Python & Section 5!
  2. `m3 final .pdf` p121 prints `500 mod 189` as a typo for **`500 mod 589`** ($19\times 31 = 589$).
- **30-Second Revision:** `p,q ≡ 3 (mod 4)`, `Pub = n`, `Priv = (p,q)`, `C = P^2 mod n`, `a = ±C^((p+1)/4) mod p`, `b = ±C^((q+1)/4) mod q`, `4 CRT combos`, redundancy selects valid `P`.

---

## SECTION 3: TOP 5 TIER-2 BACKUP QUESTIONS (MODULES 1, 2 & 3)

*(Strictly NO duplicates with Top 10; balanced across M1, M2, M3 so you have complete backup questions inside any paper variant.)*

### Tier-2 #11 (Module 1, `GREEN`): ITU-T (X.800) Five Security Services & Eight Security Mechanisms
- **Exact PYQs:** `Dec 2018 Q1b (5M)`, `Dec 2019 Q1c (3M)`, `Jan 2020 Q1b (6M)`, `Jan 2021 Q1c (10M)`, `Feb 2022 Q1c (5M)`, `Sep 2022 Q2c (4M)` (**6 papers**)
- **When to Use:** If Part A / Module 1 Q1 replaces "Goals/Attacks" or adds a `5–10M` subpart on X.800.
- **Exam-Ready Answer:**
  - **5 X.800 Security Services:**
    1. **Data Confidentiality:** Protects transmitted data from passive disclosure (connection, connectionless, selective-field, traffic-flow).
    2. **Data Integrity:** Assures received data has not been modified, inserted, deleted, or replayed (with/without recovery).
    3. **Authentication:** Verifies communicating peer identity (single-message data-origin authentication & connection peer-entity authentication).
    4. **Non-Repudiation:** Prevents either sender or receiver from later denying transmission or receipt (origin & delivery proof).
    5. **Access Control:** Prevents unauthorized use of a resource (who can read/write/execute what).
  - **8 X.800 Security Mechanisms (`M1 FINAL.pdf` Slides 21–24):**
    1. **Encipherment** (encryption transforms data using key/algorithm — provides confidentiality/authentication).
    2. **Data Integrity** (appends check value/hash/MAC so receiver verifies zero tampering).
    3. **Digital Signature** (sender signs hash with private key; provides authentication, integrity, non-repudiation).
    4. **Authentication Exchange** (challenge-response handshakes verifying identity).
    5. **Traffic Padding** (inserts bogus bits/packets to defeat traffic analysis).
    6. **Routing Control** (routes data through physically trusted links/nodes).
    7. **Notarization** (trusted third party certifies date, origin, delivery to enforce non-repudiation).
    8. **Access Control** (passwords, ACLs, capabilities enforcing permissions).

### Tier-2 #12 (Module 3, `GREEN`): Merkle-Hellman Knapsack Cryptosystem (`inv_knapsackSum`)
- **Exact PYQs:** `Feb 2023 Q5b (6M)`, `Dec 2023 Q5c (8M)`, `Feb 2025 Q5b (10M)` (**ALL 3 MOST RECENT PAPERS: `2023–2025`!**)
- **When to Use:** Whenever Module 3 Q5 asks for `inv_knapsackSum` (`s=272`) or Knapsack public key + encryption (`{1,2,4,10,20,40}, m=110, n=31`).
- **Exam-Ready Answer:**
  - **Concept:** Converts an **easy superincreasing knapsack** $b = (b_1, b_2, \dots, b_k)$ where each $b_i > \sum_{j=1}^{i-1} b_j$ into a **hard public knapsack** $t_i = (n \cdot b_i) \bmod m$ using secret modulus $m > \sum b_i$ and multiplier $n$ with $\gcd(m, n) = 1$.
  - **Keys:** **Private Key** $= (b, m, n)$; **Public Key** $= t = (t_1, t_2, \dots, t_k)$.
  - **Encryption (`plaintext bits` $x_1 \dots x_k$):** $C = \sum_{i=1}^k x_i \cdot t_i$.
  - **Decryption:** Compute $s = (C \cdot n^{-1}) \bmod m$, then run **`inv_knapsackSum(b, s)` greedily from largest element $b_k$ down to $b_1$**: if $s \ge b_i$, set $x_i = 1$ and $s \leftarrow s - b_i$, else set $x_i = 0$.
  - **Erratum Note:** `m3 final .pdf` p99 titles this *"RSA Knapsack Algorithm"* — it is **Merkle-Hellman Knapsack** (not RSA). *(Full solved `Feb25` & `Feb23` numericals in Section 5.)*

### Tier-2 #13 (Module 2, `GREEN`): DES Weaknesses, Avalanche/Completeness & Multiple DES (`2-DES MitM, 3-DES EDE`)
- **Exact PYQs:** `Dec 2018 Q4a/b (10M)`, `Dec 2019 Q4c (5M)`, `Jan 2020 Q4b (6M)`, `Jan 2021 Q4b (8M)`, `Feb 2022 Q4c (9M)`, `Sep 2022 Q3c (5M)` & `Q4a/c (15M)`, `Feb 2023 Q4b (6M)`, `Dec 2023 Q4b (6M)` (**8 papers touch security/weaknesses/analysis**)
- **When to Use:** Whenever Q4 asks *"weaknesses / security issues / avalanche effect / S-box properties / attacks on block ciphers"*.
- **Exam-Ready Answer:**
  - **DES Weaknesses (`Dec 2019 Q4c`, `Jan 2020 Q4b`, `Feb 2023 Q4b`, `Dec 2023 Q4b`):**
    1. **Small 56-bit Key Space (`2^56` keys):** Vulnerable to modern exhaustive brute-force key search.
    2. **Weak Keys (4 keys):** All-0s, all-1s, alternating `0F/F0` make all 16 subkeys identical ($E_K(E_K(P)) = P$).
    3. **Semi-Weak Keys (6 pairs, 12 keys):** Encryption under $K_1$ equals decryption under $K_2$ ($E_{K_1}(E_{K_2}(P)) = P$).
    4. **Key Complement Property:** $E_{\overline{K}}(\overline{P}) = \overline{E_K(P)}$, halving brute-force work to $2^{55}$.
    5. **S-Box & Cryptanalytic Attacks:** Susceptible to **Differential Cryptanalysis** ($2^{47}$ chosen plaintexts) and **Linear Cryptanalysis** ($2^{43}$ known plaintexts); some minor S-box patterns/design rationale were initially classified.
  - **DES Properties (`Sep 2022 Q3c`, `Dec 2023 Q4b`):**
    - **Avalanche Effect:** Flipping 1 plaintext or key bit flips roughly **50% (~32/64)** of ciphertext bits (`m2 final.pdf Ex 6.7`: `29/64 = 45.31%`).
    - **Completeness:** Every ciphertext bit depends on all 64 plaintext bits and key bits.
  - **Multiple DES (`[09_des_key_schedule_and_3des.svg](file:///Users/ananda/Downloads/NSCL%20TARGET/diagrams/09_des_key_schedule_and_3des.svg)`):**
    - **Double DES (`2-DES`):** Uses $K_1, K_2$ (`112` key bits), $C = E_{K_2}(E_{K_1}(P))$, but broken by **Meet-in-the-Middle (MitM) Attack**: Eve precomputes $X = E_{K_1}(P)$ for all $2^{56}$ keys $K_1$, computes $Y = D_{K_2}(C)$ for $2^{56}$ keys $K_2$, and matches $X = Y$. Complexity drops from $2^{112}$ to **$2^{57}$** encryptions + $2^{56}$ memory!
    - **Triple DES (`3-DES EDE`):** **Encrypt–Decrypt–Encrypt** $C = E_{K_1}(D_{K_2}(E_{K_1}(P)))$ with 2 keys (**112-bit**) or 3 keys $K_1, K_2, K_3$ (**168-bit**); backward-compatible with single DES when $K_1=K_2=K_3$, raises effective security above MitM.

### Tier-2 #14 (Module 2, `GREEN`): Transposition Ciphers (Rail Fence, Keyed Permutation & Double Columnar)
- **Exact PYQs:** `Jan/Feb 2020 Q2c (8M)`, `Feb/Mar 2023 Q2b (6M)` & `Q2c (8M)`, `Dec 2023 Q2b (6M)` & `Q2c (8M)` (**3 recent full papers**, explicit opener of `23CS702` Module 2!)
- **When to Use:** Whenever Q2 or M2 asks for Keyed or Double Transposition on strings (`"enemy attacks tonight"`, `"meet me at night"`, `"attack at prataha kala"`, `"engineering college"`).
- **Exam-Ready Answer:**
  - **Keyless Transposition:** Rearranges character order without key table — **(1) Rail Fence** writes diagonally across $d$ rails and reads row-wise (`"HELLO WORLD", d=2 → HLOOL ELWRD`); **(2) Columnar Matrix** writes plaintext row-by-row into fixed columns and reads column-by-column (`"COMPUTER", 3 cols → CPEOURMT`).
  - **Keyed Transposition (Block Permutation):** Divides text into blocks of $m$ letters and permutes positions inside each block via key $K$ (`"MEET ME AT NOON", [2 4 1 3 5]`).
  - **Combined / Keyed Columnar & Double Transposition:** Write padded plaintext row-wise into $m$ columns, permute/read columns by key `[3 1 4 5 2]`, then apply the transformation **a second time** on the intermediate matrix (**Double Transposition**) to eliminate linear positional leaks.
  - **CRITICAL CONVENTION NOTE (`m2 final.pdf` p111–113 vs Forouzan Fig. 3.21):** Classroom PDF labels columns `3,1,4,5,2` and reads label `1,2,3,4,5` (`"enemy attacks tonight"` $\to$ `NTSGYCNZEAKIETTHMAOT`), whereas Forouzan reads columns in source-position order `[3,1,4,5,2]` (`ETTHEAKIMAOTYCNZNTSG`). **Always write which rule you follow!** *(Both verified in Section 5.)*

### Tier-2 #15 (Module 3, `GREEN`): Symmetric vs Asymmetric-Key Cryptography & Trapdoor One-Way Function
- **Exact PYQs:** `Dec 2018 Q5a (5M)`, `Dec 2019 Q5c (4M)`, `Jan/Feb 2020 Q5c (8M)`, `Jan 2021 Q5b (2M)`, `Feb/Mar 2022 Q6a (10M)` (**5 distinct papers**; explicit start of `23CS702` M3!)
- **When to Use:** Quick `4–10M` M3 theory subparts asking difference table or *"important facts of asymmetric cryptosystem with neat diagram"*.
- **Exam-Ready Answer:**
  - **Trapdoor One-Way Function:** A function $y = f(x)$ that is **easy to compute** forward for everyone (`C = M^e mod n`), **computationally infeasible to invert** without secret extra information (**the trapdoor**, i.e., primes $p, q$ or $d$), yet **easy to invert** when the trapdoor is known ($M = C^d \bmod n$).

| Property | Symmetric-Key (Private) | Asymmetric-Key (Public) |
| :--- | :--- | :--- |
| **Keys Used** | **1 shared secret key** for Enc & Dec | **2 mathematically related keys**: `PU` (public), `PR` (private) |
| **Key Distribution** | Needs secure out-of-band channel (`n(n−1)/2` keys) | Public key sent openly (`2n` keys for $n$ users) |
| **Speed & Purpose** | Very fast (bitwise/bytewise); bulk data encryption (`AES, DES`) | Much slower (big integer math); key exchange, digital signatures (`RSA, Rabin`) |
| **Main Risk** | Shared key compromise exposes both parties | Larger keys required (`2048–4096` bits) vs `128–256` bits |

---

## SECTION 4: COMPLETE MODULE 4 PREPARATION (INFORMATION TECHNOLOGY ACT, 2000)

> **Syllabus Verification (`NSCL NEW SYLLBUS.pdf` — `23CS702`):** Module 4 covers **ONLY The Information Technology Act, 2000 (as amended in 2008)** across **all 14 syllabus headings** below. Unlike old `22CS702`, general *Cyberspace/IPR/Emerging Trends* (`Feb 2025 Q7a, Q7b`) are **removed from `23CS702`**. Source basis: `Module_4_IT_Act final.pdf` (11 pages), `IT_Act.ppt`, and verified Indian statutory sections.

### 4.1 Aim, Objectives & Scope of the IT Act (`Sections 1 & 75` | `Jan21 Q7a, Feb22 Q7a, Sep22 Q7a`)
- **Enactment:** Enacted in 2000, commenced **17 October 2000**; major **IT (Amendment) Act, 2008** came into force on **27 October 2009**; based on the **UNCITRAL Model Law on Electronic Commerce (1996)**.
- **Aim & Objectives:**
  1. Give **legal recognition** to electronic records and e-commerce transactions (electronic data interchange replaces paper).
  2. Grant **legal recognition to digital/electronic signatures** to authenticate online documents and contracts (`e-contracts`).
  3. Enable **e-governance** (electronic filing of forms, applications, licences, and payments in Government departments).
  4. Authorize organizations and banks to **retain records/books of account in electronic form**.
  5. Define and penalize **cybercrimes** and **cyber contraventions**, protect privacy/sensitive data, and update older laws (`IPC`, `Evidence Act`, `RBI Act`, `Bankers' Books Evidence Act`).
- **Scope (`Section 1(2)` & `Section 75`):**
  - Extends to the **whole of India**.
  - Covers electronic records, digital/electronic signatures, e-commerce, e-governance, intermediaries, and cyber offences.
  - **Extra-territorial reach (`Sec 75`):** Applies even to offences committed **outside India** by any person if the act involves a **computer, computer system, or network located in India**.
- **Documents Excluded (`First Schedule` — Act does NOT apply to):**
  1. **Negotiable instruments** (other than a **cheque**).
  2. **Power of attorney**.
  3. **Trust deed**.
  4. **Will** / testamentary disposition.
  5. **Contracts for sale/conveyance of immovable property** (land/buildings).

### 4.2 Major Concepts & Definitions (`Section 2` | `5-Mark Q3`)

| Term (`Sec 2`) | Clear Exam Definition |
| :--- | :--- |
| **Computer** | An electronic, magnetic, optical, or high-speed data-processing device performing logical, arithmetic, and memory functions. |
| **Data** | Representation of information, knowledge, facts, or concepts prepared/stored in a computer system or network. |
| **Electronic Record** | Data, image, or sound stored, received, or sent in an electronic form or microfilm. |
| **Digital Signature** | Authentication of an electronic record by a subscriber using an asymmetric cryptosystem and hash function (`Sec 3`). |
| **Originator** | Person who sends, generates, stores, or transmits an electronic message (not an intermediary). |
| **Addressee** | Person intended by the originator to receive the electronic record. |
| **Subscriber** | A person in whose name a Digital Signature Certificate (DSC) is issued. |
| **Certifying Authority (CA)** | A person granted a licence by the Controller under `Sec 24` to issue Digital Signature Certificates. |
| **Controller (CCA)** | Controller of Certifying Authorities appointed by the Central Government (`Sec 17`) to supervise CAs. |
| **Intermediary** | Any person who on behalf of another receives, stores, or transmits electronic records or provides services w.r.t. that record (ISPs, websites, social media, search engines, payment portals). |

### 4.3 Important Provisions (`Sections 3, 3A, 4, 5, 6, 10A` | `Dec19 Q8a, Jan21 Q7b, Feb22 Q7b`)
- **Section 3 — Authentication of Electronic Records:** Any subscriber may authenticate an electronic record by affixing their **digital signature** using asymmetric cryptography + hash function (`public key` of subscriber verifies it).
- **Section 3A — Electronic Signature:** Recognizes other reliable electronic signature techniques (e.g., Aadhaar eSign) notified by Central Government (`2008` amendment).
- **Section 4 — Legal Recognition of Electronic Records:** Where law requires info in writing/typewritten/printed form, an **electronic form** accessible for subsequent reference satisfies the law.
- **Section 5 — Legal Recognition of Electronic Signatures:** Where law requires a physical signature, an **electronic/digital signature** affixed as prescribed is legally valid.
- **Section 6 — Use of Electronic Records & Signatures in Government:** Authorizes Government offices/agencies to accept online filing, issue licences/permits, and make/receive payments electronically.
- **Section 10A — Validity of Contracts Formed Through Electronic Means:** An e-contract (offer and acceptance expressed electronically) shall not be deemed unenforceable merely because electronic means were used *(added in 2008)*.

### 4.4 Attribution, Acknowledgement & Dispatch of Electronic Records (`Sections 11–13` | `Feb22 Q8a`)
1. **Attribution (`Section 11`):** An electronic record is attributed to the **originator** if sent by:
   - (a) the originator personally, OR
   - (b) a person authorized to act on behalf of the originator, OR
   - (c) an information system programmed by/on behalf of the originator to operate automatically.
2. **Acknowledgement of Receipt (`Section 12`):**
   - If originator has not agreed on a specific form, acknowledgement may be via any automated/manual communication or conduct by addressee showing receipt.
   - If the originator **stipulates** that the record is binding only upon receipt of acknowledgement, it has **no legal effect until that acknowledgement is received**.
3. **Time and Place of Dispatch & Receipt (`Section 13`):**
   - **Dispatch time:** Occurs when the electronic record **enters a computer resource outside the control of the originator**.
   - **Receipt time:** Occurs when the record enters the **designated computer resource** of the addressee (or when retrieved by addressee if non-designated resource was used / none designated).
   - **Place:** Deemed dispatched from **originator's place of business** and received at **addressee's place of business** (habitual residence if no business place).

### 4.5 Secure Electronic Records, Secure Digital Signatures & Working (`Sections 14–16` | `Dec18 Q8a(i), 5-Mark Q5, 10-Mark Q2 & Q9`)
- **Section 14 — Secure Electronic Record:** An electronic record protected by a prescribed **security procedure** from a specific point in time up to verification is deemed a *secure electronic record*.
- **Section 15 — Secure Electronic/Digital Signature:** A signature is **secure** if at the time of affixing:
  1. The signature creation data (`private key`) is **unique to and under the exclusive control** of the subscriber; and
  2. Any **alteration** to the electronic signature or the underlying electronic record after signing is **detectable**.
- **Section 16 — Security Procedures & Practices:** Central Government prescribes security procedures keeping in view commercial circumstances, transaction nature, and prevailing technological standards.
- **How a Digital Signature Works (`Module_4_IT_Act final.pdf` p5 & `[12_rabin_and_digital_signature.svg](file:///Users/ananda/Downloads/NSCL%20TARGET/diagrams/12_rabin_and_digital_signature.svg)`):**
  1. Sender passes message $M$ through a **hash function** to get digest $H_1$.
  2. Sender encrypts/signs $H_1$ with sender's **private key** $\to$ Digital Signature; sends `(M, Signature)`.
  3. Receiver decrypts Signature with sender's **public key** to recover $H_1$, computes fresh hash $H_2 = \text{Hash}(M')$, and checks **$H_1 == H_2$** (proves integrity, authenticity, and non-repudiation).

### 4.6 Regulation of Certifying Authorities (`Sections 17–34` | `Dec18 Q8a(ii), Feb25 Q8a, 10-Mark Q3`)
- **Section 17 — Appointment of Controller (CCA):** Central Government appoints the **Controller of Certifying Authorities** (plus Deputy/Assistant Controllers).
- **Section 18 — Functions of Controller:**
  1. Exercise supervision over activities of **Certifying Authorities (CAs)**;
  2. **Certify public keys** of CAs;
  3. Lay down **standards**, security procedures, and employee qualifications for CAs;
  4. Specify **terms/conditions** of CA business, accounts, audits, and subscriber dealings;
  5. **Resolve conflicts of interest** between CAs and subscribers;
  6. Maintain a **public database/repository** of every CA's disclosure record (`Sec 20: Controller as repository`).
- **Key CA Licensing & Compliance Sections (`Sec 21–34`):**
  - **Sec 21:** Only a **licensed CA** may issue Digital Signature Certificates (applies to Controller).
  - **Sec 24:** Controller may **grant or reject** a CA licence application after inquiry.
  - **Sec 25:** Controller may **suspend or revoke** a CA's licence for false statements, violation of conditions/standards, or Act contraventions (after opportunity of hearing).
  - **Sec 30–34:** CA must use **secure hardware/software/procedures** free from intrusion (`Sec 30`), comply with the Act (`Sec 31`), **display its licence** conspicuously (`Sec 32`), surrender suspended/revoked licence (`Sec 33`), and maintain public disclosure statements (`Sec 34`).

### 4.7 Digital Signature Certificates (`DSC`, `Sections 35–39` | `Dec19 Q8b, Feb22 Q8b(ii), 10-Mark Q4`)
- **What is a DSC?** An electronic credential issued by a licensed CA binding a **subscriber's identity to their public key** (contains subscriber name, public key, serial number, validity/expiry dates, CA name, and CA signature).
- **Issue (`Sec 35`):** Subscriber applies to a licensed CA with fee & identity verification; CA issues DSC once satisfied.
- **Representations on Issue (`Sec 36`):** CA certifies Act compliance, accuracy of all facts verified by CA, and that subscriber's public/private keys form a functioning pair.
- **Suspension (`Sec 37`):** CA may **temporarily suspend** a DSC on request by subscriber/authorized person, or if in public interest *(no suspension > 15 days without giving subscriber a chance to be heard)*.
- **Revocation (`Sec 38`):** CA **permanently cancels** a DSC on request, **upon death of subscriber**, dissolution/winding-up of firm/company, or if a material fact is false / key pair compromised / subscriber insolvency.
- **Notice of Suspension/Revocation (`Sec 39`):** CA must **immediately publish** notice in its specified repository.

### 4.8 Duties of Subscribers (`Sections 40–42` | `Dec19 Q8c, Jan21 Q8b, Feb22 Q7c, Sep22 Q8a, Feb25 Q8b`)
1. **Generate Key Pair (`Sec 40`):** Generate the public–private key pair securely using the prescribed cryptosystem.
2. **Verify & Accept DSC (`Sec 41`):** Acceptance occurs when subscriber publishes/authorizes publication of DSC; subscriber certifies all personal statements in the DSC are true and subscriber rightfully holds the private key.
3. **Exercise Reasonable Care for Private Key (`Sec 42`):** Take **all reasonable care** to retain exclusive control over the private key and prevent unauthorized disclosure.
4. **Prompt Notification of Compromise:** If the private key is lost, stolen, or compromised, **immediately communicate** the compromise to the **Certifying Authority** — the **subscriber remains liable for misuse until the CA is notified**.

### 4.9 Penalties and Adjudication (`Sections 43–47` | `Jan21 Q8a, Feb22 Q8b(i), Sep22 Q8a, 10-Mark Q5`)

| Section | Subject | Legal Rule & Liability (Classroom Notes + Verified Statute Note) |
| :--- | :--- | :--- |
| **Sec 43** | Penalty & compensation for damage to computer/system | Unauthorized access, downloading/copying data, introducing virus/contaminant, damaging data, disrupting/denying access, or charging services to another's account $\to$ liable to **pay damages by way of compensation** to the affected person. *(Note: pre-2008 IT_Act.ppt mentioned `₹1 crore` limit; the **2008 Amendment removed the ₹1 crore statutory cap**.)* |
| **Sec 43A** | Failure to protect sensitive personal data (SPDI) | A **body corporate** possessing/handling sensitive personal data that is **negligent in maintaining reasonable security practices** causing wrongful loss/gain is **liable to pay compensation**. *(Omitted/superseded for personal data once DPDP Act provisions commence; tested under IT Act syllabus!)* |
| **Sec 44** | Failure to furnish info/return/report | Up to `₹1,50,000` for failure to file document/return; `₹5,000/day` for delay in filing; `₹10,000/day` for failure to maintain books/records. |
| **Sec 45** | Residuary penalty | Contravention of any rule/regulation where no separate penalty is fixed $\to$ compensation/penalty up to **`₹25,000`**. |
| **Sec 46** | **Power to Adjudicate (`Adjudicating Officer`)** | Central Govt appoints an **Adjudicating Officer** (not below Director rank in State/Central Govt IT dept) holding **civil-court powers** (`CPC/CrPC 345,346`) to inquire into Sec 43–45 claims **up to ₹5 crore** *(claims > ₹5 crore lie before competent civil court)*. |
| **Sec 47** | Factors considered by Adjudicating Officer | (a) Amount of **unfair gain/advantage**, (b) Amount of **loss caused** to any person, and (c) **Repetitive nature** of the default. |

### 4.10 The Cyber Regulations Appellate Tribunal (`Sections 48–64` | `Sep22 Q8b, 10-Mark Q6`)
- **Establishment & Role (`Sec 48, 57`):** Established to hear **appeals against orders of the Controller (CCA) or an Adjudicating Officer**. *(Important 2017 update noted in `Module_4_IT_Act final.pdf`: via **Finance Act, 2017**, Cyber Appellate Tribunal's functions were **merged into TDSAT** — Telecom Disputes Settlement and Appellate Tribunal!)*
- **Composition & Powers (`Sec 49, 58`):** Consisted of a Chairperson and Members; **not bound solely by rigid CPC procedure** (guided by principles of natural justice), vested with **civil-court powers** (summoning witnesses, requiring documents/evidence, issuing commissions).
- **Limitation / Appeal Timelines (`Sec 57, 62`):**
  - Appeal from Controller/Adjudicating Officer to **Tribunal (`CRAT/TDSAT`)**: within **45 days** from receipt of order *(delay condonable for sufficient cause)*.
  - Further appeal from Tribunal order to **High Court (`Sec 62`)**: within **60 days** on any question of fact or law.

### 4.11 Cyber Offences Under the IT Act (`Sections 65–74` | `Dec18 Q8b, Sep22 Q7b, 10-Mark Q7`)

| Section | Offence | Punishment (`Module_4_IT_Act final.pdf` + Verified Statute) |
| :--- | :--- | :--- |
| **Sec 65** | **Tampering with computer source documents** (knowingly concealing/destroying/altering required source code) | Up to **3 years imprisonment**, or **₹2 lakh fine**, or both |
| **Sec 66** | **Computer-related offences** (doing any Sec 43 act *dishonestly or fraudulently*) | Up to **3 years imprisonment**, or **₹5 lakh fine**, or both |
| **Sec 66A** | *(Offensive messages — STRUCK DOWN)* | **Declared unconstitutional & struck down by Supreme Court in *Shreya Singhal v. Union of India* (2015)** |
| **Sec 66B** | Dishonestly receiving **stolen computer resource/communication device** | Up to **3 years**, or **₹1 lakh**, or both |
| **Sec 66C** | **Identity theft** (fraudulently using another person's electronic signature, password, or unique ID) | Up to **3 years AND fine up to ₹1 lakh** *(Phishing violation example!)* |
| **Sec 66D** | **Cheating by personation** using computer resource/device | Up to **3 years AND fine up to ₹1 lakh** |
| **Sec 66E** | **Violation of privacy** (capturing/transmitting private-area image without consent) | Up to **3 years**, or **₹2 lakh**, or both |
| **Sec 66F** | **Cyber terrorism** (denial/unauthorized access/contaminant threatening India's unity, integrity, security, or critical info infrastructure) | **Imprisonment up to Life** |
| **Sec 67** | Publishing/transmitting **obscene material** in electronic form | 1st conviction: **3 years + ₹5 lakh** *(subsequent: 5 years + ₹10 lakh)* |
| **Sec 67A** | Publishing/transmitting **sexually explicit act** material | 1st conviction: **5 years + ₹10 lakh** *(subsequent: 7 years + ₹10 lakh)* |
| **Sec 67B** | **Child sexually abusive/explicit material (CSAM)** | 1st conviction: **5 years + ₹10 lakh** *(subsequent: 7 years + ₹10 lakh)* |
| **Sec 69** | Government power to **intercept, monitor, or decrypt** info in interest of sovereignty/defence/public order | Non-compliance by intermediary/person: **up to 7 years + fine** |
| **Sec 70** | **Protected Systems** (Critical Information Infrastructure) | Unauthorized access/attempt: **up to 10 years + fine** |
| **Sec 71** | **Penalty for misrepresentation** / suppressing material fact to Controller or CA *(`Dec 2018 Q8b(ii)` typo "misinterpretation"!)* | Up to **2 years**, or **₹1 lakh**, or both |
| **Sec 72** | **Breach of confidentiality and privacy** (disclosing secured info without consent) | Up to **2 years**, or **₹1 lakh**, or both |
| **Sec 74** | **Publication of false/fraudulent DSC** for unlawful purpose | Up to **2 years**, or **₹1 lakh**, or both |

*(Case Study Tip — `Sep 2022 Q7b` "Phishing Attack": Phishing steals login credentials/PINs [`Sec 66C` Identity Theft] by impersonating a legitimate bank [`Sec 66D` Cheating by Personation], violates subscriber's duty to safeguard private credentials [`Sec 42`] and triggers DSC revocation [`Sec 38`] / fraudulent DSC penalties [`Sec 73/74`].)*

### 4.12 Network Service Providers (Intermediaries) Exemption (`Section 79` | `5-Mark Q8, 10-Mark Q8`)
**Rule:** Under **Section 79**, an **intermediary** (ISP, web host, social media platform, search engine) is **NOT liable** for any third-party information, data, or communication link made available or hosted by it **provided ALL 6 statutory conditions hold**:
1. **Conduit/Storage Role Only:** Its function is limited to providing access to a communication system or temporary storage/hosting.
2. **Does Not Initiate Transmission:** It does not start the user's message.
3. **Does Not Select Receiver:** It does not choose who receives the transmission.
4. **Does Not Select or Modify Info:** It does not alter the content contained in the transmission.
5. **Due Diligence:** It observes due diligence and guidelines prescribed by the Central Government (IT Intermediary Guidelines).
6. **No Conspiracy & Prompt Takedown:** Immunity is **lost** if the intermediary conspired/abetted the unlawful act, OR fails to **expeditiously remove/disable access** upon receiving actual knowledge / court order / appropriate Government notification.

### 4.13 Miscellaneous Provisions (`Sections 77A, 78, 80, 81, 85, 87`)
- **Section 77A — Compounding of Offences:** Offences punishable up to **3 years imprisonment** may be compounded/settled by a court of competent jurisdiction (except repeat offences or offences affecting socio-economic conditions/women/children).
- **Section 78 — Power to Investigate Offences:** Notwithstanding `CrPC`, a police officer **not below the rank of Inspector** shall investigate any offence under the IT Act.
- **Section 80 — Power of Police Officer & Other Officers to Enter/Search/Arrest:** Any police officer **not below Deputy Superintendent of Police (DSP)** (or authorized Central/State officer) may enter any **public place**, search, and arrest without warrant any person reasonably suspected of having committed an offence under this Act.
- **Section 81 — Act to Have Overriding Effect:** IT Act provisions override anything inconsistent in any other law *(proviso preserves Copyright Act, 1957 & Patents Act, 1970 rights)*.
- **Section 85 — Offences by Companies:** Every person in charge of and responsible to a company at the time of contravention is deemed guilty alongside the company (unless proved offence happened without knowledge or despite due diligence).
- **Section 87 — Power of Central Government to Make Rules:** Authorizes Central Government to frame rules via notification for carrying out provisions of the Act.

> **100% Coverage Check on `Module_4_IT_Act final.pdf` p11 Question Bank:** Every single one of the **9 Five-Mark Qs** (`4.1`–`4.9`, `4.12`) and **9 Ten-Mark Qs** (`4.1` Aims+Scope, `4.5` Secure Records+DS Working, `4.6` CCA/CA, `4.7` DSC, `4.9` Penalties/Adj, `4.10` Tribunal, `4.11` Offences, `4.12` Sec 79, `4.5` DS Diagram) is fully answered above!

---

## SECTION 5: MUST SOLVE NUMERICAL QUESTIONS (ALL VERIFIED STEP-BY-STEP)

> **Golden Exam Rule:** All arithmetic below was **independently checked by Python** (`dec(enc(M)) == M`). Keep an `A=0..Z=25` strip in the top margin of your rough sheet (`A0 B1 C2 D3 E4 F5 G6 H7 I8 J9 K10 L11 M12 N13 O14 P15 Q16 R17 S18 T19 U20 V21 W22 X23 Y24 Z25`).

### Method 1: Negative Modulo & Extended Euclidean Algorithm (`Feb25 Q1b`, `Dec23 Q1b`, `Feb23 Q1b`, `Jan20 Q1c`, `Sep22 Q1c`)
- **Negative Modulo Rule:** For $a < 0$, keep adding $n$ (or use $a = q\cdot n + r$ with $0 \le r < n$). *Check:* $-255 \bmod 11$: $-255 = (-24)\times 11 + \mathbf{9} \implies \mathbf{9}$.
- **Solved PYQ 1A (`Feb/Mar 2025 Q1b, 10M`):** Find $\gcd(2740, 1760)$ and $s, t$.
  - $r_1=2740, r_2=1760, s_1=1, s_2=0, t_1=0, t_2=1$:
    1. $q=1, r=980, s=1, t=-1$
    2. $q=1, r=780, s=-1, t=2$
    3. $q=1, r=200, s=2, t=-3$
    4. $q=3, r=180, s=-7, t=11$
    5. $q=1, r=20, s=9, t=-14$
    6. $q=9, r=0, s=-88, t=137$ $\to$ **Stop ($r_2=0$)**.
  - **Answer:** $\gcd(2740, 1760) = \mathbf{20}$, $s = \mathbf{9}$, $t = \mathbf{-14}$.
  - **Check:** $9(2740) + (-14)(1760) = 24660 - 24640 = \mathbf{20}$ ✓.
- **Solved PYQ 1B (`Dec 2023 Q1b, 10M`):** `gcd(24140, 16762)`:
  - Quotients & remainders: `1→7378`, `2→2006`, `3→1360`, `1→646`, `2→68`, `9→34`, `2→0`.
  - **Answer:** $\gcd = \mathbf{34}$, $s = \mathbf{-234}$, $t = \mathbf{337}$. **Check:** $(-234)(24140) + 337(16762) = -5648760 + 5648794 = \mathbf{34}$ ✓.
- **Solved PYQ 1C (`Feb 2023 Q1b, 6M`):** `gcd(1398, 324)`:
  - `1398 = 4(324)+102`, `324 = 3(102)+18`, `102 = 5(18)+12`, `18 = 1(12)+6`, `12 = 2(6)+0`.
  - **Answer:** $\gcd = \mathbf{6}$, $s = \mathbf{-19}$, $t = \mathbf{82}$. **Check:** $(-19)(1398) + 82(324) = -26562 + 26568 = \mathbf{6}$ ✓.
- **Solved PYQ 1D (`Sep 2022 Q1c, 4M`):** `gcd(99, 78)`:
  - `99 = 1(78)+21`, `78 = 3(21)+15`, `21 = 1(15)+6`, `15 = 2(6)+3`, `6 = 2(3)+0` $\implies$ **Answer:** $\gcd = \mathbf{3}$ ($s=-11, t=14$). **Check:** $-11(99)+14(78) = -1089+1092 = \mathbf{3}$ ✓.
- **Quick Inverse Needed Repeatedly (`M1`):** $7^{-1} \bmod 26$: Run Euclid on $(26, 7)$: `q=3,r=5,t=-3`; `q=1,r=2,t=4`; `q=2,r=1,t=-11`; `q=2,r=0`. Output $t = -11 \equiv 15 \pmod{26}$! **Check:** $7 \times 15 = 105 = 4(26) + 1 \implies \mathbf{15}$ ✓.

### Method 2: Additive, Multiplicative, Affine & Autokey Ciphers (`Dec18, Dec19, Jan20, Dec23, Feb25, M1`)
- **PYQ 2A (`Feb 2025 Q2a` & `Dec 2018 Q2a`): Additive `"hello"`, $k = 15$:**
  - `h(7)+15 = 22(W)`, `e(4)+15 = 19(T)`, `l(11)+15 = 26≡0(A)`, `l(11)+15 = 0(A)`, `o(14)+15 = 29≡3(D)`.
  - **Ciphertext:** **`WTAAD`**. **Decrypt check:** `(C - 15) mod 26` $\to$ `hello` ✓.
- **PYQ 2B (`Jan 2020 Q2b`): Additive `"MALNAD"`, key = `C` (`k = 2`):**
  - `M(12)+2=O(14)`, `A(0)+2=C(2)`, `L(11)+2=N(13)`, `N(13)+2=P(15)`, `A(0)+2=C(2)`, `D(3)+2=F(5)` $\to$ **`OCNPCF`** ✓.
- **PYQ 2C (`Dec 2019 Q2a`): Multiplicative `"hello"`, $k = 7$ ($\gcd(7,26)=1$):**
  - `h(7)×7=49≡23(X)`, `e(4)×7=28≡2(C)`, `l(11)×7=77≡25(Z)`, `l(11)×7=25(Z)`, `o(14)×7=98≡20(U)`.
  - **Ciphertext:** **`XCZZU`** ✓.
- **PYQ 2D (`Dec 2023 Q2a`): Multiplicative DECRYPT `"UVACLYFZLJBYL"`, $k = 7$:**
  - Find $k^{-1} = 7^{-1} \bmod 26 = \mathbf{15}$. Compute $P = (C \times 15) \bmod 26$:
    `U(20)×15=300≡14(o)`, `V(21)×15=315≡3(d)`, `A(0)→a`, `C(2)→30≡4(e)`, `L(11)→165≡9(j)`, `Y(24)→360≡22(w)`, `F(5)→75≡23(x)`, `Z(25)→375≡11(l)`, `L→j`, `J(9)→135≡5(f)`, `B(1)→15(p)`, `Y→w`, `L→j`.
  - **Plaintext:** **`odaejwxljfpwj`** *(exact literal result for the ciphertext printed on the exam sheet!)*
- **Classroom Drill (`M1 FINAL.pdf` Slides 135 & 155): Affine & Autokey:**
  - **Affine (`HELLO`, $k_1=7, k_2=2$):** $C = (7P + 2) \bmod 26 \to$ **`ZEBBW`**. Decrypt: $P = 15(C - 2) \bmod 26 \to$ `HELLO` ✓.
  - **Autokey (`WORLD`, $k_0 = D = 3$):** Keystream $= (D=3, W=22, O=14, R=17, L=11)$. Sum $\bmod 26$: `22+3=25(Z)`, `14+22=10(K)`, `17+14=5(F)`, `11+17=2(C)`, `3+11=14(O)` $\to$ **`ZKFCO`** ✓.

### Method 3: Playfair Cipher (`Sep 2022 Q2b, 8M` + `M1` rule)
- **Solved PYQ (`Sep 2022 Q2b`): `P = "PAY MORE MONEY"`, Keyword = `MONARCHY`:**
  1. **Build `5×5` Grid (`I/J` share cell):**
     `M O N A R` / `C H Y B D` / `E F G I/J K` / `L P Q S T` / `U V W X Z`
  2. **Prepare Digraphs (remove spaces, insert `X` between doubles, pad odd end with `Z`/`X`):**
     `PA YM OR EM ON EY` *(even 12 letters, no repeated pairs).*
  3. **Apply Rules (Same row → right; Same col → down; Rect → same row, swap col):**
     - `PA` (`P=(3,1), A=(0,3)` → Rect): `P→(3,3)=S`, `A→(0,1)=O` $\implies$ **`SO`**
     - `YM` (`Y=(1,2), M=(0,0)` → Rect): `Y→(1,0)=C`, `M→(0,2)=N` $\implies$ **`CN`**
     - `OR` (`O=(0,1), R=(0,4)` → **Same row 0**, shift right): `O→N`, `R→M` $\implies$ **`NM`**
     - `EM` (`E=(2,0), M=(0,0)` → **Same col 0**, shift down): `E→L`, `M→C` $\implies$ **`LC`**
     - `ON` (`O=(0,1), N=(0,2)` → **Same row 0**, shift right): `O→N`, `N→A` $\implies$ **`NA`**
     - `EY` (`E=(2,0), Y=(1,2)` → Rect): `E→(2,2)=G`, `Y→(1,0)=C` $\implies$ **`GC`**
  - **Ciphertext:** **`SOCNNMLCNAGC`** ✓.

### Method 4: Hill Cipher (`Dec 2019 Q2b, 12M` + `M1 2×2`)
- **Solved PYQ (`Dec 2019 Q2b`): Plaintext = `"HCT"`, Key = `"GYBNQKURP"` (`3×3`):**
  1. Fill key matrix $K$ row-by-row: $G(6),Y(24),B(1)$;\; $N(13),Q(16),K(10)$;\; $U(20),R(17),P(15)$. Plaintext $H(7),C(2),T(19)$.
  2. **Column-Vector Convention ($C = K P \bmod 26$, `M1 FINAL.pdf`):**
     - $C_1 = (6\cdot 7 + 24\cdot 2 + 1\cdot 19) \bmod 26 = 109 \bmod 26 = \mathbf{5\,(F)}$
     - $C_2 = (13\cdot 7 + 16\cdot 2 + 10\cdot 19) \bmod 26 = 313 \bmod 26 = \mathbf{1\,(B)}$
     - $C_3 = (20\cdot 7 + 17\cdot 2 + 15\cdot 19) \bmod 26 = 459 \bmod 26 = \mathbf{17\,(R)}$
     - **Ciphertext (`M1` convention):** **`FBR`** *(under row-vector $P K \bmod 26$, it is **`GDA`**)*.
  3. **Decryption Formula (`3×3` inverse):**
     - Find $\det(K) \bmod 26$: $6(16\cdot 15 - 10\cdot 17) - 24(13\cdot 15 - 10\cdot 20) + 1(13\cdot 17 - 16\cdot 20) = 6(70) - 24(-5) + 1(-99) = 441 \equiv \mathbf{25 \equiv -1 \pmod{26}}$.
     - Since $\det(K) \equiv -1$, $(\det K)^{-1} \equiv \mathbf{-1 \equiv 25 \pmod{26}}$! Compute $K^{-1} = (\det K)^{-1} \cdot \text{adj}(K) \bmod 26 = [[8,5,10],[21,8,21],[21,12,8]]$; multiply $K^{-1} C \bmod 26$ to recover **`HCT`** (`[7, 2, 19]`) ✓.
- **Classroom Drill (`M1 FINAL.pdf` Slide 174+, `2×2` `"attack"`):** $K = [[2,3],[3,6]]$ ($\det = 12-9 = 3$; $3^{-1}\bmod 26 = 9$). Pairs `AT`, `TA`, `CK` with $C = K P \bmod 26$ yield **`FKMFIO`**; decrypt via $K^{-1} = 9 \cdot [[6,-3],[-3,2]] \bmod 26 = [[2,25],[25,18]]$ back to `ATTACK` ✓.

### Method 5: Transposition Ciphers (`Jan 2020 Q2c`, `Feb 2023 Q2b/c`, `Dec 2023 Q2b/c`)
- **Solved PYQ 5A (`Jan 2020 Q2c`, `Feb 2023 Q2c`): Double Transposition on `"enemy attacks tonight"` (`20` chars padded with `Z`: `ENEMYATTACKSTONIGHTZ`), Key = `[3 1 4 5 2]`:**
  - Write `4×5` matrix row-by-row: Row1=`ENEMY`, Row2=`ATTAC`, Row3=`KSTON`, Row4=`IGHTZ`. Columns are Col1=`EAKI`, Col2=`NTSG`, Col3=`ETTH`, Col4=`MAOT`, Col5=`YCNZ`.
  - **Under Textbook / Source-Index Order (`Forouzan Fig 3.21` — read Col 3, 1, 4, 5, 2):**
    - Pass 1 Ciphertext $= \text{Col }3\text{, }1\text{, }4\text{, }5\text{, }2 = \mathbf{ETTHEAKIMAOTYCNZNTSG}$.
    - Pass 2 (rewrite Pass 1 row-wise into `4×5`: `ETTHE` / `AKIMA` / `OTYCN` / `ZNTSG`, apply same `[3 1 4 5 2]`): $\to$ **`TIYTEAOZHMCSEANGTKTN`**.
  - **Under Classroom PDF Label-Order (`m2 final.pdf p111–113` — label cols `3,1,4,5,2` and read labels `1→5`):**
    - Label `1`=Col2 (`NTSG`), `2`=Col5 (`YCNZ`), `3`=Col1 (`EAKI`), `4`=Col3 (`ETTH`), `5`=Col4 (`MAOT`) $\implies$ Pass 1 = **`NTSGYCNZEAKIETTHMAOT`**; Pass 2 = **`TNIMYATTNCKHSZEAGETO`**. *(Write 1 line stating which rule you follow — both yield full marks!)*
- **Solved PYQ 5B (`Dec 2023 Q2c`): Double Transposition `"attack at prataha kala"` (`20` chars `ATTACKATPRATAHAKALAZ`), Key = `[3 1 4 5 2]`:**
  - `4×5` matrix: `ATTAC` / `KATPR` / `ATAHA` / `KALAZ`.
  - **Forouzan Source-Index Order:** Pass 1 = **`TTALAKAKAPHACRAZTATA`**, Pass 2 = **`AKCATKHZLARTAPAATAAT`** ✓.
  - **Classroom PDF Label-Order:** Pass 1 = **`TATACRAZAKAKTTALAPHA`**, Pass 2 = **`AAKACKAATRALTZTPAATH`** ✓.
- **Solved PYQ 5C (`Feb 2023 Q2b`): `"engineering college"` (`18` chars → pad 2 `Z`s = `20` chars `ENGINEERINGCOLLEGEZZ`), Key `[4 3 1 5 2]`:**
  - Source-index read Col `4,3,1,5,2` $\to$ **`IGENNIRENELOGLCZEEZG`** ✓.

### Method 6: Block Cipher Security, Padding, `32×24` D-Box & DES 16-Bit `IP/FP` (`Jan20, Feb22, Feb23, Dec23`)
- **PYQ 6A (`Feb 2022 Q3a, 6M`):** Padding bits for `100` ASCII chars (`8` bits each) in a `64`-bit block cipher:
  - Total bits $= 100 \times 8 = 800$ bits. $800 = 12 \times 64 + 32$ $\implies$ Remainder $= 32$ bits $\implies$ **Padding required $= 64 - 32 = \mathbf{32\text{ bits}}$** *(if standard "always pad at least 1 block when exact multiple" wasn't triggered since $800 \bmod 64 \ne 0$)*.
- **PYQ 6B (`Jan 2020 Q3a, Feb 2023 Q3a, 6M`):** $n = 64$, `10` ones in ciphertext:
  1. **(Substitution Cipher):** Eve must test all $64$-bit strings because substitution preserves neither Hamming weight nor bit positions $\implies$ **$2^{64} = 18,446,744,073,709,551,616$ tests**.
  2. **(Transposition Cipher):** Plaintext also has exactly `10` ones and `54` zeros, so Eve only checks permutations of `10` ones in `64` positions $\implies$ **$\binom{64}{10} = \frac{64!}{10!\,54!} = \mathbf{151,473,214,816}$ tests** *(much weaker!)*.
- **PYQ 6C (`Jan 2020 Q3c, Dec 2023 Q3b`):** `32 × 24` Compression D-Box blocking inputs `(7, 8, 9, 15, 16, 23, 24, 25)` *(note `Dec23` omits `9` — write whichever blocked list the question prints!)*:
  - List all numbers `1..32` **except** the `8` blocked positions (`24` remaining numbers in a neat `6×4` table). For `Jan 2020`: `[1,2,3,4,5,6, 10,11,12,13,14, 17,18,19,20,21,22, 26,27,28,29,30,31,32]`.
- **PYQ 6D (`Dec 2023 Q4a, 8M`):** 16-bit `IP = {14,10,6,2, 16,12,8,4, 13,9,5,1, 15,11,7,3}`, Input $= \mathbf{1100\;1101\;1010\;0110}$:
  - Index input bits `1..16`: `(1:1, 2:1, 3:0, 4:0, 5:1, 6:1, 7:0, 8:1, 9:1, 10:0, 11:1, 12:0, 13:0, 14:1, 15:1, 16:0)`.
  - Read positions listed in `IP`: `[b14,b10,b6,b2, b16,b12,b8,b4, b13,b9,b5,b1, b15,b11,b7,b3]` $\to$ **`1011 0010 0111 1100`**.
  - Derive **Final Permutation `FP = IP^{-1}`** (where did original bit `1..16` go in `IP`?): `1→pos12`, `2→pos4`, `3→pos16`, ... $\implies$ `FP = {12,4,16,8, 11,3,15,7, 10,2,14,6, 9,1,13,5}`.
  - Apply `FP` to `1011 0010 0111 1100` $\to$ recovers exact input **`1100 1101 1010 0110`** ✓.

### Method 7: AES Transformations (`Sep 2022 Q5c`, `Dec 2023 Q5b`, `M3 PDF p29–43`)
- **Solved PYQ 7A (`Dec 2023 Q5b` / `m3 final .pdf p29–41`):** Compute first output byte (and column) of `MixColumns` on column **`[87, 6E, 46, A6]^T`**:
  - Row 1 of MixColumns matrix = `[02, 03, 01, 01]`:
    - `02 · 87` (`1000 0111`): shift left `0000 1110` (`0E`); MSB was `1`, so XOR `0x1B` (`0001 1011`) $\to$ `0001 0101` = **`0x15`**.
    - `03 · 6E` = `(02 · 6E) ⊕ 6E`: `6E` (`0110 1110`, MSB=`0`) shifted left $= \mathbf{0xDC}$; XOR `0x6E` $\to$ `0xB2`.
    - `01 · 46 = 0x46`; `01 · A6 = 0xA6`.
    - Total Row 1 XOR: `0x15 ⊕ 0xB2 ⊕ 0x46 ⊕ 0xA6 =` **`0x47`** ✓.
  - Repeating for Rows 2–4 yields full column **`[47, 37, 94, ED]^T`** ✓ *(and standard Forouzan column `[DB, 13, 53, 45]^T → [8E, 4D, A1, BC]^T` ✓)*.
- **SubBytes Example (`Sep 2022 Q5c`):** State byte `0xEA` $\to$ Row `E`, Col `A` in AES S-Box = **`0x87`**; `0x04` $\to$ **`0xF2`**; `0x53` $\to$ **`0xED`**.

### Method 8: RSA Solved PYQs (`Feb25`, `Feb23`, `Sep22/Jan21`, `Dec19`, `Dec18`, `M3 PDF p52`)

| Exam / Source | Given $(p, q, e, M)$ | $n$ | $\phi(n)$ | Chosen $e$ & Found $d$ | Encrypt $C = M^e \bmod n$ | Decrypt Check $M = C^d \bmod n$ |
| :--- | :--- | :---: | :---: | :--- | :--- | :--- |
| **Feb/Mar 2025 Q6a** | $p=7, q=11, M=5$ | `77` | `60` | $e=7,\; d=\mathbf{43}$ ($7\cdot 43=301\equiv 1$) | $5^7 \bmod 77 = \mathbf{47}$ | $47^{43} \bmod 77 = \mathbf{5}$ ✓ |
| **Sep 22 Q6a / Jan 21 Q5a** | $p=17, q=11, e=7, M=88$ | `187` | `160` | $e=7,\; d=\mathbf{23}$ ($7\cdot 23=161\equiv 1$) | $88^7 \bmod 187 = \mathbf{11}$ | $11^{23} \bmod 187 = \mathbf{88}$ ✓ |
| **Dec 2019 Q5b** | $p=11, q=3, M=5$ | `33` | `20` | $e=3,\; d=\mathbf{7}$ ($3\cdot 7=21\equiv 1$) | $5^3 = 125 \bmod 33 = \mathbf{26}$ | $26^7 \bmod 33 = \mathbf{5}$ ✓ |
| **Feb 2023 Q5c** | $P=3, Q=11, m=2$ | `33` | `20` | $e=3,\; d=\mathbf{7}$ | $2^3 \bmod 33 = \mathbf{8}$ | $8^7 \bmod 33 = \mathbf{2}$ ✓ |
| **Dec 2018 Q5b** | $P=5, q=11, M=18$ | `55` | `40` | $e=3,\; d=\mathbf{27}$ ($3\cdot 27=81\equiv 1$) | $18^3 \bmod 55 = \mathbf{2}$ | $2^{27} \bmod 55 = \mathbf{18}$ ✓ |
| **M3 PDF p52–77** | $p=5, q=11, e=13, M=20$ | `55` | `40` | $e=13,\; d=\mathbf{37}$ ($13\cdot 37=481\equiv 1$) | $20^{13} \bmod 55 = \mathbf{25}$ | $25^{37} \bmod 55 = \mathbf{20}$ ✓ |

- **Simplest Repeatable Fast Power Method (Show on Paper):** Express exponent in binary / powers of 2 (`Jan 21`: $88^7 \equiv 88^1 \cdot 88^2 \cdot 88^4 \pmod{187}$: $88^2 = 7744 \equiv 77$, $88^4 \equiv 77^2 = 5929 \equiv 132$, $88\cdot 77\cdot 132 \equiv 894432 \bmod 187 = \mathbf{11}$!).

### Method 9: Merkle-Hellman Knapsack (`Feb 2025 Q5b`, `Dec 2023 Q5c`, `Feb 2023 Q5b`)
- **PYQ 9A (`Feb 2025 Q5b` & `Dec 2023 Q5c`, `inv_knapsackSum`):** Given $a = (17, 25, 46, 94, 201, 400)$, $s = 272$. Scan from right ($i=6 \to 1$):
  1. $400 > 272 \implies x_6 = \mathbf{0}$ (rem `272`)
  2. $201 \le 272 \implies x_5 = \mathbf{1}$ (rem $272 - 201 = \mathbf{71}$)
  3. $94 > 71 \implies x_4 = \mathbf{0}$ (rem `71`)
  4. $46 \le 71 \implies x_3 = \mathbf{1}$ (rem $71 - 46 = \mathbf{25}$)
  5. $25 \le 25 \implies x_2 = \mathbf{1}$ (rem $25 - 25 = \mathbf{0}$)
  6. $17 > 0 \implies x_1 = \mathbf{0}$
  - **Answer:** $x = \mathbf{(0, 1, 1, 0, 1, 0)}$. **Check:** $25 + 46 + 201 = \mathbf{272}$ ✓.
- **PYQ 9B (`Feb 2023 Q5b` & `M3 PDF p99–112`):** Private key $b = (1, 2, 4, 10, 20, 40)$, $m = 110$, $n = 31$, `PT = 100100111100101110`:
  1. **Public Key $t_i = (b_i \times 31) \bmod 110$:** `(31, 62, 124≡14, 310≡90, 620≡70, 1240≡30)` $\implies t = \mathbf{\{31, 62, 14, 90, 70, 30\}}$.
  2. **Split 18-bit PT into 6-bit blocks & Encrypt ($C = \sum x_i t_i$):**
     - `100100` $\to 31 + 90 = \mathbf{121}$
     - `111100` $\to 31 + 62 + 14 + 90 = \mathbf{197}$
     - `101110` $\to 31 + 14 + 90 + 70 = \mathbf{205}$
     - **Ciphertext:** **`(121, 197, 205)`**.
  3. **Decrypt Verification (`inv(31) mod 110 = 71`):**
     - $s_1 = 121\times 71 \bmod 110 = \mathbf{11} = 10+1 \to \mathbf{100100}$; $s_2 = 197\times 71 \bmod 110 = \mathbf{17} \to \mathbf{111100}$; $s_3 = 205\times 71 \bmod 110 = \mathbf{35} \to \mathbf{101110}$ ✓.

### Method 10: Rabin Cryptosystem Numericals (Classroom `p=19, q=31, P=89` & Drill `p=23, q=7, P=24`)
- **Solved Drill 10A (`p=23, q=7, P=24`):**
  1. $n = 23\times 7 = \mathbf{161}$. Note $23, 7 \equiv 3 \pmod 4$. **Encrypt:** $C = 24^2 \bmod 161 = 576 \bmod 161 = \mathbf{93}$.
  2. **Roots mod $p, q$:**
     - $a_1 = 93^{(23+1)/4} \bmod 23 = 93^6 \equiv 1^6 = \mathbf{1}$; $a_2 = 23 - 1 = \mathbf{22}$.
     - $b_1 = 93^{(7+1)/4} \bmod 7 = 93^2 \equiv 2^2 = \mathbf{4}$; $b_2 = 7 - 4 = \mathbf{3}$.
  3. **CRT (`q^-1 mod p = 7^-1 mod 23 = 10` since $70=3\times 23+1$; `p^-1 mod q = 23^-1 mod 7 = 2^-1 mod 7 = 4`):**
     - Formula: $P = (a \cdot 7 \cdot 10 + b \cdot 23 \cdot 4) \bmod 161 = (70a + 92b) \bmod 161$:
       - `(1, 4)`: $70 + 368 = 438 \bmod 161 = \mathbf{116}$
       - `(1, 3)`: $70 + 276 = 346 \bmod 161 = \mathbf{24}$ ✓ **(Valid Plaintext!)**
       - `(22, 4)`: $1540 + 368 = 1908 \bmod 161 = \mathbf{137}$
       - `(22, 3)`: $1540 + 276 = 1816 \bmod 161 = \mathbf{45}$
- **Solved Classroom Example 10B (`m3 final .pdf p113–128`: `p=19, q=31, m=89 ('Y')`):**
  - $n = 589$, $C = 89^2 \bmod 589 = \mathbf{264}$.
  - $a_1 = 264^5 \bmod 19 = \mathbf{6}, a_2 = \mathbf{13}$; $b_1 = 264^8 \bmod 31 = \mathbf{4}, b_2 = \mathbf{27}$.
  - Extended Euclid gives $(-13)(19) + 8(31) = 1$ ($\implies 31^{-1}\bmod 19 = 8,\; 19^{-1}\bmod 31 = -13\equiv 18$).
  - 4 CRT roots: **`{89, 120, 469, 500}`** $\implies$ `89` ✓.

---

## SECTION 6: NUMERICAL QUESTIONS TO SKIP TONIGHT

| Skip Candidate | Source Reference | Exact Evidence-Based Reason to Skip Tonight |
| :--- | :--- | :--- |
| **Hill `4×4` Matrix Inverse (`Gauss-Jordan mod 26`)** | `Hill.pdf` (`"CODE IS READY"`, 8p) | **0/9 PYQs** ever asked `4×4` Hill (`Dec 19 Q2b` was `3×3 "HCT"` and `M1 FINAL.pdf` teaches `2×2`/`3×3`). Manual `4×4` mod-26 Gaussian elimination wastes `25–30` mins and causes fatal sign mistakes. |
| **Full 16-Round DES 64-Bit Hex Trace** | `m2 final.pdf` Ex 6.5 (p185–188) | **0/9 PYQs** ask all 16 rounds numerically (`Dec23 Q4a` only asks 16-bit `IP/FP`). Know only `IP`, `F(R,K)`, and `S1` lookup. |
| **Full 10-Round AES State Trace** | `m3 final .pdf` | **0/9 PYQs** ask 10 full rounds numerically (`Dec23 Q5b` asks 1 `MixColumns` col; `Sep22 Q5c` asks `SubBytes`). |
| **Full Differential / Linear Cryptanalysis 3-Bit Toy Key-Recovery Math** | `m2 final.pdf` p146–171 | PYQs (`Feb22 Q4c`) ask only **short notes (`3M`)** defining the two attacks — learn the 4-line concept (`ΔP → ΔC` chosen plaintext vs linear bit equations `known plaintext`), NOT multi-page `3-bit` brute tables. |
| **Repetitive Redundant Euclid / RSA Drills** | Multiple duplicate drills | Do **1 clean problem per formula** tonight; skip solving 5 identical Euclid or 6 identical RSA problems once your modular arithmetic passes self-check. |
| **Out-of-Syllabus `IDEA / Blowfish` Round Arithmetic & Standalone Trial Division / Primality** | `Jan20 Q4a, Jan21 Q4c, Feb23 Q4c, Dec18 Q5c` | Removed in `23CS702` (`NSCL NEW SYLLBUS.pdf`). Zero ROI for tomorrow. |

---

## SECTION 7: DIAGRAMS THAT MUST BE DRAWN

*(All 12 SVGs in `diagrams/` were re-rendered to PNGs and visually inspected with zero text overlaps or XML errors.)*

### A. `MUST DRAW` Diagrams (Practice Redrawing Blank-Page in Morning Block)

| Diagram Topic | Trigger Question Wording | Verified Reference SVG | Key Labels Examiners Grade |
| :--- | :--- | :--- | :--- |
| **1. Taxonomy of Security Goals (CIA + Attacks)** | *"taxonomy of security goals"*, *"goals w.r.t. attacks"* (`Dec19, Jan21, Feb22, Feb25`) | [01_cia_security_goals.svg](file:///Users/ananda/Downloads/NSCL%20TARGET/diagrams/01_cia_security_goals.svg) | **Confidentiality, Integrity, Availability** boxes + mapped Passive/Active attacks underneath. |
| **2. Attack Classification Tree (Non-Crypt + Cryptanalysis)** | *"different security attacks with neat diagram"*, *"cryptanalysis diagram"* (`Feb22 Q1b, Feb23 Q1c`) | [02_security_attacks_taxonomy.svg](file:///Users/ananda/Downloads/NSCL%20TARGET/diagrams/02_security_attacks_taxonomy.svg) | Passive vs Active boxes + `COA → KPA → CPA → CCA` escalation chain. |
| **3. Two-Round Feistel Final Design** | *"final design of Feistel cipher with two rounds"* (`Dec18 Q3a, Dec19 Q3b, Feb22 Q3c`) | [07_feistel_two_round.svg](file:///Users/ananda/Downloads/NSCL%20TARGET/diagrams/07_feistel_two_round.svg) | `L0, R0 → XOR + f(R0,K1) → Swapper → f(R1,K2) →` **NO final swap!** $\to L_2, R_2$. |
| **4. Two-Round Non-Feistel Product Cipher** | *"simple product cipher with two rounds and three transformations"* (`Feb23 Q3c, Dec23 Q3c, Feb25 Q3b`) | [06_sp_product_cipher_2round.svg](file:///Users/ananda/Downloads/NSCL%20TARGET/diagrams/06_sp_product_cipher_2round.svg) | `8-bit PT → Round 1 (Key Mix ⊕ K1 → 4×S-Boxes → Straight P-Box) → Round 2 → 8-bit CT`. |
| **5. DES General Structure & Function `F(R, K)`** | *"structure of DES"*, *"DES algorithm"*, *"sections of DES function"* (`Dec19 Q4a, Jan21 Q4a, Sep22 Q3a`) | [08_des_structure_and_f.svg](file:///Users/ananda/Downloads/NSCL%20TARGET/diagrams/08_des_structure_and_f.svg) | `64b → IP → 16 Rounds + KeyGen(K1..K16) → Swap → FP` AND `Exp(32→48) → ⊕K_i → 8×S-Box(6→4) → P-Box(32)`. |
| **6. AES General Encryption Structure & State Matrix** | *"general block diagram / each round of AES"*, *"block-to-state"* (`Dec19 Q5a, Feb22 Q5a, Dec23 Q5a, Feb25 Q5a`) | [10_aes_structure_and_state.svg](file:///Users/ananda/Downloads/NSCL%20TARGET/diagrams/10_aes_structure_and_state.svg) | Pre-round `AddRoundKey(K0)` $\to$ `Nr−1` full 4-transform rounds $\to$ Final round (**NO `MixColumns`**) + `4×4` column-major State box. |
| **7. Asymmetric Key / RSA General Diagram** | *"important facts of asymmetric key with neat diagram"*, *"RSA with neat diagram"* (`Jan20 Q5c, Feb22 Q6a, Dec23 Q6a`) | [11_asymmetric_trapdoor_and_rsa.svg](file:///Users/ananda/Downloads/NSCL%20TARGET/diagrams/11_asymmetric_trapdoor_and_rsa.svg) | Alice `PU_Bob {e,n} → C=M^e mod n` $\to$ Bob `PR_Bob {d,n} → M=C^d mod n` + Key Generation box. |

### B. `OPTIONAL` Diagrams (Draw ONLY if Explicitly Asked or Extra Time Remains)
- **General Symmetric-Key Cipher Model** (`Jan20 Q2a, Feb22 Q2b`): [03_symmetric_cipher_general.svg](file:///Users/ananda/Downloads/NSCL%20TARGET/diagrams/03_symmetric_cipher_general.svg) (`Alice → E_K → C → D_K → Bob` with shared key `K`).
- **Playfair `5×5` Grid & Double Transposition Table** (`Sep22 Q2b, Feb23/Dec23 Q2c`): [04_playfair_and_transposition.svg](file:///Users/ananda/Downloads/NSCL%20TARGET/diagrams/04_playfair_and_transposition.svg) — *Inspection Note:* when drawing Double Transposition in exam, apply the key permutation **twice** (the SVG shows Pass 1 result `ETTHEAKIMAOTYCNZNTSG`; Pass 2 produces `TIYTEAOZHMCSEANGTKTN`).
- **3-Bit Substitution (`3×8→8!→8×3`) & Three D-Box Types (`Straight/Comp/Exp`)**: [05_3bit_sub_and_dboxes.svg](file:///Users/ananda/Downloads/NSCL%20TARGET/diagrams/05_3bit_sub_and_dboxes.svg) — draw when `Jan21 Q3a/b`, `Feb23 Q3b`, or `Dec23 Q3a` appears.
- **DES Key Schedule (`PC-1/Shift/PC-2`) & `2-DES MitM / 3-DES EDE`**: [09_des_key_schedule_and_3des.svg](file:///Users/ananda/Downloads/NSCL%20TARGET/diagrams/09_des_key_schedule_and_3des.svg) — draw for `Dec18 Q3b`, `Feb25 Q4a`, or Multiple DES questions.
- **Rabin Cryptosystem & IT Act Digital Signature Hash Flow**: [12_rabin_and_digital_signature.svg](file:///Users/ananda/Downloads/NSCL%20TARGET/diagrams/12_rabin_and_digital_signature.svg) — draw Digital Signature flow **only** if Q asks *"how digital signature works"* (`10-Mark Q9`), or Rabin flow for `Feb23 Q6a`.

### C. `DO NOT DRAW` (Save Paper & Time — Write Tables / Algorithms Instead)
- Extended Euclidean Algorithm (`Dec19/Jan20/Feb23/Dec23/Feb25`) $\to$ draw **text table**, not flowcharts.
- Classical Cipher formulas (Additive, Multiplicative, Affine, Vigenère, Knapsack) $\to$ write **step-by-step equations**, not diagrams.
- Most Module 4 IT Act statutory questions (`Objectives, Scope, Duties, Penalties, Sec 79`) $\to$ use **numbered bullet headings & tables** *(no flowcharts unless Q asks DS working)*.
- **DO NOT DRAW ANY `RED DOT` DIAGRAMS** (`PGP packets`, `SSL Handshake`, `IPSec AH/ESP`, `MIME`, `Blowfish`, `IDEA`).

---

## SECTION 8: FORMULAS AND QUICK MEMORY SHEET (1-PAGE LAST-HOUR RECAP)

**1. Alphabet Index & Mod-26 Multiplicative Inverses ($\mathbb{Z}_{26}^*$):**
- `A0 B1 C2 D3 E4 F5 G6 H7 I8 J9 K10 L11 M12 N13 O14 P15 Q16 R17 S18 T19 U20 V21 W22 X23 Y24 Z25`
- Inverse pairs `(k, k^-1) mod 26`: `(1,1)`, **`(3,9)`**, `(5,21)`, **`(7,15)`**, `(9,3)`, `(11,19)`, `(15,7)`, `(17,23)`, `(19,11)`, `(21,5)`, `(23,17)`, `(25,25)` (`12` valid keys; even numbers & `13` have NO inverse!).

**2. Module 1 Equations:**
- **Extended Euclid:** $q=\lfloor r_1/r_2\rfloor,\; r=r_1-qr_2,\; s=s_1-qs_2,\; t=t_1-qt_2$. Stop $r_2=0 \implies \gcd=r_1$, check $s_1a + t_1b = \gcd$.
- **Additive:** $C=(P+k)\bmod 26$, $P=(C-k)\bmod 26$.
- **Multiplicative:** $C=(P\cdot k)\bmod 26$, $P=(C\cdot k^{-1})\bmod 26$.
- **Affine:** $C=(P\cdot k_1+k_2)\bmod 26$, $P=((C-k_2)\cdot k_1^{-1})\bmod 26$.
- **Hill:** $C = K P \bmod 26$ (col) / $P K \bmod 26$ (row); `2×2` $K^{-1} = (\det K)^{-1}\begin{bmatrix}d & -b\\ -c & a\end{bmatrix}\bmod 26$.

**3. Module 2 Numbers & Rules:**
- **Padding:** $\text{pad} = (B - (\text{msg\_bits} \bmod B)) \bmod B$ *(for $800\text{ bits}, B=64 \implies 32\text{ bits}$)*.
- **Trial & Error (`n=64, 10 ones`):** Substitution $= 2^{64}$; Transposition $= \binom{64}{10}$.
- **DES Numbers:** `64-bit block` | `64→56-bit key` (`PC-1` drops `8,16..64`) | `16 rounds` | `48-bit K_i` | Left shifts = **`1` bit** in rounds **`1, 2, 9, 16`**, **`2` bits** otherwise (total `28`) | `F`: `Exp(32→48) → ⊕K_i → 8×S-Box(6→4) [outer=row, mid4=col] → Straight P(32)` | `2-DES MitM`: $2^{57}$ ops instead of $2^{112}$ | `3-DES EDE`: `K1,K2,K1 (112b)` / `K1,K2,K3 (168b)`.

**4. Module 3 Numbers & Formulas:**
- **AES:** Always `128-bit` (`4×4` col-major State) | Keys: `128→10`, `192→12`, `256→14` rounds | Round = `SubBytes → ShiftRows (0,1,2,3) → MixColumns (skip in final round) → AddRoundKey` | $\text{GF}(2^8)$ reduction: **`0x1B`** ($x^8+x^4+x^3+x+1$).
- **RSA:** $n=pq$, $\phi(n)=(p-1)(q-1)$, $\gcd(e,\phi)=1$, $ed\equiv 1\pmod{\phi}$, $PU=\{e,n\}$, $PR=\{d,n\}$, $C=M^e\bmod n$, $M=C^d\bmod n$.
- **Rabin:** $p,q\equiv 3\pmod 4$, $n=pq$, $C=P^2\bmod n$, $a=\pm C^{(p+1)/4}\bmod p$, $b=\pm C^{(q+1)/4}\bmod q$, $4$ CRT roots.
- **Knapsack:** Public $t_i = n b_i \bmod m$ ($m > \sum b_i$, $\gcd(n,m)=1$); $C=\sum x_i t_i$; Decrypt $s = C n^{-1}\bmod m$, greedy subtract from $b_k \to b_1$.

**5. Module 4 Quick Section Triggers (`IT Act, 2000`):**
`1(2)/75` Scope/Extra-territorial | `2` Definitions | `3/3A` Digital/Electronic Sig | `4/5/6/10A` Legal recognition & e-contracts | `11–13` Attribution, Ack, Dispatch | `14–16` Secure record/sig | `17–34` CCA & CAs (`18` CCA funcs, `21/24/25` licence, `30` secure sys) | `35–39` DSC (issue, suspend `37`, revoke `38`, publish `39`) | `40–42` Subscriber duties (`42` guard private key + report loss!) | `43/43A/44/45/46/47` Penalties & Adjudicating Officer (up to `₹5 Cr` Sec 46) | `48–64` CRAT (`→ TDSAT`; `45d` Tribunal, `60d` High Court `Sec 62`) | `65` Source code (`3y/₹2L`) | `66` Fraud (`3y/₹5L`) | `66A` *Struck down 2015* | `66B` (`3y/₹1L`) | `66C/66D` (`3y & ₹1L`) | `66E` (`3y/₹2L`) | `66F` Cyber terrorism (**Life**) | `67/67A/67B` (`3y+₹5L` / `5y+₹10L`) | `69` Intercept | `70` Protected sys (`10y`) | `71` Misrep (`2y/₹1L`) | `72` Confidentiality (`2y/₹1L`) | `74` False DSC (`2y/₹1L`) | **`79` Intermediary Safe-Harbour (6 rules)** | `77A` Compound | `78` Inspector+ | `80` DSP+ | `81` Override | `85` Company | `87` Govt rules.

---

## SECTION 9: LAST-MINUTE EXAMINATION STRATEGY (REALISTIC `80+` / `40+` PATH)

1. **Verified Paper Structure & Selection Rule:**
   - All recent `18CS703/19CS703/20CS703` papers give **8 questions (2 per Module)** and state: **"Answer any FIVE full questions — compulsory TWO questions in Module-1 and choosing at least ONE from Module-2, Module-3 and Module-4."**
   - Always check the front instruction line on tomorrow's `23CS702` paper (`SEE 50 Marks` vs `100 Marks` scaled to 50) before starting: pick **all 5 questions in the first 10 minutes** (`Q1 + Q2` from M1 + cleanest `1` each from M2, M3, M4 — choosing whichever module offers the 5th cleanest high-scoring numerical!).
2. **Realistic `80+ / 100` (`40+ / 50`) Scoring Pathway (No Promises — Risk-Minimized Targets):**
   - **Module 1 Q1 (Theory + Euclid):** Attack classification + Goals + X.800 + Extended Euclid numerical $\implies$ **Target `16–19 / 20`**.
   - **Module 1 Q2 (Cipher Numericals):** Additive/Multiplicative/Playfair/Hill + Symmetric Model $\implies$ **Target `16–18 / 20`** *(verify decryption back when time allows!)*.
   - **Module 2 Q3 or Q4:** Pick **whichever has DES Structure/`F` + 2-Round Feistel/SP + Components/D-box** (`Q3` in `Feb22, Feb23, Dec23, Feb25` was cleaner and faster than `Q4` when `Q4` held old `Blowfish/IDEA`!) $\implies$ **Target `16–18 / 20`**.
   - **Module 3 Q5 or Q6:** Pick **whichever has AES + Knapsack** OR **RSA + Rabin** (or both if your M2 fifth option looks trickier!) $\implies$ **Target `16–19 / 20`**.
   - **Module 4 Q7 or Q8:** IT Act statutory answers with exact **Section Numbers, Fines/Years, and 1-line Examples** $\implies$ **Target `17–19 / 20`**.
   - **Total Achievable Band:** **`81 – 93 / 100`** *(equivalent **`40.5 – 46.5 / 50`**)*.
3. **Exam-Hall Execution Discipline:**
   - Allocate **`30 minutes max` per 20-mark question** (`5 × 30 = 150 min`), keeping **`10 min` start** to read & pick cleanly and **`20 min` end** to verify mod arithmetic, draw neat borders/labels on every diagram, underline key terms/section numbers, and **draw diagonal cross lines across all blank pages** (explicitly printed rule #3 on every MCE exam paper!).
   - In every numerical: **(1) Write the formula, (2) Write `A=0..Z=25` / intermediate steps, (3) Box the final result, (4) Run a 15-second reverse check** (`s*a + t*b = gcd`, `M = C^d mod n`, `x_i` sum $= s$).

---

## SECTION 10: VERIFIED TOPICS TO SKIP BECAUSE OUTSIDE `23CS702` SYLLABUS

Based on direct comparison between **`23CS702` (`NSCL NEW SYLLBUS.pdf`)** vs legacy **`22CS702` (`NSCL SYLLABUS.pdf`)**, **`CS703/18CS703/19CS703/20CS703`** PYQs, and unrelated Downloads files:

### A. Confirmed `RED DOT` — DO NOT STUDY TONIGHT (Outside `23CS702` Syllabus)
1. **PGP (Pretty Good Privacy — Packet format, Algorithms, Services):** Appeared in `Dec18 Q6a`, `Dec19 Q6a`, `Jan20 Q6c`, `Jan21 Q6c`, `Feb23 Q6b`, `Dec23 Q6b` (was Part C Module 3/4 in older 5-module/Part-D network-security schemes; **absent from `23CS702`**).
2. **SSL / TLS (Architecture, Services, Handshake, 6 Key-Exchange Methods):** Appeared in `Dec18 Q7a`, `Dec19 Q6b`, `Jan20 Q6b`, `Jan21 Q6a`, `Feb23 Q6c`, `Dec23 Q6c` (**absent from `23CS702`**).
3. **IPSec (AH/ESP, Transport vs Tunnel Mode, Security Association, Anti-Replay):** Appeared in `Dec18 Q7b`, `Dec19 Q7a/b/c`, `Jan21 Q6b` (**absent from `23CS702`**).
4. **MIME / S-MIME Headers & Content-Transfer Encoding:** Appeared in `Dec18 Q6b`, `Jan20 Q6a` (**absent from `23CS702`**).
5. **Blowfish Block Cipher (`Round structure, Key scheduling`):** Appeared in `Jan20 Q4a`, `Dec23 Q4c`, `Feb25 Q4b` (explicitly listed in `22CS702` Module 3; **explicitly removed in `23CS702`**).
6. **IDEA & CAST Block Ciphers:** Appeared in `Jan21 Q4c`, `Feb23 Q4c` (explicitly listed in `22CS702` Module 3; **explicitly removed in `23CS702`**).
7. **Intellectual Property Rights (IPR) & Emerging Trends of Cyber Law / Cyberspace Policy:** Appeared in `Feb25 Q7a, Q7b` (`22CS702` Module 4 opener; **explicitly removed in `23CS702` Module 4**).
8. **Old `CS703` Math & Self-Study Components (`22CS702` explicitly states *"Self-Study Component — Not included in SEE"*):** Algebraic Groups & Rings (`Dec18 Q2c`), Factorization / Trial Division Method (`Dec18 Q5c`), Standalone Primality Testing, `GF(2^n)` Galois Field proofs (only know the single `0x1B` AES MixColumns rule!), and Standalone Matrices/Linear Congruence beyond Hill/Euclid.
9. **Unrelated File Warning:** `/Users/ananda/Downloads/Module 1 question bank.pdf` is **`Data Science (23CS772) Question Bank – Module 1`** — completely unrelated to `23CS702`! Ignore it.

### B. `AMBER` Topics (Not worth dedicated study blocks — `60-second` safety awareness only)
- **Stream vs Block Ciphers (`Dec18 Q2b, Sep22 Q4b`):** Listed in `22CS702` M2, omitted by name in `23CS702` M2. Just remember 1 sentence: *Stream ciphers encrypt 1 bit/byte at a time using a keystream (`Vernam/OTP, RC4`); Block ciphers encrypt fixed $n$-bit blocks at a time (`DES, AES`)*.
- **Steganography (`Dec23 Q1c`, 4M):** Subsumed under M1 `"Techniques"` — 1 line: *hides existence of secret message inside cover text/image (LSB replacement)*.
- **Network Security Model (`Sep22 Q2a`, 8M):** Generic Stallings model (`Message → Transform(Secret) → Secure Msg → Channel → Opposing Threat/TTP`) — takes 30 seconds to recall.
- **DES S-Box Design Criteria (`Dec18 Q4a`, `Jan21 Q4b`, `Dec23 Q4b`):** Part of M2 `DES Analysis` — 3 points: *Non-linearity, no linear combination, avalanche (changing 1 input bit flips ≥2 output bits)*.

---

### Document Integrity & Verification Summary
- **Files Created/Modified:** Created only [NSCL_23CS702_DEC7_80PLUS_FINAL_PACK.md](file:///Users/ananda/Downloads/NSCL%20TARGET/NSCL_23CS702_DEC7_80PLUS_FINAL_PACK.md). Website files (`index.html`, `js/`, `data/`, `css/`) untouched.
- **Every PYQ, Statutory Section, Math Check, Erratum, and Diagram Link** was directly verified against workspace files (`NSCL NEW SYLLBUS.pdf`, `NSCL SYLLABUS.pdf`, `pyq_page_01..09.png`, `M1 FINAL.pdf`, `Hill.pdf`, `m2 final.pdf`, `m3 final .pdf`, `Module_4_IT_Act final.pdf`, `IT_Act.ppt`, `diagrams/01..12.svg`) and Python verification runs.
