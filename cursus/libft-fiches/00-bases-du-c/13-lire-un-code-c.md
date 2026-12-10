# Lire et comprendre n'importe quel code C

L'objectif de ce fichier : te donner une **méthode** et un **dictionnaire** pour lire un code que tu n'as jamais vu, sans paniquer.

## Sommaire
1. La méthode en 7 étapes
2. Le dictionnaire des symboles
3. Les formes que tu verras tout le temps
4. Lire une déclaration
5. Lire une expression compliquée
6. Dérouler à la main (table de trace)
7. Exemple complet commenté
8. Pièges de lecture
9. Exercices de lecture (avec corrigés)

---

## 1. La méthode en 7 étapes

1. **Lis la signature d'abord** : nom, type de retour, paramètres. Le nom et les types disent déjà 80 % du but (`char *ft_strdup(const char *s)` : prend une chaîne en lecture seule, renvoie une chaîne).
2. **Repère les déclarations** de variables locales : ce sont les « outils » de la fonction (`i` indice, `res` résultat, `len` longueur).
3. **Repère les gardes** au début (`if (!s) return (NULL);`) : ce sont les cas gênants éliminés.
4. **Repère la structure** : les boucles (`while`), les branches (`if`), les `return`.
5. **Pour chaque boucle** : initialisation, condition d'arrêt, progression. Que vaut-on à la sortie ?
6. **Suis les pointeurs** : pour chaque `*`, `&`, `->`, `[ ]`, dis à voix haute **ce qui est modifié**, et **chez qui**.
7. **Déroule sur un petit exemple** (table de trace, §6) pour confirmer.

Pose-toi toujours : **Qui possède cette mémoire ? Qui doit la libérer ?**

---

## 2. Le dictionnaire des symboles

