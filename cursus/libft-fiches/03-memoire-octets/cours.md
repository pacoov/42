# Cours : la mémoire, octet par octet

Fonctions concernées : `ft_memset`, `ft_bzero`, `ft_memcpy`, `ft_memmove`, `ft_memchr`, `ft_memcmp`.

Prérequis : `00-bases-du-c/04-pointeurs.md` (surtout `void *` et les casts).

## Sommaire
1. Des octets, pas des chaînes
2. Pourquoi `void *` ?
3. Le cast pour lire octet par octet
4. `ft_memset` et `ft_bzero` : remplir
5. `ft_memcpy` : copier
6. Le chevauchement : le problème
7. `ft_memmove` : la solution
8. `ft_memchr` : chercher un octet
9. `ft_memcmp` : comparer
10. Différences avec les fonctions `str*`
11. Les pièges
12. Exercices avec corrigés

---

## 1. Des octets, pas des chaînes

Les fonctions `ft_str*` s'arrêtent au `\0`. Les fonctions `ft_mem*` **ignorent complètement le `\0`** : elles travaillent sur **exactement `n` octets** que tu leur indiques.

Ce sont les fonctions pour manipuler **n'importe quelle donnée** : un tableau d'entiers, une structure, une image, un morceau de fichier.

| | `str*` | `mem*` |
|---|---|---|
| Quand s'arrêter | au `\0` | après `n` octets |
| Contenu | des caractères | n'importe quels octets (le `0` n'est qu'une valeur) |
| Paramètre de taille | parfois | toujours (`n` octets) |

---

## 2. Pourquoi `void *` ?

Une fonction qui copie de la mémoire doit marcher pour des `int`, des `char`, des structures... Un pointeur `void *` signifie « une adresse, peu importe de quoi ». Tu peux lui passer un `int *`, un `char *`, un `t_list *` sans cast.

Contrepartie : le compilateur ne sait pas **quelle taille** a l'élément pointé. On ne peut donc ni écrire `dst[i]`, ni `*dst`, ni `dst + 1`. Il faut d'abord **choisir une vue**.

```c
void	*dst;
dst[0] = 'a';           /* ERREUR : void * ne s'indexe pas */
((char *)dst)[0] = 'a'; /* OK : on regarde dst comme une suite de char */
```

---

## 3. Le cast pour lire octet par octet

`(char *)dst` : « considère cette adresse comme celle d'un tableau d'octets ». On peut alors écrire `((char *)dst)[i]`.

**`char` ou `unsigned char` ?**
- pour **écrire** ou **copier**, c'est indifférent (`ft_memcpy`, `ft_memset`, `ft_memmove`) ;
- pour **comparer ou lire une valeur**, utilise **`unsigned char`** : on veut des valeurs 0 à 255, pas des négatives (`ft_memchr`, `ft_memcmp`).

Schéma d'une zone de 4 `int` vue comme des octets (machine petit-boutiste) :

```
int tab[4] = {1, 2, 3, 4}

  tab[0]        tab[1]        tab[2]        tab[3]
 01 00 00 00 | 02 00 00 00 | 03 00 00 00 | 04 00 00 00     <- 16 octets
```

```c
// FICHIER: vue_octets.c
#include "libft.h"
#include <stdio.h>

int	main(void)
{
	int				tab[4];
	unsigned char	*o;
	size_t			i;

	tab[0] = 1;
	tab[1] = 2;
	tab[2] = 3;
	tab[3] = 4;
	o = (unsigned char *)tab;
	i = 0;
	while (i < sizeof(tab))
	{
		printf("%02x ", o[i]);
		if (i % 4 == 3)
			printf("| ");
		i++;
	}
	printf("\n(%zu octets pour 4 int)\n", sizeof(tab));
	return (0);
}
```

```text
01 00 00 00 | 02 00 00 00 | 03 00 00 00 | 04 00 00 00 | 
(16 octets pour 4 int)
```

---

