# A2. Quantitative Aptitude (30 Marks)

> **Goal:** 30 me se 25+ | Formulas roz 10 min revise karo
> Square (1–30), Cube (1–15), Table (1–20) yaad hone chahiye

---

## 1. Number System

| Type | Definition | Example |
|---|---|---|
| Natural (N) | 1, 2, 3 ... | |
| Whole (W) | 0, 1, 2 ... | |
| Integers (Z) | ... −2, −1, 0, 1, 2 ... | |
| Rational (Q) | p/q, q ≠ 0 | 3/4, 0.333... |
| Irrational | p/q form me nahi | √2, π |
| Prime | sirf 1 aur khud se divisible | 2, 3, 5, 7, 11 |
| Composite | 2 se zyada factors | 4, 6, 8, 9 |

- **2 = sabse chhota aur ekmatra even prime**; 1 na prime hai na composite
- 1–100 me **25 primes** hain
- Co-prime: HCF = 1 (e.g., 8, 15)

**Divisibility rules:**
| By | Rule |
|---|---|
| 2 | Last digit even |
| 3 | Digits ka sum 3 se divisible |
| 4 | Last 2 digits 4 se divisible |
| 5 | Last digit 0 ya 5 |
| 6 | 2 aur 3 dono |
| 8 | Last 3 digits 8 se divisible |
| 9 | Digits ka sum 9 se divisible |
| 11 | (Odd places ka sum − even places ka sum) = 0 ya 11 ka multiple |

- **Number of factors:** N = aᵖ × bᵠ × cʳ → factors = (p+1)(q+1)(r+1)
  - 72 = 2³ × 3² → (3+1)(2+1) = **12 factors**
- **Unit digit cyclicity:** 2 → (2,4,8,6), 3 → (3,9,7,1), 7 → (7,9,3,1), 8 → (8,4,2,6); 0,1,5,6 → same; 4 → (4,6), 9 → (9,1)
  - 7⁹⁵ unit digit → 95 mod 4 = 3 → 3rd in cycle = **3**
- **Remainder:** (a × b) mod n = [(a mod n) × (b mod n)] mod n

---

## 2. LCM and HCF

- **HCF × LCM = Product of two numbers** (sirf do numbers ke liye)
- HCF of fractions = HCF of numerators / LCM of denominators
- LCM of fractions = LCM of numerators / HCF of denominators
- **Bells/lights together** → LCM; **largest size tile/container** → HCF
- Least number jo a, b, c se divide hone par har baar remainder r de = LCM(a,b,c) + r

**Example:** 12, 18 → HCF = 6, LCM = 36 → 6 × 36 = 216 = 12 × 18 ✅

---

## 3. Percentage and Partnership

### Percentage
- x% of y = xy/100
- **Fraction ↔ %:** 1/2 = 50%, 1/3 = 33.33%, 1/4 = 25%, 1/5 = 20%, 1/6 = 16.66%, 1/7 = 14.28%, 1/8 = 12.5%, 1/9 = 11.11%, 1/11 = 9.09%, 1/12 = 8.33%
- A, B se r% zyada → B, A se kam = r/(100 + r) × 100 %
- **Successive change:** a% aur b% → net = a + b + ab/100
  - +20% phir −20% → 20 − 20 − 4 = **−4%**
- Price r% badha, consumption kam karo = r/(100 + r) × 100 %
- Population: P(1 + r/100)ⁿ

### Partnership
- Profit ratio = **Capital × Time** ratio
- A ne 5000 (12 mahine), B ne 6000 (10 mahine) → 60000 : 60000 = 1 : 1

---

## 4. Profit-Loss

- **Profit = SP − CP**, Loss = CP − SP
- Profit% = Profit/CP × 100 (hamesha CP par)
- SP = CP × (100 + P%)/100
- **Discount** hamesha **MP (Marked Price)** par: SP = MP × (100 − D%)/100
- Successive discount a%, b% → net = a + b − ab/100
- **Same SP, ek par x% profit, doosre par x% loss** → hamesha **loss = x²/100 %**
- Dishonest dealer (kam tolta hai): Profit% = (True wt − False wt)/False wt × 100
  - 1000 g ki jagah 900 g → 100/900 × 100 = **11.11%**

