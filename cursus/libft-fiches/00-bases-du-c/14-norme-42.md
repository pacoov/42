# La Norme 42 (norminette)

La **Norme** est un ensemble de règles de style imposées par l'école. Le programme **`norminette`** les vérifie : une erreur de norme = projet refusé, même si le code marche. On la lance avec `norminette` (tout le dossier) ou `norminette fichier.c`.

> Ce fichier résume les règles de la Norme telles qu'on les rencontre dans la libft. Vérifie toujours avec ton propre `norminette` : la version installée à l'école fait foi.

## Sommaire
1. Les règles qui concernent le plus la libft
2. Formatage : indentation, espaces, accolades
3. Noms
4. Fonctions
5. Variables
6. Ce qui est interdit
7. L'en-tête 42
8. Fichiers `.c` et `.h`
9. Techniques pour tenir dans 25 lignes
10. Exemple conforme
11. Checklist avant de rendre

---

## 1. Les règles qui concernent le plus la libft

| Règle | Détail |
|---|---|
| **25 lignes** max par fonction | sans compter la ligne de signature ni les accolades |
| **80 colonnes** max par ligne | une tabulation compte pour 4 colonnes |
| **5 fonctions** max par fichier | |
| **4 paramètres** max par fonction | |
| **5 variables locales** max par fonction | |
| **Déclarations en début de fonction** | puis une ligne vide, puis le code |
| Pas d'initialisation à la déclaration | `int i;` puis `i = 0;` |
| Une instruction par ligne | |

---

## 2. Formatage : indentation, espaces, accolades

