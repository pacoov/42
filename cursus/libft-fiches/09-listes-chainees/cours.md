# Cours : les listes chaînées en C

Objectif : à la fin de ce cours, tu comprends comment une liste chaînée fonctionne en mémoire, tu sais écrire de zéro les 9 fonctions `ft_lst*` de la libft, et tu sais déboguer quand ça plante.

Tous les programmes de ce cours ont été compilés avec `-Wall -Wextra -Werror` et exécutés sous AddressSanitizer : les sorties affichées sont les vraies.

**Comment l'utiliser** : lis dans l'ordre, et à chaque schéma, refais-le sur papier. Les listes chaînées se comprennent avec un crayon, pas en relisant du code.

## Sommaire
1. L'idée
2. Rappels indispensables (pointeurs, `malloc`, `->`, pointeur de pointeur)
3. Anatomie d'un maillon
4. Construire une liste à la main
5. Créer un maillon : `ft_lstnew`
6. Parcourir une liste (le geste de base)
7. `ft_lstsize` et `ft_lstlast`
8. Ajouter au début : `ft_lstadd_front`
9. Pourquoi le double pointeur `t_list **`
10. Ajouter à la fin : `ft_lstadd_back`
11. Ce qu'on range dans `content`
12. Libérer : `ft_lstdelone` et `ft_lstclear`
13. Appliquer une fonction : `ft_lstiter` et `ft_lstmap`
14. Programme complet
15. Les erreurs classiques
16. Déboguer
17. Exercices (avec corrigés)
18. Refaire tout de mémoire
19. Aide-mémoire

---

## 1. L'idée

Un **tableau** range ses éléments les uns à côté des autres dans la mémoire :

```
tableau :  [ 10 ][ 20 ][ 30 ][ 40 ]
```

Ça a deux défauts :
- sa taille est fixée à la création ;
- insérer un élément au début oblige à **décaler tous les autres**.

Une **liste chaînée** range chaque élément dans une petite boîte séparée, appelée **maillon**. Chaque maillon contient deux choses : la donnée, et l'**adresse du maillon suivant**.

```
head
  |
  v
[ 10 | * ]--->[ 20 | * ]--->[ 30 | * ]--->[ 40 | NULL ]
```

Analogie : une **chasse au trésor**. Tu as le premier indice (la **tête**, `head`). Chaque indice te dit où trouver le suivant. Le dernier indice dit « c'est fini » : c'est `NULL`.

Conséquences importantes :
- Pour insérer au début, il suffit de créer un maillon et de le relier : **rien à décaler**.
- On n'a **pas** accès direct au 3e élément : il faut suivre les indices un par un depuis la tête.
- La liste entière est connue par **un seul pointeur : la tête**. Liste vide = pointeur `NULL`.

---

## 2. Rappels indispensables

### 2.1 Un pointeur est une adresse
```c
int	x = 42;
int	*p = &x;      // p contient l'adresse de x
*p = 43;          // on écrit à cette adresse : x vaut maintenant 43
```
`&x` = « l'adresse de x ». `*p` = « ce qui se trouve à l'adresse p ».

### 2.2 `malloc` et `free`
`malloc(n)` réserve `n` octets sur le **tas** et renvoie leur adresse (ou `NULL` si ça échoue). Cette mémoire reste réservée **jusqu'à ce que tu appelles `free`** dessus. Si tu oublies, c'est une **fuite mémoire**.

### 2.3 La flèche `->`
Si `p` est un pointeur vers une structure :
```c
p->content      // identique à (*p).content
```
Lis `p->next` comme « le champ `next` de la structure vers laquelle pointe `p` ».

### 2.4 Pointeur de pointeur (le point qui fait le plus peur)
Une fonction reçoit des **copies** de ses arguments. Pour qu'elle modifie une variable de l'appelant, on lui donne **l'adresse** de cette variable :

```c
void	set_to_zero(int *n)
{
	*n = 0;                 // modifie la variable de l'appelant
}

int	a = 5;
set_to_zero(&a);            // a vaut 0
```

Maintenant, si la variable à modifier est elle-même **un pointeur** (`char *s`), son adresse est de type `char **` :

```c
void	set_null(char **p)
{
	*p = NULL;              // modifie le POINTEUR de l'appelant
}

char	*s = "hello";
set_null(&s);               // s vaut NULL
```

Règle à retenir :

> Pour modifier une variable de type `T` dans une fonction, on passe un `T *`.
> Si `T` est `t_list *`, on passe donc un `t_list **`.

On y revient en section 9, c'est exactement ce qui explique les `t_list **lst` de la libft.

---

## 3. Anatomie d'un maillon

