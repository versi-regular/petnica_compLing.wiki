Funkcije služe za grupisanje niza instrukcija koje se ponovljeno koriste ili čija je struktura kompleksnija, pa ih je zbog toga svrsishodno grupisati u pod-programe koji se mogu pozvati u okviru koda po potrebi.

## Definisanje funkcija u Python-u

Funkcije u Python-u se sastoje of četiri ključna dela:
1. ključne reči `def` za uspostavljanje funkcije za kojom sledi ime funkcije
2. parametara funkcije koji slede u zagradi nakon imena funkcije i za njima sledi dvotačka
3. izraza koji se izvršavaju kada se funkcija pozove
4. izjave `return` kojom se iz funkcije vraća neka informacija nakon izvršenih izraza

```python
def ime_funkcije(parametar1, parametar2):
    rezultat = parametar1 + parametar2
    return rezultat
```