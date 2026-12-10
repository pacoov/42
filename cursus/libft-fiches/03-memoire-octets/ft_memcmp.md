# ft_memcmp

**Prototype** : `int ft_memcmp(const void *s1, const void *s2, size_t n)`

**Notion** : voir le [cours de ce dossier](cours.md).

## En une phrase

Compare les `n` premiers octets de deux zones mémoire.

## L'idée

Comme `strncmp`, mais octet par octet, sans jamais s'arrêter sur un `\0`.

## Le code

```c
#include "libft.h"

int	ft_memcmp(const void *s1, const void *s2, size_t n)
{
	size_t	i;

	i = 0;
	while (i < n)
	{
		if (((unsigned char *)s1)[i] != ((unsigned char *)s2)[i])
			return (((unsigned char *)s1)[i] - ((unsigned char *)s2)[i]);
		i++;
	}
	return (0);
}
```

## Ligne par ligne

Chaque ligne de code (hors accolades) est expliquée dans l'ordre.

**`#include "libft.h"`**

Inclut `libft.h` : les types (`size_t`, `t_list`...) et les prototypes des autres fonctions de la libft.

**1.** `int ft_memcmp(const void *s1, const void *s2, size_t n)`

Signature. Renvoie un `int` : 0 si égales, négatif ou positif sinon.

**2.** `size_t i;`

Indice de l'octet courant.

**3.** `i = 0;`

Premier octet.

**4.** `while (i < n)`

Compare au plus `n` octets.

**5.** `if (((unsigned char *)s1)[i] != ((unsigned char *)s2)[i])`

Octets différents ? On lit chaque zone comme des `unsigned char` (0 à 255).

**6.** `return (((unsigned char *)s1)[i] - ((unsigned char *)s2)[i]);`

Renvoie la différence des deux octets. La soustraction se fait en `int` (promotion automatique), donc sans dépassement.

**7.** `i++;`

Octet suivant.

**8.** `return (0);`

Tous les octets comparés sont égaux.

## Cas limites à retenir

- `n = 0` : renvoie 0.
- Contrairement à `strncmp`, un octet nul n'arrête pas la comparaison.