```c
typedef struct s_list
{
	void			*content;
	struct s_list	*next;
}	t_list;
```

- `content` : un `void *`, c'est-à-dire « l'adresse de n'importe quoi » (un `int`, une chaîne, une structure...). La liste ne sait pas ce qu'elle contient.
- `next` : l'adresse du maillon suivant, ou `NULL` si c'est le dernier.
- On écrit `struct s_list *next` (et pas `t_list *next`) parce que le nom `t_list` n'existe pas encore à l'intérieur de sa propre définition.

À quoi ça ressemble en mémoire (les adresses sont des exemples) :

```
adresse   contenu du maillon
0x1000    [ content: 0x5000 | next: 0x2000 ]    maillon A
0x2000    [ content: 0x5010 | next: 0x3000 ]    maillon B
0x3000    [ content: 0x5020 | next: NULL   ]    maillon C

head = 0x1000     (la variable qui désigne la liste)
```

Remarque : un maillon fait **deux** blocs de mémoire distincts : le maillon lui-même, et ce que `content` désigne. On y reviendra pour la libération (section 12).

---

## 4. Construire une liste à la main

Avant d'utiliser `malloc`, construisons une liste **sans** allocation pour comprendre le principe. Programme `a_la_main.c` :

```c
#include <stdio.h>

typedef struct s_list
{
	void			*content;
	struct s_list	*next;
}	t_list;

int	main(void)
{
	int		x = 10;
	int		y = 20;
	int		z = 30;
	t_list	c = {&z, NULL};
	t_list	b = {&y, &c};
	t_list	a = {&x, &b};
	t_list	*head = &a;
	t_list	*current;

	current = head;
	while (current)
	{
		printf("%d -> ", *(int *)current->content);
		current = current->next;
	}
	printf("NULL\n");
	return (0);
}
```

Sortie :
```
10 -> 20 -> 30 -> NULL
```

Ce qu'il faut voir :
- `c` est le dernier maillon : son `next` vaut `NULL`.
- `b.next` contient l'adresse de `c`, `a.next` celle de `b`.
- `head` pointe sur `a` : c'est tout ce qu'il faut pour retrouver la liste entière.
- `*(int *)current->content` se lit de l'intérieur : `current->content` est un `void *` ; on le **caste** en `int *` pour dire « ceci est l'adresse d'un int » ; puis `*` va lire cet int.

Dessin :

```
head ──> a            b            c
         [&x | *]──> [&y | *]──> [&z | NULL]
```

---

## 5. Créer un maillon : `ft_lstnew`

En pratique, les maillons sont créés avec `malloc` pour exister aussi longtemps qu'on veut.

```c
t_list	*ft_lstnew(void *content)
{
	t_list	*node;

	node = malloc(sizeof(t_list));
	if (!node)
		return (NULL);
	node->content = content;
	node->next = NULL;
	return (node);
}
```

Étape par étape :
1. On réserve la place d'**un** maillon : `sizeof(t_list)` octets.
2. Si `malloc` a échoué, on renvoie `NULL` (toujours tester !).
3. On range `content` dans le maillon. On **ne copie pas** la donnée : on garde seulement l'adresse reçue.
4. On met `next` à `NULL` : ce maillon est seul, il n'a pas de suivant. Si on l'oubliait, `next` contiendrait n'importe quoi, et parcourir la liste ferait planter le programme.

---

## 6. Parcourir une liste (le geste de base)

C'est **le** geste à maîtriser. Presque toutes les fonctions l'utilisent :

```c
while (lst)
{
	/* ... faire quelque chose avec lst->content ... */
	lst = lst->next;
}
```

Trace sur la liste `[10] -> [20] -> [30] -> NULL` :

```
tour 1 : lst = A  -> on traite 10, puis lst = A->next = B
tour 2 : lst = B  -> on traite 20, puis lst = B->next = C
tour 3 : lst = C  -> on traite 30, puis lst = C->next = NULL
lst vaut NULL : la condition est fausse, on sort
```

Deux questions à se poser **à chaque fonction** :

| Je veux... | Condition de boucle | Je m'arrête... |
|---|---|---|
| traiter **tous** les maillons | `while (lst)` | **après** le dernier (sur `NULL`) |
| me placer **sur** le dernier maillon | `while (lst->next)` | **sur** le dernier |

`ft_lstsize`, `ft_lstiter`, `ft_lstclear` utilisent la première forme. `ft_lstlast` et `ft_lstadd_back` utilisent la seconde.

Est-ce grave de modifier `lst` dans la boucle ? Non : le paramètre `lst` est une **copie** de l'adresse. L'avancer ne change ni la liste, ni la variable de l'appelant.

