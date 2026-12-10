# Cours : convertir entre nombres et chaînes

Fonctions concernées : `ft_atoi` (chaîne → entier), `ft_itoa` (entier → chaîne).

Prérequis : `00-bases-du-c/06-operateurs.md` (division entière, modulo) et `01-les-types.md` (`long`, `unsigned`, dépassement).

## Sommaire
1. Le principe : chiffres, caractères, valeurs
2. `ft_atoi` : lire un nombre
3. La méthode de Horner (`result * 10 + chiffre`)
4. Les espaces, le signe, l'arrêt
5. Les dépassements d'`int`
6. `ft_itoa` : écrire un nombre
7. Calculer la longueur
8. Remplir la chaîne **de droite à gauche**
9. Le cas `INT_MIN`
10. Le cas `0`
11. Récapitulatif des pièges
12. Exercices avec corrigés

---

## 1. Le principe : chiffres, caractères, valeurs

Le caractère `'7'` n'est pas le nombre 7 : c'est le code ASCII 55. Les chiffres sont **contigus** dans la table (`'0'` = 48 ... `'9'` = 57), donc :

- **caractère → valeur** : `c - '0'`  (`'7' - '0'` = 7)
- **valeur → caractère** : `v + '0'`  (`7 + '0'` = `'7'`)

Et un nombre décimal est une suite de chiffres pondérés par des puissances de 10 :
```
472 = 4×100 + 7×10 + 2×1
```

---

## 2. `ft_atoi` : lire un nombre

`ft_atoi("  -42abc")` → `-42`. Elle lit **le début** de la chaîne :
1. saute les espaces ;
2. lit un signe éventuel ;
3. lit les chiffres tant qu'il y en a ;
4. s'arrête au premier caractère qui n'est pas un chiffre.

```c
int	ft_atoi(const char *str)
{
	int	i;
	int	result;
	int	sign;

	i = 0;
	sign = 1;
	result = 0;
	while (str[i] == ' ' || (str[i] >= 9 && str[i] <= 13))
		i++;
	if (str[i] == '+' || str[i] == '-')
	{
		if (str[i] == '-')
			sign = -sign;
		i++;
	}
	while (str[i] >= '0' && str[i] <= '9')
	{
		result = result * 10 + (str[i] - '0');
		i++;
	}
	return (result * sign);
}
```

---

## 3. La méthode de Horner (`result * 10 + chiffre`)

On lit les chiffres **de gauche à droite**. À chaque chiffre, on **décale** le nombre déjà lu d'un rang (× 10) et on **ajoute** le chiffre :

```
"472"
départ             result = 0
lit '4' : 0×10 + 4 = 4
lit '7' : 4×10 + 7 = 47
lit '2' : 47×10 + 2 = 472
```

C'est plus simple que de calculer les puissances de 10 : on n'a pas besoin de connaître la longueur à l'avance.

```c
// FICHIER: horner.c
#include "libft.h"
#include <stdio.h>

int	main(void)
{
	char	*s;
	int		i;
	int		result;

	s = "472";
	i = 0;
	result = 0;
	printf("départ : result = %d\n", result);
	while (s[i] >= '0' && s[i] <= '9')
	{
		printf("lit '%c' (valeur %d) : %d * 10 + %d = ", s[i], s[i] - '0', result, s[i] - '0');
		result = result * 10 + (s[i] - '0');
		printf("%d\n", result);
		i++;
	}
	printf("ft_atoi(\"472\") = %d\n", ft_atoi("472"));
	return (0);
}
```

```text
départ : result = 0
lit '4' (valeur 4) : 0 * 10 + 4 = 4
lit '7' (valeur 7) : 4 * 10 + 7 = 47
lit '2' (valeur 2) : 47 * 10 + 2 = 472
ft_atoi("472") = 472
```

---

## 4. Les espaces, le signe, l'arrêt

**Espaces à sauter** : l'espace `' '` et les caractères de code **9 à 13** : `\t` (9), `\n` (10), `\v` (11), `\f` (12), `\r` (13). D'où `str[i] == ' ' || (str[i] >= 9 && str[i] <= 13)`.

**Signe** : un seul `+` ou `-` est accepté, juste avant les chiffres.
- `sign = 1` par défaut ;
- sur `'-'`, `sign = -sign` (passe à -1) ;
- à la fin, `return (result * sign)`.

