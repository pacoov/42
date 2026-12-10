# Les pointeurs

Le pointeur est LA notion qui bloque le plus en C. Ici, on la reprend depuis zéro, avec des schémas.

## Sommaire
1. La mémoire est une suite de cases numérotées
2. Qu'est-ce qu'un pointeur ?
3. Les deux opérateurs : `&` et `*`
4. Pourquoi les pointeurs ? (passer par adresse)
5. L'arithmétique des pointeurs
6. `p[i]` n'est que `*(p + i)`
7. `->` : accéder à un champ via un pointeur
8. `NULL`
9. Les pointeurs sur pointeurs (`**`)
10. `void *` et les casts
11. Pointeurs sur fonctions
12. Les erreurs classiques
13. Lire une déclaration
14. Exercices

---

## 1. La mémoire est une suite de cases numérotées

Imagine la mémoire comme une immense rangée de cases d'1 octet, chacune avec un **numéro** : son **adresse**.

```
adresse :  1000  1001  1002  1003  1004  1005 ...
contenu :  [ 'a'][ 'b'][ 'c'][ \0 ][ ... ]
```

Une variable occupe une ou plusieurs cases (un `char` : 1, un `int` : 4). Son **adresse** est le numéro de sa première case.

---

## 2. Qu'est-ce qu'un pointeur ?

Un pointeur est une variable dont **la valeur est une adresse**. Le type du pointeur dit ce qu'on suppose trouver à cette adresse.

```c
int	n;
int	*p;     /* p peut contenir l'adresse d'un int */

n = 42;
p = &n;     /* p contient l'adresse de n */
```

```
      n                p
  ┌──────────┐     ┌──────────┐
  │    42    │ ◄── │ &n (ex.  │
  └──────────┘     │  0x7ffc) │
   adresse 0x7ffc  └──────────┘
```

On dit : « `p` **pointe vers** `n` ».

---

## 3. Les deux opérateurs : `&` et `*`

| Opérateur | Nom | Sens | Exemple |
|---|---|---|---|
| `&x` | adresse de | « donne-moi l'adresse de `x` » | `p = &n;` |
| `*p` | déréférencement | « va à l'adresse `p` et prends ce qu'il y a » | `*p = 7;` |

Attention : le `*` a **deux rôles** selon l'endroit :
- dans une **déclaration** (`int *p;`) : « `p` est un pointeur » ;
- dans une **expression** (`*p = 7;`) : « le contenu pointé par `p` ».

```c
// FICHIER: pointeur_base.c
#include <stdio.h>

int	main(void)
{
	int	n;
	int	*p;

	n = 42;
	p = &n;
	printf("n = %d\n", n);
	printf("*p = %d (la valeur à l'adresse contenue dans p)\n", *p);
	*p = 7;
	printf("après *p = 7 : n = %d (n a changé !)\n", n);
	printf("p == &n ? %s\n", p == &n ? "oui" : "non");
	return (0);
}
```

```text
n = 42
*p = 42 (la valeur à l'adresse contenue dans p)
après *p = 7 : n = 7 (n a changé !)
p == &n ? oui
```

Modifier `*p`, c'est modifier `n` : `p` et `n` désignent la même case.

---

## 4. Pourquoi les pointeurs ? Passer par adresse

En C, les arguments sont passés **par valeur** : la fonction reçoit une **copie**. Modifier la copie ne change pas l'original.

```c
// FICHIER: par_valeur.c
#include <stdio.h>

static void	rate(int x)
{
	x = 99;
	printf("  dans rate : x = %d (la copie)\n", x);
}

static void	reussi(int *x)
{
	*x = 99;
}

int	main(void)
{
	int	a;

	a = 1;
	rate(a);
	printf("après rate(a)    : a = %d (copie modifiée, pas a)\n", a);
	reussi(&a);
	printf("après reussi(&a) : a = %d (on a donné l'adresse de a)\n", a);
	return (0);
}
```

```text
  dans rate : x = 99 (la copie)
après rate(a)    : a = 1 (copie modifiée, pas a)
après reussi(&a) : a = 99 (on a donné l'adresse de a)
```

C'est la raison d'être de `size_t *i` dans `copy_word` (`ft_split`) : la fonction avance l'indice **de l'appelant**. Et de `t_list **lst` : pour changer la tête de la liste de l'appelant.

Autre raison : on évite de **copier** de gros blocs. On passe seulement leur adresse (8 octets).

---

## 5. L'arithmétique des pointeurs

Ajouter 1 à un pointeur le déplace d'**un élément** (pas d'un octet !) : la taille du type pointé.

| Pointeur | `p + 1` avance de |
|---|---|
| `char *` | 1 octet |
| `int *` | 4 octets |
| `t_list *` | `sizeof(t_list)` octets |
| `void *` | (non autorisé en C standard : taille inconnue) |

