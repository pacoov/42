# `const`, `static`, `unsigned`... les qualificateurs

Les **qualificateurs** modifient le sens d'un type ou d'une variable. Ce fichier rassemble ceux qu'on rencontre dans la libft.

## Sommaire
1. `const`
2. `static`
3. `unsigned` / `signed`
4. `volatile` et `register` (pour information)
5. `extern` (pour information)
6. Tableau récapitulatif
7. Exercices

---

## 1. `const`

`const` signifie « **lecture seule** » : le compilateur refuse toute modification.

```c
// FICHIER: const_base.c
#include <stdio.h>

static int	somme(const int *tab, int n)
{
	int	i;
	int	s;

	i = 0;
	s = 0;
	while (i < n)
	{
		s += tab[i];
		i++;
	}
	return (s);
}

int	main(void)
{
	int			t[3];
	const int	k = 5;

	t[0] = 1;
	t[1] = 2;
	t[2] = 3;
	printf("somme = %d, k = %d\n", somme(t, 3), k);
	return (0);
}
```

```text
somme = 6, k = 5
```

Si `somme` essayait d'écrire `tab[0] = 0;`, le compilateur refuserait (`assignment of read-only location`).

### Où placer `const` avec les pointeurs

Lis **de droite à gauche** à partir de l'étoile :

| Déclaration | `const` protège | On peut changer |
|---|---|---|
| `const char *s` | les **caractères** (`s[0] = 'a'` interdit) | le pointeur (`s = autre;` autorisé) |
| `char const *s` | idem (écriture équivalente) | idem |
| `char *const s` | le **pointeur** (`s = autre;` interdit) | les caractères |
| `const char *const s` | les deux | rien |

Dans la libft, `char const *s` (écriture du sujet pour `ft_substr`, `ft_strjoin`, `ft_split`, `ft_strtrim`, `ft_strmapi`) et `const char *s` sont **identiques**.

### Pourquoi `const` ?
- **Documenter** : « cette fonction ne modifie pas ma chaîne ».
- **Protéger** : le compilateur t'avertit si tu modifies par erreur.
- **Accepter les littéraux** : une fonction qui prend `char *` ne devrait pas recevoir `"abc"` ; `const char *` accepte tout.

### Retirer `const` avec un cast
`ft_strchr(const char *s, int c)` renvoie un `char *` (c'est la signature de la vraie `strchr`). Pour ça, on **retire** le `const` avec un cast :

```c
return ((char *)&s[i]);
```

C'est volontaire, mais dangereux : si l'appelant modifie le résultat alors que la chaîne d'origine est un littéral, ça plante. Le cast ne rend pas la zone modifiable, il fait seulement taire le compilateur.

Autre erreur courante : **passer un `const char *` à une fonction qui attend un `char *`** : avertissement `discards qualifiers`. C'est pour ça qu'on voit `count_mots((char *)s, c)` dans `ft_split`.

---

## 2. `static`

| Où | Effet |
|---|---|
| devant une **fonction** | visible **seulement dans ce fichier** (`static int is_sep(...)`) |
| devant une **variable globale** | idem |
| devant une **variable locale** | garde sa valeur entre les appels |

En libft, on utilise `static` presque uniquement pour les **fonctions utilitaires** d'un fichier (`is_set` dans `ft_strtrim.c`, `ft_calclen` dans `ft_itoa.c`...). Pourquoi ?
- pas de conflit si une autre fonction (de la libft, ou de quelqu'un qui utilise ta bibliothèque) a le même nom ;
- le prototype n'a pas besoin d'être dans `libft.h` ;
- la Norme limite à 5 fonctions par fichier : c'est la façon de découper proprement.

Une fonction `static` doit être **définie avant** d'être utilisée dans le fichier (ou avoir un prototype en haut).

---

## 3. `unsigned` / `signed`

Applicables aux types entiers (`char`, `short`, `int`, `long`).

| Type | Valeurs (exemple 4 octets) |
|---|---|
| `int` / `signed int` | -2 147 483 648 à 2 147 483 647 |
| `unsigned int` | 0 à 4 294 967 295 |
| `unsigned char` | 0 à 255 |
| `signed char` | -128 à 127 |

À retenir (détails dans `01-les-types.md`) :
- `unsigned` ne peut pas être négatif et **boucle** sous 0 ;
- comparer signé et non signé donne des surprises ;
- on lit les octets bruts comme `unsigned char` (`ft_memcmp`, `ft_memchr`, `ft_strncmp`) pour avoir 0 à 255 ;
- `char` seul est signé ou non selon la machine.

```c
// FICHIER: unsigned_char.c
#include <stdio.h>

int	main(void)
{
	char			c;
	unsigned char	u;

	c = (char)200;
	u = 200;
	printf("char : %d, unsigned char : %d\n", c, u);
	printf("c < 100 ? %s\n", c < 100 ? "oui (négatif !)" : "non");
	printf("u < 100 ? %s\n", u < 100 ? "oui" : "non (200)");
	return (0);
}
```

```text
char : -56, unsigned char : 200
c < 100 ? oui (négatif !)
u < 100 ? non (200)
```

---

## 4. `volatile` et `register` (pour information)

- `volatile` : dit au compilateur de ne pas optimiser les accès à la variable (elle peut changer « de l'extérieur », par exemple un signal). Rare.
- `register` : suggestion de garder la variable dans un registre du processeur. Obsolète, ignoré par les compilateurs actuels.

Tu n'en as pas besoin dans la libft.

---

## 5. `extern` (pour information)

`extern int x;` déclare une variable **définie ailleurs** (dans un autre fichier). Utile pour des variables globales partagées (interdites ou très limitées à 42). Une fonction déclarée dans un `.h` est implicitement `extern` : c'est pour ça qu'on peut l'appeler depuis un autre fichier.

---

## 6. Tableau récapitulatif

| Mot-clé | Sur | Signifie |
|---|---|---|
| `const` | donnée pointée | lecture seule |
| `const` après `*` | pointeur | le pointeur ne change plus de cible |
| `static` | fonction / globale | visible dans le fichier seulement |
| `static` | locale | valeur conservée entre appels |
| `unsigned` | entier | jamais négatif, valeurs doublées en positif |
| `signed` | entier | peut être négatif |
| `extern` | variable / fonction | défini dans un autre fichier |

---

## 7. Exercices

Dis ce que protège chaque déclaration :
1. `const int *p;`
2. `int *const p;`
3. `const int *const p;`
4. `static void f(void);` placée dans un `.c`.

**Corrigé**
1. La valeur pointée est en lecture seule ; `p` peut pointer ailleurs.
2. Le pointeur est constant (toujours la même cible) ; la valeur pointée est modifiable.
3. Les deux sont constants.
4. `f` n'est utilisable que dans ce fichier `.c`.
