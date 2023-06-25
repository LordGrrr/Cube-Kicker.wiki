# Structures Holographiques
Structure se répétant dans la construction, dans  l'écriture indépendamment de l'échelle.
```
(number):Iteration code

Example of a (11) structure: 
Seed (11)
  └─ Element 1/1
       └─ Element 1/1
            └─ Element 1/1
                 └─ ... 1/1

Example of a (12) structure (alias Fibonacci): 
Seed (12)
  └─ Element 1/1
       ├─ Element 1/2
       │    ├─ Element 1/2
       │    │    ├─ ... 1/2
       │    │    └─ ... 2/2
       │    └─ Element 2/2
       │         └─ ... 1/1
       └─ Element 2/2
            └─ Element 1/1
                 ├─ ... 1/2
                 └─ ... 2/2

Example of a (13) structure: 
Seed (13)
  └─ Element 1/1
       ├─ Element 1/3
       │    ├─ Element 1/3
       │    │    ├─ ... 1/3
       │    │    ├─ ... 2/3
       │    │    └─ ... 3/3
       │    ├─ Element 2/3
       │    │    └─ ... 1/1
       │    └─ Element 3/3
       │         └─ ... 1/1
       ├─ Element 2/3
       │    └─ Element 1/1
       │         ├─ ... 1/3
       │         ├─ ... 2/3
       │         └─ ... 3/3
       └─ Element 3/3
            └─ Element 1/1
                 ├─ ... 1/3
                 ├─ ... 2/3
                 └─ ... 3/3

Example of a (22) structure: 
Seed (22) 
  ├─ Element 1/2
  │    ├─ Element 1/2
  │    │    ├─ Element 1/2
  │    │    │    ├─ ... 1/2
  │    │    │    └─ ... 2/2
  │    │    └─ Element 2/2
  │    │         ├─ ... 1/2
  │    │         └─ ... 2/2
  │    └─ Element 2/2
  │         ├─ Element 1/2
  │         │    ├─ ... 1/2
  │         │    └─ ... 2/2
  │         └─ Element 2/2
  │              ├─ ... 1/2
  │              └─ ... 2/2
  └─ Element 2/2
       ├─ Element 1/2
       │    ├─ Element 1/2
       │    │    ├─ ... 1/2
       │    │    └─ ... 2/2
       │    └─ Element 2/2
       │         ├─ ... 1/2
       │         └─ ... 2/2
       └─ Element 2/2
            ├─ Element 1/2
            │    ├─ ... 1/2
            │    └─ ... 2/2
            └─ Element 2/2
                 ├─ ... 1/2
                 └─ ... 2/2

Example of a (31) structure: 
Seed (31)
  ├─ Element 1/3
  │    ├─ Element 1/3
  │    │    ├─ Element 1/3
  │    │    │    ├─ ... 1/3
  │    │    │    ├─ ... 2/3
  │    │    │    └─ ... 3/3
  │    │    ├─ Element 2/3
  │    │    │    └─ ... 1/1
  │    │    └─ Element 3/3
  │    │         └─ ... 1/1
  │    ├─ Element 2/3
  │    │    └─ Element 1/1
  │    │         ├─ ... 1/3
  │    │         ├─ ... 2/3
  │    │         └─ ... 3/3
  │    └─ Element 3/3
  │         └─ Element 1/1
  │              ├─ ... 1/3
  │              ├─ ... 2/3
  │              └─ ... 3/3
  ├─ Element 2/3
  │    └─ Element 1/1
  │         ├─ Element 1/3
  │         │    ├─ ... 1/3
  │         │    ├─ ... 2/3
  │         │    └─ ... 3/3
  │         ├─ Element  2/3
  │         │    └─ ... 1/1
  │         └─ Element  3/3
  │              └─ ... 1/1
  └─ Element 3/3
       └─ Element 1/1
            ├─ Element 1/3
            │    ├─ ... 1/3
            │    ├─ ... 2/3
            │    └─ ... 3/3
            ├─ Element  2/3
            │    └─ ... 1/1
            └─ Element  3/3
                 └─ ... 1/1

Example of a (33) structure: 
Seed (33)
  ├─ Element 1/3
  │    ├─ Element 1/3
  │    │    ├─ Element 1/3
  │    │    │    ├─ ... 1/3
  │    │    │    ├─ ... 2/3
  │    │    │    └─ ... 3/3
  │    │    ├─ Element 2/3
  │    │    │    ├─ ... 1/3
  │    │    │    ├─ ... 2/3
  │    │    │    └─ ... 3/3
  │    │    └─ Element 3/3
  │    │         ├─ ... 1/3
  │    │         ├─ ... 2/3
  │    │         └─ ... 3/3
  │    ├─ Element 2/3
  │    │    ├─ Element 1/3
  │    │    │    ├─ ... 1/3
  │    │    │    ├─ ... 2/3
  │    │    │    └─ ... 3/3
  │    │    ├─ Element 2/3
  │    │    │    ├─ ... 1/3
  │    │    │    ├─ ... 2/3
  │    │    │    └─ ... 3/3
  │    │    └─ Element 3/3
  │    │         ├─ ... 1/3
  │    │         ├─ ... 2/3
  │    │         └─ ... 3/3
  │    └─ Element 3/3
  │    │    ├─ Element 1/3
  │    │    │    ├─ ... 1/3
  │    │    │    ├─ ... 2/3
  │    │    │    └─ ... 3/3
  │    │    ├─ Element 2/3
  │    │    │    ├─ ... 1/3
  │    │    │    ├─ ... 2/3
  │    │    │    └─ ... 3/3
  │    │    └─ Element 3/3
  │    │         ├─ ... 1/3
  │    │         ├─ ... 2/3
  │    │         └─ ... 3/3
  ├─ Element 2/3
  │    ├─ Element 1/2
  │    │    ├─ Element 1/3
  │    │    │    ├─ ... 1/3
  │    │    │    ├─ ... 2/3
  │    │    │    └─ ... 3/3
  │    │    ├─ Element 2/3
  │    │    │    ├─ ... 1/3
  │    │    │    ├─ ... 2/3
  │    │    │    └─ ... 3/3
  │    │    └─ Element 3/3
  │    │         ├─ ... 1/3
  │    │         ├─ ... 2/3
  │    │         └─ ... 3/3
  │    ├─ Element 2/3
  │    │    ├─ Element 1/3
  │    │    │    ├─ ... 1/3
  │    │    │    ├─ ... 2/3
  │    │    │    └─ ... 3/3
  │    │    ├─ Element 2/3
  │    │    │    ├─ ... 1/3
  │    │    │    ├─ ... 2/3
  │    │    │    └─ ... 3/3
  │    │    └─ Element 3/3
  │    │         ├─ ... 1/3
  │    │         ├─ ... 2/3
  │    │         └─ ... 3/3
  │    └─ Element 3/3
  │         ├─ Element 1/3
  │         ├─ Element 2/3
  │         └─ Element 3/3
  │              ├─ ... 1/3
  │              ├─ ... 2/3
  │              └─ ... 3/3
  └─ Element 3/3
       ├─ Element 1/3
       │    ├─ Element 1/3
       │    │    ├─ ... 1/3
       │    │    ├─ ... 2/3
       │    │    └─ ... 3/3
       │    ├─ Element 2/3
       │    │    ├─ ... 1/3
       │    │    ├─ ... 2/3
       │    │    └─ ... 3/3
       │    └─ Element 3/3
       │         ├─ ... 1/3
       │         ├─ ... 2/3
       │         └─ ... 3/3
       ├─ Element 2/3
       │    ├─ Element 1/3
       │    │    ├─ ... 1/3
       │    │    ├─ ... 2/3
       │    │    └─ ... 3/3
       │    ├─ Element 2/3
       │    │    ├─ ... 1/3
       │    │    ├─ ... 2/3
       │    │    └─ ... 3/3
       │    └─ Element 3/3
       │         ├─ ... 1/3
       │         ├─ ... 2/3
       │         └─ ... 3/3
       └─ Element 3/3
            ├─ Element 1/3
            │    ├─ ... 1/3
            │    ├─ ... 2/3
            │    └─ ... 3/3
            ├─ Element 2/3
            │    ├─ ... 1/3
            │    ├─ ... 2/3
            │    └─ ... 3/3
            └─ Element 3/3
                 ├─ ... 1/3
                 ├─ ... 2/3
                 └─ ... 3/3

Example of a (42) structure: 
Seed (42)
  ├─ Element 1/4
  │    ├─ Element 1/4
  │    │    ├─ Element 1/4
  │    │    │    ├─ ... 1/4
  │    │    │    ├─ ... 2/4
  │    │    │    ├─ ... 3/4
  │    │    │    └─ ... 4/4
  │    │    ├─ Element 2/4
  │    │    │    ├─ ... 1/2
  │    │    │    └─ ... 2/2
  │    │    ├─ Element 3/4
  │    │    │    ├─ ... 1/2
  │    │    │    └─ ... 2/2
  │    │    └─ Element 4/4
  │    │         ├─ ... 1/2
  │    │         └─ ... 2/2
  │    ├─ Element 1/4
  │    │    ├─ Element 1/2
  │    │    │    ├─ ... 1/4
  │    │    │    ├─ ... 2/4
  │    │    │    ├─ ... 3/4
  │    │    │    └─ ... 4/4
  │    │    └─ Element 2/2
  │    │         ├─ ... 1/2
  │    │         └─ ... 2/2
  │    ├─ Element 3/4
  │    │    ├─ Element 1/2
  │    │    │    ├─ ... 1/4
  │    │    │    ├─ ... 2/4
  │    │    │    ├─ ... 3/4
  │    │    │    └─ ... 4/4
  │    │    └─ Element 2/2
  │    │         ├─ ... 1/2
  │    │         └─ ... 2/2
  │    └─ Element 4/4
  │         ├─ Element 1/2
  │         │    ├─ ... 1/4
  │         │    ├─ ... 2/4
  │         │    ├─ ... 3/4
  │         │    └─ ... 4/4
  │         └─ Element 2/2
  │              ├─ ... 1/2
  │              └─ ... 2/2
  ├─ Element 2/4
  │    ├─ Element 1/2
  │    │    ├─ Element 1/2
  │    │    │    ├─ ... 1/4
  │    │    │    ├─ ... 2/4
  │    │    │    ├─ ... 3/4
  │    │    │    └─ ... 4/4
  │    │    └─ Element 2/2
  │    │         ├─ ... 1/2
  │    │         └─ ... 2/2
  │    └─ Element 2/2
  │         ├─ Element 1/2
  │         │    ├─ ... 1/4
  │         │    ├─ ... 2/4
  │         │    ├─ ... 3/4
  │         │    └─ ... 4/4
  │         └─ Element 2/2
  │              ├─ ... 1/2
  │              └─ ... 2/2
  ├─ Element 3/4
  │    ├─ Element 1/2
  │    │    ├─ Element 2/2
  │    │    │    ├─ ... 1/4
  │    │    │    ├─ ... 2/4
  │    │    │    ├─ ... 3/4
  │    │    │    └─ ... 4/4
  │    │    └─ Element 2/2
  │    │         ├─ ... 1/2
  │    │         └─ ... 2/2
  │    └─ Element 2/2
  │         ├─ Element 1/2
  │         │    ├─ ... 1/4
  │         │    ├─ ... 2/4
  │         │    ├─ ... 3/4
  │         │    └─ ... 4/4
  │         └─ Element 2/2
  │              ├─ ... 1/2
  │              └─ ... 2/2
  └─ Element 4/4
       ├─ Element 1/2
       │    ├─ Element 1/2
       │    │    ├─ ... 1/4
       │    │    ├─ ... 2/4
       │    │    ├─ ... 3/4
       │    │    └─ ... 4/4
       │    └─ Element 2/2
       │         ├─ ... 1/2
       │         └─ ... 2/2
       └─ Element 2/2
            ├─ Element 1/2
            │    ├─ ... 1/4
            │    ├─ ... 2/4
            │    ├─ ... 3/4
            │    └─ ... 4/4
            └─ Element 2/2
                 ├─ ... 1/2
                 └─ ... 2/2

```
# Structures Holomorphiques
Structures combinant plusieurs structures Holographiques.