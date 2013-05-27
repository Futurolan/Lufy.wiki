## Utilisation de base

### Créer un nouveau dépôt

```
git init
```

### Ajouter des fichiers au dépôt

```
git add .
```

### Envoyer les fichiers sur le dépôt local

```
git commit
```

### Ajouter des fichiers et les envoyer au dépôt local

```
git commit -a
```

### Envoyer les fichiers du dépôt local vers le dépôt distant

```
git push
```


### Récupérer les fichiers d'un dépôt distant

```
git clone <url_du_depot>
```

  _par exemple : git clone http://repository.fr/git/.git_

  Si le message suivant apparaît : _warning: remote HEAD refers to nonexistent ref, unable to checkout_, saisir la commande suivante "git update-server-info"


### Mettre à jour les fichiers du dépôt distant vers le dépôt local

```
git pull
```

## Utilisation avancée

### Tags

#### Lister les tags

```
git tag
```

#### Ajouter un tag

```
git tag <name_of_tag>
```

#### Supprimer un tag

```
git tag -d <name_of_tag>
```

#### Pousser un tag sur le dépôt distant

```
git push --tags
```

### Branches

#### Lister les branches

```
git branch
```

#### Ajouter une branche sur le dépôt local

```
git branch <name_of_branch>
```

#### Changer de branche

```
git checkout <name_of_branch>
```

#### Ajouter une branche et la sélectionner

```
git checkout -b <name_of_branch>
```

#### Pousser une branche sur le dépôt distant

```
git push origin <name_of_branch>
```

#### Supprimer une branche du dépôt distant

```
git push origin :<name_of_branch>
```

#### Merger une branche

Revenir sur la branche master

```
git checkout master
```

Merger la branche

```
git merge <name_of_branch>
```

## Problèmes courants

### warning: remote HEAD refers to nonexistent ref...

```
git update-server-info
```

### receive.denyCurrentBranch

```
vi /path/to/repository/.git/config
```

```
[receive]
        denyCurrentBranch = false
```

### Cas d'un repository contenant plusieurs branches

* Récupérer le repository

```
git clone <url_depot>
```

* Se connecter à la branche distante et créer une branche locale basée sur la branche distante

```
cd DEST
git branch -r 
git checkout origin/<branch>
git checkout -b <branch>
```