# Tableaux et chaînes de caractères

## Sommaire
1. Les tableaux
2. Tableau et pointeur : proches mais différents
3. Une chaîne est un tableau de `char` terminé par `\0`
4. Littéral de chaîne : en lecture seule
5. Longueur et taille
6. Parcourir une chaîne
7. Copier, comparer, concaténer à la main
8. Les erreurs classiques
9. Tableau de chaînes (`char **`)
10. Exercices

---

## 1. Les tableaux

Un tableau est une suite de cases **contiguës** du même type :

```c
int	tab[4];          /* 4 entiers, indices 0 à 3 */
```

- Les indices commencent à **0** : le dernier est `taille - 1`.
- Hors limites (`tab[4]`), le C ne vérifie rien : c'est un comportement indéfini.
- On peut initialiser à la déclaration : `int tab[3] = {1, 2, 3};` (interdit par la Norme 42 : on assigne ensuite).

```c
// FICHIER: tableau_base.c
#include <stdio.h>

int	main(void)
{
	int	tab[4];
	int	i;

	i = 0;
	while (i < 4)
	{
		tab[i] = (i + 1) * 10;
		i++;
	}
	i = 0;
	while (i < 4)
	{
		printf("tab[%d] = %d\n", i, tab[i]);
		i++;
	}
	printf("taille totale : %zu octets, un élément : %zu, nombre : %zu\n",
		sizeof(tab), sizeof(tab[0]), sizeof(tab) / sizeof(tab[0]));
	return (0);
}
```

```text
tab[0] = 10
tab[1] = 20
tab[2] = 30
tab[3] = 40
taille totale : 16 octets, un élément : 4, nombre : 4
```

`sizeof(tab) / sizeof(tab[0])` calcule le nombre d'éléments, **mais seulement sur un vrai tableau**, pas sur un pointeur (§2).

---

## 2. Tableau et pointeur : proches mais différents

Dans la plupart des expressions, le nom d'un tableau est **converti en l'adresse de son premier élément**. C'est pourquoi on peut passer un tableau à une fonction qui attend un pointeur : `ft_strlen(tab)`.

Mais ce n'est pas la même chose :

| | `char t[6] = "hello";` | `char *p = "hello";` |
|---|---|---|
| Nature | un tableau de 6 octets **dans la pile** | un pointeur (8 octets) vers un texte en lecture seule |
| `sizeof` | 6 | 8 |
| Modifier `t[0]` | possible | **interdit** (plante) |
| Réaffecter | impossible (`t = ...`) | possible (`p = ...`) |

Quand on passe un tableau à une fonction, elle reçoit **juste un pointeur**, sans la taille : `sizeof` y donnerait 8. C'est pourquoi les fonctions de la libft reçoivent toujours aussi un `n` ou lisent jusqu'à `'\0'`.

---

## 3. Une chaîne est un tableau de `char` terminé par `\0`

Il n'existe **pas de type chaîne** en C. Une chaîne est une suite de caractères terminée par le caractère **`'\0'`** (valeur 0).

```
"abc"  ──►  indice :   0     1     2     3
                      'a'   'b'   'c'   '\0'
                       97    98    99     0
```

- La **longueur** (ce que renvoie `ft_strlen`) est 3.
- La **taille** en mémoire est 4 (`longueur + 1`) : d'où tous les `+ 1` des `malloc`.
- Sans le `\0`, les fonctions ne savent pas où s'arrêter et lisent n'importe quoi.
- `'\0'` (caractère de valeur 0) ≠ `'0'` (le chiffre, valeur 48) ≠ `NULL` (pointeur nul) ≠ `""` (chaîne vide : un seul octet `\0`).

```c
// FICHIER: chaine_zero.c
#include <stdio.h>

int	main(void)
{
	char	t[4];
	int		i;

	t[0] = 'a';
	t[1] = 'b';
	t[2] = 'c';
	t[3] = '\0';
	printf("chaîne : \"%s\"\n", t);
	t[1] = '\0';
	printf("après t[1] = '\\0' : \"%s\" (la chaîne est coupée là)\n", t);
	i = 0;
	while (i < 4)
	{
		printf("t[%d] = %d\n", i, t[i]);
		i++;
	}
	printf("'\\0' = %d, '0' = %d\n", '\0', '0');
	return (0);
}
```