```c
// FICHIER: arith_ptr.c
#include <stdio.h>

int	main(void)
{
	char	*s;
	int		tab[3];
	int		*p;

	s = "hello";
	printf("s      = \"%s\"\n", s);
	printf("s + 1  = \"%s\"\n", s + 1);
	printf("s + 4  = \"%s\"\n", s + 4);
	tab[0] = 10;
	tab[1] = 20;
	tab[2] = 30;
	p = tab;
	printf("*p = %d, *(p + 1) = %d, *(p + 2) = %d\n", *p, *(p + 1), *(p + 2));
	printf("(p + 1) - p = %ld élément(s), en octets : %ld\n",
		(long)((p + 1) - p), (long)((char *)(p + 1) - (char *)p));
	return (0);
}
```

```text
s      = "hello"
s + 1  = "ello"
s + 4  = "o"
*p = 10, *(p + 1) = 20, *(p + 2) = 30
(p + 1) - p = 1 élément(s), en octets : 4
```

Utile à retenir : `s + 1` est **la chaîne privée de son premier caractère**. `ft_strchr` renvoie ainsi un pointeur : `&s[i]` est équivalent à `s + i`.

Soustraire deux pointeurs (du même tableau) donne un nombre d'éléments.

---

## 6. `p[i]` n'est que `*(p + i)`

Les crochets sont un raccourci : **`p[i]` ≡ `*(p + i)`**. C'est pourquoi on peut indexer un pointeur aussi bien qu'un tableau. Et `&p[i]` ≡ `p + i`.

```c
// FICHIER: crochets.c
#include <stdio.h>

int	main(void)
{
	char	*s;

	s = "abcd";
	printf("s[2]      = '%c'\n", s[2]);
	printf("*(s + 2)  = '%c'\n", *(s + 2));
	printf("&s[2]     = \"%s\" (adresse du 3e caractère)\n", &s[2]);
	printf("s + 2     = \"%s\" (même chose)\n", s + 2);
	return (0);
}
```

```text
s[2]      = 'c'
*(s + 2)  = 'c'
&s[2]     = "cd" (adresse du 3e caractère)
s + 2     = "cd" (même chose)
```

Dans `ft_memcpy`, on ne peut pas écrire `dst[i]` car `dst` est un `void *` (taille d'élément inconnue) : on le caste d'abord, `((char *)dst)[i]`.

---

## 7. `->` : accéder à un champ via un pointeur

Pour une structure : `x.champ` si `x` est la structure, `p->champ` si `p` est un **pointeur** vers elle. `p->champ` est le raccourci de `(*p).champ`.

```c
t_list	*node;

node->content    /* ≡ (*node).content */
node->next
```

C'est ce qui permet de **chaîner** : `lst->next->next` est le troisième maillon (à condition qu'aucun maillon intermédiaire ne soit `NULL`).

---

## 8. `NULL`

