# ft_strdup

**Prototype** : `char *ft_strdup(const char *s)`

**Notion** : voir le [cours de ce dossier](cours.md).

## En une phrase

Renvoie une copie de `s` allouée avec `malloc`.

## L'idée

On alloue la longueur + 1 (pour le `\0`), on recopie, on termine.

**Fonctions utilisées** : `ft_strlen`

## Le code

```c
#include "libft.h"

char	*ft_strdup(const char *s)
{
	char	*res;
	int		i;

	if (!s)
		return (NULL);
	i = 0;
	res = malloc(sizeof(char) * ft_strlen(s) + 1);
	if (!res)
		return (NULL);
	while (s[i])
	{
		res[i] = s[i];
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

**1.** `char *ft_strdup(const char *s)`

Signature. Renvoie un `char *` vers la **nouvelle** chaîne (à libérer avec `free`).

**2.** `char *res;`

Adresse de la copie.

**3.** `int i;`

Indice de copie.

**4.** `if (!s)`

Chaîne `NULL` ?

**5.** `return (NULL);`

Garde-fou : on renvoie `NULL` plutôt que de planter.

**6.** `i = 0;`

Début de la copie.

**7.** `res = malloc(sizeof(char) * ft_strlen(s) + 1);`

Alloue `longueur + 1` octets : le `+ 1` est pour le `\0`. `sizeof(char)` vaut 1. La multiplication passe avant l'addition : c'est bien `(1 × longueur) + 1`.

**8.** `if (!res)`

Allocation échouée ?

**9.** `return (NULL);`

On propage l'échec.

**10.** `while (s[i])`

Tant qu'on n'est pas sur le `\0` de `s`.

**11.** `res[i] = s[i];`

Copie un caractère.

**12.** `i++;`

Caractère suivant.

**13.** `res[i] = '\0';`

Ajoute le `\0` final (le `while` ne copie pas celui de `s`).

**14.** `return (res);`

Renvoie la copie.

## Cas limites à retenir

- Oublier le `+ 1` et le `\0` final est l'erreur classique.
- Le résultat appartient à l'appelant : il doit faire `free`.