**Arrêt** : la boucle des chiffres s'arrête sur n'importe quoi d'autre : `"42abc"` → 42, `"abc"` → 0 (aucun chiffre lu : `result` reste 0), `"--5"` → 0 (après le premier `-`, le second n'est pas un chiffre).

```c
// FICHIER: atoi_demo.c
#include "libft.h"
#include <stdio.h>
#include <stdlib.h>

static void	essai(const char *s)
{
	printf("ft_atoi(\"%s\") = %d   (libc : %d)\n", s, ft_atoi(s), atoi(s));
}

int	main(void)
{
	essai("42");
	essai("-42");
	essai("+42");
	essai("   42");
	essai("\t\n 42");
	essai("42abc");
	essai("abc42");
	essai("");
	essai("--5");
	essai("+-5");
	essai("- 5");
	essai("0");
	essai("-0");
	essai("007");
	essai("2147483647");
	return (0);
}
```

```text
ft_atoi("42") = 42   (libc : 42)
ft_atoi("-42") = -42   (libc : -42)
ft_atoi("+42") = 42   (libc : 42)
ft_atoi("   42") = 42   (libc : 42)
ft_atoi("	
 42") = 42   (libc : 42)
ft_atoi("42abc") = 42   (libc : 42)
ft_atoi("abc42") = 0   (libc : 0)
ft_atoi("") = 0   (libc : 0)
ft_atoi("--5") = 0   (libc : 0)
ft_atoi("+-5") = 0   (libc : 0)
ft_atoi("- 5") = 0   (libc : 0)
ft_atoi("0") = 0   (libc : 0)
ft_atoi("-0") = 0   (libc : 0)
ft_atoi("007") = 7   (libc : 7)
ft_atoi("2147483647") = 2147483647   (libc : 2147483647)
```

On compare avec la vraie `atoi` : **les résultats doivent être identiques**.

---

## 5. Les dépassements d'`int` (et le cas `"-2147483648"`)

Un `int` va de -2 147 483 648 à 2 147 483 647. Pour `"99999999999"`, `result` **déborde** : comportement indéfini pour un entier signé. La vraie `atoi` ne définit pas non plus le résultat dans ce cas.

**Cas subtil : `"-2147483648"`** (= `INT_MIN`, une valeur **valide**). Dans cette version de `ft_atoi`, on accumule le nombre **en positif** : `result` doit atteindre 2 147 483 648, qui **dépasse `INT_MAX`** (2 147 483 647), avant de multiplier par `sign`. Sur une machine courante le résultat final est correct (le dépassement « boucle » et retombe sur la bonne valeur), mais c'est techniquement un **comportement indéfini** : UBSan (`-fsanitize=undefined`) le signale :

```
ft_atoi.c: runtime error: signed integer overflow: 2147483640 + 8 cannot be represented in type 'int'
```

Deux remèdes classiques :
- accumuler dans un **`long`** (64 bits) et ne convertir en `int` qu'à la fin ;
- accumuler **en négatif** (`result = result * 10 - chiffre`) puis inverser le signe si besoin.

Version sûre, à titre d'exemple (accumulation dans un `long`) :

```c
// FICHIER: atoi_sure.c
#include <stdio.h>
#include <stdlib.h>
#include <limits.h>

static int	atoi_sure(const char *str)
{
	int		i;
	int		sign;
	long	result;

	i = 0;
	sign = 1;
	result = 0;
	while (str[i] == ' ' || (str[i] >= 9 && str[i] <= 13))
		i++;
	if (str[i] == '+' || str[i] == '-')
	{
		if (str[i] == '-')
			sign = -sign;
		i++;
	}
	while (str[i] >= '0' && str[i] <= '9' && result <= (long)INT_MAX + 1)
	{
		result = result * 10 + (str[i] - '0');
		i++;
	}
	return ((int)(result * sign));
}

int	main(void)
{
	printf("atoi_sure(\"-2147483648\") = %d (libc : %d)\n", atoi_sure("-2147483648"), atoi("-2147483648"));
	printf("atoi_sure(\"2147483647\")  = %d\n", atoi_sure("2147483647"));
	printf("atoi_sure(\"-42\")         = %d\n", atoi_sure("-42"));
	return (0);
}
```

```text
atoi_sure("-2147483648") = -2147483648 (libc : -2147483648)
atoi_sure("2147483647")  = 2147483647
atoi_sure("-42")         = -42
```

(La condition `result <= (long)INT_MAX + 1` empêche aussi le `long` de déborder sur des chaînes de chiffres très longues.) Pour ton rendu, vérifie si ton sujet / ta moulinette teste cette valeur ; si oui, adopte l'une des deux méthodes.

