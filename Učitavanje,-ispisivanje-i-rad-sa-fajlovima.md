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