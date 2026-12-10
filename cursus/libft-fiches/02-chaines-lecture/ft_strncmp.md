# ft_strncmp

**Prototype** : `int ft_strncmp(const char *s1, const char *s2, size_t n)`

**Notion** : voir le [cours de ce dossier](cours.md).

## En une phrase

Compare au plus `n` caractères de deux chaînes. Renvoie 0 si égales, sinon la différence des premiers caractères différents.

## L'idée

On parcourt les deux chaînes ensemble. Au premier caractère différent, on renvoie leur différence.

## Le code

```c
#include "libft.h"

int	ft_strncmp(const char *s1, const char *s2, size_t n)
{
	size_t	i;

	i = 0;
	while (n > i && (s1[i] || s2[i]))
	{
		if (s1[i] != s2[i])
			return ((unsigned char)s1[i] - (unsigned char)s2[i]);
		i++;
	}
	return (0);
}
```

## Ligne par ligne

Chaque ligne de code (hors accolades) est expliquée dans l'ordre.

**`#include "libft.h"`**

Inclut `libft.h` : les types (`size_t`, `t_list`...) et les prototypes des autres fonctions de la libft.

**1.** `int ft_strncmp(const char *s1, const char *s2, size_t n)`

Signature. `n` limite le nombre de caractères comparés.

**2.** `size_t i;`

Indice de parcours (`size_t` pour pouvoir le comparer à `n`).

**3.** `i = 0;`

Début des deux chaînes.

**4.** `while (n > i && (s1[i] || s2[i]))`

Deux conditions : (1) on n'a pas encore comparé `n` caractères ; (2) au moins une des chaînes n'est pas finie (`s1[i]` **ou** `s2[i]` non nul). Quand les deux sont finies en même temps, elles sont égales jusque-là : on s'arrête.

**5.** `if (s1[i] != s2[i])`

Premier caractère différent trouvé.

**6.** `return ((unsigned char)s1[i] - (unsigned char)s2[i]);`

Renvoie la différence. Les casts en `unsigned char` comparent des octets de 0 à 255 : sans eux, un caractère comme `é` (octet > 127) serait négatif et l'ordre serait faux. Négatif : `s1` est avant `s2` ; positif : après.

**7.** `i++;`

Caractère suivant.

**8.** `return (0);`

Rien de différent sur les `n` premiers caractères (ou jusqu'à la fin) : égales.

## Cas limites à retenir

- `n = 0` : la boucle ne tourne pas, renvoie 0.
- Si une chaîne est plus courte, son `'\0'` (valeur 0) est comparé à l'autre caractère : la plus courte est « plus petite ».

## Exemple d'exécution

`ft_strncmp("abc", "abd", 3)` : `'a'='a'`, `'b'='b'`, puis `'c'` (99) ≠ `'d'` (100) -> renvoie 99 - 100 = -1.
