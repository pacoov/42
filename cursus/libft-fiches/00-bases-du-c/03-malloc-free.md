# `malloc` et `free` : la mémoire dynamique

## Sommaire
1. Pourquoi `malloc` ?
2. La pile (stack) et le tas (heap)
3. `malloc` : la syntaxe
4. Toujours tester le retour
5. `free`
6. `sizeof` : calculer la bonne taille
7. `calloc` et `realloc`
8. Allouer une chaîne : le `+ 1`
9. Allouer un tableau de chaînes (`ft_split`)
10. Allouer une structure (`ft_lstnew`)
11. Qui doit libérer quoi ? (la propriété)
12. Les 6 erreurs classiques
13. Patron de code : plusieurs allocations qui peuvent échouer
14. Vérifier ses fuites
15. Exercices

---

## 1. Pourquoi `malloc` ?

Les variables locales (`int i; char buf[10];`) ont une taille **connue à l'écriture du code**, et **disparaissent à la fin de la fonction**.

Or on a souvent besoin de :
- une zone dont la **taille n'est connue qu'à l'exécution** (la longueur d'une chaîne qu'on recopie) ;
- une donnée qui **survit** à la fonction qui l'a créée (le résultat de `ft_strdup`, `ft_split`, `ft_lstnew`).

`malloc` (memory allocation) demande au système une zone de mémoire, et **tu décides quand la rendre** avec `free`.

---

## 2. La pile (stack) et le tas (heap)

| | Pile (stack) | Tas (heap) |
|---|---|---|
| Qui la crée ? | automatiquement, à l'entrée de la fonction | toi, avec `malloc` |
| Qui la libère ? | automatiquement, à la sortie | toi, avec `free` |
| Exemples | `int i;` `char buf[10];` | `malloc(10)` |
| Durée de vie | jusqu'à la fin de la fonction | jusqu'au `free` |
| Taille | connue à la compilation | choisie à l'exécution |

```c
// FICHIER: pile_tas.c
#include <stdio.h>
#include <stdlib.h>

static char	*mauvais(void)
{
	char	buf[4];

	buf[0] = 'a';
	buf[1] = 'b';
	buf[2] = 'c';
	buf[3] = '\0';
	(void)buf;
	return (NULL);
}

static char	*bon(void)
{
	char	*p;

	p = malloc(4);
	if (!p)
		return (NULL);
	p[0] = 'a';
	p[1] = 'b';
	p[2] = 'c';
	p[3] = '\0';
	return (p);
}

int	main(void)
{
	char	*s;

	mauvais();
	s = bon();
	if (!s)
		return (1);
	printf("la chaîne du tas survit à la fonction : %s\n", s);
	free(s);
	return (0);
}
```

```text
la chaîne du tas survit à la fonction : abc
```

Dans `mauvais`, renvoyer `buf` (la pile) serait une erreur : à la sortie de la fonction, la zone n'existe plus. (Le compilateur avertit : « address of local variable returned ».) Dans `bon`, la zone du tas reste valide jusqu'au `free`.

---

## 3. `malloc` : la syntaxe

```c
void	*malloc(size_t size);
```

