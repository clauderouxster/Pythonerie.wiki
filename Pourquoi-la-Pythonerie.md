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

La Pythonerie est un environnement complet qui tourne dans le navigateur. Il est disponible directement ici: [La Pythonerie](https://clauderouxster.github.io/Pythonerie/), mais vous pouvez aussi l'installer via un serveur Python.

Chaque élève peut ainsi écrire ses programmes, les tester et les enregistrer sur disque pour les partager avec ses amis. Si un serveur Python est installé, alors il suffit aux élèves de créer une archive pour que celle-ci s'enregistre dans le répertoire _Téléchargement_ de leur machine, mais aussi dans un répertoire consacré dans la machine de l'enseignant.

Le langage est entièrement en français, mais avec une syntaxe Python:

```Python
# 3. Les boucles : pour et tantque

# pour ... dans : répéter pour chaque valeur
affiche("Table de 7 :")
pour i dans intervalle(1, 11):
    affiche(i, "x 7 =", i * 7)

# On parcourt aussi une liste
fruits = ["pomme", "poire", "cerise"]
pour fruit dans fruits:
    affiche("J'aime les", fruit + "s")

# tantque : répéter tant qu'une condition est vraie
n = 1
tantque n < 1000:
    n = n * 2
affiche("Première puissance de 2 au-delà de 1000 :", n)

# sortir quitte la boucle, continuer passe au tour suivant
pour i dans intervalle(10):
    si i == 3:
        continuer
    si i == 7:
        sortir
    affiche("i =", i)

```


### Exemples
L'environnement vient avec un vingtaine de programmes fournis en exemple que l'élève peut charger et exécuter dans son navigateur. Certains programmes sont plus éducatifs que d'autres:


<img width="800" height="600" alt="11  Courbe mathématique" src="https://github.com/user-attachments/assets/19a63c35-a3cc-403e-b674-b48c10f41948" />


### Le navigateur

Le navigateur est universel et il possède tout ce qu'il faut pour jouer de la musique ou afficher des images. En revanche, beaucoup de ces manipulations sont assez complexes à réaliser en Javascript.
Sauf que La Pythonerie peut communiquer directement avec Javascript.

De façon transparente. Un certain nombre d'instructions du langage appelle en réalité Javascript en sous-main, pour effectuer ces opérations de façon efficace et simple:


```Python
# 8. Une balle qui rebondit
# animer(fonction, délai) appelle la fonction toutes les "délai" millisecondes.
# Clique sur « Arrêter » pour stopper l'animation.

x = 100
y = 100
dx = 6
dy = 4.5
rayon = 25

fonction image():
    # += dans une fonction modifie la variable du programme (sinon, on écrit x =: valeur)
    x += dx
    y += dy
    # On rebondit sur les bords
    si x < rayon ou x > largeur() - rayon:
        dx *= -1
    si y < rayon ou y > hauteur() - rayon:
        dy *= -1
    fond("gris foncé")
    couleur("orange")
    disque(x, y, rayon)
    couleur("blanc")
    taille_texte(18)
    texte(10, 10, f"x = {arrondi(x)}   y = {arrondi(y)}")

cache_tortue()
animer(image, 20)
```

Ce qui donne:
<img width="800" height="600" alt="8  Animation" src="https://github.com/user-attachments/assets/24a29d84-ec58-49d8-93c1-126b37e0bc19" />

### Conclusion

Ce projet est Open Source et il est disponible ici: [La Pythonerie](https://github.com/clauderouxster/Pythonerie). Je ne cherche pas à monter une entreprise, mais plutôt à promouvoir l'informatique à l'âge de l'IA. D'ailleurs, si vous vous rendez sur la page de garde du GitHub, vous verrez que j'ai aussi mis à disposition un fichier de compétences pour qu'une IA puisse écrire du Python de la Pythonerie directement.

Si cela vous intéresse, vous pouvez aussi lire le [mode d'emploi](https://clauderouxster.github.io/Pythonerie/guide.html) destiné à un public jeune.


