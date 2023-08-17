# _Draft Page_
## Model d'agrégation et de stockage dynamique  
**Auteurs:** Paula, Federica & Laurent.

# Xand and Xor
```ruby
1 +> 1 => 1
1 -> 1 => 0

Xand = XnOr = ~(Xor & Xor)

Xor && Xor => Xand (Endo)
Xor && Xand => Xor
Xand && Xor => Xor
Xand && Xand => Xand (Exo)
```

# Yand and Yor
Input: 2, Output: 1 > Sensor  
In Between: Xand, Xor  
Input: 1, Output 2 > Motor  
```
```
# Géométrie Temporelle
### Algorithme 
![Algo drawio (12)](https://github.com/LordGrrr/Cube-Kicker/assets/134517577/86ea4199-aec2-44d6-9475-8cec380608ba)

## Tempo
### Tchou-Tchou le p'tit train 1 + 1 = 1Δ where 1Δ is the reason I live in, is free will.  
_There is always a Delta between two things._  
_Tu te dois d'être toujours pour le moment d'après._  
```ruby
Input: [+1; -1[
Endo => Exo  

Input: [+1; -1]
Endo <=> Exo  

Input: ]+1; -1]
Endo <= Exo  

Input: ]+1; -1[
Endo = Exo  
```
```
~ Depends on.
- Causal.
Time sequence: [0][1][2]~[3]-[4]

[0]:Impulsion
> Echo ?
[1]:Reconstruction
> Support ?
[2]:Association
> Vector ?
[3]: Buffering
> Filter ?
[4]: Overflow (Quantity) / OverLoad (Weight)
> Taxonomy ?
```

## OneShot Concept
### Thread:1 
```ruby
{une_chose}
*0 #0: Zéro: Allumage
Delta
<1> 1: Un: Départ
Delta
*2 #2: Deux: Reconnaitre 
*3 #2.5: (Xand)
*4 #2.51: => OneShot Trigger
Delta
*5 #3: Trois: Suivre
*6 #3.5: (Xand)
*7 #3.51 => {autre_chose}
```
### Thread:1 
```ruby
{une_chose}
*0 #0: Zéro: Allumage
Delta
*1 #1: Un: Départ
Delta
<2> 2: Deux: Reconnaitre 
<3> 2.5: (Xand)
<4> 2.51: => OneShot Trigger
Delta
*5 #3: Trois: Suivre
*6 #3.5: (Xand)
*7 #3.51 => {autre_chose}
```
### Thread:2
```ruby
{une_chose}
<0> 0: Zéro: Allumage
Delta
*1 #1: Un: Départ
Delta
*2 #2: Deux: Reconnaitre 
*3 #2.5: (Xand)
*4 #2.51: => OneShot Trigger
Delta
*5 #3: Trois: Suivre 
*6 #3.5: (Xand)
*7 #3.51 => {autre_chose}
```

## Coder & Debugger
### Conditional  
```
War-Head Seed (22)
  ├─ Aimer
  │    ├─ Aimer
  │    └─ Détruire
  └─ Détruire
       ├─ Aimer
       └─ Détruire

Tool Set (24)
  ├─ Functions
  │    ├─ Echo
  │    ├─ Filter
  │    ├─ Support
  │    └─ Vector
  └─ Input
       ├─ Séduire 
       │    ├─ Attraction
       │    └─ Run-Away
       │         └─ Vector
       └─ Dégouter
            ├─ Répulsion 
            └─ Run-Away
                 └─ Vector
```

```ruby
If [0]:(Echo) {
   A = Filter
   B = Support
} [1] = (A Xor B or A Xand B)

If [1]:(Filter) {
   A = Filter
   B = null
} [2] = ???

If [1]:(Support) {
   A = [-1]
   B = Vector
} [2] = (A Xor B or A Xand B)

```
## Stream CANVAS
### 2² => 2^n

```ruby
Sequential.
GPU Matrices X:4 elements by Y:4 lines by Z:4 columns
```
</details>

<details>
  
<summary> 1 sequence </summary>
  
```
Thread (11)
  └─ Pass A
     └─ Ite 1 
        └─ Ite 2 
           └─ Ite 3 
              └─ Ite 4 
                 └─ Pass B
                    └─ Ite 1
                       └─ Ite 2
                          └─ Ite 3
                             └─ Ite 4
                                └─ Pass C
                                  └─ Ite 1
                                     └─ Ite 2
                                        └─ Ite 3
                                           └─ Ite 4
                                              └─ Pass D
                                                 └─ Ite 1
                                                    └─ Ite 2
                                                       └─ Ite 3
                                                          └─ Ite 4
```
</details>
  
```
  Pass A (Ignition)        Pass B (First Shot)       Pass C (Second Shot)     Pass D (Automated)
        a   b   c   d            a   b   c   d            a   b   c   d            a   b   c   d
Ite 1: [x]>[ ] [ ] [ ]   Ite 1: [x]>[_]>[.]>[o]>  Ite 1: [x]>[_]>[.]>[o]   Ite 1: [x]>[_]>[.]>[o]> 
Ite 2: [o]>[x]>[ ] [ ]   Ite 2: [o]>[x]>[_]>[.]>  Ite 2: [o]>[x]>[_]>[.]>  Ite 2: [o]>[x]>[_]>[.]> 
Ite 3: [.]>[o]>[x]>[ ]   Ite 3: [.]>[o]>[x]>[_]>  Ite 3: [.]>[o]>[x]>[_]>  Ite 3: [.]>[o]>[x]>[_]>
Ite 4: [_]>[.]>[o]>[x]>  Ite 4: [_]>[.]>[o]>[x]>  Ite 4: [_]>[.]>[o]>[x]>  Ite 4: [_]>[.]>[o]>[x]>
```

After 64 Iterations, all slots are fed and the matrice can be read every n iteration steps.
## Géométrie Relationnelle et Spatiale
### StarGate
```ruby
#0 Zéro:..0 - Point Nodal.
#1 Un:.....+1 - Premier cercle, Triangle.
#2 Deux:.....+2 - Second cercle, Carré
#3 Trois:......+3 - Troisième cercle, l'Espace.

```
## Géométrie Dimensionnelle Spatio-Temporelle
### D2R2 (Alias Robby)
```ruby
#0 Zéro: Origin => Référenciel, Time-Stamp.
#1 Un: 1D => Axe (Axiom), segment (Vector), fil temporel (Curve).  
#2 Deux: 2D => Plan.
#3 Trois: 3D => Volume.
```

## Switches (22)

<details>
<summary> <b>2! + 2!</b> </summary>
  
```
a  (A  B)    b  (A  B) 
⚪(⚫⚪) + ⚫(⚪⚫)
  
a  (A  B)    b  (A  B) 
⚪(⚫⚪) + ⚫(⚫⚪)
  
a  (A  B)    b  (A  B) 
⚪(⚪⚫) + ⚫(⚫⚪)
  
a  (A  B)    b  (A  B) 
⚪(⚪⚫) + ⚫(⚪⚫)
```
  
</details>  

![Switches drawio (1)](https://github.com/LordGrrr/Cube-Kicker/assets/134517577/20880856-98a3-42f9-b509-84993a754129)

## Natural division (morphic 42)
```
A is foreground
D is background

Division
 Ω ├─ [A] = 1
   ├─ [B] = 1
 Ω │  Ω ├─ slot = 0.5 ½
   │    └─ slot = 0.5 ½
   ├─ [C] = 1
   │     ├─ slot = 0.5 ½
   │   Ω │  Ω ├─ slot = 0.25 ¼
 Ω │     │    └─ slot = 0.25 ¼
   │     └─ slot = 0.5 ½
   │        Ω ├─ slot = 0.25 ¼
   │          └─ slot = 0.25 ¼
   └─ [D] = 1
        ├─ slot = 0.5 ½
        │    ├─ slot = 0.25 ¼
      Ω │  Ω │  Ω ├─ slot = 0.125 ⅛
        │    │    └─ slot = 0.125 ⅛
        │    └─ slot = 0.25 ¼
        │       Ω ├─ slot = 0.125 ⅛
        │         └─ slot = 0.125 ⅛
        └─ slot = 0.5 ½
             ├─ slot = 0.25 ¼
           Ω │  Ω ├─ slot = 0.125 ⅛
             │    └─ slot = 0.125 ⅛
             └─ slot = 0.25 ¼
                Ω ├─ slot = 0.125 ⅛
                  └─ slot = 0.125 ⅛
       
```

## Domaine de Psyché
**Relation** entre distance spatiale & distance temporelle
## Domaine de Conscience
**Relation** non-distance spatiale & non-distance temporelle
## Auto-Réflexivité
Les Domaines de Conscience et de Psyché sont inter-changeables.

# ☯
```
1! = 1
2! = 2

3! = 6

4! = 24

5! = 120

6! = 720
7! = 5040
8! = 40320
```

```
Seed (44)
 ├─ 2 + 2
 │   └─ 4
 ├─ 2! + 2!
 │   └─ 4 
 ├─ 2 * 2
 │   └─ 4 
 └─ 2²
     └─ 4
```
## ⊕⊖⊗⊘⊙⊚⊛
⚪ time translation ⚫
  
⚪ time division ⚪⚪
  


## ○● ◉⊚⊙◯⬤◯☢
## ⊲⊳⊶⊷αβΩγδ∞☠☮♾
## ⭕🟤🔴🔵🟠🟡🟢🟣⚪⚫
## ⚇⚉ ➀➁➂➃➄➅➆➇➈➉‣•⁂⁑⁎⁚⁛⁜⁝⁞🞴🞺🞿
## ↀ🙾🙿
```
 ⭕
  └─⚪⚫
      └─ ⊗⊚
Root
  └─ Booleans: True ⚪, False ⚫
       └─ Logics: And ⊕, Or ⊚
            └─ Polarity (+), (-)
                 └─ Similarity (++),(--)
                      ├─ (++) Or (--)
                      │    ├─ Magnetism
                      │    │    └─ {+-} = {-+} = (++)(--)
                      │    └─ Run-away
                      │         └─ [+[- = -]+]
                      └─ -)(+ And +)(-
                           ├─ Similarity
                           │    └─ (++) Or (--)
                           └─ Run-away
                                └─ [-[+ = +]-]
```
##
> Xand = XnOr
  
**Xand** (22) / **Yand** _inputs:(21); outputs:(12)_
  
**Xor** (22) / **Yor**  _inputs:(21); outputs:(12)_
##
### Player level 1 to 4
**(Warning: Any player can be downgraded and reach the OOPS level (zero))**
### Virtual Canvas is made of 5 Slots  only [ABCDE]
### For this present case, Data slots are [ACE] and function slots are [BD]:
* Data slots maximum value is 1 thing for level 1, 2 things for level 2, 3 things for level 3 and 4 things for level 4. _Should be simple..._
* Function slots maximum value  is  factorial of player level.
  
**[E] is always the resultant.**

**Canvas logical gates: `And NOT`, `Or NOT`, `Xand`**
###
**Input/Output logical gates: `Yand` `Yor` and `INV` (going to base n)**

###
 Xand (`XnOR`) makes the bridge between CPU and GPU.

### Function slots are:
* Associative for integration to the Core-engine state.
* Dissociative for analyzes (representation) and to be apply with the fitting function (Time-Binding).
##
Associative Mode: 10 possible combinations for level 2:
* `1 + 1 => 1 ` OneShot `XnOR Manual`
* `1 + 1 => 2 ` Addition
* `2 + 1 => 1 ` Free
* `1 + 2 => 1 ` Free
* `2 + 1 => 3 ` Addition
* `1 + 2 => 3 ` Addition
* `2 + 2 => 1  ` OneShot `XnOR Auto`
* `2 + 2 => 2  ` Free
* `2 + 2 => 3  ` Free
* `2 + 2 => 4  ` Addition

## Parallèle, Stream
* 2! + 2! = 4 `switch`
* 2 + 2 = 4 `manuel`
* 2 * 2 = 4 `semi-automatique`
* 2² = 4 `automatique`


##
Dissociative Mode: 4 possible combinations (relative to [ABCD]) for all levels:
* `0! => FirstShot`
* ` 1! + 1!  => 2 `
* `(1  + 1)! => 2 `
* ` 2! + 2!  => 4 `
* `(2  + 2)! => 24 `
* `3!  + 3! => 12 `
* `(3  + 3)! => 720`

## Opérateurs Arithmétique:
### Plus [+] et Moins [-]
## Opérateurs de Flux

1. **22 seed** _carrier wave_ 
2. **OneShot**
3. **aSync**
4. **dSync** `OR NOT` (Conditional state before integration is the last chance before not editable. _Principle of causality_) `WITH OR WITHOUT` active-filter because bugs can occur `SHIT HAPPENS`.
5. **Sync** `XAND `(XnOR)
### Anti-Sync is auto-integrated. `SECURITY`
Contexte:
* `ONLY IF`: Quand une porteuse à été trouvé, un **filtre-actif** y est automatiquement généré. 
* `WHAT EVER`: Quand une porteuse à été trouvé mais aucun filtre n'a été généré **(Warning: reaching `stack-overflow`)**. 
* `MAGIC`: Un **filtre-actif** à été généré mais on ne sait pas pourquoi.
##
* `non-thing`: Everything except `thing`. (Mise en avant par [Alfred Korzybski](https://en.wikipedia.org/wiki/Alfred_Korzybski))
##

***

