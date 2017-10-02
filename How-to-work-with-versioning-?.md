# Intro
Ce document est là pour vous expliquez comment utiliser Git, Visual Studio, GitHub. C'est pas super simple alors je vais faire mon mieux.

## La philosophie Git
Bon en gros Git, ça permet de versionner son boulot. Plus qu'un outil pour faire des sauvegardes, il intègre tout ce qu'il faut pour pouvoir bosser à plusieurs sur du code, sans trop se marcher sur les pieds.

### Concepts

#### Les commits

Dans le monde du versioning, c'est la star : le commit. Ca désigne une modification. Un ou plusieurs fichiers, une ou plusieurs lignes modifiés. Une portion de boulot réalisé. Le plus souvent vous commitez, le mieux c'est. **Important : tout commit doit avoir une courte description rédigée, j'insiste rédigée** (ndlr : sinon, je vous tire les cheveux)

#### Les branches

Le vrai concept central dans Git c'est celui des **branches**. Une branche c'est une version plus ou moins stable de l'application centrée sur une fonctionnalité particulière. 

En fait, pendant le développement, vous aller travaillé sur une branche à la fois, et souvent switcher entre plusieurs (2 ou 3 max si on est bien organisé).

Une branche c'est un ensemble, ou plutôt une suite ordonnées de commits (commit = modification = version de la branche). Une part de ces commits est hérité au moment de sa création, notez que si la branche mère évolue ensuite, **les changements ne sont pas directement intégré dans les branches filles**, retenez ça, c'est important. L'autre part des commits, c'est tout ce qu'on va faire au cours de la vie de la branche.

Les branches, contrairement à ce qu'on pourrait penser, ne sont pas exclusivement hébergée en ligne. Les branches sont d'abord **locales** avant d'avoir une version **distantes**, le temps des modifs, elles seront différentes, puis à termes, les deux disparaissent par fusion dans une autre branche. **Important : nommer bien vos branches, en mettant le nom de la racine, le votre, et de la fonctionnalité que vous développez** (ndlr : sinon je vais râler)

Il y a une branche distante particulière, c'est *master* (connue comme *upstream* sur d'autres services que GitHub), ça c'est la branche principale de l'application, où tout nos changements vont petit à petit, après avoir suivit un cycle de vie précis que je détaillerais dans 3 secondes et demi, fusioooooooooooner. **Important : On ne commit pas de petit changement à la noix sur le master, seulement  des pull request, j'en parle tout de suite** (ndlr : sinon je casse la touche Entrée de votre clavier)

Les branches locales elles sont à priori propre à chacun des développeurs. Dans l'absolue elles prennent racine dans le master, sont modifiés à coup de commits, puis sont publié en tant que branches distantes via *pull request*, avant d'être fusionnées dès lors qu'elles sont validables (aucun conflit de fusion) puis validé par les autres dév.  **Important : La validation finale de pull request est réalisée par le responsable qualité code** (ndlr : sinon je vous coupe les doigts).

#### Pull

Faire un push c'est récupérer les commits de la branche distante à votre branche locale. **Important : faite toujours un pull dès que vous avez switcher de branche pour travailler, sinon vous pourriez être bloqué lors du push dans le cas où il vous manque des commits du passé, appeler moi si ça arrive** (ndlr : Mais ça se passera pas bien ni pour vous, ni pour lui qui vous a bloqué)

#### Push

Faire un push, c'est publier ses commits sur une version distante de votre branche. Attention, une fois que c'est parti, on peut la modifié, c'est inscrit pour **toujours** dans le versionning, même si on peut publier par la suite un commit annulant la modif, mais on perd du temps. **Vraiment important : vérifier toujours sur quelle branche vous pusher** (ndlr : Si vous vous trompez, je vend vos reins sur le marché noir, nan vraiment, vous trompez pas).

### Bon concrétement ?

Bon alors j'ai conscience que c'est un peu flou tout ça, alors petit guide concret de ce que vous avez faire.

Le projet va être divisé en pas mal de tâches. Imaginons que vous aillez à développer la classe de test Analyzer :

1. Pull le master (on rapatrie les mises à jour de la branche principale)
2. Créer une branche "master_benji_testAnalyzer" sur laquelle vous seul allez travailler prenant racine dans le master
3. Travailler dessus, en faisant des commits 
4. Push, envoyer vos commits sur la branche distante
5. Créer une pull request de "master_benji_testAnalyzer" vers "master"
6. Vérifier qu'il n'y ai pas de conflit
7. Demander aux autres de checker votre code 
8. Quand tout le monde à valider, je valide la pull request
9. Vous supprimer votre branche locale "master_benji_testAnalyzer"

Lors de l'étape 6, il se peut que des conflits soient apparus (si vous développer vite, vous n'aurez pas ce soucis ;))

Si c'est le cas, il va vous falloir rapatrier les changements qu'il y a eu sur "master" entre le moment où la branche a été crée, et la validation de pull request.
Dans ce cas, travailler sur le branche "master_benji_testAnalyzer", puis pull depuis la branche master distante 

### Point d'attention

- Nommer bien vos branches 
- Rédiger bien vos description de commit
- Faite attention à la branche sur laquelle vous travailler
- Faite gaffe à la branche ou vous commitez
- Faite gaffe à la branche ou vous pushez
- Ne travailler jamais sur master (sauf pour créer des nouvelles branches, pas sur que vous ayez besoin d'ailleurs)
- Ne valider jamais de pull request sans mon accord
- Relisez bien les pull request des autres, et *donner votre avis*

*Super important : Si vous faites tous ça, que je n'ai peu l'occasion de vous couper les doigts ou je ne sais quoi, je vous offre des kinders*



