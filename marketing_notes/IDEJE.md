# Marketinška stranica „Kćeri zvijezda“: bilješke i ideje

Ovo je trajna bilješka za buduće sesije. Redoslijed rada: **prvo riješiti početnu stranicu**, tek onda ideju ispod.

## Stanje (19. 12.)
- Slike (img/): naslovnice I. i II. knjige, tri stanice (Vesper = pustinja, Janus = močvara, Aegis = led) i tri portreta posada. Poveznica slika → stanica je moja procjena iz teksta (Vesper bakreni pijesak, Janus močvara, Aegis smrznuti planet); potvrđeno od autora: portret Vespera = Anja i Frank, Janusa = Naja i Adrian; portret Aegisa = Jana i David.
- III. knjiga (Enemies Within) još nije izašla: na stranici je zaključana (crno-bijela, zamućena naslovnica s lokotom, bez opisa i bez odlomka). Kad izađe: maknuti `locked:true` u BOOKS, vratiti opis i dodati odlomak (Uljezi 84 „Blue Corridor“).
- Likovi na stranici: Laura je zasad izostavljena jer se njezin dolazak na Aegis događa tek u III. knjizi.
- Na stranici su zasad samo knjige I.–III. Knjige IV., V., Abandoned i Sander namjerno su uklonjene (zbog spoilera i da ne zbunjuju); dodati kasnije po nalogu autora.
- Prva verzija početne stranice: `daughters_of_the_stars.html` (EN/HR, tamna i svijetla tema). Naslovnice su generirana SVG grafika, ne prave naslovnice.
- Čeka se od autora: slike (~10; planeti i likovi), koje su 2 knjige već izašle, linkovi za kupnju, odobrenje opisa knjiga i likova.
- Statusi knjiga zasad su neutralni („Novel“, „Companion“). Kad se zna koje su dvije izašle, označiti ih „Out now“.
- U `LINKS` na vrhu skripte upisuju se linkovi za kupnju po knjizi (1–6); gumbi se pojave sami.

## Ideja za zasebnu stranicu: karta svemira + vremenski tok + likovi kao točkice
Autor kaže: ima kartu svemira, a vremenski tok već imamo (`vremenska_linija/`).

Zamisao:
1. **Karta svemira** kao podloga (autor je ima, treba je priložiti).
2. **Vremenski tok** (os vremena, t0 = III 86) kao klizač/traka ispod ili uz kartu.
3. **Likovi kao točkice** na planetima/stanicama. Pomicanjem kroz vrijeme točkice se pojavljuju i nestaju, a ako lik putuje prateći radnju, točkica se seli s planeta na planet (npr. Naya: Janus → Caleum → Aegis…).
4. Treba definirati **tko je na kojem planetu i kad se pali i gasi** (od kada do kada je lik na kojoj lokaciji).
5. **Opseg u početku:** samo I. knjiga, pa II. knjiga, ne dalje (da se ne ide previše naprijed). Ostale knjige dodajemo poslije, jednu po jednu.

Što će trebati kad se do toga dođe:
- Slika karte svemira + koordinate stanica i planeta (Janus, Vesper, Aegis, Caleum, Veridija, Vaelis, Saret, Neraxos…).
- Tablica prisutnosti: lik, lokacija, od (t), do (t), izvor (knjiga i poglavlje). Može se izvesti iz `timeline_raw.csv` (stupci `likovi`, `t_mjeseci`, poglavlja) uz ručnu provjeru.
- Pazi na spoilere: stranica je marketinška, pa možda skriti kasnija zbivanja ili prikazati samo do odabrane knjige.

- Gumbi „Available on Amazon“ (hero, polica za I. i II., završni dio, podnožje) trenutno otvaraju Amazonovo pretraživanje po naslovu. Pravi linkovi upisuju se u `LINKS` na vrhu skripte ({1:'https://…',2:'https://…'}); `AMZ(id)` ih tada koristi umjesto pretrage.

## Karta sustava (stranica)
- Autorova velika karta (slika 14.webp u sesiji: Veridia, Vesper, Janus, Caleum, Merod, Orbus, Saret, Wellos, Aegis/Krios, Vaelis, Kalem, Neraxus, Aetherna/Raxen, Ger/Archeron, Zimyet, Tessok/Imrel/Ovaru…) sadrži spoilere. Na javnoj stranici je izrezak samo s četiri svijeta: Veridia, Vesper, Janus i Aegis (orbitalna stanica iznad planeta Krios), s pravim relativnim položajima s autorove karte, ali u mom crtežu.
- Putovanja iz I. knjige: Vesper je 2 h od Veridije; jurišna flota od Vespera do Janusa 6–8 h. Udaljenosti nisu u mjerilu.
- Zvijezde na autorovoj karti (ružičasti prstenovi): jedna uz Janus (sustav s Caleumom i Merodom), dvije uz Vesper (dva sunca), jedna uz Veridiu, jedna uz Aegis/Krios.
- Za buduću interaktivnu kartu s točkicama likova kroz vrijeme treba dodati ostale svjetove tek kad se otvore odgovarajuće knjige.


