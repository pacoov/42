# Cours : écrire sur un descripteur de fichier

Fonctions concernées : `ft_putchar_fd`, `ft_putstr_fd`, `ft_putendl_fd`, `ft_putnbr_fd`.

Prérequis : `00-bases-du-c/11-entrees-sorties-write-printf.md` (descripteurs, `write`) et `07-fonctions-et-portee.md` (§9 récursivité).

## Sommaire
1. Le descripteur de fichier (`fd`)
2. L'appel système `write`
3. `ft_putchar_fd`
4. `ft_putstr_fd`
5. `ft_putendl_fd`
6. `ft_putnbr_fd` : écrire un nombre
7. La récursivité de `ft_putnbr_fd`
8. Le cas `INT_MIN` et `0`
9. Tester sur de vrais fichiers et sur `stderr`
10. Les pièges
11. Exercices avec corrigés

---

## 1. Le descripteur de fichier (`fd`)

Pour le système, tout ce sur quoi l'on peut écrire ou lire (écran, fichier, tube...) est désigné par un **entier**, le *file descriptor*.

| fd | Signification |
|---|---|
| 0 | entrée standard (clavier) |
| 1 | sortie standard (écran) |
| 2 | sortie d'erreur (écran, mais séparée) |
| 3, 4, ... | fichiers ouverts avec `open` |

Les fonctions `ft_put*_fd` reçoivent le `fd` en paramètre : **la même fonction** écrit sur l'écran, sur l'erreur, ou dans un fichier.

---

## 2. L'appel système `write`

```c
ssize_t	write(int fd, const void *buf, size_t count);
```

Écrit `count` octets pris à l'adresse `buf` dans `fd`. Retourne le nombre d'octets écrits, ou -1 si erreur. Il faut `#include <unistd.h>` (déjà dans `libft.h`).

Le point à bien comprendre : **`write` veut une adresse**.
- pour un caractère `c` (une valeur) : on passe **`&c`** ;
- pour une chaîne : on passe la chaîne elle-même (déjà une adresse) ;
- pour un littéral : `"-"` est déjà une adresse (de 2 octets : `-` et `\0`), et on n'écrit que 1 octet.

---

## 3. `ft_putchar_fd`

```c
void	ft_putchar_fd(char c, int fd)
{
	write(fd, &c, 1);
}
```

La base de tout : écrit **un** octet. `&c` est l'adresse de la copie locale `c` (valide pendant l'appel).

---

## 4. `ft_putstr_fd`

```c
void	ft_putstr_fd(char *str, int fd)
{
	int	i;

	i = 0;
	while (str[i])
	{
		write(fd, &str[i], 1);
		i++;
	}
}
```

Parcourt la chaîne jusqu'au `\0` (non écrit) et écrit chaque caractère. `&str[i]` est l'adresse du caractère `i`.

Variante plus efficace : **un seul `write`** pour toute la chaîne :
```c
write(fd, str, ft_strlen(str));
```
Moins d'appels système (chaque appel système a un coût) : à privilégier pour de longues chaînes. Les deux sont corrects pour le sujet.

---

## 5. `ft_putendl_fd`

```c
void	ft_putendl_fd(char *s, int fd)
{
	int	i;

	i = 0;
	while (s[i])
	{
		ft_putchar_fd(s[i], fd);
		i++;
	}
	ft_putchar_fd('\n', fd);
}
```

*endl* = *end of line* : la chaîne, puis `'\n'`. On **réutilise** `ft_putchar_fd` : le code est plus court et ne duplique pas l'appel à `write`.

```c
// FICHIER: put_demo.c
#include "libft.h"

int	main(void)
{
	ft_putchar_fd('A', 1);
	ft_putchar_fd('\n', 1);
	ft_putstr_fd("une chaine sans retour", 1);
	ft_putchar_fd('\n', 1);
	ft_putendl_fd("une chaine avec retour", 1);
	ft_putendl_fd("", 1);
	ft_putendl_fd("(ligne vide au-dessus)", 1);
	return (0);
}
```

```text
A
une chaine sans retour
une chaine avec retour

(ligne vide au-dessus)
```

---

## 6. `ft_putnbr_fd` : écrire un nombre

Contrairement à `ft_itoa`, aucun `malloc` : on **écrit directement** les chiffres un par un. Mais il faut les écrire **de gauche à droite**, alors que `% 10` donne d'abord le chiffre de **droite**.

