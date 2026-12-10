# ft_lstdelone

**Prototype** : `void ft_lstdelone(t_list *lst, void (*del)(void *))`

**Notion** : voir le [cours de ce dossier](cours.md).

## En une phrase

Supprime **un seul** maillon : son contenu (avec `del`) puis le maillon lui-même.

## L'idée

Un maillon a deux blocs de mémoire : le maillon et son contenu. `del` est la fonction que fournit l'appelant pour libérer le contenu.

## Le code

```c
#include "libft.h"

void	ft_lstdelone(t_list *lst, void (*del)(void *))
{
	if (!lst)
		return ;
	del(lst->content);
	free(lst);
}
```

## Ligne par ligne

Chaque ligne de code (hors accolades) est expliquée dans l'ordre.

**`#include "libft.h"`**

Inclut `libft.h` : les types (`size_t`, `t_list`...) et les prototypes des autres fonctions de la libft.

**1.** `void ft_lstdelone(t_list *lst, void (*del)(void *))`

Signature. `void (*del)(void *)` : pointeur vers une fonction qui prend une adresse et ne renvoie rien (typiquement `free`).

**2.** `if (!lst)`

Maillon `NULL` ?

**3.** `return ;`

Rien à supprimer.

**4.** `del(lst->content);`

Appelle la fonction `del` sur le **contenu** (par exemple `free` sur une chaîne allouée).

**5.** `free(lst);`

Libère le maillon lui-même. **Après**, ne plus lire `lst->quoi_que_ce_soit`.

## Cas limites à retenir

- Ne relie pas les maillons voisins : elle ne s'occupe que d'un maillon.
- `del` doit correspondre à la façon dont le contenu a été créé : `free` seulement si le contenu a été alloué.
- `del == NULL` plante.