## Odluke autora (prosinac)
- Krios ostaje na karti (Aegis je orbitalna stanica iznad Kriosa).
- Rat se ne spominje na stranici („nije sve rat u knjigama“); naglasak je na stanicama i ljudima.
- Izašle su I. i II. knjiga (Amazon: I. 16.11.2026., II. 7.12.2026.; Kindle $3.74, meki uvez $11.99 / $10.99).
- Amazon gumbi traže „Tankred Kralj Daughters of the Stars“ (naslov serije, jer se po podnaslovu ne nalazi); izravni linkovi idu u `LINKS` kad ih bude.
- Izravni Amazon linkovi su u `LINKS`: I. = https://www.amazon.com/dp/B0HRW4Z4LH (Kindle ASIN), II. = https://www.amazon.com/dp/953474283X (ISBN-10 mekog uveza). Hero i završni gumb vode na I. knjigu.

## Karta s točkicama (I. knjiga) — napravljena
- Sekcija `#follow` na stranici: klon karte sustava + klizač (14 mjeseci, od dolaska Anye na Vesper do ~mjeseca 14), gumb Play, tablica prisutnosti (trake po liku) i opis zadnjeg događaja.
- Podaci su u JS-u (`F_CH`, `F_EV`): Anya, Frank, Katarina (Vesper); Naya, Adrian (Janus); Jana, David (Aegis). Točkica se pali/gasi i ima prsten pri promjeni.
- Namjerno stane na t ≈ −8,6 (mjesec 14): nakon toga su glavni preokreti I. knjige (poglavlja 34–53), pa karta ne otkriva kraj.
- Vremena iz `timeline_raw.csv`. Iznimka: dolazak Katarine stavljen na t = −9,4 jer tekst (poglavlje 18) kaže „u drugom mjesecu nakon što je otišao [Frank]“; u CSV-u je −9,8 (to je najvjerojatnije malo prerano, vrijedi provjeriti u vremenskoj liniji).
- Frank odlazi s Vespera prvim šatlom (poglavlje 15, ~−10,4); što je poslije s njim nije prikazano (spoiler).
- II. knjiga još nije na karti: treba odluku koja mjesta (Caleum, orbitalna postaja, neprijateljski teritorij) smiju biti na karti i koliki dio II. se smije prikazati.

## Karta s točkicama — II. knjiga (karusel)
- Sekcija `#follow` je sada karusel: po jedan slajd po knjizi (strelice, tipke ← →, pilule, swipe na mobitelu). Konfiguracija je u `F_BOOKS` (likovi, boravci po stanicama, događaji).
- II. knjiga: prozor t = −8 … −5 (prva 3 mjeseca, poglavlja 54–63). Caleum je dodan na kartu u sustavu Janusa (samo na II. slajdu). Naya i Frank su „izvan karte“ cijelo vrijeme (zarobljeni; ne prikazuje se gdje).
- Namjerno izostavljeno u II.: Laura (služba, spoiler), Dina/Tom, Jana-odlazak (~−4,95), operacije Bridge/Jump i sve nakon −5. Ako treba dalje, treba provjeriti gdje je Jana nakon −4,95 i gdje su Naya i Frank.
- Naslov police: „One long story. More books on the way.“ Hero: „2 books out“.

## Sekcija „The setting“ (siječanj)
- Karta je maknuta iz sekcije sa stanicama (ostala samo u „Follow the characters“, kao `<template id="mapTpl">` iz kojeg se kloniraju karte). Umjesto nje pet kartica sa slikama: Vesper, Janus, Aegis, Veridia („Home world“), Caleum („New base · Book II“). Slike: `img/place_veridia.webp`, `img/place_caleum.webp`.
- Tekst Veridie („two hours by ship from Vesper … a long way from the front line“) je moj; provjeriti.

## Grana `knjiga-3` (III. knjiga „Enemies Within“ / „Uljezi“) — priprema za izlazak
- III. je otključana: naslovnica u boji, „Out now“, opis, odlomak (poglavlje 86), treća naslovnica u hero dijelu, brojka „3 books out“, kartice likova Sander i Laura (Laura ima fotografiju `img/cast_laura.webp`).
- Karusel „Follow the characters“ ima treći slajd (t −0,3 … +1,4; prva 2 mjeseca: Anya i Sander s Caleuma na Aegis, rođenje Nayina djeteta). Izostavljeno namjerno: Laurina uloga, sve nakon prvog mjeseca.
- **Prije objave:** upisati izravni Amazon link za III. u `LINKS[3]` (zasad Amazon pretraga), pa spojiti granu u `main`.
- Neiskorištene slike u `img/`: `extra_ships.webp` (letjelice u pustinji), `extra_ryusei.webp` (bitka u svemiru, brod „RYUSEI“) — čekaju odluku gdje idu.
- Popravljen bug (i na `main`): pri učitavanju se stranica sama skrolala do police knjiga (scrollIntoView u renderThumbs).
