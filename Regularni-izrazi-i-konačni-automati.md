Jedan od zadataka računarske lingvistike jeste pronalaženje i formalizacija jezičkih obrazaca. Do sada smo susretali operator `in` i metode `.startswith()` i `.endswith()` pomoću kojih smo proveravali da li je jedna niska sadržana u nekoj drugoj, odnosno da li neka niska počinje ili se završava određenim nizom karaktera.

```python
if "loš" in "Miloš":
    print("Niz 'loš' se nalazi u niski 'Miloš'.")

print("loš" in "Miloš")

print("Miloš".startswith("Mi"))
print("Miloš".endswith("loš"))
```

Korak dalje u formalizaciji jezičkih obrazaca jesu konačni automati i njihova predstava putem regularnih izraza.

## Konačni automati