# ft_lstadd_front

**Prototype** : `void ft_lstadd_front(t_list **lst, t_list *new)`

**Notion** : voir le [cours de ce dossier](cours.md).

## En une phrase

Ajoute le maillon `new` au **début** de la liste.

## L'idée

Le nouveau maillon pointe vers l'ancienne tête, puis devient la tête.

## Le code

```c
#include "libft.h"

void	ft_lstadd_front(t_list **lst, t_list *new)
{
	if (!lst || !new)
		return ;
	new->next = *lst;
	*lst = new;
}
```

## Ligne par ligne

Chaque ligne de code (hors accolades) est expliquée dans l'ordre.

**`#include "libft.h"`**

Inclut `libft.h` : les types (`size_t`, `t_list`...) et les prototypes des autres fonctions de la libft.

**1.** `void ft_lstadd_front(t_list **lst, t_list *new)`

Signature. `lst` est l'**adresse** de la variable qui contient la tête (double pointeur) : on va changer la tête de l'appelant.

**2.** `if (!lst || !new)`

Adresse nulle ou maillon nul ?

**3.** `return ;`

Rien à faire. `return ;` quitte une fonction `void`.

**4.** `new->next = *lst;`

`*lst` est la tête actuelle : le nouveau maillon la prend pour suivante. **À faire avant** la ligne suivante.

**5.** `*lst = new;`

La variable de l'appelant pointe maintenant sur `new` : c'est la nouvelle tête.

## Cas limites à retenir

- Liste vide : `*lst` vaut `NULL`, donc `new->next = NULL`, ça marche sans cas particulier.
- Inverser les deux dernières lignes perdrait toute la liste.

## Exemple d'exécution

Départ : `*lst -> [B] -> [C]`, `new = [A]`. Ligne 1 : `[A] -> [B] -> [C]`. Ligne 2 : `*lst -> [A] -> [B] -> [C]`.
