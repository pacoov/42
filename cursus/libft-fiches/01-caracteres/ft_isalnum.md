# ft_isalnum

**Prototype** : `int ft_isalnum(int c)`

**Notion** : voir le [cours de ce dossier](cours.md).

## En une phrase

Renvoie 1 si le caractère est une lettre ou un chiffre.

## L'idée

On réutilise deux fonctions déjà écrites : alphanumérique = lettre **ou** chiffre.

**Fonctions utilisées** : `ft_isalpha`, `ft_isdigit`

## Le code

```c
#include "libft.h"

int	ft_isalnum(int i)
{
	if (ft_isalpha(i) || ft_isdigit(i))
		return (1);
	return (0);
}
```

## Ligne par ligne

Chaque ligne de code (hors accolades) est expliquée dans l'ordre.

**`#include "libft.h"`**

Inclut `libft.h` : les types (`size_t`, `t_list`...) et les prototypes des autres fonctions de la libft.

**1.** `int ft_isalnum(int i)`

Signature identique aux autres `is*`.

**2.** `if (ft_isalpha(i) || ft_isdigit(i))`

Appelle `ft_isalpha` puis `ft_isdigit`. Grâce à `||`, si `ft_isalpha` renvoie 1 (vrai), `ft_isdigit` n'est même pas appelée (évaluation « court-circuit »).

**3.** `return (1);`

Lettre ou chiffre : 1.

**4.** `return (0);`

On arrive ici seulement si le `if` était faux : 0. Pas besoin de `else`, car le `return` précédent a déjà quitté la fonction.

## Cas limites à retenir

- Dépend de `ft_isalpha` et `ft_isdigit` : si l'une est fausse, celle-ci l'est aussi.
