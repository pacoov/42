# Conditions et boucles : `if`, `else if`, `else`, `while`, `for`...

Un programme C s'exécute **ligne par ligne, de haut en bas**. Les conditions et les boucles permettent de modifier ce déroulement : sauter des lignes (`if`) ou en répéter (`while`).

## Sommaire
1. Les conditions : vrai / faux
2. Les opérateurs de comparaison et logiques
3. `if`, `else`, `else if`
4. Le court-circuit `&&` et `||`
5. `while`
6. `for`
7. `do ... while`
8. `break`, `continue`, `return`
9. `switch`
10. L'opérateur ternaire `? :`
11. Les boucles imbriquées
12. Ce que la Norme 42 interdit
13. Lire une boucle : méthode
14. Exercices

---

## 1. Vrai et faux

En C : **0 est faux, tout le reste est vrai**. Une condition est donc une expression dont on regarde « est-ce 0 ? ».

```c
// FICHIER: vrai_faux.c
#include <stdio.h>

int	main(void)
{
	int		a;
	char	*s;

	a = 5;
	s = NULL;
	printf("a = 5 : %s\n", a ? "vrai" : "faux");
	printf("a = 0 : %s\n", 0 ? "vrai" : "faux");
	printf("s = NULL : %s\n", s ? "vrai" : "faux");
	printf("'\\0' : %s\n", '\0' ? "vrai" : "faux");
	printf("'a' : %s\n", 'a' ? "vrai" : "faux");
	printf("3 < 5 vaut %d, 5 < 3 vaut %d\n", 3 < 5, 5 < 3);
	return (0);
}
```

```text
a = 5 : vrai
a = 0 : faux
s = NULL : faux
'\0' : faux
'a' : vrai
3 < 5 vaut 1, 5 < 3 vaut 0
```

Retiens :
- `if (x)` veut dire `if (x != 0)`, et `if (!x)` veut dire `if (x == 0)`.
- Un pointeur `NULL` est faux ; un pointeur non nul est vrai.
- Un caractère `'\0'` est faux : c'est ce qui permet `while (str[i])`.
- Une comparaison renvoie **1** (vraie) ou **0** (fausse).

---

## 2. Opérateurs de comparaison et logiques

| Opérateur | Sens | Exemple |
|---|---|---|
| `==` | égal à | `c == 'a'` |
| `!=` | différent de | `s[i] != '\0'` |
| `<` `<=` | inférieur / inférieur ou égal | `i < n` |
| `>` `>=` | supérieur / supérieur ou égal | `nb >= 10` |
| `&&` | **et** (les deux vrais) | `c >= 'a' && c <= 'z'` |
| `\|\|` | **ou** (au moins un vrai) | `c == ' ' \|\| c == '\t'` |
| `!` | **non** (inverse) | `!lst` |

**Piège n°1 : `=` n'est pas `==`.** `a = 5` est une **affectation** (range 5 dans `a`, et vaut 5, donc toujours vrai). `a == 5` est un **test**. Écrire `if (a = 5)` est un bug classique : le compilateur avec `-Wall` te prévient.

**Piège n°2 : on ne chaîne pas les comparaisons.** `0 <= c <= 9` ne fait pas ce qu'on croit. Il faut écrire `c >= 0 && c <= 9`.

**Table de vérité**

| `a` | `b` | `a && b` | `a \|\| b` | `!a` |
|---|---|---|---|---|
| vrai | vrai | vrai | vrai | faux |
| vrai | faux | faux | vrai | faux |
| faux | vrai | faux | vrai | vrai |
| faux | faux | faux | faux | vrai |

Priorité : `!` d'abord, puis `&&`, puis `||`. Dans le doute, **mets des parenthèses**, c'est ce que fait `ft_isalpha` :
`(i >= 'a' && i <= 'z') || (i >= 'A' && i <= 'Z')`.

---

## 3. `if`, `else`, `else if`

```c
if (condition)
	instruction_si_vrai;
else
	instruction_si_faux;
```

Plusieurs instructions → des accolades `{ }`. (La Norme 42 impose les accolades uniquement quand il y a plusieurs lignes.)

Pour plus de deux cas, on enchaîne avec `else if`. Dès qu'une condition est vraie, les suivantes sont **ignorées**.

```c
// FICHIER: if_else.c
#include <stdio.h>

static const char	*classe(int c)
{
	if (c >= '0' && c <= '9')
		return ("chiffre");
	else if (c >= 'a' && c <= 'z')
		return ("minuscule");
	else if (c >= 'A' && c <= 'Z')
		return ("majuscule");
	else
		return ("autre");
}

int	main(void)
{
	printf("'7' -> %s\n", classe('7'));
	printf("'g' -> %s\n", classe('g'));
	printf("'G' -> %s\n", classe('G'));
	printf("'#' -> %s\n", classe('#'));
	return (0);
}
```

