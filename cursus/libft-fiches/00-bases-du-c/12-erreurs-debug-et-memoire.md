# Erreurs, débogage et vérification mémoire

## Sommaire
1. Les trois familles d'erreurs
2. Lire un message d'erreur du compilateur
3. Les avertissements à ne jamais ignorer
4. Le comportement indéfini
5. Le *segmentation fault* : les causes habituelles
6. AddressSanitizer (`-fsanitize=address`)
7. Valgrind
8. `gdb` en 5 commandes
9. Déboguer avec `printf`
10. Écrire un `main` de test
11. Une démarche de débogage
12. Exercices

---

## 1. Les trois familles d'erreurs

| Famille | Quand | Exemple | Qui la détecte |
|---|---|---|---|
| **Compilation** | avant de lancer | `;` oublié, type incorrect | le compilateur |
| **Édition de liens** | à la fin de la compilation | `undefined reference` | l'éditeur de liens |
| **Exécution** | pendant l'exécution | segfault, fuite, mauvais résultat | **toi**, avec des tests et des outils |

La plus insidieuse : un programme qui **compile et semble marcher** mais qui contient un bug mémoire (il marche « par chance »).

---

## 2. Lire un message d'erreur du compilateur

```
ft_strlen.c:12:5: error: 'j' undeclared (first use in this function)
   12 |     j++;
      |     ^
```

On lit : **fichier** `ft_strlen.c`, **ligne** 12, **colonne** 5, **type** `error`, **message**.

Conseils :
- Traite **la première erreur en premier** : les suivantes en sont souvent des conséquences.
- Regarde **la ligne indiquée et la précédente** : un `;` ou une accolade manquante est signalé à la ligne d'après.
- Compile souvent, après chaque petite modification.

---

## 3. Les avertissements à ne jamais ignorer

Avec `-Wall -Wextra -Werror`, un avertissement bloque la compilation. Les plus courants :

| Avertissement | Sens | Remède |
|---|---|---|
| `unused variable 'x'` | variable déclarée, jamais lue | la supprimer |
| `unused parameter 'x'` | paramètre jamais utilisé | `(void)x;` ou le supprimer |
| `variable 'x' set but not used` | on écrit mais on ne lit jamais | l'utiliser ou la supprimer |
| `'x' may be used uninitialized` | lue avant d'avoir une valeur | l'initialiser |
| `comparison of integer expressions of different signedness` | `int` contre `size_t` | harmoniser les types |
| `control reaches end of non-void function` | pas de `return` sur un chemin | ajouter `return` |
| `implicit declaration of function` | prototype manquant | inclure le bon `.h` |
| `incompatible pointer types` | mauvais type de pointeur | corriger / caster volontairement |
| `discards 'const' qualifier` | tu perds un `const` | adapter le type ou caster consciemment |
| `format '%d' expects argument of type 'int'` | mauvais `%` dans printf | corriger le format |

---

## 4. Le comportement indéfini

Certaines erreurs ne sont **pas détectées** : le standard dit que « tout peut arriver » (plantage, résultat faux, ou... fonctionnement apparent). C'est le **comportement indéfini** (UB). Exemples :

- lire ou écrire **hors des limites** d'un tableau ou d'une zone allouée ;
- déréférencer `NULL` ou un pointeur invalide ;
- utiliser une variable **non initialisée** ;
- **dépassement** d'un entier signé (`INT_MAX + 1`) ;
- lire une zone **après `free`** ;
- `free` deux fois ;
- diviser par zéro.

Piège : un UB peut ne rien provoquer sur ta machine et **planter sur celle du correcteur**. D'où l'importance des outils de détection ci-dessous.

---

## 5. Le *segmentation fault* : les causes habituelles

*Segmentation fault* (« segfault ») = le programme a accédé à une adresse mémoire interdite. Les suspects, par ordre de fréquence :

