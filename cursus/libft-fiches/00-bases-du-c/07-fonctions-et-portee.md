# Les fonctions, la portée et la récursivité

## Sommaire
1. Anatomie d'une fonction
2. Prototype et déclaration
3. Les paramètres sont des **copies**
4. La valeur de retour
5. Portée et durée de vie des variables
6. `static`
7. Fonctions utilitaires `static` (le cas de `ft_split`)
8. La pile d'appels
9. La récursivité
10. Pointeurs sur fonctions et callbacks
11. `main`, `argc`, `argv`
12. Exercices

---

## 1. Anatomie d'une fonction

```c
size_t	ft_strlen(const char *str)     /* type de retour, nom, paramètres */
{
	size_t	i;                          /* variables locales */

	i = 0;
	while (str[i])
		i++;
	return (i);                         /* valeur renvoyée */
}
```

| Élément | Rôle |
|---|---|
| type de retour | le type de ce que la fonction renvoie (`void` si rien) |
| nom | pour l'appeler (`ft_strlen(...)`) |
| paramètres | les données reçues, chacune avec son type |
| corps `{ }` | les instructions |
| `return` | quitte la fonction en renvoyant une valeur |

Une fonction se **déclare**, se **définit**, puis s'**appelle** :
```c
n = ft_strlen("abc");     /* appel : n vaut 3 */
```

---

## 2. Prototype et déclaration

Le compilateur lit le fichier **de haut en bas**. Pour appeler une fonction, il doit déjà connaître son **prototype** : type de retour, nom, types des paramètres.

```c
size_t	ft_strlen(const char *s);      /* prototype : se termine par ; */
```

C'est le rôle de `libft.h` : lister les prototypes de toutes les fonctions, pour que chaque `.c` puisse appeler les autres après un simple `#include "libft.h"`.

