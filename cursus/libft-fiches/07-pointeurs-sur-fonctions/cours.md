# Cours : les pointeurs sur fonctions (callbacks)

Fonctions concernées : `ft_strmapi`, `ft_striteri`. On les retrouve aussi dans `ft_lstiter`, `ft_lstmap`, `ft_lstdelone`, `ft_lstclear` (dossier 09).

Prérequis : `00-bases-du-c/04-pointeurs.md` (§11) et `07-fonctions-et-portee.md` (§10).

## Sommaire
1. Une fonction a une adresse
2. Déclarer un pointeur de fonction
3. Appeler une fonction par son pointeur
4. Passer une fonction en paramètre : le callback
5. Lire les types des callbacks de la libft
6. `ft_striteri` : appliquer **sur place**
7. `ft_strmapi` : créer une **nouvelle** chaîne
8. Différence `striteri` / `strmapi`
9. Écrire de bonnes fonctions de rappel
10. Passer `free` ou `NULL` comme callback
11. Les pièges
12. Exercices avec corrigés

---

## 1. Une fonction a une adresse

Quand le programme est chargé, le **code** de chaque fonction est quelque part en mémoire. Son **nom**, utilisé sans parenthèses, désigne cette adresse.

```
ft_toupper  ──► [ code machine de ft_toupper... ]   (adresse 0x4011a0, par exemple)
```

On peut donc **ranger** cette adresse dans une variable, la **copier**, la **passer** à une autre fonction, puis **appeler** la fonction à partir de l'adresse.

```c
// FICHIER: adresse_fonction.c
#include "libft.h"
#include <stdio.h>

int	main(void)
{
	printf("ft_toupper et ft_tolower sont à des adresses différentes : %s\n",
		(void *)ft_toupper != (void *)ft_tolower ? "oui" : "non");
	printf("ft_toupper('a') = %c\n", ft_toupper('a'));
	return (0);
}
```

```text
ft_toupper et ft_tolower sont à des adresses différentes : oui
ft_toupper('a') = A
```

---

## 2. Déclarer un pointeur de fonction

Forme générale :

```
type_retour (*nom)(type_param1, type_param2, ...)
```

Les **parenthèses autour de `*nom`** sont obligatoires. Sans elles :
- `int (*f)(int)` : `f` est un **pointeur** vers une fonction `int → int` ;
- `int *f(int)` : `f` est une **fonction** qui renvoie un `int *`.

Exemples :

| Déclaration | Signifie |
|---|---|
| `int (*f)(int)` | fonction qui prend un `int` et renvoie un `int` (comme `ft_toupper`) |
| `void (*f)(void *)` | prend une adresse, ne renvoie rien (comme `free`) |
| `char (*f)(unsigned int, char)` | prend un indice et un caractère, renvoie un caractère |
| `void (*f)(unsigned int, char *)` | prend un indice et l'adresse d'un caractère |
| `void *(*f)(void *)` | prend une adresse, renvoie une adresse |

---

## 3. Appeler une fonction par son pointeur

Deux écritures équivalentes :

```c
(*f)(arguments);   /* explicite : on déréférence le pointeur */
f(arguments);      /* abrégé : le C accepte aussi */
```

La libft utilise `(*f)(i, &s[i])` dans `ft_striteri`, mais `f(lst->content)` dans `ft_lstiter` : **les deux sont corrects**.

Pour **donner** une valeur à un pointeur de fonction, on écrit le **nom de la fonction sans parenthèses** (parfois précédé de `&`) :

```c
// FICHIER: ptr_fonction.c
#include "libft.h"
#include <stdio.h>

static int	triple(int x)
{
	return (x * 3);
}

int	main(void)
{
	int	(*f)(int);

	f = triple;
	printf("f(5) = %d\n", f(5));
	printf("(*f)(5) = %d\n", (*f)(5));
	f = ft_toupper;
	printf("f('b') = %c\n", f('b'));
	return (0);
}
```

```text
f(5) = 15
(*f)(5) = 15
f('b') = B
```

La **même variable** `f` appelle d'abord `triple`, puis `ft_toupper`, parce que les deux ont le **même type** : `int → int`. Le **type** du pointeur (paramètres et retour) doit **correspondre exactement** à la fonction.

**Erreur fréquente** : `f = triple();` appelle `triple` et range son **résultat**. Sans parenthèses : `f = triple;`.

