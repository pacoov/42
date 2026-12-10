# Cours : les caractères

Fonctions concernées : `ft_isalpha`, `ft_isdigit`, `ft_isalnum`, `ft_isascii`, `ft_isprint`, `ft_toupper`, `ft_tolower`.

Prérequis conseillés : `00-bases-du-c/01-les-types.md` (§3 `char`) et `02-conditions-et-boucles.md`.

## Sommaire
1. Un caractère est un nombre
2. La table ASCII
3. Pourquoi les fonctions prennent un `int`
4. Tester une catégorie : les intervalles
5. Combiner des tests
6. Convertir : majuscule ↔ minuscule
7. Le piège des caractères au-delà de 127
8. Retour de 0 / 1 : vrai et faux
9. Schéma récapitulatif
10. Exercices avec corrigés

---

## 1. Un caractère est un nombre

L'ordinateur ne stocke que des nombres. `'A'` est le nombre **65**. Quand on écrit `'A'` en C, on écrit simplement ce nombre, de façon lisible.

```c
// FICHIER: caractere_nombre.c
#include "libft.h"
#include <stdio.h>

int	main(void)
{
	char	c;

	c = 'A';
	printf("'%c' est le nombre %d\n", c, c);
	printf("'a' - 'A' = %d\n", 'a' - 'A');
	printf("'0' = %d, '9' = %d\n", '0', '9');
	printf("ft_isalpha('A') = %d, ft_isalpha('5') = %d\n", ft_isalpha('A'), ft_isalpha('5'));
	return (0);
}
```

```text
'A' est le nombre 65
'a' - 'A' = 32
'0' = 48, '9' = 57
ft_isalpha('A') = 1, ft_isalpha('5') = 0
```

Conséquence : on peut **comparer** des caractères (`c >= 'a'`) et **faire de l'arithmétique** dessus (`c + 1` est la lettre suivante).

---

## 2. La table ASCII

ASCII associe un nombre de 0 à 127 à chaque caractère de base.

| Intervalle | Contenu |
|---|---|
| 0 – 31 | caractères de **contrôle** (`\0` = 0, `\t` = 9, `\n` = 10...) |
| 32 | espace |
| 33 – 47 | ponctuation (`!` `"` `#` ... `/`) |
| **48 – 57** | chiffres `'0'` à `'9'` |
| 58 – 64 | ponctuation (`:` `;` ... `@`) |
| **65 – 90** | majuscules `'A'` à `'Z'` |
| 91 – 96 | ponctuation (`[` `\` `]` `^` `_` `` ` ``) |
| **97 – 122** | minuscules `'a'` à `'z'` |
| 123 – 126 | ponctuation (`{` `\|` `}` `~`) |
| 127 | `DEL` (contrôle) |

À retenir par cœur :
- chiffres : **48 à 57** ;
- majuscules : **65 à 90** ;
- minuscules : **97 à 122** ;
- minuscule = majuscule + **32** ;
- imprimables : **32 à 126**.

Chaque groupe est **contigu** : c'est ce qui permet de tester une catégorie avec seulement deux comparaisons.

Affichage de la table (parties imprimables) avec la libft :

```c
// FICHIER: table_ascii.c
#include "libft.h"
#include <stdio.h>

int	main(void)
{
	int	c;
	int	col;

	c = 32;
	col = 0;
	while (c <= 126)
	{
		printf("%3d:%c  ", c, c);
		col++;
		if (col == 8)
		{
			printf("\n");
			col = 0;
		}
		c++;
	}
	printf("\n");
	printf("ft_isprint(31) = %d, ft_isprint(32) = %d, ft_isprint(126) = %d, ft_isprint(127) = %d\n",
		ft_isprint(31), ft_isprint(32), ft_isprint(126), ft_isprint(127));
	return (0);
}
```

