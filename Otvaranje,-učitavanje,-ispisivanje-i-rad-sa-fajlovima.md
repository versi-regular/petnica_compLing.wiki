Jezički podaci s kojima smo do sada radili bili su niske koje su bile deo našeg koda. Međutim, ukoliko želimo da radimo sa podacima koji potiču iz drugih izvora (npr. neki tekstualni fajl ili korpus) - posebno ako su ti podaci većeg obima - biće nam lakše da te podatke učitamo pomoću koda prilikom izvršenja programa a ne da ga kopiramo direktno u sam programski kod.

## Otvaranje fajlova

Fajlovi u Python-u se mogu otvoriti na 2 načina:
1. pomoću funkcije `open()` - U ovom slučaju je neophodno da nakon završetka rada s fajlom ukucate i komandu za zatvaranje fajla kako on ne bi ostao u radnoj memoriji.

```python
# otvaranje fajla
fajl = open("naziv_fajla.txt", "r", encoding="utf-8")

# kod koji nešto radi nešto sa sadržajem fajla

# zatvaranje fajla
fajl.close()
```
2. pomoću izjave `with` u kombinaciji sa funkcijom `open()` - U ovom slučaju komanda za zatvaranja fajla nije neophodna, međutim, kod koji nešto radi nešto sa sadržajem fajla mora biti uvučen, tako da bude u domenu funkcije za otvaranje fajla.

```python
# otvaranje fajla
with open("naziv_fajla.txt", "r", encoding="utf-8") as fajl:
    # kod koji nešto radi nešto sa sadržajem fajla
```

Drugi argument funkcije `open()` može biti:
* "r" - čita fajl
* "w" - piše u fajl
* "w+" - čita i piše u fajl
* "a+" - piše u fajl tako što dodaje sadržaj nakon poslednje linije već postojećeg sadržaja

Nakon otvaranja fajla, njegov tip je _TextIOWrapper_ i kao takav njegov sadržaj ne možemo ispisati u konzolu pomoću komande `print()`.

Isprobajte sledeće:
```python
print(type(fajl))
print(fajl)
```

## Ispisivanje sadržaja fajla na konzolu

Sadržaj fajla otvoren u programskom kodu možemo ispisati iteracijom kroz njegove redove na sledeći način:
```python
# otvaranje fajla
with open("naziv_fajla.txt", "r", encoding="utf-8") as fajl:
    # učitavanje sadržaja fajla
    for red in fajl:
        print(red)
```

## Ispisivanje sadržaja u fajl

Za ispisivanje sadržaja u fajl, potrebno ga je otvoriti na jedan od dva načina navedena na početku dokumenta, s tim da je nakon navođenja imena fajla, u funkciji `open()` potrebno dodati argumente `"w"` ili `"w+"` ili `a+` umesto argumenta `"r"`. 
Sadržaj se u fajl može upisati metodom `.write()`. Argument ovog metoda obavezno mora biti niska (str). Metod `.write()` funkcioniše za pisanje fajlova kao što funkcija `print()` funkcioniše za ispisivanje u konzoli.

```python
# otvaranje fajla
noviFajl = open("naziv_fajla.txt", "w", encoding="utf-8")

# kod koji nešto radi nešto sa sadržajem fajla
noviFajl.write("Niska koju želim da sačuvam u fajlu." + "\n")

# zatvaranje fajla
fajl.close()
```

```python
# otvaranje fajla
with open("naziv_fajla.txt", "w", encoding="utf-8") as noviFajl:
    # kod koji nešto radi nešto sa sadržajem fajla
    noviFajl.write("Niska koju želim da sačuvam u fajlu." + "\n")
```

***
### ZADATAK 1:
* Učitajte fajl `nusic-svet.txt`.
* Ispišite na konzolu sve redove fajla.
* Ispišite na konzolu sve reči fajla.
* Sačuvajte reči fajla kao novi tekst fajl, tako da u svakoj liniji novog fajla bude po jedna reč originalnog teksta.
***
### ZADATAK 2:
* Učitajte fajl `corpus_sample.xml`.
* Ispišite na konzolu sve redove fajla.
* Ispišite na konzolu samo redove koji sadrže reči/interpunkciju, leme i morfosintaksička obeležja (redovi koje ne treba da ispišete su oni koji sadrže meta-obeležja za početak i kraj korpusa, paragrafa i rečenica).
* Ispišite na konzolu samo leme u fajlu.
* Napravite rečnik lema sa njihovom frekvencom i sačuvajte ih u novom fajlu.
* Napravite rečnik lema imenica sa njihovom frekvencom i sačuvajte ih u novom fajlu.