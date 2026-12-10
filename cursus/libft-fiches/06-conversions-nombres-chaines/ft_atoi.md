# ft_atoi

**Prototype** : `int ft_atoi(const char *str)`

**Notion** : voir le [cours de ce dossier](cours.md).

## En une phrase

Convertit le début d'une chaîne en entier (`"  -42abc"` donne `-42`).

## L'idée

On saute les espaces, on lit un signe, puis on lit les chiffres en construisant le nombre (`résultat × 10 + chiffre`).

## Le code

```c
#include "libft.h"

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

## Ligne par ligne

Chaque ligne de code (hors accolades) est expliquée dans l'ordre.

**`#include "libft.h"`**

Inclut `libft.h` : les types (`size_t`, `t_list`...) et les prototypes des autres fonctions de la libft.

**1.** `int ft_atoi(const char *str)`

Signature : lit une chaîne, renvoie un `int`.

**2.** `int i;`

Indice de lecture.

**3.** `int result;`

Le nombre en cours de construction (toujours positif ici).

**4.** `int sign;`

Le signe : 1 ou -1.

**5.** `i = 0;`

Début de la chaîne.

**6.** `sign = 1;`

Positif par défaut.

**7.** `result = 0;`

On part de 0.

**8.** `while (str[i] == ' ' || (str[i] >= 9 && str[i] <= 13))`

Saute les espaces : le caractère espace, et les codes 9 à 13 (`\t`, `\n`, `\v`, `\f`, `\r`).

**9.** `i++;`

Caractère suivant.

**10.** `if (str[i] == '+' || str[i] == '-')`

Y a-t-il **un** signe ?

**11.** `if (str[i] == '-')`

Si c'est un moins...

**12.** `sign = -sign;`

...on inverse le signe : 1 devient -1.

**13.** `i++;`

On passe le signe. Un deuxième signe (`"--5"`) arrêtera la lecture des chiffres : résultat 0.

**14.** `while (str[i] >= '0' && str[i] <= '9')`

Tant que le caractère est un chiffre.

**15.** `result = result * 10 + (str[i] - '0');`

Décale le nombre d'un rang décimal (`× 10`) et ajoute le nouveau chiffre. `str[i] - '0'` transforme le caractère `'7'` (55) en la valeur 7.

**16.** `i++;`

Chiffre suivant.

**17.** `return (result * sign);`

Applique le signe. Le premier caractère non numérique a arrêté la lecture : `"42abc"` donne 42.

## Cas limites à retenir

- `"abc"` ou `""` : aucun chiffre, renvoie 0.
- Dépassement d'`int` : comportement indéfini (comme le vrai `atoi`).
- `"-2147483648"` (INT_MIN) donne le bon résultat, mais `result` atteint 2147483648 avant d'être multiplié par `sign` : c'est un dépassement d'`int` signé (UBSan le signale). Voir la version sûre dans le cours, section 5.
- `"--42"`, `"+-42"` : 0.

## Exemple d'exécution

`ft_atoi("  -42x")` : espaces sautés (i=2) ; `'-'` : `sign = -1`, i=3 ; `'4'` : result = 0×10+4 = 4 ; `'2'` : 4×10+2 = 42 ; `'x'` arrête ; renvoie 42 × -1 = -42.