1. **Déréférencer `NULL`** (`NULL->next`, `s[0]` avec `s == NULL`) : tester les paramètres, tester le retour de `malloc`.
2. **Dépasser la fin** d'un tableau/chaîne : boucle sans condition d'arrêt, `\0` oublié.
3. **Utiliser une zone libérée** (use after free).
4. **Écrire dans un littéral** (`char *s = "abc"; s[0] = 'x';`).
5. **Récursivité infinie** (débordement de pile).
6. **Pointeur non initialisé**.

---

## 6. AddressSanitizer (`-fsanitize=address`)

C'est l'outil n°1 : le compilateur ajoute des contrôles. À l'exécution, au premier accès invalide il **s'arrête en indiquant** le type d'erreur, la ligne fautive, **et la ligne de l'allocation** concernée. Il détecte aussi les **fuites** (LeakSanitizer) à la fin du programme.

```
cc -Wall -Wextra -Werror -g -fsanitize=address main.c ft_*.c -o test
./test
```

Pour y ajouter les erreurs de comportement indéfini (dépassement d'entier signé, décalage invalide...) : `-fsanitize=address,undefined`.

Exemple de lecture d'une sortie :

```
==1234==ERROR: AddressSanitizer: heap-buffer-overflow on address 0x602000000014
WRITE of size 1 at 0x602000000014 thread T0
    #0 0x... in ft_strdup ft_strdup.c:25
    #1 0x... in main main.c:8
0x602000000014 is located 0 bytes after 4-byte region [0x602000000010,0x602000000014)
allocated by thread T0 here:
    #0 0x... in malloc
    #1 0x... in ft_strdup ft_strdup.c:18
```

Traduction : à `ft_strdup.c:25`, on écrit 1 octet **juste après** une zone de 4 octets allouée ligne 18 : classique oubli du `+ 1`.

Les types d'erreurs que tu rencontreras :

| Message | Signification |
|---|---|
| `heap-buffer-overflow` | écriture/lecture hors d'une zone du tas |
| `stack-buffer-overflow` | idem sur la pile |
| `heap-use-after-free` | accès après `free` |
| `attempting double-free` | `free` deux fois |
| `SEGV on unknown address 0x000000000000` | déréférencement de `NULL` |
| `detected memory leaks` | des allocations jamais libérées |
| `attempting free on address which was not malloc()-ed` | `free` d'une mauvaise adresse |

Démonstration : un code correct ne déclenche aucun message du sanitizer.

```c
// FICHIER: sanitizer_ok.c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

static char	*ma_strdup(const char *s)
{
	char	*r;
	size_t	len;

	len = strlen(s);
	r = malloc(len + 1);
	if (!r)
		return (NULL);
	memcpy(r, s, len);
	r[len] = '\0';
	return (r);
}

int	main(void)
{
	char	*a;

	a = ma_strdup("test");
	if (!a)
		return (1);
	printf("%s\n", a);
	free(a);
	return (0);
}
```

```text
test
```

Aucun message de AddressSanitizer : c'est ce qu'on veut. (Pour voir une erreur, retire le `+ 1` du `malloc` et recompile : tu verras le `heap-buffer-overflow` ci-dessus.)

---

## 7. Valgrind

Alternative (sous Linux) sans recompilation spéciale :

```
cc -g main.c ft_*.c -o test
valgrind --leak-check=full --show-leak-kinds=all ./test
```

Lis le résumé final :
```
All heap blocks were freed -- no leaks are possible      <- parfait
ERROR SUMMARY: 0 errors from 0 contexts                   <- parfait
```
Les lignes `definitely lost` indiquent de **vraies fuites**. `Invalid read/write` indique un accès hors zone. Valgrind est plus lent qu'AddressSanitizer, mais n'exige pas de recompilation spéciale.

---

## 8. `gdb` en 5 commandes

Compile avec `-g`, puis `gdb ./test` :

| Commande | Effet |
|---|---|
| `run` (ou `r`) | lance le programme |
| `bt` | affiche la **pile d'appels** après un crash : voir où ça a planté |
| `break ft_split` (ou `b fichier.c:20`) | pose un point d'arrêt |
| `next` (`n`) / `step` (`s`) | ligne suivante / entrer dans la fonction |
| `print var` (`p var`) | affiche une variable ; `p *lst`, `p tab[1]`... |

Utile aussi : `continue` (`c`), `finish`, `quit` (`q`).

Après un segfault, `bt` te donne **la fonction et la ligne** exacte : c'est souvent suffisant.

---

## 9. Déboguer avec `printf`

La méthode la plus simple : afficher les valeurs aux endroits suspects, sur la **sortie d'erreur** pour ne pas mélanger.

```c
fprintf(stderr, "DEBUG i=%zu s[i]=%c\n", i, s[i]);
```

Astuces :
- entoure une chaîne de délimiteurs : `printf("[%s]\n", s)` révèle espaces et retours à la ligne cachés ;
- affiche **avant** la ligne qui plante (si tu affiches après, tu ne verras rien) ;
- supprime tous les affichages de debug avant de rendre.

---

## 10. Écrire un `main` de test

Une fonction de la libft n'a pas de `main` : tu écris le tien dans un fichier **à part** (qu'on ne rend pas), qui compare avec la fonction standard.