```text
 32:    33:!   34:"   35:#   36:$   37:%   38:&   39:'  
 40:(   41:)   42:*   43:+   44:,   45:-   46:.   47:/  
 48:0   49:1   50:2   51:3   52:4   53:5   54:6   55:7  
 56:8   57:9   58::   59:;   60:<   61:=   62:>   63:?  
 64:@   65:A   66:B   67:C   68:D   69:E   70:F   71:G  
 72:H   73:I   74:J   75:K   76:L   77:M   78:N   79:O  
 80:P   81:Q   82:R   83:S   84:T   85:U   86:V   87:W  
 88:X   89:Y   90:Z   91:[   92:\   93:]   94:^   95:_  
 96:`   97:a   98:b   99:c  100:d  101:e  102:f  103:g  
104:h  105:i  106:j  107:k  108:l  109:m  110:n  111:o  
112:p  113:q  114:r  115:s  116:t  117:u  118:v  119:w  
120:x  121:y  122:z  123:{  124:|  125:}  126:~  
ft_isprint(31) = 0, ft_isprint(32) = 1, ft_isprint(126) = 1, ft_isprint(127) = 0
```

---

## 3. Pourquoi les fonctions prennent un `int`

`ft_isalpha(int c)` et non `ft_isalpha(char c)`. Raison : les fonctions de la libc (`isalpha`, `toupper`...) doivent pouvoir recevoir aussi **`EOF`** (valeur -1), que renvoie `getchar` à la fin d'un fichier. Un `char` ne distinguerait pas `EOF` de certains caractères valides.

En pratique : tu passes un `char`, il est converti en `int` automatiquement.

Le retour est aussi un `int` : **0 = faux, une valeur non nulle = vrai**. Dans notre version, c'est exactement **1 ou 0**.

---

## 4. Tester une catégorie : les intervalles

Une catégorie contiguë = deux comparaisons reliées par `&&` :

```c
if (i >= '0' && i <= '9')        /* chiffre */
```

Lis-le : « `i` est supérieur ou égal à `'0'` **et** inférieur ou égal à `'9'` ».

| Fonction | Test |
|---|---|
| `ft_isdigit` | `i >= '0' && i <= '9'` |
| `ft_isascii` | `i >= 0 && i <= 127` |
| `ft_isprint` | `i >= 32 && i <= 126` |
| `ft_isalpha` | `(i >= 'a' && i <= 'z') \|\| (i >= 'A' && i <= 'Z')` |

Pour `ft_isalpha`, **deux** intervalles séparés (les majuscules et les minuscules ne sont pas contiguës) : on les relie par `||` (ou), chacun entre **parenthèses**.

**Les bornes sont incluses** : `<=` et `>=`, pas `<` et `>`. Teste toujours les valeurs **juste avant, sur, et juste après** chaque borne :

```c
// FICHIER: bornes.c
#include "libft.h"
#include <stdio.h>

int	main(void)
{
	printf("avant 'a' (96)  : %d\n", ft_isalpha('a' - 1));
	printf("'a'             : %d\n", ft_isalpha('a'));
	printf("'z'             : %d\n", ft_isalpha('z'));
	printf("après 'z' (123) : %d\n", ft_isalpha('z' + 1));
	printf("avant 'A' (64)  : %d\n", ft_isalpha('A' - 1));
	printf("'A'             : %d\n", ft_isalpha('A'));
	printf("'Z'             : %d\n", ft_isalpha('Z'));
	printf("après 'Z' (91)  : %d\n", ft_isalpha('Z' + 1));
	printf("'0' '9' / après : %d %d / %d\n", ft_isdigit('0'), ft_isdigit('9'), ft_isdigit('9' + 1));
	return (0);
}
```

```text
avant 'a' (96)  : 0
'a'             : 1
'z'             : 1
après 'z' (123) : 0
avant 'A' (64)  : 0
'A'             : 1
'Z'             : 1
après 'Z' (91)  : 0
'0' '9' / après : 1 1 / 0
```

C'est précisément le genre d'erreur de borne (`>= 'z'` à la place de `<= 'z'`, `127` au lieu de `126`) que les tests de la moulinette cherchent.

---

## 5. Combiner des tests

`ft_isalnum` = lettre **ou** chiffre. Plutôt que de tout réécrire, on **réutilise** :

```c
if (ft_isalpha(i) || ft_isdigit(i))
	return (1);
