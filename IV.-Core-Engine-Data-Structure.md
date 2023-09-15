![Zeitstempel_01-small](https://github.com/LordGrrr/Escape-Game-tech-workout/assets/134517577/a94eee22-0f08-4ab5-be65-e7d7b2f35095)
```ruby
Last update:
02:04
vendredi 15 septembre 2023 (UTC+2)
Heure (Paris)
```
_**“Consciousness is an interface for the Universe because it comes from the Universe”**_
  
> Without [randomness](https://github.com/LordGrrr/Escape-Game-tech-workout/wiki/IV.-Les-Jeux#le-hasard), there is no life.
 
# Murphy before Turing
## Security First!  

The **security** status of **critical systems** is the **fastest** thing we need to humanly **READ** on any Critical-System before knowing where to humanly **WRITE** to react.  

[Edward A. Murphy Jr (1916-1990)](https://en.wikipedia.org/wiki/Edward_A._Murphy_Jr)  
> [Safety on Critical Systems](https://en.wikipedia.org/wiki/Life-critical_system)  


### Murphy's principle
**User side**  
No manipulation error possible.  
  
**Designer side**  
No unpredictable configurations possible.
  
## Turing Strip
[Alan Turing  (1912-1954)](https://en.wikipedia.org/wiki/Alan_Turing)  
### Ordination from Random, Order from Chaos
> Let us consider the ordination part from the Order and the unpredictable part from Chaos.   
> Also that Order as a immanent character property and Chaos a transcendent one.  
Data flows from _somewhere_ towards a **Strip**. It appears randomly all along. Therefor an _auto-organisation_ take place and the data start to evoluate on its strip.

# Cube-Kicker Engine
### Dynamic self-management system, tracing the evolution of each situation according to each locality or action at location  
  
### Système d'auto-gestion dynamique, traçant l'évolution de chaque situation en fonction de chaque localité ou l'action à lieux


##
``` 
   Chaos Zone   ⇒      Regulation Zone (pivot point)       ⇔    Control Zone   ⇒     Feedback
(unpredectible) ⇒ (exchange run-away, magnetism & gravity) ⇔ (delay, strategy) ⇒   (means of action)
  (Hardware)    ⇒             (Middleware)                 ⇔    (Softawre)     ⇒ (Middleware/Hardware) 
```

  
## Protocol
### Club Spirit
**Chaos** is the **Playground.**  
**Control** is given to the owner towards **feedback** as well as rules and decisions.  
**Exchanges** with **Regulation Zones** by request.  
##
## Architecture 
![Cube-kicker layers drawio](https://github.com/LordGrrr/Cube-Kicker/assets/134517577/e25a71ff-6cee-467f-ada6-c5cc7a1634bc)

##
## Stream Input [-1; +1]
* **(** AB **)** ligne droite, contexte linéaire.
* **]** AB **[** segment **ouvert** in/out, début/fin
* **[** AB **[** segment **ouvert** out, fin.
* **]** AB **]** segment **ouvert** in, début.
* **[** AB **]** segment **fermé** in/out, début/fin.

### [AB] "_Mettre la charrue avant les bœufs_"
_**Sous-entendu, les bœufs ne voient pas ou ils vont.**_
  
Efficient dans le cas [AB] segment **fermé** in/out, début/fin. Cas de figure dit linéaire. _**Attention à la graine 22 car pas d'insert possible.**_

Configuration implicite lors d'un engagement improvisé. Il convient donc d'envoyé **l'espace de déblocage** (alias libre arbitre) avant si possible (c'est là que la notion d'entrainement est importante), ou dès que possible après l'engagement. 

## Main Strip and Secondary Branch

Overall, there is only one Strip Growing (cf. [BlockChain](https://github.com/LordGrrr/Cube-Kicker/wiki/%C2%ABTrucs-en-Vrac%C2%BB#la-cha%C3%AEne-de-bit-%C4%81-q)).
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
## Real-State
> **État Réel du Système**

The set of all Datagrams represent the Current state of the System.
## Streams
Streams carry input signals toward the output. A Partial Persistence belong to the Stream.

```
Stream
  ├─── uid: <uint>
  ├─── data: <Datagram>
  └─── Buffer: <Timestamp, Datagram[]>
```
## Blocks
> **Les Blocs**

* Blocks contain Fields.
* Blocks Simulate Space with the Kinetic Layer

```
Block
   ├─── uid: <uint>
   ├─── Data: <Datagram>
   └─── Fields: <Field[]>
```


## Fields
> **Les Champs**
### Processing Cell
**[+] Field** Processing Cell, 1D, 2D or 3D 
* **Fields** take Vectors as **Input** and distribute them on neighbors as **Output**.
* Each **Field Cell** manage it's own **Space**. Meaning it holds the positions of the **Vectors** and its **sub-Fields**.
> **Semantic:** **Fields** are the **Context** when dealing with the Vectors.
```
Field
   ├─── uid: <uint>
   ├─── Data: <Datagram>
   ├─── Kinetics: <Kinetic[]>
   └─── Particles: <particle[]>
```
## Kinetics
> La couche Kinetique.
  
The Kinetic Layer is the Resultant of all the Particles submitted to a Field.
### Vectors
**(+) Vector** is a **Momentum** in a **Field**
* Vectors describe a Momentum with a **Acceleration** parameter .
```
Physics
   ├─── uid: <uint>
   ├───  Data: <Datagram>
   ├─── Position
   │      └─── Stack: <timeStamp, Vector3[]>
   └─── Acceleration
         └─── Stack: <timeStamp, Vector3[]>
```
```
Kinetic
   ├─── uid: <uint>
   ├─── Data: <Datagram>
   ├─── Polarized Config
   └─── Physics
```
## Particle
_a predetermined destiny_
  
A Particle born from a Stream and goes towards another.
```
Particle
   ├─── uid: <uint>
   ├─── Data: <Datagram>
   └─── Polarité: <polarity>
```
## Stream Operators
> **Opérateurs de Flux**
  
```
Operator
  ├─── Commutative
  │       └─ A + B = B + A
  └─── non-Commutative
          ├─ A - B != B - A
          └─ A / B != B / A

```

## Buffers
> **Tampons**
  
Buffers serve as a Vector Space for Streams. They store and manage Blocks Field.
  
Soit **A** et **B**, deux ensembles d'**Espaces Blocks-Field**.

Les Espaces A et B peuvent se rapprocher dans le **Temps** (Synchronicité).

## Booleans
> **Opérateurs Booléens**
  
Boolean Operators are:
*  **union A ∪ B**
*  **inter A ∩ B** 
* **difference (A ∪ B) − (A ∩ B)**

```ruby
float intersectSDF(float distA, float distB) {
    return max(distA, distB);
}

float unionSDF(float distA, float distB) {
    return min(distA, distB);
}

float differenceSDF(float distA, float distB) {
    return max(distA, -distB);
}
```
##
### Transversale
Dans l'**Inter** des **Signaux** d'**Éntrées** et de **Sortie**, émerge la **Particule**.

***
(EN)
***
# Domaine
## Field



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
## 21-12, the Fitting Function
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
* **Vecteur:**
* _Vers Dehors (+1)_
* _Vers Dedans (-1)_
* **Fonction:**
* Propagatrice (+)
* Récursive (-)
* **Itération:** 
* Associer (##)
* Dissocier )##(
* **Passe:** 
* Catalyser <o>
* Inhiber >o<


### Pair Level 
* **
Table des vecteurs.
* ID
* 
* **[(+)] Density Field**

***
**Look and Say:**
* 11 > 21 > 12 11 > 11 12 21 > 31 **22** 11 > 13 11 **22** 21 > 11 13 21 32 11 > 31 13 12 11 13 12 21
* 22 > 22 > 22 > 22 > 22 > 22 > 22 > 22
* 33 > 23 > 12 13 > 11 12 11 13 > 31 12 31 13 > 13 21 12 13 21 13 > 11 13 12 21 12 11 13 12 21 13
* 44 > 24 > 12 14 > 11 12 11 14 > 31 12 31 14 > 13 21 12 13 21 14 > 11 13 12 21 12 11 13 12 21 14