# Presentation article 2

## Introduction

### Présentation du papier

Bonjour, commençons tout d'abord par une brève mise en contexte.

L'article que je vais vous présenter se nomme "A fully abstract may testing 
semantics for concurrent objects" et a été 
écrit au début des années 2000.

Il a été réalisé par Alan Jeffrey, travaillant à l'Université DePaul
à Chicago, et aussi affilié à l'entreprise Alcatel-Licent, une société multinationale
spécialisée dans la télécommunication. Ses travaux portent notamment sur la
sémantique formelle des langages, la concurrence ainsi que les bisimulations,
avec ici une liste non exhaustive des papiers qu'il a publié.

Il a aussi été réalisé par Julian Rathke, qui travaillait à ce moment là
à l'Université de Sussex au Royaume-Uni, et qui a nottament publié des
équivalence avec le pi calculus par exemple et sur des systèmes mobiles.

Le sujet de l'article va donc parler d'équivalence et de systèmes concurrents.

### Motivation

Mais pourquoi on veut parler d'équivalence dans des programmes concurrents ?

Imaginez que vous soyez en charge de réaliser des optimisations pour 
un compilateur d'un langage concurrent, afin d'en améliorer ses performances. 
Les tests unitaires et les tests d'intégrations passent. 
Les optimisations sont ajoutés dans la nouvelle
version stable du compilateur. 

Helas quelques jours plus tard, une entreprise qui utilise votre compilateur
vient vous voir furieuse. un de leur système critique, qui tournait sans
problèmes depuis des années, vient de subir un deadlock. Et le coupable
est votre optimisation.

Le problème vient du fait que, avec vos tests unitaires et d'intégrations,
vous avez capturés qu'une partie infime des possibilités d'interractions
entre programme concurrent.

C'est ici qu'intervient l'équivalence entre programme. On veut pouvoir 
montrer qu'avant et après l'optimisation, les programmes garderont le
même comportement.

L'article que je vais présenter propose une sémantique afin de pouvoir
comparer le comportement de systèmes concurrents, et utilisable dans
des contextes réels.

### Introduction au sujet

Revoyons le titre de l'article et partitionnons-le afin de comprendre de quoi 
il va être exactement question.

#### Système concurrent

Tout d'abord "for objects concurrents". 
On comprend qu'il va s'agir ici de raisonner sur des objets au sein d'un systèmes concurrent.

Nous avons vu dans ma présentation sur la linéarisation qu'un système concurrent est une
collection d'unités d'executions séquentiels (processus, threads, ...), communiquant à travers
des objets partagés et typés, et dont les interractions entre processus était modélisé par
des séquence d'évènements sur des opérations, qu'ils avaient appelé Historique.

L'article lui utilise un système orienté objet, où les évènements de "l'historique" sont des 
appels et retour de méthodes sur des objets, et où les historiques sont appelés trace.

Comme on est dans un contexte d'orienté objet, il est possible de modéliser ces traces en UML :

Prenon l'exemple d'un objet qui est un objet qui est reférence vers un entier, et qui possède 
une methode get pour récupérer la valeur de l'entier, et une méthode set pour modifier la valeur de la référence.

Dans un premier temps, on envoit un message à l'objet en appelant la méthode set pour lui demander 
de modifier sa valeur de référence par 5. L'objet met à jour sa valeur de référence puis renvoie une 
réponse pour dire que l'opération est terminée à travers le return.

On peut également vouloir récupérer sa valeur de référence en lui envoyant un message via l'appel de la méthode
get. L'objet répond alors par sa valeur courante avec un return 5.

Les objets peuvent également communiquer entre eux : un objet peut appeler une méthode d'un autre objet, ce
qui crée une intéraction entre ces deux entités.

Il est aussi possible de modéliser textuellement une trace, en une séquence de messages comme les historiques 
d'executions que l'on avais vu.

Une notation qui change est que les messages sont annotés par ? pour indiquer qu'un message est entrant, et ! qu'un message est sortant.
Si on prend le point de vu d'un objet qui appelle la méthode d'un autre objet, la trace serait celle là,
avec l'appel à la méthode de l'objet donc message entrant puis sortant pour appeler l'autre méthode puis
ressortant et voilà.

