Yeh **CS502 Short Lecture - 02** (**Analysis of Algorithm by KST Learning**, link: [http://www.youtube.com/watch?v=vVe_kUc9EsU](http://www.youtube.com/watch?v=vVe_kUc9EsU)) hai, jisme algorithm design, model of computation, 2D maxima, aur pseudo-code samjhaya gaya hai [[00:00](https://www.youtube.com/watch?v=vVe_kUc9EsU&t=0), [00:10](https://www.youtube.com/watch?v=vVe_kUc9EsU&t=10), [03:06](https://www.youtube.com/watch?v=vVe_kUc9EsU&t=186), [04:29](https://www.youtube.com/watch?v=vVe_kUc9EsU&t=269), [25:14](https://www.youtube.com/watch?v=vVe_kUc9EsU&t=1514)]. Iski **Roman English summary** neeche di gayi hai:

---

### 1. Analyzing Algorithms & Model of Computation

* **Measuring Criteria:** Kisi algorithm ko **running time** aur **memory (space)** ke zariye measure kiya jata hai; jo kam time aur kam memory le wo zyada efficient hota hai [[01:04](https://www.youtube.com/watch?v=vVe_kUc9EsU&t=64), [01:38](https://www.youtube.com/watch?v=vVe_kUc9EsU&t=98), [02:29](https://www.youtube.com/watch?v=vVe_kUc9EsU&t=149)].
* **Model of Computation:** Analysis ko specific machine, operating system, compiler, ya programming language se **independent** rakhna chahiye taake algorithm pure mathematical/human-readable form mein samjha ja sake [[03:06](https://www.youtube.com/watch?v=vVe_kUc9EsU&t=186), [03:49](https://www.youtube.com/watch?v=vVe_kUc9EsU&t=229)].

---

### 2. 2D Maxima Example (Car Speed vs. Cheapest Price)

* **Concept:** Farz karein aap aisi car chahte hain jiski **speed** ($x$) zyada ho aur **cheapest price** ($y$) behtar/kam ho [[04:59](https://www.youtube.com/watch?v=vVe_kUc9EsU&t=299), [05:27](https://www.youtube.com/watch?v=vVe_kUc9EsU&t=327), [07:20](https://www.youtube.com/watch?v=vVe_kUc9EsU&t=440)].
* **Dominance Condition:** Point $p = (p.x, p.y)$ tab $q = (q.x, q.y)$ par dominate karta hai jab $p.x \le q.x$ aur $p.y \le q.y$ ho [[08:23](https://www.youtube.com/watch?v=vVe_kUc9EsU&t=503), [08:38](https://www.youtube.com/watch?v=vVe_kUc9EsU&t=518), [08:52](https://www.youtube.com/watch?v=vVe_kUc9EsU&t=532)].

[Bilal: aik bar x, aik by y]

* **Graph Purpose:** Graph sirf samajhne ke liye hai; paper mein draw karne ke bajaye **Brute-Force algorithm** likhne par zyada focus hota hai [[16:58](https://www.youtube.com/watch?v=vVe_kUc9EsU&t=1018), [17:06](https://www.youtube.com/watch?v=vVe_kUc9EsU&t=1026), [17:41](https://www.youtube.com/watch?v=vVe_kUc9EsU&t=1061)].

---

### 3. Brute-Force Maxima Algorithm (`MAXIMA`)

* **Parameters:** `int n` (total points) aur `Point P[1...n]` (points ki array) [[18:52](https://www.youtube.com/watch?v=vVe_kUc9EsU&t=1132), [19:04](https://www.youtube.com/watch?v=vVe_kUc9EsU&t=1144)].
* **Nested Loops:** Outer loop (`i`) aur inner loop (`j`) chalti hain taake points ko compare kiya ja sake [[19:48](https://www.youtube.com/watch?v=vVe_kUc9EsU&t=1188), [20:55](https://www.youtube.com/watch?v=vVe_kUc9EsU&t=1255), [21:28](https://www.youtube.com/watch?v=vVe_kUc9EsU&t=1288)].
* **Condition & Output:** Jab `i != j` aur dono coordinates ($x$ aur $y$) chhote/barabar hon to `maximal` false kar ke `break` kiya jata hai; warna `P[i]` ko output kiya jata hai [[21:45](https://www.youtube.com/watch?v=vVe_kUc9EsU&t=1305), [23:26](https://www.youtube.com/watch?v=vVe_kUc9EsU&t=1406), [24:23](https://www.youtube.com/watch?v=vVe_kUc9EsU&t=1463)].

---

### 4. Pseudo-Code & Simple Examples (Exam Practice)

Pseudo-code English ke qareeb hota hai, aur kisi block/loop/condition ke andar aane wali lines ko thora indent (hat kar) likha jata hai [[25:14](https://www.youtube.com/watch?v=vVe_kUc9EsU&t=1514), [25:18](https://www.youtube.com/watch?v=vVe_kUc9EsU&t=1518), [31:14](https://www.youtube.com/watch?v=vVe_kUc9EsU&t=1874)]:

* **Sum of Two Numbers:** `Input a`, `Input b`, `sum = a + b`, `Print sum` [[26:19](https://www.youtube.com/watch?v=vVe_kUc9EsU&t=1579), [26:32](https://www.youtube.com/watch?v=vVe_kUc9EsU&t=1592), [26:36](https://www.youtube.com/watch?v=vVe_kUc9EsU&t=1596), [26:47](https://www.youtube.com/watch?v=vVe_kUc9EsU&t=1607)].
* **Swap Two Numbers:** `Input a`, `Input b`, `temp = a`, `a = b`, `b = temp` [[28:39](https://www.youtube.com/watch?v=vVe_kUc9EsU&t=1719), [28:45](https://www.youtube.com/watch?v=vVe_kUc9EsU&t=1725), [28:51](https://www.youtube.com/watch?v=vVe_kUc9EsU&t=1731), [29:04](https://www.youtube.com/watch?v=vVe_kUc9EsU&t=1744), [29:16](https://www.youtube.com/watch?v=vVe_kUc9EsU&t=1756)].
* **Find Value in Array:** Array input le kar loop chalai jati hai; value match ho to `return true`, warna loop ke baad `return false` [[29:54](https://www.youtube.com/watch?v=vVe_kUc9EsU&t=1794), [30:04](https://www.youtube.com/watch?v=vVe_kUc9EsU&t=1804), [30:33](https://www.youtube.com/watch?v=vVe_kUc9EsU&t=1833), [30:50](https://www.youtube.com/watch?v=vVe_kUc9EsU&t=1850), [31:01](https://www.youtube.com/watch?v=vVe_kUc9EsU&t=1861)].

---

Kya aap **2D Maxima pseudo-code** ya **swap/search pseudo-code** mein se kisi ek ko line-by-line aur aasaan alfaaz mein samajhna chahte hain?



Bilkul chhote aur seedhe alfaaz mein:

* **Maximum:** Sab se bada **ek** number (jaise `10, 50, 20` mein se `50`).
* **Maximal:** Wo option **jise koi doosra hara na sake** (jaise ek car sab se tez ho, aur doosri car sab se sasti ho—dono apni jagah best hain).
* **Maxima:** Un saare **best (maximal) options ka group/set** (jaise dono best cars mil kar **maxima** hain).

Bas itna hi:
**Maximum** = Ek winner.
**Maximal** = Jo kisi se kam na ho.
**Maxima** = Aise sab winners ka group.


### Brute-Force 2D Maxima Algorithm

<img width="1600" height="900" alt="image" src="https://github.com/user-attachments/assets/53ff980a-5571-47b9-9941-fd153cb47ad7" />




1-dec-2026





















---
---
---





```automata
- Letter = Symbol
- Alphabet = Set of symbol eg: {a,b}
- String = concetenation of symbol eg: aa, bb

```


Theory of Automata:

**Letter** = Symbol a,b,c etc 

**Alphabet** = Σ (Sigma) = set of symbol e.g., (a,b) 

**String** = sequence of alphabet e.g., Σ(a,b)

**Language** = collection of string 

- fixed numbers of strings = finite
- infinite numbers of strings = infinite 

**Automata?** weather a string is a part of Language or not? 

it is a mathematical model, abstract model, 

Use: does this string {abba} belong to this Language?


---
---
---

# Alphabet (set of symbols)

<img width="1361" height="1069" alt="image" src="https://github.com/user-attachments/assets/3137ff8b-cde5-4792-b124-895a1ef4b93f" />

Definition:
	
	 A finite non-empty set of symbols (letters), is called an alphabet. It is denoted by Σ ( Greek letter sigma).

Example:
	
	 Σ={a,b}
  
	Σ={0,1} //important as this is the language 		//which the computer understands.
	
	 Σ={i,j,k}



---
---
---

# String (concatenation of symbols)

<img width="1383" height="1069" alt="image" src="https://github.com/user-attachments/assets/9326f51e-8221-4175-b214-73077baa91a0" />

Definition:

	Concatenation of finite symbols from the alphabet is called a string. 

Example:

	If Σ= {a,b} then

		a, abab, aaabb, ababababababababab






---
---
---

<img width="1600" height="900" alt="image" src="https://github.com/user-attachments/assets/a23dfe54-a682-4cc7-8bd7-1c56d2d4618b" />

- vu ppts
- gate smashers
- programmology

6-November-2026
