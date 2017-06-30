Ponekad nam je potrebno da izvršimo neke korake u našem kodu:
* pod određenim uslovima: `if`, `elif` i `else`
* iterativno: `while`, `for`

## If, elif i else

![if](https://github.com/versi-regular/petnica_compLing/blob/master/img/if.png)

[Thater, S. & Friedrich, A. (2014) *Introduction to Python Programming - Control Structures* [Prezentacija sa predavanja]]

```python
x = 2
y = 3

if x < 5:
    x = x + 2 # x += 2
else:
    y = y + 1 # y += 1

print(x, y)    
```

![else](https://github.com/versi-regular/petnica_compLing/blob/master/img/else.png)

[Thater, S. & Friedrich, A. (2014) *Introduction to Python Programming - Control Structures* [Prezentacija sa predavanja]]

```python
x = 5
y = 0

if x < 5:
    x = x + 2 # x +=2
else:
    y = y + 1 # y +=1

print(x, y)    
```

Kostur *if* - *elif* - *else* strukture:
```python
a = # dopuniti
b = # dopuniti

if a < b:
    print("Ovo ispisujem ako je a manje od b")
elif a > b:
    print("Ovo ispisujem ako je a veće od b")
else:
    print("Ovo ispisujem u svim ostalim slučajevima, tj. ako je a jednako b")
```

U ovim strukturama, jako je bitno do kog nivoa uvlačite kod:
```python
a = # dopuniti
b = # dopuniti
c = # dopuniti

if a < b:
    if a < c:
        print("Ovo ispisujem ako je a manje od b i ako je a manje od c")
    else:
        print("Ovo ispisujem ako je a manje od b i ako a nije manje od c")

if a < b:
    if a < c:
        print("Ovo ispisujem ako je a manje od b i ako je a manje od c")
else:
    print("Ovo ispisujem ako a nije manje od b")
```

## While

![while](https://github.com/versi-regular/petnica_compLing/blob/master/img/while.png)

[Thater, S. & Friedrich, A. (2014) *Introduction to Python Programming - Control Structures* [Prezentacija sa predavanja]

```python
x = 2
y = 3

while x < 5:
    y = y * 2 # y *= 2
    x = x + 1 # x += 1

print(x, y)
```

## For

```python
for i in range(0,10):
    print(i)
```
```python
mlSaradnici = ["Milena", "Milan", "Jovana", "Tijana"]
for saradnik in mlSaradnici:
    print(saradnik)
```

Iteracije i uslovi se mogu takođe i kombinovati. Na primer, ako želimo izbrojimo koliko ima brojeva od 0 do 100 koji su manji od 20 i deljivi su sa 2, možemo napisati sledeće:
```python
brojevi = 0
for x in range(0,101):
    if x < 20 and x % 2 == 0:
        brojevi = brojevi + 1 # brojevi += 1
print(brojevi)
```

## Primeri iz lingvistike

1\. Modifikujte listu **reči** tako da sadrži elemente u ženskom rodu.
```python
reči = ["novinar", "trener", "muzičar", "pekar", "lekar", "apotekar"]
sufiks = "ka"

for i in range(len(reči)):
	reči[i] = reči[i] + sufiks

print(reči)
```

* Kako biste iz liste **reči** koji sada sadrži elemente u ženskom rodu modifikovali listu tako da sadrži tvorbene osnove?

2\. Isidora želi da zna koliko puta se reči "lavica" i "tigrica" javljaju u korpusu.
```python
lavica = 0
tigrica = 0
korpus = "Juče sam bio u zoo vrtu. Video sam tri lava i bila je tu jedna lavica. Lavica nije imala grivu, jer to imaju samo muški lavovi. Bila je u zoo vrtu i jedna tigrica. Ona je imala jako lepo krzno. Bilo mi je žao što tigrica i lavica ne mogu da se druže, jer mislim da bi se baš lepo slagale pošto su obe mačke."

tokeniziraniKorpus = korpus.split(" ")

for reč in tokeniziraniKorpus:
    # prebacivanje reči u mala slova
    reč = reč.lower()
    # uklanjanje interpunkcijskih znaka
    reč = reč.strip(",.")
    if reč == "lavica":
        lavica += 1 # lavica = lavica + 1
    elif reč == "tigrica":
        tigrica += 1 # tigrica = tigrica + 1

print("Broj javljanja reči lavica:", lavica)
print("Broj javljanja reči tigrica:", tigrica)
```

* Kako biste sa dodavanjem 3 linije koda (na različitim mestima u već postojećem kodu) mogli da dobijete koliko različitih oblika reči ima u Isidorinom korpusu?

3\. Tijana treba da izbroji koliko puta se prilozi *ovde*, *tamo*, *tu*, *desno* i *negde* javljaju u korpusu.

```python
brojPriloga = 0
prilozi = ["ovde", "tamo", "tu", "desno", "negde"]
korpus = "Ovde mi je baš lepo. Džunglu ne volim. Ne bih volela da sam tamo. Moje mesto je tu. Tu se osećam kao da sam kod kuće. Stavila sam svoju šoljicu kafe desno, e baš tu."

tokeniziraniKorpus = korpus.split(" ")

for reč in tokeniziraniKorpus:
    # prebacivanje reči u mala slova
    reč = reč.lower()
    # uklanjanje interpunkcijskih znaka
    reč = reč.strip(",.")
    if reč in prilozi:
        brojPriloga += 1 # brojPriloga = brojPriloga + 1

print(brojPriloga)
```

 * Koliko različitih priloga ima u Kaćinom korpusu?

4\. Aniko želi da ištampa 10 nasumičnih reči iz korpusa.

```python
# uvoženje funkcije randint za generisanje nasumičnih brojeva iz određenog raspona
from random import randint

korpus = "Hej tata, hej mama, hej deda moj, pevajte s nama tu pesmu o njoj. Hej tata, hej mama, hej deda moj, pričajte deci o izreci toj. Bila jednom jedna baba. Nije znala šta da radi. Dosadan joj bio život. Leva ruka, desna ruka! Da li znate šta? Da! Trla baba lan da joj prođe dan, da joj prođe, da joj prođe, da joj prođe dan..."

tokeniziraniKorpus = korpus.split(" ")
reciBezInterpunkcije = list()

for rec in tokeniziraniKorpus:
    rec = rec.lower()
    rec = rec.strip(",...")
    reciBezInterpunkcije.append(rec)

i = 0
while i != 10:
    nasumicniBroj = randint(0, len(reciBezInterpunkcije)-1)
    rec = reciBezInterpunkcije[nasumicniBroj]
    print(rec)
    i += 1

```

5\. Milena želi listu digrama (računajući razmak i znake interpunkcije kao karaktere) koji se javljaju u njenom korpusu.
```python
korpus = "Ovaj korpus sam sastavljala dok je Isidora sedela u kancelariji i puštala pesme benda The National. Pitala me je da li mi se bend sviđa i rekla je da ona misli da je to super muzika za preko dana. Pošto bukvalno više nemam ideja šta da kucam ovde, nastaviću da ispisujem šta se sve nalazi oko mene. Levo od mene su dva tanjira koje je Milena oprala. Deluju čisto. S leve strane računara nalazi se tirkizni lak čije je ime u stvari Green. Nije mi baš najjasnije ko tu ne vidi boje. S desne strane računara nalazi se providni lak, ali je bočica obojena u crno, pa je Tijana zbog toga prošlog seminara mislila da je crn. Nejasni su mi proizvođači lakova. "

korpus = korpus.lower()
digrami = list()

for i in range(len(korpus)):
   digram = korpus[i:i+2]
   digrami.append(digram)

print(digrami)
```

* Kako bi Milena mogla da dobije listu digramskih tipova?
* Kako bi Milena mogla da izračuna srazmeru tipova naspram tokena digrama (*Type/Token Ratio (TTR)*) njenog korpusa?

___

BONUS: Ispišite tekst pesme Dodole unatrag tako da poslednja rečenica bude prva, a prva poslednja, zatim i da poslednja reč u svakoj rečenici bude prva, a prva reč bude poslednja.

```
#!python
dodole = "Oj, dodole, mili Bože\noj, dodo, dodole\nNaša doda Boga moli\noj, dodo, dodole\nSitna kiša da zarosi\noj, dodo, dodole\nNaša polja da potopi\noj, dodo, dodole\nI da rodi bel' pšenica\noj, dodo, dodole\nI kukuruz sa dva klasa\noj, dodo, dodole\nŠto molila umolila\noj, dodo, dodole\nSitna kiša zarosila\noj, dodo, dodole\nNaša polja potopila\noj, dodo, dodole\nI rodila bel' pšenica\noj, dodo, dodole\nI kukuruz sa dva klasa\noj, dodo, dodole"
```