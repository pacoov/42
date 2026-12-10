# ft_isalpha

**Prototype** : `int ft_isalpha(int c)`

**Notion** : voir le [cours de ce dossier](cours.md).

## En une phrase

Renvoie 1 si le caractère est une lettre (a-z ou A-Z), 0 sinon.

## L'idée

Une lettre est soit entre `'a'` et `'z'`, soit entre `'A'` et `'Z'`. On teste les deux intervalles.

## Le code

```c
#include "libft.h"

int	ft_isalpha(int i)
{
	if ((i >= 'a' && i <= 'z') || (i >= 'A' && i <= 'Z'))
		return (1);
	else
		return (0);
}
```

## Ligne par ligne

Chaque ligne de code (hors accolades) est expliquée dans l'ordre.

**`#include "libft.h"`**

Inclut `libft.h` : les types (`size_t`, `t_list`...) et les prototypes des autres fonctions de la libft.

**1.** `int ft_isalpha(int i)`

Signature. Renvoie un `int` (1 ou 0). Le paramètre est un `int` et pas un `char` : comme la vraie `isalpha`, la fonction doit aussi accepter `EOF` (-1).

**2.** `if ((i >= 'a' && i <= 'z') || (i >= 'A' && i <= 'Z'))`

Deux intervalles reliés par `||` (ou). Dans chaque intervalle, `&&` (et) exige que `i` soit ≥ borne basse **et** ≤ borne haute. `'a'` vaut 97, `'z'` 122, `'A'` 65, `'Z'` 90.

**3.** `return (1);`

Le test est vrai : c'est une lettre, on renvoie 1.

**4.** `else`

Sinon (le test est faux)...

**5.** `return (0);`

...ce n'est pas une lettre, on renvoie 0.

## Cas limites à retenir

- `ft_isalpha('a'-1)` (96) et `ft_isalpha('z'+1)` (123) donnent 0 : les bornes sont incluses, mais pas au-delà.
- Les caractères accentués (octets > 127) ne sont pas des lettres pour cette fonction.