- **Indentation avec des tabulations** (pas d'espaces).
- Les accolades `{` et `}` sont **seules sur leur ligne** (style Allman) :
```c
if (x)
{
	foo();
	bar();
}
```
- Un `if`/`while` avec **une seule instruction** n'a **pas** besoin d'accolades.
- Une **espace après** les mots-clés (`if (`, `while (`, `return (`) et autour des opérateurs binaires (`a + b`, `i = 0`).
- Pas d'espace avant `;` ni avant `,`, une espace après la virgule.
- Pas d'espaces en fin de ligne.
- Le type de retour et le nom de la fonction sont séparés par **une tabulation** : `int<TAB>ft_atoi(const char *str)`.
- Dans les déclarations, **le type, une tabulation, puis le nom** ; les noms de toutes les variables d'un bloc sont **alignés** sur la même colonne :
```c
size_t	i;
char	*res;
int		sign;
```
- Les étoiles des pointeurs se collent au **nom**, pas au type : `char *s`, pas `char* s`.
- `return` s'écrit avec des parenthèses : `return (res);`.
- Une **ligne vide** sépare les déclarations du code, et une seule ligne vide consécutive au maximum.
- Pas de ligne vide **dans** les déclarations, ni deux instructions sur la même ligne.

---

## 3. Noms

| Élément | Règle | Exemple |
|---|---|---|
| Variables, fonctions | minuscules, chiffres, `_` | `copy_word`, `new_lst` |
| `struct` | commence par `s_` | `s_list` |
| `typedef` | commence par `t_` | `t_list` |
| `enum` | commence par `e_` | `e_etat` |
| `union` | commence par `u_` | |
| Globale | commence par `g_` | (à éviter) |
| Constantes `#define`, macros | MAJUSCULES | `BUFFER_SIZE` |
| Fonctions de la libft | préfixe `ft_` | `ft_strlen` |

Les noms doivent être **explicites** (`count_mots`, pas `cm`), en anglais ou en français cohérent. Ni majuscules ni caractères accentués dans les identifiants.

---

## 4. Fonctions

- Maximum **25 lignes** dans le corps (lignes entre les accolades). Les lignes vides et celles de déclarations comptent.
- Maximum **4 paramètres**. Une fonction sans paramètre s'écrit `(void)`.
- Une seule **ligne vide** entre deux fonctions ; **pas de ligne vide** à l'intérieur d'une déclaration.
- Pas de définition de fonction dans une autre.
- **Fonction `static` pour les fonctions auxiliaires** (visibles seulement dans le fichier).

---

## 5. Variables

- Toutes les variables sont déclarées **au début** du bloc de la fonction.
- **Une déclaration par ligne** (`int i, j;` est refusé).
- **Pas d'initialisation à la déclaration**, sauf pour les variables `static`, les globales et les `const`.
- Maximum **5 variables** locales par fonction.
- Pas de tableaux de longueur variable (VLA).

Dans `ft_strjoin`, la ligne `int (i) = 0;` est une écriture inhabituelle : elle initialise à la déclaration, ce que la Norme interdit en principe. Ta norminette (3.3.60) ne l'a pas signalée, mais c'est risqué avec une autre version : préfère `int i;` puis `i = 0;`.

---

## 6. Ce qui est interdit

| Interdit | Remplacement |
|---|---|
| `for` | `while` |
| `do ... while` | `while` |
| `switch`, `case` | `if / else if` |
| `goto` | restructurer |
| Opérateur ternaire `? :` | `if / else` |
| Variables globales (sauf `const`) | paramètres |
| Initialisation à la déclaration | affectation séparée |
| `#define` « fonctions » (macros avec arguments) | vraies fonctions |
| Commentaires **dans** le corps d'une fonction | à l'extérieur |
| Fonctions hors de celles autorisées par le sujet | `write`, `malloc`, `free` seulement (libft) |
| Plus d'une instruction par ligne | une par ligne |

> Tu as vu `return (free_tab(tab, k), NULL);` dans `ft_split` : l'opérateur virgule sert à tenir dans les 25 lignes tout en restant conforme. C'est un compromis courant mais peu lisible ; mieux vaut libérer dans une fonction dédiée et garder du code limpide.

---

## 7. L'en-tête 42

Chaque fichier (`.c` et `.h`) commence par le **bloc de commentaire standard** (11 lignes) avec le nom du fichier, ton login, la date de création et de dernière modification. Il est généré par ton éditeur (extension 42 header). Il ne compte pas dans les 25 lignes.

Les fichiers du dépôt ont cet en-tête ; dans les fiches de ce dossier on l'a retiré des extraits de code pour la lisibilité.

---

## 8. Fichiers `.c` et `.h`

- **Un `.c` par fonction exportée** dans la libft (`ft_strlen.c` contient `ft_strlen`, plus ses fonctions `static`).
- **Pas de code** dans un `.h` : seulement prototypes, types, `#define` simples, includes.
- Un `.h` est protégé par une **garde d'inclusion** (`#ifndef LIBFT_H`, `# define LIBFT_H`, `#endif`) ; dans les `.h`, les directives après `#` sont **indentées** : `# define`, `# include`.
- Les `#include` sont tous **en début de fichier**, après l'en-tête.
- Le `#include` d'un `.c` : seulement ce qui est nécessaire.
- Une **ligne vide** à la fin du fichier (fin de ligne finale).

---

## 9. Techniques pour tenir dans 25 lignes

1. **Découper** en fonctions `static` (cas de `ft_split` : `is_sep`, `count_mots`, `copy_word`, `free_tab`).
2. **Réutiliser** les fonctions déjà écrites (`ft_calloc` utilise `ft_bzero`, `ft_isalnum` utilise `ft_isalpha`).
3. **Regrouper** les paramètres dans une structure quand il y en a plus de 4.
4. **Simplifier** les conditions (retour anticipé avec `if (...) return`, au lieu d'imbriquer).
5. **Supprimer** les variables inutiles (réutiliser un indice pour deux boucles successives).
6. **Éviter le `else`** après un `return`.
7. Dans une boucle, utiliser `res[i++] = s[j++];` pour deux avances en une ligne.

---

## 10. Exemple conforme

```c
#include "libft.h"

size_t	ft_strlen(const char *str)
{
	size_t	i;

	i = 0;
	while (str[i])
		i++;
	return (i);
}
```

Points à observer :
- `#include` en tête, suivi d'une ligne vide ;
- type de retour, **tabulation**, nom ;
- accolades seules sur leur ligne ;
- déclaration `size_t<TAB>i;`, ligne vide, puis le code ;
- pas d'initialisation à la déclaration ;
- `while` sans accolades (une seule instruction) ;
- `return (i);` avec parenthèses.

---

## 11. Checklist avant de rendre

- [ ] `norminette` ne signale **aucune erreur** (`OK!` sur chaque fichier).
- [ ] `make` compile avec `-Wall -Wextra -Werror` **sans aucun avertissement**.
- [ ] `make` deux fois de suite ne **relink** pas.
- [ ] `make re`, `make clean`, `make fclean` fonctionnent.
- [ ] **Chaque `.c`** de la liste est dans `SRCS` ; aucun fichier en trop.
- [ ] `libft.h` contient **tous** les prototypes, avec les mêmes types que dans les `.c`.
- [ ] Aucune fonction interdite (`printf`, `strlen`, ... dans la libft).
- [ ] **Tests** : AddressSanitizer / valgrind ne signalent **ni erreur ni fuite**.
- [ ] Pas de fichiers parasites (`a.out`, `.o`, fichiers de test, `.DS_Store`...) dans le dépôt rendu.
- [ ] README conforme (selon les règles de l'école) : une mention honnête de l'usage éventuel de l'IA fait partie de la transparence demandée.