---

## 4. Passer une fonction en paramètre : le callback

Le gros intérêt : une fonction **générique** fait la boucle, et **tu choisis** ce qu'elle fait à chaque étape. La fonction passée s'appelle un **callback** (fonction de rappel : l'autre fonction la « rappelle »).

```c
// FICHIER: callback_base.c
#include <stdio.h>

static void	pour_chaque(int *tab, int n, void (*action)(int))
{
	int	i;

	i = 0;
	while (i < n)
	{
		action(tab[i]);
		i++;
	}
}

static void	affiche(int v)
{
	printf("<%d>", v);
}

static void	affiche_double(int v)
{
	printf("<%d>", v * 2);
}

int	main(void)
{
	int	t[4];

	t[0] = 1;
	t[1] = 2;
	t[2] = 3;
	t[3] = 4;
	pour_chaque(t, 4, affiche);
	printf("\n");
	pour_chaque(t, 4, affiche_double);
	printf("\n");
	return (0);
}
```

```text
<1><2><3><4>
<2><4><6><8>
```

`pour_chaque` ne connaît pas ce que fait `action`. C'est le **principe** de `ft_striteri`, `ft_strmapi`, `ft_lstiter`, `ft_lstmap`.

---

## 5. Lire les types des callbacks de la libft

| Fonction | Paramètre callback | Lecture |
|---|---|---|
| `ft_striteri(char *s, void (*f)(unsigned int, char *))` | `f` | reçoit **l'indice** et **l'adresse** du caractère ; ne renvoie rien |
| `ft_strmapi(char const *s, char (*f)(unsigned int, char))` | `f` | reçoit **l'indice** et le **caractère** ; renvoie le **nouveau caractère** |
| `ft_lstiter(t_list *lst, void (*f)(void *))` | `f` | reçoit le `content` ; ne renvoie rien |
| `ft_lstmap(t_list *lst, void *(*f)(void *), void (*del)(void *))` | `f`, `del` | `f` reçoit un `content` et renvoie le **nouveau** `content` ; `del` libère un `content` |
| `ft_lstdelone(t_list *lst, void (*del)(void *))` | `del` | libère le `content` |
| `ft_lstclear(t_list **lst, void (*del)(void *))` | `del` | idem pour chaque maillon |

Pourquoi `void *` pour `content` ? Parce qu'une liste peut contenir **n'importe quoi** : le type est effacé, et c'est **à toi** de savoir ce qu'il y a derrière.

---

## 6. `ft_striteri` : appliquer **sur place**

```c
void	ft_striteri(char *s, void (*f)(unsigned int, char *))
{
	unsigned int	i;

	i = 0;
	while (s[i])
	{
		(*f)(i, &s[i]);
		i++;
	}
}
```

Pour chaque caractère, on appelle `f` avec :
- `i` : l'**indice** ;
- `&s[i]` : l'**adresse** du caractère (donc `f` peut le **modifier** directement).

La chaîne est modifiée **sur place** (rien n'est alloué). Le premier paramètre est `char *` (pas `const`) car on modifie.

```c
// FICHIER: striteri_demo.c
#include "libft.h"
#include <stdio.h>
#include <string.h>

static void	majuscule_paire(unsigned int i, char *c)
{
	if (i % 2 == 0)
		*c = ft_toupper(*c);
}

static void	incremente(unsigned int i, char *c)
{
	(void)i;
	*c = *c + 1;
}

int	main(void)
{
	char	s[16];

	strcpy(s, "libft");
	ft_striteri(s, majuscule_paire);
	printf("majuscule aux indices pairs : %s\n", s);
	strcpy(s, "HAL");
	ft_striteri(s, incremente);
	printf("chaque lettre + 1 : %s\n", s);
	return (0);
}
```

```text
majuscule aux indices pairs : LiBfT
chaque lettre + 1 : IBM
```

Remarques :
- `*c` (avec l'étoile) est **le caractère** ; `c` est son adresse.
- `(void)i;` dit au compilateur « je n'utilise pas ce paramètre, c'est volontaire » (sinon `-Wunused-parameter` + `-Werror` refuse).
- Un callback **doit avoir exactement la signature** attendue, même s'il n'utilise pas tous les paramètres.

---

## 7. `ft_strmapi` : créer une **nouvelle** chaîne

```c
char	*ft_strmapi(char const *s, char (*f)(unsigned int, char))
{
	char			*res;
	unsigned int	i;

	res = malloc(sizeof(char) * (ft_strlen(s) + 1));
	if (!res)
		return (NULL);
	i = 0;
	while (s[i])
	{
		res[i] = (*f)(i, s[i]);
		i++;
	}
	res[i] = '\0';
	return (res);
}
```

Ici `f` **reçoit** l'indice et le caractère, et **renvoie** le caractère à mettre dans la nouvelle chaîne. L'original `s` est `const` : **intact**.

Le nom : *map* = « appliquer une fonction à chaque élément pour fabriquer une nouvelle collection ». *i* = avec l'**indice**.

```c
// FICHIER: strmapi_demo.c
#include "libft.h"
#include <stdio.h>

static char	alterne(unsigned int i, char c)
{
	if (i % 2 == 0)
		return (ft_toupper(c));
	return (ft_tolower(c));
}

static char	rot1(unsigned int i, char c)
{
	(void)i;
	if (c >= 'a' && c <= 'y')
		return (c + 1);
	if (c == 'z')
		return ('a');
	return (c);
}

static char	chiffre_indice(unsigned int i, char c)
{
	(void)c;
	return ('0' + i % 10);
}

int	main(void)
{
	char	*r;

	r = ft_strmapi("bonjour tout le monde", alterne);
	printf("alterne        : %s\n", r);
	free(r);
	r = ft_strmapi("abcxyz", rot1);
	printf("rot1           : %s\n", r);
	free(r);
	r = ft_strmapi("lettres", chiffre_indice);
	printf("chiffre_indice : %s\n", r);
	free(r);
	r = ft_strmapi("", alterne);
	printf("vide           : \"%s\"\n", r);
	free(r);
	return (0);
}
```

```text
alterne        : BoNjOuR ToUt lE MoNdE
rot1           : bcdyza
chiffre_indice : 0123456
vide           : ""
```

On **libère** chaque résultat (`free(r)`) : `ft_strmapi` alloue.

---

## 8. Différence `striteri` / `strmapi`

| | `ft_striteri` | `ft_strmapi` |
|---|---|---|
| Modifie `s` ? | **oui**, sur place | **non** (`const`) |
| Alloue ? | non | **oui** (`malloc`, à libérer) |
| Retour | `void` | `char *` (la nouvelle chaîne) |
| Callback | `void f(unsigned int, char *)` | `char f(unsigned int, char)` |
| Le callback reçoit | l'**adresse** du caractère | la **valeur** du caractère |
| Le callback renvoie | rien | le **nouveau caractère** |
| Peut échouer ? | non | oui (`malloc` → `NULL`) |

Mémo : **iter** = « parcourir (et agir) », **map** = « transformer pour produire un nouveau résultat ».

---

## 9. Écrire de bonnes fonctions de rappel

1. **Signature exacte** : mêmes types de paramètres, même type de retour que le pointeur attendu.
2. **`static`** : un callback est un détail du fichier de test, pas une fonction exportée.
3. **Pas d'effet de bord surprenant** (pas d'`exit`, pas de `free` sur ce qui ne t'appartient pas).
4. **Paramètres inutilisés** : `(void)i;`.
5. Le callback ne **connaît** pas la structure complète : il reçoit seulement ce qu'on lui donne (un caractère, un `content`).

---

## 10. Passer `free` ou `NULL` comme callback

`free` a pour signature `void free(void *)` : **exactement** le type de `del`. On peut donc écrire `ft_lstclear(&lst, free);` si les `content` ont été alloués par `malloc`.

```c
// FICHIER: callback_free.c
#include "libft.h"
#include <stdio.h>

static void	affiche_chaine(void *p)
{
	printf("[%s]", (char *)p);
}

static void	ne_fait_rien(void *p)
{
	(void)p;
}

int	main(void)
{
	t_list	*lst;
	t_list	*n;

	lst = NULL;
	n = ft_lstnew(ft_strdup("un"));
	ft_lstadd_back(&lst, n);
	n = ft_lstnew(ft_strdup("deux"));
	ft_lstadd_back(&lst, n);
	ft_lstiter(lst, affiche_chaine);
	printf("\n");
	ft_lstclear(&lst, free);
	printf("liste vidée avec free : lst == NULL ? %s\n", lst == NULL ? "oui" : "non");
	n = ft_lstnew("littéral");
	ft_lstadd_back(&lst, n);
	ft_lstclear(&lst, ne_fait_rien);
	printf("contenu statique : callback qui ne libère rien (sinon free d'un littéral = crash)\n");
	return (0);
}
```

```text
[un][deux]
liste vidée avec free : lst == NULL ? oui
contenu statique : callback qui ne libère rien (sinon free d'un littéral = crash)
```

Règle : le `del` doit correspondre à la **façon dont le `content` a été créé** :
- `content` alloué avec `malloc` / `ft_strdup` → `free` ;
- `content` statique ou littéral → un `del` qui **ne fait rien** (jamais `free`, sinon crash) ;
- `content` structure avec des sous-allocations → un `del` personnalisé qui libère **tout**.

Passer `NULL` comme `del` provoque un crash (appel d'une fonction à l'adresse 0) : `ft_lstmap` vérifie `!del`.

---

## 11. Les pièges

| Piège | Conséquence |
|---|---|
| `f = fonction();` (avec parenthèses) | appelle la fonction au lieu de ranger son adresse |
| Signature différente du callback attendu | erreur / avertissement de compilation, ou comportement faux avec un cast |
| Oublier `(*f)` ou `f` entre parenthèses dans la déclaration | `int *f(int)` = autre chose |
| Utiliser `free` sur un littéral via `del` | crash |
| `del` = `NULL` | crash à l'appel |
| `ft_strmapi` : oublier de libérer le résultat | fuite |
| `ft_striteri` sur un littéral (`char *s = "abc"`) | modification d'une zone en lecture seule : crash |
| Ignorer le paramètre `i` sans `(void)i` | `-Werror=unused-parameter` |

---

## 12. Exercices avec corrigés

1. Écris un callback pour `ft_strmapi` qui remplace chaque chiffre par `'#'` et laisse le reste.
2. Écris un callback pour `ft_striteri` qui met en majuscule **seulement le premier** caractère (indice 0).
3. Écris `int somme(int *tab, int n, int (*f)(int))` qui renvoie la somme des `f(tab[i])`.
4. Que se passe-t-il si le callback de `ft_strmapi` renvoie `'\0'` pour un caractère ?

```c
// FICHIER: exos_callbacks.c
#include "libft.h"
#include <stdio.h>
#include <string.h>

static char	masque_chiffres(unsigned int i, char c)
{
	(void)i;
	if (ft_isdigit(c))
		return ('#');
	return (c);
}

static void	premier_maj(unsigned int i, char *c)
{
	if (i == 0)
		*c = ft_toupper(*c);
}

static int	somme(int *tab, int n, int (*f)(int))
{
	int	i;
	int	s;

	i = 0;
	s = 0;
	while (i < n)
	{
		s += f(tab[i]);
		i++;
	}
	return (s);
}

static int	carre(int x)
{
	return (x * x);
}

static int	identite(int x)
{
	return (x);
}

static char	zero_si_a(unsigned int i, char c)
{
	(void)i;
	if (c == 'a')
		return ('\0');
	return (c);
}

int	main(void)
{
	char	*r;
	char	s[16];
	int		t[3];

	r = ft_strmapi("tel 06 12 34", masque_chiffres);
	printf("%s\n", r);
	free(r);
	strcpy(s, "bonjour");
	ft_striteri(s, premier_maj);
	printf("%s\n", s);
	t[0] = 1;
	t[1] = 2;
	t[2] = 3;
	printf("somme des carrés = %d, somme simple = %d\n", somme(t, 3, carre), somme(t, 3, identite));
	r = ft_strmapi("banane", zero_si_a);
	printf("longueur vue de l'extérieur : %zu (la chaîne est coupée au premier \\0)\n", ft_strlen(r));
	free(r);
	return (0);
}
```

```text
tel ## ## ##
Bonjour
somme des carrés = 14, somme simple = 6
longueur vue de l'extérieur : 1 (la chaîne est coupée au premier \0)
```

**Corrigé 4** : un `'\0'` écrit au milieu **raccourcit** la chaîne pour toute fonction qui la lit (`ft_strlen`, `printf`...), mais la zone allouée garde sa taille d'origine. Donc ne renvoie jamais `'\0'` volontairement dans un callback de `strmapi`.
