# ft_substr

**Prototype** : `char *ft_substr(char const *s, unsigned int start, size_t len)`

**Notion** : voir le [cours de ce dossier](cours.md).

## En une phrase

Renvoie une nouvelle chaîne d'au plus `len` caractères, prise dans `s` à partir de l'indice `start`.

## L'idée

On ramène `len` à ce qui existe vraiment, on alloue, on copie.

**Fonctions utilisées** : `ft_strlen`, `ft_strdup`

## Le code

```c
#include "libft.h"

char	*ft_substr(char const *s, unsigned int start, size_t len)
{
	char	*res;
	size_t	slen;
	size_t	i;
	size_t	j;

	slen = ft_strlen(s);
	if (start >= slen)
		return (ft_strdup(""));
	if (len > slen - start)
		len = slen - start;
	res = malloc(sizeof(char) * (len + 1));
	if (!res)
		return (NULL);
	i = start;
	j = 0;
	while (j < len && s[i])
	{
		res[j] = s[i];
		i++;
		j++;
	}
	res[j] = '\0';
	return (res);
}
```

## Ligne par ligne

Chaque ligne de code (hors accolades) est expliquée dans l'ordre.

**`#include "libft.h"`**

Inclut `libft.h` : les types (`size_t`, `t_list`...) et les prototypes des autres fonctions de la libft.

**1.** `char *ft_substr(char const *s, unsigned int start, size_t len)`

Signature. `start` est l'indice de départ, `len` la longueur maximale demandée.

**2.** `char *res;`

Résultat.

**3.** `size_t slen;`

Longueur de `s`.

**4.** `size_t i;`

Indice de lecture dans `s`.

**5.** `size_t j;`

Indice d'écriture dans `res`.

**6.** `slen = ft_strlen(s);`

Mesure `s` une fois pour toutes.

**7.** `if (start >= slen)`

Le départ est après la fin de `s` ?

**8.** `return (ft_strdup(""));`

Dans ce cas on renvoie une chaîne **vide allouée** (et pas `NULL`) : une sous-chaîne vide, à libérer.

**9.** `if (len > slen - start)`

`len` demande plus que ce qui reste ? `slen - start` est le nombre de caractères restants (sans danger : on sait que `start < slen`).

**10.** `len = slen - start;`

On ramène `len` à ce qui reste, pour ne pas allouer inutilement.

**11.** `res = malloc(sizeof(char) * (len + 1));`

Alloue `len + 1` octets (le `+ 1` : le `\0`).

**12.** `if (!res)`

Allocation échouée ?

**13.** `return (NULL);`

On propage l'échec.

**14.** `i = start;`

On lit `s` à partir de `start`.

**15.** `j = 0;`

On écrit `res` depuis le début.

**16.** `while (j < len && s[i])`

Copie `len` caractères au plus (`s[i]` évite de dépasser la fin, par sécurité).

**17.** `res[j] = s[i];`

Copie un caractère.

**18.** `i++;`

Avance dans `s`.

**19.** `j++;`

Avance dans `res`.

**20.** `res[j] = '\0';`

Termine la nouvelle chaîne.

**21.** `return (res);`

Renvoie la sous-chaîne.

## Cas limites à retenir

- `start >= longueur` : chaîne vide (allouée), pas `NULL`.
- `ft_substr(NULL, ...)` plante : `ft_strlen(NULL)`.

## Exemple d'exécution

`ft_substr("hello", 1, 3)` : `slen = 5`, `len = 3` (≤ 4 restants), copie `s[1..3]` = `"ell"`.
