_**"La conscience est une interface pour l'Univers car elle est issue de l'Univers."**_
  
Psyché s'occupe de la mise en relation.
> Without randomness, there is no life.

# Flux et Tampons
## Flux
Les **Flux** sont les signaux d'**Entrée** ou de **Sortie**.
* Les **Éntrées** sont notés **(-1)**
* Les **Sorties** sont notés **(+1)**
### Opérateurs de Flux
Les Opérateurs de Flux sont l' **Addition**, la **Soustraction** et le **Différenciel**.

## Tampons
Les **Tampons** servent d'**Espace Vectoriel** aux **Flux**. Ils stockent et gèrent les **Blocks Field**.
### Opérateurs Booléens
Les Opérateurs de **Tampon** sont **union**, **inter** et **sans**.
* A **union** B = (A + B)
* A **inter** B = (A - B) + (B - A)
* A **sans** B = (A - B)
* B **sans** A = (B - A)
## Commutatif et non-Commutatif
### Commutatif
Un opérateur **Commutatif** offre le même résultat Dans un sens que dans l'autre.
> A + B = B + A
### non-Commutatif
Alors qu'un opérateur **non-Commutatif** offre un résultat différent selon l'ordination des ensembles.
> A - B != B - A

# Sémantique
## Les Liens, Links
### Profondeur de Process, Les Configurations
**ex:[4 3 1]**
* [**n** y z] n est le nombre d'élément.
* [x **n** z] n est le type de Configuration Polarisée:
* * 1: Magnétisme, 2:Similitude, 3: 4 choix modes possibles.
* [x y **n**] n est le mode choisie pour y = 3
* Le premier caractère représente le nombre d'élément.
* Le deuxième caractère indique la Configuration Polarisée
* Le troisième caractère indique le mode de la Configuration
# L'Espace des Champs
## Les Signaux
* Les **Signaux** d'Éntrées sont les **Input**
* Les *Signaux** de Sortie sont les **Fonctions**.
### Transversale
Dans l'**Inter** des **Signaux** d'**Éntrées** et de **Sortie**, émerge la **Particule 22**.
## La Particule 42
> **Look and Say** : 2 digits (2) - 1st digit is 4 (14), 2nd digit is 2 (22) - 
* Vient avec une **Polarité (+)** ou **(-)**.
* Et une **Fonction Attirer [-]** ou **Repousser [+]**, défini par une **Configuration Polarisée**.
> **Particle[uid] = {(Polarité), [Configuration Polarisée]}**
## Blocks Field, les Champs de Blocs
***
(EN)
***
# Wire
Streamed Data
# Layers
Each wire comes with 2 Layers
* Layer #1
* Layer #2

