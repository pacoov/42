# ft_putnbr_fd

**Prototype** : `void ft_putnbr_fd(int n, int fd)`

**Notion** : voir le [cours de ce dossier](cours.md).

## En une phrase

Écrit l'entier `n` en décimal sur `fd`.

## L'idée

Récursivité : pour écrire `123`, on écrit d'abord `12` (en s'appelant soi-même), puis le dernier chiffre `3`.

## Le code

```c
#include "libft.h"

void	ft_putnbr_fd(int i, int fd)
{
	char	c;
	long	nb;

	nb = i;
	if (nb < 0)
	{
		write(fd, "-", 1);
		nb = -nb;
	}
	if (nb > 9)
		ft_putnbr_fd(nb / 10, fd);
	c = nb % 10 + '0';
	write(fd, &c, 1);
}
```

## Ligne par ligne

Chaque ligne de code (hors accolades) est expliquée dans l'ordre.

**`#include "libft.h"`**

Inclut `libft.h` : les types (`size_t`, `t_list`...) et les prototypes des autres fonctions de la libft.

**1.** `void ft_putnbr_fd(int i, int fd)`

Signature.

**2.** `char c;`

Contiendra le chiffre à écrire, sous forme de caractère.

**3.** `long nb;`

Copie de `i` dans un type plus large.

**4.** `nb = i;`

Copie avant de toucher au signe : `-INT_MIN` ne tiendrait pas dans un `int`.

**5.** `if (nb < 0)`

Nombre négatif ?

**6.** `write(fd, "-", 1);`

Écrit le signe `-` (la chaîne `"-"` est une adresse, donc utilisable directement avec `write`).

**7.** `nb = -nb;`

On continue avec la valeur absolue.

**8.** `if (nb > 9)`

Plus d'un chiffre ? C'est la **condition d'arrêt** de la récursivité.

**9.** `ft_putnbr_fd(nb / 10, fd);`

Appel récursif : écrit tous les chiffres sauf le dernier (`nb / 10`). Cet appel finit **avant** que la ligne suivante s'exécute.

**10.** `c = nb % 10 + '0';`

Dernier chiffre (`nb % 10`) converti en caractère.

**11.** `write(fd, &c, 1);`

Écrit ce dernier chiffre.

## Cas limites à retenir

- `INT_MIN` fonctionne grâce au `long`.
- Profondeur maximale de la récursivité : 10 appels (un `int` a au plus 10 chiffres).

## Exemple d'exécution

`ft_putnbr_fd(42, 1)` :
```
putnbr(42) : 42 > 9 -> appelle putnbr(4)
  putnbr(4) : 4 > 9 faux -> écrit '4' et retourne
écrit '2'
=> affiche 42
```
Les appels les plus profonds écrivent les chiffres de gauche, les appels extérieurs ceux de droite.