Ici deux notations manquent encore au modèle des traces présenté dans le papier.

Le premier ajout concerne la concurrence. On veut pouvoir modéliser le fait que plusieurs threads
interagissent simultanément avec des objets en leur envoyant des messages. Si on prend la modélisation 
en UML cela peut être illustré en montrant que les appels sont fait en parallèle. 
Dans la modélisation textuel, on donne des identifiants aux threads, afin de savoir quel threads est responsable
du message envoyé. On retrouve bien le concept de concurrence, puisque deux appels peuvent se
chevaucher.

Le deuxième ajout concerne la portée des noms d'objets. En effet, si l'on souhaite représenter une 
interraction avec un objet Factory qui crée un nouvel objet.
Avec simplement des interractions d'appels et des retours, 
il est compliqué pour l'environnement d'execution de savoir que c'est un nouveau nom d'objet, et que
celui-ci n'est pas réutilisé, c'est à dire qu'il proviendrait d'une instance d'objet existante. 
Dans la représentation UML, cette création est indiquée par une flèche annotée "create" signalant
l'apparition d'un nouvel objet.
Dans la représentation textuelle, cette information est rendue explicite en annotant le nom de l’objet
avec ν, indiquant qu’il s’agit d’un nom nouvellement généré.

### Langage 

Afin de donner un contexte, raisonner sur le système et définir les comportements possibles de celui-ci, ils définissent
un langage minimal avec des objets et des threads, que je présenterais par la suite.

Ils définissent aussi un système de type ainsi qu'une sémantique opérationnel pour l'execution des programme et
aussi la définition formelle de la sémantique des traces.

### Semantique par tests

Passons à la partie "may testing semantic" de l'article. Une sémantique permet de donner un sens
à un programme, de décrire son comportement, et notamment de pouvoir comparer des programmes
entre eux. 

La sémantique par tests elle s'intéresse au comportement d'un programme en observant comment il
réagit à des tests spécifiques.

Prenons l'exemple de deux programmes qui définissent tout deux une fonctions get
Le premier renvoit bien une bonne valeur mais le deuxième programme bloque au moment de l'appel.
Si on crée un test qui appel la fonction get des deux cotés, le comportement n'est pas le même
car le 1er renverra une valeur, alors que le 2ème bloquera. Le 1er réussit le test alors que
le deuxième ne réussit pas.


