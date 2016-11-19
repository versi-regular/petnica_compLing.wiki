## Windows

* Kliknite na link za skidanje Miniconda instalera: https://repo.continuum.io/miniconda/Miniconda3-latest-Windows-x86.exe (32-bitna verzija).

* Kliknite na Start dugme na task-baru, a zatim u u polje _Search programs and files_ unesite **cmd**. Nakon toga, kliknite na _cmd_ za sledeći korak.

* U prozoru koji vam se otvorio ukucajte `conda install numpy`.

* Kada vam se pojavi pitanje kao na slici ispod, ukucajte **y**, zatim udarite Enter.
![conda install numpy](https://github.com/versi-regular/petnica_compLing/blob/master/img/conda_install.PNG)

* I dalje u _cmd_-u, ukucajte sledeće za instaliranje NLTK paketa: `conda install nltk`.

* Kako biste proverili da li ste sve instalirali, i dalje u _cmd_-u, ukucajte `python` i udarite Enter. Nakon što se Python učita, ukucajte `import numpy`, udarite Enter, zatim ukucajte `import nltk` i udarite Enter.

* Ukoliko vam ne izađe ni jedna greška nakon ovih komandi, sve je u redu. Kako biste izašli iz Python-a, ukucajte `exit()` i udarite Enter.

* Za instalaciju NLTK data fajlova, otvorite _cmd_, zatim ukucajte `python` i udarite Enter. Nakon što se Python učita, ukucajte sledeće `import nltk`, udarite Enter, zatim ukucajte `nltk.download()` i udarite Enter.

* U prozoru koji se pojavi odaberite opciju _All packages_ i kliknite na _Download_.
![nltk.download()](https://github.com/versi-regular/petnica_compLing/blob/master/img/nltk_download.PNG)

* Za lakši rad biće vam koristan tekst editor koji podržava sintaksu Python-a (_syntax highlighting_). U suštini, dovoljan vam je i Notepad koji već imate na vašim računarima, međutim, biće vam lakše i preglednije ako koristite napredniji tekst editor. Moj omiljeni je Sublime, koji možete skinuti na: [https://www.sublimetext.com/3](https://download.sublimetext.com/Sublime%20Text%20Build%203126%20Setup.exe).

### Unicode podrška za Windows komandnu liniju:

* Promenite font na _cmd_-u u Lucida Console tako što ćete desnim klikom kliknuti na naslovnu traku (_title bar_) _cmd_-a i odabrati opciju _Properties_. Pod jezičkom _Font_ u polju _Font_ odaberite Lucida Console. Kliknite na _OK_.

* Za rad sa latiničnim podacima, na komandnoj liniji ukucajte: `chcp 1250` (ovo je potrebno uraditi svaki put prilikom pokretanja _cmd_-a) i udarite Enter.