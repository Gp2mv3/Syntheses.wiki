Il est possible de contribuer à ce resitory en y ajoutant des synthèses, des corrections d'APE ou simplement en modifiant celles déjà existantes.

## Configurer git

Pour cela, il faut utiliser l' [[utilisation avancée|https://github.com/Gp2mv3/Syntheses/wiki/Utilisation-Avancée]] et se [[créer un compte|Créer-un-compte]].

Vous devez ensuite [configurer git](http://help.github.com/set-up-git-redirect) pour le lier à votre compte _github_.

## Editer

Faites maintenant les changements désirés.

Vous pouvez utiliser les _Makefile_ de la manière suivante

`$ make` Pour compiler votre fichier `.tex` en `.pdf`.

`$ make release` Pour mettre votre fichier `.pdf` dans le dossier release au bon endroit.

## _Commiter_ et _pusher_

Ouvrez ensuite une [[console|Ouvrir-une-console]] et [[déplacez|Se-déplacer-dans-la-console]] vous dans le dossier `Syntheses`.

Ecrivez

`$ git status`

Vous pouvez alors voir les fichiers que vous avez modifié, ajouté et supprimé. Pour voir ce que vous avez modifié plus précisément sur `fichier`, écrivez

`$ git diff -- fichier`

Vous devez maintenant signaler les fichiers que vous avez modifié et que vous **voulez** _commiter_.
Pour cela, il faut utiliser la commande `add` de `git`. Si vous voulez ajouter `fichier`, écrivez

`$ git add fichier`

Vous pouvez vérifier que ça a bien marché avec un `$ git status`.
Quand vous êtes satisfait de ce que `$git status` dit qu'il va _commiter_, écrivez

`$ git commit -m "Un message descriptif #12"`

(Ici, je suppose que le _commit_ résoud l'issue numéro 12 de _github_, c'est pas obligatoire mais ça permet à _github_ d'afficher le _commit_ dans la conversation de l'issue 12).
Si vous oubliez le `-m "foo"`, git va ouvrir votre éditeur de texte par défaut et attendre que vous écriviez la description du _commit_ et que vous sauviez le fichier. Si vous le laissez vide, le _commit_ sera annulé.

Vous pouvez maintenant apercevoir à l'aide d'un `$ git log` que vous avez fait un nouveau _commit_.
Seulement, ce _commit_ n'est pas encore sur _github_. Pour le mettre sur _github_, faites

`$ git push origin master`

Voilà, les autres développeurs peuvent maintenant bénéficier de vos _commits_ à l'aide d'un `$ git pull`.
Notez que si vous n'êtes pas enregistré en tant que contributeur, il faudra attendre qu'un contributeur accepte votre _push_ en tant que valide avant de le voir sur _github_.

Si vous avez eu un problème. Regardez dans la [[FAQ|FAQ]] si votre question a déjà été posée et résolue. Sinon, demandez ou cherchez sur Google.