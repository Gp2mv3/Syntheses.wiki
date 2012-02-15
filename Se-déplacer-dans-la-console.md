Il faut savoir que dans une console on est toujours quelque part, comme dans un gestionnaire de fichier.
Pour savoir où on est, c'est très simple, il suffit d'écrire (Print Working Directory)

`$ pwd`

Pour voir les fichiers dans le dossier actuel, il suffit de faire (List Segments)

`$ ls` ou `$ ls -a`

Le deuxième affiche aussi les fichiers cachés (i.e. ceux qui commencent par un `.` comme `.git`).

`.` pointe vers le dossier actuel et `..` vers de dossier parent.
Pour se déplacer il faut utiliser la commande (Change Directory) `$ cd new_directory`.

`new_directory` peut être de deux sortes

1. Un chemin absolu (i.e. qui commence par un `/`). Ces chemins là commencent de la racine.
2. Un chemin relatif commence du dossier actuel, ils sont sous 4 formes.
    1. `$ cd ./new_directory` rentre dans `new_directory` qui est dans le dossier actuel.
    2. `$ cd new_directory` identique au précédent.
    3. `$ cd ../new_directory` va dans `new_directory` qui est dans le dossier parent.
    4. `$ cd ~/new_directory` va dans `new_directory` qui est dans le dossier personnel.