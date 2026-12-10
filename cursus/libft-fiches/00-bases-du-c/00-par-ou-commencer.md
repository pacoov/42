# Par où commencer : l'ordre de lecture

Ce dossier rassemble ce qu'il faut savoir en C pour **lire et comprendre le code de la libft** (et la plupart des codes C simples). Les fichiers sont numérotés dans l'ordre conseillé.

| Fichier | Contenu | Quand le lire |
|---|---|---|
| `01-les-types.md` | `int`, `char`, `long`, `unsigned`, `size_t`, `void`, `void *`, `t_list`, `const`, casts | d'abord |
| `02-conditions-et-boucles.md` | `if`, `else if`, `while`, `for`, `do while`, `break`, `switch`, court-circuit | d'abord |
| `03-malloc-free.md` | pile et tas, `malloc`, `free`, `calloc`, `sizeof`, les 6 erreurs classiques | avant le dossier `05` |
| `04-pointeurs.md` | `&`, `*`, `->`, arithmétique, `**`, `void *` | avant tout ce qui touche aux listes |
| `05-tableaux-et-chaines.md` | tableaux, chaînes, `\0`, `char **` | avant le dossier `02` |
| `06-operateurs.md` | `/` `%` `++` `+=`, priorités, bits, virgule | quand une expression te bloque |
| `07-fonctions-et-portee.md` | prototypes, paramètres, `static`, récursivité, callbacks, `main` | avant les dossiers `07` et `08` |
| `08-struct-typedef-enum.md` | `struct`, `typedef`, `enum`, `t_list` | avant le dossier `09` |
| `09-preprocesseur-compilation-makefile.md` | `#include`, `#define`, `.h`, `cc`, `ar`, Makefile | pour comprendre `libft.h` et le `Makefile` |
| `10-const-static-et-qualificateurs.md` | `const`, `static`, `unsigned`, `extern` | en complément |
| `11-entrees-sorties-write-printf.md` | descripteurs, `write`, `printf`, `\n` | avant le dossier `08` |
| `12-erreurs-debug-et-memoire.md` | segfault, AddressSanitizer, valgrind, gdb, tests | dès que ça plante |
| `13-lire-un-code-c.md` | méthode de lecture, dictionnaire des symboles, exercices | pour t'entraîner sur n'importe quel code |
| `14-norme-42.md` | la Norme : 25 lignes, interdits, checklist | avant chaque rendu |

## Les dossiers de la libft

Chaque dossier numéroté (`01-caracteres` ... `09-listes-chainees`) contient :
- un **`cours.md`** : la notion expliquée avec des schémas, des exemples testés et des exercices corrigés ;
- une **fiche par fonction** (`ft_xxx.md`) : ton code, puis une explication **ligne par ligne**.

Ordre conseillé : les notions sont classées du plus simple au plus délicat. Pour chaque dossier : **lis le cours**, puis **les fiches**, puis **refais les fonctions de mémoire**, et compare avec ton code.

## Comment tester

Tous les exemples ont été compilés avec :
```
cc -Wall -Wextra -Werror -g -fsanitize=address,undefined fichier.c libft.a -I. -o test
```
Les sorties affichées dans les cours sont les **vraies** sorties de ces programmes.
