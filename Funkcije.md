Funkcije služe za grupisanje niza instrukcija koje se ponovljeno koriste ili čija je struktura kompleksnija, pa ih je zbog toga svrsishodno grupisati u pod-programe koji se mogu pozvati u okviru koda po potrebi.

## Definisanje funkcija u Python-u

Funkcije u Pythonu definišemo uz pomoć ključne reči `def` za uspostavljanje funkcije za kojom sledi ime funkcije. Izrazi koji se izvršavaju u okviru funkcije nalaziće se uvučeni u odnosu na red koji sadrži ovu ključnu reč.

```python
def hello():
    print("Hello world!")
```

Samom definicijom funkcije mi samo određujemo šta je ona, a da bi se kod koji se nalazi u okviru funkcije izvršio, moramo da pozovemo funkciju.

```python
hello()
```

Osobina funkcija je da one mogu primiti parametre koji slede u zagradi nakon imena funkcije. Uz pomoć parametara možemo prilikom poziva funkcije odrediti vrednosti tih parametara i primeniti ih na datu funkciju.

```python
# definisanje funkcije
def hello(ime):
    print("Hello " + ime + "!")

#pozivanje funkcije
hello("world")
hello("stranger")
```

## Izjava `return`

Umesto funkcije `print` u funkcijama se često koristi i ključna reč `return` za povrat informacije izvršenjem date funkcije bez ispisivanja rezultata na konzolu.

```python
# definisanje funkcije
def hello(ime):
    return("Hello " + ime + "!")

#pozivanje funkcije
hello("world")
hello("stranger")

```