- Paramètre : le nombre d'**octets** voulus.
- Retour : l'adresse du début de la zone (un `void *`, converti automatiquement en `char *`, `int *`...), ou **`NULL` si l'allocation a échoué**.
- La zone **n'est pas initialisée** : elle contient n'importe quoi (des restes). Si tu veux des zéros, utilise `calloc` ou `ft_bzero`.
- Il faut `#include <stdlib.h>` (la libft l'inclut dans `libft.h`).

```c
char	*s;

s = malloc(10);        /* 10 octets, utilisables comme s[0] à s[9] */
```

---

## 4. Toujours tester le retour

`malloc` peut échouer (plus de mémoire). Il renvoie alors `NULL`. Utiliser `NULL` plante le programme.

```c
s = malloc(10);
if (!s)
	return (NULL);       /* on signale l'échec à l'appelant */
```

La règle de la libft : **chaque `malloc` est suivi d'un test**, et en cas d'échec la fonction renvoie `NULL` après avoir **libéré tout ce qu'elle avait déjà alloué**.

---

## 5. `free`

```c
void	free(void *ptr);
```

Rend la zone au système. Règles :
- On ne peut libérer **que** une adresse renvoyée par `malloc`/`calloc`/`realloc` (ou une copie de cette adresse), **telle quelle**. Pas `s + 1`, pas une variable de la pile.
- **Une seule fois** par allocation (sinon : *double free*, crash).
- Après `free(p)`, `p` contient encore l'ancienne adresse mais elle est **invalide** : ne plus la lire (*use after free*). Une bonne habitude : `p = NULL;` juste après.
- `free(NULL)` est **autorisé et ne fait rien**. C'est pratique : pas besoin de tester avant.
- `free` ne met pas la zone à 0 ; il ne change pas la variable pointeur.

---

## 6. `sizeof` : calculer la bonne taille

`sizeof(type)` donne la taille d'un type en octets ; `sizeof(variable)` celle d'une variable.

| Tu veux allouer | Écris |
|---|---|
| `n` caractères | `malloc(sizeof(char) * n)` (ou `malloc(n)`) |
| `n` entiers | `malloc(sizeof(int) * n)` |
| `n` pointeurs de chaînes | `malloc(sizeof(char *) * n)` |
| un maillon de liste | `malloc(sizeof(t_list))` |

**Pièges** :
- `sizeof(char *)` est la taille d'un **pointeur** (8), pas d'un caractère (1) : dans `ft_split`, le tableau contient des pointeurs, donc `sizeof(char *)`.
- Pour une variable pointeur `p`, `sizeof(p)` donne **8**, pas la taille de la zone pointée. `sizeof(*p)` donne la taille de ce qui est pointé.

```c
// FICHIER: sizeof_malloc.c
#include <stdio.h>
#include <stdlib.h>

typedef struct s_demo
{
	void			*content;
	struct s_demo	*next;
}	t_demo;

int	main(void)
{
	char	*s;
	int		*tab;
	t_demo	*maillon;

	s = malloc(sizeof(char) * 10);
	tab = malloc(sizeof(int) * 5);
	maillon = malloc(sizeof(t_demo));
	if (!s || !tab || !maillon)
		return (1);
	printf("sizeof(char) = %zu, sizeof(int) = %zu, sizeof(t_demo) = %zu\n",
		sizeof(char), sizeof(int), sizeof(t_demo));
	printf("sizeof(s) = %zu (taille du POINTEUR, pas de la zone)\n", sizeof(s));
	printf("sizeof(*tab) = %zu (taille d'un élément)\n", sizeof(*tab));
	free(s);
	free(tab);
	free(maillon);
	return (0);
}
```

```text
sizeof(char) = 1, sizeof(int) = 4, sizeof(t_demo) = 16
sizeof(s) = 8 (taille du POINTEUR, pas de la zone)
sizeof(*tab) = 4 (taille d'un élément)
```

---

## 7. `calloc` et `realloc`

- **`calloc(count, size)`** : alloue `count × size` octets **mis à zéro**. C'est ce que recode `ft_calloc`. Il vérifie aussi que `count × size` ne dépasse pas la capacité d'un `size_t`.
- **`realloc(ptr, new_size)`** : agrandit ou réduit une zone existante, en gardant le contenu. Elle peut **déplacer** la zone : utilise **l'adresse renvoyée**, pas l'ancienne. Interdite à 42 (seules `malloc`, `free`, `write` sont autorisées dans la libft), mais utile à connaître.

```c
// FICHIER: calloc_demo.c
#include <stdio.h>
#include <stdlib.h>

int	main(void)
{
	int		*a;
	int		*b;
	int		i;

	a = malloc(sizeof(int) * 4);
	b = calloc(4, sizeof(int));
	if (!a || !b)
		return (1);
	i = 0;
	while (i < 4)
	{
		a[i] = i + 1;
		i++;
	}
	printf("calloc : ");
	i = 0;
	while (i < 4)
	{
		printf("%d ", b[i]);
		i++;
	}
	printf("(toujours des zéros)\n");
	free(a);
	free(b);
	return (0);
}
```

```text
calloc : 0 0 0 0 (toujours des zéros)
```

(On n'affiche pas le contenu de `malloc` non initialisé : il serait aléatoire.)

---

## 8. Allouer une chaîne : le `+ 1`

Une chaîne de `n` caractères occupe **`n + 1` octets**, à cause du `'\0'` final. Oublier le `+ 1` est l'erreur n°1 : tu écris un octet **hors de la zone** (dépassement de tas).

```c
len = ft_strlen(s);
res = malloc(sizeof(char) * (len + 1));
if (!res)
	return (NULL);
ft_memcpy(res, s, len);
res[len] = '\0';          /* ne jamais oublier de terminer */
```

Schéma pour `"abc"` (`len = 3`, 4 octets) :
```
indice :  0    1    2    3
         'a'  'b'  'c'  '\0'
```

```c
// FICHIER: chaine_malloc.c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

static char	*copie(const char *s)
{
	size_t	len;
	size_t	i;
	char	*res;

	len = strlen(s);
	res = malloc(sizeof(char) * (len + 1));
	if (!res)
		return (NULL);
	i = 0;
	while (i < len)
	{
		res[i] = s[i];
		i++;
	}
	res[len] = '\0';
	return (res);
}

int	main(void)
{
	char	*c;

	c = copie("abc");
	if (!c)
		return (1);
	printf("copie = \"%s\" (len %zu)\n", c, strlen(c));
	free(c);
	return (0);
}
```

```text
copie = "abc" (len 3)
```

---

## 9. Allouer un tableau de chaînes (`ft_split`)

Un `char **` demande **deux niveaux** d'allocation :
1. un **tableau de pointeurs** : `malloc(sizeof(char *) * (nb + 1))` (le `+ 1` est pour le `NULL` final) ;
2. **chaque chaîne** : un `malloc` par chaîne.

Pour libérer, **l'inverse** : d'abord chaque chaîne, puis le tableau.

```
tab ──► [ p0 ][ p1 ][ p2 ][ NULL ]
          │     │     │
          ▼     ▼     ▼
        "ab"   "c"   "def"
```

```c
// FICHIER: tableau_chaines.c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

static char	*dup_str(const char *s)
{
	char	*r;

	r = malloc(strlen(s) + 1);
	if (!r)
		return (NULL);
	strcpy(r, s);
	return (r);
}

static void	free_tab(char **tab)
{
	int	i;

	i = 0;
	while (tab[i])
	{
		free(tab[i]);
		i++;
	}
	free(tab);
}

int	main(void)
{
	char	**tab;
	int		i;

	tab = malloc(sizeof(char *) * 4);
	if (!tab)
		return (1);
	tab[0] = dup_str("ab");
	tab[1] = dup_str("c");
	tab[2] = dup_str("def");
	tab[3] = NULL;
	i = 0;
	while (tab[i])
	{
		printf("tab[%d] = \"%s\"\n", i, tab[i]);
		i++;
	}
	free_tab(tab);
	return (0);
}
```

```text
tab[0] = "ab"
tab[1] = "c"
tab[2] = "def"
```

Le `NULL` final sert de marqueur de fin : on ne connaît pas la taille du tableau, on s'arrête quand on le rencontre (comme le `\0` pour une chaîne).

---

## 10. Allouer une structure (`ft_lstnew`)

```c
t_list	*res;

res = malloc(sizeof(t_list));
if (!res)
	return (NULL);
res->content = content;
res->next = NULL;           /* sans cette ligne : valeur indéterminée ! */
return (res);
```

Une structure allouée par `malloc` n'est pas initialisée : **initialise tous ses champs**, en particulier les pointeurs (`NULL`).

---

## 11. Qui doit libérer quoi ? (la propriété)

À chaque allocation, pose-toi la question : **qui est responsable du `free` ?**

| Fonction | Ce qu'elle alloue | Qui libère |
|---|---|---|
| `ft_strdup`, `ft_substr`, `ft_strjoin`, `ft_strtrim`, `ft_itoa`, `ft_strmapi` | une chaîne | **l'appelant**, avec `free` |
| `ft_split` | tableau + chaînes | **l'appelant** : chaque chaîne, puis le tableau |
| `ft_calloc` | une zone | l'appelant |
| `ft_lstnew` | un maillon | l'appelant, via `ft_lstdelone` / `ft_lstclear` |
| `ft_lstmap` | une liste + les contenus créés par `f` | l'appelant, via `ft_lstclear(&liste, del)` |
| `ft_strchr`, `ft_memchr`, `ft_strnstr`... | **rien** | rien à libérer : ils renvoient une adresse **dans** la zone d'entrée |

Un exemple d'erreur : faire `free(ft_strchr(s, 'a'))` : ce pointeur est dans `s`, pas le début d'une allocation.

Et le cas `ft_lstmap` : le contenu produit par `f` appartient d'abord à la fonction. Si le `ft_lstnew` suivant échoue, il faut `del(content)` soi-même, sinon il **fuit**.

---

## 12. Les 6 erreurs classiques

| Erreur | Symptôme | Exemple |
|---|---|---|
| **Fuite mémoire** (*leak*) | la mémoire n'est jamais rendue | oublier `free` ; perdre le pointeur (`p = malloc(..); p = malloc(..);`) |
| **Double free** | crash `free(): double free detected` | `free(p); free(p);` |
| **Use after free** | lecture/écriture d'une zone libérée : comportement indéfini | `free(lst); lst->next` |
| **Dépassement de tas** | écrire hors de la zone : corrompt la mémoire | oublier le `+ 1` du `\0` |
| **Déréférencer `NULL`** | segmentation fault | ne pas tester le retour de `malloc` |
| **Libérer une mauvaise adresse** | crash | `free(s + 1)`, `free` d'une variable de la pile |

Chacune est détectable avec AddressSanitizer (voir `12-erreurs-debug-et-memoire.md`).

---

## 13. Patron de code : plusieurs allocations qui peuvent échouer

Quand une fonction fait plusieurs `malloc`, et que le 2ᵉ échoue, il faut **libérer le 1ᵉʳ avant de renvoyer `NULL`**. C'est le rôle de `free_tab` dans `ft_split` et de `ft_lstclear` dans `ft_lstmap`.

```c
// FICHIER: echec_partiel.c
#include <stdio.h>
#include <stdlib.h>

typedef struct s_paire
{
	char	*nom;
	int		*valeurs;
}	t_paire;

static int	fail_next = 0;

static void	*my_malloc(size_t n)
{
	if (fail_next && --fail_next == 0)
		return (NULL);
	return (malloc(n));
}

static t_paire	*creer(void)
{
	t_paire	*p;

	p = my_malloc(sizeof(t_paire));
	if (!p)
		return (NULL);
	p->nom = my_malloc(10);
	if (!p->nom)
	{
		free(p);
		return (NULL);
	}
	p->valeurs = my_malloc(sizeof(int) * 4);
	if (!p->valeurs)
	{
		free(p->nom);
		free(p);
		return (NULL);
	}
	return (p);
}

int	main(void)
{
	t_paire	*p;
	int		essai;

	essai = 0;
	while (essai <= 3)
	{
		fail_next = essai;
		p = creer();
		if (p)
		{
			printf("essai %d : succès\n", essai);
			free(p->valeurs);
			free(p->nom);
			free(p);
		}
		else
			printf("essai %d : échec proprement géré (aucune fuite)\n", essai);
		essai++;
	}
	return (0);
}
```

```text
essai 0 : succès
essai 1 : échec proprement géré (aucune fuite)
essai 2 : échec proprement géré (aucune fuite)
essai 3 : échec proprement géré (aucune fuite)
```

Ce programme simule un échec du 1ᵉʳ, 2ᵉ ou 3ᵉ `malloc` ; le détecteur de fuites ne signale rien : tout ce qui avait été alloué est libéré. C'est la qualité qu'on attend d'une fonction de la libft.

Règle d'or : **libère dans l'ordre inverse de la création**, et **chaque chemin de sortie** (succès ou échec) doit laisser la mémoire propre.

---

## 14. Vérifier ses fuites

Compile avec AddressSanitizer (le compilateur ajoute des vérifications) :

```
cc -Wall -Wextra -Werror -g -fsanitize=address main.c ft_*.c -o test
./test
```

S'il y a une fuite, le programme termine en affichant `LeakSanitizer: detected memory leaks` avec la ligne du `malloc` fautif. Autre outil : `valgrind --leak-check=full ./test`. Tout est détaillé dans `12-erreurs-debug-et-memoire.md`.

---

## 15. Exercices

1. Écris `char *repete(char c, int n)` qui renvoie une chaîne de `n` fois le caractère `c`. Quel est le nombre d'octets à allouer ?
2. Écris `int *carres(int n)` qui renvoie un tableau des `n` premiers carrés (0, 1, 4, 9...).
3. Que se passe-t-il si on fait `free(s); free(s);` ? Et `s = NULL; free(s);` ?

```c
// FICHIER: exos_malloc.c
#include <stdio.h>
#include <stdlib.h>

static char	*repete(char c, int n)
{
	char	*res;
	int		i;

	if (n < 0)
		return (NULL);
	res = malloc(sizeof(char) * (n + 1));
	if (!res)
		return (NULL);
	i = 0;
	while (i < n)
	{
		res[i] = c;
		i++;
	}
	res[n] = '\0';
	return (res);
}

static int	*carres(int n)
{
	int	*tab;
	int	i;

	if (n <= 0)
		return (NULL);
	tab = malloc(sizeof(int) * n);
	if (!tab)
		return (NULL);
	i = 0;
	while (i < n)
	{
		tab[i] = i * i;
		i++;
	}
	return (tab);
}

int	main(void)
{
	char	*r;
	int		*c;
	int		i;

	r = repete('x', 5);
	if (!r)
		return (1);
	printf("%s\n", r);
	free(r);
	c = carres(6);
	if (!c)
		return (1);
	i = 0;
	while (i < 6)
	{
		printf("%d ", c[i]);
		i++;
	}
	printf("\n");
	free(c);
	r = NULL;
	free(r);
	printf("free(NULL) : sans effet\n");
	return (0);
}
```

```text
xxxxx
0 1 4 9 16 25 
free(NULL) : sans effet
```

**Corrigé 1** : `n + 1` octets (les `n` caractères et le `\0`).
**Corrigé 3** : `free(s); free(s);` est un **double free** : crash ou corruption. `s = NULL; free(s);` est sans danger. D'où l'habitude `free(p); p = NULL;`.
