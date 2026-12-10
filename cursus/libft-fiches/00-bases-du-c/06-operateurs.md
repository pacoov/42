# Les opérateurs

## Sommaire
1. Arithmétique : `+ - * / %`
2. Division entière et modulo
3. Affectation et opérateurs composés : `=`, `+=`, `-=`...
4. Incrémentation : `i++`, `++i`, `i--`, `--i`
5. Priorité et parenthèses
6. Les opérateurs sur les bits
7. L'opérateur virgule
8. `sizeof`
9. Les idiomes de la libft
10. Exercices

---

## 1. Arithmétique

| Opérateur | Sens | Exemple |
|---|---|---|
| `+` `-` | addition, soustraction | `i + j` |
| `*` | multiplication | `count * size` |
| `/` | division | `nb / 10` |
| `%` | reste de la division (modulo) | `nb % 10` |
| `-x` | opposé | `-nb` |

---

## 2. Division entière et modulo

Entre deux **entiers**, `/` est la **division entière** : le résultat est tronqué (pas d'arrondi, on coupe la partie décimale). `%` donne le **reste**.

C'est la base de tout le travail sur les chiffres :
- `nb % 10` : le **dernier chiffre** ;
- `nb / 10` : le nombre **sans son dernier chiffre**.

```c
// FICHIER: div_mod.c
#include <stdio.h>

int	main(void)
{
	int	nb;

	printf("7 / 2  = %d\n", 7 / 2);
	printf("7 %% 2  = %d\n", 7 % 2);
	printf("-7 / 2 = %d (tronqué vers 0)\n", -7 / 2);
	printf("-7 %% 2 = %d (le reste prend le signe du dividende)\n", -7 % 2);
	printf("7.0 / 2 = %.1f (avec un décimal, division normale)\n", 7.0 / 2);
	nb = 1234;
	while (nb > 0)
	{
		printf("dernier chiffre de %d : %d\n", nb, nb % 10);
		nb /= 10;
	}
	return (0);
}
```

```text
7 / 2  = 3
7 % 2  = 1
-7 / 2 = -3 (tronqué vers 0)
-7 % 2 = -1 (le reste prend le signe du dividende)
7.0 / 2 = 3.5 (avec un décimal, division normale)
dernier chiffre de 1234 : 4
dernier chiffre de 123 : 3
dernier chiffre de 12 : 2
dernier chiffre de 1 : 1
```

À retenir :
- **Diviser par 0 plante** (ou est indéfini). C'est pourquoi `ft_calloc` teste `size == 0` **avant** de diviser par `size`.
- `nb % 10` pour un nombre **négatif** est négatif. `ft_itoa` et `ft_putnbr_fd` passent donc d'abord en positif.
- Pour transformer un chiffre en caractère : `chiffre + '0'` (`7 + '0'` donne `'7'`). L'inverse : `c - '0'`.

---

## 3. Affectation et opérateurs composés

`=` range une valeur dans une variable. Les opérateurs composés combinent une opération et l'affectation :

| Écriture | Équivalent |
|---|---|
| `x += 5` | `x = x + 5` |
| `x -= 5` | `x = x - 5` |
| `x *= 5` | `x = x * 5` |
| `x /= 5` | `x = x / 5` |
| `x %= 5` | `x = x % 5` |

Exemples de la libft : `c -= 32;` (`ft_toupper`), `c += 32;` (`ft_tolower`), `nb /= 10;` (`ft_itoa`).

L'affectation a **elle-même une valeur** : celle qui a été rangée. D'où `a = b = 0;` (range 0 dans `b`, puis le résultat dans `a`) et le bug `if (a = 5)`.

---

## 4. Incrémentation : `i++`, `++i`, `i--`, `--i`

`i++` ajoute 1 à `i`. Mais **placé dans une expression**, la position du `++` change la valeur obtenue :

| Écriture | Effet | Valeur de l'expression |
|---|---|---|
| `i++` (post) | incrémente **après** | l'**ancienne** valeur |
| `++i` (pré) | incrémente **avant** | la **nouvelle** valeur |
| `i--` | décrémente après | l'ancienne valeur |
| `--i` | décrémente avant | la nouvelle valeur |

```c
// FICHIER: incr.c
#include <stdio.h>

int	main(void)
{
	int	i;
	int	a;
	int	tab[3];
	int	k;

	i = 5;
	a = i++;
	printf("a = i++ : a = %d, i = %d\n", a, i);
	i = 5;
	a = ++i;
	printf("a = ++i : a = %d, i = %d\n", a, i);
	tab[0] = 10;
	tab[1] = 20;
	tab[2] = 30;
	k = 3;
	a = tab[--k];
	printf("a = tab[--k] : a = %d, k = %d\n", a, k);
	k = 0;
	a = tab[k++];
	printf("a = tab[k++] : a = %d, k = %d\n", a, k);
	return (0);
}
```

```text
a = i++ : a = 5, i = 6
a = ++i : a = 6, i = 6
a = tab[--k] : a = 30, k = 2
a = tab[k++] : a = 10, k = 1
```

Dans la libft :
- `free(tab[--k]);` (`free_tab`) : on décrémente **d'abord**, puis on utilise `k`. Ça évite l'indice hors limites quand `k` est un `size_t`.
- `res[--len] = ...` (`ft_itoa`) : on remplit de la fin vers le début.
- `res[i++] = s1[start++];` (`ft_strtrim`) : on utilise `i` et `start`, puis on les avance, en une ligne.

> Piège : modifier et lire la même variable dans une seule expression (`tab[k++] = k`) est **indéfini**. Évite-le : ici chaque `++` / `--` est dans sa propre instruction.

---

## 5. Priorité et parenthèses

Quand une expression a plusieurs opérateurs, le C applique des **priorités** (de la plus forte à la plus faible, version simplifiée) :

| Niveau | Opérateurs |
|---|---|
| 1 (le plus fort) | `()` `[]` `->` `.` `x++` `x--` |
| 2 | `!` `-x` (unaire) `*p` `&x` `++x` `--x` `sizeof` `(type)` (cast) |
| 3 | `*` `/` `%` |
| 4 | `+` `-` |
| 5 | `<` `<=` `>` `>=` |
| 6 | `==` `!=` |
| 7 | `&&` |
| 8 | `\|\|` |
| 9 | `=` `+=` `-=`... |
| 10 (le plus faible) | `,` |

Conséquences :
- `a + b * c` = `a + (b * c)`.
- `a == b && c == d` : les comparaisons passent avant `&&`.
- `*p++` = `*(p++)` ; pour incrémenter la valeur : `(*p)++`.
- `(size_t) - 1 / size` : le cast `(size_t)` s'applique à `-1`, puis on divise : `((size_t)-1) / size`.
- `sizeof(char) * ft_strlen(s) + 1` = `(sizeof(char) * ft_strlen(s)) + 1`.

**Règle pratique : si tu hésites, mets des parenthèses.** Elles ne coûtent rien et rendent la lecture sûre.

---

## 6. Les opérateurs sur les bits

On ne s'en sert pas dans la libft de base, mais on les rencontre partout ailleurs.

| Opérateur | Nom | Exemple (valeurs de 4 bits) |
|---|---|---|
| `&` | ET bit à bit | `1100 & 1010 = 1000` |
| `\|` | OU bit à bit | `1100 \| 1010 = 1110` |
| `^` | OU exclusif | `1100 ^ 1010 = 0110` |
| `~` | inverse tous les bits | `~0101 = 1010` |
| `<<` | décale à gauche (≈ × 2 par cran) | `0011 << 1 = 0110` |
| `>>` | décale à droite (≈ ÷ 2 par cran) | `0110 >> 1 = 0011` |

Ne pas confondre `&` (bits) et `&&` (logique), `|` et `||`.

```c
// FICHIER: bits.c
#include <stdio.h>

int	main(void)
{
	int	a;
	int	b;

	a = 12;
	b = 10;
	printf("12 & 10 = %d\n", a & b);
	printf("12 | 10 = %d\n", a | b);
	printf("12 ^ 10 = %d\n", a ^ b);
	printf("1 << 4  = %d\n", 1 << 4);
	printf("100 >> 2 = %d\n", 100 >> 2);
	printf("nombre impair ? 7 & 1 = %d, 8 & 1 = %d\n", 7 & 1, 8 & 1);
	return (0);
}
```

```text
12 & 10 = 8
12 | 10 = 14
12 ^ 10 = 6
1 << 4  = 16
100 >> 2 = 25
nombre impair ? 7 & 1 = 1, 8 & 1 = 0
```

---

## 7. L'opérateur virgule

`a, b` évalue `a`, puis `b`, et la valeur du tout est celle de `b`. Rarement utilisé. On le voit dans `ft_split` :

```c
return (free_tab(tab, k), NULL);
```
Exécute `free_tab(tab, k)`, puis renvoie `NULL`. Équivalent plus clair :
```c
free_tab(tab, k);
return (NULL);
```
(Le but est d'économiser une ligne pour respecter la limite de 25 lignes.)

Ne pas confondre avec la virgule qui sépare les arguments d'une fonction (`f(a, b)`), qui n'est pas cet opérateur.

---

## 8. `sizeof`

`sizeof` n'est pas une fonction mais un **opérateur** évalué à la compilation : il renvoie la taille en octets (type `size_t`). Les parenthèses sont obligatoires avec un type : `sizeof(int)`, facultatives avec une variable : `sizeof tab`.

---

## 9. Les idiomes de la libft

| Idiome | Sens |
|---|---|
| `s[i] - '0'` | valeur numérique d'un caractère chiffre |
| `n % 10 + '0'` | chiffre → caractère |
| `c += 32` / `c -= 32` | minuscule ↔ majuscule |
| `nb = -nb` | opposé |
| `sign = -sign` | alterne entre 1 et -1 |
| `sign = (nb < 0)` | 1 si négatif, 0 sinon |
| `n--` avant d'indexer | indice du dernier octet (`ft_memmove`) |
| `(size_t) - 1` | plus grand `size_t` |
| `count > (size_t) - 1 / size` | contrôle de dépassement de `count * size` |
| `i + j < n` | borne sur la position réelle |
| `*i`, `(*i)++` | valeur / incrémenter la valeur pointée |
| `!x`, `!*lst` | `x == 0` / `*lst == NULL` |

---

## 10. Exercices

1. Que valent `17 / 5`, `17 % 5`, `-17 / 5`, `-17 % 5` ?
2. Écris `int somme_chiffres(int n)` (positif) : `1234` donne `10`.
3. Que valent `a` et `i` après `i = 2; a = i++ * 3;` ?

```c
// FICHIER: exos_operateurs.c
#include <stdio.h>

static int	somme_chiffres(int n)
{
	int	somme;

	somme = 0;
	while (n > 0)
	{
		somme += n % 10;
		n /= 10;
	}
	return (somme);
}

int	main(void)
{
	int	i;
	int	a;

	printf("%d %d %d %d\n", 17 / 5, 17 % 5, -17 / 5, -17 % 5);
	printf("somme_chiffres(1234) = %d\n", somme_chiffres(1234));
	printf("somme_chiffres(0) = %d\n", somme_chiffres(0));
	i = 2;
	a = i++ * 3;
	printf("a = %d, i = %d\n", a, i);
	return (0);
}
```

```text
3 2 -3 -2
somme_chiffres(1234) = 10
somme_chiffres(0) = 0
a = 6, i = 3
```
