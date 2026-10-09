### 1981 en janvier

Je suis revenu de vacances et l'ordinateur que mon père a acheté à Noël trône sur le bureau. C'est un bloc blanc qui comprend le clavier, le lecteur de cassette ainsi que toute l'électronique de l'ordinateur avec en face un écran qui affiche l'invite de commande en vert clignotant: _Ready._ Pour toute documentation, j'ai un cahier entièrement en anglais que je ne comprends qu'à moitié. Le dictionnaire bilingue ne m'aide guère: _Mais c'est quoi un pixel???_ 

Je mets un certain à comprendre comment lire un programme depuis une cassette et il me faut quelques jours avant de commencer à écrire mes premières lignes de code. A partir de ce moment là, le goût de la programmation ne me quittera plus.

A l'époque, il n'y avait guère de choix. On ouvrait l'ordinateur directement dans l'environnement du Basic qui était à la fois le langage de programmation et le _shell._ Mais cette simplicité offrait aussi une approche plus directe de la programmation. On ouvrait la machine et on pouvait commencer à taper notre code et à l'exécuter directement.

Aujourd'hui, Python offre en partie cette simplicité, mais au prix d'une certaine complexité d'installation des bibliothèques nécessaires. J'ai longtemps rêvé de mettre à disposition un environnement qui nous ramènerait à la simplicité d'antan. Enfin, à une certaine simplicité.

### Langage de programmation

Parce qu'aujourd'hui ma partie ce sont les langages de programmation. Et ça tombe bien, j'en ai fait un. Et en plus il tourne dans le navigateur sous la forme d'une bibliothèque WASM... J'ai tout ce qu'il faut pour recréer l'expérience du passé...

Le problème c'est que c'est un _Lisp._

Il a quelques avantages, il est rapide, il est parfaitement à l'aise avec la boucle d'événements de Javascript, au cas où des gens seraient intéressés par ce genre de remarques.

Mais ça reste un Lisp, et pour des raisons qui ne m'échappent qu'à moitié, je doute que ce soit le langage parfait pour apprendre.

### Python

Alors, la solution, c'est la transpilation... On écrit en Python et hop!!! on retraduit directe en LispE pour l'exécution... Ni vu ni connu...

Et si on doit faire un Python, pourquoi ne pas le franciser... Je peux tout faire, puisque je contrôle tout.

Et pourquoi ne pas construire aussi une interface dans le Web, où l'on peut écrire et exécuter du code. Comme ça n'importe qui sans installation complexe peut commencer à jouer avec.

Et puisque jouer est souvent le premier pas, j'ai aussi quelques jeux sympas tout droit sortis des années 80:

- Snake
- Envahisseurs
- Casse-briques

D'un côté le code, de l'autre l'exécution. Dans le même environnement, comme autrefois avec Basic.


<img width="800" height="600" alt="17  Les envahisseurs de l&#39;espace" src="https://github.com/user-attachments/assets/9a6d9e9d-bf70-4898-82da-6aea8b5444e7" />

### La Pythonerie

La Pythonerie est un environnement complet qui tourne dans le navigateur. Il est disponible directement [ici](https://clauderouxster.github.io/Pythonerie/), mais vous pouvez aussi l'installer via un serveur Python.

Chaque élève peut ainsi écrire ses programmes, les tester et les enregistrer sur disque pour les partager avec ses amis.

