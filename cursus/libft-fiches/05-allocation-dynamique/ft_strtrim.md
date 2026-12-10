# ft_strtrim

**Prototype** : `char *ft_strtrim(char const *s1, char const *set)`

**Notion** : voir le [cours de ce dossier](cours.md).

## En une phrase

Renvoie une copie de `s1` sans les caractères de `set` au début ni à la fin.

## L'idée

On trouve le premier caractère à garder (`start`) et la fin (`end`), puis on copie `[start, end)`.

**Fonctions utilisées** : `ft_strlen`

## Le code

```c
#include "libft.h"

static	int	is_set(const char *set, char c)
{
	int	i;

	i = 0;
	while (set[i])
	{
		if (set[i] == c)
			return (1);
		i++;
	}
	return (0);
}

char	*ft_strtrim(char const *s1, char const *set)
{
	char	*res;
	int		start;
	int		end;
	int		i;

	if (!s1 || !set)
		return (NULL);
	start = 0;
	while (s1[start] && is_set(set, s1[start]))
		start++;
	end = ft_strlen(s1);
	while (end > start && is_set(set, s1[end - 1]))
		end--;
	res = malloc(sizeof(char) * (end - start + 1));
	if (!res)
		return (NULL);
	i = 0;
	while (start < end)
		res[i++] = s1[start++];
	res[i] = '\0';
	return (res);
}
```

## Ligne par ligne

Chaque ligne de code (hors accolades) est expliquée dans l'ordre.

**`#include "libft.h"`**

Inclut `libft.h` : les types (`size_t`, `t_list`...) et les prototypes des autres fonctions de la libft.

**1.** `static int is_set(const char *set, char c)`

Fonction utilitaire. `static` : visible uniquement dans ce fichier. Dit si `c` appartient à `set`.

**2.** `int i;`

Indice dans `set`.

**3.** `i = 0;`

Début de `set`.

**4.** `while (set[i])`

Parcourt tous les caractères de `set`.

**5.** `if (set[i] == c)`

Ce caractère de `set` est-il `c` ?

**6.** `return (1);`

Oui : `c` est dans `set`.

**7.** `i++;`

Caractère suivant de `set`.

**8.** `return (0);`

Fin de `set` sans trouver : `c` n'y est pas.

**9.** `char *ft_strtrim(char const *s1, char const *set)`

Signature de la fonction principale.

**10.** `char *res;`

Résultat.

**11.** `int start;`

Indice du premier caractère à garder.

**12.** `int end;`

Indice **juste après** le dernier caractère à garder (borne exclue).

**13.** `int i;`

Indice d'écriture dans `res`.

**14.** `if (!s1 || !set)`

Entrée `NULL` ?

**15.** `return (NULL);`

On renvoie `NULL`.

**16.** `start = 0;`

On part du début de `s1`.

**17.** `while (s1[start] && is_set(set, s1[start]))`

Tant que le caractère courant existe et appartient à `set`...

**18.** `start++;`

...on l'ignore et on avance.

**19.** `end = ft_strlen(s1);`

`end` démarre juste après le dernier caractère (sur le `\0`).

**20.** `while (end > start && is_set(set, s1[end - 1]))`

Recule tant qu'on ne croise pas `start` et que le caractère **juste avant** `end` est à retirer. On lit `s1[end - 1]` (et pas `s1[end]`) car `end` est exclu.

**21.** `end--;`

Retire ce caractère de la fin.

**22.** `res = malloc(sizeof(char) * (end - start + 1));`

Longueur utile `end - start`, plus 1 pour le `\0`.

**23.** `if (!res)`

Allocation échouée ?

**24.** `return (NULL);`

On propage l'échec.

**25.** `i = 0;`

Écriture depuis le début de `res`.

**26.** `while (start < end)`

Copie la zone utile `[start, end)`.

**27.** `res[i++] = s1[start++];`

Copie un caractère puis avance les deux indices (`i++` et `start++` après l'utilisation).

**28.** `res[i] = '\0';`

Termine la chaîne.

**29.** `return (res);`

Renvoie la chaîne rognée.

## Cas limites à retenir

- Si `s1` ne contient que des caractères de `set`, `start` rejoint la fin et `end > start` est faux : on renvoie une chaîne vide allouée.
- Seuls les **bords** sont rognés : `"  a b  "` avec `" "` donne `"a b"`.

## Exemple d'exécution

`ft_strtrim("xxabxx", "x")` : `start` avance de 0 à 2 ; `end` part de 6 et recule à 4 ; on copie `s1[2..3]` -> `"ab"`.
