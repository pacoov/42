# ft_strrchr

**Prototype** : `char *ft_strrchr(const char *s, int c)`

**Notion** : voir le [cours de ce dossier](cours.md).

## En une phrase

Renvoie un pointeur vers la **dernière** occurrence de `c` dans `s`, ou `NULL`.

## L'idée

On part de la fin de la chaîne (sur le `\0`) et on recule jusqu'à trouver `c`.

**Fonctions utilisées** : `ft_strlen`

## Le code

```c
#include "libft.h"

char	*ft_strrchr(const char *s, int c)
{
	int	i;

	i = ft_strlen(s);
	while (i >= 0 && s[i] != (char)c)
		i--;
	if (i >= 0)
		return ((char *)&s[i]);
	return (NULL);
}
```

## Ligne par ligne

Chaque ligne de code (hors accolades) est expliquée dans l'ordre.

**`#include "libft.h"`**

Inclut `libft.h` : les types (`size_t`, `t_list`...) et les prototypes des autres fonctions de la libft.

**1.** `char *ft_strrchr(const char *s, int c)`

Signature, même forme que `ft_strchr`.

**2.** `int i;`

Indice de parcours. Il reste un `int` (signé) : voir la boucle.

**3.** `i = ft_strlen(s);`

`i` démarre sur le `'\0'` final (indice = longueur). Cela permet de retrouver aussi `c == '\0'`.

**4.** `while (i >= 0 && s[i] != (char)c)`

Recule tant qu'on n'est pas sorti du début (`i >= 0`) et que le caractère n'est pas `c`. Si `i` était un `size_t` (non signé), `i >= 0` serait toujours vrai : boucle infinie. D'où le `int`.

**5.** `i--;`

Un caractère en arrière.

**6.** `if (i >= 0)`

Si `i` est encore dans la chaîne, on s'est arrêté parce qu'on a trouvé `c`.

**7.** `return ((char *)&s[i]);`

Adresse du caractère trouvé, cast pour retirer le `const`.

**8.** `return (NULL);`

`i` est tombé à -1 : `c` n'existe pas dans la chaîne.

## Cas limites à retenir

- Avec plusieurs occurrences, on obtient la dernière (la première rencontrée en reculant).
- Chercher `'\0'` renvoie le terminateur.

## Exemple d'exécution

`ft_strrchr("abcb", 'b')` : `i` démarre à 4 (le `\0`), puis 3 : `s[3]` = `'b'` -> on renvoie `&s[3]` (la **dernière** `b`).
