# ft_lstlast

**Prototype** : `t_list *ft_lstlast(t_list *lst)`

**Notion** : voir le [cours de ce dossier](cours.md).

## En une phrase

Renvoie le **dernier** maillon (ou `NULL` si la liste est vide).

## L'idée

On avance tant qu'il existe un suivant. Le maillon où on s'arrête est le dernier.

## Le code

```c
#include "libft.h"

t_list	*ft_lstlast(t_list *lst)
{
	if (!lst)
		return (NULL);
	while (lst->next)
		lst = lst->next;
	return (lst);
}
```

## Ligne par ligne

Chaque ligne de code (hors accolades) est expliquée dans l'ordre.

**`#include "libft.h"`**

Inclut `libft.h` : les types (`size_t`, `t_list`...) et les prototypes des autres fonctions de la libft.

**1.** `t_list *ft_lstlast(t_list *lst)`

Signature. Renvoie un pointeur vers un maillon existant (pas de copie).

**2.** `if (!lst)`

Liste vide ?

**3.** `return (NULL);`

Pas de dernier maillon. Ce test protège aussi la ligne suivante : `lst->next` sur `NULL` ferait planter.

**4.** `while (lst->next)`

Tant que le maillon courant **a un suivant**. On teste `lst->next` (et pas `lst`) pour s'arrêter **sur** le dernier.

**5.** `lst = lst->next;`

Passe au suivant.

**6.** `return (lst);`

Le dernier maillon (celui dont `next` vaut `NULL`).

## Cas limites à retenir

- Un seul maillon : la boucle ne tourne pas, on le renvoie.
- Avec `while (lst)` on finirait sur `NULL`.