```text
'7' -> chiffre
'g' -> minuscule
'G' -> majuscule
'#' -> autre
```

Remarques :
- Quand chaque branche fait `return`, le `else` est inutile : après un `return`, on quitte la fonction. Ces deux écritures sont équivalentes :

```c
if (c == 'a')
	return (1);
else
	return (0);
```
```c
if (c == 'a')
	return (1);
return (0);
```
- Le `else` se rapporte toujours au **`if` le plus proche**. Utilise des accolades si tu imbriques des `if`.
- Un `if` qui vérifie une erreur au début (`if (!s) return (NULL);`) s'appelle une **garde** : elle élimine le cas gênant tout de suite, ce qui évite d'imbriquer le reste.

---

## 4. Le court-circuit `&&` et `||`

C évalue de gauche à droite et **s'arrête dès que le résultat est connu** :
- `a && b` : si `a` est faux, `b` n'est **pas évalué** (le résultat sera faux).
- `a || b` : si `a` est vrai, `b` n'est **pas évalué** (le résultat sera vrai).

C'est ce qui rend ceci sûr :

```c
while (s[i] && s[i] != c)   /* on ne lit s[i] != c que si s[i] existe encore */
```
```c
if (lst && lst->next)       /* on ne lit lst->next que si lst n'est pas NULL */
```

L'**ordre compte** : `s[i] != c && s[i]` fonctionnerait aussi ici, mais `lst->next && lst` planterait sur `NULL`.

```c
// FICHIER: court_circuit.c
#include <stdio.h>

static int	bruyant(int v, const char *nom)
{
	printf("  (j'évalue %s)\n", nom);
	return (v);
}

int	main(void)
{
	printf("faux && X :\n");
	if (bruyant(0, "A") && bruyant(1, "B"))
		printf("  vrai\n");
	printf("vrai || X :\n");
	if (bruyant(1, "A") || bruyant(1, "B"))
		printf("  vrai\n");
	printf("vrai && X :\n");
	if (bruyant(1, "A") && bruyant(1, "B"))
		printf("  vrai\n");
	return (0);
}
```

```text
faux && X :
  (j'évalue A)
vrai || X :
  (j'évalue A)
  vrai
vrai && X :
  (j'évalue A)
  (j'évalue B)
  vrai
```

---

## 5. `while`

```c
while (condition)
	corps;
```

Fonctionnement : (1) on teste la condition ; (2) si elle est vraie, on exécute le corps ; (3) on **retourne au test** ; (4) si elle est fausse, on saute après la boucle.

Si la condition est fausse dès le départ, le corps ne s'exécute **jamais**.

Les trois éléments d'une boucle correcte :
1. **Initialisation** avant la boucle (`i = 0;`).
2. **Condition** qui devient fausse un jour.
3. **Progression** dans le corps (`i++;`). Sans elle : boucle infinie.

```c
// FICHIER: while_base.c
#include <stdio.h>

int	main(void)
{
	int		i;
	char	*s;
	int		n;

	s = "bonjour";
	i = 0;
	while (s[i])
	{
		printf("s[%d] = '%c'\n", i, s[i]);
		i++;
	}
	n = 1;
	while (n < 100)
		n = n * 3;
	printf("premier multiple de 3^k >= 100 : %d\n", n);
	return (0);
}
```

```text
s[0] = 'b'
s[1] = 'o'
s[2] = 'n'
s[3] = 'j'
s[4] = 'o'
s[5] = 'u'
s[6] = 'r'
premier multiple de 3^k >= 100 : 243
```

Schémas de `while` que tu verras tout le temps dans la libft :

| Schéma | Sens | Exemple |
|---|---|---|
| `while (s[i])` | parcourir une chaîne jusqu'au `\0` | `ft_strlen`, `ft_strdup` |
| `while (i < n)` | répéter `n` fois | `ft_memset` |
| `while (lst)` | parcourir une liste jusqu'au bout | `ft_lstsize` |
| `while (lst->next)` | s'arrêter **sur** le dernier maillon | `ft_lstlast` |
| `while (n > 0)` | compter à rebours | `ft_memmove` |
| `while (a && b)` | continuer tant que **plusieurs** conditions tiennent | `ft_strchr` |

---

## 6. `for`

