# ft_toupper

**Prototype** : `int ft_toupper(int c)`

**Notion** : voir le [cours de ce dossier](cours.md).

## En une phrase

Convertit une minuscule en majuscule. Tout autre caractère reste inchangé.

## L'idée

Dans la table ASCII, chaque minuscule est 32 positions après sa majuscule (`'a'` = 97, `'A'` = 65).

## Le code

```c
#include "libft.h"

int	ft_toupper(int c)
{
	if (c >= 'a' && c <= 'z')
		c -= 32;
	return (c);
}
```

## Ligne par ligne

Chaque ligne de code (hors accolades) est expliquée dans l'ordre.

**`#include "libft.h"`**

Inclut `libft.h` : les types (`size_t`, `t_list`...) et les prototypes des autres fonctions de la libft.

**1.** `int ft_toupper(int c)`

Signature : reçoit et renvoie un `int` (comme `toupper` de la libc).

**2.** `if (c >= 'a' && c <= 'z')`

Seules les minuscules sont modifiées : on vérifie que `c` est entre `'a'` et `'z'`.

**3.** `c -= 32;`

`c -= 32` équivaut à `c = c - 32`. 97 - 32 = 65 : `'a'` devient `'A'`. On modifie la copie locale `c`, pas l'original de l'appelant.

**4.** `return (c);`

Renvoie la valeur convertie, ou `c` tel quel si ce n'était pas une minuscule.

## Cas limites à retenir

- `ft_toupper('A')`, `ft_toupper('1')`, `ft_toupper(' ')` renvoient leur argument sans changement.
- Le `32` est un « nombre magique » : `'a' - 'A'` serait plus parlant.
