# isAuthorized

La classe isAuthorized permet de stocker toutes les méthodes de vérifications de permission et de statut.

## Les Méthodes Globales
### ::isUser([$userID])
- **Sans paramètre** : Retourne *true* si l'on est connecté, *false* sinon.
- **Avec paramètre** : Retourne *true* si l'ID passé en paramètre est bien un utilisateur enregistré, *false* sinon.

### ::isModerator([$userID]) & ::isModerator([$userID])
- **Sans paramètre** : Retourne *true* si l'utilisateur courant est un modérateur/administrateur, *false* sinon.
- **Avec paramètre** : Retourne *true* si l'ID passé en paramètre est bien un modérateur/administrateur, *false* sinon.

### ::isProfile([$profileID])
- **Sans paramètre** : Retourne *true* si il y a un utilisateur courant et que ce dernier est valide, *false* sinon.
- **Avec paramètre** : Retourne *true* si l'ID passé en paramètre est bien un profil, *false* sinon.


## Les Méthodes pour les profils
### ::ownProfile($profileID)
Retourne *true* si le profil passé en paramètre appartient à l'utilisateur courant, *false* sinon.

### ::editProfile($profileID)
Retourne *true* si l'utilisateur courant peut éditer le profile donné, *false* sinon.

### ::seeFullProfile($profileID)
Retourne *true* si le profile courant peut voir le profile donné, *false* sinon.
> CONDITIONS À DÉFINIR


## Les méthodes pour les posts
### ::editPost($profileID)
Retourne *true* si le profile courant peut éditer le post donné, *false* sinon.

### ::isPrivateProfile
Retourne *true* sir le profile donné est privé, *false* sinon