return (0);
```

C'est un principe central : **construire les fonctions les unes sur les autres**. `ft_isalnum` dépend de `ft_isalpha` et `ft_isdigit` ; si l'une est fausse, `ft_isalnum` l'est aussi.

Grâce au court-circuit de `||` : si `ft_isalpha(i)` est vrai, `ft_isdigit` n'est pas appelée.

```c
// FICHIER: classer.c
#include "libft.h"
#include <stdio.h>

int	main(void)
{
	char	*s;
	int		i;

	s = "Lib_ft 42!";
	i = 0;
	while (s[i])
	{
		printf("'%c' : alpha=%d digit=%d alnum=%d print=%d\n", s[i],
			ft_isalpha(s[i]), ft_isdigit(s[i]), ft_isalnum(s[i]), ft_isprint(s[i]));
		i++;
	}
	return (0);
}
```

```text
'L' : alpha=1 digit=0 alnum=1 print=1
'i' : alpha=1 digit=0 alnum=1 print=1
'b' : alpha=1 digit=0 alnum=1 print=1
'_' : alpha=0 digit=0 alnum=0 print=1
'f' : alpha=1 digit=0 alnum=1 print=1
't' : alpha=1 digit=0 alnum=1 print=1
' ' : alpha=0 digit=0 alnum=0 print=1
'4' : alpha=0 digit=1 alnum=1 print=1
'2' : alpha=0 digit=1 alnum=1 print=1
'!' : alpha=0 digit=0 alnum=0 print=1
```

---

## 6. Convertir : majuscule ↔ minuscule

La différence est constante : **32**.

```
'a' = 97   'A' = 65   97 - 65 = 32
'b' = 98   'B' = 66
...
```

- `ft_toupper` : si `c` est une minuscule, `c -= 32`.
- `ft_tolower` : si `c` est une majuscule, `c += 32`.
- Tout autre caractère est **renvoyé inchangé**.

```c
if (c >= 'a' && c <= 'z')
	c -= 32;
return (c);
```

La condition est indispensable : sans elle, `ft_toupper('1')` ferait 49 - 32 = 17 (un caractère de contrôle !).

Écrire `c - ('a' - 'A')` serait plus lisible que `32` : on voit que c'est « l'écart minuscule/majuscule ».

```c
// FICHIER: casse.c
#include "libft.h"
#include <stdio.h>

int	main(void)
{
	char	*s;
	int		i;

	s = "Hello, World 42!";
	i = 0;
	printf("original : %s\n", s);
	printf("majuscule: ");
	while (s[i])
		printf("%c", ft_toupper(s[i++]));
	printf("\nminuscule: ");
	i = 0;
	while (s[i])
		printf("%c", ft_tolower(s[i++]));
	printf("\n");
	return (0);
}
```

```text
original : Hello, World 42!
majuscule: HELLO, WORLD 42!
minuscule: hello, world 42!
```

Remarque : on **ne modifie pas** la chaîne d'origine : on affiche le résultat de chaque appel. Les fonctions prennent un `int` et renvoient un `int`, elles ne touchent pas à ta chaîne.

---

## 7. Le piège des caractères au-delà de 127

Un octet peut valoir de 0 à 255. En UTF-8, un caractère comme `é` est codé sur **2 octets**, chacun ≥ 128. Pour la libft :
- `ft_isascii` renvoie 0 pour eux ;
- `ft_isalpha`, `ft_isprint` renvoient 0 ;
- `ft_toupper` ne les touche pas.

Si un `char` est **signé** (cas courant), un octet ≥ 128 vaut un nombre **négatif** (-61 pour l'octet 195). `ft_isascii(-61)` renvoie 0 car `-61 >= 0` est faux : bon comportement. C'est une des raisons pour lesquelles le test commence à `0` et pas à une valeur plus basse.

```c
// FICHIER: octets_hauts.c
#include "libft.h"
#include <stdio.h>

int	main(void)
{
	char	*s;
	int		i;

	s = "é";
	i = 0;
	while (s[i])
	{
		printf("octet %d : valeur (char) = %d, ascii = %d, alpha = %d\n", i, s[i],
			ft_isascii(s[i]), ft_isalpha(s[i]));
		i++;
	}
	return (0);
}
```

```text
octet 0 : valeur (char) = -61, ascii = 0, alpha = 0
octet 1 : valeur (char) = -87, ascii = 0, alpha = 0
```

---

## 8. Retour de 0 / 1 : vrai et faux

Les fonctions `ft_is*` suivent le schéma :

```c
if (condition)
	return (1);
