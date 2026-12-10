# ft_tolower

**Prototype** : `int ft_tolower(int c)`

**Notion** : voir le [cours de ce dossier](cours.md).

## En une phrase

Convertit une majuscule en minuscule. Tout autre caractère reste inchangé.

## L'idée

Même principe que `ft_toupper` dans l'autre sens : on ajoute 32.

## Le code

```c
#include "libft.h"

int	ft_tolower(int c)
{
	if (c >= 'A' && c <= 'Z')
		c += 32;
	return (c);
}
```

## Ligne par ligne

Chaque ligne de code (hors accolades) est expliquée dans l'ordre.

**`#include "libft.h"`**

Inclut `libft.h` : les types (`size_t`, `t_list`...) et les prototypes des autres fonctions de la libft.

**1.** `int ft_tolower(int c)`

Signature : reçoit et renvoie un `int`.

**2.** `if (c >= 'A' && c <= 'Z')`

Seules les majuscules sont modifiées.

**3.** `c += 32;`

`c += 32` équivaut à `c = c + 32`. 65 + 32 = 97 : `'A'` devient `'a'`.

**4.** `return (c);`

Renvoie la valeur convertie, ou `c` tel quel.

## Cas limites à retenir

- Les caractères non majuscules (minuscules, chiffres, ponctuation) sont renvoyés inchangés.
