# ft_strchr

**Prototype** : `char *ft_strchr(const char *s, int c)`

**Notion** : voir le [cours de ce dossier](cours.md).

## En une phrase

Renvoie un pointeur vers la première occurrence de `c` dans `s`, ou `NULL`.

## L'idée

On avance jusqu'à trouver `c` ou la fin de la chaîne. Ensuite on vérifie sur quoi on s'est arrêté.

## Le code

```c
#include "libft.h"

char	*ft_strchr(const char *s, int c)
{
	int	i;

	i = 0;
	while (s[i] && s[i] != (char)c)
		i++;
	if (s[i] == (char)c)
		return ((char *)&s[i]);
	return (NULL);
}
```

## Ligne par ligne

Chaque ligne de code (hors accolades) est expliquée dans l'ordre.

**`#include "libft.h"`**

Inclut `libft.h` : les types (`size_t`, `t_list`...) et les prototypes des autres fonctions de la libft.

**1.** `char *ft_strchr(const char *s, int c)`

Signature. Renvoie un `char *` (adresse **dans** la chaîne `s`, pas une copie). `c` est un `int` pour coller au prototype officiel.

**2.** `int i;`

Indice de parcours.

**3.** `i = 0;`

On commence au premier caractère.

**4.** `while (s[i] && s[i] != (char)c)`

Continue tant que : (1) on n'est pas à la fin (`s[i]` non nul) **et** (2) le caractère courant n'est pas celui cherché. `(char)c` convertit l'`int` en `char` avant la comparaison, comme l'impose le standard.

**5.** `i++;`

Caractère suivant.

**6.** `if (s[i] == (char)c)`

Après la boucle, on s'est arrêté pour l'une de ces deux raisons. Si `s[i]` vaut `c`, on a trouvé. Ce test marche aussi quand `c` vaut `'\0'` : la boucle s'arrête sur le terminateur, qui est égal à `c`.

**7.** `return ((char *)&s[i]);`

`&s[i]` est l'adresse du caractère trouvé. Le cast `(char *)` retire le `const` de `s`, car la fonction renvoie un `char *` non constant (c'est la signature officielle).

**8.** `return (NULL);`

On a atteint la fin sans trouver : `NULL`.

## Cas limites à retenir

- Chercher `'\0'` renvoie un pointeur vers la fin de la chaîne, pas `NULL`.
- Ne pas faire `free` sur le résultat : ce n'est pas une nouvelle allocation.

## Exemple d'exécution

`ft_strchr("hello", 'l')` :
```
i=0 'h' != 'l' -> i=1
i=1 'e' != 'l' -> i=2
i=2 'l' == 'l' -> la boucle s'arrête, on renvoie &s[2] (pointe sur "llo")
```
