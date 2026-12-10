# ft_calloc

**Prototype** : `void *ft_calloc(size_t count, size_t size)`

**Notion** : voir le [cours de ce dossier](cours.md).

## En une phrase

Alloue `count × size` octets, tous initialisés à 0.

## L'idée

On vérifie que la multiplication ne dépasse pas, on alloue avec `malloc`, puis on met tout à zéro.

**Fonctions utilisées** : `ft_bzero`

## Le code

```c
#include "libft.h"

void	*ft_calloc(size_t count, size_t size)
{
	void	*res;

	if (count == 0 || size == 0)
		return (malloc(0));
	if (count > (size_t) - 1 / size)
		return (NULL);
	res = (void *)malloc(count * size);
	if (!res)
		return (NULL);
	ft_bzero(res, count * size);
	return (res);
}
```

## Ligne par ligne

Chaque ligne de code (hors accolades) est expliquée dans l'ordre.

**`#include "libft.h"`**

Inclut `libft.h` : les types (`size_t`, `t_list`...) et les prototypes des autres fonctions de la libft.

**1.** `void *ft_calloc(size_t count, size_t size)`

Signature. `count` éléments de `size` octets chacun. Renvoie `void *` : l'adresse de la zone, utilisable pour n'importe quel type.

**2.** `void *res;`

Contiendra l'adresse renvoyée par `malloc`.

**3.** `if (count == 0 || size == 0)`

Demande de 0 octet ? (Ce test est aussi placé avant la division suivante, pour éviter une division par zéro.)

**4.** `return (malloc(0));`

Comportement permis : `malloc(0)` renvoie un pointeur libérable ou `NULL`, comme le vrai `calloc`.

**5.** `if (count > (size_t) - 1 / size)`

Protège contre le dépassement de `count * size`. `(size_t) - 1` est la plus grande valeur d'un `size_t` (le cast de -1 donne le maximum). Si `count` est plus grand que `maximum / size`, le produit dépasserait.

**6.** `return (NULL);`

Trop grand : on refuse, comme le ferait un `calloc` qui échoue.

**7.** `res = (void *)malloc(count * size);`

Alloue `count * size` octets (le cast `(void *)` est facultatif en C).

**8.** `if (!res)`

`malloc` a échoué ?

**9.** `return (NULL);`

On propage l'échec.

**10.** `ft_bzero(res, count * size);`

Met à 0 tous les octets alloués : c'est la différence entre `calloc` et `malloc`.

**11.** `return (res);`

Renvoie la zone allouée et initialisée. L'appelant devra la `free`.

## Cas limites à retenir

- Sans protection, `count * size` « boucle » et donne un petit nombre : on alloue trop peu et on écrit hors du buffer.
- Dépend de `ft_bzero` (et donc de `ft_memset`).