---

## 7. `ft_lstsize` et `ft_lstlast`

### ft_lstsize : compter
```c
int	ft_lstsize(t_list *lst)
{
	int	count;

	count = 0;
	while (lst)
	{
		count++;
		lst = lst->next;
	}
	return (count);
}
```

> **Note sur ton code** : dans ta libft, `ft_lstsize` renvoie un `unsigned int` (variable `unsigned int i`), et `libft.h` déclare la même chose : c'est cohérent. Le sujet de la libft demande un `int` : le principe de la fonction est identique, mais vérifie ton sujet avant le rendu.

Liste vide : la boucle ne tourne pas, on renvoie 0. Aucun cas particulier à écrire.

### ft_lstlast : trouver le dernier maillon
```c
t_list	*ft_lstlast(t_list *lst)
{
	if (!lst)
		return (NULL);
	while (lst->next)
		lst = lst->next;
	return (lst);
}
```
- `if (!lst)` est **obligatoire** : sans lui, `lst->next` sur un pointeur `NULL` fait planter (segfault).
- On teste `lst->next` (et pas `lst`) pour s'arrêter **sur** le dernier. Avec `while (lst)`, on finirait sur `NULL` et on renverrait toujours `NULL`.

---

## 8. Ajouter au début : `ft_lstadd_front`

```c
void	ft_lstadd_front(t_list **lst, t_list *new)
{
	if (!lst || !new)
		return ;
	new->next = *lst;
	*lst = new;
}
```

Situation de départ : on veut ajouter `A` devant `B -> C`.

```
départ :       *lst ──> [B] ──> [C] ──> NULL
                          new = [A]

étape 1 : new->next = *lst        [A] ──> [B] ──> [C] ──> NULL
                                  (*lst désigne toujours B)

étape 2 : *lst = new              *lst ──> [A] ──> [B] ──> [C] ──> NULL
```

