## Utilisation de base

### Créer un nouveau dépôt

<pre>$ git init</pre>


### Ajouter des fichiers au dépôt

<pre>$ git add .</pre>


### Envoyer les fichiers sur le dépôt local

<pre>$ git commit</pre>


### Ajouter des fichiers et les envoyer au dépôt local

<pre>$ git commit -a</pre>


### Envoyer les fichiers du dépôt local vers le dépôt distant

<pre>$ git push</pre>


### Récupérer les fichiers d'un dépôt distant

<pre>$ git clone url_du_depot</pre>

  _par exemple : git clone http://repository.fr/git/.git_

  Si le message suivant apparaît : _warning: remote HEAD refers to nonexistent ref, unable to checkout_, saisir la commande suivante "git update-server-info"


### Mettre à jour les fichiers du dépôt distant vers le dépôt local

<pre>$ git pull</pre>

## Utilisation avancée

### Tags

#### Lister les tags

<pre>$ git tag</pre>

#### Ajouter un tag

<pre>$ git tag name_of_tag</pre>

#### Supprimer un tag

<pre>$ git tag -d name_of_tag</pre>

#### Pousser un tag sur le dépôt distant

<pre>$ git push --tags</pre>

### Branches

#### Lister les branches

<pre>$ git branch</pre>

#### Ajouter une branche sur le dépôt local

<pre>$ git branch name_of_branch</pre>

#### Changer de branche

<pre>$ git checkout name_of_branch</pre>

#### Ajouter une branche et la sélectionner

<pre>$ git checkout -b name_of_branch</pre>

#### Pousser une branche sur le dépôt distant

<pre>$ git push origin name_of_branch</pre>

#### Supprimer une branche du dépôt distant

<pre>$ git push origin :name_of_branch</pre>

#### Merger une branche

Revenir sur la branche master

<pre>$ git checkout master</pre>

Merger la branche

<pre>$ git merge name_of_branch</pre>

## Problèmes courants

### warning: remote HEAD refers to nonexistent ref...

<pre>$ git update-server-info</pre>

### receive.denyCurrentBranch

* `vi /path/to/repository/.git/config`

```
[receive]
        denyCurrentBranch = false
```

### Cas d'un repository contenant plusieurs branches

* Récupérer le repository

<pre>$ git clone URL DEST</pre>

* Se connecter à la branche distante et créer une branche locale basée sur la branche distante

<pre>
$ cd DEST
$ git branch -r 
$ git checkout origin/branch
$ git checkout -b branch
</pre>