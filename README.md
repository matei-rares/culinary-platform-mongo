### Decriere
In era digitala, accesul rapid la informatie este esential. O cerinta frecventa a utilizatorilor este gasirea de retete culinare. Astfel, proiectul urmareste crearea unei baze de date dinamice care sa sustina o aplicatie de retete, oferind acces la o varietate mare de retete si detalii despre acestea. Utilizatorii pot cauta dupa ingrediente, timp de preparare sau preferinte alimentare.
Baza de date este gandita pentru flexibilitate si extindere, permitand adaugarea sau actualizarea retetelor. Vor fi implementate functii de cautare, filtrare, evaluare si comentarii, pentru a crea o comunitate activa si a imbunatati continutul.
Scopul proiectului este de a oferi un instrument digital eficient si prietenos, care sa faca gatitul mai accesibil si placut, incurajand explorarea si descoperirea de noi retete.

### Cerinte:
a) Crearea Obiectelor:
Colectiile sa aiba valori pentru _id autodefinite (ObjectId) si/sau definite de utilizator
- atributele sa aiba tipuri scalare de tip String, Integer, Double, Boolean, Date/Timestamp si cel
putin unul din tipurile: Binary data sau Regular expression
- atribute de tip vector de valori scalare
- atribute de tip subdocument
- atribute de tip vector de subdocumente
- orice combinatie care e optima pentru problema de implementat
b) Operatii CRUD:
- inserarea datelor multiple in toate colectiile folosite
- modificarea si stergerea documentelor individuale
- actualizarea anumitor elemente din vectorii de subdocumente din colectiile folosite
c) Cautari simple:
- cautarea documentelor/subdocumentelor/elementelor din vector folosind find() cu diverse
optiuni pentru cautari in vectori/subdocumente, proiectia atributelor, valori null, atribute
inexistente, sortari
- cautare paginata pentru unele operatii de cautare (ca parametri se paseaza numarul de
documente pe pagina si numarul paginii)
d) Cautari complexe:
- folosirea cursorilor pentru find() pentru procesari suplimentare
- folosirea frameworkului aggregate (operatori de tip group, push/addFields, project, unwind, sort,
limit) si conceptul de pipeline pentru inlantuirea operatorilor
- folosirea operatorului $lookup pentru interogarea datelor din mai multe colectii

Creati scripturi pentru fiecare dintre operatiile implementate (acestea sa fie grupate in fisiere pe
directoare pe categoriile de cerinte de la punctul 2 – b, c, d)


### Solutie:
### 1. Structura
Structura bazei de date este modulara si interconectata, formata din trei colectii principale: ingrediente, retete si utilizatori. Fiecare colectie are un rol clar si se completeaza reciproc.
Colectia ingrediente contine informatii despre componentele retetelor, valorile nutritive si alergenii.
Colectia retete include listele de ingrediente, pasii de preparare si recenziile utilizatorilor.
Colectia utilizatori gestioneaza datele de autentificare si profilurile acestora.
Aceasta structura asigura colaborarea eficienta intre colectii si ofera o experienta personalizata si usor de folosit.

### 2.1 Ingrediente

Colectia ingrediente organizeaza informatiile despre toate ingredientele folosite in retete. Fiecare document contine detalii precum daca ingredientul este alergen si ce proprietati nutritive are (vitamine si minerale). Structura permite acces rapid la informatii utile pentru cei cu alergii sau care urmaresc o dieta echilibrata.
Datele includ un atribut boolean pentru alergen si un obiect JSON cu doua campuri obligatorii: vitamine si minerale, ambele fiind liste de stringuri. Aceasta organizare permite acces clar si precis la datele nutritionale.

### 2.2 Utilizatori

Colectia utilizatori gestioneaza informatiile despre conturile din aplicatie. Fiecare document contine numele de utilizator, adresa de email (ambele stringuri) si parola stocata ca binData pentru securitate. Numele de utilizator este folosit in colectia retete pentru a identifica autorul unei recenzii.

### 2.3 Retete

Colectia retete este centrala in aplicatie si contine toate informatiile despre retetele disponibile. Fiecare document include:

* numele retetei (string)
* timpul de preparare (int sau string)
* ratingul mediu (double, int sau null)
* lista de ingrediente (array de obiecte JSON)
  Fiecare ingredient are nume (string), cantitate (int) si unitate de masura (string).
  Pasii de preparare sunt stocati ca string, iar recenziile utilizatorilor sunt salvate intr-un array de obiecte JSON care contin utilizatorul, comentariul, ratingul si data postarii.
  Aceasta structura clara permite cautarea, urmarirea si evaluarea retetelor intr-un mod simplu si eficient.


### 3. Operatii
### 3.1 Creare colectii

Documentul creare-colectii.js defineste structura bazei de date si contine apelurile de creare a colectiilor folosind $jsonSchema, unde sunt specificate tipurile de date si campurile obligatorii. In acelasi fisier exista si functii pentru stergerea documentelor, utile pentru resetarea bazei in timpul testarii.

### 3.2 Inserari

In directorul b se afla trei fisiere cu scripturi care adauga documente in colectii folosind comanda insertMany, respectand structura definita anterior pentru fiecare colectie.

### 3.3 Modificari

Tot in directorul b se gasesc scripturi pentru actualizari si stergeri. Acestea pot schimba emailul sau numele unui utilizator, adauga un camp de calorii ori o recenzie la o reteta, actualiza cantitati sau ratinguri.
Stergerile sunt realizate cu deleteOne, identificand documentele dupa ID (ingrediente), email (utilizatori) sau nume (retete).

### 3.4 Cautari simple

Cautarile simple folosesc comanda find() pentru a extrage informatii de baza, cum ar fi verificarea unui ingredient alergen sau gasirea retetelor cu rating peste o valoare data.
Sunt incluse si cautari paginate, unde se pot specifica cursorul, dimensiunea paginii si numarul paginii.

### 3.5 Cautari complexe

Cautarile complexe folosesc cursori imbricati si functia aggregate pentru afisarea proprietatilor ingredientelor din retete sau pentru a calcula informatii detaliate.
Prin aceste operatii se pot obtine:
- clasamentul ingredientelor dupa ratingul mediu al retetelor
- afisarea proprietatilor unei retete date
- clasamentul utilizatorilor in functie de numarul de comentarii.
