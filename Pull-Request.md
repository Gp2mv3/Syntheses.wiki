Toute la démarche est expliqué dans le [[wiki de github|https://help.github.com/articles/about-pull-requests/]].

Voici ce qu'il faut faire.

Vous ne pouvez pas faire de push sur le repo de Gp2mv3 car vous n'êtes pas un contributeur, il vous faut donc forker son repo à votre nom et ensuite pusher sur votre repo puis demander un pull request pour qu'on merge votre repo avec celui de Gp2mv3. Ca a l'air compliqué comme ça mais c'est en fait très simple.

Connectez vous sur le site et allez sur le [[repo de Gp2mv3|https://github.com/Gp2mv3/Syntheses]].
Cliquez sur le bouton _Fork_.
Vous venez de forker le repo de Gp2mv3 à votre nom !

Dites maintenant à _git_ que vous avez rajouté un repo, et donnez lui un nom (ici j'ai décidé de l'appeler _mine_)

`$ git remote add mine git@github.com:your_username/Syntheses.git`
Replacez `your_username` par votre pseudo sur _github_.

Vous pouvez maintenant pusher sur votre repo personnel.
`$ git push mine master`

Fini la console, retournez sur le github sur votre repo personnel ! Et cliquez sur _Pull Request_ (c'est juste à côté de _Fork_).
Mettez un joli titre et un joli texte expliquant vos changements et appuyez sur _Send pull request_.

Voilà, il n'y a plus qu'à attendre le feedback d'un collaborateur :)