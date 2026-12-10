# ft_memchr

**Prototype** : `void *ft_memchr(const void *s, int c, size_t n)`

**Notion** : voir le [cours de ce dossier](cours.md).

## En une phrase

Cherche l'octet `c` dans les `n` premiers octets de `s`. Renvoie un pointeur dessus, ou `NULL`.

## L'idée

Comme `strchr`, mais sur des octets bruts : on ne s'arrête pas au `\0`, uniquement après `n` octets.

## Le code

```c
#include "libft.h"

void	*ft_memchr(const void *s, int c, size_t n)
{
	size_t	i;

	i = 0;
	while (i < n)
	{
		if (((unsigned char *)s)[i] == (unsigned char)c)
			return ((void *)&((unsigned char *)s)[i]);
		i++;
	}
	return (NULL);
}
```

## Ligne par ligne

Chaque ligne de code (hors accolades) est expliquée dans l'ordre.

**`#include "libft.h"`**

Inclut `libft.h` : les types (`size_t`, `t_list`...) et les prototypes des autres fonctions de la libft.

**1.** `void *ft_memchr(const void *s, int c, size_t n)`

Signature. `s` est une zone d'octets (`const void *`), `n` sa taille à explorer.

**2.** `size_t i;`

Indice de l'octet courant.

**3.** `i = 0;`

Premier octet.

**4.** `while (i < n)`

Explore exactement `n` octets.

**5.** `if (((unsigned char *)s)[i] == (unsigned char)c)`

Compare l'octet `i` (lu comme `unsigned char`, valeur 0-255) à `c` converti lui aussi en `unsigned char`. Les deux casts évitent les surprises de signe pour les octets ≥ 128.

**6.** `return ((void *)&((unsigned char *)s)[i]);`

Se lit de l'intérieur : `(unsigned char *)s` rend `s` indexable, `[i]` est l'octet, `&` donne son adresse, `(void *)` la convertit au type de retour (et retire le `const`).

**7.** `i++;`

Octet suivant.

**8.** `return (NULL);`

Aucun octet ne correspond dans les `n` premiers.

## Cas limites à retenir

- Un `\0` au milieu de la zone ne l'arrête pas : `ft_memchr("ab\0cd", 'd', 5)` trouve le `d`.
- `n = 0` : renvoie `NULL`.
