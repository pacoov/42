# ft_strlcpy

**Prototype** : `size_t ft_strlcpy(char *dst, const char *src, size_t n)`

**Notion** : voir le [cours de ce dossier](cours.md).

## En une phrase

Copie `src` dans `dst` sans écrire plus de `n` octets, et termine par `\0`. Renvoie la longueur de `src`.

## L'idée

On copie au plus `n - 1` caractères pour garder la place du `\0`. La valeur de retour permet de détecter une troncature.

**Fonctions utilisées** : `ft_strlen`

## Le code

```c
#include "libft.h"

size_t	ft_strlcpy(char *dst, const char *src, size_t n)
{
	size_t	i;

	if (!n)
		return (ft_strlen(src));
	i = 0;
	while (src[i] && i < n - 1)
	{
		dst[i] = src[i];
		i++;
	}
	dst[i] = '\0';
	return (ft_strlen(src));
}
```

## Ligne par ligne

Chaque ligne de code (hors accolades) est expliquée dans l'ordre.

**`#include "libft.h"`**

Inclut `libft.h` : les types (`size_t`, `t_list`...) et les prototypes des autres fonctions de la libft.

**1.** `size_t ft_strlcpy(char *dst, const char *src, size_t n)`

Signature. `n` est la **taille totale** du buffer `dst` (pas le nombre de caractères à copier).

**2.** `size_t i;`

Indice de copie.

**3.** `if (!n)`

`n == 0` : il n'y a aucune place, même pas pour le `\0`.

**4.** `return (ft_strlen(src));`

On n'écrit rien, mais on renvoie quand même la longueur de `src` (utile pour détecter la troncature). Ce test doit être **avant** `n - 1` : avec `n = 0`, `n - 1` vaudrait la valeur maximale d'un `size_t`.

**5.** `i = 0;`

Début des deux chaînes.

**6.** `while (src[i] && i < n - 1)`

Copie tant que `src` n'est pas finie et qu'il reste de la place pour le `\0` (`i < n - 1`).

**7.** `dst[i] = src[i];`

Copie un caractère.

**8.** `i++;`

Caractère suivant.

**9.** `dst[i] = '\0';`

Termine toujours `dst` par `\0` à la position atteinte.

**10.** `return (ft_strlen(src));`

Longueur de `src` : si ce nombre est ≥ `n`, la copie a été tronquée.

## Cas limites à retenir

- Troncature : `ft_strlcpy(buf, "abcdef", 4)` écrit `"abc"` et renvoie 6 (6 ≥ 4).
- `dst` est toujours terminée par `\0` si `n > 0`.

## Exemple d'exécution

`ft_strlcpy(dst, "abcdef", 4)` : `i` va de 0 à 2 (car `i < 3`), copie `a` `b` `c`, pose `dst[3] = '\0'`, renvoie 6.
