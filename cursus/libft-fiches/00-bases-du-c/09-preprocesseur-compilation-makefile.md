# Préprocesseur, compilation, bibliothèque et Makefile

## Sommaire
1. Du `.c` à l'exécutable : les 4 étapes
2. Le préprocesseur : `#include`, `#define`, `#ifndef`
3. Le fichier d'en-tête `.h` et la garde d'inclusion
4. Compiler avec `cc` et les flags
5. Plusieurs fichiers : compilation séparée et édition de liens
6. Une bibliothèque statique : `ar rcs`
7. Le Makefile
8. Les messages d'erreur courants
9. Exercices

---

## 1. Du `.c` à l'exécutable : les 4 étapes

```
fichier.c ──(préprocesseur)──► fichier.i ──(compilateur)──► fichier.s ──(assembleur)──► fichier.o ──┐
                                                                                                     ├─(éditeur de liens)──► a.out
autres.o, bibliothèques ───────────────────────────────────────────────────────────────────────────┘
```

| Étape | Rôle | Erreurs typiques |
|---|---|---|
| **Préprocesseur** | traite les lignes `#...` : inclut les fichiers, remplace les macros | `file not found` |
| **Compilation** | traduit le C en assembleur ; vérifie les types | `error:`, `warning:` |
| **Assemblage** | produit le fichier objet `.o` (code machine non lié) | rare |
| **Édition de liens** (*link*) | assemble les `.o` et bibliothèques, résout les appels entre fichiers | `undefined reference to ...` |

Le fichier **`.o`** (objet) contient le code d'un seul `.c`, avec des « trous » pour les fonctions définies ailleurs. L'éditeur de liens remplit ces trous.

---

## 2. Le préprocesseur

Il travaille **avant** la compilation, sur le texte brut. Il ne connaît pas le C : il copie et remplace.

### `#include`
Copie le contenu d'un fichier à cet endroit.

| Forme | Cherche d'abord dans | Usage |
|---|---|---|
| `#include <stdio.h>` | les dossiers système | bibliothèques standard |
| `#include "libft.h"` | le dossier du fichier | tes propres en-têtes |

### `#define`
Remplace un nom par du texte :
```c
#define BUFFER_SIZE 42
#define MAX(a, b) ((a) > (b) ? (a) : (b))
```
À 42, `#define` n'est autorisé que pour des **constantes simples** ; les macros « fonctions » sont interdites. Attention à la macro `MAX(i++, j)` : l'argument est évalué **deux fois**.

### Compilation conditionnelle
```c
#ifndef LIBFT_H        /* si LIBFT_H n'est PAS encore défini */
# define LIBFT_H       /* alors on le définit... */
...
#endif                 /* ...et on garde le contenu */
```

On peut inspecter le résultat du préprocesseur avec `cc -E fichier.c`.

---

## 3. Le fichier d'en-tête `.h` et la garde d'inclusion

Un `.h` contient les **déclarations** (prototypes, types, `#define`), jamais le code des fonctions. Il sert de « sommaire » partagé par tous les `.c`.

Squelette de `libft.h` :

```c
#ifndef LIBFT_H
# define LIBFT_H

# include <stddef.h>      /* size_t */
# include <stdlib.h>      /* malloc, free */
# include <unistd.h>      /* write */

typedef struct s_list
{
	void			*content;
	struct s_list	*next;
}	t_list;

size_t	ft_strlen(const char *s);
/* ...tous les autres prototypes... */

#endif
```

**Pourquoi la garde (`#ifndef` / `#define` / `#endif`)** : si un fichier inclut `libft.h` deux fois (directement, ou via un autre `.h`), la 2ᵉ inclusion est **ignorée**. Sans elle : `redefinition of 'struct s_list'` ou `redefinition of 't_list'`.

