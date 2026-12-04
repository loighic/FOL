---
title: test 4 practice problems
---


# proofs, practice problems for test 4

---

## Instructions

**This is not the pre-test. These are practice problems.**

These are optional, and you can work on them with others.

There is no feedback at the end of each line. They cannot, however, be submitted until they are correct. There won't be any problems set up like these on the test, but it will be helpful to do these as practice. 

These do not count toward your grade. ::)

---

## FOL

~~~{.ProofChecker .ForallxQLPlus options="fonts tabindent" feedback="none" guides="fitch" points="1" late-credit="1"}
1 Ax(Fx -> Px), Fe :|-: Ey(Fy & Py)
2 ([Fc v Lc] -> AzPz), AxLx :|-: Pa
3 Az(~Tz & Wz), Ax(Wx <-> [Qx v Tx]) :|-: Qa
4 Ax~Dx, Ax(Bx -> [Lx v Dx]), Bm :|-: EzLz
5 (Tec -> AxMx), AxAy(Txy & Px) :|-: Ma
6 AxAy(Txy -> ~Rc), (Ma & Tcn) :|-: Ex~Rx
7 AzMz, (Ex[Rx & Mx] -> Ay[Qy v ~My]), (Rc <-> Mc) :|-: ExQx
8 AxAy(Px -> My), (Pa & Dc) :|-: AxMx
9 Ay(Fy -> ~Gy), AzFz, Ax(Ga v Hx) :|-: AxHx
10 (EyMy -> Ax[Qx & Wx]), Ax(Mc <-> Px), Pa :|-: AzWz
~~~

## TFL

~~~{.ProofChecker .JohnsonSL options="fonts tabindent" feedback="none" guides="fitch" points="1" late-credit="1"}
11 ~R v S, S -> Q :|-: R -> Q
12 T -> (P -> Q) :|-: (T & P) -> Q 
13 S & ~T, Q -> (S -> N) :|-: (Q v T) -> N 
14 T -> P, ~P v S :|-: (Q & T) -> (Q & S)
15 Q, (P -> ~Q) :|-: ~P
16 (S & T), (P <-> [Q & ~S]) :|-: ~P
17 (~M v T) :|-: (M -> T)
18 (S -> [Q & R]), (~[Q & S] <-> T):|-: (S -> ~T)
19 (M v P) :|-: (P v M)
20 (Q -> T), (P -> S), (P v Q) :|-: (S v T)
~~~