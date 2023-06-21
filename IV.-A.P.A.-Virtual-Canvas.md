## Coder & Debugger (De 1 vers 2 et de 2 vers 1) 
### To do
* _temp:If bug detected (meaning without active-filter), the command `PAUSE` is thrown._
* _Mot-clef/Champs: ..._

***

### Player level 1 to 4
**(Warning: Any player can be downgraded and reach the OOPS level (zero))**
### Virtual Canvas is made of 5 Slots  only [ABCDE]
### For this present case, Data slots are [ACE] and function slots are [BD]:
* Data slots maximum value is 1 thing for level 1, 2 things for level 2, 3 things for level 3 and 4 things for level 4. _Should be simple..._
* Function slots maximum value  is  factorial of player level.
### IMPORTANT: [E] is always the resultant.

**Canvas logical gates: `And NOT`, `Or NOT`, `Xand`**
###
**New logical gate: `Yand` `Yor` and `INV` (going to base n)**

###
temp: Where Xand (`XnOR`) makes the bridge between classic and now, between CPU and GPU.
###
_"When coding, the use of `NOT` is very frequent. A developer manage easily its behavior but throw the hardware towards the user, this shift can't be difficult to perceive."_

### Function slots are:
* Associative for integration to the Core-engine state.
* Dissociative for analyzes (representation) and to be apply (`OR NOT`) on the fitting function (Time-Binding).
***
Associative Mode: 10 possible combinations for level 2:
* `1 thing  + 1 thing  => 1 thing  ` OneShot `XnOR Manual`
* `1 thing  + 1 thing  => 2 things ` Addition
* `2 things + 1 thing  => 1 things ` Free
* `1 thing  + 2 things => 1 thing  ` Free
* `2 things + 1 thing  => 3 things ` Addition
* `1 thing  + 2 things => 3 things ` Addition
* `2 things + 2 things => 1  thing ` OneShot `XnOR Auto`
* `2 things + 2 things => 2  things` Free
* `2 things + 2 things => 3  things` Free
* `2 things + 2 things => 4  things` Addition


***
Dissociative Mode: 4 possible combinations (relative to [ABCD]) for all levels:
* `0! => FirstShot`
* ` 1! + 1!  => 2 things`
* `(1  + 1)! => 2 things`
* ` 2! + 2!  => 4 things`
* `(2  + 2)! => 24 things`

## [13] Séquentiel
* 1 + 3 = 4
## [42 - 24] Parallèle, Stream
* 2 * 2 = 4 `semi-automatique`
* 2 + 2 = 4 `manuel`
* 2² = 4 `automatique`

* A:[What_ever] B:[*] C:[(-1)] D:[=] E:[mon_cul]. Sous entendu C = A:[(] B:[-] C:[] D:[)] | Oops, pas de résultante [E]! C contient donc un sous-canvas.
## Opérateurs Arithmétique:
### Plus [+] et Moins [-]
## Opérateurs de Flux

1. **22 seed** _carrier wave_ [(John Conway Look 'n' Say)](https://en.wikipedia.org/wiki/Look-and-say_sequence)
2. **OneShot**
3. **aSync**
4. **dSync** `OR NOT` (Conditional state before integration is the last chance before not editable. _Principle of causality_) `WITH OR WITHOUT` active-filter because bugs can occur `SHIT HAPPENS`.
5. **Sync** `XAND `(XnOR)
### Anti-Sync is auto-integrated. `SECURITY`
Contexte:
* `ONLY IF`: Quand une porteuse à été trouvé, un **filtre-actif** y est automatiquement généré. 
* `WHAT EVER`: Quand une porteuse à été trouvé mais aucun filtre n'a été généré **(Warning: reaching `stack-overflow`)**. 
* `MAGIC`: Un **filtre-actif** à été généré mais on ne sait pas pourquoi.
***
* `non-thing`: Everything except `thing`. (Mise en avant par [Alfred Korzybski](https://en.wikipedia.org/wiki/Alfred_Korzybski))

### Natural divsion
* **[A]:** 1 * **I** => 1 thing = 1
* **[B]:** 0.5 * **II** => 2 things = 1
* **[C]:** 0.25 * **IV** => 4 things = 1
* **[D]:** 0.125 * **VIII** = > 8 things = 1

***
# Référentiels & Configurations
## Référentiels
### Géométrie Temporelle:
* **Zéro:** Allumage
* **Un:** Départ
* **Deux:** Reconnaitre
* **Trois:** Suivre
***
**CANVAS:**
* A: `carrier_wave_index`
* B: `firstShot`
* C: `mainShot`
* D: `secondShot`
* E: `active-filter`
* If (E is null) _meaning without active-filter_
* * a command is thrown and E become the canvas it self. The Limit occurs when stack overflow is reached.
***


