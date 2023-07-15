
## Decagon (2D coding)

![Decagon](https://github.com/LordGrrr/Escape-Game-tech-workout/assets/134517577/1ac7576e-84a2-4753-9f30-c158ba8729b5)
  
## Heptadecagon (3D coding)

![Heptadecagon](https://github.com/LordGrrr/Escape-Game-tech-workout/assets/134517577/36f3b810-b5d1-48a1-86a2-bc8416370a8b)

***
# Les Configuration Polarisées
> **Polarized Configurations**
 
[_**Ether?**_](https://youtu.be/-fFbeSykaJk)
  
[![laser_soap](https://github.com/LordGrrr/Cube-Kicker/assets/134517577/0f2a4339-b82b-4db6-a3f7-c1cd1b3d6d7c)
![laser_soap](https://github.com/LordGrrr/Cube-Kicker/assets/134517577/5e0dfb22-1457-464d-b5bb-eccbb1b1e35d)](https://youtu.be/56OfzHnkH6g)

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
> **Run-away** _merci mr Petit_
  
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

# Structures Coding
```
Dizaine
1# ⚫ ▷ ⚪
2# ⚫ ▷ ⚪⚪ or ⚫⚪
3# ⚫ ▷ ⚪⚪⚪ or ⚫⚪⚪ or ⚫⚫⚪
4# ⚫ ▷ ⚪⚪⚪⚪ or ⚫⚪⚪⚪ or ⚫⚫⚪⚪ or ⚫⚫⚫⚪

Unité
#1 ⚪ ▷ ⚫
#2 ⚪ ▷ ⚫⚪ or ⚫⚫
#3 ⚪ ▷ ⚫⚪⚪ or ⚫⚫⚪ or ⚫⚫⚫
#4 ⚪ ▷ ⚫⚪⚪⚪ or ⚫⚫⚪⚪ or ⚫⚫⚫⚪ or ⚫⚫⚫⚫
```
# Blocks
```
Block
  ├─ uid
  ├─ Fields
  │    ├─ uid
  │    ├─ Input Stream
  │    ├─ Process Layer
  │    │    ├─ Kinetics  
  │    │    │    ├─── uid
  │    │    │    ├─── Data
  │    │    │    ├─── Polarized Config
  │    │    │    └─── Physics
  │    │    │           ├─ uid
  │    │    │           ├─ Position
  │    │    │           │    └─ Stack
  │    │    │           └─ Acceleration
  │    │    │                └─ Stack
  │    │    └─ Particles
  │    │         ├─── uid
  │    │         ├─── Datagram
  │    │         └─── Polarity
  │    └─ Output Stream  
  └─ Fields
       ├─ uid
       ├─ Input Stream
       ├─ Process Layer
       │    ├─ Kinetics  
       │    │    ├─── uid
       │    │    ├─── Data
       │    │    ├─── Polarized Config
       │    │    └─── Physics
       │    │           ├─ uid
       │    │           ├─ Position
       │    │           │    └─ Stack
       │    │           └─ Acceleration
       │    │                └─ Stack
       │    └─ Particles
       │         ├─── uid
       │         ├─── Datagram
       │         └─── Polarity
       └─ Output Stream   

Physics
   ├─ uid
   ├─ Position
   │    └─ Stack
   └─ Acceleration
        └─ Stack

Kinetic
   ├─── uid
   ├─── Data
   ├─── Polarized Config
   └─── Physics
          ├─ uid
          ├─ Position
          │    └─ Stack
          └─ Acceleration
               └─ Stack

Particle
   ├─── uid
   ├─── Datagram
   └─── Polarity

```
## Nexus
```
Particle (22) 
  ├─ (+1) Catalysis
  │    ├─ Config A
  │    │    └─ [+1] Vector
  │    └─ Config B
  │         └─ [-1] Vector
  └─ (-1) Inhibit
       ├─ Config A
       │    └─ [+1] Vector
       └─ Config B
            └─ [-1] Vector
```
***
# Les Cercles Relationnels
![cercles](https://github.com/LordGrrr/Escape-Game-tech-workout/assets/134517577/c3ee4576-f150-4ade-af47-094eaffb8273)
  
_Mise en relation pouvant se représenter géométriquement autour d'un cercle. In facto, commence avec un minimum de Trois éléments._

### Premier Cercle
**Couple, Enfant(s), Intimité**

### Deuxième Cercle
**Famille, Privé, Intime**
> 
### Troisième Cercle
**Relationnel, Structures, Exogène**

### Le Reste, _le Transparent_
**Free Party**
  
[Porte d'entrée de l'Escape-Game](https://github.com/LordGrrr/Escape-Game-tech-workout/wiki)

***