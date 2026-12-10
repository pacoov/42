# ft_memcpy

**Prototype** : `void *ft_memcpy(void *dst, const void *src, size_t n)`

**Notion** : voir le [cours de ce dossier](cours.md).

## En une phrase

Copie `n` octets de `src` vers `dst`. Renvoie `dst`.

## L'idée

Boucle de copie de gauche à droite, octet par octet. Ne gère pas les zones qui se chevauchent.

## Le code

```c
#include "libft.h"

void	*ft_memcpy(void *dst, const void *src, size_t n)
{
	size_t	i;

	i = 0;
	while (i < n)
	{
		((char *)dst)[i] = ((char *)src)[i];
		i++;
	}
	return (dst);
}
```

## Ligne par ligne

Chaque ligne de code (hors accolades) est expliquée dans l'ordre.

**`#include "libft.h"`**

Inclut `libft.h` : les types (`size_t`, `t_list`...) et les prototypes des autres fonctions de la libft.

**1.** `void *ft_memcpy(void *dst, const void *src, size_t n)`

Signature. `dst` est la destination (modifiée), `src` la source (`const` : lue seulement).

**2.** `size_t i;`

Indice de l'octet courant.

**3.** `i = 0;`

Début des deux zones.

**4.** `while (i < n)`

Répète `n` fois.

**5.** `((char *)dst)[i] = ((char *)src)[i];`

On caste les deux `void *` en `char *` pour pouvoir les indexer, puis on copie l'octet `i` de `src` dans `dst`.

**6.** `i++;`

Octet suivant.

**7.** `return (dst);`

Renvoie le début de la destination, comme `memcpy`.

## Cas limites à retenir

- Si `dst` et `src` se chevauchent, le résultat est indéfini : utiliser `ft_memmove`.
- Le vrai `memcpy(NULL, NULL, n)` plante ; ici aussi dès que `n > 0`.

## Exemple d'exécution

`ft_memcpy(dst, "abc", 3)` : `dst[0]='a'`, `dst[1]='b'`, `dst[2]='c'`.