```c
// FICHIER: test_compare.c
#include <stdio.h>
#include <string.h>

static size_t	ft_strlen(const char *s)
{
	size_t	i;

	i = 0;
	while (s[i])
		i++;
	return (i);
}

static int	verifie(const char *s)
{
	if (ft_strlen(s) != strlen(s))
	{
		printf("ERREUR pour \"%s\" : %zu au lieu de %zu\n", s, ft_strlen(s), strlen(s));
		return (1);
	}
	return (0);
}

int	main(void)
{
	int	erreurs;

	erreurs = 0;
	erreurs += verifie("");
	erreurs += verifie("a");
	erreurs += verifie("bonjour");
	erreurs += verifie("avec des espaces");
	erreurs += verifie("tab\tet\nretour");
	if (erreurs == 0)
		printf("tous les tests OK\n");
	return (erreurs);
}
```

```text
tous les tests OK
```

Les cas à tester systématiquement :
- **chaîne vide** `""`, taille 0, `n = 0` ;
- **un seul élément** ;
- **limites** (INT_MIN, INT_MAX, `'\0'`) ;
- **pointeurs `NULL`** (si la fonction doit les gérer) ;
- **échec de `malloc`** (voir `03-malloc-free.md` §13) ;
- **comparer** à la fonction standard pour tes `ft_*` correspondant à la libc.

Compile ton test avec `-fsanitize=address,undefined`.

---

## 11. Une démarche de débogage

1. **Reproduis** le bug avec le plus petit exemple possible.
2. **Lis** le message : fichier, ligne, nature.
3. **Isole** : mets des `printf`, ou un point d'arrêt, avant et après la zone suspecte.
4. **Vérifie tes hypothèses** : « à ce point, `i` vaut 3 ? `s` est non `NULL` ? »
5. **Explique le code à voix haute** (méthode du canard en plastique) : le bug se trahit souvent à ce moment.
6. **Corrige une chose à la fois**, recompile, reteste.
7. **Relance tous les tests** pour vérifier que tu n'as rien cassé.

---

## 12. Exercices

Pour chaque extrait, trouve le bug et le type de message qu'AddressSanitizer afficherait.

A.
```c
char *r = malloc(strlen(s));
strcpy(r, s);
```
B.
```c
free(p);
printf("%s", p);
```
C.
```c
char *p = malloc(4);
p = malloc(8);
free(p);
```
D.
```c
int i; 
for (i = 0; i <= 10; i++) tab[i] = 0;    /* tab[10] */
```

**Corrigé**
A. Il manque `+ 1` pour le `\0` : `heap-buffer-overflow`.
B. Utilisation après `free` : `heap-use-after-free`.
C. La première allocation (4 octets) est perdue (adresse écrasée) : `detected memory leaks`.
D. `<=` écrit `tab[10]`, une case de trop : `stack-buffer-overflow` ou `heap-buffer-overflow` selon l'endroit où est `tab`.
