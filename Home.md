[Popis štruktúry (anglicky)]( https://www.manpagez.com/man/5/hunspell/)


## Morfologická analýza

Položky slovníka Hunspell a affix pravidlá môžu používať medzeru alebo tabulátor ako oddelovač morfologického popisu, ktorý začína         3-znakovým ID poľa (dve písmená a dvojbodka): 

        slovo/flags po:noun is:nom

**Príklad:** definujeme jednoduchý zdroj s morfologickými informáciami a odvodenou príponou (`ds:`) a kategóriu časti reči (`po:`):

_Affix súbor_ (test.aff):
```
SFX X Y 1
SFX X 0 able . ds:able
```

_Slovníkový súbor_ (test.dic):
```
drink/X po:verb
```

_Testovací súbor_ (test.txt):
```
drink
drinkable
```

_Test:_
```sh
$ analyze test.aff test.dic test.txt
> drink
analyze(drink) = po:verb
stem(drink) = po:verb
> drinkable
analyze(drinkable) = po:verb ds:able
stem(drinkable) = drinkable
```