`for` est un `while` dont l'initialisation, la condition et la progression sont regroupées :

```c
for (i = 0; i < 5; i++)
	corps;
```
est équivalent à :
```c
i = 0;
while (i < 5)
{
	corps;
	i++;
}
```

```c
// FICHIER: for_base.c
#include <stdio.h>

int	main(void)
{
	int	i;
	int	somme;

	somme = 0;
	for (i = 1; i <= 5; i++)
		somme += i;
	printf("1+2+3+4+5 = %d\n", somme);
	for (i = 10; i > 0; i -= 3)
		printf("%d ", i);
	printf("\n");
	return (0);
}
```

```text
1+2+3+4+5 = 15
10 7 4 1 
```

**À 42, `for` est interdit par la Norme** (voir §12) : tu réécris toujours tes boucles en `while`. Mais tu dois savoir le lire, car tout le C du monde l'utilise.

Les trois parties sont facultatives : `for (;;)` est une boucle infinie.

---

## 7. `do ... while`

Le corps s'exécute **au moins une fois**, puis on teste la condition :

```c
do
	corps;
while (condition);
```

```c
// FICHIER: do_while.c
#include <stdio.h>

int	main(void)
{
	int	n;

	n = 100;
	do
	{
		printf("n = %d (le corps passe une fois même si la condition est fausse)\n", n);
		n++;
	}
	while (n < 5);
	return (0);
}
```

```text
n = 100 (le corps passe une fois même si la condition est fausse)
```

Peu courant. Interdit par la Norme 42.

---

## 8. `break`, `continue`, `return`

| Mot-clé | Effet |
|---|---|
| `break` | **quitte la boucle** immédiatement (la plus proche) |
| `continue` | saute le reste du tour et **passe au tour suivant** |
| `return` | quitte la **fonction** entière |

```c
// FICHIER: break_continue.c
#include <stdio.h>

int	main(void)
{
	int	i;

	i = 0;
	while (i < 10)
	{
		i++;
		if (i % 2 == 0)
			continue ;
		if (i > 7)
			break ;
		printf("i = %d\n", i);
	}
	printf("sortie de boucle avec i = %d\n", i);
	return (0);
}
```

```text
i = 1
i = 3
i = 5
i = 7
sortie de boucle avec i = 9
```

Un `break` est utilisé dans `ft_split` (`if (!s[i]) break ;`) pour sortir quand il n'y a plus de mot. `continue` est interdit par la Norme 42 ; `break` est autorisé.

`return` dans une boucle est très courant : `ft_strchr` pourrait faire `return` dès qu'il trouve, `ft_lstdelone` etc.

---

## 9. `switch`

Choisit entre plusieurs valeurs **entières** (ou caractères) :

```c
// FICHIER: switch_base.c
#include <stdio.h>

static void	decrire(char c)
{
	switch (c)
	{
		case 'a':
		case 'e':
		case 'i':
		case 'o':
		case 'u':
			printf("%c : voyelle\n", c);
			break ;
		case ' ':
			printf("espace\n");
			break ;
		default:
			printf("%c : autre\n", c);
	}
}

int	main(void)
{
	decrire('e');
	decrire(' ');
	decrire('z');
	return (0);
}
```

```text
e : voyelle
espace
z : autre
```

Le piège : **sans `break`, l'exécution continue dans le `case` suivant** (« fall through »). Ici, `'a'`, `'e'`, `'i'`... partagent le même code volontairement.

`switch` est interdit par la Norme 42. On le remplace par `if / else if`.

---

## 10. L'opérateur ternaire `? :`

`condition ? valeur_si_vrai : valeur_si_faux` : un `if` qui produit une valeur.

```c
max = (a > b) ? a : b;
```

Très compact, parfois illisible quand on l'imbrique. **Interdit par la Norme 42** : on écrit le `if` à la place. Dans ce cours on l'a utilisé dans `printf` pour afficher « vrai/faux ».

---

## 11. Les boucles imbriquées

Une boucle dans une boucle : la boucle intérieure effectue **tous ses tours à chaque tour** de l'extérieure. C'est le principe de `ft_strnstr` : `i` choisit la position de départ, `j` compare l'aiguille à partir de là.

```c
// FICHIER: imbriquees.c
#include <stdio.h>

int	main(void)
{
	int	i;
	int	j;

	i = 1;
	while (i <= 3)
	{
		j = 1;
		while (j <= 3)
		{
			printf("%d ", i * j);
			j++;
		}
		printf("\n");
		i++;
	}
	return (0);
}
```

```text
1 2 3 
2 4 6 
3 6 9 
```