A REFAIRE
On peut en déduire un préordre, avec pour chaque Test "bon" 1 [= 2 si et seulement si 1 a le même comportement
lors du test que 2.

Le "may testing semantic" elle introduit une notion de succès. Un test sur un programme peut réussir si il existe 
une exécution qui donne un succès. La notion de succès diffère en fonction des programmes, ça peut être atteindre
un certain point dans une execution, ou des asserts par exemple.

Ce qui permet de définir
Et 1 [=may 2 si et seulement si 1 || T réussit, alors 1 || T réussit.

Le problème vient de la ligne là, Tout les tests possibles, quantifier et raisonner sur une infinité de programme 
est énorme et très complexe.

Pour pouvoir prouver des résultats sur le may testing, on voudrais alors pouvoir raisonner sur un contexte plus simple
et manipulables.

C'est là que viens la notion de abstraction totale. Une sémantique est une abstraction d'une autre si le nouvel
ordre avec les programme transformé est équivalent à l'ordre dont on veut faire l'abstraction. 
On voudrais alors pouvoir trouver une transformation et un ordre qui garantisse ça pour le
may, et qui soit plus facilement manipulables.

C'est ici que rentre en jeu notre système les traces (ou historique). 
Pour un programme C, avec la sémantique opérationnelle que nous allons définir 
on peut définir les possibles exécutions, avec s les séquences d'interractions
qui a mené à cette exécution. On peut écrire Trace(C) qui est l'ensemble de toutes les traces possibles

Le but de l'article est de, pour un système donné, montrer
Traces 1 inclus dans Trace 2 est équivalent C1 [= may C2.

On passerais d'un raisonnement sur tout les programmes possibles, à un raisonnement sur des comportements observables,
ce qui devient beaucoup plus simple.

Voilà après cette légère introduction passons à comment l'article définit cette abstraction.

## Définition du système

### Langage utlisé

Commençons tout d'abord par voir le langage minimal utilisé, et qu'est-ce qu'il est possible de faire.
Il est tout d'abord composé de composants, qui sont des collections de threads et d'objets en parallèle.
Les objets sont des ensembles de méthodes.
Une méthode prend son nom, des paramètres et un corps qui est une expression.
Un thread est peut appeler ou mettre à jour les méthodes d'un objet, peut comparer les objets,
et peut lui même créer de nouveaux threads et de nouveaux objets.

Si on reprend l'exemple du début, on peut faire un objet IntRef, et un thread qui utilise la méthode get
puis set.

### Système de type

Pour ce langage minimal, ils ont défini un système de type, avec par exemple les composant parallèles
et le let.

### Sémantique opérationnelle

On veut pouvoir exécuter ce langage minimal pour calculer des traces.
Pour cela ils définissent 3 relations :
- La première est la congruence pour pouvoir notamment comparé des programmes structurellement. A REVOIR
- La deuxième qui est une béta réduction classiques, et indépendamment sur les threads
(et introduit pas de race condition)
- La Theta reduction qui lui s'occupe des réductions les intérractions entre les objets
On définit => représente que on peut attendre C à C' par une suite de réduction.
et les threads, c'est-à-dire les différents appels et mis à jour de méthodes
(MONTRER LA THETA REDUCTION)

Si on prend le programme qu'on avait au début, on le réduit, ça donne ça.


## Definition de may test pour notre système

Nous avons dis avant que le may testing s'intéresse au succès de l'exécution d'un test.

Pour pouvoir introduire notre préordre may sur notre langage, on doit définir
ce qu'est un test qui réussit.

Pour cela, il faut définir la notion de barb pour un composant. Un barb est ici
un objet avec une méthode succ de type, et un composant réussit le test si
il communique sur ce même objet via cette méthode.

En formalisant, on a que un composant est strongly barbs par rapport à b (le test)
si il est équivalent à un composant avec un parallèle un thread fraichement créé qui réussit.

Avec ça, on peut dire grace à notre sémantique opérationnelle de tout à l'heure que un composant
réussit, si il existe exécution possible du composant qui réussit le test.

Et donc le préordre du may test peut être définit par :
Pour un test bien typé qui à accès au barb, si pour un test donné  il existe une exécution qui passe le test
pour un composant C1 alors il existe une exécution qui passe ce test pour C2.

## Traces

Formalisons maintenant les traces.

Après avoir définit formellement le préordre du may test pour le langage, il faut maintenant définir
la sémantique des traces pour pouvoir prouver l'équivalence.

Pour cela, on a besoin de rajouter 

## Soundness

On fait un opérateur d'intersection merge, vu qu'on a ajouté des extensions
il faut pouvoir repasser aux langages minimal pour en revenir aux langage.

Ensuite ils font en sorte de pouvoir décomposer des exécutions en trace pour C1
et en trace complémentaire pour C2.

Si C1||C2 réussit, alors il existe une trace de C1 et une trace complémentaire de C2
pour atteindre cet état, avec soit C1 qui appel, soit C2 qui appel.

FINAL

On suppose que la trace de C1 est incluse dans la trace de C2
On suppose que C1||C0 peut réussir,

Cette réussite peut se transformer en trace.
Or les traces de C1 sont dans C2.

En recomposant 

On fais en sorte de pouvoir passer de trace à exécution, et inversement.

Prop 4.3

On composer et décomposer des traces ça nous sert de revenir à des traces ou des executions. 
Pour n'importe quel component bien typé
tel que C1 vv C2 congrue à C
Si C1 =s> C1' et C2 =nons> C2', alors on a que C => C' avec C' congrue à C1' vv C2'
Si C => C', alors il existe une trace s tel que C1 =s> C1' et C2 =nons> C2' avec C' congrue à C1vvC2 

Corollaire 4.4

Pour n'imoorte quel component C1 et C2 tel que C1vvC2 congrue à C, et C =vb, il existe une
trace s tel que C1 =s> C1' et C2 =nons> C2' avec soit C1'->b ou C2'->b
## Completness

## Conclusion

Lien vers la sémantique des jeux, bisimulation et must testing
