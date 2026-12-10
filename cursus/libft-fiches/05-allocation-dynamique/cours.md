# Cours : l'allocation dynamique

Fonctions concernées : `ft_calloc`, `ft_strdup`, `ft_substr`, `ft_strjoin`, `ft_strtrim`, `ft_split`.

Prérequis **indispensables** : `00-bases-du-c/03-malloc-free.md` et `04-pointeurs.md`. Relis-les si besoin : ce chapitre est le plus exigeant de la libft.

## Sommaire
1. Le principe commun
2. Le patron en 5 étapes
3. `ft_calloc` : allouer et mettre à zéro
4. `ft_strdup` : copier une chaîne
5. `ft_substr` : extraire une partie
6. `ft_strjoin` : concaténer
7. `ft_strtrim` : retirer les bords
8. `ft_split` : découper en mots
9. Vérifier ses fuites
10. Les pièges
11. Exercices avec corrigés

---

## 1. Le principe commun

Toutes ces fonctions **créent une nouvelle chaîne (ou un tableau)** sur le **tas**, avec `malloc`, et la **renvoient**. La zone survit à la fonction : c'est à **l'appelant** de la libérer avec `free`.

Elles ont donc toutes :
- une **taille à calculer** (attention au `+ 1` pour le `\0`) ;
- un **`malloc` à tester** (`NULL` possible) ;
- un **remplissage** ;
- une **terminaison** `\0` ;
- un **retour** (l'adresse, ou `NULL` en cas d'échec).

---

## 2. Le patron en 5 étapes

```c
char	*ft_exemple(const char *s)
{
	char	*res;
	size_t	len;

	if (!s)                          /* 1. gardes sur les entrées */
		return (NULL);
	len = /* ...calcul de la taille... */;   /* 2. calculer */
	res = malloc(sizeof(char) * (len + 1));  /* 3. allouer (+ 1 pour \0) */
	if (!res)                        /*    tester le malloc */
		return (NULL);
	/* 4. remplir res[0..len-1] */
	res[len] = '\0';                 /* 5. terminer */
	return (res);
}
```

Garde ce squelette en tête : les 6 fonctions en sont des variations.

---

## 3. `ft_calloc` : allouer et mettre à zéro

```c
void	*ft_calloc(size_t count, size_t size)
{
	void	*res;

	if (count == 0 || size == 0)
		return (malloc(0));
	if (count > (size_t) - 1 / size)
		return (NULL);
	res = (void *)malloc(count * size);
	if (!res)
		return (NULL);
	ft_bzero(res, count * size);
	return (res);
}
```

`ft_calloc(count, size)` = « un tableau de `count` éléments de `size` octets, **tous à 0** ».

### Pourquoi le test de dépassement ?
`count * size` est un `size_t`. Si le produit **dépasse** la valeur maximale, il « boucle » et donne un petit nombre : on alloue **trop peu**, et on écrira plus loin que la zone.

Test : `count > MAX / size` équivaut à `count * size > MAX` **sans jamais faire la multiplication** qui déborderait.
- `(size_t) - 1` = la plus grande valeur d'un `size_t` (18 446 744 073 709 551 615).
- On divise par `size` : combien d'éléments de `size` octets tiennent au maximum.

Ce test est **après** `size == 0` pour ne jamais **diviser par zéro**.

```c
// FICHIER: calloc_demo.c
#include "libft.h"
#include <stdio.h>

int	main(void)
{
	int		*tab;
	char	*vide;
	void	*enorme;
	size_t	i;

	tab = ft_calloc(5, sizeof(int));
	if (!tab)
		return (1);
	i = 0;
	while (i < 5)
	{
		printf("%d ", tab[i]);
		i++;
	}
	printf("<- tout à zéro\n");
	free(tab);
	vide = ft_calloc(0, 1);
	printf("ft_calloc(0, 1) : %s\n", vide ? "pointeur libérable" : "NULL");
	free(vide);
	enorme = ft_calloc((size_t) - 1, 2);
	printf("ft_calloc(SIZE_MAX, 2) : %s (dépassement détecté)\n", enorme ? "alloué ?!" : "NULL");
	return (0);
}
```

```text
0 0 0 0 0 <- tout à zéro
ft_calloc(0, 1) : pointeur libérable
ft_calloc(SIZE_MAX, 2) : NULL (dépassement détecté)
```

---

## 4. `ft_strdup` : copier une chaîne

