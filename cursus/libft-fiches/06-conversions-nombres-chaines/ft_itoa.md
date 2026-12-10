# ft_itoa

**Prototype** : `char *ft_itoa(int n)`

**Notion** : voir le [cours de ce dossier](cours.md).

## En une phrase

Convertit un entier en chaîne allouée (`-42` donne `"-42"`).

## L'idée

On compte les chiffres pour allouer, puis on remplit la chaîne **de droite à gauche** avec `% 10` et `/ 10`.

## Le code

```c
#include "libft.h"

static	int	ft_calclen(long long nb)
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
	char	*res;
	long	nb;
	int		len;
	int		sign;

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

## Ligne par ligne

Chaque ligne de code (hors accolades) est expliquée dans l'ordre.

**`#include "libft.h"`**

Inclut `libft.h` : les types (`size_t`, `t_list`...) et les prototypes des autres fonctions de la libft.

**1.** `static int ft_calclen(long long nb)`

Fonction utilitaire `static` : nombre de chiffres de `nb` (positif). `long long` pour pouvoir y mettre aussi la valeur absolue de `INT_MIN`.

**2.** `int len;`

Compteur de chiffres.

**3.** `len = 1;`

Tout nombre a au moins 1 chiffre (même 0).

**4.** `while (nb >= 10)`

Tant qu'il reste plus d'un chiffre.

**5.** `nb /= 10;`

Division entière par 10 : supprime le dernier chiffre (`123` devient `12`).

**6.** `len++;`

Un chiffre de plus compté.

**7.** `return (len);`

Nombre de chiffres.

**8.** `char *ft_itoa(int n)`

Fonction principale.

**9.** `char *res;`

Résultat.

**10.** `long nb;`

Copie de `n` dans un type plus large.

**11.** `int len;`

Longueur totale de la chaîne (chiffres + signe).

**12.** `int sign;`

1 si négatif, 0 sinon.

**13.** `nb = (long long)n;`

Copie `n` dans `nb` avant de toucher au signe : `-INT_MIN` ne tiendrait pas dans un `int`.

**14.** `sign = (nb < 0);`

Une comparaison vaut 1 (vrai) ou 0 (faux) : `sign` est 1 si `nb` est négatif.

**15.** `if (sign)`

Négatif ?

**16.** `nb = -nb;`

On travaille sur la valeur absolue.

**17.** `len = ft_calclen(nb) + sign;`

Chiffres + 1 pour le `-` éventuel.

**18.** `res = malloc(sizeof(char) * (len + 1));`

`len + 1` octets : le `+ 1` est pour le `\0`.

**19.** `if (!res)`

Allocation échouée ?

**20.** `return (NULL);`

On propage l'échec.

**21.** `res[len] = '\0';`

Pose le `\0` final **tout de suite**, à la dernière case.

**22.** `if (nb == 0)`

Cas particulier du zéro : la boucle suivante ne tournerait pas.

**23.** `res[0] = '0';`

Écrit le caractère `'0'`.

**24.** `while (nb > 0)`

Tant qu'il reste des chiffres.

**25.** `res[--len] = (nb % 10) + '0';`

`nb % 10` = dernier chiffre. `+ '0'` le convertit en caractère. `--len` décrémente **avant** : on écrit depuis la fin vers le début.

**26.** `nb /= 10;`

Supprime le chiffre qu'on vient d'écrire.

**27.** `if (sign)`

Nombre négatif ?

**28.** `res[0] = '-';`

La case 0 a été laissée libre : on y met le signe.

**29.** `return (res);`

Renvoie la chaîne (à libérer).

## Cas limites à retenir

- `INT_MIN` (-2147483648) : fonctionne grâce au type plus large.
- `0` : traité à part.
- Le chiffre des unités sort en premier mais s'écrit en dernier : d'où le remplissage depuis la fin.

## Exemple d'exécution

`ft_itoa(-42)` : `sign=1`, `nb=42`, `len = 2 + 1 = 3`, `res[3]='\0'`.
```
nb=42 : res[2] = '2', nb=4
nb=4  : res[1] = '4', nb=0
sign  : res[0] = '-'      -> "-42"
```
