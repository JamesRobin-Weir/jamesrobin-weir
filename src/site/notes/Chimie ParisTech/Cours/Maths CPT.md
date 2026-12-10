---
{"dg-publish":true,"permalink":"/chimie-paris-tech/cours/maths-cpt/","dg-note-properties":{}}
---


***
# {{Home Page| Home}} | {{Projects}} | {{CPGE|Classes Préparatoires (CPGE)}} | [CV](https://github.com/JamesRobin-Weir/jamesrobin-weir/blob/main/src/site/CV_James_Robin-Weir.pdf)
***

## Mathématiques Chimie ParisTech
#### Espaces hilbertien
==Prop prod sca==
1) $\braket{\varphi |\phi}^*=\braket{\phi |\varphi}$ sym par $\bar{z}$ 
2) linéaire 2ieme variable
3) $\braket{\phi|\phi} \ge 0$ et nulle si vecteur nulle

- Commutateur -> $[A,B]=AB-BA$ 
- Prod sca -> $(\Phi_a | \Phi_b)= (\sum a_i |u_i \rangle | \sum b_i |u_i \rangle$ = $\sum_i a_i^*b_i$ ==DON'T FORGET CONJUGATE==
- ==Op adjoint== -> $(A^{\textdagger})_{i,j}=A_{j,i}^*$ transposé + $\bar{z}$  : $(\lambda A)^{\textdagger}=\lambda^* A^{\textdagger}$ , distributif, $(AB)^{\textdagger}=B^{\textdagger} A^{\textdagger}$ like transposée classique
- ==Conj hermit.== -> opération tq si $\ket{\phi}=\hat{A}\ket{\varphi}$ alors $\bra{\phi}=\bra{\varphi}\hat{A}^{\textdagger}$ 
Regles conj hermit
- $z$ => $\bar{z}$, ket=>bra et bra=>ket, opérateur => adjoint, puis inverser l'ordre de tt
- conj hermit opérateur -> 

###### Propriétés
- Hermitien -> $(A^{\textdagger})=A$
- Proj état quant -> $|\varphi '>= \hat{P}_m$

#### Transformée de Fourier
- TF -> $\hat{f}(\nu)=\int^{+\infty}_{-\infty}f(t)e^{-2i\pi\nu t}dt=TF[f]$ si existe
- Déf. alt TF -> $\hat{f}(\omega)=\dfrac{1}{\sqrt{2\pi}}\int_{\mathbb{R}} f(t)e^{-i\omega t}dt$ (idem inverse w/ $e^{+i\omega t}$), sinon $\dfrac{1}{2\pi}$ SLMT sur f
- ==intégrabilité $\hat{f}$== ->  f $\mathcal{C}^2$, f,f',f'' int => $\hat{f}$ int
##### Inversibilité (avec f intégrable)
- $\hat{f}$ int-> $\forall$ pt f $\mathcal{C}$  $TF^{-1}[f](t)=f(t)$
- $\hat{f} \ne$ int, f $\mathcal{C}^1$/{nb fini pts}, f' int -> soit la régularisée $f^*(t)=\smash{{}^{lim}_{a\rightarrow + \infty}} \int^{+\infty}_{-\infty} \hat{f}(\nu)e^{+2i\pi \nu t}d\nu$ alors $TF^{-1}[\hat{f}](t)=f^*(t)$ 
##### Propriétés TF
1) $TF[\lambda f(t)+\mu g(t)]=\lambda \hat{f}(t)+\mu \hat{g}(t)$ => linéaire
2) $TF[f(at)]=\frac{1}{|a|}\hat{f}(\frac{\nu}{a})$ =>>==inversion proport°s d'épaisseur==
3) $TF[f(t-a)]=e^{-2i\pi\nu a} \hat{f}(\nu)$ => ==transpo=rot $\mathbb{C}$== 
4) $TF[e^{2i\pi\nu_0 t} f(t)]=\hat{f}(\nu-\nu_0)$ => ==rot $\mathbb{C}$ = transpo==
5) Si existe, $\dfrac{d\hat{f}}{dt}=TF[-2i\pi tf(t)]$ => d'=multipl.
6) $TF[\dfrac{df}{dt}]=2i\pi \nu \hat{f}(\nu)$ 

##### Continuité et dérivabilité
- f int -> $\hat{f}$ $\mathcal{C}(\mathbb{R})$et $\rightarrow 0$ en va en $\pm \infty$ 

Hermitienne -> 
Conj $\mathbb{C}$ -> $\bar{z}$ 

