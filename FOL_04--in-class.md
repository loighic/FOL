---
title: FOL, assignment 5
---


# first-order logic, assignment 05 (meeting)

---

## short TFL proofs

~~~{.ProofChecker .JohnsonSL options="fonts tabindent" guides="fitch" points="5" late-credit="3"}
1 P & Q :|-: (P v T) & Q
2 (Q v R) -> S, R :|-: S
~~~


## short FOL proofs

~~~{.ProofChecker .ForallxQLPlus options="fonts tabindent" guides="fitch" points="5" late-credit="3"}
3 AxAyMxy :|-: Mce
4 Ax(Lx & Qx) & ((Pa <-> Hb) v (Lc & Pe)) :|-: AzLz 
~~~

## main problems

~~~{.ProofChecker .JohnsonSL options="fonts tabindent" guides="fitch" points="20" late-credit="16"}
5 S v (~P & T), ~P -> Q, ~Q v ~T :|-: T -> S
~~~


~~~{.ProofChecker .ForallxQLPlus options="fonts tabindent" guides="fitch" points="20" late-credit="16"}
6 Pa -> Sa, AxAy(Px  <-> Qy), Qb :|-: EzSz
7 AxAy(Rxy -> Ty), Az(Raz & Mz) :|-: AyTy
8 Ha & Ax~Dx, Ay[Ny v Dy] <-> Ex(Fx v Hx) :|-: AzNz
~~~ 

<font size="6.5">&#9786;</font>

<p>&copy; <script>document.write(new Date().getFullYear())</script> Gregory Scott Johnson</p>
 
---