---

## 6. `ft_itoa` : écrire un nombre

`ft_itoa(-42)` → `"-42"` (une chaîne **allouée**, à libérer).

On a deux difficultés :
1. **Combien d'octets allouer ?** → compter les chiffres.
2. **Dans quel ordre écrire ?** Le chiffre qu'on obtient en premier avec `% 10` est celui des **unités** (le dernier à droite). Il faut donc remplir **de droite à gauche**.

```c
static int	ft_calclen(long long nb)
{
	int	len;

	len = 1;
	while (nb >= 10)
	{
		nb /= 10;
		len++;
	}
	return (len);
}

char	*ft_itoa(int n)
{
	char		*res;
	long		nb;
	int			len;
	int			sign;

	nb = (long long)n;
	sign = (nb < 0);
	if (sign)
		nb = -nb;
	len = ft_calclen(nb) + sign;
	res = malloc(sizeof(char) * (len + 1));
	if (!res)
		return (NULL);
	res[len] = '\0';
	if (nb == 0)
		res[0] = '0';
	while (nb > 0)
	{
		res[--len] = (nb % 10) + '0';
		nb /= 10;
	}
	if (sign)
		res[0] = '-';
	return (res);
}
```

---

## 7. Calculer la longueur

`ft_calclen(nb)` : combien de chiffres dans `nb` (≥ 0) ?
- on part de `len = 1` (tout nombre, même 0, a au moins 1 chiffre) ;
- tant que `nb >= 10`, on retire un chiffre (`nb /= 10`) et on compte.

```
nb = 4721
nb >= 10 : nb = 472,  len = 2
nb >= 10 : nb = 47,   len = 3
nb >= 10 : nb = 4,    len = 4
nb < 10 : stop        -> 4 chiffres
```

Longueur totale de la chaîne = chiffres + 1 si négatif (pour le `-`). On alloue **+ 1** pour le `\0`.

---

## 8. Remplir la chaîne **de droite à gauche**

Pour `n = 1203` : `len = 4`, on alloue 5 octets.

```
res :  [ ? ][ ? ][ ? ][ ? ][ \0]        res[4] = '\0' posé d'abord
         0    1    2    3    4

nb = 1203 : 1203 % 10 = 3  -> res[3] = '3'  ; nb = 120
nb = 120  : 120 % 10  = 0  -> res[2] = '0'  ; nb = 12
nb = 12   : 12 % 10   = 2  -> res[1] = '2'  ; nb = 1
nb = 1    : 1 % 10    = 1  -> res[0] = '1'  ; nb = 0   -> la boucle s'arrête

res :  [ 1 ][ 2 ][ 0 ][ 3 ][ \0]
```

Les opérations :
- `nb % 10` : le **dernier chiffre** ;
- `+ '0'` : le convertit en **caractère** ;
- `nb /= 10` : **retire** ce chiffre ;
- `res[--len]` : on **décrémente `len` avant** de l'utiliser, ce qui place chaque chiffre un cran plus à gauche.

Pour un négatif, on garde la case 0 libre pour le `'-'` : la boucle s'arrête quand `len` atteint 1, puis `res[0] = '-'`.

```c
// FICHIER: itoa_demo.c
#include "libft.h"
#include <stdio.h>
#include <limits.h>

static void	essai(int n)
{
	char	*s;

	s = ft_itoa(n);
	if (!s)
		return ;
	printf("ft_itoa(%d) = \"%s\" (longueur %zu)\n", n, s, ft_strlen(s));
	free(s);
}

int	main(void)
{
	essai(0);
	essai(7);
	essai(-7);
	essai(10);
	essai(1203);
	essai(-1203);
	essai(INT_MAX);
	essai(INT_MIN);
	return (0);
}
```

```text
ft_itoa(0) = "0" (longueur 1)
ft_itoa(7) = "7" (longueur 1)
ft_itoa(-7) = "-7" (longueur 2)
ft_itoa(10) = "10" (longueur 2)
ft_itoa(1203) = "1203" (longueur 4)
ft_itoa(-1203) = "-1203" (longueur 5)
ft_itoa(2147483647) = "2147483647" (longueur 10)
ft_itoa(-2147483648) = "-2147483648" (longueur 11)
```

---

## 9. Le cas `INT_MIN`

