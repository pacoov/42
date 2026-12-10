# Cours : lire et chercher dans les chaînes

Fonctions concernées : `ft_strlen`, `ft_strchr`, `ft_strrchr`, `ft_strncmp`, `ft_strnstr`.

Prérequis : `00-bases-du-c/05-tableaux-et-chaines.md` et `04-pointeurs.md`.

## Sommaire
1. Rappel : une chaîne, c'est des caractères et un `\0`
2. `ft_strlen` : mesurer
3. Le schéma « parcourir et s'arrêter »
4. `ft_strchr` : chercher un caractère
5. Rendre un pointeur **dans** la chaîne
6. `ft_strrchr` : chercher en partant de la fin
7. `ft_strncmp` : comparer
8. `ft_strnstr` : chercher une sous-chaîne
9. Le rôle du `const`
10. Les pièges
11. Exercices avec corrigés

---

## 1. Rappel : une chaîne, c'est des caractères et un `\0`

```
"hello"  :   h    e    l    l    o   \0
indice   :   0    1    2    3    4    5
```

- La **longueur** est 5 (sans le `\0`).
- La fin est marquée par `'\0'` : toutes les fonctions de ce chapitre **lisent jusqu'à lui**, jamais au-delà.
- Une chaîne est manipulée par l'**adresse de son premier caractère** (`const char *s`).

---

## 2. `ft_strlen` : mesurer

```c
size_t	ft_strlen(const char *str)
{
	size_t	i;

	i = 0;
	while (str[i])
		i++;
	return (i);
}
```

On compte les caractères jusqu'au `\0`. À la sortie de la boucle, `i` est **l'indice du `\0`**, qui est aussi le **nombre** de caractères avant lui.

```c
// FICHIER: strlen_demo.c
#include "libft.h"
#include <stdio.h>

int	main(void)
{
	printf("\"\"            : %zu\n", ft_strlen(""));
	printf("\"a\"           : %zu\n", ft_strlen("a"));
	printf("\"hello\"       : %zu\n", ft_strlen("hello"));
	printf("\"ab\\0cd\"      : %zu (s'arrête au premier \\0)\n", ft_strlen("ab\0cd"));
	printf("sizeof(\"hello\") : %zu (inclut le \\0)\n", sizeof("hello"));
	return (0);
}
```

```text
""            : 0
"a"           : 1
"hello"       : 5
"ab\0cd"      : 2 (s'arrête au premier \0)
sizeof("hello") : 6 (inclut le \0)
```

`ft_strlen` sert de brique à presque toutes les fonctions suivantes (allocation, copie...). Elle est en **O(n)** : elle parcourt toute la chaîne à chaque appel, donc on évite de l'appeler dans la condition d'une boucle (`while (i < ft_strlen(s))` recalcule la longueur à chaque tour).

---

## 3. Le schéma « parcourir et s'arrêter »

Presque toutes ces fonctions suivent ce patron :

```c
i = 0;
while (s[i] && <on n'a pas ce qu'on cherche>)
	i++;
/* ici, on s'est arrêté pour UNE des raisons de la condition */
if (<on a trouvé>)
	return (...);
return (...);
```

Idée clé : la boucle a **plusieurs raisons de s'arrêter** (fin de chaîne, élément trouvé, limite `n` atteinte). Après la boucle, on **teste laquelle** s'est produite.

---

## 4. `ft_strchr` : chercher un caractère

```c
char	*ft_strchr(const char *s, int c)
{
	int	i;

	i = 0;
	while (s[i] && s[i] != (char)c)
		i++;
	if (s[i] == (char)c)
		return ((char *)&s[i]);
	return (NULL);
}
```

Déroulé pour `ft_strchr("hello", 'l')` :

```
i=0 : s[0]='h'  non nul, 'h' != 'l'  -> continue, i=1
i=1 : s[1]='e'  non nul, 'e' != 'l'  -> continue, i=2
i=2 : s[2]='l'  non nul, 'l' == 'l'  -> la boucle s'arrête (2e partie fausse)
s[2] == 'l'  -> on renvoie &s[2]
```

**Pourquoi ce test final `s[i] == (char)c` ?** Parce qu'on peut être sorti de la boucle pour deux raisons :
- on a trouvé `c` (alors `s[i] == c`) ;
- on a atteint le `\0` (alors `s[i] == '\0'`, qui est `!= c` sauf si on cherchait justement `'\0'`).

Ce test traite aussi le cas particulier où l'on cherche `'\0'` : la fonction doit renvoyer un pointeur sur la **fin** de la chaîne (comme le vrai `strchr`).

**Pourquoi `(char)c` ?** `c` est un `int`. Le standard dit de le convertir en `char` avant de comparer. Ça compte quand on passe une valeur > 255 ou négative.

---

