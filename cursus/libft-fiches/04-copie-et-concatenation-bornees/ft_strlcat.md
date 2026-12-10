# ft_strlcat

**Prototype** : `size_t ft_strlcat(char *dst, const char *src, size_t n)`

**Notion** : voir le [cours de ce dossier](cours.md).

## En une phrase

Ajoute `src` à la fin de `dst`, sans dépasser `n` octets au total, avec un `\0` final. Renvoie la longueur qu'aurait la chaîne sans troncature.

## L'idée

On mesure `dst`, on copie `src` à la suite tant qu'il reste de la place, puis on termine par `\0`.

**Fonctions utilisées** : `ft_strlen`

## Le code

```c
#include "libft.h"

size_t	ft_strlcat(char *dst, const char *src, size_t n)
{
	size_t	i;
	size_t	k;

	i = ft_strlen(dst);
	if (n == 0)
		return (ft_strlen(src));
	if (i >= n)
		return (n + ft_strlen(src));
	k = 0;
	while (src[k] && i + k + 1 < n)
	{
		dst[i + k] = src[k];
		k++;
	}
	dst[i + k] = '\0';
	return (i + ft_strlen(src));
}
```

## Ligne par ligne

Chaque ligne de code (hors accolades) est expliquée dans l'ordre.

**`#include "libft.h"`**

Inclut `libft.h` : les types (`size_t`, `t_list`...) et les prototypes des autres fonctions de la libft.

**1.** `size_t ft_strlcat(char *dst, const char *src, size_t n)`

Signature. `n` est la taille totale du buffer `dst`.

**2.** `size_t i;`

Longueur actuelle de `dst` : c'est aussi l'indice où on va écrire.

**3.** `size_t k;`

Indice de lecture dans `src`.

**4.** `i = ft_strlen(dst);`

Mesure la chaîne déjà présente dans `dst`.

**5.** `if (n == 0)`

Cas 1 : aucun octet disponible.

**6.** `return (ft_strlen(src));`

On n'écrit rien. Longueur voulue = 0 + longueur de `src`.

**7.** `if (i >= n)`

Cas 2 : `dst` occupe déjà tout le buffer (ou plus) : pas de place pour ajouter.

**8.** `return (n + ft_strlen(src));`

On n'écrit rien. On renvoie `n` (la partie `dst` plafonnée) plus la longueur de `src`.

**9.** `k = 0;`

Cas normal : on lit `src` depuis le début.

**10.** `while (src[k] && i + k + 1 < n)`

Copie tant que `src` n'est pas finie et qu'il reste de la place **pour le `\0`** : la position d'écriture `i + k` plus 1 doit rester sous `n`.

**11.** `dst[i + k] = src[k];`

Écrit à la suite de `dst` le caractère `k` de `src`.

**12.** `k++;`

Caractère suivant.

**13.** `dst[i + k] = '\0';`

Termine la chaîne résultante.

**14.** `return (i + ft_strlen(src));`

Longueur voulue : `dst` d'origine + `src` complète. Si elle est ≥ `n`, il y a eu troncature.

## Cas limites à retenir

- Trois cas à distinguer : `n == 0`, `dst` déjà trop longue, cas normal.
- Le retour est toujours `longueur(dst) + longueur(src)` (avec `dst` plafonnée à `n`).

## Exemple d'exécution

`dst = "Hello"` (buffer de 8), `src = " World"`, `n = 8` : `i = 5`. On copie `' '` (k=0, 5+0+1=6 < 8) et `'W'` (k=1, 7 < 8) ; k=2 : 5+2+1=8 non < 8, stop. `dst = "Hello W"`. Retour : 5 + 6 = 11 (≥ 8 : tronqué).
