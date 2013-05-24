Les applications disposent d'un "mode maintenance" activable indépendamment par application. Seul les utilisateurs ayant le statut de "super admin" continuerons à avoir un accès à l'application, les autres seront redirigés vers la page `web/maintenance.php`.

Deux solutions pour activer le mode maintenance :
* En ligne de commande : `php symfony lufy:maintenance <nom_de_l_application>`
* En FTP : créer un fichier dans `data/lock/` nommé `<nom_de_l_application>.lck`

Pour le désactiver il suffira d’exécuter la commande une deuxième fois ou de supprimer le fichier .lck crée précédemment.