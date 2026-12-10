# ft_strjoin

**Prototype** : `char *ft_strjoin(char const *s1, char const *s2)`

**Notion** : voir le [cours de ce dossier](cours.md).

## En une phrase

Renvoie une nouvelle chaîne : `s1` suivie de `s2`.

## L'idée

On alloue `len1 + len2 + 1`, on recopie `s1` puis `s2` dans la même zone avec un index d'écriture qui ne revient jamais à 0.

**Fonctions utilisées** : `ft_strlen`

## Le code

```c
#include "libft.h"

char	*ft_strjoin(char const *s1, char const *s2)
{
	char	*res;

	int (i) = 0;
	int (j) = 0;
	if (!s1 || !s2)
		return (NULL);
	res = malloc(sizeof(char) * (ft_strlen(s1) + ft_strlen(s2) + 1));
	if (!res)
		return (NULL);
	while (s1[i])
	{
		res[j] = s1[i];
		i++;
		j++;
	}
	i = 0;
	while (s2[i])
	{
		res[j] = s2[i];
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

**1.** `char *ft_strjoin(char const *s1, char const *s2)`

Signature. Les deux entrées sont en lecture seule ; le résultat est nouveau.

**2.** `char *res;`

Résultat.

**3.** `int (i) = 0;`

`i` : indice de **lecture** dans la chaîne en cours. Les parenthèses autour de `i` sont valides mais inhabituelles : c'est simplement `int i = 0;`.

**4.** `int (j) = 0;`

`j` : indice d'**écriture** dans `res`. Il avance sur les deux copies.

**5.** `if (!s1 || !s2)`

Une des deux chaînes est `NULL` ?

**6.** `return (NULL);`

Pas de concaténation possible : `NULL`.

**7.** `res = malloc(sizeof(char) * (ft_strlen(s1) + ft_strlen(s2) + 1));`

Taille = longueur de `s1` + longueur de `s2` + 1 pour le `\0`.

**8.** `if (!res)`

Allocation échouée ?

**9.** `return (NULL);`

On propage l'échec.

**10.** `while (s1[i])`

Parcourt `s1`.

**11.** `res[j] = s1[i];`

Copie le caractère de `s1` à la position `j` de `res`.

**12.** `i++;`

Avance dans `s1`.

**13.** `j++;`

Avance dans `res`.

**14.** `i = 0;`

Remet `i` à 0 pour lire `s2` depuis le début. **`j` n'est pas remis à 0** : on continue à écrire à la suite.

**15.** `while (s2[i])`

Parcourt `s2`.

**16.** `res[j] = s2[i];`

Copie à la suite de ce qui a déjà été écrit.

**17.** `i++;`

Avance dans `s2`.

**18.** `j++;`

Avance dans `res`.

**19.** `res[j] = '\0';`

Termine la chaîne finale.

**20.** `return (res);`

Renvoie la chaîne concaténée (à libérer).

## Cas limites à retenir

- Les deux sources ne sont pas modifiées.
- Chaînes vides : `ft_strjoin("", "")` renvoie `""` allouée.

## Exemple d'exécution

`ft_strjoin("ab", "cd")` : taille 5. Boucle 1 : `res[0]='a'`, `res[1]='b'` (j=2). `i = 0`. Boucle 2 : `res[2]='c'`, `res[3]='d'` (j=4). `res[4]='\0'` -> `"abcd"`.
