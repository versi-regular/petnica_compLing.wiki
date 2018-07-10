Jedan od zadataka računarske lingvistike jeste pronalaženje i formalizacija jezičkih obrazaca. Do sada smo susretali operator `in` i metode `.startswith()` i `.endswith()` pomoću kojih smo proveravali da li je jedna niska sadržana u nekoj drugoj, odnosno da li neka niska počinje ili se završava određenim nizom karaktera.

```python
if "loš" in "Miloš":
    print("Niz 'loš' se nalazi u niski 'Miloš'.")

print("loš" in "Miloš")

print("Miloš".startswith("Mi"))
print("Miloš".endswith("loš"))
```

Korak dalje u formalizaciji jezičkih obrazaca jesu konačni automati i njihova predstava putem regularnih izraza.

Primeri problema koji se mogu rešiti putem konačnih automata:
* Pronalaženje i identifikacija nizova u tekstu (npr. identifikacija datuma, skraćenica, itd.)
* Transformacija teksta po nekom pravilu (npr. zamena nekog prefiksa, infiksa ili sufiksa nekim drugim)
* Validacija nizova (npr. provera da li je format neke mejl adrese, datuma ili drugog izraza određene strukture validan ili nije)
* Proveravanje prisutnosti varijabilnih nizova jednim upitom (npr. provera da li je neki niz predlog "sa" u njegovoj realizaciji i kao "s" i kao "sa" i kao "s'".

## Konačni automati

Bez upotrebe konačnih automata i regularnih izraza, problem kao što je proveravanje prisutnosti varijabilnih nizova mogli bismo rešiti na primer na sledeći način:

```python
niska = "Došla sam na žurku s Ktulu, ali je to bila loša ideja. Umesto da se druže sa mnom, svi su se igrali s' njom."

reči = niska.split(" ").lower()

for reč in reči:
    reč.strip(",").strip(".")
    if reč=="s" or reč=="s'" or reč =="sa":
        print("Pronađen predlog:", reč)

```

Konačnim automatom, ovaj slučaj bismo mogli da predstavimo na sledeći način:

![sa](https://github.com/versi-regular/petnica_compLing/blob/master/img/ka_sa.png)

Ovaj konačni automat bismo regularnim izrazom mogli da predstavimo kao: `^s(a|')?$`

## Specijalni karakteri u regularnim izrazima

* `.` označava bilo koji karakter (npr. `.iba` odgovara nizovima _riba_, _kiba_, _šiba_, _tiba_ itd.)
* `?` označava da je karakter ili grupa pre ovog simbola opcionalna (npr. `ka?o` odgovara i _kao_ i _ko_)

Kvantifikatori:
* `+` označava da se karakter ili grupa koja mu prethodi može javiti jednom ili više puta (npr. `ćao+` odgovara nizovima _ćao_, _ćaoo_, pa i _ćaoooooooo_)
* `*` označava da se karakter ili grupa koja mu prethodi može javiti jednom ili više puta ili nijednom (npr. `ćao*` odgovara nizovima _ća_, _ćao_, _ćaoo_, pa i _ćaoooooooo_)
* `{min,max}` _min_ i _max_ predstavljaju brojeve koji određuju broj javljanja od minimalno do maksimalno puta karaktera ili grupe koja prethodi (npr. `gr{1,3}` označava nizove _gr_, _grr_ i _grrr_)

Grupe:
* `()` označava grupu karaktera na koju se neki simbol odnosi (npr. u izrazu `(pa){1,3}ranoja` se `{min,max}` kvantifikator odnosi na digraf _pa_ i odgovara nizovima _paranoja_, _paparanoja_ i _papaparanoja_)

***
### ZADATAK 1:

Kojim nizovima odgovaraju sledeći regularni izrazi?
* `ab+c`
* `ab*c`
* `ab{3,5}c`
* `a(bc)+d`
* `a(bc)*d`
* `a(bc){1,2}d`
* `a(bc(de)*)+d`
* `a(bc(de)+)*d`
***

Alternacija:
* `|` označava da se neka od opcija koje ove simbol razdvaja mora javiti (npr. `(a|e|i|o|u)` označava da se mora javiti neki samoglasnik)
* `[]` skraćeni zapis alternacija između članova od jednog karaktera (npr. `[aeiou]`)

Graničnici:
* `^` označava početak niske
* `$` označava kraj niske

***
### ZADATAK 2:

Kojem/kojima od nizova (1-3) odgovaraju regularni izrazi (a-d)?
1. foobar
2. foo
3. bar

* a. `foo$`
* b. `^foo`
* c. `bar$`
* d. `^bar$`
***

Unapred definisane klase karaktera:
* `[a-z]`, `[a-f]` klasa ili pod-klasa engleskih slovnih karaktera
* `[0-9]` klasa numeričkih karaktera
* `[^0-9]` negacija klase karaktera
* `\d` označava `[0-9]` iliti bilo koji broj
* `\s` označava `[\t\n\r\f\v]`iliti bilo koji karakter koji obeležava prazan prostor
* `\w` označava `[a-zA-Z0-9_]` iliti bilo koji alfanumerički karakter

Escape:
* `\` možemo koristiti ako želimo da označimo da neki karakter ne želimo da tretiramo kao specijalan (npr. `\*` ako želimo da u izrazu stoji simbol _*_)
* 'sirovi' regularni izraz `r"\\section\n"` možemo koristiti ako želimo da koristimo regularni izraz za neki karakter koji sam po sebi sadrži kosu crtu (npr. `\n`)

***
### ZADATAK 3:
Napišite regularni izraz za proveru da li je neki niz prezime koje se završava na *-ić*.

***
### ZADATAK 4:
Napišite regularni izraz za proveru da li je neki niz datum u formatima prihvatljivim u srpskom jeziku.

***
### ZADATAK 5:
Napišite regularni izraz za proveru da li je neki niz mejl adresa.

Imajte na umu da mejl adrese:
* moraju da sadrže simbol @
* sadrže lokalni deo (pre @) i domenski deo (nakon @) završavaju se niskom koja označava domen koji sadrži barem jednu .
* mogu sadržati simbole - i ., s tim da - ne može stajati direktno pored simbola . ili @ i dva simbola . ne smeju stajati jedan do drugog

***

## Regularni izrazi u Python-u

```python
import re

pronađi = re.search(regularni_izraz, "tekst-za-proveru")

if pronađi == True:
    # kod koji se izvršava ako je pronađen niz koji odgovara regularnom izrazu
else:
    # kod koji se izvršava ako nije pronađen niz koji odgovara regularnom izrazu

```

```python
print(pronađi.group())
```