Le **prototype** (`.h`) dit « cette fonction existe, voici sa forme » ; la **définition** (`.c`) contient son code. Le prototype dans le `.h` et la définition dans le `.c` doivent avoir **exactement** les mêmes types (c'était un bug : `unsigned int` d'un côté, `int` de l'autre).

---

## 4. Compiler avec `cc` et les flags

```
cc -Wall -Wextra -Werror fichier.c -o programme
```

| Option | Rôle |
|---|---|
| `-c` | compile **sans lier** : produit un `.o` (`cc -c ft_strlen.c` donne `ft_strlen.o`) |
| `-o nom` | nom du fichier produit |
| `-Wall` | active beaucoup d'avertissements courants |
| `-Wextra` | active encore plus d'avertissements |
| `-Werror` | **transforme tout avertissement en erreur** (exigé par le sujet) |
| `-g` | ajoute les infos de débogage (pour `gdb`, `valgrind`, numéros de ligne) |
| `-fsanitize=address` | détecte les erreurs mémoire à l'exécution |
| `-I dossier` | où chercher les `.h` |
| `-L dossier` `-lnom` | où chercher une bibliothèque, et laquelle lier (`-lft` = `libft.a`) |

Les avertissements sont **tes alliés** : un `warning` est presque toujours un vrai bug (variable non initialisée, comparaison signé/non signé, retour oublié).

---

## 5. Plusieurs fichiers : compilation séparée

Chaque `.c` est compilé **indépendamment** en `.o`. Puis on lie tous les `.o`.

```
cc -Wall -Wextra -Werror -c ft_strlen.c      # produit ft_strlen.o
cc -Wall -Wextra -Werror -c ft_strdup.c      # produit ft_strdup.o
cc main.c ft_strlen.o ft_strdup.o -o prog    # lie le tout
```

Avantage : si tu modifies un seul `.c`, tu ne recompiles que celui-là. C'est ce qu'automatise `make`.

L'erreur `undefined reference to 'ft_strlen'` à l'édition de liens signifie : « un fichier appelle `ft_strlen`, mais aucun `.o` fourni ne la définit ». Cause : fonction oubliée dans la commande, ou dans le Makefile.

---

## 6. Une bibliothèque statique : `ar rcs`

Une bibliothèque **statique** (`libft.a`) est une archive de fichiers `.o`.

```
ar rcs libft.a ft_strlen.o ft_strdup.o ...
```

| Lettre | Sens |
|---|---|
| `r` | ajoute / remplace les fichiers dans l'archive |
| `c` | crée l'archive si elle n'existe pas |
| `s` | écrit un index des symboles (pour le lien) |

Pour l'utiliser dans un projet :
```
cc main.c -L. -lft -I. -o prog       # -L. : cherche dans ., -lft : lie libft.a
```
ou simplement `cc main.c libft.a`.

Pour inspecter : `ar t libft.a` liste les `.o` contenus (c'est ce que vérifie ton testeur : 43 sources → 43 objets) ; `nm libft.a` liste les fonctions définies.

---

## 7. Le Makefile

`make` lit un fichier nommé `Makefile` qui décrit **quoi construire, à partir de quoi, avec quelle commande**. Il ne recompile que ce qui a changé (en comparant les dates).

### Règle
```
cible: dépendances
<TAB>commande
```
> **La ligne de commande commence par une vraie tabulation**, pas des espaces (erreur `missing separator` sinon).

### Variables
```
NAME = libft.a            # nom de la cible finale
CC = cc
CFLAGS = -Wall -Wextra -Werror
SRCS = ft_strlen.c ft_strdup.c
OBJ = $(SRCS:.c=.o)       # remplace .c par .o : ft_strlen.o ft_strdup.o
```
On utilise une variable avec `$(NOM)`.

### Variables automatiques
| Variable | Valeur |
|---|---|
| `$@` | le nom de la **cible** de la règle |
| `$<` | la **première dépendance** |
| `$^` | **toutes** les dépendances |

### Règle générique
```
%.o: %.c libft.h
	$(CC) $(CFLAGS) -c $< -o $@
```
« Pour fabriquer n'importe quel `X.o`, il faut `X.c` et `libft.h` ; on lance `cc -c X.c -o X.o`. » Mettre `libft.h` en dépendance recompile tout si le `.h` change.

### Règles obligatoires du sujet
| Règle | Effet |
|---|---|
| `all` | construit la bibliothèque (c'est la règle par défaut : la première du fichier) |
| `$(NAME)` | `ar rcs $(NAME) $(OBJ)` |
| `clean` | supprime les `.o` |
| `fclean` | supprime les `.o` **et** `libft.a` |
| `re` | `fclean` puis `all` : tout refaire |
| `.PHONY` | liste les règles qui ne sont **pas des fichiers** (`all clean fclean re`) |

### Exemple complet
```
NAME    = libft.a
CC      = cc
CFLAGS  = -Wall -Wextra -Werror
SRCS    = ft_atoi.c ft_bzero.c ft_calloc.c   # ... tous les fichiers
OBJ     = $(SRCS:.c=.o)

all: $(NAME)

$(NAME): $(OBJ)
	ar rcs $(NAME) $(OBJ)

%.o: %.c libft.h
	$(CC) $(CFLAGS) -c $< -o $@

clean:
	rm -f $(OBJ)

fclean: clean
	rm -f $(NAME)

re: fclean all

.PHONY: all clean fclean re
```

Après `make`, les fichiers `.o` **restent** : c'est normal, `make` les garde pour ne pas tout recompiler la prochaine fois. `make clean` les supprime.

Le Makefile ne doit pas **relinker** inutilement : `make` deux fois de suite doit répondre « Nothing to be done » la seconde fois.

---

## 8. Les messages d'erreur courants

| Message | Cause probable |
|---|---|
| `implicit declaration of function 'ft_x'` | pas de prototype : oubli de `#include "libft.h"` ou du prototype |
| `undefined reference to 'ft_x'` | fonction non fournie à l'édition de liens |
| `conflicting types for 'ft_x'` | prototype `.h` ≠ définition `.c` |
| `redefinition of ...` | `.h` inclus deux fois sans garde |
| `unused variable 'x'` (avec `-Werror` : erreur) | variable déclarée mais jamais utilisée |
| `comparison of integer expressions of different signedness` | comparaison `int` / `size_t` |
| `control reaches end of non-void function` | un chemin sans `return` |
| `missing separator` (make) | espaces au lieu d'une tabulation |
| `No rule to make target 'x.c'` (make) | un fichier listé dans `SRCS` n'existe pas (faute de frappe) |

---

## 9. Exercices

1. Que fait `cc -c ft_strlen.c` ? Quel fichier obtiens-tu ?
2. Pourquoi mettre la garde `#ifndef LIBFT_H` ?
3. Après `make`, tu modifies seulement `ft_atoi.c`, puis `make`. Quels fichiers sont recompilés ?
4. Explique `$(SRCS:.c=.o)` et `$<`.

**Corrigé**
1. Il compile `ft_strlen.c` **sans lier** et produit `ft_strlen.o`.
2. Éviter les redéfinitions quand le `.h` est inclus plusieurs fois.
3. Seulement `ft_atoi.c` (donc `ft_atoi.o`), puis la bibliothèque est ré-archivée : `make` compare les dates des fichiers.
4. `$(SRCS:.c=.o)` remplace le suffixe `.c` par `.o` dans chaque mot de `SRCS`. `$<` est la première dépendance de la règle en cours (le `.c`).
