# Les types en C

Tout ce qu'on manipule en C a un **type**. Le type répond à deux questions :
1. **Combien d'octets** cette donnée occupe-t-elle en mémoire ?
2. **Comment interpréter** ces octets (un nombre ? un caractère ? une adresse ?)

Sans type, 4 octets ne sont que 32 bits : c'est le type qui dit « ceci est un `int` », « ceci est une adresse ».

## Sommaire
1. Les entiers : `char`, `short`, `int`, `long`, `long long`
2. `signed` et `unsigned`
3. `char` : un caractère est un petit nombre
4. `size_t`
5. `void` et `void *`
6. Les pointeurs : `int *`, `char **`, `t_list *`...
7. `struct`, `typedef` et `t_list`
8. Les pointeurs sur fonctions : `del`, `f`
9. `const`
10. Conversions implicites et casts
11. Vrai et faux
12. Tableau récapitulatif
13. Exercices

---

## 1. Les entiers

| Type | Taille habituelle (Linux 64 bits) | Usage typique |
|---|---|---|
| `char` | 1 octet | un caractère, ou un tout petit entier |
| `short` | 2 octets | rare |
| `int` | 4 octets | l'entier « par défaut » |
| `long` | 8 octets | grands entiers |
| `long long` | 8 octets | très grands entiers |

La taille exacte dépend de la machine : le standard garantit seulement un minimum. Le programme ci-dessous affiche les vraies valeurs de **cette** machine :

```c
// FICHIER: tailles.c
#include <stdio.h>
#include <limits.h>

int	main(void)
{
	printf("char      : %zu octet(s)\n", sizeof(char));
	printf("short     : %zu octet(s)\n", sizeof(short));
	printf("int       : %zu octet(s)\n", sizeof(int));
	printf("long      : %zu octet(s)\n", sizeof(long));
	printf("long long : %zu octet(s)\n", sizeof(long long));
	printf("size_t    : %zu octet(s)\n", sizeof(size_t));
	printf("char *    : %zu octet(s)\n", sizeof(char *));
	printf("INT_MIN   = %d\n", INT_MIN);
	printf("INT_MAX   = %d\n", INT_MAX);
	printf("UINT_MAX  = %u\n", UINT_MAX);
	printf("LONG_MAX  = %ld\n", LONG_MAX);
	printf("SIZE_MAX  = %zu\n", (size_t)-1);
	return (0);
}
```

```text
char      : 1 octet(s)
short     : 2 octet(s)
int       : 4 octet(s)
long      : 8 octet(s)
long long : 8 octet(s)
size_t    : 8 octet(s)
char *    : 8 octet(s)
INT_MIN   = -2147483648
INT_MAX   = 2147483647
UINT_MAX  = 4294967295
LONG_MAX  = 9223372036854775807
SIZE_MAX  = 18446744073709551615
```

À retenir :
- `sizeof(type)` donne la taille en octets (et son résultat est un `size_t`).
- Un `int` sur 4 octets (32 bits) va de **-2 147 483 648** à **2 147 483 647**.
- Un pointeur (`char *`) fait 8 octets sur une machine 64 bits : c'est une adresse.
- Les constantes `INT_MIN`, `INT_MAX`, `LONG_MAX`... viennent de `<limits.h>`.

---

## 2. `signed` et `unsigned`

Par défaut, un entier est **signé** : il peut être négatif. Avec `unsigned`, il ne peut pas l'être, mais va deux fois plus haut.

| Type (4 octets) | Valeurs |
|---|---|
| `int` (signé) | -2 147 483 648 à 2 147 483 647 |
| `unsigned int` | 0 à 4 294 967 295 |

`unsigned` seul veut dire `unsigned int`. On le trouve dans la libft : `unsigned int i` (compteur), `unsigned int start` (de `ft_substr`).

