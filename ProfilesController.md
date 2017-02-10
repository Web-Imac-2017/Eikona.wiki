Le ProfilesController gère toutes les interactions avec les profils des utilisateurs.  
Les méthodes supportées par ce contrôleur sont les suivantes:
* **create**
* **display**
* **name**
* **description**
* **picture**
* **views**
* **isPrivate**
* **posts**
* **update**
* **addView**
* **delete**

## ::Create
Insère un nouveau profil dans la BDD pour l'utilisateur actuel.

### Route
```
do/profiles/create/
```

### Headers
Plusieurs variables **POST** sont requises pour cette méthode.
* **profileName** *String* Nom du profil
* **profileDesc** *String* Description du profil
* **profilePrivate** *Boolean* Si le profile est privé (1) ou publique(0)

Il est aussi possible de fournir une variable **FILE**
* **profilePic** *FILE* Photo du profil

## ::display($profileID)
Affiche le profil spécifié.

### Route
```
do/profiles/display/<profileID>/
```

## ::name($profileID)
Retourne le nom du profil spécifié.

### Route
```
do/profiles/description/<profileID>/
```

## ::description($profileID)
Retourne la description du profil spécifié.

### Route
```
do/profiles/description/<profileID>/
```

## ::picture($profileID)
Retourne le lien vers la photo du profil spécifié.

### Route
```
do/profiles/picture/<profileID>/
```

## ::views($profileID)
Retourne le nombre de vues du profil spécifié.

### Route
```
do/profiles/views/<profileID>/
```

## ::isPrivate($profileID)
Retourne 1 si le profile spécifié est privé, 0 sinon.

### Route
```
do/profiles/isPrivate/<profileID>/
```

## ::posts($profileID, $limit = ∞)
Retourne les X derniers posts de l'utilisateur, tel que spécifié par le paramètre *limit*. Si *limit* n'est pas définie, tous les posts sont retournés.

### Route
```
do/profiles/views/<profileID>/[<limit>/]
```

## ::update($field, $profileID)
Met à jour le champs du profile spécifié.
Les champs supportés sont :
* **name**
* **description**
* **picture**
* **privacy**

### Route
```
do/profiles/update/<field>/<profileID>/
```

### headers
Une seule variable **POST** demandée pour cette fonction : **newValue**.
Si l'on souhaite mettre à jour la photo du profil, il faut alors utiliser la variable **FILE**.

## ::addViews($profileID, $nbr = 1)
Incrémente le nombre de vues du profil de 1, ou plus si la variable *nbr* est spécifiée.
Les valeurs négatives ne sont pas acceptées.

### Route
```
do/profiles/addView/<profileID>/[<nbr>/]
```

## ::delete($profileID)
Supprime le profil spécifié

### Route
```
do/profiles/delete/<profileID>/
```