## 4. `ft_memset` et `ft_bzero` : remplir

```c
void	*ft_memset(void *s, int c, size_t n)
{
	size_t	i;

	i = 0;
	while (i < n)
	{
		((char *)s)[i] = c;
		i++;
	}
	return (s);
}
```

Écrit la valeur `c` dans **chacun des `n` octets**. Renvoie `s` (le début) pour pouvoir enchaîner.

`ft_bzero(s, n)` est `ft_memset(s, 0, n)` sans valeur de retour : **met à zéro**.

**Piège** : `memset` remplit **octet par octet**. `ft_memset(tab, 1, 4 * sizeof(int))` donne à chaque octet la valeur 1, donc à chaque `int` la valeur `0x01010101` = 16 843 009, **pas 1**. Seul `0` (et `-1`, `0xFF` partout) donnent un résultat « logique » sur des `int`.

```c
// FICHIER: memset_demo.c
#include "libft.h"
#include <stdio.h>

int	main(void)
{
	char	buf[8];
	int		tab[3];
	size_t	i;

	ft_memset(buf, 'x', 7);
	buf[7] = '\0';
	printf("buf = \"%s\"\n", buf);
	ft_bzero(buf, 3);
	printf("après ft_bzero(buf, 3) : buf[0] = %d, buf[3] = '%c'\n", buf[0], buf[3]);
	ft_memset(tab, 0, sizeof(tab));
	printf("tab remis à zéro : %d %d %d\n", tab[0], tab[1], tab[2]);
	ft_memset(tab, 1, sizeof(tab));
	printf("memset à 1 : %d (et non 1 !)\n", tab[0]);
	i = 0;
	while (i < 3)
		tab[i++] = 7;
	printf("la bonne façon pour 7 : %d %d %d\n", tab[0], tab[1], tab[2]);
	return (0);
}
```

```text
buf = "xxxxxxx"
après ft_bzero(buf, 3) : buf[0] = 0, buf[3] = 'x'
tab remis à zéro : 0 0 0
memset à 1 : 16843009 (et non 1 !)
la bonne façon pour 7 : 7 7 7
```

`n = 0` : ne fait rien. `ft_calloc` utilise `ft_bzero` pour mettre à zéro la zone qu'elle vient d'allouer.

---

## 5. `ft_memcpy` : copier

```c
void	*ft_memcpy(void *dst, const void *src, size_t n)
{
	size_t	i;

	i = 0;
	while (i < n)
	{
		((char *)dst)[i] = ((char *)src)[i];
		i++;
	}
	return (dst);
}
```

Copie `n` octets de `src` vers `dst`, **de gauche à droite**. `src` est `const` : on ne la modifie pas. Renvoie `dst`.

Conditions à respecter **par l'appelant** :
- `dst` doit avoir **au moins `n` octets** disponibles ;
- les zones ne doivent **pas se chevaucher** (sinon : `ft_memmove`).

```c
// FICHIER: memcpy_demo.c
#include "libft.h"
#include <stdio.h>

typedef struct s_pt
{
	int	x;
	int	y;
}	t_pt;

int	main(void)
{
	char	src[6];
	char	dst[6];
	int		a[3];
	int		b[3];
	t_pt	p;
	t_pt	q;

	ft_memcpy(src, "hello", 6);
	ft_memcpy(dst, src, 6);
	printf("copie de chaîne : \"%s\"\n", dst);
	a[0] = 10;
	a[1] = 20;
	a[2] = 30;
	ft_memcpy(b, a, sizeof(a));
	printf("copie d'entiers : %d %d %d\n", b[0], b[1], b[2]);
	p.x = 3;
	p.y = 4;
	ft_memcpy(&q, &p, sizeof(t_pt));
	printf("copie de structure : (%d, %d)\n", q.x, q.y);
	return (0);
}
```

```text
copie de chaîne : "hello"
copie d'entiers : 10 20 30
copie de structure : (3, 4)
```