```text
chaîne : "abc"
après t[1] = '\0' : "a" (la chaîne est coupée là)
t[0] = 97
t[1] = 0
t[2] = 99
t[3] = 0
'\0' = 0, '0' = 48
```

Mettre un `'\0'` au milieu d'un buffer **raccourcit** la chaîne : les fonctions s'arrêtent à ce premier `\0`. C'est ce que fait `ft_strlcpy` quand il tronque.

---

## 4. Littéral de chaîne : en lecture seule

`"hello"` écrit dans le code est un **littéral**, stocké dans une zone de la mémoire **en lecture seule**. On le pointe avec `const char *` :

```c
const char	*s = "hello";    /* lecture seule : s[0] = 'H'; est interdit */
char		t[] = "hello";   /* copie modifiable dans la pile */
```

Modifier un littéral via un `char *` compile mais **plante** à l'exécution (*segmentation fault*). Pour une chaîne modifiable : un tableau local (`char t[6]`), ou une copie sur le tas (`ft_strdup`).

---

## 5. Longueur et taille

| Notion | Valeur pour `"abc"` | Comment l'obtenir |
|---|---|---|
| longueur | 3 | `ft_strlen("abc")` |
| taille mémoire | 4 | `ft_strlen(...) + 1` |
| `sizeof` d'un littéral | 4 | `sizeof("abc")` (c'est un vrai tableau) |
| `sizeof` d'un pointeur | 8 | `sizeof(p)` avec `char *p` |

---

## 6. Parcourir une chaîne

Le schéma de base (à connaître par cœur) :

```c
i = 0;
while (s[i])
{
	/* travail sur s[i] */
	i++;
}
/* ici s[i] == '\0' */
```

Variantes :

| But | Code |
|---|---|
| Trouver la fin | `while (s[i]) i++;` |
| S'arrêter sur un caractère | `while (s[i] && s[i] != c) i++;` |
| Parcourir à l'envers | `i = ft_strlen(s); while (i > 0) { i--; ... }` |
| Parcourir avec un pointeur | `while (*s) { ... s++; }` |

Après une recherche, on **teste la cause d'arrêt** : on s'est arrêté parce qu'on a trouvé, ou parce que la chaîne est finie ?

```c
while (s[i] && s[i] != (char)c)
	i++;
if (s[i] == (char)c)      /* trouvé (ou c == '\0') */
	return ((char *)&s[i]);
return (NULL);
```

---

## 7. Copier, comparer, concaténer à la main

Rien de magique : ce sont des boucles sur des indices.

```c
// FICHIER: chaine_main.c
#include <stdio.h>

static void	copie(char *dst, const char *src)
{
	int	i;

	i = 0;
	while (src[i])
	{
		dst[i] = src[i];
		i++;
	}
	dst[i] = '\0';
}

static int	compare(const char *a, const char *b)
{
	int	i;

	i = 0;
	while (a[i] && a[i] == b[i])
		i++;
	return ((unsigned char)a[i] - (unsigned char)b[i]);
}

static void	concat(char *dst, const char *src)
{
	int	i;
	int	j;

	i = 0;
	while (dst[i])
		i++;
	j = 0;
	while (src[j])
	{
		dst[i + j] = src[j];
		j++;
	}
	dst[i + j] = '\0';
}

int	main(void)
{
	char	buf[20];

	copie(buf, "Hello");
	printf("copie   : \"%s\"\n", buf);
	concat(buf, " World");
	printf("concat  : \"%s\"\n", buf);
	printf("compare(\"abc\", \"abd\") = %d\n", compare("abc", "abd"));
	printf("compare(\"abc\", \"abc\") = %d\n", compare("abc", "abc"));
	printf("compare(\"b\", \"a\")     = %d\n", compare("b", "a"));
	return (0);
}
```

```text
copie   : "Hello"
concat  : "Hello World"
compare("abc", "abd") = -1
compare("abc", "abc") = 0
compare("b", "a")     = 1
```