---

## 5. Simple and Compound Interest

- **SI = P × R × T / 100**; Amount = P + SI
- **CI:** A = P(1 + R/100)ᵀ ; CI = A − P
- Half-yearly: R/2 aur 2T ; Quarterly: R/4 aur 4T
- **CI − SI (2 years) = P(R/100)²**
- CI − SI (3 years) = P(R/100)²(3 + R/100)
- Money doubles in T years (SI) → R = 100/T
- Rule of 72 (CI approx doubling): T ≈ 72/R

**Example:** P = 10,000, R = 10%, T = 2 → SI = 2000, CI = 2100, diff = 10000 × 0.01 = **100** ✅

---

## 6. Ratio and Proportion

- a : b = a/b ; a : b : c ke liye common term match karo
- **Proportion:** a : b :: c : d → ad = bc
- Mean proportional of a, b = √(ab)
- Third proportional of a, b = b²/a
- Fourth proportional of a, b, c = bc/a
- **Duplicate ratio** a² : b², sub-duplicate √a : √b, triplicate a³ : b³
- Mixture/Alligation:
  ```
    Cheaper (c)     Dearer (d)
           \       /
            Mean (m)
           /       \
      (d − m)     (m − c)
  ```
  Ratio = (d − m) : (m − c)

---

## 7. Time and Work, Wages & Chain Rule

- A kaam n din me → 1 din ka kaam = 1/n
- A (a din), B (b din) saath me → **ab/(a + b) din**
- **LCM method (fastest):** total work = LCM le lo
  - A = 10 din, B = 15 din → work = 30 → A = 3/day, B = 2/day → saath = 30/5 = **6 din**
- **M₁D₁H₁/W₁ = M₂D₂H₂/W₂** (Men, Days, Hours, Work)
- **Wages:** kaam ke ratio me baante jaate hain (efficiency ratio)
- **Pipes & Cisterns:** filling pipe +, emptying pipe −
- **Chain rule:** Direct proportion (zyada aadmi → zyada kaam), Indirect (zyada aadmi → kam din)

---

## 8. Time, Speed and Distance

- **Speed = Distance / Time**
- km/hr → m/s: × **5/18** ; m/s → km/hr: × **18/5**
- **Average speed** (same distance): **2xy/(x + y)**
- **Trains:**
  - Pole/man cross: length/speed
  - Platform cross: (train + platform)/speed
  - Opposite direction: relative speed = S₁ + S₂
  - Same direction: S₁ − S₂
- **Boats & Streams:** Downstream = B + S, Upstream = B − S
  - Boat speed = (D + U)/2, Stream = (D − U)/2

**Example:** 180 m train, 54 km/h, pole cross time? → 54 × 5/18 = 15 m/s → 180/15 = **12 sec**

---

## 9. Average, Mean, Mode and Median

- **Average/Mean = Sum / Count**
- Consecutive numbers ka average = (first + last)/2
- First n natural numbers ka average = (n + 1)/2
- **Median:** data sort karo → odd n: (n+1)/2 th term; even n: n/2 aur (n/2 + 1) terms ka average
- **Mode:** sabse zyada baar aane wala value
- **Empirical relation:** Mode = 3 Median − 2 Mean
- Agar har value me k add karo → mean me bhi k add hoga

**Example:** 3, 7, 7, 2, 9, 7, 5 → sort: 2,3,5,7,7,7,9 → Mean = 40/7 ≈ 5.71, Median = 7, Mode = 7

---

## 10. Brackets and Expansions (BODMAS + Algebra)