### Le piège n°1 : un non signé ne devient jamais négatif
Quand on descend sous 0, il **repart à la valeur maximale** (on dit qu'il « boucle ») :

```c
// FICHIER: unsigned_piege.c
#include <stdio.h>

#pragma GCC diagnostic ignored "-Wsign-compare"

int	main(void)
{
	unsigned int	u;
	size_t			n;
	int				a;
	unsigned int	b;

	u = 0;
	u = u - 1;
	printf("0 - 1 en unsigned int = %u\n", u);
	n = 0;
	printf("n - 1 avec n = 0      = %zu\n", n - 1);
	a = -1;
	b = 1;
	if (a < b)
		printf("-1 < 1 : vrai\n");
	else
		printf("-1 < 1 : FAUX (le -1 devient un énorme nombre non signé)\n");
	return (0);
}
```

```text
0 - 1 en unsigned int = 4294967295
n - 1 avec n = 0      = 18446744073709551615
-1 < 1 : FAUX (le -1 devient un énorme nombre non signé)
```

Trois conséquences concrètes dans la libft :
- Une boucle `while (i >= 0)` avec `i` non signé ne s'arrête **jamais** (`ft_strrchr` garde donc un `int`).
- `n - 1` quand `n == 0` donne un nombre gigantesque (`ft_strlcpy` teste `if (!n)` **avant**).
- Comparer un signé et un non signé donne des résultats surprenants : le compilateur avertit (`-Wsign-compare`), et `-Werror` transforme l'avertissement en erreur.

### Le piège n°2 : le dépassement d'un `int` signé
`INT_MAX + 1` n'est pas défini par le standard (comportement indéfini). C'est pour ça que `ft_itoa` et `ft_putnbr_fd` copient `n` dans un type plus large **avant** de prendre l'opposé : `-INT_MIN` ne tient pas dans un `int`.

---

## 3. `char` : un caractère est un petit nombre

Un `char` est un entier d'**1 octet**. Le caractère `'A'` est simplement le nombre 65 (table ASCII).

```c
// FICHIER: char_nombre.c
#include <stdio.h>

int	main(void)
{
	char	c;
	int		i;
	char	grand;

	c = 'A';
	printf("%c vaut %d\n", c, c);
	c = c + 1;
	printf("après + 1 : %c vaut %d\n", c, c);
	printf("'7' - '0' = %d\n", '7' - '0');
	i = 300;
	printf("(char)300 = %d\n", (char)i);
	grand = (char)200;
	printf("(char)200 = %d, (unsigned char)200 = %d\n", grand, (unsigned char)grand);
	return (0);
}
```

```text
A vaut 65
après + 1 : B vaut 66
'7' - '0' = 7
(char)300 = 44
(char)200 = -56, (unsigned char)200 = 200
```

Ce qu'il faut comprendre :
- `%c` affiche le nombre **comme caractère**, `%d` comme nombre : même donnée, deux lectures.
- `'7' - '0'` vaut 7 : c'est la façon de transformer un caractère chiffre en valeur (`ft_atoi`).
- Un `char` peut être **signé ou non** selon la machine. Ici, 200 devient -56 : un octet ≥ 128 est négatif si `char` est signé. C'est pourquoi les fonctions de comparaison de la libft castent en **`unsigned char`** (`ft_strncmp`, `ft_memcmp`, `ft_memchr`).
- Trop grand pour un `char` ? Il garde seulement les bits du bas (300 devient 44).

---

## 4. `size_t`

`size_t` est le type **officiel pour les tailles et les longueurs** : le nombre d'octets d'une zone, la longueur d'une chaîne, `n` dans `memcpy`.

- C'est un entier **non signé** (donc ne descend pas sous 0, voir §2).
- Il est assez grand pour la plus grande zone mémoire possible (8 octets sur 64 bits).
- On l'affiche avec `%zu`.
- Il vient de `<stddef.h>` (déjà inclus par `libft.h`).

C'est le type de retour de `sizeof`, `ft_strlen`, `ft_strlcpy`, et le type des paramètres `n`, `len`, `count`, `size` de nombreuses fonctions.

---

## 5. `void` et `void *`

`void` veut dire **« rien / pas de type »**. Trois usages :

1. **Une fonction qui ne renvoie rien** : `void ft_putchar_fd(char c, int fd)`. On n'écrit pas `return (valeur);`.
2. **Une fonction sans paramètre** : `int main(void)`.
3. **`void *` : une adresse sans type**, c'est-à-dire « l'adresse de n'importe quoi ».

`void *` est le type de `malloc`, de `ft_memcpy`, de `content` dans `t_list`. Son pouvoir et sa limite :

| On peut | On ne peut pas |
|---|---|
| le stocker, le copier, le comparer à `NULL` | le **déréférencer** (`*p`) : on ne sait pas quelle taille lire |
| l'affecter à n'importe quel pointeur (en C) | faire `p[i]` ou `p + 1` : on ne sait pas la taille d'un élément |

C'est pour ça qu'on **caste** avant de s'en servir :

```c
((char *)dst)[i] = ((char *)src)[i];   /* je décide : "lis ça comme des octets" */
```

---

## 6. Les pointeurs

Un pointeur est une variable qui contient une **adresse mémoire**. Son type dit **ce qu'on trouve à cette adresse**.

| Déclaration | Se lit | Exemple dans la libft |
|---|---|---|
| `int *p` | adresse d'un `int` | |
| `char *s` | adresse d'un `char` : en pratique, le début d'une **chaîne** | `ft_strlen(const char *s)` |
| `const char *s` | idem, mais on ne modifiera pas ce qui est pointé | presque toutes les entrées |
| `void *p` | adresse de n'importe quoi | `ft_memset`, `content` |
| `char **tab` | adresse d'un `char *` : un **tableau de chaînes** | retour de `ft_split` |
| `t_list *lst` | adresse d'un maillon | `ft_lstsize` |
| `t_list **lst` | adresse d'une variable `t_list *` (l'adresse de la tête) | `ft_lstadd_back` |

