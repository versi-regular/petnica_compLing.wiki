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

Kliknite na Start dugme na task-baru i potražite **cmd**. Nakon što se otvori komandna linija Windows-a, ukucajte `python`.

Nakon što se Python učita, ukucajte sledeće:
```python
print("Hello world")
```
Čestitam! Napisali ste svoj prvi Python program! :)

[https://en.wikipedia.org/wiki/%22Hello,_World!%22_program](https://en.wikipedia.org/wiki/%22Hello,_World!%22_program)

Kako biste izašli iz Python-a, ukucajte sledeće:
```python
exit()
```

## Rad sa Windows komandnom linijom i učitavanje izvornog koda

Pošto će nam ponekad biti potrebno da pišemo neki kompleksniji kod, neće nam uvek biti zgodno da koristimo interaktivni Python interpreter kao u prethodnom primeru, već ćemo želeti da nekoliko linija koda učitamo odjednom. To je moguće tako što ćemo u nekom tekst editoru iskucati kod (_source code_), zatim ga sačuvati u odgovarajućem formatu i nakon toga ga učitati u Python.

Za ovo će nam biti potreban tekst editor. Možete koristiti Notepad koji imate na vašim računarima, ili neki od naprednijih editora, npr. Sublime (vidi [Instalacija Python-a i NLTK-a](https://github.com/versi-regular/petnica_compLing/wiki/Instalacija-Python-a-i-NLTK-a).

* Otvorite tekst editor po vašem izboru.

* U tekst editoru iskucajte sledeće:
```python
print("Mnooogo je dugo trajala instalacija sinoć.")
```

* Sačuvajte fajl na lokaciji po izboru. Kao ekstenziju fajla pri čuvanju stavite **.py**. Zapamtite lokaciju.

* Sada nam je potrebno da u _cmd_-u (Start > _cmd_) lociramo folder u kome ste sačuvali vaš fajl. Za ovo će vam biti korisne sledeće komande:

    * Komanda koja vam vraća informaciju u kom folderu se trenutno nalazite: `cd`
    * Komanda koja vam izlistava fajlove i pod-foldere foldera u kojem se nalazite: `dir`
    * Komanda kojom prelazite u pod-folder foldera u kojem se nalazite: `cd <podfolder>`
    * Komanda kojom prelazite u folder u kojem se nalazi folder u kojem se nalazite: `cd ..`

Npr. moj fajl se nalazi u C:\Users\nicky\Documents\petnica_compLing i do foldera u kome se on nalazi stižem na sledeći način:
```
cd
C:\Users\nicky

dir
07/23/2016  08:57 PM    <DIR>          .
07/23/2016  08:57 PM    <DIR>          ..
07/15/2016  03:58 PM    <DIR>          Desktop
07/23/2016  11:24 PM    <DIR>          Documents
07/23/2016  11:16 PM    <DIR>          Downloads

cd Documents
dir
07/23/2016  11:24 PM    <DIR>          .
07/23/2016  11:24 PM    <DIR>          ..
07/23/2016  11:24 PM    <DIR>          petnica_compLing

cd petnica_compLing
dir
07/23/2016  11:24 PM    <DIR>          .
07/23/2016  11:24 PM    <DIR>          ..
07/23/2016  11:24 PM                21 helloworld.py
```

Nakon što se nalazite u svojoj datoteci, možete svoj **.py** fajl učitati na sledeći način:
```
python <imefajla>
```

U mom slučaju je to:
```
python helloworld.py
```

## Komentari

Pored linija koda, u Python-u je moguće kucati komentare koji se neće izvršiti ili pojaviti nakon izvršavanja izvornog koda. Ako za primer uzmemo kod koji ste malo pre kucali i dodamo komentare, nakon pokretanja izvornog koda pomoću Python-a (kao što ste to uradili u primeru iznad), neće se videti nikakva razlika.

U tekst editoru, izmenite svoj **.py** fajl dodajući mu komentare, sačuvajte ga, a zatim ga pokrenite pomoću Python-a:
```python
# Ovo je primer jednolinijskog komentara u Python-u. 
print("Mnooogo je dugo trajala instalacija sinoć.")
"""
A ovo je primer
višelinijskog
komentara u Python-u.
"""
```
Komentari služe kako bismo, ako se u nekom kasnijem trenutku vratimo našem kodu, mogli lako da se podsetimo šta on tačno radi ili gde je potrebno da još doradimo kod, kao i da, ako više nas radi s istim kodom, lako i pregledno možemo da ustanovimo šta određeni delovi koda rade.