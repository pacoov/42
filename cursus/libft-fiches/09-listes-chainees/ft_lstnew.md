# ft_lstnew

**Prototype** : `t_list *ft_lstnew(void *content)`

**Notion** : voir le [cours de ce dossier](cours.md).

## En une phrase

Crée un nouveau maillon contenant `content` et ne pointant vers rien.

## L'idée

On alloue un `t_list`, on range `content`, et on met `next` à `NULL`.

## Le code

```c
#include "libft.h"

t_list	*ft_lstnew(void *content)
{
	t_list	*res;

	res = malloc(sizeof(t_list));
	if (!res)
		return (NULL);
	res->content = content;
	res->next = NULL;
	return (res);
}
```

## Ligne par ligne

Chaque ligne de code (hors accolades) est expliquée dans l'ordre.

**`#include "libft.h"`**

Inclut `libft.h` : les types (`size_t`, `t_list`...) et les prototypes des autres fonctions de la libft.

**1.** `t_list *ft_lstnew(void *content)`

Signature. Renvoie l'adresse du nouveau maillon. `content` est l'adresse de la donnée à ranger (type quelconque).

**2.** `t_list *res;`

Adresse du maillon créé.

**3.** `res = malloc(sizeof(t_list));`

Alloue la place d'**un** maillon : `sizeof(t_list)` octets.

**4.** `if (!res)`

Allocation échouée ?

**5.** `return (NULL);`

On renvoie `NULL`.

**6.** `res->content = content;`

Range l'adresse de la donnée dans le maillon. `->` accède à un champ via un pointeur. On ne copie pas la donnée, seulement son adresse.

**7.** `res->next = NULL;`

Pas de maillon suivant : sans cette ligne, `next` contiendrait n'importe quoi.

**8.** `return (res);`

Renvoie le nouveau maillon.

## Cas limites à retenir

- L'appelant doit libérer le maillon (via `ft_lstdelone` ou `ft_lstclear`).
- `content` peut être `NULL` : c'est permis.
