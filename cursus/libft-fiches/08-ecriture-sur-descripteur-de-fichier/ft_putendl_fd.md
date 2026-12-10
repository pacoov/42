# ft_putendl_fd

**Prototype** : `void ft_putendl_fd(char *s, int fd)`

**Notion** : voir le [cours de ce dossier](cours.md).

## En une phrase

Écrit la chaîne `s` suivie d'un retour à la ligne sur `fd`.

## L'idée

Comme `putstr`, puis un `'\n'`.

**Fonctions utilisées** : `ft_putchar_fd`

## Le code

```c
#include "libft.h"

void	ft_putendl_fd(char *s, int fd)
{
	int	i;

	i = 0;
	while (s[i])
	{
		ft_putchar_fd(s[i], fd);
		i++;
	}
	ft_putchar_fd('\n', fd);
}
```

## Ligne par ligne

Chaque ligne de code (hors accolades) est expliquée dans l'ordre.

**`#include "libft.h"`**

Inclut `libft.h` : les types (`size_t`, `t_list`...) et les prototypes des autres fonctions de la libft.

**1.** `void ft_putendl_fd(char *s, int fd)`

Signature.

**2.** `int i;`

Indice.

**3.** `i = 0;`

Premier caractère.

**4.** `while (s[i])`

Jusqu'au `\0`.

**5.** `ft_putchar_fd(s[i], fd);`

Écrit un caractère avec `ft_putchar_fd` (on réutilise ses propres fonctions).

**6.** `i++;`

Caractère suivant.

**7.** `ft_putchar_fd('\n', fd);`

Écrit le retour à la ligne final.

## Cas limites à retenir

- `s == NULL` fait planter.
