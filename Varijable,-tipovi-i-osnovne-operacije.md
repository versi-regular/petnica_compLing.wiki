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
a = 3.14
type(a)
b = "Ovo će biti niska"
type(b)
```

## Tipovi

### Bulovi

### Niske

### Liste i skupovi

### Rečnici