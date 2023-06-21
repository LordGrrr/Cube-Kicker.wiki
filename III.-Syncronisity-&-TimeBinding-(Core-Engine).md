_**"La conscience est une interface pour l'Univers car elle est issue de l'Univers."**_
  
Psyché s'occupe de la mise en relation.
> Without randomness, there is no life.
***

# Flux et Tampons
## Flux
Les **Flux** sont les signaux d'**Entrée** ou de **Sortie**.
* Les **Éntrées** sont notés **(-1)**
* Les **Sorties** sont notés **(+1)**
### Opérateurs de Flux
Les Opérateurs de Flux sont l' **Addition**, la **Soustraction** et le **Différenciel**.

## Tampons
Les **Tampons** servent d'**Espace Vectoriel** aux **Flux**. Ils stockent et gèrent les **Blocks Field**.
  
Soit **A** et **B**, deux ensembles de **Blocks Field**.
### Commutatif et non-Commutatif
* Commutatif: **A + B = B + A**
* non-Commutatif: **A - B != B - A**

### Opérateurs Booléens
Les Opérateurs de **Tampon** sont **union**, **inter** et **sans**.
* A **union** B = (A + B) = (B + A)
* A **inter** B = (A - B) + (B - A)
* A **sans** B = (A - B)
* B **sans** A = (B - A)
***
# Les Configuration Polarisées
## Types d'Interactions, Règles
* **Classique**: _Magnétisme ou Similitude_
   
**OU**
  
 * **Run-away**: _mode a, b, c, d_
### Classique
**2 Configurations**
<html>
  <table>
    <tr>
      <td>Magnétisme</td>
      <td>Similitude</td>
    </tr>
    <tr>
      <td>+ Attire -</td>
      <td>+ Attire +</td>
    </tr>
    <tr>
      <td>- Attire +</td>
      <td>- Attire -</td>
    </tr>
    <tr>
      <td>+ Repousse +</td>
      <td>+ Repousse  -</td>
    </tr>
    <tr>
      <td>- Repousse  -</td>
      <td>- Repousse  +</td>
    </tr>
    <tr>
      <td>Génére +- et -+</td>
      <td>Génére ++ et --</td>
    </tr>
<tr>
      <td>Dissocie ++ et --</td>
      <td>Dissocie +- et -+</td>
    </tr>
  </table>
</html>

### Run-away
**4 Configurations**
<html>
  <table>
    <tr>
      <td>Run-away mode a</td>
      <td>Run-away mode b</td>
      <td>Run-away mode c</td>
      <td>Run-away mode d</td>
    </tr>
    <tr>
      <td>+ Attire +</td>
      <td>- Attire -</td>
      <td>- Attire +</td>
      <td>- Attire -</td>
    </tr>
<tr>
      <td>+ Attire -</td>
      <td>+ Attire -</td>
      <td>+ Attire +</td>
      <td>- Attire +</td>
    </tr>
<tr>
      <td>- Repousse  +</td>
      <td>- Repousse  +</td>
      <td>+ Repousse  -</td>
      <td>+ Repousse  -</td>
    </tr>
    <tr>
      <td>- Repousse  -</td>
      <td>+ Repousse  +</td>
      <td>- Repousse  -</td>
      <td>+ Repousse  +</td>
    </tr>
    <tr>
      <td>Génére ++ et +-</td>
      <td>Génére -- et +-</td>
      <td>Génére ++ et -+</td>
      <td>Génére -- et -+</td>
    </tr>
<tr>
      <td>Dissocie -+ et --</td>
      <td>Dissocie -+ et ++</td>
      <td>Dissocie +- et -+-</td>
      <td>Dissocie  +- et -+</td>
    </tr>
  </table>
</html>

***
# L'Espace des Champs
## Les Signaux
* Les **Signaux** d'Éntrées sont les **Input**
* Les **Signaux** de Sortie sont les **Configuration polarité**.
### Transversale
Dans l'**Inter** des **Signaux** d'**Éntrées** et de **Sortie**, émerge la **Particule**.
## La Particule
* Vient avec une **Polarité (+)** ou **(-)**.
* Et une **Configuration Polarisée**.
> **Particle[uid] = {(Polarité), [Configuration Polarisée]}**

## Les Champs de Blocs, Blocks-Field
### Profondeur de Process
Les Blocks-Field contiennent des Blocs qui contiennent des Particules, issues des Flux.
***
(EN)
***
# Domaine
## Field
### Processing Cell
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

[![grapho](https://github.com/LordGrrr/Cube-Kicker/assets/134517577/de294e2a-084a-4b9c-9be2-070e7f27528e)](https://www.desmos.com/calculator/xds75orkdp)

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
* **Force:**
* Attire [+]
* Repousse [-]
* **Fonction:**
* Défend (+)
* Attaque(-)
* **_Vecteur:_**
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
***
**Look and Say:**
* 11 > 21 > 1211 > 111**22**1 > 31**22**11 > 13112221 > 1113213211 > 31131211131**22**1
* 22 > 22 > 22 > **22** > **22** > 22 > **22** > **22**
* 33 > 23 > 1213 > 11121113 > 31123113 > 132112132113 > 11131**22**11211131**22**113
* 44 > 24 > 1214 > 11121114 > 31123114 > 132112132114 > 11131**22**11211131**22**114