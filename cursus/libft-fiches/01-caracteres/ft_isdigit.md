# ft_isdigit

**Prototype** : `int ft_isdigit(int c)`

**Notion** : voir le [cours de ce dossier](cours.md).

## En une phrase

Renvoie 1 si le caractère est un chiffre ('0' à '9'), 0 sinon.

## L'idée

Les chiffres sont rangés dans l'ordre dans la table ASCII : de `'0'` (48) à `'9'` (57). Un seul intervalle à tester.

## Le code

```c
#include "libft.h"

int	ft_isdigit(int i)
{
	if (i >= '0' && i <= '9')
		return (1);
	else
		return (0);
}
```

## Ligne par ligne

Chaque ligne de code (hors accolades) est expliquée dans l'ordre.

**`#include "libft.h"`**

Inclut `libft.h` : les types (`size_t`, `t_list`...) et les prototypes des autres fonctions de la libft.

**1.** `int ft_isdigit(int i)`

Signature : `int` en entrée (pour accepter `EOF`) et en sortie (1 ou 0).

**2.** `if (i >= '0' && i <= '9')`

Vrai si `i` est entre `'0'` (48) et `'9'` (57) inclus. On écrit les caractères plutôt que 48 et 57 : plus lisible.

**3.** `return (1);`

C'est un chiffre.

**4.** `else`

Sinon...

**5.** `return (0);`

...ce n'est pas un chiffre.

## Cas limites à retenir

- On teste le **caractère** `'5'` (code 53), pas la valeur 5 : `ft_isdigit(5)` renvoie 0.
