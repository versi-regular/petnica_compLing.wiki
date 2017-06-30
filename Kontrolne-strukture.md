Ponekad nam je potrebno da izvršimo neke korake u našem kodu:
* pod određenim uslovima: `if`, `elif` i `else`
* iterativno: `while`, `for`

### If, elif i else

![if](https://github.com/versi-regular/petnica_compLing/blob/master/img/if.png)

[Thater, S. & Friedrich, A. (2014) *Introduction to Python Programming - Control Structures* [Prezentacija sa predavanja]]

```
#!python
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

```
#!python
x = 5
y = 0

if x < 5:
    x = x + 2 # x +=2
else:
    y = y + 1 # y +=1

print(x, y)    
```

Kostur *if* - *elif* - *else* strukture:
```
#!python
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
```
#!python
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

### While

![while](https://github.com/versi-regular/petnica_compLing/blob/master/img/while.png)

[Thater, S. & Friedrich, A. (2014) *Introduction to Python Programming - Control Structures* [Prezentacija sa predavanja]]

```
#!python
x = 2
y = 3

while x < 5:
    y = y * 2 # y *= 2
    x = x + 1 # x += 1

print(x, y)
```

### For

```
#!python
for i in range(0,10):
    print(i)
```
```
#!python
mlSaradnici = ["Milena", "Milan", "Jovana", "Tijana"]
for saradnik in mlSaradnici:
    print(saradnik)
```

Iteracije i uslovi se mogu takođe i kombinovati. Na primer, ako želimo izbrojimo koliko ima brojeva od 0 do 100 koji su manji od 20 i deljivi su sa 2, možemo napisati sledeće:
```
#!python
brojevi = 0
for x in range(0,101):
    if x < 20 and x % 2 == 0:
        brojevi = brojevi + 1 # brojevi += 1
print(brojevi)
```