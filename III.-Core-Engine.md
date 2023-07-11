# _Draft Page_
_**“Consciousness is an interface for the Universe because it originated from the Universe.”**_
  
Psyche takes care of the linking.
  
> Without randomness, there is no life.
  
***

# Datagramme d'un Flux
> **Streamed Datagram**
```
Datagram
   ├─── uid: <uniqueID>
   ├─── Stream ID: <Stream.uid>
   └─── Data
         ├─── Channels: /* OUPTUT */
         │     ├─── a = <float> [-1.0f, +1.0f]
         │     ├─── b = <float> [-1.0f, +1.0f]
         │     ├─── c = <float> [-1.0f, +1.0f]
         │     └─── d = <float> [-1.0f, +1.0f]
         └─── data <virtual> /* INPUT */
               ├─── a 
               │    ├── <Datagram.uid>
               │    └── data channel
               ├─── b
               │    ├── <Datagram.uid>
               │    └── data channel
               ├─── c
               │    ├── <Datagram.uid>
               │    └── data channel
               └─── d
                    ├── <Datagram.uid>
                    └── data channel
```
## État Réel du Système
> **Real-State**

L'ensemble de **tous** les **Datagrammes** représentent l'état **Actuel** du Système.

# Flux et Tampons
## Flux
> **Streams**
  
Les **Flux** transportent les signaux d'**Entrée** vers la **Sortie** et non de valeur qu'à l'instant T.
  
Les flux possèdent une pile (Stack)
```
Stream
  ├─── uid: <uint>
  ├─── data: <Datagram>
  └─── Stack: <Timestamp, Datagram[]>
```
### Opérateurs de Flux
> **Stream Operators**

_Réduction de 2 Flux vers 1_
  
Les Opérateurs de Flux sont l' **Addition [+]**, la **Soustraction [-]** et le **Différenciel [/]**.

### Commutatif et non-Commutatif
* Commutatif: **A + B = B + A**
* non-Commutatif: **A - B != B - A** et **A / B != B / A**

Soit **A**, **B** deux **Flux** et **C** leur **Résultante**.
```
Stream A, B, C

C = A + B

C = A - B
C = B - A
C = A / B
C = B / A
```


## Tampons
> **Buffers**
  
Les **Tampons** servent d'**Espace Vectoriel** aux **Flux**. Ils stockent et gèrent les **Blocks Field**.
  
Soit **A** et **B**, deux ensembles d'**Espaces Blocks-Field**.

Les Espaces A et B se superposent dans le **Temps** (Synchronicité).

### Opérateurs Booléens
> **Booleans**
  
Les Opérateurs de **Tampon** sont **union**, **inter**, **sans** et **Différenciel**.
```
enum StreamOperator { union = -1, without = 0, inter = 1, differencial = 2 }
```
```
Stream A, B, C; 

C = new Stream(A, B, StreamOperator.union);    // (A + B) = (B + A)
C = new Stream(A, B, StreamOperator.inter);    // (A - B) + (B - A)
C = new Stream(A, B, StreamOperator.without);  // (A - B)
C = new Stream(B, A, StreamOperator.without);  // (B - A)

C = new Stream(A, B, StreamOperator.differencial); // (A / B)
C = new Stream(B, A, StreamOperator.differencial); // (B / A)
```
##
# L'Espace des Champs
> **Space Fields**
  
**L'Espace des Champs** est un ensemble de **Buffers**.
## Process-Zone
* Les **Paramètres** d'Éntrées sont les **Particules**.
* **Process** de **Transformation Vectoriel**.
* La  **Résultante** de Sortie est la **Distribution aux Champs Connexes**.

### Transversale
Dans l'**Inter** des **Signaux** d'**Éntrées** et de **Sortie**, émerge la **Particule**.
## La Particule
_un destin Prédéterminé_
  
Un Particule née d'un Flux (-1) et se dirige vers un Flux (+1) .

* Un identifiant unique **uid**
* Vient avec une **Polarité (+)** ou **(-)**.
* Un valeur **Charge**.
* Et une **Configuration Polarisée**.

```
Particle
   ├─── uid: <uint>
   ├─── Data: <Datagram>
   └─── Polarité: <polarity>
```
**Les Particules** n'acquièrent une Position et une Vitesse que dans **l'Espace** des **Blocks-Field**.
## La Couche Kinétique
> **The Kinetic Layer**
  
