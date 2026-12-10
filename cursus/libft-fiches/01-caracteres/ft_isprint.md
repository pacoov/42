# ft_isprint

**Prototype** : `int ft_isprint(int c)`

**Notion** : voir le [cours de ce dossier](cours.md).

## En une phrase

Renvoie 1 si le caractère est imprimable (espace compris).

## L'idée

Les caractères imprimables vont de l'espace (32) à `~` (126). Avant 32 et le 127 (`DEL`), ce sont des caractères de contrôle.

## Le code

```c
#include "libft.h"

int	ft_isprint(int i)
{
	if (i >= 32 && i <= 126)
		return (1);
	else
		return (0);
}
```

## Ligne par ligne

Chaque ligne de code (hors accolades) est expliquée dans l'ordre.

**`#include "libft.h"`**

Inclut `libft.h` : les types (`size_t`, `t_list`...) et les prototypes des autres fonctions de la libft.

**1.** `int ft_isprint(int i)`

Signature : `int` en entrée, 1 ou 0 en sortie.

**2.** `if (i >= 32 && i <= 126)`

Vrai pour 32 (espace) à 126 (`~`). 127 (`DEL`) est volontairement exclu.

**3.** `return (1);`

Imprimable.

**4.** `else`

Sinon...

**5.** `return (0);`

...non imprimable (`\n`, `\t`, `\0`, DEL...).

## Cas limites à retenir

- L'espace (32) est imprimable ; `'\n'` (10) ne l'est pas.
- 127 renvoie 0.
