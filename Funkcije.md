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
    return "Hello " + ime + "!"

hello("world")
```

Pozivom funkcije koja sadrži izraz `return` na konzoli se neće pojaviti ništa. Međutim, upotreba ove ključne reči omogućava nam da izlaz funkcije sačuvamo u nekoj promenljivoj nad kojom posle možemo izvršiti neki niz operacija, između ostalog i ispisati krajnji rezultat na konzoli ukoliko je to potrebno.

```python
def hello(ime):
    '''Ispisuje pozdrav na konzolu'''
    return "Hello " + ime + "!" 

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

## Lokalne promenljive

U okviru funkcija možemo odrediti i koristiti promenljive koje nazivamo lokalnim promenljivama a koje karakteriše osobina da one vrednost imaju jedino unutar domena date funkcije, a van nje se one tretiraju kao nepostojeće.

```python
def mala_lokalna_promenljiva(x):
    m = 2
    return x * m

print(mala_lokalna_promenljiva(3))
print(mala_lokalna_promenljiva("hello"))
print(m)
```

Promenljive postoje u svom **imenskom prostoru** i van nje mogu nositi neku drugu vrednost. Van funkcija radi se o globalnom imenskom prostoru, dok se unutar funkcije radi o lokalnom imenskom prostoru. Isprobajte sledeći kod:

```python
p = "Vrednosti kupujem lokalno, živim globalno."

def mala_lokalna_promenljiva(x):
    p = "Ja sam promenljiva iz funkcije."
    return x + " " + p

print(p)
print(mala_lokalna_promenljiva("Da."))
```

**OPREZ!** Liste su promenljivi tipovi i lokalno im možemo promeniti vrednost.

```python
neka_lista = ["tek", "je", 3, "sata"]

def oops(lista):
    for i in range(len(lista)):
        lista[i] = "promenjeno"

print(neka_lista)
oops(neka_lista)
print(neka_lista)
```

## Rekurzija

Funkcije u Python-u imaju sposobnost rekurzije. Unutar funkcije možemo pozvati nju samu. Na primer, faktorijel nekog broja možemo generisati putem rekurzije na sledeći način:

```python
def faktorijel(n):
    if n == 1:
        return 1
    else:
        print("n je sada:", n)
        print("Pozivam faktorijel od n-1 =", n-1)
        rezultat = n * faktorijel(n-1)
        return rezultat
    
print(faktorijel(5))

```

***
### ZADATAK 3:

Jedan od najčešćih primera rekurzije u jeziku jesu predloško-padežne konstrukcije. Napišite rekurzivnu funkciju koja će od elemenata liste imenica u genitivu jednine generisati niz povezan predlogom *na*.

```python
def pp(lista):
    # prostor za vaš kod

print(pp(["knjizi", "stalku", "stolu", "podu", "zemlji"]))
# >>> na knjizi na stalku na stolu na podu na zemlji

```

***

## Moduli

U gornjim primerima videli smo kako da definišemo funkcije u istom fajlu u kojem se one i pozivaju. Međutim, Python nam omogućava i da funkcije ili grupe funkcija čuvamo u nekom drugom fajlu i uvezemo u naš program po potrebi. Ovo možemo da uradimo putem komande `import` koju smo već koristili za pozivanje funkcija koje se odnose na regularne izraze.

Na primer, možemo da imamo fajl sa funkcijama koje se odnose na rečnik pod nazivom `funkcije_za_rečnike.py` koji izgleda ovako:
```python
def ispiši_odrednice(rečnik):
    for key in rečnik.keys():
        print(key)

def ispiši_sortiran_rečnik(rečnik):
    for key in sorted(rečnik.keys()):
        print(key + "\t\t" + str(rečnik[key]))

def ispiši_sortiran_rečnik_po_vrednostima(rečnik):
    for key, value in sorted(rečnik.items(), key=lambda kv: kv[1], reverse=True):
        print(key + "\t\t" + str(value))
```

Ovaj fajl sadrži samo definicije funkcija koje se odnose na rečnike i u njemu ne postoje pozivi funkcija. Takav tip fajla nazivamo modulom. Module možemo da iskoristimo u nekom kodu u kojem ćemo uvesti funkcije modula i pozvati ih na sledeći način:

```python
import funkcije_za_rečnike

reči_sa_frekvencom = {"najopasnija":95, "burek":295, "pašenog":30, "dašak":90, "bivstvovanje":89, "ispitanica":95, "neznanje":1148}

print("REČI SA FREKVENCOM")
funkcije_za_rečnike.ispiši_odrednice(reči_sa_frekvencom)
print("SORTIRANE REČI PO FREKVENCI")
funkcije_za_rečnike.ispiši_sortiran_rečnik_po_vrednostima(reči_sa_frekvencom)

```

