# `struct`, `typedef`, `enum`, `union`

## Sommaire
1. Pourquoi une structure ?
2. Déclarer et utiliser une `struct`
3. `.` et `->`
4. `typedef`
5. Structures qui se pointent elles-mêmes (`t_list`)
6. Structures et mémoire (taille, alignement)
7. Structures et fonctions
8. `enum`
9. `union` (pour information)
10. Exercices

---

## 1. Pourquoi une structure ?

Un entier ou un caractère ne suffit pas quand une « chose » a plusieurs données : un maillon de liste a un contenu **et** un lien vers le suivant. Une `struct` regroupe ces données sous un seul nom, comme une fiche avec plusieurs champs.

---

## 2. Déclarer et utiliser une `struct`

```c
struct s_point
{
	int	x;
	int	y;
};
```

Cela **définit un type** `struct s_point` ; aucune variable n'existe encore. Pour créer une variable :

```c
struct s_point	p;

p.x = 3;
p.y = 4;
```

---

## 3. `.` et `->`

| Écriture | Quand |
|---|---|
| `p.x` | `p` est **la structure** elle-même |
| `ptr->x` | `ptr` est un **pointeur** vers la structure ; équivalent à `(*ptr).x` |

```c
// FICHIER: struct_base.c
#include <stdio.h>

struct s_point
{
	int	x;
	int	y;
};

static void	deplace(struct s_point *p, int dx, int dy)
{
	p->x += dx;
	p->y += dy;
}

int	main(void)
{
	struct s_point	a;
	struct s_point	*ptr;

	a.x = 3;
	a.y = 4;
	printf("a = (%d, %d)\n", a.x, a.y);
	deplace(&a, 10, 20);
	printf("après deplace : a = (%d, %d)\n", a.x, a.y);
	ptr = &a;
	printf("via ptr : x = %d, (*ptr).y = %d\n", ptr->x, (*ptr).y);
	return (0);
}
```

```text
a = (3, 4)
après deplace : a = (13, 24)
via ptr : x = 13, (*ptr).y = 24
```