**L'ordre des deux lignes est crucial.** Si tu fais `*lst = new` d'abord, tu perds l'adresse de `B` avant de l'avoir rangée dans `new->next` : le reste de la liste est perdu (et c'est une fuite mémoire).

Liste vide ? `*lst` vaut `NULL`, donc `new->next = NULL` puis `*lst = new` : ça marche sans cas particulier.

---

## 9. Pourquoi le double pointeur `t_list **`

Essayons d'écrire `add_front` avec un simple pointeur et regardons ce qui se passe. Programme `add_front_faux.c` (les deux versions côte à côte) :

```c
#include <stdio.h>
#include <stdlib.h>

typedef struct s_list
{
	void			*content;
	struct s_list	*next;
}	t_list;

t_list	*new_node(void *content)
{
	t_list	*node;

	node = malloc(sizeof(t_list));
	node->content = content;
	node->next = NULL;
	return (node);
}

void	add_front_faux(t_list *lst, t_list *new)
{
	new->next = lst;
	lst = new;
}

void	add_front_ok(t_list **lst, t_list *new)
{
	new->next = *lst;
	*lst = new;
}

int	main(void)
{
	t_list	*head;
	t_list	*a;

	head = new_node("B");
	a = new_node("A");
	add_front_faux(head, a);
	printf("version fausse : head pointe sur %s\n", (char *)head->content);
	add_front_ok(&head, a);
	printf("version juste  : head pointe sur %s\n", (char *)head->content);
	free(head->next);
	free(head);
	return (0);
}
```

Sortie :
```
version fausse : head pointe sur B
version juste  : head pointe sur A
```

Pourquoi la version fausse échoue ? Dans `add_front_faux(t_list *lst, ...)`, `lst` est une **copie** de `head`. La ligne `lst = new` modifie la copie, qui disparaît à la fin de la fonction. `head`, dans `main`, n'a pas bougé.

```
FAUX (t_list *lst) :

  main : head ──────────────> [B]
  fonction : lst (copie) ──> [B]
  après "lst = new" : lst ──> [A]     mais head ──> [B] (inchangé)

JUSTE (t_list **lst) :

  main : head ──────────────> [B]
  fonction : lst = &head   (l'adresse de la variable head)
  après "*lst = new" : head ──> [A]   (on a écrit DANS head)
```

Retiens la règle :

| La fonction peut changer **quel maillon est la tête** ? | Paramètre |
|---|---|
| oui (`add_front`, `add_back`, `clear`) | `t_list **lst` |
| non (`size`, `last`, `iter`, `delone`) | `t_list *lst` |

Et dans le corps, `lst` est l'adresse de la tête, donc :
- `*lst` = la tête (de type `t_list *`)
- `(*lst)->next` = le `next` du premier maillon
- `lst == NULL` serait une erreur de l'appelant ; `*lst == NULL` veut dire « liste vide ».

---

## 10. Ajouter à la fin : `ft_lstadd_back`

Deux cas :

```c
void	ft_lstadd_back(t_list **lst, t_list *new)
{
	if (!lst || !new)
		return ;
	if (!*lst)
		*lst = new;
	else
		ft_lstlast(*lst)->next = new;
}
```

Cas 1 : **liste vide** (`*lst == NULL`). Le nouveau maillon devient la tête, donc on modifie `*lst` (voilà pourquoi on a besoin du double pointeur).

Cas 2 : **liste non vide**. On trouve le dernier maillon avec `ft_lstlast`, et on lui accroche `new` :

```
avant :  *lst ──> [A] ──> [B] ──> NULL        new = [C]

ft_lstlast(*lst) renvoie B
B->next = new

après :  *lst ──> [A] ──> [B] ──> [C] ──> NULL
```

Ici la tête ne change pas, on ne touche qu'au `next` du dernier maillon.

---

## 11. Ce qu'on range dans `content`

`content` est un `void *` : **l'adresse** d'une donnée, pas la donnée elle-même. C'est la source de la plupart des bugs.

### 11.1 Une liste de chaînes
```c
ft_lstadd_back(&list, ft_lstnew(strdup("un")));
```
`strdup` alloue une copie de la chaîne. Le maillon pointe vers cette copie. Pour la lire : `(char *)lst->content`.

### 11.2 Une liste d'entiers
Il faut allouer chaque entier :
```c
int	*n = malloc(sizeof(int));
*n = 42;
ft_lstadd_back(&list, ft_lstnew(n));
/* lecture : *(int *)lst->content */
```

### 11.3 Le piège : ranger l'adresse d'une variable locale
Programme `meme_adresse.c` :

```c
#include <stdio.h>
#include <stdlib.h>

typedef struct s_list
{
	void			*content;
	struct s_list	*next;
}	t_list;

int	main(void)
{
	t_list	*a;
	t_list	*b;
	int		i;
	int		*n1;
	int		*n2;

	i = 1;
	a = malloc(sizeof(t_list));
	a->content = &i;
	i = 2;
	b = malloc(sizeof(t_list));
	b->content = &i;
	printf("a vaut %d, b vaut %d\n", *(int *)a->content, *(int *)b->content);
	n1 = malloc(sizeof(int));
	n2 = malloc(sizeof(int));
	*n1 = 1;
	*n2 = 2;
	a->content = n1;
	b->content = n2;
	printf("a vaut %d, b vaut %d\n", *(int *)a->content, *(int *)b->content);
	free(n1);
	free(n2);
	free(a);
	free(b);
	return (0);
}
```

Sortie :
```
a vaut 2, b vaut 2
a vaut 1, b vaut 2
```

Dans la première partie, les **deux** maillons pointent vers la **même** variable `i`. Quand on change `i`, les deux « voient » le changement. Pire : si `i` était une variable locale d'une fonction terminée, l'adresse serait invalide.

Règle : **chaque maillon doit pointer vers sa propre donnée**, qui doit rester valide aussi longtemps que le maillon (donc allouée avec `malloc`, ou une chaîne littérale constante).

---

## 12. Libérer : `ft_lstdelone` et `ft_lstclear`

### 12.1 Deux niveaux de mémoire
Pour un maillon dont le contenu a été alloué, il y a **deux** `free` à faire :

```
maillon (alloué par ft_lstnew)  ──>  content (alloué par TOI, par exemple avec strdup)
        free(maillon)                       free(content)
```

La libft ne sait pas comment libérer ton `content` (un simple `free` ? une structure avec des sous-allocations ? rien ?). C'est **toi** qui donnes la fonction : le paramètre `void (*del)(void *)`.

### 12.2 ft_lstdelone : supprimer un maillon
```c
void	ft_lstdelone(t_list *lst, void (*del)(void *))
{
	if (!lst || !del)
		return ;
	del(lst->content);
	free(lst);
}
```
**Ordre** : d'abord le contenu, puis le maillon. Après `free(lst)`, on n'a plus le droit de lire `lst->content`.

Cette fonction ne s'occupe que d'**un** maillon et ne réarrange pas les voisins.

Que mettre dans `del` ?
- contenu alloué avec `malloc` / `strdup` : `free` ;
- contenu qui n'est **pas** alloué (chaîne littérale, variable existante) : une fonction qui ne fait **rien**. Faire `free` dessus est une erreur grave.

```c
void	do_nothing(void *content)
{
	(void)content;
}
```

### 12.3 ft_lstclear : supprimer toute la liste
```c
void	ft_lstclear(t_list **lst, void (*del)(void *))
{
	t_list	*next;

	if (!lst || !del)
		return ;
	while (*lst)
	{
		next = (*lst)->next;
		ft_lstdelone(*lst, del);
		*lst = next;
	}
}
```

**Le piège n°1 de tout le chapitre** : sauvegarder `next` **avant** de supprimer le maillon.

```
FAUX :                          JUSTE :
ft_lstdelone(*lst, del);        next = (*lst)->next;      <- on note la suite
*lst = (*lst)->next;   <- lit   ft_lstdelone(*lst, del);  <- on supprime
   un maillon DÉJÀ libéré       *lst = next;              <- on avance
(use after free)
```

Trace sur `[A] -> [B] -> NULL` :
```
tour 1 : next = B ; delone(A) ; *lst = B
tour 2 : next = NULL ; delone(B) ; *lst = NULL
*lst vaut NULL : on sort
```
À la fin, `*lst` vaut `NULL` : la variable de l'appelant ne pointe plus vers de la mémoire libérée. C'est pour ça que `lst` est un `t_list **`.

---

## 13. Appliquer une fonction : `ft_lstiter` et `ft_lstmap`

Ces deux fonctions reçoivent **une fonction en argument** (un *callback*). Lecture de la syntaxe :

```
void   (*f)   (void *)
 |       |        |
 |       |        +-- la fonction reçoit un void *
 |       +----------- f est un pointeur (parenthèses obligatoires)
 +------------------- la fonction ne renvoie rien
```

### 13.1 ft_lstiter : faire quelque chose sur chaque contenu
```c
void	ft_lstiter(t_list *lst, void (*f)(void *))
{
	while (lst)
	{
		f(lst->content);
		lst = lst->next;
	}
}
```
C'est le parcours de la section 6, avec `f(lst->content)` comme traitement. `f` reçoit le **contenu**, pas le maillon.

### 13.2 ft_lstmap : fabriquer une nouvelle liste
`ft_lstmap` crée une **nouvelle** liste : chaque contenu est le résultat de `f` sur le contenu du maillon d'origine. La liste d'origine n'est **pas modifiée**.

```c
t_list	*ft_lstmap(t_list *lst, void *(*f)(void *), void (*del)(void *))
{
	t_list	*new_list;
	t_list	*node;
	void	*content;

	new_list = NULL;
	while (lst)
	{
		content = f(lst->content);
		node = ft_lstnew(content);
		if (!node)
		{
			del(content);
			ft_lstclear(&new_list, del);
			return (NULL);
		}
		ft_lstadd_back(&new_list, node);
		lst = lst->next;
	}
	return (new_list);
}
```

Points à comprendre :
- `new_list = NULL` au départ : une liste vide. Sans ça, `ft_lstadd_back` lirait un pointeur au hasard.
- Si `ft_lstnew` échoue au milieu, il faut tout nettoyer :
  1. `del(content)` : le résultat de `f` vient d'être alloué mais n'est dans aucun maillon, il fuirait sinon ;
  2. `ft_lstclear(&new_list, del)` : les maillons déjà créés (avec leurs contenus).
  Puis on renvoie `NULL` : **tout ou rien**, jamais une liste à moitié construite.
- Performance : `ft_lstadd_back` reparcourt la liste à chaque ajout. Pour la libft, c'est acceptable.

---

## 14. Programme complet

Toutes les fonctions du cours, plus un `main` de démonstration. Tu peux le compiler tel quel : `cc -Wall -Wextra -Werror liste_complete.c -o liste` (fichier `liste_complete.c`).

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <ctype.h>

typedef struct s_list
{
	void			*content;
	struct s_list	*next;
}	t_list;

t_list	*ft_lstnew(void *content)
{
	t_list	*node;

	node = malloc(sizeof(t_list));
	if (!node)
		return (NULL);
	node->content = content;
	node->next = NULL;
	return (node);
}

int	ft_lstsize(t_list *lst)
{
	int	count;

	count = 0;
	while (lst)
	{
		count++;
		lst = lst->next;
	}
	return (count);
}

t_list	*ft_lstlast(t_list *lst)
{
	if (!lst)
		return (NULL);
	while (lst->next)
		lst = lst->next;
	return (lst);
}

void	ft_lstadd_front(t_list **lst, t_list *new)
{
	if (!lst || !new)
		return ;
	new->next = *lst;
	*lst = new;
}

void	ft_lstadd_back(t_list **lst, t_list *new)
{
	if (!lst || !new)
		return ;
	if (!*lst)
		*lst = new;
	else
		ft_lstlast(*lst)->next = new;
}

void	ft_lstdelone(t_list *lst, void (*del)(void *))
{
	if (!lst || !del)
		return ;
	del(lst->content);
	free(lst);
}

void	ft_lstclear(t_list **lst, void (*del)(void *))
{
	t_list	*next;

	if (!lst || !del)
		return ;
	while (*lst)
	{
		next = (*lst)->next;
		ft_lstdelone(*lst, del);
		*lst = next;
	}
}

void	ft_lstiter(t_list *lst, void (*f)(void *))
{
	while (lst)
	{
		f(lst->content);
		lst = lst->next;
	}
}

t_list	*ft_lstmap(t_list *lst, void *(*f)(void *), void (*del)(void *))
{
	t_list	*new_list;
	t_list	*node;
	void	*content;

	new_list = NULL;
	while (lst)
	{
		content = f(lst->content);
		node = ft_lstnew(content);
		if (!node)
		{
			del(content);
			ft_lstclear(&new_list, del);
			return (NULL);
		}
		ft_lstadd_back(&new_list, node);
		lst = lst->next;
	}
	return (new_list);
}

/* ----- partie démonstration ----- */

static void	print_str(void *content)
{
	printf("[%s] -> ", (char *)content);
}

static void	*to_upper_copy(void *content)
{
	char	*copy;
	int		i;

	copy = strdup((char *)content);
	if (!copy)
		return (NULL);
	i = 0;
	while (copy[i])
	{
		copy[i] = toupper(copy[i]);
		i++;
	}
	return (copy);
}

int	main(void)
{
	t_list	*list;
	t_list	*upper;

	list = NULL;
	ft_lstadd_back(&list, ft_lstnew(strdup("un")));
	ft_lstadd_back(&list, ft_lstnew(strdup("deux")));
	ft_lstadd_back(&list, ft_lstnew(strdup("trois")));
	ft_lstadd_front(&list, ft_lstnew(strdup("zero")));
	ft_lstiter(list, print_str);
	printf("NULL\n");
	printf("taille : %d\n", ft_lstsize(list));
	printf("dernier : %s\n", (char *)ft_lstlast(list)->content);
	upper = ft_lstmap(list, to_upper_copy, free);
	ft_lstiter(upper, print_str);
	printf("NULL\n");
	ft_lstclear(&list, free);
	ft_lstclear(&upper, free);
	printf("après clear : list = %p\n", (void *)list);
	return (0);
}
```

Sortie :
```
[zero] -> [un] -> [deux] -> [trois] -> NULL
taille : 4
dernier : trois
[ZERO] -> [UN] -> [DEUX] -> [TROIS] -> NULL
après clear : list = (nil)
```

À lire dans le `main` :
- `ft_lstadd_back` sur une liste vide : `list` passe de `NULL` à `un`.
- `ft_lstadd_front` met `zero` devant, `list` change de valeur : on a besoin du `t_list **`.
- `ft_lstmap` fabrique la liste en majuscules **sans toucher** à `list`.
- Les deux listes sont libérées avec `free` comme `del`, car chaque contenu a été alloué (`strdup`).

---

## 15. Les erreurs classiques

| Symptôme | Cause probable |
|---|---|
| Segfault dès qu'on parcourt la liste | `next` d'un maillon non initialisé (oublié dans `ft_lstnew`), ou parcours d'une liste `NULL` sans test |
| Segfault dans `ft_lstlast` / `ft_lstadd_back` | `lst->next` lu sur un `NULL` (oubli de `if (!lst)` ou du cas liste vide) |
| La liste « ne change pas » après un `add` | simple pointeur au lieu de `t_list **` |
| Tout le reste de la liste disparaît dans `add_front` | `*lst = new` écrit **avant** `new->next = *lst` |
| `ft_lstclear` plante ou affiche n'importe quoi | `next` non sauvegardé avant `ft_lstdelone` (use after free) |
| Tous les maillons ont la même valeur | `content` pointe vers la même variable (section 11.3) |
| `free(): invalid pointer` | `del = free` alors que `content` n'a pas été alloué (chaîne littérale, variable locale) |
| `ft_lstlast` renvoie toujours `NULL` | `while (lst)` au lieu de `while (lst->next)` |
| Valgrind : `definitely lost` | maillon ou contenu jamais libéré, ou résultat de `f` perdu dans `ft_lstmap` |
| Boucle infinie | un maillon pointe vers un maillon précédent (liste « circulaire » par erreur), ou `lst = lst->next` oublié |

---

## 16. Déboguer

1. **Dessine** la liste avant et après l'appel, avec les flèches. 90 % des bugs se voient sur le dessin.
2. **Affiche** la liste avec une petite fonction (comme `print_str` de la section 14) après chaque opération.
3. **Compile avec les outils de détection** :
   ```sh
   cc -Wall -Wextra -Werror -fsanitize=address,undefined -g main.c libft.a -o test
   ./test
   ```
   AddressSanitizer te dit **la ligne exacte** d'un `free` en double, d'une lecture après `free`, d'une fuite. Avec valgrind : `valgrind --leak-check=full ./test`.
4. **Teste les cas limites** : liste vide (`NULL`), un seul maillon, deux maillons, 100 maillons.

---

## 17. Exercices (avec corrigés)

Écris chaque fonction **toi-même** avant de regarder le corrigé. Le programme complet est ci-dessous (fichier `exercices.c`) ; il contient les fonctions du cours nécessaires, les 5 corrigés et un `main` de test.

**Énoncés**
1. `void print_ints(t_list *lst)` : affiche `1 -> 2 -> 3 -> NULL` pour une liste d'`int`.
2. `int count_even(t_list *lst)` : compte les valeurs paires.
3. `t_list *lst_get(t_list *lst, int n)` : renvoie le n-ième maillon (0 = le premier), `NULL` si la liste est trop courte.
4. `void lst_pop_front(t_list **lst, void (*del)(void *))` : retire et libère le premier maillon.
5. `void lst_reverse(t_list **lst)` : inverse la liste **sur place** (sans créer de nouveaux maillons).

**Indices**
- 1 et 2 : le parcours de la section 6.
- 3 : une boucle qui s'arrête quand `lst` est `NULL` **ou** quand `n` tombe à 0.
- 4 : sauvegarde le deuxième maillon avant de supprimer le premier (même idée que `ft_lstclear`).
- 5 : il te faut trois pointeurs : `prev`, `current`, `next`. À chaque tour : note `next`, retourne la flèche (`current->next = prev`), avance `prev` et `current`. Dessine sur `[1]->[2]->[3]`.

**Corrigés et programme de test**

```c
#include <stdio.h>
#include <stdlib.h>

typedef struct s_list
{
	void			*content;
	struct s_list	*next;
}	t_list;

t_list	*ft_lstnew(void *content)
{
	t_list	*node;

	node = malloc(sizeof(t_list));
	if (!node)
		return (NULL);
	node->content = content;
	node->next = NULL;
	return (node);
}

t_list	*ft_lstlast(t_list *lst)
{
	if (!lst)
		return (NULL);
	while (lst->next)
		lst = lst->next;
	return (lst);
}

void	ft_lstadd_back(t_list **lst, t_list *new)
{
	if (!lst || !new)
		return ;
	if (!*lst)
		*lst = new;
	else
		ft_lstlast(*lst)->next = new;
}

void	ft_lstdelone(t_list *lst, void (*del)(void *))
{
	if (!lst || !del)
		return ;
	del(lst->content);
	free(lst);
}

void	ft_lstclear(t_list **lst, void (*del)(void *))
{
	t_list	*next;

	if (!lst || !del)
		return ;
	while (*lst)
	{
		next = (*lst)->next;
		ft_lstdelone(*lst, del);
		*lst = next;
	}
}

/* Exercice 1 : afficher une liste d'int */
void	print_ints(t_list *lst)
{
	while (lst)
	{
		printf("%d -> ", *(int *)lst->content);
		lst = lst->next;
	}
	printf("NULL\n");
}

/* Exercice 2 : compter les valeurs paires */
int	count_even(t_list *lst)
{
	int	count;

	count = 0;
	while (lst)
	{
		if (*(int *)lst->content % 2 == 0)
			count++;
		lst = lst->next;
	}
	return (count);
}

/* Exercice 3 : le n-ième maillon (0 = premier), NULL si trop loin */
t_list	*lst_get(t_list *lst, int n)
{
	while (lst && n > 0)
	{
		lst = lst->next;
		n--;
	}
	return (lst);
}

/* Exercice 4 : retirer le premier maillon et le libérer */
void	lst_pop_front(t_list **lst, void (*del)(void *))
{
	t_list	*second;

	if (!lst || !*lst)
		return ;
	second = (*lst)->next;
	ft_lstdelone(*lst, del);
	*lst = second;
}

/* Exercice 5 : inverser la liste sur place */
void	lst_reverse(t_list **lst)
{
	t_list	*prev;
	t_list	*current;
	t_list	*next;

	if (!lst)
		return ;
	prev = NULL;
	current = *lst;
	while (current)
	{
		next = current->next;
		current->next = prev;
		prev = current;
		current = next;
	}
	*lst = prev;
}

static t_list	*make_int_node(int value)
{
	int	*n;

	n = malloc(sizeof(int));
	if (!n)
		return (NULL);
	*n = value;
	return (ft_lstnew(n));
}

int	main(void)
{
	t_list	*list;
	int		i;

	list = NULL;
	i = 1;
	while (i <= 6)
	{
		ft_lstadd_back(&list, make_int_node(i));
		i++;
	}
	print_ints(list);
	printf("pairs : %d\n", count_even(list));
	printf("maillon 2 : %d\n", *(int *)lst_get(list, 2)->content);
	printf("maillon 9 : %p\n", (void *)lst_get(list, 9));
	lst_pop_front(&list, free);
	print_ints(list);
	lst_reverse(&list);
	print_ints(list);
	ft_lstclear(&list, free);
	return (0);
}
```

Sortie :
```
1 -> 2 -> 3 -> 4 -> 5 -> 6 -> NULL
pairs : 3
maillon 2 : 3
maillon 9 : (nil)
2 -> 3 -> 4 -> 5 -> 6 -> NULL
6 -> 5 -> 4 -> 3 -> 2 -> NULL
```

**Explication de `lst_reverse`** sur `[1] -> [2] -> [3]` :
```
début :  prev=NULL  current=[1]
tour 1 : next=[2] ; [1]->next=NULL ; prev=[1] ; current=[2]
tour 2 : next=[3] ; [2]->next=[1]  ; prev=[2] ; current=[3]
tour 3 : next=NULL; [3]->next=[2]  ; prev=[3] ; current=NULL
fin : *lst = prev = [3]     donc  [3] -> [2] -> [1] -> NULL
```

---

## 18. Refaire tout de mémoire

Voici l'**ordre** pour tout réécrire sans regarder, et la « recette » d'une phrase pour chaque fonction.

| # | Fonction | Recette |
|---|---|---|
| 1 | structure `t_list` | `content` (void *) + `next` (struct s_list *) |
| 2 | `ft_lstnew` | `malloc`, tester, ranger `content`, `next = NULL` |
| 3 | `ft_lstsize` | `while (lst)` : compter, avancer |
| 4 | `ft_lstlast` | tester `NULL`, `while (lst->next)` avancer, renvoyer `lst` |
| 5 | `ft_lstadd_front` | `new->next = *lst;` **puis** `*lst = new;` |
| 6 | `ft_lstadd_back` | liste vide : `*lst = new` ; sinon `ft_lstlast(*lst)->next = new` |
| 7 | `ft_lstdelone` | `del(content)` **puis** `free(maillon)` |
| 8 | `ft_lstclear` | boucle : **sauver next**, `delone`, avancer ; à la fin `*lst == NULL` |
| 9 | `ft_lstiter` | `while (lst)` : `f(lst->content)`, avancer |
| 10 | `ft_lstmap` | `new_list = NULL` ; pour chaque maillon : `f`, `ft_lstnew`, si échec `del` + `clear` + `NULL`, sinon `add_back` |

**Méthode pour t'entraîner**
1. Feuille blanche. Dessine une liste de 3 maillons.
2. Réécris les 10 lignes du tableau en C, sans le cours.
3. Écris un `main` qui construit une liste de chaînes, l'affiche, la copie avec `ft_lstmap`, et libère tout.
4. Compile avec `-fsanitize=address`. Zéro erreur, zéro fuite = tu as compris.
5. Recommence une semaine plus tard.

Si tu bloques sur une fonction, retourne à son schéma (sections 8, 10, 12) et refais-le sur papier.

---

## 19. Aide-mémoire

```
t_list *     = un maillon (ou la tête d'une liste)
t_list **    = l'adresse de la variable qui contient la tête
NULL         = fin de liste, ou liste vide
lst->next    = maillon suivant
*lst         = la tête (quand lst est un t_list **)
(*lst)->next = le 2e maillon (quand lst est un t_list **)
```

Règles d'or :
1. **Tester `NULL`** avant de faire `->`.
2. **Tête modifiable** → `t_list **`. Sinon `t_list *`.
3. **Avant de relier**, noter ce qu'on risque de perdre (`add_front`, `clear`).
4. **Contenu d'abord, maillon ensuite** quand on libère.
5. **Chaque maillon a son propre `content`**, valide aussi longtemps que lui.
6. `del` doit correspondre à la façon dont `content` a été créé.
7. En cas d'échec d'allocation au milieu d'une construction : tout libérer, renvoyer `NULL`.
