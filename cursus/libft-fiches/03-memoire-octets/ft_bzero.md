# ft_bzero

**Prototype** : `void ft_bzero(void *s, size_t n)`

**Notion** : voir le [cours de ce dossier](cours.md).

## En une phrase

Met à zéro les `n` premiers octets de la zone `s`.

## L'idée

C'est `ft_memset` avec la valeur 0, sans valeur de retour.

**Fonctions utilisées** : `ft_memset`

## Le code

```c
#include "libft.h"

void	ft_bzero(void *s, size_t n)
{
	ft_memset(s, 0, n);
}
```

## Ligne par ligne

Chaque ligne de code (hors accolades) est expliquée dans l'ordre.

**`#include "libft.h"`**

Inclut `libft.h` : les types (`size_t`, `t_list`...) et les prototypes des autres fonctions de la libft.

**1.** `void ft_bzero(void *s, size_t n)`

Signature : ne renvoie rien (`void`). `s` est le début de la zone, `n` le nombre d'octets.

**2.** `ft_memset(s, 0, n);`

Délègue à `ft_memset` : écrit 0 dans les `n` octets. Le résultat de `ft_memset` est ignoré.

## Cas limites à retenir

- `n = 0` : ne fait rien.
- Utilisée par `ft_calloc` pour initialiser la mémoire allouée.