N'oublie pas de **remettre `j` à 0 (ou 1)** avant chaque tour de la boucle intérieure : c'est la ligne `j = 1;` placée dans la boucle extérieure. Oublier ce réinitialisation est une erreur fréquente.

Le nombre de tours total est le produit : 3 × 3 = 9 ici. Avec de grandes entrées, deux boucles imbriquées peuvent devenir lentes.

---

## 12. Ce que la Norme 42 interdit

| Interdit | À la place |
|---|---|
| `for` | `while` |
| `do ... while` | `while` |
| `switch` / `case` | `if / else if` |
| `goto` | structurer autrement |
| `? :` (ternaire) | `if / else` |
| déclarer **et** initialiser une variable en même temps (`int i = 0;`) | `int i;` puis `i = 0;` |
| déclarer une variable en milieu de fonction | toutes les déclarations en **début** de fonction |
| plus de 25 lignes par fonction | découper en sous-fonctions `static` |

Voir `14-norme-42.md`.

---

## 13. Lire une boucle : méthode

Pour comprendre une boucle que tu ne connais pas :
1. **Trouve l'initialisation** : quelles variables avant la boucle, avec quelles valeurs ?
2. **Lis la condition** : quand s'arrête-t-elle ?
3. **Trouve ce qui change** dans le corps : ce qui fait tendre la condition vers « faux ».
4. **Déroule à la main** deux ou trois tours avec un petit exemple, en notant les variables dans un tableau.
5. **Demande-toi ce qui reste vrai à la sortie** (par exemple : « à la sortie, `i` est l'indice du `\0` »).

Exemple, `ft_strlen("abc")` :

| Tour | `i` avant | `str[i]` | condition | `i` après |
|---|---|---|---|---|
| 1 | 0 | `a` | vrai | 1 |
| 2 | 1 | `b` | vrai | 2 |
| 3 | 2 | `c` | vrai | 3 |
| 4 | 3 | `\0` | **faux** : sortie | 3 |

---

## 14. Exercices

Écris le code (avec `while`), puis compare avec le corrigé.

1. Une fonction `int compte_a(const char *s)` qui renvoie le nombre de `'a'` dans `s`.
2. Une fonction `int est_palindrome(const char *s)` qui renvoie 1 si `s` se lit pareil dans les deux sens (`"kayak"`), sinon 0 (sans utiliser `ft_strlen` si tu veux, sinon utilise-la).
3. Que fait `while (n--)` si `n` vaut 3 au départ ? Combien de tours ?
4. Pourquoi `unsigned int i = 5; while (i >= 0) i--;` ne s'arrête-t-elle jamais ?

```c
// FICHIER: exos_boucles.c
#include <stdio.h>
#include <string.h>

static int	compte_a(const char *s)
{
	int	i;
	int	n;

	i = 0;
	n = 0;
	while (s[i])
	{
		if (s[i] == 'a')
			n++;
		i++;
	}
	return (n);
}

static int	est_palindrome(const char *s)
{
	int	debut;
	int	fin;

	debut = 0;
	fin = (int)strlen(s) - 1;
	while (debut < fin)
	{
		if (s[debut] != s[fin])
			return (0);
		debut++;
		fin--;
	}
	return (1);
}

int	main(void)
{
	int	n;
	int	tours;

	printf("compte_a(\"banane\") = %d\n", compte_a("banane"));
	printf("compte_a(\"xyz\") = %d\n", compte_a("xyz"));
	printf("kayak : %d\n", est_palindrome("kayak"));
	printf("bonjour : %d\n", est_palindrome("bonjour"));
	printf("vide : %d\n", est_palindrome(""));
	n = 3;
	tours = 0;
	while (n--)
	{
		printf("tour %d, n vaut %d\n", tours, n);
		tours++;
	}
	printf("après la boucle n = %d\n", n);
	return (0);
}
```

```text
compte_a("banane") = 2
compte_a("xyz") = 0
kayak : 1
bonjour : 0
vide : 1
tour 0, n vaut 2
tour 1, n vaut 1
tour 2, n vaut 0
après la boucle n = -1
```

**Corrigé 3** : `n--` donne la valeur de `n` **avant** de la décrémenter : le test voit 3, 2, 1 (vrais), puis 0 (faux). 3 tours. Après la boucle, `n` vaut **-1**, car la décrémentation a lieu aussi au dernier test.

**Corrigé 4** : un `unsigned int` ne peut pas être négatif. Quand `i` vaut 0, `i--` donne 4 294 967 295, et `i >= 0` est **toujours vrai**.
