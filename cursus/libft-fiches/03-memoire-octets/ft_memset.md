# ft_memset

**Prototype** : `void *ft_memset(void *s, int c, size_t n)`

**Notion** : voir le [cours de ce dossier](cours.md).

## En une phrase

Remplit les `n` premiers octets de la zone mémoire `s` avec la valeur `c`. Renvoie `s`.

## L'idée

Une simple boucle qui écrit `c` dans chaque octet, un par un.

## Le code

```c
#include "libft.h"

void	*ft_memset(void *s, int c, size_t n)
{
	size_t	i;

	i = 0;
	while (i < n)
	{
		((char *)s)[i] = c;
		i++;
	}
	return (s);
}
```

## Ligne par ligne

Chaque ligne de code (hors accolades) est expliquée dans l'ordre.

**`#include "libft.h"`**

Inclut `libft.h` : les types (`size_t`, `t_list`...) et les prototypes des autres fonctions de la libft.

**1.** `void *ft_memset(void *s, int c, size_t n)`

Signature. `void *` : adresse de n'importe quelle zone. `c` est un `int` mais seul son octet de poids faible est écrit. `n` est un nombre d'**octets**.

**2.** `size_t i;`

Indice de l'octet courant.

**3.** `i = 0;`

On commence au premier octet.

**4.** `while (i < n)`

Répète `n` fois (indices 0 à n-1).

**5.** `((char *)s)[i] = c;`

On ne peut pas écrire `s[i]` avec un `void *` : on le caste en `char *` pour pouvoir l'indexer. Puis on écrit `c` (converti en `char`) dans l'octet `i`.

**6.** `i++;`

Octet suivant.

**7.** `return (s);`

Comme la vraie `memset`, renvoie le début de la zone (permet d'enchaîner des appels).

## Cas limites à retenir

- `n = 0` : ne fait rien.
- Écrit **octet par octet** : `ft_memset(tab, 1, 4 * sizeof(int))` met chaque octet à 1, donc chaque `int` à 0x01010101 et pas à 1. On s'en sert surtout pour mettre à 0.