| Symbole | Lecture | Exemple |
|---|---|---|
| `=` | range dans | `i = 0` : « 0 est rangé dans i » |
| `==` | est égal à ? | `c == 'a'` |
| `!=` | est différent de ? | `s[i] != '\0'` |
| `!x` | non x (x vaut 0 ?) | `!lst` : « lst est NULL » |
| `&&` | et | |
| `\|\|` | ou | |
| `&x` | adresse de x | `&c` |
| `*p` | contenu à l'adresse p | `*lst` |
| `p->c` | champ c de la structure pointée par p | `lst->next` |
| `a.c` | champ c de la structure a | |
| `p[i]` | élément i après p, ≡ `*(p + i)` | `s[i]` |
| `(type)x` | convertir x en type | `(char)c` |
| `x++` / `++x` | ajouter 1 à x (valeur avant / après) | `i++` |
| `x--` / `--x` | retirer 1 | `--k` |
| `x += y` | x = x + y | `c += 32` |
| `x ? a : b` | si x alors a sinon b | |
| `sizeof(x)` | taille de x en octets | `sizeof(t_list)` |
| `'a'` | le caractère a (un nombre : 97) | |
| `"abc"` | une chaîne (adresse d'un tableau de 4 octets) | |
| `'\0'` | le caractère nul, valeur 0, fin de chaîne | |
| `NULL` | le pointeur nul | |
| `/* ... */` | commentaire | |
| `;` | fin d'instruction | |
| `{ }` | bloc d'instructions | |
| `#include` | copie un fichier à cet endroit | |

---

## 3. Les formes que tu verras tout le temps

| Forme | Signification |
|---|---|
| `while (s[i])` | boucle sur la chaîne jusqu'au `\0` |
| `while (i < n)` | répéter `n` fois |
| `while (s[i] && s[i] != c)` | avancer jusqu'à `c` ou la fin |
| `if (!ptr) return (NULL);` | garde : si pas de pointeur, échec |
| `ptr = malloc(...); if (!ptr) return (NULL);` | allocation puis test |
| `res[i] = s[i];` | copie d'un élément |
| `res[len] = '\0';` | terminaison de chaîne |
| `p = p->next;` | avancer dans une liste |
| `*lst = new;` | modifier la tête chez l'appelant |
| `((char *)dst)[i]` | accéder à l'octet i d'une zone `void *` |
| `(unsigned char)c` | lire un octet entre 0 et 255 |
| `n % 10` / `n / 10` | dernier chiffre / reste du nombre |
| `x - '0'` / `x + '0'` | caractère ↔ valeur du chiffre |
| `free(p); p = NULL;` | libération et neutralisation |
| `f(x)` avec `f` paramètre | callback : appel d'une fonction reçue |
| `return (a, b);` | évalue a puis renvoie b (virgule) |

Retiens-les comme des **mots** : tu ne lis pas lettre par lettre, tu reconnais « ah, un parcours de chaîne ».

---

## 4. Lire une déclaration

Méthode : **le nom au milieu, puis vers la droite, puis vers la gauche**, en respectant les parenthèses.

| Déclaration | Lecture pas à pas |
|---|---|
| `int n` | n : int |
| `int *p` | p : pointeur vers int |
| `int **pp` | pp : pointeur vers (pointeur vers int) |
| `const char *s` | s : pointeur vers (char constant) |
| `char *const s` | s : pointeur constant vers char |
| `int tab[5]` | tab : tableau de 5 int |
| `char *tab[5]` | tab : tableau de 5 (pointeurs vers char) |
| `int (*p)[5]` | p : pointeur vers (tableau de 5 int) |
| `int f(int)` | f : fonction (int) renvoyant int |
| `int *f(int)` | f : fonction (int) renvoyant (pointeur vers int) |
| `int (*f)(int)` | f : pointeur vers (fonction (int) renvoyant int) |
| `void *(*f)(void *)` | f : pointeur vers (fonction (void *) renvoyant void *) |

Rappel : `[]` et `()` se lient **plus fort** que `*`. D'où les parenthèses dans `int (*f)(int)` : sans elles, `int *f(int)` est une fonction qui renvoie un pointeur.

---

## 5. Lire une expression compliquée

Prenons : `((unsigned char *)s1)[i] - ((unsigned char *)s2)[i]`

On lit **de l'intérieur vers l'extérieur** :
1. `(unsigned char *)s1` : on regarde `s1` comme une adresse d'octets non signés ;
2. `[i]` : l'octet numéro `i` à partir de cette adresse ;
3. pareil pour `s2` ;
4. `-` : la différence des deux octets.

Autre exemple : `return ((char *)&s[i]);`
1. `s[i]` : le caractère numéro `i` ;
2. `&` : son adresse ;
3. `(char *)` : on convertit en `char *` (retire le `const`) ;
4. `return` : on renvoie cette adresse.

Autre : `if (count > (size_t) - 1 / size)`
1. `(size_t) - 1` : `-1` converti en `size_t` = la plus grande valeur ;
2. `/ size` : divisé par `size` ;
3. `count >` : `count` dépasse-t-il ça ? (si oui : `count * size` ne tiendrait pas).

Astuce : si tu n'arrives pas à lire, **ajoute des parenthèses mentalement** selon la table de priorité (`06-operateurs.md`), ou **décompose** avec des variables intermédiaires.

---

## 6. Dérouler à la main (table de trace)

Colonnes : une par variable importante ; une ligne par « tour » ou par instruction clé.

Exemple, `ft_atoi("  -42x")` (extrait) :

| Étape | `i` | `str[i]` | `sign` | `result` | Action |
|---|---|---|---|---|---|
| départ | 0 | `' '` | 1 | 0 | espace : `i++` |
| | 1 | `' '` | 1 | 0 | espace : `i++` |
| | 2 | `'-'` | 1 | 0 | signe moins : `sign = -1`, `i++` |
| | 3 | `'4'` | -1 | 0 | `result = 0*10 + 4 = 4`, `i++` |
| | 4 | `'2'` | -1 | 4 | `result = 4*10 + 2 = 42`, `i++` |
| | 5 | `'x'` | -1 | 42 | pas un chiffre : sortie |
| fin | | | -1 | 42 | `return 42 * -1 = -42` |

Pour les **listes**, dessine des boîtes et des flèches et mets à jour le dessin à chaque ligne. Pour les **pointeurs**, note l'adresse (ou un nom) de chaque zone.

---

## 7. Exemple complet commenté

On lit une fonction jamais vue :

```c
char	*mystere(const char *s, char c)
{
	size_t	i;
	size_t	n;
	char	*res;

	n = 0;
	i = 0;
	while (s[i])
	{
		if (s[i] != c)
			n++;
		i++;
	}
	res = malloc(n + 1);
	if (!res)
		return (NULL);
	n = 0;
	i = 0;
	while (s[i])
	{
		if (s[i] != c)
			res[n++] = s[i];
		i++;
	}
	res[n] = '\0';
	return (res);
}
```

Lecture :
1. **Signature** : prend une chaîne et un caractère, renvoie une `char *` (probablement allouée).
2. **Variables** : `i` parcourt, `n` compte, `res` résultat.
3. **1ᵉʳ `while`** : compte les caractères **différents** de `c`.
4. `malloc(n + 1)` : place pour ces caractères + `\0`. Test d'échec.
5. **2ᵉ `while`** : recopie les caractères différents de `c` dans `res`, à la suite (`n++` après l'écriture).
6. `res[n] = '\0'` ; `return res`.

**Conclusion** : « renvoie une copie de `s` sans toutes les occurrences de `c` ». (L'appelant doit libérer `res`.)

Teste-le :

```c
// FICHIER: mystere.c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

static char	*mystere(const char *s, char c)
{
	size_t	i;
	size_t	n;
	char	*res;

	n = 0;
	i = 0;
	while (s[i])
	{
		if (s[i] != c)
			n++;
		i++;
	}
	res = malloc(n + 1);
	if (!res)
		return (NULL);
	n = 0;
	i = 0;
	while (s[i])
	{
		if (s[i] != c)
			res[n++] = s[i];
		i++;
	}
	res[n] = '\0';
	return (res);
}

int	main(void)
{
	char	*r;

	r = mystere("banane", 'a');
	if (!r)
		return (1);
	printf("\"%s\"\n", r);
	free(r);
	r = mystere("aaa", 'a');
	if (!r)
		return (1);
	printf("\"%s\" (longueur %zu)\n", r, strlen(r));
	free(r);
	return (0);
}
```

```text
"bnne"
"" (longueur 0)
```

---

## 8. Pièges de lecture

| Piège | Ce qu'il faut voir |
|---|---|
| `=` dans un `if` | affectation, pas comparaison |
| un `;` juste après un `while (...)` | le corps est vide : boucle qui ne fait rien |
| `if (a) b; c;` sans accolades | seul `b` est conditionnel, `c` s'exécute toujours |
| `*p++` | avance l'adresse, pas la valeur |
| `i++` vs `++i` dans une expression | valeur avant / après |
| deux variables au même nom dans des blocs différents | le plus proche gagne (« masquage ») |
| `sizeof(p)` avec p pointeur | taille du pointeur (8), pas de la zone |
| `s1 == s2` entre chaînes | compare des adresses |
| types qui se mélangent (`int` / `size_t`) | conversions implicites, signe |
| une fonction `static` du même fichier | n'existe pas en dehors |

---

## 9. Exercices de lecture

Pour chacun : dis **ce que fait** la fonction, et sa valeur sur l'exemple.

**A.**
```c
int	f(const char *s)
{
	int	i;
	int	n;

	i = 0;
	n = 0;
	while (s[i])
	{
		if (s[i] == 'a' || s[i] == 'e' || s[i] == 'i'
			|| s[i] == 'o' || s[i] == 'u')
			n++;
		i++;
	}
	return (n);
}
```
`f("education")` = ?

**B.**
```c
void	g(int *tab, int n)
{
	int	i;
	int	tmp;

	i = 0;
	while (i < n / 2)
	{
		tmp = tab[i];
		tab[i] = tab[n - 1 - i];
		tab[n - 1 - i] = tmp;
		i++;
	}
}
```
`g` sur `{1, 2, 3, 4, 5}` ?

**C.**
```c
t_list	*h(t_list *l)
{
	t_list	*prev;
	t_list	*next;

	prev = NULL;
	while (l)
	{
		next = l->next;
		l->next = prev;
		prev = l;
		l = next;
	}
	return (prev);
}
```
Que fait `h` ?

```c
// FICHIER: exos_lecture.c
#include <stdio.h>

typedef struct s_list
{
	void			*content;
	struct s_list	*next;
}	t_list;

static int	f(const char *s)
{
	int	i;
	int	n;

	i = 0;
	n = 0;
	while (s[i])
	{
		if (s[i] == 'a' || s[i] == 'e' || s[i] == 'i'
			|| s[i] == 'o' || s[i] == 'u')
			n++;
		i++;
	}
	return (n);
}

static void	g(int *tab, int n)
{
	int	i;
	int	tmp;

	i = 0;
	while (i < n / 2)
	{
		tmp = tab[i];
		tab[i] = tab[n - 1 - i];
		tab[n - 1 - i] = tmp;
		i++;
	}
}

static t_list	*h(t_list *l)
{
	t_list	*prev;
	t_list	*next;

	prev = NULL;
	while (l)
	{
		next = l->next;
		l->next = prev;
		prev = l;
		l = next;
	}
	return (prev);
}

int	main(void)
{
	int		t[5];
	int		i;
	t_list	a;
	t_list	b;
	t_list	c;
	t_list	*p;

	printf("f(\"education\") = %d\n", f("education"));
	i = 0;
	while (i < 5)
	{
		t[i] = i + 1;
		i++;
	}
	g(t, 5);
	i = 0;
	while (i < 5)
	{
		printf("%d ", t[i]);
		i++;
	}
	printf("\n");
	a.content = "A";
	b.content = "B";
	c.content = "C";
	a.next = &b;
	b.next = &c;
	c.next = NULL;
	p = h(&a);
	while (p)
	{
		printf("%s -> ", (char *)p->content);
		p = p->next;
	}
	printf("NULL\n");
	return (0);
}
```

```text
f("education") = 5
5 4 3 2 1 
C -> B -> A -> NULL
```

**Corrigés**
- **A** : compte les voyelles. `"education"` : e, u, a, i, o = **5**.
- **B** : **inverse** le tableau sur place. On échange le premier et le dernier, le deuxième et l'avant-dernier... jusqu'au milieu : `{5, 4, 3, 2, 1}`.
- **C** : **inverse une liste chaînée** : chaque `next` est retourné pour pointer vers le maillon précédent ; la fonction renvoie la nouvelle tête (l'ancien dernier maillon). La ligne `next = l->next;` sauvegarde le suivant **avant** de le détruire (même principe que dans `ft_lstclear`).
