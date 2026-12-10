# ft_striteri

**Prototype** : `void ft_striteri(char *s, void (*f)(unsigned int, char *))`

**Notion** : voir le [cours de ce dossier](cours.md).

## En une phrase

Applique `f(indice, &caractère)` à chaque caractère de `s`, en modifiant `s` **sur place**.

## L'idée

Même parcours que `strmapi`, mais on donne à `f` l'adresse du caractère pour qu'elle puisse le modifier.

## Le code

```c
#include "libft.h"

void	ft_striteri(char *s, void (*f)(unsigned int, char *))
{
	unsigned int	i;

	i = 0;
	while (s[i])
	{
		(*f)(i, &s[i]);
		i++;
	}
}
```

## Ligne par ligne

Chaque ligne de code (hors accolades) est expliquée dans l'ordre.

**`#include "libft.h"`**

Inclut `libft.h` : les types (`size_t`, `t_list`...) et les prototypes des autres fonctions de la libft.

**1.** `void ft_striteri(char *s, void (*f)(unsigned int, char *))`

Signature. `f` reçoit un `unsigned int` et un `char *` (adresse d'un caractère) et ne renvoie rien. `s` n'est pas `const` : on va la modifier.

**2.** `unsigned int i;`

Indice.

**3.** `i = 0;`

Premier caractère.

**4.** `while (s[i])`

Parcourt `s`.

**5.** `(*f)(i, &s[i]);`

Appelle `f` avec l'indice et l'**adresse** du caractère `&s[i]` : `f` peut écrire dedans.

**6.** `i++;`

Caractère suivant.

## Cas limites à retenir

- Rien n'est alloué : rien à libérer.
- Pas de test `NULL`.