- Brackets order: **( ) → { } → [ ]** (andar se bahar)
- Vinculum (bar) sabse pehle
- **Key identities:**
  - (a + b)² = a² + 2ab + b²
  - (a − b)² = a² − 2ab + b²
  - a² − b² = (a + b)(a − b)
  - (a + b)³ = a³ + b³ + 3ab(a + b)
  - (a − b)³ = a³ − b³ − 3ab(a − b)
  - a³ + b³ = (a + b)(a² − ab + b²)
  - a³ − b³ = (a − b)(a² + ab + b²)
  - (a + b + c)² = a² + b² + c² + 2(ab + bc + ca)
  - a³ + b³ + c³ − 3abc = (a + b + c)(a² + b² + c² − ab − bc − ca)
  - **Agar a + b + c = 0 → a³ + b³ + c³ = 3abc**
- x + 1/x = k → x² + 1/x² = k² − 2 ; x³ + 1/x³ = k³ − 3k

---

## 11. Squares, Square Roots, Cubes, Cube Roots, Exponents

**Laws of exponents:**
| Law | |
|---|---|
| aᵐ × aⁿ = aᵐ⁺ⁿ | aᵐ ÷ aⁿ = aᵐ⁻ⁿ |
| (aᵐ)ⁿ = aᵐⁿ | a⁰ = 1 |
| a⁻ⁿ = 1/aⁿ | a^(1/n) = ⁿ√a |
| (ab)ⁿ = aⁿbⁿ | (a/b)ⁿ = aⁿ/bⁿ |

- Perfect square ka unit digit kabhi **2, 3, 7, 8** nahi hota
- Square of numbers ending in 5: 75² → 7 × 8 = 56 | 25 → **5625**
- Cube root trick (perfect cubes): unit digit mapping 1→1, 2→8, 3→7, 4→4, 5→5, 6→6, 7→3, 8→2, 9→9, 0→0
  - ∛17576 → last 3 = 576 → unit 6 → 6; remaining 17 → 2³ = 8 < 17 < 27 → 2 → **26**

---

## 12. Polynomials and Factorisation

- **Degree** = highest power. Linear (1), Quadratic (2), Cubic (3)
- **Remainder theorem:** p(x) ÷ (x − a) → remainder = p(a)
- **Factor theorem:** p(a) = 0 → (x − a) factor hai
- Quadratic ax² + bx + c → **middle term split**: product = ac, sum = b
  - x² + 5x + 6 → 2 × 3 = 6, 2 + 3 = 5 → (x + 2)(x + 3)
- Zeroes relation (ax² + bx + c): α + β = −b/a, αβ = c/a
- Cubic: α + β + γ = −b/a, αβ + βγ + γα = c/a, αβγ = −d/a

---

## 13. Linear Equations (Two Variables) & Quadratic Equations

### Pair of Linear Equations: a₁x + b₁y + c₁ = 0, a₂x + b₂y + c₂ = 0
| Condition | Solution | Graph |
|---|---|---|
| a₁/a₂ ≠ b₁/b₂ | Unique (consistent) | Intersecting |
| a₁/a₂ = b₁/b₂ = c₁/c₂ | Infinite | Coincident |
| a₁/a₂ = b₁/b₂ ≠ c₁/c₂ | No solution | Parallel |

Methods: Substitution, Elimination, Cross-multiplication

### Quadratic: ax² + bx + c = 0
- **x = [−b ± √(b² − 4ac)] / 2a**
- **Discriminant D = b² − 4ac:** D > 0 → 2 real distinct roots; D = 0 → equal roots; D < 0 → no real roots

---

## 14. Mensuration (Area, Surface Area, Volume)

### 2D
| Shape | Area | Perimeter |
|---|---|---|
| Square (side a) | a² | 4a ; diagonal = a√2 |
| Rectangle (l, b) | lb | 2(l + b) ; diagonal = √(l² + b²) |
| Triangle | ½ × b × h | a + b + c |
| Heron's formula | √[s(s−a)(s−b)(s−c)], s = (a+b+c)/2 | |
| Equilateral (a) | (√3/4)a² | 3a ; height = (√3/2)a |
| Circle (r) | πr² | 2πr |
| Semicircle | πr²/2 | πr + 2r |
| Sector (θ) | (θ/360)πr² | arc = (θ/360)2πr |
| Trapezium | ½(a + b)h | |
| Rhombus | ½ d₁d₂ | 4a |
| Parallelogram | b × h | |