Règle de lecture : on lit de la droite vers la gauche à partir du nom. `char **tab` : « `tab` est un pointeur vers un pointeur vers un `char` ».

Le détail des pointeurs est dans `04-pointeurs.md`.

---

## 7. `struct`, `typedef` et `t_list`

Une **structure** regroupe plusieurs données de types différents sous un seul nom :

```c
struct s_list
{
	void			*content;
	struct s_list	*next;
};
```

`typedef` donne un **nouveau nom** à un type existant. Avec lui, on écrit `t_list` au lieu de `struct s_list` :

```c
typedef struct s_list
{
	void			*content;
	struct s_list	*next;
}	t_list;
```

Dans la définition, on écrit `struct s_list *next` car le nom `t_list` n'existe pas encore à cet endroit.

On accède aux champs avec `.` (sur une structure) ou `->` (sur un pointeur vers une structure). Détails dans `08-struct-typedef-enum.md`.

---

## 8. Les pointeurs sur fonctions

Une fonction a une adresse, comme une variable. On peut la ranger dans un pointeur et la passer à une autre fonction (un **callback**).

Syntaxe : `type_retour (*nom)(types_des_paramètres)`. Les parenthèses autour de `*nom` sont obligatoires.

| Déclaration | Se lit | Utilisé dans |
|---|---|---|
| `void (*del)(void *)` | `del` : fonction qui prend une adresse, ne renvoie rien | `ft_lstdelone`, `ft_lstclear` (souvent `free`) |
| `void (*f)(void *)` | idem, appelée `f` | `ft_lstiter` |
| `void *(*f)(void *)` | `f` : prend une adresse, **renvoie** une adresse | `ft_lstmap` |
| `char (*f)(unsigned int, char)` | prend un indice et un caractère, renvoie un caractère | `ft_strmapi` |
| `void (*f)(unsigned int, char *)` | prend un indice et l'adresse d'un caractère | `ft_striteri` |

