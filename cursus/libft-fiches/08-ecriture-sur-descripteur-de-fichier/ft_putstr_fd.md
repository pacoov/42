# ft_putstr_fd

**Prototype** : `void ft_putstr_fd(char *s, int fd)`

**Notion** : voir le [cours de ce dossier](cours.md).

## En une phrase

Écrit la chaîne `s` sur `fd`.

## L'idée

On parcourt la chaîne et on écrit chaque caractère avec `write`.

## Le code

```c
#include "libft.h"

void	ft_putstr_fd(char *str, int fd)
{
	int	i;

	i = 0;
	while (str[i])
	{
		write(fd, &str[i], 1);
		i++;
	}
}
```

## Ligne par ligne

Chaque ligne de code (hors accolades) est expliquée dans l'ordre.

**`#include "libft.h"`**

Inclut `libft.h` : les types (`size_t`, `t_list`...) et les prototypes des autres fonctions de la libft.

**1.** `void ft_putstr_fd(char *str, int fd)`

Signature.

**2.** `int i;`

Indice.

**3.** `i = 0;`

Premier caractère.

**4.** `while (str[i])`

Jusqu'au `\0` (non écrit).

**5.** `write(fd, &str[i], 1);`

Écrit 1 octet à l'adresse `&str[i]`.

**6.** `i++;`

Caractère suivant.

## Cas limites à retenir

- `str == NULL` fait planter.
- Un seul `write(fd, str, ft_strlen(str))` ferait le même travail en un appel système.
