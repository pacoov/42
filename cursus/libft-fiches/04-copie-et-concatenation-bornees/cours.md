# Cours : copie et concaténation bornées

Fonctions concernées : `ft_strlcpy`, `ft_strlcat`.

Prérequis : `00-bases-du-c/05-tableaux-et-chaines.md`, `01-les-types.md` (§2 `size_t`).

## Sommaire
1. Le problème : les débordements de tampon
2. Pourquoi `strcpy` et `strcat` sont dangereuses
3. Le contrat de `strlcpy` : `n` est la taille **totale**
4. `ft_strlcpy` pas à pas
5. La valeur de retour : détecter la troncature
6. `ft_strlcat` : la même idée pour concaténer
7. Les trois cas de `ft_strlcat`
8. Le piège de `n - 1` avec `size_t`
9. Utiliser le retour en pratique
10. Les pièges
11. Exercices avec corrigés

---

## 1. Le problème : les débordements de tampon

Un **tampon** (buffer) est un tableau de taille fixe. Copier dedans une chaîne trop longue écrit **au-delà de sa fin** : on écrase d'autres variables, on plante, ou pire : c'est la source de nombreuses failles de sécurité.

```
buf[5] :  [ H ][ e ][ l ][ l ][ o ] [ W ][ o ][ r ][ l ][ d ]...
           └────── tampon (5) ──────┘ └──── écrasé ! ────────┘
```

`strlcpy` / `strlcat` sont des variantes **sûres** : on leur donne la **taille du tampon**, elles ne dépassent jamais.

---

## 2. Pourquoi `strcpy` et `strcat` sont dangereuses

