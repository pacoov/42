# ft_lstclear

**Prototype** : `void ft_lstclear(t_list **lst, void (*del)(void *))`

**Notion** : voir le [cours de ce dossier](cours.md).

## En une phrase

Supprime et libère **tous** les maillons, puis met la tête à `NULL`.

## L'idée

Pour chaque maillon : on **note le suivant**, on supprime le maillon, on avance.

**Fonctions utilisées** : `ft_lstdelone`

## Le code

```c
#include "libft.h"

void	ft_lstclear(t_list **lst, void (*del)(void *))
{
	t_list	*tmp;

	if (!lst)
		return ;
	while (*lst)
	{
		tmp = (*lst)->next;
		ft_lstdelone(*lst, del);
		*lst = tmp;
	}
}
```

## Ligne par ligne

Chaque ligne de code (hors accolades) est expliquée dans l'ordre.

**`#include "libft.h"`**

Inclut `libft.h` : les types (`size_t`, `t_list`...) et les prototypes des autres fonctions de la libft.

**1.** `void ft_lstclear(t_list **lst, void (*del)(void *))`

Signature. `lst` est l'adresse de la tête : on va la mettre à `NULL`.

**2.** `t_list *tmp;`

Mémorise le maillon suivant avant de supprimer le courant.

**3.** `if (!lst)`

Adresse nulle ?

**4.** `return ;`

Rien à faire.

**5.** `while (*lst)`

Tant que la tête n'est pas `NULL` (il reste un maillon).

**6.** `tmp = (*lst)->next;`

Sauvegarde le suivant **avant** de supprimer : après `free`, on n'aurait plus le droit de lire `next`.

**7.** `ft_lstdelone(*lst, del);`

Supprime le maillon courant et son contenu.

**8.** `*lst = tmp;`

La tête devient le maillon suivant. À la fin, `*lst` vaut `NULL`.

## Cas limites à retenir

- Après l'appel, la variable de l'appelant vaut `NULL` : plus de pointeur vers de la mémoire libérée.
- Liste déjà vide : la boucle ne tourne pas.

## Exemple d'exécution

`[A] -> [B] -> NULL` : tour 1 : `tmp = B`, suppression de A, `*lst = B`. Tour 2 : `tmp = NULL`, suppression de B, `*lst = NULL`. Fin.