Remarque : on copie **`sizeof(a)`** octets (12), pas 3. `n` est toujours un nombre **d'octets**, jamais un nombre d'éléments.

---

## 6. Le chevauchement : le problème

Quand `dst` et `src` désignent **des zones qui se recouvrent**, une copie naïve **écrase des octets avant de les avoir lus**.

Cas : on veut décaler « ABCDEF » de 2 vers la droite pour obtenir « ??ABCD ».

```
indice :   0  1  2  3  4  5
avant  :   A  B  C  D  E  F
```
`dst = s + 2`, `src = s`, `n = 4`.

**Copie de gauche à droite (mauvaise)** :
```
dst[0] = src[0]  : s[2] = s[0] = A    ->  A B A D E F      (C est écrasé !)
dst[1] = src[1]  : s[3] = s[1] = B    ->  A B A B E F
dst[2] = src[2]  : s[4] = s[2] = A  ← lit le A recopié, pas le C d'origine
dst[3] = src[3]  : s[5] = s[3] = B
résultat : A B A B A B       ✗ (attendu : A B A B C D)
```

**Copie de droite à gauche (bonne)** :
```
dst[3] = src[3]  : s[5] = s[3] = D    ->  A B C D E D
dst[2] = src[2]  : s[4] = s[2] = C    ->  A B C D C D
dst[1] = src[1]  : s[3] = s[1] = B    ->  A B C B C D
dst[0] = src[0]  : s[2] = s[0] = A    ->  A B A B C D      ✓
```

---

## 7. `ft_memmove` : la solution

La règle : 
- **si `dst > src`** (la destination est « après » la source) : copier **de la fin vers le début** ;
- **sinon** : copier **du début vers la fin** (comme `memcpy`).

```c
void	*ft_memmove(void *dst, const void *src, size_t n)
{
	size_t	i;

	i = 0;
	if ((char *)dst > (char *)src)
	{
		while (n > 0)
		{
			n--;
			((char *)dst)[n] = ((char *)src)[n];
		}
	}
	else
	{
		while (i < n)
		{
			((char *)dst)[i] = ((char *)src)[i];
			i++;
		}
	}
	return (dst);
}
```

La boucle à l'envers : on **décrémente `n` avant d'indexer**. Si on commençait à `n` et qu'on faisait `n--` après, on accéderait à `[n]` (une case de trop) ; et avec un `size_t`, `while (i >= 0)` serait infini. Avec `while (n > 0) { n--; ...}`, les indices valent `n-1, n-2, ..., 0` : correct et sûr.

```c
// FICHIER: memmove_demo.c
#include "libft.h"
#include <stdio.h>
#include <string.h>

int	main(void)
{
	char	a[7];
	char	b[7];
	char	c[7];

	strcpy(a, "ABCDEF");
	strcpy(b, "ABCDEF");
	strcpy(c, "ABCDEF");
	ft_memmove(a + 2, a, 4);
	printf("memmove vers la droite (a+2 <- a, 4) : %s\n", a);
	strcpy(a, "ABCDEF");
	ft_memmove(a, a + 2, 4);
	printf("memmove vers la gauche (a <- a+2, 4) : %s\n", a);
	memmove(b + 2, b, 4);
	printf("memmove de la libc, vers la droite   : %s\n", b);
	ft_memmove(c, c, 6);
	printf("même zone, rien ne change            : %s\n", c);
	return (0);
}
```

```text
memmove vers la droite (a+2 <- a, 4) : ABABCD
memmove vers la gauche (a <- a+2, 4) : CDEFEF
memmove de la libc, vers la droite   : ABABCD
même zone, rien ne change            : ABCDEF
```

On a aussi comparé avec la vraie `memmove`. Pour les tests, **toujours comparer** à la libc.

Attention : comparer deux adresses avec `>` n'est pas strictement garanti par le standard si elles viennent de zones différentes, mais fonctionne en pratique, et c'est ce qu'on attend de la libft.

---