```c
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

- Taille : `longueur + 1`. L'expression `sizeof(char) * ft_strlen(s) + 1` se lit `(1 × longueur) + 1` (la multiplication passe avant l'addition).
- À la sortie du `while`, `i` vaut la longueur : on pose le `\0` en `res[i]`.

```
s   :  a  b  c  \0
res :  a  b  c  \0     (une autre zone mémoire, indépendante)
```

La copie est **indépendante** : modifier `res` ne change pas `s`, et libérer `res` n'affecte pas `s`.

```c
// FICHIER: strdup_demo.c
#include "libft.h"
#include <stdio.h>

int	main(void)
{
	char	original[4];
	char	*copie;

	original[0] = 'a';
	original[1] = 'b';
	original[2] = 'c';
	original[3] = '\0';
	copie = ft_strdup(original);
	if (!copie)
		return (1);
	copie[0] = 'X';
	printf("original = \"%s\", copie = \"%s\"\n", original, copie);
	printf("adresses différentes : %s\n", (void *)original != (void *)copie ? "oui" : "non");
	free(copie);
	copie = ft_strdup("");
	printf("copie du vide : \"%s\" (allouée, 1 octet)\n", copie);
	free(copie);
	return (0);
}
```

```text
original = "abc", copie = "Xbc"
adresses différentes : oui
copie du vide : "" (allouée, 1 octet)
```

---

## 5. `ft_substr` : extraire une partie

`ft_substr(s, start, len)` : une nouvelle chaîne d'**au plus `len`** caractères, à partir de l'indice `start`.

```c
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

Les cas à bien traiter :

| Cas | Résultat |
|---|---|
| `start >= longueur(s)` | chaîne vide `""` **allouée** (pas `NULL`) |
| `len` dépasse ce qui reste | on **réduit** `len` à `longueur - start` |
| `len == 0` | chaîne vide allouée |
| cas normal | la sous-chaîne |

Pourquoi **réduire `len`** avant `malloc` ? Pour **n'allouer que ce qui est nécessaire** (sinon on alloue trop pour rien, par exemple `len = SIZE_MAX`).

`slen - start` est sûr : à cette ligne, on sait que `start < slen`, donc la soustraction ne peut pas passer sous 0.

```c
// FICHIER: substr_demo.c
#include "libft.h"
#include <stdio.h>

static void	essai(const char *s, unsigned int start, size_t len)
{
	char	*r;

	r = ft_substr(s, start, len);
	if (!r)
	{
		printf("(\"%s\", %u, %zu) -> NULL\n", s, start, len);
		return ;
	}
	printf("(\"%s\", %u, %zu) -> \"%s\"\n", s, start, len, r);
	free(r);
}

int	main(void)
{
	essai("hello world", 6, 5);
	essai("hello world", 0, 5);
	essai("hello world", 6, 100);
	essai("hello world", 20, 5);
	essai("hello world", 3, 0);
	essai("hello", 5, 3);
	return (0);
}
```

```text
("hello world", 6, 5) -> "world"
("hello world", 0, 5) -> "hello"
("hello world", 6, 100) -> "world"
("hello world", 20, 5) -> ""
("hello world", 3, 0) -> ""
("hello", 5, 3) -> ""
```

---

## 6. `ft_strjoin` : concaténer

`ft_strjoin(s1, s2)` : une nouvelle chaîne = `s1` suivie de `s2`. Les deux entrées restent intactes.

```c
char	*ft_strjoin(char const *s1, char const *s2)
{
	char	*res;
	int		i;
	int		j;

	i = 0;
	j = 0;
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

Deux indices :
- **`i`** lit la chaîne source en cours ;
- **`j`** écrit dans `res` et **ne revient jamais à 0** : il avance sur les deux copies.

Entre les deux boucles : **`i = 0`** pour relire `s2` depuis son début (mais **pas** `j = 0`).

```
s1 = "ab"   s2 = "cd"        res (taille 5)
après boucle 1 :  [a][b][ ][ ][ ]   j = 2
i = 0
après boucle 2 :  [a][b][c][d][ ]   j = 4
res[4] = '\0'  :  [a][b][c][d][\0]
```

```c
// FICHIER: strjoin_demo.c
#include "libft.h"
#include <stdio.h>

