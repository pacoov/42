# ft_strmapi

**Prototype** : `char *ft_strmapi(char const *s, char (*f)(unsigned int, char))`

**Notion** : voir le [cours de ce dossier](cours.md).

## En une phrase

Crée une **nouvelle** chaîne en appliquant `f(indice, caractère)` à chaque caractère de `s`.

## L'idée

On alloue une chaîne de même longueur, et pour chaque position on range le résultat de `f`.

**Fonctions utilisées** : `ft_strlen`

## Le code

```c
#include "libft.h"

char	*ft_strmapi(char const *s, char (*f)(unsigned int, char))
{
	char			*res;
	unsigned int	i;

	res = malloc(sizeof(char) * (ft_strlen(s) + 1));
	if (!res)
		return (NULL);
	i = 0;
	while (s[i])
	{
		res[i] = (*f)(i, s[i]);
		i++;
	}
	res[i] = '\0';
	return (res);
}
```

## Ligne par ligne

Chaque ligne de code (hors accolades) est expliquée dans l'ordre.

**`#include "libft.h"`**

Inclut `libft.h` : les types (`size_t`, `t_list`...) et les prototypes des autres fonctions de la libft.

**1.** `char *ft_strmapi(char const *s, char (*f)(unsigned int, char))`

Signature. `char (*f)(unsigned int, char)` : `f` est un **pointeur vers une fonction** qui prend un `unsigned int` (l'indice) et un `char`, et renvoie un `char`. Les parenthèses autour de `*f` sont obligatoires.

**2.** `char *res;`

La nouvelle chaîne.

**3.** `unsigned int i;`

Indice, du même type que le premier paramètre de `f`.

**4.** `res = malloc(sizeof(char) * (ft_strlen(s) + 1));`

Même longueur que `s`, plus 1 pour le `\0`.

**5.** `if (!res)`

Allocation échouée ?

**6.** `return (NULL);`

On propage l'échec.

**7.** `i = 0;`

Premier caractère.

**8.** `while (s[i])`

Parcourt `s`.

**9.** `res[i] = (*f)(i, s[i]);`

Appelle la fonction `f` avec l'indice et le caractère, et range le résultat. `(*f)(...)` et `f(...)` sont équivalents.

**10.** `i++;`

Caractère suivant.

**11.** `res[i] = '\0';`

Termine la nouvelle chaîne.

**12.** `return (res);`

Renvoie la chaîne transformée. `s` n'a pas été modifiée.

## Cas limites à retenir

- `s` est `const` : elle n'est jamais modifiée.
- Pas de test `NULL` sur `s` ou `f` : un `NULL` fait planter.

## Exemple d'exécution

Avec `f` qui met en majuscule un caractère sur deux : `ft_strmapi("abcd", f)` -> `"AbCd"`.