Solution : la **récursivité**.

```c
void	ft_putnbr_fd(int i, int fd)
{
	char	c;
	long	nb;

	nb = i;
	if (nb < 0)
	{
		write(fd, "-", 1);
		nb = -nb;
	}
	if (nb > 9)
		ft_putnbr_fd(nb / 10, fd);
	c = nb % 10 + '0';
	write(fd, &c, 1);
}
```

Raisonnement : pour afficher `nb` :
1. s'il a **plusieurs chiffres**, affiche d'abord **tout sauf le dernier** (`nb / 10`) ;
2. puis affiche le **dernier** (`nb % 10`).

C'est le même problème en plus petit, d'où l'appel à soi-même.

---

## 7. La récursivité de `ft_putnbr_fd`

Pour `ft_putnbr_fd(123, 1)` :

```
putnbr(123)          123 > 9  -> appelle putnbr(12)
 └ putnbr(12)         12 > 9  -> appelle putnbr(1)
    └ putnbr(1)        1 > 9 ? non -> écrit '1'    ← premier chiffre écrit
   retour dans putnbr(12) : écrit 12 % 10 = '2'
 retour dans putnbr(123) : écrit 123 % 10 = '3'
résultat à l'écran : 123
```

Les appels **descendent** jusqu'au cas de base (un seul chiffre), puis les écritures **remontent** dans le bon ordre. La **condition d'arrêt** `nb > 9` est essentielle : sans elle, récursion infinie.

Pour visualiser le mécanisme, ce programme montre la descente et la remontée :

```c
// FICHIER: putnbr_trace.c
#include "libft.h"
#include <stdio.h>

static void	trace(long nb, int niveau)
{
	int	i;

	i = 0;
	while (i++ < niveau)
		printf("   ");
	printf("putnbr(%ld)\n", nb);
	if (nb > 9)
		trace(nb / 10, niveau + 1);
	i = 0;
	while (i++ < niveau)
		printf("   ");
	printf("écrit '%c'\n", (char)(nb % 10 + '0'));
}

int	main(void)
{
	trace(123, 0);
	printf("vrai résultat : ");
	fflush(stdout);
	ft_putnbr_fd(123, 1);
	ft_putchar_fd('\n', 1);
	return (0);
}
```

```text
putnbr(123)
   putnbr(12)
      putnbr(1)
      écrit '1'
   écrit '2'
écrit '3'
vrai résultat : 123
```

La profondeur maximale est **10** (un `int` a au plus 10 chiffres) : aucun risque de dépassement de pile.

---

## 8. Le cas `INT_MIN` et `0`

- **`INT_MIN`** (-2147483648) : `-nb` ne tient pas dans un `int`. Le code copie `i` dans un **`long`** avant de prendre l'opposé (comme `ft_itoa`).
- **`0`** : `nb > 9` est faux, on écrit directement `'0'` (`0 % 10 + '0'`).
- **Négatif** : on écrit `-` **une seule fois** (au premier niveau). Dans les appels récursifs, `nb` est déjà positif.

```c
// FICHIER: putnbr_demo.c
#include "libft.h"
#include <limits.h>

static void	ligne(int n)
{
	ft_putnbr_fd(n, 1);
	ft_putchar_fd('\n', 1);
}

int	main(void)
{
	ligne(0);
	ligne(7);
	ligne(-7);
	ligne(42);
	ligne(-42);
	ligne(1000);
	ligne(INT_MAX);
	ligne(INT_MIN);
	return (0);
}
```

```text
0
7
-7
42
-42
1000
2147483647
-2147483648
```

---

## 9. Tester sur de vrais fichiers et sur `stderr`

Le `fd` peut désigner un **fichier**. Avec `open` (hors libft, utile pour tes tests) :

```c
// FICHIER: put_fichier.c
#include "libft.h"
#include <fcntl.h>
#include <stdio.h>

int	main(void)
{
	int		fd;
	char	buf[64];
	ssize_t	n;

	fd = open("/tmp/essai_libft.txt", O_WRONLY | O_CREAT | O_TRUNC, 0644);
	if (fd < 0)
		return (1);
	ft_putendl_fd("ligne 1", fd);
	ft_putnbr_fd(-123, fd);
	ft_putchar_fd('\n', fd);
	close(fd);
	fd = open("/tmp/essai_libft.txt", O_RDONLY);
	if (fd < 0)
		return (1);
	n = read(fd, buf, sizeof(buf) - 1);
	close(fd);
	if (n < 0)
		return (1);
	buf[n] = '\0';
	printf("contenu du fichier (%zd octets) :\n%s", n, buf);
	return (0);
}
```