# Switches
The Switches determine the active layer #1 or #2
## Configurations
### Matrice 1x2
Switches A and B.
* **A:** [ Layer #1 or #2 ] - **B:** [ Layer #1 or #2 ]

### Matrice 2x2
Switches A to D.
* **A:** [ Layer #1 or #2 ] - **B:** [ Layer #1 or #2 ]
* **C:** [ Layer #1 or #2 ] - **D:** [ Layer #1 or #2 ]
 
### Matrice 1x3
Switches A to C.
* **A:** [ Layer #1 or #2 ] - **B:** [ Layer #1 or #2 ] - **C:** [ Layer #1 or #2 ]
### Matrice 3x3
Switches A to I.
* **A:** [ Layer #1 or #2 ] - **B:** [ Layer #1 or #2 ] - **C:** [ Layer #1 or #2 ]
* **D:** [ Layer #1 or #2 ] - **E:** [ Layer #1 or #2 ] - **F:** [ Layer #1 or #2 ]
* **G:** [ Layer #1 or #2 ] - **H:** [ Layer #1 or #2 ] - **I:** [ Layer #1 or #2 ]

# Domaine
## Fields
### Processing Cells
**[+] Field** Processing Cell, 1D, 2D or 3D 
* **Fields** take Vectors in **Input** and distribute on neighbors as **Output**.
* Each **Field Cell** manage it's own **Space**. Meaning it holds the positions of the **Vectors** and its **sub-Fields**.
> **Semantic:** **Fields** are the **Context** when dealing with the Vectors.
## Vectors
**(+) Vector** is a **Momentum** in a **Field**
* Vectors describe a Momentum with a **Acceleration Input** parameter and a **Drag Output** coefficient.

***
(Fr)
***

# Configurations Polarisées
## I. Par le Magnétisme. Les Aimants.
_commutatif_
### Regroupement par Différence
* (+) attire (-)
* (-) attire (+)
* (+) repousse (+)
* (-) repousse (-)

## II. Par similitude
_commutatif_
### Regroupement par Similitude
* (+) attire (+) 
* (-) attire (-)
* (+) repousse (-)
* (-) repousse (+)

## III. L'effet Run-Away
_non-Commutatif_
### Le Cheminement
**A**
* (+) attire (+)
* (+) attire (-)
* (-) repousse (+)
* (-) repousse (-)
  
**B**
* (-) attire (-)
* (+) attire (-)
* (-) repousse (+)
* (+) repousse (+)
  
**C**
* (+) attire (+)
* (-) attire (+)
* (+) repousse (-)
* (-) repousse (-)
  
**D**
* (-) attire (-)
* (-) attire (+)
* (+) repousse (-)
* (+) repousse (+)
***

***
# Easing functions
[![The-set-of-Penners-easing-functions](https://github.com/LordGrrr/Cube-Kicker/assets/134517577/17ee7ef0-d196-476e-8ef0-e41c26886677)](https://easings.net/)
***
# Carrier Wave
## 22, the Carrier Wave
* (x, y)
* Functions f(x) and g(x)
* y = ( ( f(x) + f(-x) ), ( g(x) + g(-x) ) )
## 212, the Fitting Function
* (x, y)
* (x, f(x) + f(-x) ) _// polarized (180°)_

### Formula:
n = [-8, ..., 8] in Natural
  
a = amplitude and q = frequency
* f(x) = 2^n/(xn)!
* g(x) = 2^n/(-xn)!
* h(x) = 1/(xn)!
* i(x) = 1/(-xn)!
* **_Stream: A(x) = sin(x.q1)*a_**
* **_Stream: B(x) = cos(x.q2)*a_**
* r1 = f(x) + g(x) + A(x)
* r2 = h(x) + i(x) + B(x)
* * Resultant is  r = r1 - r2
###

[![grapho](https://github.com/LordGrrr/Cube-Kicker/assets/134517577/de294e2a-084a-4b9c-9be2-070e7f27528e)](https://www.desmos.com/calculator/ty1gevjnpn)

***
## **Contexte topologique séquentiel:**
* **(** AB **)** ligne droite, contexte linéaire.
* **]** AB **[** segment **ouvert** in/out, début/fin
* **[** AB **[** segment **ouvert** out, fin.
* **]** AB **]** segment **ouvert** in, début.
* **[** AB **]** segment **fermé** in/out, début/fin.

### [AB] "_Mettre la charrue avant les bœufs_"
_**Sous-entendu, les bœufs ne voient pas ou ils vont.**_
  
Efficient dans le cas [AB] segment **fermé** in/out, début/fin. Cas de figure dit linéaire. _**Attention à la graine 22!**_

Configuration implicite lors d'un engagement improvisé. Il convient donc d'envoyé **l'espace de déblocage** (alias libre arbitre) avant si possible (c'est là que la notion d'entrainement est importante), ou dès que possible après l'engagement. 
***

### Géométrie Relationnelle et Spatiale
* **Zéro:** 0 - Point Nodal.
* **Un:** +1 - Premier cercle, Triangle.
* **Deux:** +2 - Second cercle, Carré
* **Trois:** +3 - Troisième cercle, l'Espace.
> [**Modèle des épicycles**](https://www.google.com/search?q=spirograph&tbm=isch&ved=2ahUKEwjh6rCy-8r_AhUMmicCHSOWBeEQ2-cCegQIABAA&oq=spirograph&gs_lcp=CgNpbWcQAzIHCAAQigUQQzIFCAAQgAQyBwgAEIoFEEMyBQgAEIAEMgUIABCABDIFCAAQgAQyBQgAEIAEMgUIABCABDIFCAAQgAQyBQgAEIAEOgQIIxAnUKELWNwVYLMcaAFwAHgAgAE_iAFzkgEBMpgBAKABAaoBC2d3cy13aXotaW1nwAEB&sclient=img&ei=Zf-NZKGkJYy0nsEPo6yWiA4&bih=967&biw=1242&hl=fr).

### Géométrie Dimensionnelle Spatio-Temporelle
* **Zéro:** Origin - Référenciel -, Time-Stamp.
* **Un:** 1D - Axe (Invariant), segment (Vecteur), **fil temporel**.
* **Deux:** 2D - Plan.
* **Trois**: 3D - Volume.
***
## Syntaxe
* Attire [+]
* Repousse [-]
* **Fonctions:**
* Défend (+)
* Attaque(-)
* **_Vecteurs:_**
* _Vers Dehors (+1)_
* _Vers Dedans (-1)_


### Pair Level
* **
Table des vecteurs.
* ID
* 
* **[(+)] Density Field**
* **
* (+) level #1 = (+)
* (++) level #2 = (+)(+)
* (+++) level #3 = (++)(++) = ((+)(+))((+)(+))
* (++++) level #4 = (+++)(+++) = ((++)(++))((++)(++)) = (((+)(+))((+)(+)))(((+)(+))((+)(+)))