**Deux choses à vérifier à chaque copie** : (1) la destination est-elle **assez grande** (longueur + 1) ? (2) la chaîne résultat est-elle **terminée** par `\0` ?

Et ne **jamais** comparer deux chaînes avec `==` : `a == b` compare les **adresses**, pas le contenu.

---

## 8. Les erreurs classiques

| Erreur | Cause | Conséquence |
|---|---|---|
| Oublier le `\0` | buffer trop petit (`n` au lieu de `n + 1`) | dépassement, lecture hors zone |
| `s1 == s2` pour comparer | compare des adresses | résultat faux |
| Modifier un littéral | `char *p = "abc"; p[0] = 'x';` | segfault |
| `strlen(NULL)` | pas de test `NULL` | segfault |
| Écrire dans une chaîne `const` | | erreur de compilation (bien) |
| Off-by-one | `i <= n` au lieu de `i < n` | écrit une case de trop |
| Indice négatif sur `size_t` | `i--` sous 0 | indice énorme |

---

## 9. Tableau de chaînes (`char **`)

`argv` dans `main(int argc, char **argv)` et le résultat de `ft_split` sont des tableaux de chaînes.

```
tab[0] ──► "ab"
tab[1] ──► "c"
tab[2] ──► "def"
tab[3] ==  NULL        (marqueur de fin)
```

- `tab[i]` : la chaîne numéro `i` (un `char *`).
- `tab[i][j]` : le caractère `j` de la chaîne `i`.
- Parcours : `while (tab[i]) { ...; i++; }`.

```c
// FICHIER: tab_chaines.c
#include <stdio.h>

int	main(void)
{
	char	*tab[4];
	int		i;
	int		j;

	tab[0] = "ab";
	tab[1] = "c";
	tab[2] = "def";
	tab[3] = NULL;
	i = 0;
	while (tab[i])
	{
		printf("mot %d : ", i);
		j = 0;
		while (tab[i][j])
		{
			printf("[%c]", tab[i][j]);
			j++;
		}
		printf("\n");
		i++;
	}
	return (0);
}
```

```text
mot 0 : [a][b]
mot 1 : [c]
mot 2 : [d][e][f]
```

---

## 10. Exercices

1. Écris `void inverse(char *s)` qui retourne la chaîne sur place (`"abc"` → `"cba"`) sur un buffer modifiable.
2. Écris `int compte_mots(const char *s)` qui compte les mots séparés par des espaces.
3. Pourquoi `char *p = "abc"; p[0] = 'x';` plante-t-il, et comment corriger ?

```c
// FICHIER: exos_chaines.c
#include <stdio.h>
#include <string.h>

static void	inverse(char *s)
{
	size_t	debut;
	size_t	fin;
	char	tmp;

	if (!*s)
		return ;
	debut = 0;
	fin = strlen(s) - 1;
	while (debut < fin)
	{
		tmp = s[debut];
		s[debut] = s[fin];
		s[fin] = tmp;
		debut++;
		fin--;
	}
}

static int	compte_mots(const char *s)
{
	int	i;
	int	n;

	i = 0;
	n = 0;
	while (s[i])
	{
		if (s[i] != ' ' && (i == 0 || s[i - 1] == ' '))
			n++;
		i++;
	}
	return (n);
}

int	main(void)
{
	char	buf[10];

	strcpy(buf, "abcd");
	inverse(buf);
	printf("inverse : \"%s\"\n", buf);
	printf("mots : %d\n", compte_mots("  un  deux trois "));
	printf("mots : %d\n", compte_mots(""));
	return (0);
}
```

```text
inverse : "dcba"
mots : 3
mots : 0
```

**Corrigé 3** : `"abc"` est un littéral en lecture seule. Corrections : `char p[] = "abc";` (copie modifiable dans la pile), ou `p = ft_strdup("abc");` (copie sur le tas, à libérer).

Dans `inverse`, le test `if (!*s)` protège la chaîne vide : sans lui, `strlen(s) - 1` vaudrait la valeur maximale d'un `size_t`.
