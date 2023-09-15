### 🇺🇸  & 🇫🇷 
**Auteurs: Laurent BEYSSON**
# Modèle d'agrégation et de stockage dynamique  

 
# Robotics Club
![r2d2_robby](https://github.com/LordGrrr/Cube-Kicker/assets/134517577/ef23f8a0-8f24-4a0b-88fb-2806426ac8ca)

## Xand and Xor
**Hardware to Software**

```ruby
HARDWARE:
XnOr      Xor
0 0 - 1   0 0 - 0
0 1 - 0   0 1 - 1
1 0 - 0   1 0 - 1
1 1 - 1   1 1 - 0

MIDDLEWARE & SOFTWARE:
Xand                  Xor
Xor Xor   - Xand      Xor Xor   - Xor
Xor Xand  - Xor       Xor Xand  - Xand
Xand Xor  - Xor       Xand Xor  - Xand
Xand Xand - Xand      Xand Xand - Xor
```

## Yand and Yor _(to do)_
**Software to Hardware**
```ruby
(21): Input: 2, Output: 1 > {Sensor} 
Middleware (22):
  (Xand, Xor) into sequence (Software)
  (Yand, Yor) bind 'n' bound (Middleware) and bonded (Hardware) process. 
(12): Input: 1, Output 2 > {Motor}  

```
# Algorithme et Architecture
## Oneway direction
**It is a causal Reality.**  
### Main Carrier, OneShot Concept
> Hardware / Middleware  
  
**OneShot Open a parenthesis and never close it.**
### Algorithm (22) of the OneShots   
![265223652-86f56935-ad05-4e02-90fc-d3987bb3fe48](https://github.com/LordGrrr/Cube-Kicker/assets/134517577/5e2adc60-3ab8-4858-a079-4e8196d525d8)  
![265223655-fe2e7cc5-761d-42c5-aaf7-45a8724c6032](https://github.com/LordGrrr/Cube-Kicker/assets/134517577/52fc16a3-aace-4e31-b6cf-aefe35c4563f)  
 

[Escape-Game's binding-wire](https://github.com/LordGrrr/Escape-Game-tech-workout/wiki/I.-The-Threads-of-Conscience#concept-du-coup-unique)


### Event Capture, FirstShot Concept
**FirstShot occurs only when a parenthesis is closed.**
  
> Middleware / Software
### Algorithm Time-Linking and Contextual-Binding
![Cube-Kicker_ algo drawio](https://github.com/LordGrrr/Cube-Kicker/assets/134517577/839eaecb-6825-482b-bd51-789c3920c422)
 

## It's full of Vectors
```ruby
Semantic:
Endogenous: What comes from within.
Exogenous: What comes from outside.
```


```ruby
{something}

1 +> 1 ⇒ 1
1 -> 1 ⇒ 0
Soit il y a quelque chose, soit il n'y a rien. Toujours en plus au minimum...
```

```ruby
Input: [+1; -1[
Endo ⇒ Exo  

Input: [+1; -1]
Endo ⇔ Exo  

Input: ]+1; -1]
Endo ⇐ Exo  

Input: ]+1; -1[
Endo = Exo  
```
## Buffering
```
1: {case_A} => Melt();
2: {case_B} => Bind();
3: {case_C} => Update_Matrices();
4: {case_D} => Update_Matrices();
5: {case_E} => Link();
6: {case_F} => {something}
7: {something_else} => Defined in Context
```

### Stack Exception 
```C#
ExceptionType = {none, overflow, overload}

void OnOverflow(Context c) {
   c.exception = ExceptionType.overflow;
   Treat(c);
}

void OnOverload(Context c) {
   c.exception = ExceptionType.overload;
   Treat(c);
}

void Treat(Context c) {

   switch(c.layer) {
      case Layer.hardware:
         switch(c.exception) {
            case ExceptionType.overload: {case_A}; break;
            case ExceptionType.overflow: {case_B}; break;
            default:
               {something_else}
               break;
         }
         break;

      case Layer.middleware:
         switch(c.exception) {
            case ExceptionType.overload: {case_C}; break;
            case ExceptionType.overflow: {case_D}; break;
            default:
               {something_else}
               break;
         }
         break;

      case Layer.software:
         switch(c.exception) {
            case ExceptionType.overload: {case_E};break;
            case ExceptionType.overflow: {case_F};break;
            default:
               {something_else}
               break;
         }
         break;

      default:
         {something_else}
         break;
   }
}
```
## Tempo
### Recursive Process
_There is always a Delta between two things._  

```C#
~ Depends on.
- Causal.
Time sequence: [0][1][2]~[3]-[4]

PhaseType = {Echo, Support, Trigger, Reconstruction, Buffering,  Vector}

Phase description:
   #0:[A/D] Impulse / Echo
   #1:[B/C] Support / Reconstruction
   #2:[C/B] Reconstruction / Support 
   #3:[D/A] Vector / Impulse

int cnt = Iteration Counter [0 to 4]
```
```C#
Context Process(Context c, int cnt) {

   switch(Context.phase) {
      case PhaseType.Impulsion: 
         if (c.association)
            Context.phase = PhaseType.Support;
         else
            Context.phase = PhaseType.Reconstruction;

         c = Process(c, 1);
         break;

      case PhaseType.Support:  
         c.phase = PhaseType.Buffer;
         c = Process(c, -1);
         c.phase = PhaseType.Trigger;
         if (c.association) {
            Update_Buffer_Weight();
            c = Process(c, 4);
         }
         else
            c = Process(c, 2)
         break;

      case PhaseType.Trigger:
         {something}
         break; 

      case PhaseType.Vector:
         c = Process({something_else}, 0);
         break; 

      case PhaseType.Reconstruction:
         c.phase = PhaseType.Buffering;
         c = Process(c, 2); 

         if !c.association
            phase = PhaseType.Vector; 
            c = Process({something_else}, 0);
         else
            return(c);
         break;

      otherwise:  // c.phase = PhaseType.Echo;
         if (c.layer == Layer.Hardware)
            AutoShutdown(c);
         else if (c.layer == Layer.Middleware)
            Isolate(c);
         else if (c.layer == Layer.Software)
            Destroy(c);

         return(c);

         break;
   }
}

```
  
```ruby
> Quantity ⇒ Middleware/Software.   
> Weight ⇒ Hardware/Middleware.
```



## Coder & Debugger
### Attract and Repulse
```ruby
Note:
   Attract & Attract = Attract²
   Attract & Repulse = Run-away
   Repulse & Repulse = 180°
```
```
War-Head Seed (22)
  ├─ Attract 
  │    ├─ Attract 
  │    └─ Repulse
  └─ Repulse
       ├─ Attract 
       └─ Repulse

Tool Set (24)
  ├─ Functions
  │    ├─ Echo
  │    ├─ Filter
  │    ├─ Support
  │    └─ Vector
  └─ Input Reconstruction
       ├─ Attraction
       │    └─ Run-Away
       │         └─ Vector
       ├─ Repulsion
       │    └─ Run-Away
       │         └─ Vector
       ├─ {free_slot}
       └─ {free_slot}
```
### Conditional  
```ruby
cnt = Iteration Counter;
context = {module}

if [cnt].phase == PhaseType.Echo {
   fn = Filter({module});
   exception = ExceptionType.Filter;
}
else if [cnt].phase == PhaseType.Filter) {
   fn = Filter();
   exception  = ExceptionType.Filter;
}
else if [cnt].phase == PhaseType.Support {
   fn = Vector();
   exception  = ExceptionType.Buffer;
}
else if [cnt].phase == PhaseType.Association {
   fn = {something}
   exception  = ExceptionType.Association;
}
else if {
   #if Layer.hardware
      AutoShutdown({module});
   #end_if

   #if Layer.middleware
      Isolate({module});
   #end_if

   #if Layer.software
      Destroy({module});
   #end_if
}

Continue(A,B);
```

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

# Natural division (morphic 42) 
## Priority-Process
```
White and Black:
   [A/D] Echo
   [B/C] Support
   [C/B] Reconstruction
   [D/A] Vector 
```
```ruby
A is foreground 
D is background 

Weight Division  
   ├─ [A] = 1
   ├─ [B] = 1
   │  Ω ├─ slot = 0.5 ½
   │    └─ slot = 0.5 ½
   ├─ [C] = 1
Α  │     ├─ slot = 0.5 ½
   │   Ω │  Ω ├─ slot = 0.25 ¼
   │     │    └─ slot = 0.25 ¼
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
> Α:_1x 4 et Ω:11 x 2_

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


## GPU Tracking CANVAS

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

# Random Exemples
🇫🇷: Une **Logique** ça se suit. Elle est donc issue d'un **Cheminement** qui lui, à lieu dans un **Contexte**.  
🇺🇸: **Logic** follows. It therefore comes from a **Pathway** which takes place in a **Context**.
## Géométrie Relationnelle et Spatiale
### StarGate
```ruby
#0 Zéro:..0 - Point Nodal.
#1 Un:.....+1 - Premier cercle, Triangle.
#2 Deux:.....+2 - Second cercle, Carré
#3 Trois:......+3 - Troisième cercle, l'Espace.

```
## Géométrie Dimensionnelle Spatio-Temporelle

```ruby
#0 Zéro: Origin => Référenciel, Time-Stamp.
#1 Un: 1D => Axe (Axiom), segment (Vector), fil temporel (Curve).  
#2 Deux: 2D => Plan.
#3 Trois: 3D => Volume.
```

## Les Règles du JEU
``` ruby
<0> La première des règles est:
<0.1> AUCUNE Règle!
<1> La deuxième règle est:
<1.1> PaS beSoin dE DemAndEr, elLe eST En faCe De tOi.
<2> ...
```

```
Console:
...Protocol Prime Nexus ORIGIN started (00:17 samedi 27 août 2023 UTC+1)
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$
Dream Team Alpha BEYSSON online.
Same player shoot again et bonne journée.
```
## Domaine de Psyché
**Relation** entre distance spatiale & distance temporelle
## Domaine de Conscience
**Relation** non-distance spatiale & non-distance temporelle
## Auto-Réflexivité
Les Domaines de Conscience et de Psyché sont inter-changeables.

## Draft Zone
# ☯

## Rutabaga
![Rutabaga_raw](https://github.com/LordGrrr/Cube-Kicker/assets/134517577/86f56935-ad05-4e02-90fc-d3987bb3fe48)
![Rutabaga](https://github.com/LordGrrr/Cube-Kicker/assets/134517577/fe2e7cc5-761d-42c5-aaf7-45a8724c6032)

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

