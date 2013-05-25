# Frontend

## Actions

### Index

Affiche la liste des équipes du joueur connecté.

### View
* Paramètres GET
 * team_id

Affiche la fiche de l'équipe, les joueurs présents et les actions de management en fonction des permissions de l'utilisateur

### New

Formulaire de création d'une équipe

### Edit

Formulaire d'édition d'une équipe

### Delete

Supprime une équipe. Les membres seront également supprimés.

### Players
* Paramètres GET
 * team_id

Page de gestion de la composition de l'équipe

### AddMember
* Paramètres GET
 * team_id
 * user_id

Ajoute un joueur dans l'équipe

### DeleteMember
* Paramètres GET
 * team_id
 * user_id

Supprime un joueur de l'équipe.

### SetPlayer
* Paramètres GET
 * team_id
 * user_id

Défini/Retire le statut "is_player" d'un membre de l'équipe

### SetCaptain
* Paramètres GET
 * team_id
 * user_id

Défini/Retire le statut "is_captain" d'un membre de l'équipe