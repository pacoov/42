# ft_isascii

**Prototype** : `int ft_isascii(int c)`

**Notion** : voir le [cours de ce dossier](cours.md).

## En une phrase

Renvoie 1 si le code est dans la table ASCII standard (0 à 127).

## L'idée

ASCII définit 128 caractères, numérotés de 0 à 127.

## Le code

```c
#include "libft.h"

int	ft_isascii(int i)
{
	if (i >= 0 && i <= 127)
		return (1);
	else
		return (0);
}
```

## Ligne par ligne

Chaque ligne de code (hors accolades) est expliquée dans l'ordre.

**`#include "libft.h"`**

Inclut `libft.h` : les types (`size_t`, `t_list`...) et les prototypes des autres fonctions de la libft.

**1.** `int ft_isascii(int i)`

Signature : `int` en entrée, 1 ou 0 en sortie.

**2.** `if (i >= 0 && i <= 127)`

Vrai si `i` est entre 0 et 127 inclus. Un nombre négatif ou ≥ 128 n'est pas de l'ASCII.

**3.** `return (1);`

Dans la table ASCII.

**4.** `else`

Sinon...

**5.** `return (0);`

...hors de la table.

## Cas limites à retenir

- `ft_isascii(128)` et `ft_isascii(-1)` renvoient 0.
- Les octets d'un caractère UTF-8 comme `é` sont ≥ 128 : pas ASCII.