## 8. `ft_memchr` : chercher un octet

```c
void	*ft_memchr(const void *s, int c, size_t n)
{
	size_t	i;

	i = 0;
	while (i < n)
	{
		if (((unsigned char *)s)[i] == (unsigned char)c)
			return ((void *)&((unsigned char *)s)[i]);
		i++;
	}
	return (NULL);
}
```

Comme `ft_strchr`, mais :
- **limite `n`** au lieu du `\0` : on peut chercher dans des données qui contiennent des octets nuls ;
- renvoie un `void *` ;
- `c` est converti en `unsigned char` (une valeur 0 à 255).

L'expression `(void *)&((unsigned char *)s)[i]`, de l'intérieur :
1. `(unsigned char *)s` : `s` vu comme des octets ;
2. `[i]` : l'octet `i` ;
3. `&` : son adresse ;
4. `(void *)` : converti au type de retour (et retire le `const`).

```c
// FICHIER: memchr_demo.c
#include "libft.h"
#include <stdio.h>

int	main(void)
{
	char	donnees[8];
	char	*r;

	donnees[0] = 'a';
	donnees[1] = 'b';
	donnees[2] = '\0';
	donnees[3] = 'c';
	donnees[4] = 'd';
	r = ft_memchr(donnees, 'd', 5);
	printf("'d' trouvé à la position %ld (malgré le \\0 au milieu)\n", (long)(r - donnees));
	r = ft_memchr(donnees, 'd', 4);
	printf("avec n = 4 : %s\n", r ? "trouvé" : "NULL (hors des 4 premiers octets)");
	r = ft_memchr(donnees, '\0', 5);
	printf("octet nul trouvé à la position %ld\n", (long)(r - donnees));
	return (0);
}
```

```text
'd' trouvé à la position 4 (malgré le \0 au milieu)
avec n = 4 : NULL (hors des 4 premiers octets)
octet nul trouvé à la position 2
```

---

## 9. `ft_memcmp` : comparer

```c
int	ft_memcmp(const void *s1, const void *s2, size_t n)
{
	size_t	i;

	i = 0;
	while (i < n)
	{
		if (((unsigned char *)s1)[i] != ((unsigned char *)s2)[i])
			return (((unsigned char *)s1)[i] - ((unsigned char *)s2)[i]);
		i++;
	}
	return (0);
}
```

Comme `ft_strncmp` mais :
- **ne s'arrête pas** sur un `\0` : elle compare vraiment `n` octets ;
- renvoie la différence des **premiers octets différents** (`unsigned char`), ou **0** si identiques.

```c
// FICHIER: memcmp_demo.c
#include "libft.h"
#include <stdio.h>

int	main(void)
{
	char	a[4];
	char	b[4];

	a[0] = 'a';
	a[1] = '\0';
	a[2] = 'x';
	a[3] = '\0';
	b[0] = 'a';
	b[1] = '\0';
	b[2] = 'y';
	b[3] = '\0';
	printf("ft_memcmp(a, b, 2) = %d (les 2 premiers octets sont identiques)\n", ft_memcmp(a, b, 2));
	printf("ft_memcmp(a, b, 4) = %d ('x' - 'y')\n", ft_memcmp(a, b, 4));
	printf("ft_strncmp(a, b, 4) = %d (s'arrête au \\0, ne voit pas la différence)\n", ft_strncmp(a, b, 4));
	printf("ft_memcmp(a, b, 0) = %d\n", ft_memcmp(a, b, 0));
	return (0);
}
```

```text
ft_memcmp(a, b, 2) = 0 (les 2 premiers octets sont identiques)
ft_memcmp(a, b, 4) = -1 ('x' - 'y')
ft_strncmp(a, b, 4) = 0 (s'arrête au \0, ne voit pas la différence)
ft_memcmp(a, b, 0) = 0
```

Cet exemple montre **la différence essentielle** avec `ft_strncmp` : un `\0` au milieu n'arrête pas `ft_memcmp`.

