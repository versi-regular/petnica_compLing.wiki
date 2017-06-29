## Zašto Python?

Python je jednostavan ali moćan alat sa nizom funkcija koje su pogodne za rad sa jezičkim podacima.

Osnovne karakteristike:

* jednostavna sintaksa
* veoma fleksibilan (malo toga je zabranjeno, dosta toga je pitanje konvencije)
* lako rukovanje fajlovima
* podrška za unicode
* podrška za regularne izraze
* Natural Language Toolkit (NLTK)

## Hello world!

Kliknite na *Start* dugme na task-baru i pokrenite *Anaconda Navigator*. Nakon što se platforma učita, pronađite karticu *spyder* i kliknite na dugme *Launch*.

U prozoru sa leve strane ukucajte sledeće:
```python
print("Hello world")
```

Kako biste ga pokrenuli, selektujte liniju koda koju ste upravo napisali i istovremeno pritisnite **Ctrl** i **Enter** na tastaturi.

U desnom donjem prozoru, ukoliko vam je selektovan jezičak *IPython console*, videćete liniju koda koju ste upravo izvršili, a ispod nje i rezultat vašeg koda.

```python
In [1]: print("Hello world")
Hello world
```
Čestitam! Napisali ste svoj prvi Python program! :)

[https://en.wikipedia.org/wiki/%22Hello,_World!%22_program](https://en.wikipedia.org/wiki/%22Hello,_World!%22_program)

Ukoliko ste napisali duži kod i želite odjednom da izvršite sve njegove linije, možete kliknuti na taster **F5** na tastaturi ili kliknete na dugme **Run File** označeno simbolom *Play* na gornjem meniju sa alatkama.

## Čuvanje i ponovno otvaranje sačuvanog koda

Nakon što ste završili sa pisanjem koda, možete ga sačuvati odabirom opcije *File > Save As* na gornjem meniju sa leve strane.

Python programski kod čuva se pod ekstenzijom **.py**. Ime vašeg programa (sve što se nalazi pre tačke koja označava ekstenziju) možete odabrati sami. Najbolje je da naziv fajla bude indikativan i služi kao podsetnik vama i drugima šta je uopšte taj program i/ili koju funkciju on vrši.

Prethodno sačuvani kod možete otvoriti odabirom opcije *File > Open*.

## Komentari

Pored linija koda, u Python-u je moguće kucati komentare koji se neće izvršiti ili pojaviti nakon izvršavanja izvornog koda. Ako za primer uzmemo kod koji ste malo pre kucali i dodamo komentare, nakon izvršavanja izvornog koda (kao što ste to uradili u primeru iznad), neće se videti nikakva razlika.

U tekst editoru, izmenite svoj **.py** fajl dodajući mu komentare, sačuvajte ga, a zatim ga pokrenite pomoću Python-a:
```python
# Ovo je primer jednolinijskog komentara u Python-u. 
print("Hello world")
"""
A ovo je primer
višelinijskog
komentara u Python-u.
"""
```
Komentari služe kako bismo, ako se u nekom kasnijem trenutku vratimo našem kodu, mogli lako da se podsetimo šta on tačno radi ili gde je potrebno da još doradimo kod, kao i da, ako više nas radi s istim kodom, lako i pregledno možemo da ustanovimo šta određeni delovi koda rade.