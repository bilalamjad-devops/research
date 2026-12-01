Yeh **CS502 Short Lecture - 03** (**Analysis of Algorithm by KST Learning**, link: [http://www.youtube.com/watch?v=MCidtsFHTwA](http://www.youtube.com/watch?v=MCidtsFHTwA)) hai, jisme running time analysis, best/average/worst cases, brute-force maxima ka time analysis, aur important series (MCQs) samjhai gayi hain [[00:00](https://www.youtube.com/watch?v=MCidtsFHTwA&t=0), [00:10](https://www.youtube.com/watch?v=MCidtsFHTwA&t=10), [01:51](https://www.youtube.com/watch?v=MCidtsFHTwA&t=111), [12:29](https://www.youtube.com/watch?v=MCidtsFHTwA&t=749), [23:05](https://www.youtube.com/watch?v=MCidtsFHTwA&t=1385)].

---

### 1. Running Time & Space

* Algorithm analyze karte waqt main focus **execution time** (kitna waqt lagta hai) aur **space/memory** (kitni jagah gherhta hai) par hota hai [[00:18](https://www.youtube.com/watch?v=MCidtsFHTwA&t=18), [00:51](https://www.youtube.com/watch?v=MCidtsFHTwA&t=51), [01:06](https://www.youtube.com/watch?v=MCidtsFHTwA&t=66)].

---

### 2. Best, Average, aur Worst Case

* **Worst Case:** Sab se bura/maximum waqt jo algorithm le sakta hai (maslan poori `n` size array scan karni pare) [[02:14](https://www.youtube.com/watch?v=MCidtsFHTwA&t=134), [02:28](https://www.youtube.com/watch?v=MCidtsFHTwA&t=148), [04:08](https://www.youtube.com/watch?v=MCidtsFHTwA&t=248)].
* **Average Case:** Darmiyana / expected waqt (maslan aam taur par aadhe ke qareeb steps lagna; is mein probability aur summation aati hai) [[05:26](https://www.youtube.com/watch?v=MCidtsFHTwA&t=326), [05:29](https://www.youtube.com/watch?v=MCidtsFHTwA&t=329), [10:27](https://www.youtube.com/watch?v=MCidtsFHTwA&t=627), [10:59](https://www.youtube.com/watch?v=MCidtsFHTwA&t=659)].
* **Best Case:** Sab se kam waqt (maslan pehle hi step mein jawab mil jaye) [[06:56](https://www.youtube.com/watch?v=MCidtsFHTwA&t=416), [06:59](https://www.youtube.com/watch?v=MCidtsFHTwA&t=419), [07:13](https://www.youtube.com/watch?v=MCidtsFHTwA&t=433)].

---

### 3. Brute-Force Maxima Ka Time Analysis

* Har simple statement ~1 unit kaam karti hai, jabke loop `1` se `n` tak chale to `n` baar chalti hai [[13:07](https://www.youtube.com/watch?v=MCidtsFHTwA&t=787), [14:39](https://www.youtube.com/watch?v=MCidtsFHTwA&t=879)].
* Brute-force `MAXIMA` mein outer loop (`i = 1 to n`) aur inner loop (`j = 1 to n`) mil kar nested kaam karti hain [[18:16](https://www.youtube.com/watch?v=MCidtsFHTwA&t=1096), [19:33](https://www.youtube.com/watch?v=MCidtsFHTwA&t=1173)].
* Jab summation solve hoti hai to highest power $n^2$ banti hai aur constants/chhoti powers drop ho kar **$\Theta(n^2)$** result aata hai [[21:17](https://www.youtube.com/watch?v=MCidtsFHTwA&t=1277), [21:33](https://www.youtube.com/watch?v=MCidtsFHTwA&t=1293), [22:08](https://www.youtube.com/watch?v=MCidtsFHTwA&t=1328), [22:15](https://www.youtube.com/watch?v=MCidtsFHTwA&t=1335)].

---

### 4. Four Important Series (Exam MCQs Ke Liye)

* **Arithmetic Series** ($1 + 2 + 3 + \dots$): $\Theta(n^2)$ [[23:11](https://www.youtube.com/watch?v=MCidtsFHTwA&t=1391), [23:27](https://www.youtube.com/watch?v=MCidtsFHTwA&t=1407), [23:47](https://www.youtube.com/watch?v=MCidtsFHTwA&t=1427)].
* **Quadratic Series** ($i^2$ wali): $\Theta(n^3)$ [[23:51](https://www.youtube.com/watch?v=MCidtsFHTwA&t=1431), [24:06](https://www.youtube.com/watch?v=MCidtsFHTwA&t=1446), [24:11](https://www.youtube.com/watch?v=MCidtsFHTwA&t=1451)].
* **Geometric Series** ($x^i$ wali): $\Theta(n^2)$ [[24:23](https://www.youtube.com/watch?v=MCidtsFHTwA&t=1463), [24:28](https://www.youtube.com/watch?v=MCidtsFHTwA&t=1468), [25:08](https://www.youtube.com/watch?v=MCidtsFHTwA&t=1508)].
* **Harmonic Series** (division / $1/i$ wali): $\Theta(\log n)$ [[25:21](https://www.youtube.com/watch?v=MCidtsFHTwA&t=1521), [25:27](https://www.youtube.com/watch?v=MCidtsFHTwA&t=1527), [25:47](https://www.youtube.com/watch?v=MCidtsFHTwA&t=1547)].

---

<img width="789" height="643" alt="image" src="https://github.com/user-attachments/assets/628ad19a-be7c-44db-b011-8f0b6d17b075" />

<img width="788" height="642" alt="image" src="https://github.com/user-attachments/assets/6069f9d3-8038-49ae-b5e1-08f8ef04ed95" />

Yeh raha aap ke **CS502 Lecture 3** ka quick 5-question practice quiz (cases, running time analysis, aur series par):

---

### CS502 Lecture 3 Practice Quiz

**1. Agar ek array mein 10 elements hain aur jo number aap dhoond rahi hain wo bilkul pehle index (index 0) par hi mil jaye, to yeh kaunsa case hoga?**

* A) Worst case
* B) Average case
* C) Best case
* D) Null case

**2. Brute-Force 2D `MAXIMA` algorithm ka overall running time kya hota hai?**

* A) $\Theta(n)$
* B) $\Theta(\log n)$
* C) $\Theta(n^2)$
* D) $\Theta(n^3)$

**3. Running time formula solve karte waqt agar expression $4n^2 + 2n$ bane, to final asymptotic complexity mein kaunsa hissa rakha jata hai?**

* A) Sirf constant $4$
* B) Sab se chhoti power $2n$
* C) Sab se bari power $n^2$ (constants aur chhoti terms drop ho jati hain)
* D) Dono ko jama kar ke $6n^3$

**4. Arithmetic series ($1 + 2 + 3 + \dots + n$) ka running time kya hota hai?**

* A) $\Theta(\log n)$
* B) $\Theta(n)$
* C) $\Theta(n^2)$
* D) $\Theta(n^3)$

**5. Harmonic series ($1 + \frac{1}{2} + \frac{1}{3} + \dots + \frac{1}{n}$) kis running time ke barabar hoti hai?**

* A) $\Theta(\log n)$
* B) $\Theta(n^2)$
* C) $\Theta(n^3)$
* D) $\Theta(1)$

---

Bas `1-C, 2-...` ki tarah apne answers bhej dein, main check kar deti hoon!

1-dec-2026