int	main(void)
{
	char	*r;
	char	*r2;

	r = ft_strjoin("Hello, ", "World!");
	if (!r)
		return (1);
	printf("\"%s\" (longueur %zu)\n", r, ft_strlen(r));
	r2 = ft_strjoin(r, " Bye.");
	free(r);
	if (!r2)
		return (1);
	printf("\"%s\"\n", r2);
	free(r2);
	r = ft_strjoin("", "");
	printf("deux vides : \"%s\"\n", r);
	free(r);
	printf("avec NULL : %s\n", ft_strjoin(NULL, "x") ? "?" : "NULL");
	return (0);
}
```

```text
"Hello, World!" (longueur 13)
"Hello, World! Bye."
deux vides : ""
avec NULL : NULL
```

Remarque importante sur `r2 = ft_strjoin(r, ...)` : après avoir créé le nouveau résultat, on **libère `r`** (l'ancien) pour ne pas fuir. Écrire `r = ft_strjoin(r, "x");` **perd** l'ancienne adresse : fuite mémoire.

---

## 7. `ft_strtrim` : retirer les bords

`ft_strtrim(s1, set)` : copie de `s1` **sans les caractères de `set`** au début et à la fin.

Stratégie : trouver **où commence** le contenu utile (`start`), **où il finit** (`end`), puis **copier `[start, end)`**.

```c
static int	is_set(const char *set, char c)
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

Schéma pour `"xxabcxx"` avec `set = "x"` :

```
indice :  0  1  2  3  4  5  6
          x  x  a  b  c  x  x
                ▲        ▲
              start     end     (end est EXCLU : s1[end - 1] est le dernier à garder)
résultat : [start, end) = a b c
```

Points clés :
- `end` est une borne **exclue** : le dernier caractère à garder est `s1[end - 1]`. C'est pourquoi on teste `s1[end - 1]` et pas `s1[end]` (qui est le `\0`).
- `end > start` empêche de reculer au-delà de `start` : si **toute** la chaîne est dans `set`, `start` rejoint la fin et on renvoie `""`.
- `is_set` est `static` : fonction utilitaire locale au fichier.

```c
// FICHIER: strtrim_demo.c
#include "libft.h"
#include <stdio.h>

static void	essai(const char *s, const char *set)
{
	char	*r;

	r = ft_strtrim(s, set);
	if (!r)
		return ;
	printf("trim(\"%s\", \"%s\") = \"%s\"\n", s, set, r);
	free(r);
}

int	main(void)
{
	essai("xxabcxx", "x");
	essai("  espaces  ", " ");
	essai("  a b  ", " ");
	essai("-+-42-+-", "-+");
	essai("xxxx", "x");
	essai("", "x");
	essai("abc", "");
	essai("abc", "xyz");
	return (0);
}
```

```text
trim("xxabcxx", "x") = "abc"
trim("  espaces  ", " ") = "espaces"
trim("  a b  ", " ") = "a b"
trim("-+-42-+-", "-+") = "42"
trim("xxxx", "x") = ""
trim("", "x") = ""
trim("abc", "") = "abc"
trim("abc", "xyz") = "abc"
```

---

## 8. `ft_split` : découper en mots

`ft_split(s, c)` : coupe `s` à chaque séparateur `c` et renvoie un **tableau de chaînes** terminé par `NULL`.

```
ft_split("  ab c  def ", ' ')  ->  tab ─► [ptr0][ptr1][ptr2][NULL]
                                              │     │     │
                                             "ab"  "c"  "def"
```

C'est la fonction la plus complexe : elle a **deux niveaux** d'allocation. On la découpe en **petites fonctions `static`** :

| Fonction | Rôle |
|---|---|
| `is_sep(c1, c2)` | `c1` est-il le séparateur `c2` ? |
| `count_mots(str, c)` | combien de mots ? (pour dimensionner le tableau) |
| `copy_word(str, c, &i)` | copie **un** mot et fait avancer l'indice `i` de l'appelant |
| `free_tab(tab, k)` | libère les `k` premiers mots puis le tableau |
| `ft_split` | orchestre le tout |

### a) Compter les mots

Un mot **commence** sur un caractère non séparateur dont le précédent est un séparateur (ou début de chaîne) :
```c
if (is_sep(str[i], c) == 0 && (i == 0 || is_sep(str[i - 1], c) != 0))
	count++;
```

### b) Copier un mot et avancer l'indice

`copy_word` reçoit **l'adresse** de l'indice (`size_t *i`). Elle mesure le mot avec `j`, alloue, puis recopie en faisant avancer **`*i` lui-même** (`str[(*i)++]`). À son retour, l'indice de l'appelant est **juste après le mot**.

