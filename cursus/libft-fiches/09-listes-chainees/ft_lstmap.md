# ft_lstmap

**Prototype** : `t_list *ft_lstmap(t_list *lst, void *(*f)(void *), void (*del)(void *))`

**Notion** : voir le [cours de ce dossier](cours.md).

## En une phrase

Crée une **nouvelle** liste dont chaque contenu est le résultat de `f` sur le contenu du maillon correspondant. La liste d'origine n'est pas modifiée.

## L'idée

Pour chaque maillon : calculer le nouveau contenu, créer un maillon, l'ajouter à la fin. Si une allocation échoue, tout nettoyer.

**Fonctions utilisées** : `ft_lstnew`, `ft_lstadd_back`, `ft_lstclear`

## Le code

```c
#include "libft.h"

t_list	*ft_lstmap(t_list *lst, void *(*f)(void *), void (*del)(void *))
{
	t_list	*new_lst;
	t_list	*new_node;
	void	*content;

	if (!lst || !del)
		return (NULL);
	new_lst = NULL;
	while (lst)
	{
		content = f(lst->content);
		new_node = ft_lstnew(content);
		if (!new_node)
		{
			del(content);
			ft_lstclear(&new_lst, del);
			return (NULL);
		}
		ft_lstadd_back(&new_lst, new_node);
		lst = lst->next;
	}
	return (new_lst);
}
```

## Ligne par ligne

Chaque ligne de code (hors accolades) est expliquée dans l'ordre.

**`#include "libft.h"`**

Inclut `libft.h` : les types (`size_t`, `t_list`...) et les prototypes des autres fonctions de la libft.

**1.** `t_list *ft_lstmap(t_list *lst, void *(*f)(void *), void (*del)(void *))`

Signature. `void *(*f)(void *)` : pointeur vers une fonction qui prend une adresse et **renvoie** une adresse (le nouveau contenu). `del` sert à libérer en cas d'échec.

**2.** `t_list *new_lst;`

La nouvelle liste (sa tête).

**3.** `t_list *new_node;`

Le maillon qu'on vient de créer.

**4.** `void *content;`

Le nouveau contenu, gardé dans une variable pour pouvoir le libérer si la suite échoue.

**5.** `if (!lst || !del)`

Liste vide ou `del` absente ?

**6.** `return (NULL);`

On refuse.

**7.** `new_lst = NULL;`

La nouvelle liste commence vide.

**8.** `while (lst)`

Parcourt la liste d'origine.

**9.** `content = f(lst->content);`

Calcule le nouveau contenu (souvent une copie transformée, **allouée**).

**10.** `new_node = ft_lstnew(content);`

Crée un maillon qui le contient.

**11.** `if (!new_node)`

Création échouée ?

**12.** `del(content);`

Le contenu vient d'être créé mais n'est dans aucun maillon : sans cette ligne il fuirait.

**13.** `ft_lstclear(&new_lst, del);`

Libère les maillons déjà créés, avec leurs contenus. `&new_lst` : adresse de la tête.

**14.** `return (NULL);`

Tout ou rien : jamais de liste à moitié construite.

**15.** `ft_lstadd_back(&new_lst, new_node);`

Ajoute le maillon à la fin de la nouvelle liste (`&new_lst` : adresse de la tête, nécessaire si elle est encore vide).

**16.** `lst = lst->next;`

Maillon suivant de la liste d'origine.

**17.** `return (new_lst);`

Renvoie la nouvelle liste.

## Cas limites à retenir

- `ft_lstadd_back` reparcourt la liste à chaque ajout : O(n²), acceptable pour la libft.
- `new_lst = NULL` est obligatoire avant d'appeler `ft_lstadd_back`.

## Exemple d'exécution

Liste `["a"] -> ["b"]` avec `f` = copie en majuscule : tour 1 : `content = "A"`, maillon créé, ajouté (liste vide : devient la tête). Tour 2 : `content = "B"`, maillon ajouté en fin. Résultat : `["A"] -> ["B"]`.
