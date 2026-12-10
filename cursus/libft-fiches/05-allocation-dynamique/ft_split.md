# ft_split

**Prototype** : `char **ft_split(char const *s, char c)`

**Notion** : voir le [cours de ce dossier](cours.md).

## En une phrase

Découpe `s` en mots séparés par `c`. Renvoie un tableau de chaînes terminé par `NULL`.

## L'idée

Deux temps : on **compte** les mots pour allouer le tableau, puis on **extrait** chaque mot avec une fonction qui avance l'indice de lecture. Si une allocation échoue, on libère tout.

## Le code

```c
#include "libft.h"

static int	is_sep(char c1, char c2)
{
	return (c1 == c2);
}

static size_t	count_mots(char *str, char c)
{
	size_t	i;
	size_t	count;

	count = 0;
	i = 0;
	while (str[i])
	{
		if (is_sep(str[i], c) == 0
			&& (i == 0 || is_sep(str[i - 1], c) != 0))
			count++;
		i++;
	}
	return (count);
}

static char	*copy_word(char *str, char c, size_t *i)
{
	size_t	j;
	char	*word;

	j = *i;
	while (str[j] && is_sep(str[j], c) == 0)
		j++;
	word = malloc(sizeof(char) * (j - *i + 1));
	if (!word)
		return (NULL);
	j = 0;
	while (str[*i] && is_sep(str[*i], c) == 0)
		word[j++] = str[(*i)++];
	word[j] = '\0';
	return (word);
}

static void	free_tab(char **tab, size_t k)
{
	while (k > 0)
		free(tab[--k]);
	free(tab);
}

char	**ft_split(char const *s, char c)
{
	size_t	i;
	size_t	k;
	char	**tab;

	i = 0;
	k = 0;
	if (!s)
		return (NULL);
	tab = malloc(sizeof(char *) * (count_mots((char *)s, c) + 1));
	if (!tab)
		return (NULL);
	while (s[i])
	{
		while (s[i] && is_sep(s[i], c) != 0)
			i++;
		if (!s[i])
			break ;
		tab[k] = copy_word((char *)s, c, &i);
		if (!tab[k++])
			return (free_tab(tab, k), NULL);
	}
	tab[k] = 0;
	return (tab);
}
```

## Ligne par ligne

Chaque ligne de code (hors accolades) est expliquée dans l'ordre.

**`#include "libft.h"`**

Inclut `libft.h` : les types (`size_t`, `t_list`...) et les prototypes des autres fonctions de la libft.

**1.** `static int is_sep(char c1, char c2)`

Fonction utilitaire `static` : deux caractères identiques ?

**2.** `return (c1 == c2);`