```
str = "ab c"      i = 0
copy_word → "ab", et *i vaut maintenant 2 (sur l'espace)
```

C'est le procédé pour qu'une fonction **renvoie deux choses** : le mot (par `return`) et la nouvelle position (par le pointeur). Cf. `00-bases-du-c/04-pointeurs.md` §4.

### c) La boucle principale

```c
while (s[i])
{
	while (s[i] && is_sep(s[i], c) != 0)
		i++;                       /* saute les séparateurs */
	if (!s[i])
		break ;                    /* plus de mot : on sort */
	tab[k] = copy_word((char *)s, c, &i);
	if (!tab[k++])
		return (free_tab(tab, k), NULL);
}
tab[k] = 0;
return (tab);
```

### d) Libérer en cas d'échec

Si `copy_word` échoue (`malloc` renvoie `NULL`) au milieu, les mots **déjà alloués** doivent être libérés **avant** de renvoyer `NULL`, sinon on fuit. `free_tab(tab, k)` libère `tab[k-1]`, ..., `tab[0]`, puis `tab`.

Deux détails de `if (!tab[k++])` :
- `k++` s'applique après le test : on teste `tab[k]`, puis `k` augmente ;
- dans le `if`, `k` compte **aussi** la case ratée (qui vaut `NULL`) : `free(NULL)` est sans danger.

`return (free_tab(tab, k), NULL);` utilise l'opérateur virgule : `free_tab` est exécutée, puis `NULL` est renvoyé.

```c
// FICHIER: split_demo.c
#include "libft.h"
#include <stdio.h>

static void	affiche(const char *s, char c)
{
	char	**tab;
	int		i;

	tab = ft_split(s, c);
	if (!tab)
	{
		printf("split(\"%s\") -> NULL\n", s);
		return ;
	}
	printf("split(\"%s\", '%c') :", s, c);
	i = 0;
	while (tab[i])
	{
		printf(" [%s]", tab[i]);
		free(tab[i]);
		i++;
	}
	printf(" (%d mots)\n", i);
	free(tab);
}

int	main(void)
{
	affiche("un deux trois", ' ');
	affiche("  ab c  def ", ' ');
	affiche("", ' ');
	affiche("      ", ' ');
	affiche("mot", ' ');
	affiche("a,b,,c,", ',');
	return (0);
}
```

```text
split("un deux trois", ' ') : [un] [deux] [trois] (3 mots)
split("  ab c  def ", ' ') : [ab] [c] [def] (3 mots)
split("", ' ') : (0 mots)
split("      ", ' ') : (0 mots)
split("mot", ' ') : [mot] (1 mots)
split("a,b,,c,", ',') : [a] [b] [c] (3 mots)
```

Remarque : `tab[i]` est libéré **dans la boucle**, puis `tab` à la fin : c'est l'ordre inverse de la création (les chaînes, puis le tableau).

---

## 9. Vérifier ses fuites

Toute fonction de ce chapitre doit passer sans fuite **même si un `malloc` échoue en route**. Pour le tester, on fait échouer le N-ième `malloc` **à l'intérieur de la fonction** : on compile **uniquement** le fichier testé avec une macro injectée.

**`fail.h`**
```c
#ifndef FAIL_H
# define FAIL_H
# include <stdlib.h>
extern int g_fail_at;
extern int g_calls;
void	*my_malloc(size_t n);
# define malloc(x) my_malloc(x)
#endif
```

**`main.c`** (fichier de test, non rendu)
```c
int g_fail_at = 0;
int g_calls = 0;

#undef malloc
void	*my_malloc(size_t n)
{
	g_calls++;
	if (g_fail_at && g_calls == g_fail_at)
		return (NULL);
	return (malloc(n));
}
/* main : pour n = 1, 2, 3...  g_fail_at = n; g_calls = 0; t = ft_split(...); libérer si t */
```

**Compilation**
```
cc -Wall -Wextra -g -fsanitize=address -include fail.h -c ft_split.c -o ft_split_fail.o
cc -Wall -Wextra -g -fsanitize=address main.c ft_split_fail.o libft.a -I. -o t
./t
```

L'option `-include fail.h` insère `fail.h` au début de `ft_split.c`, donc **ses** `malloc` deviennent des `my_malloc`. Résultat obtenu sur `ft_split("ab cd ef", ' ')` avec le code de cette libft (vérifié, AddressSanitizer actif) :