---

## 10. Différences avec les fonctions `str*`

| Besoin | `str*` | `mem*` |
|---|---|---|
| Copier jusqu'à la fin de la chaîne | `ft_strlcpy` | |
| Copier `n` octets quelconques | | `ft_memcpy` / `ft_memmove` |
| Comparer deux chaînes | `ft_strncmp` | |
| Comparer deux zones binaires | | `ft_memcmp` |
| Chercher un caractère | `ft_strchr` | `ft_memchr` |
| Effacer | | `ft_bzero` / `ft_memset` |

---

## 11. Les pièges

| Piège | Conséquence |
|---|---|
| Passer un nombre d'**éléments** au lieu d'octets (`n = 3` pour 3 `int`) | copie seulement 3 octets |
| `memcpy` sur des zones qui se chevauchent | résultat indéfini : prendre `memmove` |
| Oublier le `unsigned char` en comparaison | octets ≥ 128 négatifs, ordre faux |
| `ft_memset(tab, 1, ...)` sur des `int` | chaque `int` vaut 16 843 009 |
| Copier sans vérifier la taille de `dst` | dépassement de tampon |
| `n - 1` avec `n` non signé qui vaut 0 | énorme nombre |
| Utiliser `mem*` pour copier une chaîne sans le `\0` | chaîne non terminée |

---

## 12. Exercices avec corrigés

1. Écris `void inverse_octets(void *p, size_t n)` qui inverse l'ordre des octets d'une zone.
2. Écris `int est_nulle(const void *p, size_t n)` : renvoie 1 si les `n` octets valent tous 0.
3. Écris `void *ft_memdup(const void *p, size_t n)` avec `malloc` et `ft_memcpy`.
4. Pourquoi `ft_memcpy(a + 1, a, 5)` peut-il donner un résultat faux, et que faire ?

```c
// FICHIER: exos_mem.c
#include "libft.h"
#include <stdio.h>

static void	inverse_octets(void *p, size_t n)
{
	unsigned char	*o;
	unsigned char	tmp;
	size_t			i;

	if (n < 2)
		return ;
	o = (unsigned char *)p;
	i = 0;
	while (i < n / 2)
	{
		tmp = o[i];
		o[i] = o[n - 1 - i];
		o[n - 1 - i] = tmp;
		i++;
	}
}

static int	est_nulle(const void *p, size_t n)
{
	size_t	i;

	i = 0;
	while (i < n)
	{
		if (((const unsigned char *)p)[i] != 0)
			return (0);
		i++;
	}
	return (1);
}

static void	*mem_dup(const void *p, size_t n)
{
	void	*r;

	r = malloc(n);
	if (!r)
		return (NULL);
	ft_memcpy(r, p, n);
	return (r);
}

int	main(void)
{
	char	s[6];
	int		zeros[4];
	int		*copie;
	int		src[3];

	ft_memcpy(s, "abcde", 6);
	inverse_octets(s, 5);
	printf("inverse : %s\n", s);
	ft_bzero(zeros, sizeof(zeros));
	printf("est_nulle(zeros) = %d\n", est_nulle(zeros, sizeof(zeros)));
	zeros[3] = 1;
	printf("est_nulle(avec un 1) = %d\n", est_nulle(zeros, sizeof(zeros)));
	src[0] = 5;
	src[1] = 6;
	src[2] = 7;
	copie = mem_dup(src, sizeof(src));
	if (!copie)
		return (1);
	printf("dup : %d %d %d\n", copie[0], copie[1], copie[2]);
	free(copie);
	return (0);
}
```

```text
inverse : edcba
est_nulle(zeros) = 1
est_nulle(avec un 1) = 0
dup : 5 6 7
```

**Corrigé 4** : `a + 1` et `a` se chevauchent (décalage de 1 sur 5 octets). `memcpy` copie de gauche à droite et **écrase** les octets qu'elle va relire. Il faut `ft_memmove`.
