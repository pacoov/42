# ft_strlen

**Prototype** : `size_t ft_strlen(const char *s)`

**Notion** : voir le [cours de ce dossier](cours.md).

## En une phrase

Renvoie le nombre de caractères d'une chaîne, sans compter le `\0` final.

## L'idée

On avance dans la chaîne en comptant, jusqu'à rencontrer le `'\0'` qui marque la fin.

## Le code

```c
#include "libft.h"

size_t	ft_strlen(const char *str)
{
	size_t	i;

	i = 0;
	while (str[i])
		i++;
	return (i);
}
```

## Ligne par ligne

Chaque ligne de code (hors accolades) est expliquée dans l'ordre.

**`#include "libft.h"`**

Inclut `libft.h` : les types (`size_t`, `t_list`...) et les prototypes des autres fonctions de la libft.

**1.** `size_t ft_strlen(const char *str)`

Signature. `size_t` est le type standard pour une taille ou une longueur (entier non signé). `const char *` : la fonction lit la chaîne mais ne la modifiera pas.

**2.** `size_t i;`

Déclare le compteur `i`, de type `size_t` comme la valeur de retour.

**3.** `i = 0;`

On part de 0 : `str[0]` est le premier caractère.

**4.** `while (str[i])`

Continue tant que `str[i]` n'est pas `'\0'`. Le caractère `'\0'` vaut 0, donc faux ; tout autre caractère est vrai.

**5.** `i++;`

Passe au caractère suivant et compte celui-ci.

**6.** `return (i);`

À la sortie, `i` est l'indice du `'\0'` : c'est exactement le nombre de caractères avant lui.

## Cas limites à retenir

- Chaîne vide `""` : `str[0]` est déjà `'\0'`, la boucle ne tourne pas, on renvoie 0.
- Passer `NULL` fait planter (lecture à l'adresse 0) : comme la vraie `strlen`.

## Exemple d'exécution

Pour `"abc"` (en mémoire : `a` `b` `c` `\0`) :
```
i=0 : str[0]='a' vrai -> i=1
i=1 : str[1]='b' vrai -> i=2
i=2 : str[2]='c' vrai -> i=3
i=3 : str[3]='\0' faux -> on sort, return 3
```
