# ft_lstiter

**Prototype** : `void ft_lstiter(t_list *lst, void (*f)(void *))`

**Notion** : voir le [cours de ce dossier](cours.md).

## En une phrase

Applique `f` au contenu de chaque maillon, de la tête à la fin.

## L'idée

Le parcours classique d'une liste, avec `f(lst->content)` comme traitement.

## Le code

```c
#include "libft.h"

void	ft_lstiter(t_list *lst, void (*f)(void *))
{
	if (!lst)
		return ;
	while (lst)
	{
		f(lst->content);
		lst = lst->next;
	}
}
```

## Ligne par ligne

Chaque ligne de code (hors accolades) est expliquée dans l'ordre.

**`#include "libft.h"`**

Inclut `libft.h` : les types (`size_t`, `t_list`...) et les prototypes des autres fonctions de la libft.

**1.** `void ft_lstiter(t_list *lst, void (*f)(void *))`

Signature. `f` reçoit le **contenu** d'un maillon (pas le maillon).

**2.** `if (!lst)`

Liste vide ?

**3.** `return ;`

Rien à faire (ce test est redondant : le `while` suivant gère déjà ce cas).

**4.** `while (lst)`

Tant qu'il y a un maillon.

**5.** `f(lst->content);`

Appelle la fonction `f` sur le contenu du maillon courant.

**6.** `lst = lst->next;`

Maillon suivant.

## Cas limites à retenir

- La liste n'est pas modifiée et rien n'est alloué.
- `f == NULL` plante.
