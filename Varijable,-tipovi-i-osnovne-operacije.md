## Varijable

Varijable (ili promenljive) možemo da zamislimo kao kutije u kojima možemo da skladištimo različite stvari.

Na primer, možemo da imamo varijable u kojima skladištimo brojeve, tekst, liste, itd.

```python
broj = 5
tekst = "Hello World"
lista = [1, 2, 3, 4]
```

Isto kao i kutije, varijable tokom vremena mogu da promene svoj sadržaj. Isprobajte sledeće:
```python
broj = 5
print(broj)
broj = "Zdravo!"
print(broj)
```

Varijable mogu imati sadržaj različitih tipova. Neki od njih su:

* **bulovi** (istinosne vrednosti): _bool_ (`True` i `False`)
* **brojevi**: _int_ (npr. `2`), _float_ (npr. `2.0`)
* **niske**: _str_ (npr. `"Petnica"`)
* **uređeni parovi**: _tuple_ (npr. `("Miloš", "rukovodilac")`)
* **liste**: _list_ (npr. `["Jovana", "Milan", "Milena", "Tijana"]`)
* **skupovi**: _set_ (npr. `{"Jovana", "Milan", "Milena", "Tijana"}`)
* **rečnici**: _dict_ (npr. `{"Prvi meni": "Bečka šnicla", "Drugi meni": "Punjena paprika"}`)

Tip određene varijable možemo otkriti uz pomoć funkcije `type()` na sledeći način:
```python
x = 3.14
type(a)
y = "Ovo će biti niska"
type(b)
```

## Tipovi

### Bulovi

Tip _bool_ predstavlja istinosne vrednosti `True` i `False`. Pomoću bulova možemo vršiti logičke operacije, na primer:
```python
a = True
b = False

print(not a) # print(not True)
print(a and b) # print(True and False)
print(a or b) # print(True or False)

# redosled operatora je not > and > or
print(a and not b) # print(True and not False)
```

Bulovi se najčešće koriste u uslovima, kojima ćemo se baviti kasnije. Uslovi uopšteno imaju formu "*Ako je nešto `True/False`, onda uradi: ...*" i pomoću njih možemo da kontrolišemo pod kojim uslovima želimo da se neki segment koda izvrši, odnosno ne izvrši.

Promenljive i vrednosti bilo kog tipa možemo porediti pomoću relacionih operatora i kao rezultat tog poređenja dobiti vrednost koja je tipa bul.

Relacioni operatori su:
* veće: **>**
* manje: **<**
* veće ili jednako: **>=**
* manje ili jednako: **<=**
* jednako: **==**
* nejednako: **!=**

Isprobajte sledeće:
```python
print(1458 + 8597 == 10055)
print(5 + 5 < 6 + 6)
print(8 + 4 >= 8 + 5)
print("kolač" != "torta")
print(len("kolač") != len("torta"))
```

### Niske

Niske su nizovi karaktera. One mogu sadržati jedan ili više karaktera. Python 3.x podržava i karaktere sa dijakriticima i ćirilične karaktere (jej za Python, pošto ovo nije podrazumevano u većini programskih jezika :)).

```python
x = "Ja sam niska."
y = 'I ja sam niska.'
z = "Niska je rekla: \"Morate da koristite kosu crtu ako želite da koristite navodnike unutar niski.\""

print(x) # print("Ja sam niska.")
print(y) # print('I ja sam niska.')
print(z) # print("Niska je rekla: \"Morate da koristite kosu crtu ako želite da koristite navodnike unutar niski.\"")
```

Dve promenljive koje su niske možemo da spojimo operacijom konkatenacije uz pomoć operatora +.

```python
p = "Prvi program koji smo napisali bio je:"
q = "Hello world"

r = p + q
```

Ako imamo nisku u kojoj skladištimo neku rečenicu, tu nisku možemo da pretvorimo u listu reči od kojih se ona sastoji uz pomoć metode `.split()` na sledeći način:
```python
rečenica = "Ja više neću biti niska."
lista_reči = rečenica.split(" ")
```

***

### ZADATAK 1:

Na predavanju *Uvod u računarsku lingvistiku* spomenuli smo proces tokenizacije prilikom kojeg neki tekst možemo podeliti na reči, odnosno tokene. Podelite sledeći tekst na njegove tokene. Koje probleme uočavate?

*Milena je sinoć videla Mitra, nežnog, zelenog skakavca ispred stacionara i uzviknula je: "Ju, Mitre, uplašio si me!". Ali Mitar se na to nije obazirao - žustro je skočio u Mileninom pravcu. Videvši to, Milena polete preko dvorišta i polete ka stacionaru brzinom svetlosti. Nažalost, svetlost je brža od automatskog mehanizma za otvaranje vrata. I tako ostade Milenin trag na ulaznim vratima IS Petnica.*

***

Ako želimo neku nisku da podelimo na listu karaktera od kojih se ona sastoji, možemo to uraditi funkcijom `list()` na sledeći način:
```python
niska = "Dokle ću više biti niska!"
karakteri = list(niska)
```

Ako želimo da izdvojimo neki deo niske i od nje načinimo drugu nisku, možemo to uraditi putem indeksacije. Indeksacijom "isecamo" određeni deo niske i time stvaramo novu nisku.

```python
niska = "Da li je moguće da sam i dalje niska?!"
jedan_karakter = niska[1]
nekoliko_karaktera = niska[0:15]
nekoliko_karaktera_s_kraja = niska[-15:-2]
```

