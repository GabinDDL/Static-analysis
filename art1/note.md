# Linéarisabilité: Condition de correction pour les objets concurrents

## Introduction

### Contexte

L'article sur lequel j'ai travaillé provient d'une revue scientifique nommée ACM
Transactions on Programming Languages and Systems.
Il été réalisé en 1987 par Maurice P. Herlihy, qui a joué un rôle important dans
le développement des multiprocesseur schez Intel et IBM, ainsi que Jeannette Wing,
une professeur d'informatique à l'Université Carnegie-Mellon qui a notamment
développé une définition particulière du sous-typage, nommée principe de
substitution de Liskov. Il a été financé par IBM et la Defense Advanced Research
Projects Agents.

Celui-ci parle de la linéarisabilité, qui est une condition de correction pour
les objets concurrents, comme par exemple la sérialisabilité pour les bases de
données. Elle permet de pouvoir spécifier et raisonner sur des objets concurrents
en utilisant des techniques similaires utilisées dans des domaines séquentiels.


### Linéarisabilité et aux systèmes concurrents

Je vais tout d'abord vous introduire qu'est-ce que la linéarisabilité et les
systèmes concurrents.
Tout d'abord, un système concurrents est une collection de processus séquentiel,
qui communique à travers des objets concurrents partagé et typés.
Des exemples de systèmes concurrents sont par exemples des architectures de
partage de messages, où les objets concurrents sont les files de messages,
ou alors bien des architectures avec mémoires partagées, où là les objets
concurrents sont les structures de données en mémoire.

Chaque objet concurrent possède un type, définissant un ensemble de valeurs
possibles ainsi qu'un ensemble d'opérations sur ce même objet.
Dans des systèmes concurrents, plusieurs processus peuvent vouloir réaliser des
opérations sur un même objet.
Le but de la linéarisabilité est de donner un sens aux entrelacements
d'opérations sur un même objet par plusieurs processus.
Nous voulons pouvoir définir les comportements acceptables ou non sur ces systèmes
concurrents, comme par exemple :
"Chaque opération doit prendre immédiatement effet"
ou encore "l'ordre des opérations non concurrentes doit être préservée".

Pour illustrer intuitivement ces comportements acceptables ou non, prenons comme
exemple comme objet concurrent une file, avec comme opération
Enq pour insérer un élément dans la file, et Deq qui enlève le premier élément
ajouté dans la file.
Il est important de prendre en compte la sémantique de l'objet en compte pour
définir les comportements acceptables. Par exemple pour la file,
on ne voudra pas que la file soit vide en moment du Deq.

Les traits en dessous des opérations
représente leur intervalle sur un axe de temps. Deux intervalles qui se chevauchent
indiquent que les opérations sont concurrentes.
A et B représentent les processus qui ont appelés les opérations.
Par exemple pour H1 qui est acceptable, on a l'enfilage de x par A et y par B qui
est concurrent, puis le défilage de x par B puis y par A et l'enfilage z par A.
Les ... représente une opération qui en continue d'être exécuté, c'est à dire qui
n'a pas encore reçu de réponse. On peut voir ici que vu que le défilage de x
s'est fait en premier, l'opération de A doit s'être finie avant pour respecter
les propriétés de la file, mais les opérations peuvent prendre effets dans un
différent ordre.
Pour H2, il n'est pas acceptable car A défile y de la file alors que le premier
élément de la file est x, ce qui ne répond pas aux propriétés de la file.
Pour H3, il n'est pas acceptable parce que 2 y sont défilés alors qu'un x et un
y on été enfilé.

## Modèle du système

### Historique

Pour formaliser la linéarisabilité, nous allons formaliser le modèle du système. 
Celui-ci est modéliser par un Historique, qui est une séquence finie d'évènements 
sur des opérations.
Il y a deux types d'évènements sur les opérations. La première est l'invocation notée 
<x op(args*) A> et la deuxième est le résultat noté <x term(res*) A>. 
La condition de terminaison si elle s'est bien passée est annotée "Ok".

Une invocation d'un historique est dite "en attente" si jamais il n'y a pas dans
l'historique de réponses correspondantes.

Complete(H) est la sous séquence maximale de H contenant uniquement des invocations
possédant une réponse.

Il existe 2 types d'historiques : Les historiques séquentiels et les historiques concurrents.

Un historique est séquentiel si son premier évènement est une invocation, et si
pour chaque invocation sauf potentiellement la dernière, est suivie par une réponse,
et chaque réponse suivie par une invocation.

Les historiques non séquentiels sont concurrents.

Un sous historique de processus, noté H | P, est une sous-séquences des evènements
de H avec comme processus P.
Un sous historique de processus, noté H | x, est une sous-séquences des evènements
de H sur un objet x.

2 historiques sont dit équivalents si et seulement si pour chaque processus P, H | P = H' | P.
Un historique est bien formé si chaque sous historique de processus de H est séquentiel. 
Par la suite, toutes les séquences seront bien formées.

Une opération dans un historique, noté [x inv/res A] est une paire composée d'une invocation et
de sa réponse associée.