Kada funkcije uvozimo komandom `import`, ispred imena funkcije moramo da referišemo na modul (naziv fajla) iz kojeg je ona uvezena. Ukoliko je ime fajla iz koje uvozimo predugačko, možemo ga preimenovati na sledeći način.

```python
import funkcije_za_rečnike as fr
```

Uvođenjem skraćenice sada funkcije možemo pozivati kao:
```python
print("REČI SA FREKVENCOM")
fr.ispiši_odrednice(reči_sa_frekvencom)
print("SORTIRANE REČI PO FREKVENCI")
fr.ispiši_sortiran_rečnik_po_vrednostima(reči_sa_frekvencom)
```

Takođe možemo da uvezemo i samo određene funkcije iz nekog modula i to na sledeći način:
```python
from funkcije_za_rečnike import ispiši_sortiran_rečnik_po_vrednostima

reči_sa_frekvencom = {"najopasnija":95, "burek":295, "pašenog":30, "dašak":90, "bivstvovanje":89, "ispitanica":95, "neznanje":1148}

ispiši_sortiran_rečnik_po_vrednostima(reči_sa_frekvencom)
```

Upotrebom operatora `from`, direktno uvozimo određene funkcije i više ne moramo da referišemo na modul iz kojeg su one uvezene prilikom njihovog pozivanja.

## `if __name__ == '__main__':`

Kada Python interpreter učita `.py` fajl sa izvornim kodom, on automatski izvršava ceo kod koji se nalazi u tom fajlu. Međutim, neke `.py` fajlove ili funkcije iz drugih fajlova, kao što smo videli pod naslovom iznad, možemo da uvezemo u neki drugi fajl.

Jedna od mogućih situacija jeste da mi želimo da uvezemo neke funkcije iz fajla koji i sam sadrži pozive funkcija. Međutim, mi želimo da pozovemo te funkcije u datom fajlu nad drugačijim promenljivama ili izvršimo neki kod na način na koji se to ne dešava u modulu koji uvozimo.

Zbog ovoga postoji uslov za proveru da li se neki `.py` fajl pokreće kao glavni fajl koji izvršavamo ili kao modul `if __name__ == '__main__':`. Upotrebom ovog uslova osiguravamo da će kod koji za njim sledi biti izvršen jedino ako pokrenemo njega kao naš glavni `.py` fajl i neće biti izvršen ukoliko se taj sadržaj tog fajla uveze u neki drugi izvorni kod.

Konvencijom preporučeni kostur programa u Python-u izgleda ovako:

```python
# uvoženje modula ili funkcija iz modula
import modul_1
import modul_2
from modul_3 import neka_funkcija

# definisanje funkcija
def neka_druga_funkcija():
    #kod funkcije
    return povratna_informacija

if __name__=='main':
    # pozivi funkcija i ostali kod koji čini glavni program

```

Na ovaj način, ako je gornji program pokrenut kao glavni program, kod unutar uslova će se izvšiti. Međutim ukoliko isti fajl želimo da iskoristimo u nekom drugom programu kao modul, mi možemo pozvati njegove funkcije bez da se deo koda pod uslovom izvrši u tom slučaju.

***
### ZADATAK 4:

Pripremite modul za rad sa korpusom srWaC (`corpus_sample.xml`) koji će sadržati sledeće funkcije:
* `učitaj_sadržaj_korpusa` - Ova funkcija treba da kao svoj argument uzme ime fajla, otvori fajl, učita njegov sadržaj, ukloni nepotrebne delove i sačuva reč, reč sa malim slovima, lemu i oznaku za vrstu reči kao listu unutar liste koja će sadržati sve unose iz korpusa.
* `izbroj_frekvence_reči` - Ova funkcija treba da kao svoj argument uzme listu koja sadrži liste unosa iz korpusa, izdvoji reči, izračuna njihovu frekvencu i vrati rečnik koji sadrži reči i frekvence.
* `izbroj_frekvence_lema` - Ova funkcija treba da kao svoj argument uzme listu koja sadrži liste unosa iz korpusa, izdvoji leme, izračuna njihovu frekvencu i vrati rečnik koji sadrži leme i frekvence.
* `ispiši_po_frekvenci` - Ova funkcija treba da kao svoj argument uzme rečnik frekvenci i ime izlaznog fajla i u fajl ispiše sortirane unose sa njihovom frekvencom.

U novom fajlu učitajte modul i pozovite njegove funkcije ukoliko se taj fajl pokrene kao glavni fajl.

Koje bismo još funkcije mogli da dodamo?