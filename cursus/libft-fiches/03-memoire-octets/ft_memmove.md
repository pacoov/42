# ft_memmove

**Prototype** : `void *ft_memmove(void *dst, const void *src, size_t n)`

**Notion** : voir le [cours de ce dossier](cours.md).

## En une phrase

Comme `memcpy`, mais **fonctionne même si les zones se chevauchent**.

## L'idée

Si la destination est après la source, on copie à l'envers (de la fin vers le début) ; sinon à l'endroit. Dans les deux cas, on ne lit jamais un octet déjà écrasé.

## Le code

```c
#include "libft.h"

void	*ft_memmove(void *dst, const void *src, size_t n)
{
	size_t	i;

	i = 0;
	if ((char *)dst > (char *)src)
	{
		while (n > 0)
		{
			n--;
			((char *)dst)[n] = ((char *)src)[n];
		}
	}
	else
	{
		while (i < n)
		{
			((char *)dst)[i] = ((char *)src)[i];
			i++;
		}
	}
	return (dst);
}
```

## Ligne par ligne

Chaque ligne de code (hors accolades) est expliquée dans l'ordre.

**`#include "libft.h"`**

Inclut `libft.h` : les types (`size_t`, `t_list`...) et les prototypes des autres fonctions de la libft.

**1.** `void *ft_memmove(void *dst, const void *src, size_t n)`

Signature identique à `ft_memcpy`.

**2.** `size_t i;`

Indice utilisé pour la copie à l'endroit.

**3.** `i = 0;`

Initialise `i` (utile seulement dans le `else`).

**4.** `if ((char *)dst > (char *)src)`

Compare les **adresses** : `dst` est-elle plus loin en mémoire que `src` ? Si oui, la fin de `src` peut chevaucher le début de `dst` : il faut copier à l'envers.

**5.** `while (n > 0)`

Copie à l'envers : on utilise `n` lui-même comme compteur qui descend.

**6.** `n--;`

Passe à l'indice du dernier octet non copié (de n-1 à 0). Décrémenter **avant** la copie évite d'avoir un indice négatif avec un `size_t`.

**7.** `((char *)dst)[n] = ((char *)src)[n];`

Copie l'octet d'indice `n`, en partant de la fin.

**8.** `else`

Sinon (`dst` avant ou égale à `src`) : copie classique, sans danger.

**9.** `while (i < n)`

Copie à l'endroit, de 0 à n-1.

**10.** `((char *)dst)[i] = ((char *)src)[i];`

Copie l'octet `i`.

**11.** `i++;`

Octet suivant.

**12.** `return (dst);`

Renvoie le début de la destination.

## Cas limites à retenir

- `dst == src` : va dans le `else`, copie chaque octet sur lui-même, sans effet.
- `n = 0` : rien n'est copié.

## Exemple d'exécution

Exemple de chevauchement : `s = "ABCDEF"`, `ft_memmove(s + 2, s, 4)` (`dst > src`, donc à l'envers).
```
avant  : A B C D E F
n=3 : dst[3]=src[3]  -> A B C D D F
n=2 : dst[2]=src[2]  -> A B C C D F
n=1 : dst[1]=src[1]  -> A B B C D F
n=0 : dst[0]=src[0]  -> A B A B C D   <- "ABCD" recopié à partir de l'indice 2
```
À l'endroit, `dst[0]=src[0]` aurait écrasé `C` avant qu'on le recopie.