## 5. Rendre un pointeur **dans** la chaîne

`ft_strchr` ne renvoie pas une copie : elle renvoie **l'adresse d'un caractère de la chaîne d'origine**. Conséquences :
- le résultat est « le reste de la chaîne à partir de là » ;
- on ne doit **pas** le `free` ;
- on peut calculer la **position** par soustraction : `resultat - s`.

```
 s ──►  h  e  l  l  o  \0
              ▲
              └── ft_strchr(s, 'l') renvoie cette adresse
```

```c
// FICHIER: strchr_demo.c
#include "libft.h"
#include <stdio.h>

int	main(void)
{
	char	*s;
	char	*r;

	s = "hello world";
	r = ft_strchr(s, 'o');
	printf("trouvé \"o\" : reste = \"%s\", position = %ld\n", r, (long)(r - s));
	r = ft_strchr(s, 'z');
	printf("\"z\" : %s\n", r ? "trouvé" : "NULL (absent)");
	r = ft_strchr(s, '\0');
	printf("\"\\0\" : position = %ld (= longueur %zu), contenu = \"%s\"\n",
		(long)(r - s), ft_strlen(s), r);
	return (0);
}
```

```text
trouvé "o" : reste = "o world", position = 4
"z" : NULL (absent)
"\0" : position = 11 (= longueur 11), contenu = ""
```

---

## 6. `ft_strrchr` : chercher en partant de la fin

On veut la **dernière** occurrence : on **part de la fin** et on recule.

```c
char	*ft_strrchr(const char *s, int c)
{
	int	i;

	i = ft_strlen(s);
	while (i >= 0 && s[i] != (char)c)
		i--;
	if (i >= 0)
		return ((char *)&s[i]);
	return (NULL);
}
```

Détails importants :
- `i` démarre à `ft_strlen(s)`, c'est-à-dire **sur le `\0`**. Ça permet de retrouver `c == '\0'`.
- `i >= 0` d'abord dans la condition : on s'arrête avant de lire `s[-1]`.
- `i` est un **`int`** (signé) et pas un `size_t` : avec un `size_t`, `i >= 0` serait **toujours vrai** (voir `00-bases-du-c/01-les-types.md` §2) et `i--` sous 0 donnerait un énorme nombre : boucle infinie, lecture hors zone.
- Après la boucle : `i >= 0` veut dire « trouvé », `i == -1` veut dire « pas trouvé ».

Déroulé pour `ft_strrchr("abcb", 'b')` :
```
i = 4 : s[4] = '\0' != 'b' -> i = 3
i = 3 : s[3] = 'b'  == 'b' -> stop
renvoie &s[3]   (la DERNIÈRE b)
```

```c
// FICHIER: strrchr_demo.c
#include "libft.h"
#include <stdio.h>

int	main(void)
{
	char	*chemin;
	char	*r;

	chemin = "dossier/sous/fichier.txt";
	r = ft_strrchr(chemin, '/');
	printf("dernier / : \"%s\"\n", r + 1);
	r = ft_strrchr(chemin, '.');
	printf("extension : \"%s\"\n", r + 1);
	r = ft_strchr(chemin, '/');
	printf("premier / : reste \"%s\"\n", r + 1);
	printf("absent    : %s\n", ft_strrchr(chemin, '#') ? "trouvé" : "NULL");
	return (0);
}
```

```text
dernier / : "fichier.txt"
extension : "txt"
premier / : reste "sous/fichier.txt"
absent    : NULL
```

C'est exactement comme ça qu'on extrait un **nom de fichier** ou une **extension**.

---

## 7. `ft_strncmp` : comparer

```c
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

Comparaison **lexicographique** (comme un dictionnaire), **caractère par caractère** :
- au premier caractère **différent**, on renvoie `s1[i] - s2[i]` : **négatif** si `s1` est avant `s2`, **positif** si après ;
- si **tout est égal** jusqu'à `n` caractères (ou jusqu'à la fin des deux), on renvoie **0**.

Le test `s1[i] || s2[i]` : continue tant qu'**au moins une** des chaînes n'est pas finie. Si une chaîne est plus courte, son `\0` (valeur 0) est comparé au caractère de l'autre, et c'est elle qui est « plus petite ».

Pourquoi `unsigned char` ? Pour comparer des **octets de 0 à 255** : sinon un caractère ≥ 128 serait négatif et passerait avant tous les autres.

Ne compare **jamais** des chaînes avec `==` (adresses).

```c
// FICHIER: strncmp_demo.c
#include "libft.h"
#include <stdio.h>

