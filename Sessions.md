Dans un but de sécuriser les données stockées dans les variables de sessions PHP, l'ensemble des interactions entre les contrôleurs et les variables de session se fait désormais au travers d'une interface.  

La classe **Session** vient encapsuler les interactions classiques avec les sessions afin de sécuriser ces dernières. Elle apporte les avantages suivants :
* Les données stockées sont cryptés
* Les sessions sont spécifique à un utilisateur (IP + User agent)

# Insérer une variable dans la session
```
Session::write("userName", "Utilisateur42");
```
Cette action va a voir pour effet d'insérer la variable `userName` contenant `Utilisateur42` dans la session. Ces deux informations sont cryptés avant l'insertion.

# Lire une variable de la session
```
Session::read("userName");
```
Cette action va regarder si une variable "userName" existe dans la session, et en retourne la valeur décrypté le cas échéant.

# Notes sur l'utilisation des sessions
* Il est possible d'insérer des tableaux (*array*) dans la session. Il est cependant nécessaire de serializer ces derniers au moyen de la fonction `json_encode`.  
* Les variables "USER_INFOS", "OBSOLETE", et "EXPIRES" sont réservées par la classe **Sessions**. Les fonctions `write` et `read` ne traiterons pas de requêtes en lien avec ces variables.
* L'ouverture de la session est prise en charge par `do.php`. La session est donc directement utilisable dans les contrôleurs sans actions particulières.

# Méthodes
Toutes les méthodes de la classe **Session** sont publiques et statiques. Il n'est pas nécessaire d'instancier la classe pour pouvoir utiliser ces fonctions.

## Open()
**Open** se charge de démarrer la session. La validité de cette dernière sera traité à ce moment.
Cette fonction ne prend pas d'argument, et ne retourne rien.

## initSession()
Cette fonction insère l'adresse IP de l'utilisateur ainsi que son userAgent afin d'assurer une identification.

## renewKey()
Cette fonction permet de générer un nouvel ID pour la session.
Cette fonction ne retourne rien.

## sessionIsValid()
Cette fonction retourne `true` si la session en cours n'est pas obsolète.

## keyIsValid()
Cette fonction retourne `true` si la session en cours est bien celle de l'utilisateur.

## encrypt($string[, $silent[, $key]])
**Encrypt** permet de crypter une chaine de caractère au moyen de l'algorithme `aes-256-ctr`.
La chaine encodée est retournée par la fonction.
En cas d'erreur, une Exception est retournée. Le paramètre `$silent` permet de ne pas lancer d'Exception mais juste de retourner false en cas d'échec.  

La variable $key permet de spécifier la clé à utiliser pour l'encryption. Il s'agit de l'identifiant de la session par défaut.

## decrypt($string[, $silent[, $key]])
**Decrypt** permet de décoder une chaine de caractère précédemment encodée avec la fonction **Encrypt**.
La chaine décodée est retournée par la fonction.
En cas d'erreur, une Exception est retournée. Le paramètre `$silent` permet de ne pas lancer d'Exception mais juste de retourner false en cas d'échec.  

La variable $key permet de spécifier la clé à utiliser pour le décryptage. Il s'agit de l'identifiant de la session par défaut.

## read($vName)
**read** va chercher la valeur demandée dans la session et retourne sa valeur décryptée. La fonctionne ne retourne rien si la valeur n'a pas été trouvée.

## write($vName, $value)
**Write** permet d'insérer ou de remplacer une valeur dans la session.
La valeur est automatiquement encodée avant d'être insérée.
La fonction ne retourne rien.

## remove($vName)
Cette fonction supprime la variable nommée de la session. Elle retourne false en cas d'échec. 




