Funkcije su pod-programi koji se mogu pozvati unutar koda po potrebi. One služe za grupisanje niza instrukcija koje se često koriste ili čija je struktura kompleksnija.

## Definisanje funkcija u Python-u

Funkcije u Pythonu definišemo uz pomoć ključne reči `def` za uspostavljanje funkcije za kojom sledi ime funkcije i njeni parametri u zagradi. Izrazi koji se izvršavaju u okviru funkcije nalaziće se uvučeni u odnosu na red koji sadrži ovu ključnu reč.

```python
def hello(ime):
    '''Ispisuje pozdrav na konzolu'''
    print("Hello " + str(ime) + "!")
```

Samom definicijom funkcije mi samo određujemo šta je ona, a da bi se kod koji se nalazi u okviru funkcije izvršio, moramo da pozovemo funkciju.

```python
hello("world")
```

Osobina funkcija je da one mogu primiti jedan ili više parametara odvojenih zarezom u zagradi nakon imena funkcije. Uz pomoć parametara možemo prilikom poziva funkcije odrediti vrednosti tih parametara i primeniti ih na datu funkciju.

```python
hello("stranger")
hello("sunshine")
```

## Izjava `return`

Umesto funkcije `print` kojom neki sadržaj ispisujemo na konzoli, u funkcijama se često koristi i ključna reč `return` za povrat informacije izvršenjem date funkcije bez ispisivanja rezultata na konzolu.

```python
def hello(ime):
    '''Ispisuje pozdrav na konzolu'''
    return("Hello " + ime + "!")

hello("world")
```

Pozivom funkcije koja sadrži izraz `return` na konzoli se neće pojaviti ništa. Međutim, upotreba ove ključne reči omogućava nam da izlaz funkcije sačuvamo u nekoj promenljivoj nad kojom posle možemo izvršiti neki niz operacija, između ostalog i ispisati krajnji rezultat na konzoli ukoliko je to potrebno.

```python
def hello(ime):
    '''Ispisuje pozdrav na konzolu'''
    return("Hello " + ime + "!")

temp = hello("sunshine")
temp = "Good morning" + temp[5:]

print(temp)
```

U jednoj funkciji možemo imati nekoliko izjava `return` što nam može koristiti ako, na primer, naša funkcija sadrži i neki uslov i želimo da imamo različitu izlaznu informaciju u zavisnosti od istinitosti odnosno neistinitosti datog uslova.

```python
def da_li_je_mlađi_saradnik(ime):
    '''Daje odgovor na vekovima dugo pitanje'''
    if ime in ["Milan", "Milena", "Tijana", "Jovana", "Isidora"]:
        return ime + " bome jeste mlađi saradnik."
    else:
        return ime + " kanda nije mlađi saradnik."

print(da_li_je_mlađi_saradnik("Aniko"))
print(da_li_je_mlađi_saradnik("Jovana"))
```

***
### ZADATAK 1:

Napišite funkciju koja će kao svoj parametar moći da uzme neku rečenicu i kao povratnu informaciju vrati listu reči u rečenici.

```python
print(reči("Miloš je bio kreativan kada je smislio ovaj zadatak."))
# >>> ["Miloš", "je", "bio", "kreativan", "kada", "je", "smislio", "ovaj", "zadatak"]
```

***
### ZADATAK 2:

Napišite funkciju koja prepoznaje palindrome koja će za sledeće pozive funkcije dati vrednosti naznačene u komentaru.

```python
print(da_li_je_palindrom("potop"))
# >>> True
print(da_li_je_palindrom("kajmak"))
# >>> False
```

HINT: Razmislite o upotrebi indeksacije niski i funkcija `len()` i `range()`. [Podsetnik o indeksaciji niski.](https://forum.freecodecamp.org/t/python-slice-start-stop-step/19202)

***