```text
contenu du fichier (13 octets) :
ligne 1
-123
```

Et pour la **sortie d'erreur** (`fd = 2`), à vérifier avec une redirection dans le terminal :

```
./test > sortie.txt          # ce qui va sur fd 1 est dans le fichier, fd 2 reste à l'écran
./test 2> erreurs.txt        # l'inverse
```

---

## 10. Les pièges

| Piège | Conséquence |
|---|---|
| `write(fd, c, 1)` au lieu de `&c` | passe la **valeur** comme adresse : crash |
| Écrire le `\0` | octet nul parasite dans la sortie |
| `str == NULL` | crash |
| `-nb` sur un `int` avec `INT_MIN` | dépassement |
| Oublier la condition d'arrêt de la récursion | boucle infinie, crash (pile) |
| Écrire le `-` dans l'appel récursif | plusieurs `-` |
| Mélanger `printf` et `write` | l'ordre peut changer (`printf` est **bufferisé**, `write` immédiat) |
| Ne pas fermer un fichier ouvert | fuite de descripteur |
| `fd` invalide | `write` renvoie -1 ; la libft ignore l'erreur |

Le point sur `printf` et `write` : `printf` garde le texte dans un tampon et ne l'envoie qu'à la fin d'une ligne (ou à la sortie). Si tu mélanges les deux, l'affichage peut apparaître dans le désordre ; `fflush(stdout)` force l'envoi (comme dans l'exemple précédent).

---

## 11. Exercices avec corrigés

1. Écris `void ft_putnbr_base_fd(unsigned int n, int base, int fd)` pour les bases 2 à 16.
2. Écris `void ft_putstr_len_fd(char *s, int len, int fd)` qui écrit exactement `len` caractères.
3. Écris `void ft_putnbr_aligne_fd(int n, int largeur, int fd)` qui complète à gauche par des espaces.
4. Pourquoi `ft_putendl_fd` peut-elle utiliser `ft_putchar_fd` mais pas l'inverse ?

```c
// FICHIER: exos_put.c
#include "libft.h"

static void	putnbr_base(unsigned int n, unsigned int base, int fd)
{
	char	*digits;

	digits = "0123456789abcdef";
	if (n >= base)
		putnbr_base(n / base, base, fd);
	ft_putchar_fd(digits[n % base], fd);
}

static void	put_len(char *s, int len, int fd)
{
	int	i;

	i = 0;
	while (i < len && s[i])
	{
		ft_putchar_fd(s[i], fd);
		i++;
	}
}

static int	nb_chiffres(long nb)
{
	int	n;

	n = 1;
	if (nb < 0)
	{
		n++;
		nb = -nb;
	}
	while (nb >= 10)
	{
		nb /= 10;
		n++;
	}
	return (n);
}

static void	putnbr_aligne(int n, int largeur, int fd)
{
	int	i;

	i = nb_chiffres(n);
	while (i < largeur)
	{
		ft_putchar_fd(' ', fd);
		i++;
	}
	ft_putnbr_fd(n, fd);
}

int	main(void)
{
	putnbr_base(255, 16, 1);
	ft_putchar_fd('\n', 1);
	putnbr_base(10, 2, 1);
	ft_putchar_fd('\n', 1);
	put_len("bonjour", 3, 1);
	ft_putchar_fd('\n', 1);
	putnbr_aligne(42, 6, 1);
	ft_putchar_fd('|', 1);
	ft_putchar_fd('\n', 1);
	putnbr_aligne(-7, 6, 1);
	ft_putchar_fd('|', 1);
	ft_putchar_fd('\n', 1);
	return (0);
}
```

```text
ff
1010
bon
    42|
    -7|
```

**Corrigé 4** : `ft_putendl_fd` est une fonction « de plus haut niveau » : elle s'appuie sur `ft_putchar_fd`, qui est la brique de base (un seul `write`). L'inverse serait circulaire (elles se rappelleraient l'une l'autre). **Règle** : une fonction ne doit appeler que des fonctions plus simples qu'elle.