Sans prototype, le compilateur ne peut pas vérifier que tu appelles correctement la fonction (bon nombre d'arguments, bons types) : `-Wall -Wextra -Werror` refuse.

---

## 3. Les paramètres sont des copies

Rappel de la leçon des pointeurs : une fonction reçoit des **copies** de ses arguments. Modifier le paramètre ne change pas la variable de l'appelant.

```c
// FICHIER: parametres_copie.c
#include <stdio.h>

static int	double_it(int n)
{
	n = n * 2;
	return (n);
}

static void	vide_la_chaine(char *s)
{
	s[0] = '\0';
}

int	main(void)
{
	int		a;
	char	buf[10];

	a = 5;
	printf("double_it(a) = %d, a vaut toujours %d\n", double_it(a), a);
	buf[0] = 'h';
	buf[1] = 'i';
	buf[2] = '\0';
	vide_la_chaine(buf);
	printf("après vide_la_chaine : buf[0] vaut %d (chaîne vide)\n", buf[0]);
	return (0);
}
```

```text
double_it(a) = 10, a vaut toujours 5
après vide_la_chaine : buf[0] vaut 0 (chaîne vide)
```

Pourtant `vide_la_chaine` **a** modifié `buf` : la fonction a reçu une copie **de l'adresse**, mais en écrivant `s[0]` elle écrit **dans la zone pointée**, partagée avec l'appelant. Copie du pointeur = même zone.

Résumé :

| Tu passes | La fonction peut modifier |
|---|---|
| `int n` | seulement sa copie |
| `int *p` | la variable de l'appelant (`*p = ...`) |
| `char *s` | les caractères de la chaîne de l'appelant (`s[i] = ...`), mais pas l'adresse `s` de l'appelant |
| `char **p` / `t_list **lst` | le pointeur de l'appelant lui-même (`*lst = ...`) |

---

## 4. La valeur de retour

- `return (valeur);` termine la fonction **immédiatement** et renvoie `valeur`.
- Une fonction `void` : `return ;` sans valeur, ou rien du tout (fin du corps).
- Une fonction non `void` doit renvoyer une valeur **sur tous les chemins** (sinon, avertissement, ou valeur indéterminée).
- On ne renvoie **jamais** l'adresse d'une variable locale (elle disparaît).
- Un seul `return` renvoie **une** valeur ; pour en renvoyer plusieurs, on passe des pointeurs (`size_t *i` de `copy_word`) ou on renvoie une structure.

Convention fréquente de la libft pour les erreurs : renvoyer **`NULL`** pour les fonctions qui renvoient un pointeur ; **0 ou un code** pour les autres.

---

## 5. Portée et durée de vie des variables

| Type | Où | Visible | Vit jusqu'à |
|---|---|---|---|
| **locale** | dans une fonction | dans la fonction (ou le bloc `{}`) | la fin de la fonction |
| **paramètre** | dans les parenthèses | dans la fonction | la fin de la fonction |
| **globale** | hors de toute fonction | partout (dans ce fichier) | la fin du programme |
| **locale `static`** | dans une fonction | dans la fonction | la fin du programme |

Le même nom peut exister dans deux fonctions : ce sont **deux variables différentes** (`i` dans `ft_strlen` et `i` dans `ft_atoi` n'ont aucun rapport).

**Les variables globales sont interdites par la Norme 42** (sauf `const`) : elles rendent le code imprévisible. On passe les données en paramètres.

```c
// FICHIER: portee.c
#include <stdio.h>

static void	f(void)
{
	int	i;

	i = 100;
	printf("dans f : i = %d\n", i);
}

int	main(void)
{
	int	i;

	i = 1;
	f();
	printf("dans main : i = %d (le i de f est une autre variable)\n", i);
	return (0);
}
```

```text
dans f : i = 100
dans main : i = 1 (le i de f est une autre variable)
```

---

## 6. `static`

`static` a **deux sens** selon l'endroit :

1. **Sur une fonction ou une variable globale** : « visible uniquement dans ce fichier ». Aucun autre `.c` ne peut l'appeler (pas de conflit de noms, rien d'exposé dans `libft.h`).
2. **Sur une variable locale** : elle **garde sa valeur d'un appel à l'autre** (elle vit pendant tout le programme). Rarement utile, interdit par la Norme sauf cas bien précis ; on n'en a pas besoin dans la libft.

```c
// FICHIER: static_local.c
#include <stdio.h>

static int	compteur(void)
{
	static int	n;

	n++;
	return (n);
}

int	main(void)
{
	printf("%d ", compteur());
	printf("%d ", compteur());
	printf("%d\n", compteur());
	return (0);
}
```

```text
1 2 3
```

(Une variable `static` est initialisée à 0 une seule fois, au démarrage du programme.)

---

## 7. Fonctions utilitaires `static` (le cas de `ft_split`)

Le sujet impose un seul fichier par fonction **exportée**, mais le code est limité à **25 lignes par fonction** et **5 fonctions par fichier**. La solution : découper en petites fonctions `static` dans le même fichier.

Dans `ft_split.c`, on a : `is_sep`, `count_mots`, `copy_word`, `free_tab` (toutes `static`) et `ft_split` (l'exportée). Chacune fait une chose, et est facile à tester.

Avantages d'une fonction `static` utilitaire :
- elle a un **nom qui explique ce que fait le bloc** (`is_sep`, `free_tab`) ;
- elle n'**encombre pas** l'espace de noms global ;
- on peut la **réutiliser** dans plusieurs endroits du fichier.

---

## 8. La pile d'appels

Quand une fonction en appelle une autre, le programme **empile** un nouveau cadre contenant ses variables locales. Quand elle se termine, ce cadre est **dépilé**.

```
main()                          ┐
  └ ft_strjoin()                │  pile d'appels
       └ ft_strlen()  ← en cours┘
```

Chaque appel a **ses propres variables locales**, ce qui rend la récursivité possible. La pile a une taille limitée : une récursivité sans fin provoque un *stack overflow* (crash).

---

## 9. La récursivité

Une fonction **récursive** s'appelle elle-même. Elle a toujours besoin de :
1. un **cas de base** : quand elle s'arrête sans se ré-appeler ;
2. un **cas récursif** : elle s'appelle avec un problème **plus petit**, qui tend vers le cas de base.

Exemple de la libft : `ft_putnbr_fd`.
- cas de base : `nb <= 9` (un seul chiffre : on l'écrit).
- cas récursif : `ft_putnbr_fd(nb / 10, fd)` (un nombre plus petit).

```c
// FICHIER: recursif.c
#include <stdio.h>

static int	factorielle(int n)
{
	if (n <= 1)
		return (1);
	return (n * factorielle(n - 1));
}

static void	affiche(int nb, int niveau)
{
	int	i;

	i = 0;
	while (i < niveau)
	{
		printf("  ");
		i++;
	}
	printf("affiche(%d)\n", nb);
	if (nb > 9)
		affiche(nb / 10, niveau + 1);
	i = 0;
	while (i < niveau)
	{
		printf("  ");
		i++;
	}
	printf("-> chiffre %d\n", nb % 10);
}

int	main(void)
{
	printf("5! = %d\n", factorielle(5));
	affiche(123, 0);
	return (0);
}
```

```text
5! = 120
affiche(123)
  affiche(12)
    affiche(1)
    -> chiffre 1
  -> chiffre 2
-> chiffre 3
```

Lis la sortie de `affiche(123)` : les appels **descendent** (123 → 12 → 1) jusqu'au cas de base, puis les « -> chiffre » **remontent** dans l'ordre 1, 2, 3. C'est pour cela que `ft_putnbr_fd` écrit les chiffres dans le bon ordre : l'écriture du dernier chiffre se fait **après** le retour de l'appel récursif.

Déroulé de `factorielle(3)` :
```
factorielle(3) = 3 * factorielle(2)
                       = 2 * factorielle(1)
                             = 1          (cas de base)
              = 3 * (2 * 1) = 6
```

À 42, on préfère souvent les boucles, mais la récursivité est la solution naturelle pour `ft_putnbr_fd`, les arbres, et beaucoup d'algorithmes.

---

## 10. Pointeurs sur fonctions et callbacks

On peut passer une fonction en paramètre (en réalité son adresse). La fonction qui la reçoit l'appelle : c'est un **callback**.

```c
// FICHIER: callback.c
#include <stdio.h>

static void	pour_chaque(int *tab, int n, void (*f)(int))
{
	int	i;

	i = 0;
	while (i < n)
	{
		f(tab[i]);
		i++;
	}
}

static void	affiche(int v)
{
	printf("[%d]", v);
}

static void	affiche_carre(int v)
{
	printf("[%d]", v * v);
}

int	main(void)
{
	int	t[3];

	t[0] = 2;
	t[1] = 3;
	t[2] = 4;
	pour_chaque(t, 3, affiche);
	printf("\n");
	pour_chaque(t, 3, affiche_carre);
	printf("\n");
	return (0);
}
```

```text
[2][3][4]
[4][9][16]
```

On passe `affiche` **sans parenthèses** : c'est l'adresse de la fonction. Avec parenthèses (`affiche(...)`), on l'appellerait. `pour_chaque` sait itérer mais pas quoi faire de chaque élément : c'est `f` qui le décide. C'est le principe de `ft_lstiter`, `ft_lstmap`, `ft_lstclear`, `ft_strmapi`, `ft_striteri`.

---

## 11. `main`, `argc`, `argv`

`main` est la fonction appelée au démarrage :

```c
int	main(int argc, char **argv)
```

- `argc` : nombre d'arguments de la ligne de commande (le nom du programme compte pour 1).
- `argv` : tableau de chaînes ; `argv[0]` est le nom du programme, `argv[argc]` vaut `NULL`.
- Le `return` de `main` est le **code de sortie** : 0 = succès, autre = erreur (`echo $?` dans le terminal).

```c
// FICHIER: main_args.c
#include <stdio.h>

int	main(int argc, char **argv)
{
	int	i;

	printf("argc = %d\n", argc);
	i = 0;
	while (argv[i])
	{
		printf("argv[%d] existe (non NULL)\n", i);
		i++;
	}
	return (0);
}
```

```text
argc = 1
argv[0] existe (non NULL)
```

(Sans argument, il n'y a que `argv[0]`. Avec `./a.out un deux`, on aurait `argc = 3`.)

Pour tester la libft, tu écris un `main` dans un fichier à part (non rendu) qui appelle tes fonctions.

---

## 12. Exercices

1. Écris `int puissance(int base, int exp)` récursive (`exp >= 0`).
2. Écris `int longueur(const char *s)` **récursive** (sans boucle).
3. Pourquoi l'appel suivant est-il faux ? `ft_lstiter(lst, affiche())`

```c
// FICHIER: exos_fonctions.c
#include <stdio.h>

static int	puissance(int base, int exp)
{
	if (exp == 0)
		return (1);
	return (base * puissance(base, exp - 1));
}

static int	longueur(const char *s)
{
	if (!*s)
		return (0);
	return (1 + longueur(s + 1));
}

int	main(void)
{
	printf("2^10 = %d\n", puissance(2, 10));
	printf("5^0 = %d\n", puissance(5, 0));
	printf("longueur(\"abcde\") = %d\n", longueur("abcde"));
	printf("longueur(\"\") = %d\n", longueur(""));
	return (0);
}
```

```text
2^10 = 1024
5^0 = 1
longueur("abcde") = 5
longueur("") = 0
```

**Corrigé 3** : `affiche()` **appelle** la fonction (et passe son résultat). Pour passer la fonction elle-même, on écrit son nom **sans parenthèses** : `ft_lstiter(lst, affiche)`.