| f                               | TF(f) = $\hat{f}$                                |
| ------------------------------- | ------------------------------------------------ |
| (im)paire                       | (im)paire                                        |
| $\mathbb{R}$                    | hermit. $\hat{f}(-v)=\overline{\hat{f}(-v)}$     |
| $\mathbb{C}/\mathbb{R}$         | anti-hermit. $\hat{f}(v)=\overline{\hat{f}(-v)}$ |
| $\mathbb{R}$ paire              | $\mathbb{R}$ paire                               |
| $\mathbb{R}$ impaire            | $\mathbb{C}/\mathbb{R}$ impaire                  |
| $\mathbb{C}/\mathbb{R}$ paire   | $\mathbb{C}/\mathbb{R}$ paire                    |
| $\mathbb{C}/\mathbb{R}$ impaire | $\mathbb{R}$ impaire                             |
- paire/impaire conserved, $\mathbb{R}$ conserved if paire, swapped to $\mathbb{C}$ if impaire

- TF signal discret -> signal périodique (et inversement)
##### Transformées usuelles

| F°                                          | TF                                                    |              |
| ------------------------------------------- | ----------------------------------------------------- | ------------ |
| Craineau $\Pi$                              | $sinc(\nu\pi)$                                        |              |
| Triangle $\Lambda$                          | $sinc^2(\nu\pi)$                                      |              |
| Gauss                                       | Gauss                                                 |              |
| Exp décroissant                             | Lorentz                                               |              |
| $e^{2\pi i\nu_0t}$                          | $\delta(\nu-\nu_0)$                                   | Idem inverse |
| Cste                                        | $\delta(\nu)$                                         |              |
| $sin(2\pi\nu_0t)$                           | $\frac{1}{2\pi}(\delta(\nu-\nu_0)-\delta(\nu+\nu_0))$ | cos idem +   |
| $W(\frac{t}{a})=\sum \delta(\frac{d}{a}-n)$ | $\|a\|W(a\nu)$                                        |              |
Avec W un peigne de dirac de periode a
##### DIstribut° de Dirac
- distribution de Dirac ($\delta$) -> lim suite $(f_{n})_{n\in\mathbb{N}}$ : $\mathbb{R}\to\mathbb{R}$ tq $\forall n,\forall t,f_{n}\left(t\right)\geq0$, $\operatorname*{lim}_{n\to\infty}f_{n}=0\quad{\mathrm{sur~}}\mathbb{R}^{*}\quad({\mathrm{CU)}}$, $\operatorname*{lim}_{n\to\infty}f_{n}\left(0\right)=+\infty$, $\operatorname*{lim}_{n \rightarrow \infty}\int_{-\infty}^{+\infty}f_{n}\left(t\right)\,\mathrm{d}t=1$
- $\sum_{n=-\infty}^{n=+\infty}\delta\left(t-n a\right)=\frac{1}{a}\sum_{n=-\infty}^{n=+\infty}\delta\left(\frac{t}{a}-n\right)$ 

## Probabilités
### Var continues
- VA $\mathcal{C}$ -> val X = ensemble continu => défini une densité de probabilité $\rho$ tq au 1er ordre : $P_X(]x,x + dx]) := P(x < X(\omega ) ≤ x + dx) \approx \rho(x) dx$ et donc on a $P_X (]a,b]) = P(a < X(\omega) \le b) =\int^b _a \rho(x) dx$
- VA $\mathcal{C}$ et Dirac -> $\rho(x)=\sum_{i \in I}p(x_{i}) \delta(x-x_{i})$ 
- $\mathbb{E}$ VA $\mathcal{C}$ -> $\mathbb{E}(X)=\int_{-\infty}^{\infty}x\rho(x)\mathrm{d}x$ 
- Formule transfert VA $\mathcal{C}$ -> $\mathbb{E}(f(X))=\int_{-\infty}^{+\infty}\rho(x)f(x)~\mathrm{d}x$ 
- $\mathbb{V}$ VA $\mathcal{C}$ -> $\sigma^{2}(X)=\int_{-\infty}^{\infty}(x-\mu(X))^{2}\rho(x)~\mathrm{d}x$ 
**Couple VA $\mathcal{C}$  X,Y
- $\mathbb{P}$ conjointe couple -> $P({x < X ≤ x + dx} \cap {y < Y ≤ y + dy}) \approx \rho(x, y) dx dy$ 
- Normalisation -> $\int_{-\infty}^{+\infty}\int_{-\infty}^{+\infty}\rho(x,y)\ \mathrm{d}x\ \mathrm{d}y=1$
- Indep -> ssi $\exists$ 2 f° tq $\rho(x,y)= \phi(x)\psi(y)$ (THM transfert) => $\mathbb{E}(XY)=\mathbb{E}(X)\mathbb{E}(Y)$ 
- Distribut° $\mathbb{P}$ $\sum$ -> $\rho_{Z}(z)=\int_{-\infty}^{+\infty}\rho(x,z-x)dx$ si indep => $\rho_{Z}(z)=\int_{-\infty}^{+\infty}\phi(x)\psi(z-x)\;\mathrm{d}x$ 
- f° transfer -> $\mathbb{E}(f(X,Y))=\int_{-\infty}^{+\infty}\int_{-\infty}^{+\infty}\rho(x,y)f(x,y)dxdy$ 
- Corrélation -> 