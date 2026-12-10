# ft_strnstr

**Prototype** : `char *ft_strnstr(const char *s1, const char *s2, size_t n)`

**Notion** : voir le [cours de ce dossier](cours.md).

## En une phrase

Cherche la chaîne `s2` dans `s1`, sur au plus `n` caractères de `s1`. Renvoie un pointeur sur le début de la première occurrence, ou `NULL`.

## L'idée

Deux boucles imbriquées : `i` choisit une position de départ dans `s1`, `j` compare `s2` caractère par caractère à partir de là.

## Le code

```c
#include "libft.h"

char	*ft_strnstr(const char *s1, const char *s2, size_t n)
{
	size_t	i;
	size_t	j;

	if (s2[0] == '\0')
		return ((char *)s1);
	i = 0;
	while (i < n && s1[i])
	{
		j = 0;
		while (i + j < n && s1[i + j] && s1[i + j] == s2[j])
			j++;
		if (s2[j] == '\0')
			return ((char *)&s1[i]);
		i++;
	}
	return (NULL);
}
```

## Ligne par ligne

Chaque ligne de code (hors accolades) est expliquée dans l'ordre.

**`#include "libft.h"`**

Inclut `libft.h` : les types (`size_t`, `t_list`...) et les prototypes des autres fonctions de la libft.

**1.** `char *ft_strnstr(const char *s1, const char *s2, size_t n)`

Signature : `s1` est la botte de foin, `s2` l'aiguille. Renvoie un `char *` dans `s1`.

**2.** `size_t i;`

Position de départ dans `s1`.

**3.** `size_t j;`

Position dans `s2` pendant la comparaison.

**4.** `if (s2[0] == '\0')`

Aiguille vide ?

**5.** `return ((char *)s1);`

Par convention, une aiguille vide est trouvée au début : on renvoie `s1` (cast pour retirer le `const`).

**6.** `i = 0;`

On essaie d'abord à partir de la position 0.

**7.** `while (i < n && s1[i])`

Essaie chaque position de départ tant qu'on reste dans les `n` caractères autorisés et dans `s1`.

**8.** `j = 0;`

Pour chaque position de départ, on recommence la comparaison au début de `s2`.

**9.** `while (i + j < n && s1[i + j] && s1[i + j] == s2[j])`

Avance tant que : la position réelle `i + j` reste sous la limite `n`, `s1` n'est pas finie, et les deux caractères sont égaux. C'est la limite sur `i + j` (et pas seulement sur `i`) qui empêche de trouver une occurrence qui dépasserait `n`.

**10.** `j++;`

Un caractère de plus qui correspond.

**11.** `if (s2[j] == '\0')`

Si on a avancé jusqu'à la fin de `s2`, tous ses caractères ont correspondu : trouvé. (Si la boucle s'est arrêtée pour une autre raison, `s2[j]` n'est pas `'\0'`.)

**12.** `return ((char *)&s1[i]);`

Adresse où commence l'occurrence dans `s1`.

**13.** `i++;`

Pas trouvé à cette position : on décale le départ d'un caractère.

**14.** `return (NULL);`

Toutes les positions essayées sans succès : `NULL`.

## Cas limites à retenir

- `n` plus petit que la longueur de l'aiguille : jamais trouvée.
- Complexité : O(n × longueur de `s2`) dans le pire cas, suffisant pour la libft.

## Exemple d'exécution

`ft_strnstr("hello world", "wor", 11)` : pour `i` de 0 à 5 la comparaison échoue dès le premier caractère ; en `i = 6`, `j` monte à 3, `s2[3]` est `'\0'` -> renvoie `&s1[6]` (pointe sur `"world"`).
