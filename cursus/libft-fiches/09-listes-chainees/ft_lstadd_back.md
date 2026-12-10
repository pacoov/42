# ft_lstadd_back

**Prototype** : `void ft_lstadd_back(t_list **lst, t_list *new)`

**Notion** : voir le [cours de ce dossier](cours.md).

## En une phrase

Ajoute le maillon `new` à la **fin** de la liste.

## L'idée

Liste vide : `new` devient la tête. Sinon, on l'accroche au dernier maillon.

**Fonctions utilisées** : `ft_lstlast`

## Le code

```c
#include "libft.h"

void	ft_lstadd_back(t_list **lst, t_list *new)
{
	t_list	*current;

	if (!lst || !new)
		return ;
	if (!*lst)
	{
		*lst = new;
		return ;
	}
	current = ft_lstlast(*lst);
	current->next = new;
}
```

## Ligne par ligne

Chaque ligne de code (hors accolades) est expliquée dans l'ordre.

**`#include "libft.h"`**

Inclut `libft.h` : les types (`size_t`, `t_list`...) et les prototypes des autres fonctions de la libft.

**1.** `void ft_lstadd_back(t_list **lst, t_list *new)`

Signature. `lst` est l'adresse de la tête (double pointeur) : nécessaire si la liste est vide.

**2.** `t_list *current;`

Contiendra le dernier maillon.

**3.** `if (!lst || !new)`

Adresse nulle ou maillon nul ?

**4.** `return ;`

Rien à faire.

**5.** `if (!*lst)`

`*lst` est la tête : si elle est `NULL`, la liste est vide.

**6.** `*lst = new;`

`new` devient la tête de la liste (on modifie la variable de l'appelant).

**7.** `return ;`

Terminé : on quitte la fonction ici.

**8.** `current = ft_lstlast(*lst);`

Liste non vide : on trouve le dernier maillon.

**9.** `current->next = new;`

On accroche `new` à la suite du dernier maillon. La tête ne change pas.

## Cas limites à retenir

- Deux cas : liste vide (on modifie `*lst`) et liste non vide (on modifie `next` du dernier).
- `new->next` doit déjà être `NULL` (c'est le cas pour un maillon créé avec `ft_lstnew`).

## Exemple d'exécution

`*lst -> [A] -> [B]`, `new = [C]` : `current = [B]`, `[B].next = [C]` -> `[A] -> [B] -> [C]`.