### 3D
| Shape | Volume | CSA / LSA | TSA |
|---|---|---|---|
| Cube (a) | a³ | 4a² | 6a² ; diagonal = a√3 |
| Cuboid (l,b,h) | lbh | 2h(l + b) | 2(lb + bh + hl) ; diag = √(l²+b²+h²) |
| Cylinder (r,h) | πr²h | 2πrh | 2πr(r + h) |
| Cone (r,h,l) | ⅓πr²h | πrl | πr(r + l) ; l = √(r² + h²) |
| Sphere (r) | ⁴⁄₃πr³ | 4πr² | 4πr² |
| Hemisphere (r) | ⅔πr³ | 2πr² | 3πr² |

- Cone volume = ⅓ × cylinder volume (same r, h)
- 1 m³ = 1000 litres ; 1 litre = 1000 cm³
- Radius double → area 4×, volume 8×

---

## 15. Coordinate Geometry and Trigonometry

### Coordinate Geometry
- **Distance:** √[(x₂ − x₁)² + (y₂ − y₁)²]
- **Midpoint:** ((x₁ + x₂)/2, (y₁ + y₂)/2)
- **Section formula (m:n internal):** ((mx₂ + nx₁)/(m + n), (my₂ + ny₁)/(m + n))
- **Centroid:** ((x₁+x₂+x₃)/3, (y₁+y₂+y₃)/3)
- **Area of triangle:** ½ |x₁(y₂ − y₃) + x₂(y₃ − y₁) + x₃(y₁ − y₂)| → 0 means collinear
- **Slope:** m = (y₂ − y₁)/(x₂ − x₁) ; parallel → m₁ = m₂ ; perpendicular → m₁m₂ = −1
- Line: y = mx + c
- Quadrants: I (+,+), II (−,+), III (−,−), IV (+,−)

### Trigonometry
- sin = P/H, cos = B/H, tan = P/B ("**Pandit Badri Prasad Har Har Bole**")
- cosec = 1/sin, sec = 1/cos, cot = 1/tan

| θ | 0° | 30° | 45° | 60° | 90° |
|---|---|---|---|---|---|
| sin | 0 | 1/2 | 1/√2 | √3/2 | 1 |
| cos | 1 | √3/2 | 1/√2 | 1/2 | 0 |
| tan | 0 | 1/√3 | 1 | √3 | ∞ |

- **Identities:** sin²θ + cos²θ = 1 ; 1 + tan²θ = sec²θ ; 1 + cot²θ = cosec²θ
- sin(90° − θ) = cosθ, tan(90° − θ) = cotθ
- **Heights & Distances:** tanθ = height/distance. Angle of elevation (neeche se upar dekhna), depression (upar se neeche)

---

## 🎯 Practice MCQs

1. 2⁵ × 3² ke kitne factors? → 6 × 3 = **18**
2. A 12 din, B 24 din → saath? → 12×24/36 = **8 din**
3. 20% profit, CP = 500 → SP = **600**
4. 40 km/h jaana, 60 km/h aana → avg = 2×40×60/100 = **48 km/h**
5. P = 5000, R = 10%, 2 years CI = **1050**
6. Cylinder r = 7, h = 10 → V = 22/7 × 49 × 10 = **1540 cm³**
7. Points (0,0) aur (3,4) ki distance = **5**
8. sin²30° + cos²30° = **1**
9. x² − 7x + 12 = 0 → roots = **3, 4**
10. 52 cards me se ek king nikalne ki probability = 4/52 = **1/13**

---

**⏭️ Next:** [03_Constitution_of_India.md](03_Constitution_of_India.md)