Renvoie 1 si égaux, 0 sinon (le résultat d'une comparaison est 0 ou 1).

**3.** `static size_t count_mots(char *str, char c)`

Compte les mots de `str` séparés par `c`.

**4.** `size_t i;`

Indice de lecture.

**5.** `size_t count;`

Nombre de mots comptés.

**6.** `count = 0;`

Aucun mot pour l'instant.

**7.** `i = 0;`

Début de la chaîne.

**8.** `while (str[i])`

Parcourt toute la chaîne.

**9.** `if (is_sep(str[i], c) == 0`

Le caractère courant n'est **pas** un séparateur...

**10.** `&& (i == 0 || is_sep(str[i - 1], c) != 0))`

...et c'est le début de la chaîne, ou le caractère précédent **est** un séparateur. Cette combinaison repère le premier caractère de chaque mot.

**11.** `count++;`

Un mot de plus.

**12.** `i++;`

Caractère suivant.

**13.** `return (count);`

Nombre total de mots.

**14.** `static char *copy_word(char *str, char c, size_t *i)`

Copie dans une nouvelle chaîne le mot qui commence à `*i`. `size_t *i` est un **pointeur** : la fonction pourra modifier l'indice de l'appelant.

**15.** `size_t j;`

Indice de travail.

**16.** `char *word;`

Le mot copié.

**17.** `j = *i;`

`*i` : la valeur de l'indice de l'appelant. `j` part du début du mot.

**18.** `while (str[j] && is_sep(str[j], c) == 0)`

Avance jusqu'au séparateur ou à la fin : mesure du mot.

**19.** `j++;`

Caractère suivant du mot.

**20.** `word = malloc(sizeof(char) * (j - *i + 1));`

Longueur du mot = `j - *i`, plus 1 pour le `\0`.

**21.** `if (!word)`

Allocation échouée ?

**22.** `return (NULL);`

On signale l'échec à l'appelant.

**23.** `j = 0;`

Réutilise `j` comme indice d'écriture dans `word`.

**24.** `while (str[*i] && is_sep(str[*i], c) == 0)`

Recopie le mot : tant qu'on est sur un caractère du mot.

**25.** `word[j++] = str[(*i)++];`

Copie `str[*i]` dans `word[j]`, puis avance `j` **et** `*i` (l'indice de l'appelant). C'est ainsi que l'appelant repart juste après le mot.

**26.** `word[j] = '\0';`

Termine le mot.

**27.** `return (word);`

Renvoie le mot alloué.

**28.** `static void free_tab(char **tab, size_t k)`

Libère les `k` premiers mots de `tab`, puis `tab` lui-même.

**29.** `while (k > 0)`

Tant qu'il reste des mots à libérer.

**30.** `free(tab[--k]);`

Décrémente `k` **avant** de s'en servir : libère `tab[k-1]`, puis `tab[k-2]`... jusqu'à `tab[0]`. Évite le piège du `size_t` qui ne descend jamais sous 0.

**31.** `free(tab);`

Libère le tableau de pointeurs.

**32.** `char **ft_split(char const *s, char c)`

Fonction principale. Renvoie un `char **` : un tableau de chaînes.

**33.** `size_t i;`

Indice de lecture dans `s`.

**34.** `size_t k;`

Nombre de mots déjà rangés dans `tab`.

**35.** `char **tab;`

Le tableau résultat.

**36.** `i = 0;`

Début de `s`.

**37.** `k = 0;`

Aucun mot rangé.

**38.** `if (!s)`

Chaîne `NULL` ?

**39.** `return (NULL);`

On refuse.

**40.** `tab = malloc(sizeof(char *) * (count_mots((char *)s, c) + 1));`

Alloue un tableau de `nombre de mots + 1` **pointeurs** (`sizeof(char *)`) : le `+ 1` sert au `NULL` final. Le cast `(char *)s` retire le `const`.

**41.** `if (!tab)`

Allocation échouée ?

**42.** `return (NULL);`

On propage l'échec.

**43.** `while (s[i])`

Parcourt `s`.

**44.** `while (s[i] && is_sep(s[i], c) != 0)`

Saute les séparateurs (début, doublons, fin).

**45.** `i++;`

Séparateur suivant.

**46.** `if (!s[i])`

On est arrivé à la fin de la chaîne après les séparateurs ?

**47.** `break ;`

Plus de mot : on quitte la boucle (évite de créer un mot vide).

**48.** `tab[k] = copy_word((char *)s, c, &i);`

Extrait le mot courant. `&i` passe **l'adresse** de `i` : `copy_word` le fera avancer jusqu'à la fin du mot.

**49.** `if (!tab[k++])`

Teste le résultat, puis incrémente `k`. `k++` s'effectue après le test, mais avant le corps du `if` : au moment de `free_tab`, `k` compte aussi la case ratée (qui vaut `NULL`).

**50.** `return (free_tab(tab, k), NULL);`

Opérateur virgule : exécute `free_tab(tab, k)` (nettoyage complet), puis renvoie `NULL`. `free(NULL)` est sans danger pour la case ratée.

**51.** `tab[k] = 0;`

Pose le `NULL` final du tableau (0 est converti en `NULL`).

**52.** `return (tab);`

Renvoie le tableau de mots.

## Cas limites à retenir

- Plusieurs séparateurs consécutifs, au début ou à la fin : pas de mot vide.
- Chaîne vide ou que des séparateurs : renvoie un tableau contenant seulement `NULL`.
- En cas d'échec de `malloc` au milieu : tout est libéré, renvoie `NULL`.

## Exemple d'exécution

`ft_split("ab c", ' ')` : `count_mots` = 2, `tab` a 3 cases.
```
i=0 : pas de séparateur à sauter -> copy_word : "ab", i passe à 2 ; tab[0]="ab", k=1
i=2 : ' ' sauté -> i=3 -> copy_word : "c", i passe à 4 ; tab[1]="c", k=2
i=4 : s[4] == '\0', fin de boucle
tab[2] = NULL
```