int	main(void)
{
	printf("(\"abc\", \"abc\", 3) = %d\n", ft_strncmp("abc", "abc", 3));
	printf("(\"abc\", \"abd\", 3) = %d\n", ft_strncmp("abc", "abd", 3));
	printf("(\"abd\", \"abc\", 3) = %d\n", ft_strncmp("abd", "abc", 3));
	printf("(\"abc\", \"abd\", 2) = %d (on ne regarde que 2 caractères)\n", ft_strncmp("abc", "abd", 2));
	printf("(\"abc\", \"abcdef\", 6) = %d (la plus courte est plus petite)\n", ft_strncmp("abc", "abcdef", 6));
	printf("(\"\", \"\", 5) = %d\n", ft_strncmp("", "", 5));
	printf("(\"a\", \"b\", 0) = %d (n = 0 : rien à comparer)\n", ft_strncmp("a", "b", 0));
	printf("(\"\\xe9\", \"a\", 1) = %d (octet 233 contre 97)\n", ft_strncmp("\xe9", "a", 1));
	return (0);
}
```

```text
("abc", "abc", 3) = 0
("abc", "abd", 3) = -1
("abd", "abc", 3) = 1
("abc", "abd", 2) = 0 (on ne regarde que 2 caractères)
("abc", "abcdef", 6) = -100 (la plus courte est plus petite)
("", "", 5) = 0
("a", "b", 0) = 0 (n = 0 : rien à comparer)
("\xe9", "a", 1) = 136 (octet 233 contre 97)
```

Usage typique : tester un **préfixe** (`ft_strncmp(ligne, "cd ", 3) == 0`) ou savoir si deux chaînes sont égales (`ft_strncmp(a, b, ft_strlen(a) + 1) == 0`).

---

## 8. `ft_strnstr` : chercher une sous-chaîne

On cherche l'**aiguille** `s2` dans la **botte de foin** `s1`, **sans dépasser `n` caractères** de `s1`.

```c
char	*ft_strnstr(const char *s1, const char *s2, size_t n)
{
	size_t	i;
	size_t	j;

	if (s2[0] == '\0')
		return ((char *)s1);
	i = 0;
	while (i < n && s1[i])
	{
		j = 0;
		while (i + j < n && s1[i + j] && s1[i + j] == s2[j])
			j++;
		if (s2[j] == '\0')
			return ((char *)&s1[i]);
		i++;
	}
	return (NULL);
}
```

Principe : **deux boucles imbriquées**.
- `i` : la position de départ dans `s1` (on essaie chaque position) ;
- `j` : on avance tant que `s1[i + j] == s2[j]`.
- Si `j` atteint la fin de `s2` (`s2[j] == '\0'`), **tous** les caractères de l'aiguille ont correspondu : trouvé à la position `i`.
- Sinon on **décale d'un cran** (`i++`) et on recommence (`j` repart de 0).

Schéma : cherche `"wor"` dans `"hello world"`.
```
i=0  hello world          i=5   hello world
     wor ✗                       wor ✗   (' ' != 'w')
i=1   ...                  i=6   hello world
                                       wor ✓✓✓  -> s2[3] = '\0'  -> trouvé en 6
```

Points délicats :
- **Aiguille vide** : par convention on renvoie `s1`.
- **Limite `n`** : on teste `i + j < n` (la **position réelle**), pas seulement `i < n`. Sinon, une occurrence qui commence avant `n` mais dépasse `n` serait acceptée à tort.
- `s1[i + j]` vérifie qu'on ne lit pas au-delà de la fin de `s1`.

```c
// FICHIER: strnstr_demo.c
#include "libft.h"
#include <stdio.h>

static void	cherche(const char *meule, const char *aiguille, size_t n)
{
	char	*r;

	r = ft_strnstr(meule, aiguille, n);
	if (r)
		printf("(\"%s\", \"%s\", %zu) -> position %ld\n", meule, aiguille, n, (long)(r - meule));
	else
		printf("(\"%s\", \"%s\", %zu) -> NULL\n", meule, aiguille, n);
}