Attention à la différence entre `void *(*f)(void *)` (pointeur vers une fonction qui renvoie un `void *`) et `void *f(void *)` (simple déclaration d'une fonction qui renvoie un `void *`).

Plus de détails : `07-fonctions-et-portee.md` et le cours du dossier `07-pointeurs-sur-fonctions`.

---

## 9. `const`

`const` promet qu'on **ne modifiera pas** la donnée. Le compilateur refuse toute modification.

```c
size_t	ft_strlen(const char *s);   /* je lis s, je ne l'écris pas */
```

Attention à la position :

| Déclaration | Ce qui est constant |
|---|---|
| `const char *s` | les caractères pointés (on ne peut pas faire `s[0] = 'a'`), mais `s` peut changer de cible |
| `char *const s` | le pointeur `s` lui-même (il ne peut plus changer de cible) |
| `const char *const s` | les deux |

Dans la libft on rencontre surtout `const char *`. D'où les casts `(char *)` dans `ft_strchr` : on retire volontairement le `const` pour renvoyer un `char *`.

---

## 10. Conversions implicites et casts

Quand on mélange des types, le compilateur **convertit** automatiquement. Un **cast** est une conversion écrite explicitement : `(type)valeur`.

| Cast | Pourquoi |
|---|---|
| `(char)c` | `c` est un `int` ; on veut le comparer à un `char` (`ft_strchr`) |
| `(unsigned char)s1[i]` | lire un octet entre 0 et 255, sans signe (`ft_strncmp`) |
| `(unsigned char *)s` | pouvoir indexer un `void *` octet par octet (`ft_memchr`) |
| `(char *)s` | retirer un `const` pour renvoyer un `char *` |
| `(size_t) -1` | la plus grande valeur d'un `size_t` (`ft_calloc`) |
| `(long long)n` | passer à un type plus large (`ft_itoa`) |
| `(void)x` | dire « je n'utilise pas cette variable volontairement » |

Un cast **ne change pas** la donnée en mémoire : il change la façon dont le compilateur la lit. Sauf quand on convertit entre types de tailles différentes (alors des bits sont ajoutés ou perdus).

Règle de prudence : n'ajoute un cast que si tu sais exactement pourquoi. Un cast mal placé fait taire un avertissement utile.

---

## 11. Vrai et faux

Il n'y a **pas de type booléen** en C :
- **0 = faux**
- **tout le reste = vrai**

Donc :
- `if (i)` est vrai si `i` n'est pas 0 ; `if (!i)` est vrai si `i` vaut 0.
- `if (s)` est vrai si le pointeur `s` n'est pas `NULL` ; `if (!s)` est vrai s'il est `NULL`.
- `while (str[i])` s'arrête sur `'\0'` (qui vaut 0).
- Une comparaison (`a < b`, `a == b`) produit 1 si vraie, 0 si fausse : `sign = (nb < 0);` dans `ft_itoa`.

`NULL` est le pointeur nul (l'adresse 0 : « ne pointe vers rien »).

---

## 12. Tableau récapitulatif des types de la libft

| Type | Signification | Où |
|---|---|---|
| `int` | entier signé ; aussi les « caractères » des `is*` | `ft_isalpha`, `ft_atoi` |
| `char` | un caractère (1 octet) | `ft_putchar_fd` |
| `unsigned char` | un octet de 0 à 255 | les casts de `ft_mem*` |
| `unsigned int` | entier ≥ 0 | `ft_lstsize`, `start` de `ft_substr` |
| `long`, `long long` | grand entier signé | `ft_itoa`, `ft_putnbr_fd` |
| `size_t` | taille / longueur (entier non signé) | `ft_strlen`, tous les `n` |
| `void` | « rien » | `void ft_bzero(...)` |
| `void *` | adresse sans type | `ft_memcpy`, `content` |
| `char *` | chaîne (modifiable) | `ft_strdup` (valeur de retour) |
| `const char *` | chaîne en lecture seule | arguments d'entrée |
| `char **` | tableau de chaînes | `ft_split` |
| `t_list` | un maillon de liste chaînée | `libft.h` |
| `t_list *` | adresse d'un maillon (= une liste) | `ft_lstnew` |
| `t_list **` | adresse de la tête de liste | `ft_lstadd_front` |
| `void (*del)(void *)` | fonction de libération du contenu | `ft_lstclear` |
| `void (*f)(...)` | fonction à appliquer (callback) | `ft_lstiter`, `ft_strmapi` |

---

## 13. Exercices

Dis ce que signifie chaque déclaration, sans regarder le corrigé.

1. `unsigned int i;`
2. `const char *s;`
3. `char **tab;`
4. `t_list **lst;`
5. `void *(*f)(void *);`
6. `char (*f)(unsigned int, char);`
7. `size_t n;`
8. `void ft_truc(void);`

**Corrigé**
1. Un entier non signé (≥ 0), 4 octets en général.
2. Un pointeur vers des caractères qu'on ne modifiera pas : une chaîne en lecture seule.
3. Un pointeur vers un pointeur vers un `char` : un tableau de chaînes.
4. L'adresse d'une variable de type `t_list *` : l'adresse de la tête d'une liste.
5. Un pointeur vers une fonction qui prend un `void *` et renvoie un `void *`.
6. Un pointeur vers une fonction qui prend un `unsigned int` et un `char`, et renvoie un `char`.
7. Une taille ou une longueur (entier non signé).
8. Le prototype d'une fonction sans paramètre qui ne renvoie rien.
