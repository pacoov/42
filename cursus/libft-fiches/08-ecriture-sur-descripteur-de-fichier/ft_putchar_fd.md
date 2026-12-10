# ft_putchar_fd

**Prototype** : `void ft_putchar_fd(char c, int fd)`

**Notion** : voir le [cours de ce dossier](cours.md).

## En une phrase

Écrit le caractère `c` sur le descripteur de fichier `fd`.

## L'idée

Un seul appel système : `write` d'un octet.

## Le code

```c
#include "libft.h"

void	ft_putchar_fd(char c, int fd)
{
	write(fd, &c, 1);
}
```

## Ligne par ligne

Chaque ligne de code (hors accolades) est expliquée dans l'ordre.

**`#include "libft.h"`**

Inclut `libft.h` : les types (`size_t`, `t_list`...) et les prototypes des autres fonctions de la libft.

**1.** `void ft_putchar_fd(char c, int fd)`

Signature. `fd` : 1 pour l'écran (sortie standard), 2 pour la sortie d'erreur, ou le descripteur d'un fichier ouvert.

**2.** `write(fd, &c, 1);`

`write(fd, adresse, nombre_d_octets)` : écrit 1 octet pris à l'adresse `&c` (l'adresse de la variable `c`). `write` veut une adresse, pas une valeur.

## Cas limites à retenir

- Chaque appel est un appel système : écrire beaucoup de caractères un par un est lent.
- La valeur de retour de `write` est ignorée.