`INT_MIN` = -2 147 483 648, et `INT_MAX` = 2 147 483 647. Le positif correspondant, **2 147 483 648, ne tient pas dans un `int`**. Écrire `n = -n;` avec `n = INT_MIN` déborde : comportement indéfini.

Solution du code : **copier `n` dans un type plus large** (`long long`, 8 octets) **avant** de prendre l'opposé :

```c
nb = (long long)n;
if (nb < 0)
	nb = -nb;       /* sans risque : nb est un long long */
```

Le même problème et la même solution existent dans `ft_putnbr_fd`.

---

## 10. Le cas `0`

La boucle `while (nb > 0)` **ne tourne pas** pour `nb == 0` : sans traitement spécial, la chaîne resterait `"?"`. D'où :
```c
if (nb == 0)
	res[0] = '0';
```
`ft_calclen(0)` renvoie 1 (grâce à `len = 1` au départ), donc on a bien la place.

---

## 11. Récapitulatif des pièges

| Piège | Conséquence |
|---|---|
| `-INT_MIN` en `int` | dépassement, résultat faux |
| `0` oublié dans `itoa` | chaîne non remplie |
| Oublier `+ '0'` | caractères de contrôle au lieu de chiffres |
| Oublier le `\0` ou le `+ 1` du malloc | débordement |
| Remplir de gauche à droite | chiffres à l'envers |
| `ft_atoi` : oublier le `+` | `"+42"` donne 0 |
| `ft_atoi` : signe répété | n'accepter qu'**un** signe |
| `ft_atoi` : espaces 9–13 | `\t`, `\n`... doivent être sautés |
| `ft_atoi` : ne pas s'arrêter au premier non-chiffre | `"42abc"` doit donner 42 |
| Écrire `n / 10` en flottant | division entière attendue |

---

## 12. Exercices avec corrigés

1. Écris `int ft_atoi_base(const char *s, int base)` pour les bases 2 à 10 (chiffres seulement).
2. Écris `char *itoa_hexa(unsigned int n)` (minuscules).
3. Trace à la main `ft_itoa(-905)`.
4. Pourquoi `ft_atoi("2147483648")` n'est-il pas fiable ?

```c
// FICHIER: exos_conv.c
#include "libft.h"
#include <stdio.h>

static int	atoi_base(const char *s, int base)
{
	int	i;
	int	r;
	int	d;

	i = 0;
	r = 0;
	while (s[i] >= '0' && s[i] <= '9')
	{
		d = s[i] - '0';
		if (d >= base)
			break ;
		r = r * base + d;
		i++;
	}
	return (r);
}

static char	*itoa_hexa(unsigned int n)
{
	char			*digits;
	char			tmp[9];
	char			*res;
	int				len;
	unsigned int	v;

	digits = "0123456789abcdef";
	len = 0;
	v = n;
	if (v == 0)
		tmp[len++] = '0';
	while (v > 0)
	{
		tmp[len++] = digits[v % 16];
		v /= 16;
	}
	res = malloc(len + 1);
	if (!res)
		return (NULL);
	res[len] = '\0';
	v = 0;
	while (len > 0)
		res[v++] = tmp[--len];
	return (res);
}

int	main(void)
{
	char	*h;

	printf("atoi_base(\"101\", 2) = %d\n", atoi_base("101", 2));
	printf("atoi_base(\"777\", 8) = %d\n", atoi_base("777", 8));
	printf("atoi_base(\"123\", 10) = %d\n", atoi_base("123", 10));
	h = itoa_hexa(255);
	printf("hexa(255) = %s\n", h);
	free(h);
	h = itoa_hexa(0);
	printf("hexa(0) = %s\n", h);
	free(h);
	h = itoa_hexa(48879);
	printf("hexa(48879) = %s\n", h);
	free(h);
	return (0);
}
```

```text
atoi_base("101", 2) = 5
atoi_base("777", 8) = 511
atoi_base("123", 10) = 123
hexa(255) = ff
hexa(0) = 0
hexa(48879) = beef
```

**Corrigé 3** : `n = -905` : `sign = 1`, `nb = 905`, `len = 3 + 1 = 4`, `res[4] = '\0'`. Boucle : `5` → `res[3]`, `0` → `res[2]`, `9` → `res[1]`, puis `res[0] = '-'` → `"-905"`.

**Corrigé 4** : 2 147 483 648 dépasse `INT_MAX`. Le résultat d'un débordement d'`int` signé n'est pas défini par le standard : c'est de l'UB, donc aucun résultat à attendre.