```text
echec au malloc n°1 : NULL
echec au malloc n°2 : NULL
echec au malloc n°3 : NULL
echec au malloc n°4 : NULL
echec au malloc n°5 : succès (pas atteint)
```

Le `ft_split` fait 4 allocations ici (le tableau, puis 3 mots) : un échec à n'importe laquelle donne `NULL`, et **LeakSanitizer ne signale aucune fuite** : les mots déjà alloués ont bien été libérés par `free_tab`. Le 5ᵉ `malloc` n'existe pas, donc l'appel réussit.

C'est le test à refaire pour `ft_strjoin`, `ft_strtrim`, etc. : **chaque chemin d'échec doit laisser la mémoire propre**.

---

## 10. Les pièges

| Piège | Conséquence |
|---|---|
| Oublier le `+ 1` du `\0` | dépassement de tas d'un octet |
| Oublier `res[len] = '\0'` | chaîne non terminée |
| Ne pas tester le `malloc` | segfault en cas d'échec |
| `count * size` sans contrôle | dépassement : allocation trop petite |
| `start >= len` : renvoyer `NULL` | le sujet attend une chaîne vide |
| `s1 = ft_strjoin(s1, s2);` | perd l'ancien `s1` : fuite |
| `free` seulement du tableau de `ft_split` | les mots fuient |
| Ne pas libérer les mots déjà alloués en cas d'échec | fuite |
| `size_t` qui descend sous 0 dans `free_tab` | utilise `--k` avant de lire |
| Libérer deux fois | double free |

---

## 11. Exercices avec corrigés

1. Écris `char *ft_strndup(const char *s, size_t n)` : copie d'**au plus** `n` caractères.
2. Écris `char *ft_strrev_dup(const char *s)` qui renvoie la chaîne inversée dans une nouvelle zone.
3. Écris `size_t compte_tab(char **tab)` qui compte les chaînes d'un tableau terminé par `NULL`.
4. Écris `char *ft_join3(const char *a, const char *b, const char *c)` en réutilisant `ft_strjoin` **sans fuite**.

```c
// FICHIER: exos_alloc.c
#include "libft.h"
#include <stdio.h>

static char	*ft_strndup(const char *s, size_t n)
{
	size_t	len;
	char	*res;

	len = ft_strlen(s);
	if (len > n)
		len = n;
	res = malloc(len + 1);
	if (!res)
		return (NULL);
	ft_memcpy(res, s, len);
	res[len] = '\0';
	return (res);
}

static char	*rev_dup(const char *s)
{
	size_t	len;
	size_t	i;
	char	*res;

	len = ft_strlen(s);
	res = malloc(len + 1);
	if (!res)
		return (NULL);
	i = 0;
	while (i < len)
	{
		res[i] = s[len - 1 - i];
		i++;
	}
	res[len] = '\0';
	return (res);
}

static size_t	compte_tab(char **tab)
{
	size_t	n;

	n = 0;
	while (tab[n])
		n++;
	return (n);
}

static char	*join3(const char *a, const char *b, const char *c)
{
	char	*tmp;
	char	*res;

	tmp = ft_strjoin(a, b);
	if (!tmp)
		return (NULL);
	res = ft_strjoin(tmp, c);
	free(tmp);
	return (res);
}

int	main(void)
{
	char	*r;
	char	**t;
	size_t	n;
	size_t	i;

	r = ft_strndup("abcdef", 3);
	printf("strndup 3 : \"%s\"\n", r);
	free(r);
	r = ft_strndup("ab", 10);
	printf("strndup 10 : \"%s\"\n", r);
	free(r);
	r = rev_dup("libft");
	printf("rev_dup : \"%s\"\n", r);
	free(r);
	t = ft_split("a b c d", ' ');
	n = compte_tab(t);
	printf("compte_tab : %zu\n", n);
	i = 0;
	while (i < n)
		free(t[i++]);
	free(t);
	r = join3("un", "-deux-", "trois");
	printf("join3 : \"%s\"\n", r);
	free(r);
	return (0);
}
```

```text
strndup 3 : "abc"
strndup 10 : "ab"
rev_dup : "tfbil"
compte_tab : 4
join3 : "un-deux-trois"
```

**Corrigé 4** : le piège est la **zone intermédiaire** `tmp` : après le 2ᵉ `ft_strjoin`, on la libère (`free(tmp)`), sinon elle fuit. Et si le 1ᵉʳ `ft_strjoin` échoue, on renvoie tout de suite `NULL`.