Indeksacija u Python-u ima nekoliko specifičnih karakteristika:
* Brojanje elemenata kreće od 0.
* Brojanje elemenata sa kraja kreće od -1.
* Ukoliko određujemo početak i kraj indeksacije, krajnji indeks neće biti uključen u rezultat.

***

### ZADATAK 2:

Nakon što iz izdvojimo reči iz nekog teksta, ponekad će nam biti potrebno da izvršimo segmentaciju na morfeme. Jedna moguća segmentacija jeste odvajanje derivacionih sufiksa od tvorbene osnove. Na sledećim primerima, uz pomoć indeksacije dodelite novim promenljivama vrednosti osnova odnosno sufiksa sledećih reči.

```python
reč1 = "pevač"
reč2 = "beogradski"
reć3 = "spavanje"
```

***

Uz pomoć operatora `in` možemo da proverimo da li se neka niska nalazi unutar neke druge niske.

```python
x = "loš"
y = "Miloš"
z = "dobar"

print(x in y) #print("loš" in "Miloš")
print(z in y) #print("dobar" in "Miloš")
```

### Liste i skupovi

Liste i skupovi su kolekcije elemenata. Elementi kolekcije mogu biti brojevi, niske, liste, uređeni parovi, skupovi, rečnici, bulovi ili kombinacija svih ovih tipova.

```python
lista_brojeva = [1, 2, 2.5]
lista_niski = ["ovo", "je", "lista", "niski", "ova", "lista", "je", "kul"]
lista_svega = [True, "može", "i", "ovo", 5.0, [1, 2, "tri"]]
```

Elementima liste možemo pristupiti korišćenjem indeksacije na sledeći način:

```python
print(lista_brojeva[2])
print(lista_niski[0])
print(lista_svega[-1])
print(lista_svega[-1][2])
```

Putem indeksacije, u listi možemo i da izmenimo element koji se nalazi na određenom indeksu:

```python
print(lista_brojeva)
lista_brojeva[2] = 3
print(lista_brojeva)
```

Listama takođe možemo i da dodajemo nove elemente:
```python
print(lista_svega)
lista_svega.append("ćušpajz") # dodaje element na kraj liste
print(lista_svega)
lista_svega.insert(2, "brokoli") # dodaje element pod indeks koji je određen (u ovom slučaju pod indeks 2)
print(lista_svega)
```

Skupovi su neuređene kolekcije elemenata. Oni su slični listama, osim što se u njima elementi javljaju po jedan put i ne može im se pristupiti indeksacijom. Kako biste ovo isprobali, od liste `lista_niski` načinite skup korišćenjem funkcije `set()` na sledeći način:

```python
skup_niski = set(lista_niski)
print(lista_niski)
print(lista_niski[0])
```

Skupovima nove elemente možemo da dodamo na sledeći način:
```python
print(skup_niski)
skup_niski.add("razumeš")
```

### Rečnici

Rečnici su takođe kolekcije elemenata ali se razlikuju od listi i skupova po tome što sadrže rečničku odrednicu koju zovemo *ključ* (*key*) i rečnički unos koji se zove *vrednost* (*value*).

```python
telefonski_imenik = {"Paja Patak": 123456, "Mini Maus": 234567, "Šilja: "345678}
vukajlija = {"sojanica": "Posna pljeskavica. Garantovano bez trihinele.", "jahanje": "Omiljena aktivnost šefova za koju je potrebno da radnik ima konjske živce.", "šef": "Čovek koji nema smisao za umor."}
vrste_reči = {"imenice": ["polaznik", "seminar", "lingvistika", "Isidora"], "glagoli": ["slušati", "crtati", "jesti"], "zamenice": ["on", "ona", "ono"]}
```

Rečnički unos neke odrednice možemo da prikažemo pozivanjem vrednosti ključa tako što ćemo prvo navesti naziv rečnika, zatim u uglastim zagradama navesti ključ u formi: `rečnik[ključ]`.

```python
print(telefonski_imenik["Mini Maus"])
print(vrste_reči["imenice"])
```

Rečničkim odrednicama u bilo kom trenutku možemo da dodelimo novu vrednost na sledeći način:

```python
vukajlija["šef"] = "Miloš"
print(vukajlija)
```

Ukoliko želimo da izlistamo sve ključeve rečnika, možemo to uraditi pomoću metoda `.keys()`.

```python
print(telefonski_imenik.keys())
```

Ukoliko želimo da izlistamo sve vrednosti u rečniku, možemo to uraditi pomoću metoda `.values()`.
```python
print(vrste_reči.values())
```

Rečničku odrednicu sa unosom možemo obrisati funkcijom del.

```python
del telefonski_imenik["Mini Maus"]
print(telefonski_imenik)
```

***

### ZADATAK 3:

Napravite strukturu podataka pod promenljivom petnica, tako da ako ukucate print(petnica["A"]) dobijete spisak seminara na A odeljenju Petnice (ANT, AHL, IST, DIZ, DRH, LIN, PSI), ako ukucate print(petnica["B"]) dobijete spisak seminara na B odeljenju Petnice (BIO, BMD, EBH, HEM, GEO), a ako ukucate print(petnica["C"]) dobijete spisak seminara na C odeljenju petnice (AST, FIZ, MAT, PFE, RAČ, TEH).

***