On passe `&a` (l'adresse) à `deplace` pour qu'elle modifie l'original : sinon elle travaillerait sur une copie de la structure entière.

---

## 4. `typedef`

`typedef` crée un **alias** pour un type existant : on évite de réécrire `struct` partout.

```c
typedef struct s_point
{
	int	x;
	int	y;
}	t_point;
```

Maintenant `t_point p;` fonctionne comme `struct s_point p;`.

Conventions 42 : les noms de `struct` commencent par `s_`, les alias de type par `t_`, les `enum` par `e_`, les `union` par `u_`, les globales par `g_`.

`typedef` sert aussi à nommer d'autres types, par exemple un pointeur de fonction :
```c
typedef void	(*t_del)(void *);     /* t_del : le type "fonction void(void *)" */
```
Dans la libft on écrit plutôt le type en entier.

---

## 5. Structures qui se pointent elles-mêmes : `t_list`

```c
typedef struct s_list
{
	void			*content;
	struct s_list	*next;
}	t_list;
```

Lecture :
- `void *content` : l'adresse d'une donnée de n'importe quel type ;
- `struct s_list *next` : l'adresse du **maillon suivant** (ou `NULL`).

Pourquoi `struct s_list *next` et pas `t_list *next` ? Parce qu'à cet endroit du code, `t_list` n'existe pas encore (le `typedef` n'est complet qu'après l'accolade fermante). On utilise donc le nom `struct s_list`.

Une structure **ne peut pas se contenir elle-même** (`struct s_list next;` serait de taille infinie), mais elle peut contenir **un pointeur vers** une structure du même type : c'est la base de toutes les listes et arbres.

Schéma d'un maillon :
```
 t_list
┌───────────────┐
│ content ──────┼──► la donnée (une chaîne, un entier alloué...)
├───────────────┤
│ next ─────────┼──► le maillon suivant, ou NULL
└───────────────┘
```

Voir le cours complet : `09-listes-chainees/cours.md`.

---

## 6. Structures et mémoire (taille, alignement)

La taille d'une structure est la **somme de ses champs, plus d'éventuels octets de remplissage** (*padding*) ajoutés pour aligner les champs sur des adresses multiples de leur taille. C'est pourquoi on utilise **toujours** `sizeof(t_list)` et jamais un nombre à la main.

```c
// FICHIER: struct_taille.c
#include <stdio.h>

struct s_a
{
	char	c;
	int		n;
};

struct s_b
{
	char	c1;
	char	c2;
	int		n;
};

typedef struct s_list
{
	void			*content;
	struct s_list	*next;
}	t_list;

int	main(void)
{
	printf("sizeof(struct s_a) = %zu (1 + 4 = 5, mais arrondi par le padding)\n", sizeof(struct s_a));
	printf("sizeof(struct s_b) = %zu (le 2e char tient dans le trou)\n", sizeof(struct s_b));
	printf("sizeof(t_list)     = %zu (deux pointeurs de 8 octets)\n", sizeof(t_list));
	return (0);
}
```

```text
sizeof(struct s_a) = 8 (1 + 4 = 5, mais arrondi par le padding)
sizeof(struct s_b) = 8 (le 2e char tient dans le trou)
sizeof(t_list)     = 16 (deux pointeurs de 8 octets)
```

Une structure se **copie** entièrement avec `=` (`b = a;`) : tous les champs. Mais attention aux pointeurs à l'intérieur : seule **l'adresse** est copiée, pas la donnée pointée.

---

## 7. Structures et fonctions

- Passer une structure par valeur la **copie** en entier (coûteux, et on ne modifie que la copie).
- Passer un **pointeur** (`t_list *`) : 8 octets, et la fonction peut modifier l'original. C'est ce qu'on fait pour `t_list`.
- Renvoyer un `t_list *` (adresse d'un maillon alloué) : `ft_lstnew`.

---

## 8. `enum`

Une énumération donne des **noms** à une liste de valeurs entières :

```c
enum e_couleur
{
	ROUGE,    /* 0 */
	VERT,     /* 1 */
	BLEU      /* 2 */
};
```

Les valeurs commencent à 0 et augmentent de 1 (on peut en imposer : `ROUGE = 10`). C'est plus lisible que des nombres magiques.

```c
// FICHIER: enum_base.c
#include <stdio.h>

enum e_etat
{
	ARRET,
	MARCHE,
	PANNE
};

static const char	*nom_etat(enum e_etat e)
{
	if (e == ARRET)
		return ("arrêt");
	if (e == MARCHE)
		return ("marche");
	return ("panne");
}

int	main(void)
{
	enum e_etat	e;

	e = MARCHE;
	printf("e = %d, nom = %s\n", e, nom_etat(e));
	printf("PANNE vaut %d\n", PANNE);
	return (0);
}
```

```text
e = 1, nom = marche
PANNE vaut 2
```

La libft n'en utilise pas, mais on en rencontre partout (états, types de jetons, codes d'erreur).

---

## 9. `union` (pour information)

Une `union` ressemble à une `struct`, mais **tous les champs partagent la même zone mémoire** : on ne peut en utiliser qu'un à la fois. Sa taille est celle de son plus grand champ. Rare à notre niveau ; sers-toi d'une `struct`.

---

## 10. Exercices

1. Définis un type `t_rect` (largeur, hauteur) et écris `int aire(t_rect *r)`.
2. Un maillon contient `int *valeur` et `next`. Écris sa déclaration avec `typedef`.
3. Pourquoi `sizeof(t_list)` et pas `16` dans `malloc(sizeof(t_list))` ?

```c
// FICHIER: exos_struct.c
#include <stdio.h>

typedef struct s_rect
{
	int	largeur;
	int	hauteur;
}	t_rect;

typedef struct s_noeud
{
	int				*valeur;
	struct s_noeud	*next;
}	t_noeud;

static int	aire(t_rect *r)
{
	return (r->largeur * r->hauteur);
}

int	main(void)
{
	t_rect	r;
	t_noeud	n;
	int		v;

	r.largeur = 6;
	r.hauteur = 7;
	printf("aire = %d\n", aire(&r));
	v = 99;
	n.valeur = &v;
	n.next = NULL;
	printf("valeur du noeud = %d, next == NULL ? %s\n",
		*n.valeur, n.next == NULL ? "oui" : "non");
	return (0);
}
```

```text
aire = 42
valeur du noeud = 99, next == NULL ? oui
```

**Corrigé 3** : la taille dépend de la machine (ici 16, mais pas forcément sur une machine 32 bits : 8) et du padding. `sizeof(t_list)` est toujours juste, et reste juste si on ajoute un champ.
