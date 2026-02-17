# Kontrolinis darbas
## Django: Vartotojo profilio sistema

## Tikslas

Šio kontrolinio metu turite:
1. Savarankiškai sukurti vartotojo profilio sistemą remiantis pateikta tema -> 
2. Išplėsti ją papildomomis funkcijomis.

Ši užduotis tikrina jūsų gebėjimą:
* Kurti modelius ir ryšius
* Dirbti su formomis
* Valdyti autentifikaciją
* Naudoti Django built-in funkcionalumą
* Atlikti validaciją
* Tvarkingai struktūruoti projektą

## Vertinimas

| Užduotis | Balai |
|---|---|
| 1 dalis – Profilio sistema | 0.15 taškai |
| 2 dalis – Papildomos funkcijos (abi) | 0.1 taškas |
| Iš viso | 0.25 taškai |

Jei 2 dalies užduotys įgyvendintos tik iš dalies – taškas gali būti mažinamas.

---

## 1 DALIS (0.15 taškai)
### Vartotojo profilio sistema

Sukurkite pilnai veikiančią vartotojo profilio sistemą. Galite remtis paskaitos medžiaga: 

### Reikalavimai

**1. Modelis**

Sukurti `Profile` modelį, kuris:
* Turi OneToOne ryšį su `User`
* Turi profilio nuotraukos lauką (`ImageField`)
* Turi numatytąją (default) nuotrauką

**2. Automatinis profilio sukūrimas**
* Sukūrus naują vartotoją, turi būti automatiškai sukuriamas jo profilis.
* Pakoregavus vartotoją – profilis turi būti išsaugomas.

**3. Profilio puslapis**

Sukurti `/profile/` puslapį, kuris rodo:
* Vartotojo vardą
* El. paštą
* Vardą
* Pavardę
* Profilio nuotrauką

Puslapis turi būti pasiekiamas tik prisijungusiam vartotojui.

**4. Profilio redagavimas**

Profilio puslapyje turi būti forma, kuri leidžia:
* Keisti el. paštą
* Keisti vardą
* Keisti pavardę
* Keisti profilio nuotrauką

Reikalavimai:
* Naudoti atskiras formas User ir Profile modeliui
* Tikrinti, ar el. paštas nėra jau užimtas
* Naudoti `messages` pranešimus
* Naudoti Crispy Forms

**5. Nuotraukos apdorojimas**

Įkėlus naują nuotrauką ji turi būti automatiškai sumažinama iki maksimaliai 300x300 px.

**6. Migracijos**

Atlikti ir pridėti migracijas.

---

## 2 DALIS (0.1 taškas)

Šią dalį turite įgyvendinti savarankiškai. Galite naudotis Django dokumentacija.

### UŽDUOTIS A – Slaptažodžio keitimas

Profilio puslapyje turi būti galimybė pakeisti slaptažodį.

Reikalavimai:
1. Naudoti Django built-in slaptažodžio keitimo formą.
2. Po sėkmingo slaptažodžio pakeitimo:
   * Vartotojas neturi būti išlogintas
   * Turi būti parodytas sėkmės pranešimas
3. Jei forma neteisinga – turi būti rodomos klaidos.
4. Funkcionalumas turi veikti tik prisijungusiam vartotojui.

### UŽDUOTIS B – Profilio "Bio" laukas

Išplėskite Profile modelį.

Reikalavimai:
1. Pridėti lauką `bio`.
2. Bio turi būti:
   * Neprivalomas
   * Maksimaliai 300 simbolių
3. Bio turi būti:
   * Redaguojamas profilio puslapyje
   * Atvaizduojamas profilio puslapyje
4. Jei viršijamas simbolių limitas – turi būti rodomas validacijos klaidos pranešimas.
5. Atlikti migracijas.


## Atsiskaitymas
* Pateikti GitHub repozitorijos nuorodą arba zip failą
* Patikrinkite ar projektas pasileidžia ar nėra klaidų prieš pateikiant
```