else
	return (0);
```

Ce qui est équivalent à `return (condition);` puisqu'une comparaison **vaut déjà** 1 ou 0. On garde souvent la forme longue par lisibilité (et pour la Norme : pas de ternaire).

On peut les utiliser directement comme conditions :
```c
if (ft_isdigit(s[i]))
	...
while (ft_isalnum(s[i]))
	i++;
```

---

## 9. Schéma récapitulatif

```
                   0      32           48   57   65   90   97   122  126 127
                   │       │            │    │    │    │    │    │    │   │
 contrôle          ■■■■■■■■■ (0-31)                                         ■ (127 = DEL)
 espace                    ■ (32)
 ponctuation                ■■■■■■■■■■■                                  
 chiffres                              ■■■■■■
 majuscules                                      ■■■■■■■■
 minuscules                                                 ■■■■■■■■■■■
 imprimable (isprint)      ◄───────────────────────────────────────────►
 ascii (isascii)    ◄─────────────────────────────────────────────────────►
```

---

## 10. Exercices avec corrigés

1. Écris `int ft_isupper(int c)` et `int ft_islower(int c)`.
2. Écris `int ft_isspace(int c)` : vrai pour espace, `\t`, `\n`, `\v`, `\f`, `\r` (codes 9 à 13, et 32).
3. Écris `int ft_isxdigit(int c)` : chiffre hexadécimal (`0-9`, `a-f`, `A-F`).
4. Sans modifier la chaîne d'origine, compte les lettres, chiffres et autres d'une chaîne.
5. Que renvoie `ft_toupper('ß')` ? Et `ft_toupper(0)` ?

```c
// FICHIER: exos_caracteres.c
#include "libft.h"
#include <stdio.h>

static int	est_maj(int c)
{
	return (c >= 'A' && c <= 'Z');
}

static int	est_min(int c)
{
	return (c >= 'a' && c <= 'z');
}

static int	est_espace(int c)
{
	return (c == ' ' || (c >= 9 && c <= 13));
}

static int	est_hexa(int c)
{
	return (ft_isdigit(c) || (c >= 'a' && c <= 'f') || (c >= 'A' && c <= 'F'));
}

int	main(void)
{
	char	*s;
	int		i;
	int		lettres;
	int		chiffres;
	int		autres;

	printf("maj('Q')=%d maj('q')=%d min('q')=%d min('Q')=%d\n",
		est_maj('Q'), est_maj('q'), est_min('q'), est_min('Q'));
	printf("espace(' ')=%d espace('\\n')=%d espace('a')=%d\n",
		est_espace(' '), est_espace('\n'), est_espace('a'));
	printf("hexa('f')=%d hexa('G')=%d hexa('7')=%d\n",
		est_hexa('f'), est_hexa('G'), est_hexa('7'));
	s = "Lib42 c'est ok!";
	i = 0;
	lettres = 0;
	chiffres = 0;
	autres = 0;
	while (s[i])
	{
		if (ft_isalpha(s[i]))
			lettres++;
		else if (ft_isdigit(s[i]))
			chiffres++;
		else
			autres++;
		i++;
	}
	printf("\"%s\" : %d lettres, %d chiffres, %d autres\n", s, lettres, chiffres, autres);
	printf("ft_toupper(0) = %d\n", ft_toupper(0));
	return (0);
}
```

```text
maj('Q')=1 maj('q')=0 min('q')=1 min('Q')=0
espace(' ')=1 espace('\n')=1 espace('a')=0
hexa('f')=1 hexa('G')=0 hexa('7')=1
"Lib42 c'est ok!" : 9 lettres, 2 chiffres, 4 autres
ft_toupper(0) = 0
```

**Corrigé 5** : `ft_toupper` ne modifie que `'a'` à `'z'`. Pour `'ß'` (UTF-8 sur 2 octets), chaque octet est ≥ 128 : inchangé. `ft_toupper(0)` renvoie 0.