- `strcpy(dst, src)` copie jusqu'au `\0` de `src`, **sans savoir** la taille de `dst`.
- `strcat(dst, src)` ajoute `src` à la fin de `dst`, même chose.
- `strncpy` existe mais **ne garantit pas** le `\0` final (si `src` est trop longue, la chaîne n'est pas terminée).

`strlcpy` et `strlcat` **garantissent** toujours un `\0` final (si la taille donnée est > 0) et ne dépassent jamais la taille.

---

## 3. Le contrat de `strlcpy` : `n` est la taille **totale**

```c
size_t	ft_strlcpy(char *dst, const char *src, size_t n);
```

- `dst` : le tampon destination.
- `src` : la chaîne à copier.
- **`n` : la taille totale du tampon `dst`** (en octets), **pas** le nombre de caractères à copier.
- Copie **au plus `n - 1` caractères**, puis écrit **toujours** un `\0` (si `n > 0`).
- **Renvoie la longueur de `src`** (la longueur qu'aurait la copie complète).

```
tampon de 5 octets, copie de "abcdefgh" :
   dst :  [ a ][ b ][ c ][ d ][\0 ]      <- 4 caractères + \0 = 5 = n
   retour : 8   (longueur de src ; 8 >= 5 donc tronqué)
```

---

## 4. `ft_strlcpy` pas à pas

```c
size_t	ft_strlcpy(char *dst, const char *src, size_t n)
{
	size_t	i;

	if (!n)
		return (ft_strlen(src));
	i = 0;
	while (src[i] && i < n - 1)
	{
		dst[i] = src[i];
		i++;
	}
	dst[i] = '\0';
	return (ft_strlen(src));
}
```

Étapes :
1. **`n == 0`** : aucune place, pas même pour le `\0`. On n'écrit **rien**, mais on renvoie quand même `ft_strlen(src)`.
2. On copie caractère par caractère tant que : (a) `src` n'est pas finie **et** (b) il reste de la place pour le `\0` (`i < n - 1`).
3. On pose le `\0` à la position atteinte : chaîne toujours terminée.
4. On renvoie la longueur de **`src`** (pas le nombre de caractères copiés).

```c
// FICHIER: strlcpy_demo.c
#include "libft.h"
#include <stdio.h>

static void	essai(const char *src, size_t taille)
{
	char	buf[20];
	size_t	r;

	ft_memset(buf, '#', sizeof(buf));
	buf[19] = '\0';
	r = ft_strlcpy(buf, src, taille);
	printf("src=\"%s\" n=%zu -> retour %zu, buf=\"%.6s\" (tronqué ? %s)\n",
		src, taille, r, buf, r >= taille ? "oui" : "non");
}

int	main(void)
{
	essai("abc", 10);
	essai("abc", 4);
	essai("abc", 3);
	essai("abcdefgh", 5);
	essai("", 5);
	essai("abc", 1);
	essai("abc", 0);
	return (0);
}
```

```text
src="abc" n=10 -> retour 3, buf="abc" (tronqué ? non)
src="abc" n=4 -> retour 3, buf="abc" (tronqué ? non)
src="abc" n=3 -> retour 3, buf="ab" (tronqué ? oui)
src="abcdefgh" n=5 -> retour 8, buf="abcd" (tronqué ? oui)
src="" n=5 -> retour 0, buf="" (tronqué ? non)
src="abc" n=1 -> retour 3, buf="" (tronqué ? oui)
src="abc" n=0 -> retour 3, buf="######" (tronqué ? oui)
```

Lis les cas :
- `n = 10`, `"abc"` : tout tient, retour 3 < 10.
- `n = 4` : 3 caractères + `\0` = 4 : tient **exactement**, retour 3 < 4.
- `n = 3` : on ne peut copier que 2 caractères (`"ab"`), retour 3 ≥ 3 : **tronqué**.
- `n = 1` : seulement la place du `\0` : la chaîne est vide.
- `n = 0` : rien n'est écrit (le tampon garde ses `#`).

---

## 5. La valeur de retour : détecter la troncature

Le retour est la **longueur de ce qu'on voulait copier**. Donc :

```
retour < n   -> la copie est complète
retour >= n  -> la copie a été tronquée
```

C'est la raison d'être de `strlcpy` : l'appelant peut **vérifier** qu'il n'a pas perdu de données (ex : un chemin de fichier trop long). Autre usage : savoir **quelle taille allouer** (`retour + 1`) pour tout copier.

---

## 6. `ft_strlcat` : la même idée pour concaténer

```c
size_t	ft_strlcat(char *dst, const char *src, size_t n);
```

- `dst` contient **déjà** une chaîne ; on ajoute `src` à sa suite.
- `n` : taille **totale** du tampon `dst` (comme `strlcpy`).
- Le résultat tient dans `n` octets avec un `\0` final.
- **Renvoie** la longueur qu'aurait la concaténation complète : `longueur(dst) + longueur(src)`.
  (Si `dst` n'est pas terminée dans les `n` octets, on renvoie `n + longueur(src)`.)

```
tampon de 8 octets, dst = "Hello", src = " World" :
   avant :  [ H ][ e ][ l ][ l ][ o ][\0 ][ ? ][ ? ]
   après :  [ H ][ e ][ l ][ l ][ o ][   ][ W ][\0 ]    -> "Hello W"
   retour : 5 + 6 = 11 (>= 8 : tronqué)
```

---

## 7. Les trois cas de `ft_strlcat`

```c
size_t	ft_strlcat(char *dst, const char *src, size_t n)
{
	size_t	i;
	size_t	k;

	i = ft_strlen(dst);
	if (n == 0)
		return (ft_strlen(src));
	if (i >= n)
		return (n + ft_strlen(src));
	k = 0;
	while (src[k] && i + k + 1 < n)
	{
		dst[i + k] = src[k];
		k++;
	}
	dst[i + k] = '\0';
	return (i + ft_strlen(src));
}
```

| Cas | Condition | On écrit | Retour |
|---|---|---|---|
| **A** | `n == 0` | rien | `longueur(src)` |
| **B** | `longueur(dst) >= n` (le tampon est déjà plein) | rien | `n + longueur(src)` |
| **C** | cas normal | `src` à la suite, tronquée si besoin, + `\0` | `longueur(dst) + longueur(src)` |

La condition `i + k + 1 < n` : la **position d'écriture** `i + k` doit laisser une case pour le `\0` (le `+ 1`).

**Pourquoi le cas B ?** Dans cette situation, il n'y a **aucune place** libre pour ajouter. On ne doit **pas** écrire `dst[i + k] = '\0'` (ça sortirait du tampon). On renvoie `n + longueur(src)`.

```c
// FICHIER: strlcat_demo.c
#include "libft.h"
#include <stdio.h>
#include <string.h>

static void	essai(const char *debut, const char *suite, size_t taille)
{
	char	buf[20];
	size_t	r;

	ft_memset(buf, '#', sizeof(buf));
	strcpy(buf, debut);
	r = ft_strlcat(buf, suite, taille);
	printf("dst=\"%s\" src=\"%s\" n=%zu -> retour %zu, buf=\"%s\"\n", debut, suite, taille, r, buf);
}

int	main(void)
{
	essai("Hello", " World", 20);
	essai("Hello", " World", 11);
	essai("Hello", " World", 8);
	essai("Hello", " World", 6);
	essai("Hello", " World", 5);
	essai("Hello", " World", 0);
	essai("", "abc", 4);
	return (0);
}
```

```text
dst="Hello" src=" World" n=20 -> retour 11, buf="Hello World"
dst="Hello" src=" World" n=11 -> retour 11, buf="Hello Worl"
dst="Hello" src=" World" n=8 -> retour 11, buf="Hello W"
dst="Hello" src=" World" n=6 -> retour 11, buf="Hello"
dst="Hello" src=" World" n=5 -> retour 11, buf="Hello"
dst="Hello" src=" World" n=0 -> retour 6, buf="Hello"
dst="" src="abc" n=4 -> retour 3, buf="abc"
```

Observe :
- `n = 20` : tout tient, retour 11.
- `n = 11` : 10 caractères + `\0` : **perd le dernier caractère** (`"Hello Worl"`), retour 11 ≥ 11 → tronqué.
- `n = 6` : `"Hello"` (5) + `\0` = 6 : il ne reste **aucune place** pour `src`, buf inchangé.
- `n = 5` (dst déjà de longueur 5 = n) : cas B, rien n'est écrit, retour = 5 + 6 = 11.
- `n = 0` : cas A, retour = 6.

---

## 8. Le piège de `n - 1` avec `size_t`

`size_t` est **non signé**. Si `n == 0`, alors `n - 1` n'est pas `-1` mais **18 446 744 073 709 551 615**. Dans `ft_strlcpy`, le test `if (!n)` est donc placé **avant** `i < n - 1`, sinon la boucle recopierait toute `src` dans un tampon de taille 0 : dépassement catastrophique.

```c
// FICHIER: piege_n_moins_1.c
#include <stdio.h>

int	main(void)
{
	size_t	n;

	n = 0;
	printf("n - 1 = %zu (et non -1)\n", n - 1);
	printf("i < n - 1 pour i = 5 : %s\n", 5 < n - 1 ? "vrai" : "faux");
	return (0);
}
```

```text
n - 1 = 18446744073709551615 (et non -1)
i < n - 1 pour i = 5 : vrai
```

Dans `ft_strlcat` on évite cette soustraction : on écrit `i + k + 1 < n` (une **addition** à gauche), ce qui ne peut pas « boucler » sous 0.

Règle générale avec les non signés : **réécris les comparaisons pour éviter de soustraire** (`a < b - 1` devient `a + 1 < b`).

---

## 9. Utiliser le retour en pratique

Construire un chemin sans jamais déborder :

```c
// FICHIER: chemin.c
#include "libft.h"
#include <stdio.h>

static int	construit(char *buf, size_t taille, const char *dossier, const char *fichier)
{
	if (ft_strlcpy(buf, dossier, taille) >= taille)
		return (0);
	if (ft_strlcat(buf, "/", taille) >= taille)
		return (0);
	if (ft_strlcat(buf, fichier, taille) >= taille)
		return (0);
	return (1);
}

int	main(void)
{
	char	petit[12];
	char	grand[64];

	if (construit(grand, sizeof(grand), "home/user", "notes.txt"))
		printf("grand : \"%s\"\n", grand);
	if (construit(petit, sizeof(petit), "home/user", "notes.txt"))
		printf("petit : \"%s\"\n", petit);
	else
		printf("petit : trop court, construction refusée\n");
	return (0);
}
```

```text
grand : "home/user/notes.txt"
petit : trop court, construction refusée
```

Un seul test (`>= taille`) après chaque appel permet de détecter la troncature, **sans jamais déborder**.

---

## 10. Les pièges

| Piège | Conséquence |
|---|---|
| Passer le nombre de caractères à copier comme `n` | `n` est la taille **totale**, avec le `\0` |
| `dst` non terminée avant `ft_strlcat` | la longueur mesurée est fausse |
| Oublier que le retour est la longueur de **`src`** (strlcpy) | confusion avec « nombre copié » |
| Soustractions sur `size_t` (`n - 1` avec `n == 0`) | valeur gigantesque |
| Vérifier `retour > n` au lieu de `>= n` | rate le cas où la chaîne tient presque (retour == n : le `\0` n'a pas de place) |
| Utiliser `sizeof(ptr)` au lieu de la taille du tampon | `sizeof` d'un pointeur = 8 |
| `src` et `dst` qui se chevauchent | comportement indéfini |

---

## 11. Exercices avec corrigés

1. Que renvoie `ft_strlcpy(buf, "salut", 3)` et que contient `buf` ?
2. Que renvoie `ft_strlcat(buf, "xyz", 10)` quand `buf = "abcdefghi"` (longueur 9) et le tampon fait 10 ?
3. Écris `char *ft_strjoin_borne(char *dst, size_t taille, const char *a, const char *b)` qui met `a` puis `b` dans `dst` ou renvoie `NULL` si ça ne tient pas.
4. Pourquoi mettre `i + k + 1 < n` plutôt que `i + k < n - 1` ?

```c
// FICHIER: exos_lcpy.c
#include "libft.h"
#include <stdio.h>
#include <string.h>

static char	*join_borne(char *dst, size_t taille, const char *a, const char *b)
{
	if (ft_strlcpy(dst, a, taille) >= taille)
		return (NULL);
	if (ft_strlcat(dst, b, taille) >= taille)
		return (NULL);
	return (dst);
}

int	main(void)
{
	char	buf[16];
	char	petit[8];
	size_t	r;

	r = ft_strlcpy(buf, "salut", 3);
	printf("1. retour %zu, buf = \"%s\"\n", r, buf);
	strcpy(buf, "abcdefghi");
	r = ft_strlcat(buf, "xyz", 10);
	printf("2. retour %zu, buf = \"%s\"\n", r, buf);
	printf("3. %s\n", join_borne(buf, sizeof(buf), "ab", "cd"));
	printf("3. petit : %s\n", join_borne(petit, sizeof(petit), "abcd", "efgh") ? "ok" : "NULL (trop long)");
	return (0);
}
```

```text
1. retour 5, buf = "sa"
2. retour 12, buf = "abcdefghi"
3. abcd
3. petit : NULL (trop long)
```

**Corrigé 4** : si `n` valait 0, `n - 1` serait gigantesque (non signé). Avec `i + k + 1 < n`, aucune soustraction : la comparaison est toujours correcte.
