# ft_lstsize

**Prototype** : `unsigned int ft_lstsize(t_list *lst)`

**Notion** : voir le [cours de ce dossier](cours.md).

## En une phrase

Renvoie le nombre de maillons de la liste.

## L'idée

On parcourt la liste en comptant jusqu'à `NULL`.

## Le code

```c
#include "libft.h"

unsigned int	ft_lstsize(t_list *lst)
{
	unsigned int	i;

	i = 0;
	while (lst)
	{
		lst = lst->next;
		i++;
	}
	return (i);
}
```

## Ligne par ligne

Chaque ligne de code (hors accolades) est expliquée dans l'ordre.

**`#include "libft.h"`**

Inclut `libft.h` : les types (`size_t`, `t_list`...) et les prototypes des autres fonctions de la libft.

**1.** `unsigned int ft_lstsize(t_list *lst)`

Signature. `unsigned int` : entier qui ne peut pas être négatif (un nombre de maillons ne l'est jamais). Le sujet de la libft demande un `int` : à vérifier avec ton sujet.

**2.** `unsigned int i;`

Compteur.

**3.** `i = 0;`

On part de 0.

**4.** `while (lst)`

Tant qu'il y a un maillon (`lst` non `NULL`).

**5.** `lst = lst->next;`

Avance sur le maillon suivant. Ça modifie la **copie locale** `lst` : la liste de l'appelant n'est pas touchée.

**6.** `i++;`

Un maillon compté.

**7.** `return (i);`

Nombre de maillons.

## Cas limites à retenir

- Liste vide (`NULL`) : renvoie 0.
- L'ordre `lst = lst->next` puis `i++` n'a pas d'importance ici.