La Couche **Kinetic** est la Résultante d'un ensemble de Particules soumis à une Configuration Polarisées.
```
Kinetic
   ├─── uid: <uint>
   ├─── Data: <Datagram>
   ├─── ConfigIndex: de (1 à 6)
   ├─── Particles: <Particle[]>
   ├─── Positions: <Vector3[]>
   └─── Stack: <timeStamp, Vector3[]>
```
## Les Champs de Blocs, Blocks-Field
### Les Blocs
> **Blocks**
* Les Blocs contiennent des Champs qui contiennent des Particules, issues des Flux.
* Les Blocs engendre des couches **Kinétiques** pour simuler les Particules dans un Espace.
* Les Blocs Calcul le déplacement des Particules, leurs **Transformation**.
```
Block
   ├─── uid: <uint>
   ├─── Data: <Datagram>
   └─── Fields: <Field[]>
```

### Les Champs
> **Fields**
```
Field
  ├─── uid: <uint>
  ├─── Data: <Datagram>
  ├─── Particles: <particle[]>
  └─── Kinetics: <Kinetic[]>
```

# Les Configuration Polarisées
> **Polarized Configurations**
## Types d'Interactions, Règles
### Attraction et Répulsion
> **Attract and Repulse**
  
**Attraction** et **Répulsion** sont les deux actions possibles sur une **Particule** dans son Champs (ensemble de **Block-Field**).
* **Classique**: _Magnétisme ou Similitude_
   
**OU**
  
 * **Run-away**: _mode a, b, c, d_
### Classique
> **Classic**
  
**2 Configurations commutatives**
<html>
  <table>
    <tr>
      <th>1. Magnetism</th>
      <th>  </th>
      <th>2. Similarity</th>
    </tr>
    <tr>
      <td>+ Attracts -</td>
      <td>  </td>
      <td>+ Attracts +</td>
    </tr>
    <tr>
      <td>- Attracts  +</td>
      <td>  </td>
      <td>- Attracts -</td>
    </tr>
    <tr>
      <td>+ Repulses +</td>
      <td>  </td>
      <td>+ Repulses -</td>
    </tr>
    <tr>
      <td>- Repulses -</td>
      <td>  </td>
      <td>- Repulses +</td>
    </tr>
      <td>  </td>
      <td>  </td>
      <td>  </td>
    <tr>
      <th>Generates<br>(+-/-+)<br><i>neutrality</i></th>
      <td>  </td>
      <th>Generates<br>(++)<br>&<br>(--)</th>
    </tr>
    <tr>
      <th>Dissociates<br>(++)<br>&<br>(--)</th>
      <td>  </td>
      <th>Dissociates<br>(+-/-+)<br><i>Random</i></th>
    </tr>
  </table>
</html>

### Run-away
> **Run-away**
  
**4 Configurations non-commutatives**
<html>
  <table>
    <tr>
      <th>a. Run-away</th>
      <th>b. Run-away</th>
      <th>c. Run-away</th>
      <th>d. Run-away</th>
    </tr>
    <tr>
      <td>+ Attracts +</td>
      <td>- Attracts -</td>
      <td>- Attracts +</td>
      <td>- Attracts -</td>
    </tr>
<tr>
      <td>+ Attracts -</td>
      <td>+ Attracts -</td>
      <td>+ Attracts +</td>
      <td>- Attracts +</td>
    </tr>
<tr>
      <td>- Repulses +</td>
      <td>- Repulses +</td>
      <td>+ Repulses -</td>
      <td>+ Repulses -</td>
    </tr>
    <tr>
      <td>- Repulses -</td>
      <td>+ Repulses +</td>
      <td>- Repulses -</td>
      <td>+ Repulses +</td>
    </tr>
    <tr>
       <td> </td>
      <td> </td>
      <td> </td>
      <td> </td>
    </tr>
    <tr>
      <th>Generates<br>(++)<br>&<br>[#0:+, #1:-]</th>
      <th>Generates<br>(--)<br>&<br>[#0:+, #1:-]</th>
      <th>Generates<br>(++)<br>&<br>[#0:-, #1:+]</th>
      <th>Generates<br>(--)<br>&<br>[#0:-, #1:+]</th>
    </tr>
   <tr>
      <th>Dissociates<br>[#0:-, #1:+]<br>&<br>(--)</th>
      <th>Dissociates<br>[#0:-, #1:+]<br>&<br>(++)</th>
      <th>Dissociates<br>[#0:+, #1:-]<br>&<br>(--)</th>
      <th>Dissociates<br>[#0:+, #1:-]<br>&<br>(++)</th>
    </tr>
  </table>
</html>

***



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
* 11 > 21 > 12 11 > 11 12 21 > 31 **22** 11 > 13 11 **22** 21 > 11 13 21 32 11 > 31 13 12 11 13 12 21
* 22 > 22 > 22 > 22 > 22 > 22 > 22 > 22
* 33 > 23 > 12 13 > 11 12 11 13 > 31 12 31 13 > 13 21 12 13 21 13 > 11 13 12 21 12 11 13 12 21 13
* 44 > 24 > 12 14 > 11 12 11 14 > 31 12 31 14 > 13 21 12 13 21 14 > 11 13 12 21 12 11 13 12 21 14