`NULL` est le pointeur « qui ne pointe vers rien » (l'adresse 0). On l'utilise comme :
- **signal d'échec** : `malloc` renvoie `NULL`, `ft_strchr` renvoie `NULL` quand rien n'est trouvé ;
- **fin de structure** : `next == NULL` est le dernier maillon ; `tab[k] == NULL` termine le tableau de `ft_split` ;
- **valeur initiale sûre** : un pointeur mis à `NULL` ne peut pas être confondu avec une adresse valide.

**Déréférencer `NULL` (`*p`, `p->x`, `p[0]`) plante** : *segmentation fault*. D'où les gardes `if (!lst) return ;`.

---

## 9. Les pointeurs sur pointeurs (`**`)

Un pointeur est une variable : elle a donc **elle-même une adresse**, qu'on peut stocker dans un autre pointeur. `char **` est un « pointeur vers un `char *` ».

Deux usages très différents dans la libft :

### a) Un tableau de chaînes (`ft_split`)
```
tab (char **) ──► [ char * ][ char * ][ char * ][ NULL ]
                     │          │          │
                     ▼          ▼          ▼
                   "ab"        "c"       "def"
```
`tab[1]` est un `char *` (la 2ᵉ chaîne) ; `tab[1][0]` est un `char` (son premier caractère).

### b) Modifier un pointeur de l'appelant (`t_list **lst`)
Pour qu'une fonction puisse **changer la variable pointeur** de l'appelant (par exemple la tête de liste), il lui faut **l'adresse de cette variable**.

```c
// FICHIER: double_ptr.c
#include <stdio.h>

static void	rate(int *p)
{
	static int	autre = 99;

	p = &autre;
	printf("  dans rate : *p = %d (la copie locale de p)\n", *p);
}

static void	reussi(int **p)
{
	static int	autre = 99;

	*p = &autre;
}

int	main(void)
{
	int	n;
	int	*ptr;

	n = 1;
	ptr = &n;
	rate(ptr);
	printf("après rate    : *ptr = %d (ptr inchangé)\n", *ptr);
	reussi(&ptr);
	printf("après reussi  : *ptr = %d (ptr pointe ailleurs)\n", *ptr);
	return (0);
}
```

```text
  dans rate : *p = 99 (la copie locale de p)
après rate    : *ptr = 1 (ptr inchangé)
après reussi  : *ptr = 99 (ptr pointe ailleurs)
```

Même idée que le §4 (`int x` → `int *x`), mais un niveau au-dessus : pour modifier un `int`, on passe un `int *` ; pour modifier un `int *`, on passe un `int **`. Pour modifier une tête de liste `t_list *`, on passe un `t_list **`.

Dans `ft_lstadd_front(t_list **lst, t_list *new)` :
- `lst` : adresse de la variable de l'appelant qui contient la tête ;
- `*lst` : la tête elle-même (un `t_list *`) ;
- `*lst = new;` : change la tête chez l'appelant.

---

## 10. `void *` et les casts

`void *` est l'adresse « sans type ». On ne peut ni la déréférencer ni faire d'arithmétique dessus : il faut la **caster**.

```c
((unsigned char *)s)[i]     /* lis le i-ème OCTET de la zone s */
```

Se lit de l'intérieur : `(unsigned char *)s` « considère `s` comme l'adresse d'octets » ; `[i]` prend l'octet `i`.

Un cast de pointeur ne change **ni l'adresse, ni les données** : seulement la manière de les lire.

---

## 11. Pointeurs sur fonctions

Une fonction a aussi une adresse. On peut la stocker et l'appeler indirectement :

```c
void	(*del)(void *);   /* del : pointeur vers une fonction (void *) -> void */

del = free;               /* on range l'adresse de free (sans parenthèses) */
del(ptr);                 /* appelle free(ptr) */
```

Cours dédié : `07-pointeurs-sur-fonctions/cours.md` et `07-fonctions-et-portee.md`.

---

## 12. Les erreurs classiques

| Erreur | Exemple | Conséquence |
|---|---|---|
| Déréférencer `NULL` | `*p` avec `p == NULL` | segfault |
| Pointeur non initialisé | `int *p; *p = 3;` | écrit n'importe où |
| Pointeur vers une variable locale renvoyée | `return (&local);` | adresse invalide dès la sortie |
| Pointeur pendant (*dangling*) | `free(p); *p` | comportement indéfini |
| Confondre `p` et `*p` | `p = 5` au lieu de `*p = 5` | erreur ou bug |
| Confondre `*p++` et `(*p)++` | | avance l'adresse **ou** incrémente la valeur |
| Lire hors limites | `s[len + 5]` | lecture hors zone |

Précision sur `*p++` : `++` a priorité sur `*`, donc `*p++` = « prends `*p`, **puis** avance `p` ». Pour incrémenter la valeur : `(*p)++`.

---

## 13. Lire une déclaration

Méthode : on part du **nom**, on lit à droite puis à gauche, en alternant, en respectant les parenthèses.

| Déclaration | Lecture |
|---|---|
| `int *p` | `p` est un pointeur vers un `int` |
| `const char *s` | `s` est un pointeur vers un `char` constant |
| `char **tab` | `tab` est un pointeur vers un pointeur vers un `char` |
| `int tab[3]` | `tab` est un tableau de 3 `int` |
| `void (*f)(int)` | `f` est un pointeur vers une fonction qui prend un `int` et ne renvoie rien |
| `void *(*f)(void *)` | `f` est un pointeur vers une fonction qui prend un `void *` et renvoie un `void *` |

---

## 14. Exercices

1. Écris `void echange(int *a, int *b)` qui échange les valeurs de deux entiers.
2. Écris `void avance_espaces(char **s)` qui fait avancer le pointeur `*s` jusqu'au premier caractère qui n'est pas un espace.
3. Qu'affiche `char *s = "abc"; printf("%c", *(s + 1));` ?

```c
// FICHIER: exos_pointeurs.c
#include <stdio.h>

static void	echange(int *a, int *b)
{
	int	tmp;

	tmp = *a;
	*a = *b;
	*b = tmp;
}

static void	avance_espaces(char **s)
{
	while (**s == ' ')
		(*s)++;
}

int	main(void)
{
	int		x;
	int		y;
	char	*texte;

	x = 1;
	y = 2;
	echange(&x, &y);
	printf("x = %d, y = %d\n", x, y);
	texte = "    bonjour";
	avance_espaces(&texte);
	printf("texte = \"%s\"\n", texte);
	return (0);
}
```

```text
x = 2, y = 1
texte = "bonjour"
```

**Corrigé 3** : `b` (`*(s + 1)` ≡ `s[1]`, le deuxième caractère).

Dans `avance_espaces`, `**s` est le **caractère** pointé, `*s` est le pointeur sur la chaîne, et `(*s)++` avance **ce pointeur chez l'appelant**. Les parenthèses sont nécessaires : `*s++` ferait autre chose.