int	main(void)
{
	cherche("hello world", "wor", 11);
	cherche("hello world", "wor", 8);
	cherche("hello world", "wor", 9);
	cherche("hello world", "", 3);
	cherche("hello", "hello world", 20);
	cherche("aaab", "aab", 4);
	cherche("abc", "c", 0);
	return (0);
}
```

```text
("hello world", "wor", 11) -> position 6
("hello world", "wor", 8) -> NULL
("hello world", "wor", 9) -> position 6
("hello world", "", 3) -> position 0
("hello", "hello world", 20) -> NULL
("aaab", "aab", 4) -> position 1
("abc", "c", 0) -> NULL
```

Lis bien : avec `n = 8`, l'aiguille commencerait à 6 mais finirait à 8, donc **dépasse** la limite : `NULL`. Avec `n = 9`, elle tient exactement : trouvée.

Cas `"aaab"` / `"aab"` : en `i = 0`, `j` monte à 2 (`a`, `a`) puis échoue sur `'a' != 'b'` ; on ne s'arrête pas, on **réessaie** en `i = 1` : trouvé. C'est l'intérêt de recommencer à `j = 0` à chaque `i`.

---

## 9. Le rôle du `const`

Ces fonctions **lisent** les chaînes sans les modifier, donc leurs paramètres sont `const char *`. Mais `ft_strchr`, `ft_strrchr`, `ft_strnstr` **renvoient** un `char *` (non `const`), pour respecter la signature de la vraie libc. D'où le cast `(char *)` qui retire le `const` : c'est l'équivalent d'un « je prends la responsabilité ».

Conséquence pratique : **ne modifie pas** le résultat si la chaîne d'origine est un littéral (en lecture seule).

---

## 10. Les pièges

| Piège | Pourquoi | Où |
|---|---|---|
| Boucle `while (i >= 0)` avec `size_t` | toujours vrai : boucle infinie | `ft_strrchr` |
| Oublier de gérer `c == '\0'` | `strchr(s, 0)` doit renvoyer la fin | `ft_strchr`, `ft_strrchr` |
| Comparer des `char` signés | octets ≥ 128 négatifs | `ft_strncmp` |
| Lire `s1[i + j]` sans vérifier `n` | trouve une occurrence qui dépasse | `ft_strnstr` |
| Ne pas remettre `j = 0` | l'essai suivant démarre au milieu de l'aiguille | `ft_strnstr` |
| Appeler `ft_strlen` dans la condition d'une boucle | recalcul à chaque tour : O(n²) | partout |
| `NULL` en entrée | segfault (comme la libc) | partout |
| `free` du résultat de `ft_strchr` | ce n'est pas le début d'une allocation | |

---

## 11. Exercices avec corrigés

1. Écris `size_t compte_char(const char *s, char c)` : nombre d'occurrences de `c` (sans `strchr`).
2. Écris `char *dernier_mot(const char *s)` qui renvoie un pointeur vers le début du dernier mot (mots séparés par des espaces ; ne gère pas les espaces finaux).
3. Écris `int commence_par(const char *s, const char *prefixe)` avec `ft_strncmp`.
4. Écris `int termine_par(const char *s, const char *suffixe)`.
5. Que renvoie `ft_strnstr("abc", "abc", 2)` ? Pourquoi ?

```c
// FICHIER: exos_chaines2.c
#include "libft.h"
#include <stdio.h>

static size_t	compte_char(const char *s, char c)
{
	size_t	i;
	size_t	n;

	i = 0;
	n = 0;
	while (s[i])
	{
		if (s[i] == c)
			n++;
		i++;
	}
	return (n);
}

static char	*dernier_mot(const char *s)
{
	char	*r;

	r = ft_strrchr(s, ' ');
	if (!r)
		return ((char *)s);
	return (r + 1);
}

static int	commence_par(const char *s, const char *prefixe)
{
	return (ft_strncmp(s, prefixe, ft_strlen(prefixe)) == 0);
}

static int	termine_par(const char *s, const char *suffixe)
{
	size_t	ls;
	size_t	lf;

	ls = ft_strlen(s);
	lf = ft_strlen(suffixe);
	if (lf > ls)
		return (0);
	return (ft_strncmp(s + (ls - lf), suffixe, lf) == 0);
}

int	main(void)
{
	printf("compte 'a' dans banane : %zu\n", compte_char("banane", 'a'));
	printf("dernier mot : \"%s\"\n", dernier_mot("un deux trois"));
	printf("dernier mot (un seul) : \"%s\"\n", dernier_mot("seul"));
	printf("commence_par(\"libft.c\", \"lib\") = %d\n", commence_par("libft.c", "lib"));
	printf("commence_par(\"libft.c\", \"ft\")  = %d\n", commence_par("libft.c", "ft"));
	printf("termine_par(\"libft.c\", \".c\")  = %d\n", termine_par("libft.c", ".c"));
	printf("termine_par(\"c\", \"libft.c\")   = %d\n", termine_par("c", "libft.c"));
	printf("ft_strnstr(\"abc\", \"abc\", 2) = %s\n", ft_strnstr("abc", "abc", 2) ? "trouvé" : "NULL");
	return (0);
}
```

```text
compte 'a' dans banane : 2
dernier mot : "trois"
dernier mot (un seul) : "seul"
commence_par("libft.c", "lib") = 1
commence_par("libft.c", "ft")  = 0
termine_par("libft.c", ".c")  = 1
termine_par("c", "libft.c")   = 0
ft_strnstr("abc", "abc", 2) = NULL
```

**Corrigé 5** : `NULL`. L'aiguille a 3 caractères mais on n'a le droit de regarder que les 2 premiers de la botte : elle ne peut pas être entièrement trouvée.