Un ensemble d'historiques est fermé par préfixe, ssi H est dans S, tout les préfixes de H sont
dans S.

Un historique à un seul objet, est un historique avec des évènements associés
à un seul et même objet.

Une spécification séquentielle pour un objet est un ensemble d'historiques
fermé par préfixe à un seul objet.

Un historique séquentiel est légal, si chaque sous historique H | x appartient
à la spécification séquentielle de x.

Pour définir les spécifications séquentielles, ils ont utilisé le style axiomatique de Larch, 
où chaque historique d'objet est synthétisé par une valeur, qui reflète l'état de l'objet.
Ces valeurs sont utilisé par dans des axioms de pre et post conditions sur les opérations d'objets.
(exemples)

### Linéarisabilité

Tout d'abord un historique induit un ordre partiel non reflexif suivant.

Cet ordre nous permet de définir la linéarisabilité de la manière suivante :
Un historique H est linéarisable, si il peut être étendu en ajoutant des 
evènements de reponses à H en H' si:
- complete(H') est équivalent à un historique légal et séquentiel S
- <H est inclus dans <S

S est appelée la linéarisation de H.

La première équation permet de pouvoir raisonner sur l'historique comme si les executions
parallèles étaient séquentiel.
La deuxième permet de garder l'ordre entre les deux historique, ce qui n'est pas garantie
par la première.

Exemple linéarisabilité

## Propriétés

La linéarisabilité possède 2 propriétés importantes qui la rende puissantes,
qui sont la localité et le non blocage.

### Localité

Sur un système concurrent, une propriété est dite locale si le système entier satisfait
P quand chaque objet individuel satisfait P.
Cette propriété est importante car elle permet une certaine modularité dans la conception
de systèmes concurrents, permettant de séparer les implémentations et vérifications d'objets
indépendamment.

Pour la linéarisabilité, elle peut être définit comme :
H est linéarisable si et seulement si, pour chaque objet x dans H, H | x est linéarisable.

La preuve est un peu longue, mais le but est de construire un ordre partiel pour construire
un historique légal séquentiel.
Montrer que < remplit les conditions de la linéarisabilité n'est pas compliqué, mais la partie
la plus dure est de montrer c'est un ordre partiel.

### Non Bloquante

Sur un système concurrent, une propriété est dite non bloquante si l'attente d'une invocation
totalement définie n'est jamais requise pour attendre la complétion d'une autre invocation.

Cette propriété permet à la linéarisabilité de ne pas forcer une opération à être bloquante.

Elle est définit pour la linéarisabilité de la manière suivante :
Soit inv une invocation d'une opération totale. Si <x inv P> est en attente
dans un historique linéarisable, alors il existe une réponse <x res P> tel que H . <x res P>
est linéarisable.

Cette propriété se prouve de la manière suivante :
Soit H un historique et inv une opération d'invocation en attente.
Soit S une linéarisation de H. Si S possède la réponse de inv, alors c'est bon
car S est aussi une linéarisation de H . <x res P>.
Sinon, <x inv P> n'est pas dans S car par définition, S n'inclut pas d'invocation en attente.
Comme l'opération est totale, il existe res tel que S' = S . <x inv P> . <x res P>, qui légal,
et qui est une linéarisation de H et H . <x res P>.

## Implémentations linéarisable

### Définition d'une implémentation

On va maintenant parler de vérifier qu'une implémentation d'un objet est linéarisable.

Commençons d'abord par définir ce qu'est une implémentation est un ensemble d'historiques
où les évènements concernent uniquement 2 objets, un nommé abs, pour l'objet abstrait,
et qui représente informellement la spécification de l'objet (ex : une pile), et un nommé rep, pour la
représentation de l'objet, et qui informellement représente comment l'objet a
été implémenté (pile implémentée avec une liste).

Une implémentation répond aux propriétés suivante :
- H | abs et H | rep sont bien formés
- Chaque opération de H | rep se trouve à l'intérieur d'une opération de H | abs

### Définition correction

Une implémentation est correcte en respectant la sppécification de abs si et seulement si
pour tout historique H pour l'implémentation, H | abs est linéarisable.

EXEMPLE

Voyons maintenant comme vérifier la correction de l'implémentation.
Dans le monde séquentiel, l'ensemble des valeurs de réprésentation
qui sont "légal", sont caractérisé par un prédicat appelé 
l'invariant rep I : Rep -> Bool.
La sens d'une réprésentation légale est donnée par la fonction abstraite
A:REP->ABS, qui est uniquement définie pour les réprésentations légales.
Une opération abstraite est implémentée par une séquence d'opérations
de réprésentation, avec le prédicat qui doit être vérifié avant et après l'opération,
et peut être fausse entre.
Une séquence d'opérations de réprésentation d'une opération abstraite est correcte si et seulement si
il existe I et A tel que la séquence conduit une valeur de réprésentation légale r
vers une autre valeur de représentation légale r', et que l'opération abstaite conduit
une valeur abstraite A(r) vers une opération abstraite A(r')

Pour le monde concurrentiel, caractérisé I et A est plus compliqué.
Prenons l'implémentation d'une file concurrentes
EXEMPLE
Pour I, en gardant la même règle pour l'invariant, une autre opération
abstraite pourrait commencer en plein milieu d'une séquence d'opération rep,
où la valeur de représentation ne remplirait pas le prédicat, et où A(r) ne 
serait pas défini. La fonction abstraite A doit alors aussi être définie 
entre les opérations de représentations, et donc chaque valeurs de réprésentation
doit être légale et remplir l'invariant I.

Pour A, le problème vient du déterministe de cette fonction. Prenons un exemple : ...

A doit avoir la signature A : REP -> 2^ABSS

### Méthode de vérification de correction

Voyons maintenant une méthode de vérification pour une correction. 
Tout d'abord, pour un historique, la valeur d'un objet à la fin d'une linéarisation
est appelé une valeur linéarisé. Lin(H) représente l'ensemble des valeurs linéarisé à
la fin d'un historique ie informellement les valeurs possibles de l'objet.

EXEMPLE

Pour montrer la correction, on assume tout d'abord que l'implémentation r est correcte
et par conséquent que H | REP est linéarisable 
(car légal séquentiellement et garde l'ordre).

Une méthode pour montrer une correction est de montrer la propriété suivante :
Pour tout r dans Lin(H | Rep), I(r) est vrai est A(r) est inclus dans Lin(H|Abs)

Comme Lin(H|Abs) est non vide, alors H|Abs est linéarisable.

EXEMPLE AVEC FILE

Soit H | REP un historique complet d'une représentation de file. Si r est une valeur
linéarisée de H|REP, r.items sont les éléments de r (donc pour file les éléments)
Prenons <r l'ordre partiel tel que x <r y si et seulement si le STORE de x arrive 
avant INC de y.
Pour q, on peut dénoter <q l'ordre total sur ses items.

Si on prend l'invariant (r.back L 1)
A (Vi. i 2 r.back + r.items[i] = null)
A (lbound(r.items) = 1)

et la fonction d'abstraction A(r) = 14 ] items(r) = items(q) A cr C <J

Ici, les valeurs de représentation correspondent à l'ensemble des files où leur items sont
dans les arrays, ordonné dans un ordre en fonction de leur enq. Cette implémentation autorise
si les enq sont concurrent qu'un élément avec un index supérieur à un autre élément soit 
défilé avant un élément avec un index inférieur.
EXEMPLE

## Preuves

On assume tout d'abord que toutes les valeurs des éléments dans une file sont unique.

Nous voulons prouver le lemme suivant :
Pour une file séquentielle,
Si x est enfilé avant y, alors x ne peut pas être défilé après y.

Théorème:
Pour cela, on utilise et prouve les théorèmes suivants :
Si un Enq d'un x, Enq d'un y, Deq d'un x, Deq d'un y sont des opérations complètes
sur H tel que Enq de x précède Enq de y, alors Deq y ne précède pas Deq x.

Preuve:
Supposon que le deq de y est arrivé avant celui de x. Si on prend une linéarisation,
et que qi et qj sont les valeurs de la file qui suivent les opérations de Deq x et y
respectivemen. On a j < i, donc qj-i = [y, ..., x, ...], ce qui implique que
y a été emfilé avant x, contradiction.

Le problème de ce théorème est qu'il ne garantit pas que dans l'implémentation
de la file, des éléments emfilés disparaissent de la file, ou alors que des
nouveaux éléments non emfilés apparaissent.

Théorème:
Pour cela on prouve les théorèmes suivant :
Si Enq x précède Enq y, et que y est désenfilé, alors x a été désenfilé ou
alors il y a un désemfilage concurrent avec celui de y.

Preuve:
Prenons une linéarisation. Supposons que x n'a pas été désemfilé.
Prenons qj la valeur de la file qui suit le désenfilage de y.
Si y a été défilé mais pas x, alors la valeur de qj-1 devrait être [y, ..., x, ...],
ce qui contredit que x a été enfilé avant y.

Théorème:
Si x a été désenfilé, alors il a été enfilé, et le Deq de x ne précède pas Enq de x.

Preuve:
Supposons que Deq de x précède Enq de x. Prenons une linéarisation, et prenons
qi et qj les valeurs respectivement après le Enq et le Deq.
On a d'après notre hypothèse j < i. Donc qj-1 = [x, ...] et qi = [..., x],
ce qui implique par l'unicité de x, que i <= j-1 < j, qui est une contradiction.

## Conclusion

Pour conclure, la linéarisabilité, introduite par Maurice Herlihy et 
Jeannette Wing, permet de simplifier radicalement le raisonnement sur 
les objets concurrents.

Sans elle, le sens d’une opération dépendrait de son entrelacement précis 
avec les autres opérations concurrentes, ce qui nécessiterait des 
spécifications beaucoup plus complexes.

Enfin, elle laisse une grande liberté d’implémentation : tant que les comportements 
produits sont linéarisables, l’implémenteur peut choisir le niveau de concurrence 
le plus efficace.

Autrement dit, plutôt que de complexifier le raisonnement sur la concurrence, 
la linéarisabilité permet de ramener un problème concurrent complexe à un problème 
séquentiel plus simple.

## Bibliographie
