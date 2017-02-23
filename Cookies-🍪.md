# Cookies

PHP permet de spécifier plusieurs paramètres lors de l'initialisation des cookies, les rendant un tantinet plus sécurisés.
La classe statique **Cookie** se charge de spécifier ces paramètres a votre place.

## Utilisation
### Création d'un cookie
```
Cookie::set("NomDuCookie", "ContenuDuCookie", SecondesAvantExpiration);
```
**Note:** La fonction se charge elle-même d'appeler la fonction *time()* pour l'expiration. Pour une expiration dans 20 secondes, il suffit de mettre 20.

### Lecture d'un cookie
```
Cookie::read("NomDuCookie");
```
La valeur contenu dans le cookie est alors retournée. Si le cookie n'existe pas, la fonction retourne false.  
**Note:** A l'heure actuelle, les cookies ne sont pas cryptés et peuvent être lus via la variable super-globale *$_COOKIE*. Cette fonction est présente pour préparer le terrain si les cookies venaient à être cryptés.

### Suppression d'un cookie
```
Cookie::delete("NomDuCookie"$);
```
Le cookie est alors supprimé, ainsi que son entrée dans la super-globale *$_COOKIE*.