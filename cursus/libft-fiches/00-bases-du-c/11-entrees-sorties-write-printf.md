# Entrées / sorties : `write`, `printf`, descripteurs de fichiers

## Sommaire
1. Les descripteurs de fichiers
2. `write`
3. Écrire un caractère, une chaîne, un nombre
4. `printf` (pour tes tests)
5. Les formats de `printf`
6. Les séquences d'échappement
7. Rediriger les sorties dans le terminal
8. `read`, `open`, `close` (aperçu)
9. Exercices

---

## 1. Les descripteurs de fichiers

Un **descripteur de fichier** (*file descriptor*, `fd`) est un **entier** que le système donne pour désigner un flux d'entrée ou de sortie. Trois existent toujours au démarrage :

| fd | Nom | Usage |
|---|---|---|
| **0** | entrée standard (`stdin`) | le clavier |
| **1** | sortie standard (`stdout`) | l'écran |
| **2** | sortie d'erreur (`stderr`) | l'écran (messages d'erreur) |

Quand tu ouvres un fichier avec `open`, le système renvoie un nouvel entier (3, 4...). C'est ce que reçoivent les fonctions `ft_putchar_fd(c, fd)` : elles écrivent **où tu veux** (écran, erreur, fichier).

---

## 2. `write`

```c
ssize_t	write(int fd, const void *buf, size_t count);
```

- `fd` : où écrire.
- `buf` : **l'adresse** des octets à écrire.
- `count` : combien d'octets.
- Retour : le nombre d'octets réellement écrits, ou -1 en cas d'erreur.
- Il faut `#include <unistd.h>`.

`write` ne connaît ni les chaînes ni le `\0` : il écrit **exactement `count` octets** à partir de `buf`.

```c
// FICHIER: write_base.c
#include <unistd.h>

int	main(void)
{
	char	c;

	c = 'A';
	write(1, &c, 1);
	write(1, "\n", 1);
	write(1, "bonjour\n", 8);
	write(1, "bonjour", 3);
	write(1, "\n", 1);
	return (0);
}
```

```text
A
bonjour
bon
```

Observations :
- `&c` : on passe l'**adresse** du caractère (`write` veut une adresse, pas une valeur).
- Un littéral comme `"bonjour\n"` est déjà une adresse : on le passe tel quel.
- `write(1, "bonjour", 3)` n'écrit que `bon` : c'est `count` qui décide, pas le `\0`.

---

## 3. Écrire un caractère, une chaîne, un nombre

### Un caractère (`ft_putchar_fd`)
```c
write(fd, &c, 1);
```

### Une chaîne (`ft_putstr_fd`)
Deux façons :
```c
while (str[i])                 /* un write par caractère : simple mais lent */
	write(fd, &str[i++], 1);
```
```c
write(fd, str, ft_strlen(str)); /* un seul appel système : plus efficace */
```

### Un nombre (`ft_putnbr_fd`)
Il faut le **convertir en caractères** : chiffre + `'0'`. On écrit chiffre par chiffre, en récursivité (`nb / 10` d'abord, puis `nb % 10`).

```c
// FICHIER: putnbr_demo.c
#include <unistd.h>

static void	mon_putnbr(int i, int fd)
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
		mon_putnbr(nb / 10, fd);
	c = nb % 10 + '0';
	write(fd, &c, 1);
}

int	main(void)
{
	mon_putnbr(0, 1);
	write(1, "\n", 1);
	mon_putnbr(-2147483648, 1);
	write(1, "\n", 1);
	mon_putnbr(2147483647, 1);
	write(1, "\n", 1);
	return (0);
}
```

```text
0
-2147483648
2147483647
```

---

## 4. `printf` (pour tes tests)

`printf` (de `<stdio.h>`) affiche du texte **formaté**. **Interdite dans les fonctions de la libft** (seules `write`, `malloc`, `free` sont autorisées), mais indispensable dans tes **programmes de test**.

```c
printf("format", arguments...);
```

Le texte est écrit tel quel, sauf les **spécificateurs** commençant par `%` qui sont remplacés par les arguments, dans l'ordre.

```c
// FICHIER: printf_base.c
#include <stdio.h>

int	main(void)
{
	int		n;
	char	*s;

	n = 42;
	s = "libft";
	printf("n = %d, s = %s, c = %c\n", n, s, 'x');
	printf("pointeur : %s\n", s ? "non NULL" : "NULL");
	printf("largeur : [%5d] [%-5d] [%05d]\n", n, n, n);
	printf("hexa : %x, 100%%\n", 255);
	return (0);
}
```

```text
n = 42, s = libft, c = x
pointeur : non NULL
largeur : [   42] [42   ] [00042]
hexa : ff, 100%
```

Piège classique : **le nombre et le type des arguments doivent correspondre aux `%`**. `printf("%d", "abc")` est faux. Avec `-Wall -Wextra -Werror`, le compilateur te prévient (`format '%d' expects ...`).

---

## 5. Les formats de `printf`

| Format | Type attendu | Affiche |
|---|---|---|
| `%d` ou `%i` | `int` | entier signé |
| `%u` | `unsigned int` | entier non signé |
| `%ld` | `long` | entier long |
| `%lld` | `long long` | entier très long |
| `%zu` | `size_t` | une taille / longueur |
| `%c` | `int` / `char` | un caractère |
| `%s` | `char *` | une chaîne (jusqu'au `\0`) |
| `%p` | pointeur | une adresse (hexadécimal) |
| `%x` / `%X` | `unsigned int` | hexadécimal minuscule / majuscule |
| `%%` | | le caractère `%` |

Options : `%5d` (largeur 5), `%-5d` (aligné à gauche), `%05d` (complété par des zéros), `%.3s` (3 caractères max), `%.2f` (2 décimales).

**Piège** : `%s` avec un pointeur `NULL` ou non terminé par `\0` plante ou affiche n'importe quoi. Utile pour débugger : afficher une chaîne entre guillemets `"%s"` montre ses espaces.

---

## 6. Les séquences d'échappement

Dans un littéral, le `\` introduit un caractère spécial :

| Séquence | Caractère | Code |
|---|---|---|
| `\n` | retour à la ligne | 10 |
| `\t` | tabulation | 9 |
| `\r` | retour chariot | 13 |
| `\0` | caractère nul (fin de chaîne) | 0 |
| `\\` | le caractère `\` | 92 |
| `\"` | le guillemet `"` | 34 |
| `\'` | l'apostrophe `'` | 39 |

Exemple : `write(1, "\n", 1)` écrit **un** octet (le retour à la ligne), alors que la chaîne `"\n"` occupe 2 octets en mémoire (`\n` et `\0`).

---

## 7. Rediriger les sorties dans le terminal

Pour séparer ce que tu écris sur `stdout` de `stderr`, ou garder une sortie dans un fichier (shell) :

| Commande | Effet |
|---|---|
| `./prog > sortie.txt` | écrit `stdout` dans un fichier |
| `./prog 2> erreurs.txt` | écrit `stderr` dans un fichier |
| `./prog < entree.txt` | `stdin` lit depuis un fichier |
| `./prog \| autre` | envoie `stdout` au `stdin` d'un autre programme |

Tes fonctions `_fd` te permettent de tester : `ft_putstr_fd("erreur\n", 2);` s'affiche sur l'écran mais **pas** dans `> sortie.txt`.

---

## 8. `read`, `open`, `close` (aperçu)

Hors du sujet libft, mais utile (get_next_line, par exemple) :

```c
int		open(const char *chemin, int options);          /* renvoie un fd, ou -1 */
ssize_t	read(int fd, void *buf, size_t count);          /* lit jusqu'à count octets */
int		close(int fd);                                  /* ferme le fd */
```

Schéma typique :
```c
fd = open("fichier.txt", O_RDONLY);
if (fd < 0)
	return (-1);
n = read(fd, buffer, 10);       /* n octets lus ; 0 = fin de fichier ; -1 = erreur */
close(fd);
```
`read` ne termine pas le buffer par `\0` : c'est à toi de le faire si tu veux une chaîne.

---

## 9. Exercices

1. Écris `void ecris_ligne(const char *s)` qui écrit `s` puis un `\n` sur la sortie standard avec **un seul** `write` pour la chaîne.
2. Que fait `write(1, "abc", 5)` ? (Pense à ce que contient la mémoire après `"abc"`.)
3. Affiche avec `printf` : `size_t n = 7;` et `long l = -5;`.

```c
// FICHIER: exos_io.c
#include <stdio.h>
#include <string.h>
#include <unistd.h>

static void	ecris_ligne(const char *s)
{
	write(1, s, strlen(s));
	write(1, "\n", 1);
}

int	main(void)
{
	size_t	n;
	long	l;

	ecris_ligne("une ligne");
	n = 7;
	l = -5;
	printf("n = %zu, l = %ld\n", n, l);
	return (0);
}
```

```text
une ligne
n = 7, l = -5
```

**Corrigé 2** : `write` écrit **5 octets** à partir de l'adresse : `a`, `b`, `c`, le `\0` (octet nul, invisible) puis **un octet qui suit en mémoire** (inconnu). C'est une lecture hors zone : à éviter. `write` n'a aucune notion de chaîne.
