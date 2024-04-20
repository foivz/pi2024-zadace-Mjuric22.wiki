# 1. Uvod

## 1.1. Svrha
Ovaj dokument ima svrhu definiranja zahtjeva i specifikaciju IS za praćenje naruđbi u studentskom restoranu. Dokument bi trebao detaljno opisati sve osnovne stvari kao što su: funkcionalnosti sustava, uvjete korištenja, sigurnosne zahtjeve, interakciju s korisnicima i ostalim dijelovima poslovne infrastrukture. Ovo su osnovne stvari koje će osigurati da svi sudionici imaju jasno razumijevanje i očekivanja od IS-a . Ovaj dokument je namijenjen svim timovima koji će razvijati softversko rješenje. Tu spadaju: projektanti, programeri, testeri, itd. Isto tako ovaj dokument je namijenjen upravi SCVZ-a koji će nadgledati ovaj projekt. 


## 1.2. Opseg
Problemska domena kojom se rješenje bavi je sustav za praćenje narudžbi u studentskom restoranu. Softversko rješenje će se upotrebljavati u smislu poboljšanja usluga i prehrane za studente u restoranu. Ime softverskog rjšenja koje će se koristiti kroz dokument jest "SZUUP". SZUUP je  potpuno novo rješenje. SZUUP će omogućiti da studenti sami stvore narudžbe, ocjenjuju te narudžbe, pregledavati će je li studenti imaju pravo pristupa, te će im omogućiti praćenje narudžbi. SZUUP će raditi samo kao podrška te ne će imati nikakvog utjeacaja u samoj pripremi hrane, posluživanju i ocjenjivanju. SZUUP će dovesti do sljedećih unaprjeđenja: poboljšano i lakše upravljanje narudžbama, povećanje zadovoljstva korisnika, uvođenje recenzija i nagrađivanja, optimizaciju procesa u restoranu te će omogućiti podatke o preferencijama korisnika.


## 1.3. Definicije, akronimi i skraćenice
- SZUUP (Softver za unaprijeđenje usluga i prehrane): Naziv softverskog rješenja.
- Ocjena/Recenzija: Proces ocjenjivanja obroka od strane korisnika sustava.
- Narudžba: Zahtjev korisnika za određenim obrokom/menion u restoranu.
- Poklon bodovi/Kuponi: Bodovi/kuponi koje korisnici dobivaju nakon recenzije i koji se mogu koristiti za plaćanje narudžbi.
- ISSP (Informacijski sustav studentskih prava): Sustav koji provjerava valjanost studentskih prava.
- Sustav za izvještavanje: Modul sustava koji omogućuje generiranje različitih izvještaja i analiza.
- Zlouporaba sustava: Neovlašteno korištenje ili manipulacija funkcionalnostima sustava u svrhu vlastite koristi ili štete drugima.


## 1.4. Reference
Popis svih bitnih dokumenata, web stranica, standarda i drugih specifikacija koji se spominju u SRS dokumentu:
- Informacijski sustav studentskih prava (ISSP). Službena web stranica: [www.issp.hr](https://issp.srce.hr)
- IEEE Standard for Software Requirements Specifications (IEEE Std 830-1998). IEEE standardni dokument: [IEEE Std 830-1998, (https://ieeexplore.ieee.org/document/720574)
- SZUUP - Specifikacija projekta. Interni dokument projekta "SZUUP"
- Dokumentacija studentskog restorana. Interna dokumentacija studentskog restorana, izdana od strane SCVZ-a


## 1.5. Struktura dokumenta
Ostatak dokumenta organiziran je u skladu s tipičnom strukturom SRS dokumenta. SLijedi kratak opis kako je dokument organiziran i što sadrži:
- Uvod: U ovom dijelu nalazi se uvodni opis dokumenta, njegova svrha, opseg te definicije osnovnih pojmova.
- Opis projekta: Ovaj dio sadrži detaljniji opis projekta. Sadrži sljedeće: njegovu svrhu, kontekst, ciljeve, glavne dionike i korisnike sustava.
- Zahtjevi: Ovdje su navedeni funkcionalni i nefunkcionalni zahtjevi koji se odnose na softversko rješenje. 
- Doradit jos kako budem isao 


# 2. Općeniti opis


## 2.1. Perspektiva proizvoda
SZUUP je softversko rješenje koje će biti dio većeg sustava. Biti će implementiran u veći sustav SCVZ. SZUUP unutar cijelog SCVZ sustava će biti usmjeren na upravljanje narudžbama i recenzijama u studentskom restoranu. Iako je sustav samostalan (u dijelu studentskog restorana) on će imati sučelje s drugim sustavima te će koristiti vanjske sustave i softver. Odnos zahtjeva cjelokupnog sustava i našeg softverskog rješenja su spojeni. Odnosno npr. SZUUP će biti spojen s ISSP sustavnom kako bi mogao provjeravati valjanost podataka s kojima se studenti prijavljuju u sustav, naše softversko rješenje će isto tako biti spojeno sa SCVZ. Neki od vanjskih sustava ili softvera koje će SZUUP koristiti su neke baze podataka koje bi služile za spremanje narudžbi, baze podataka gdje bi bili pohraneni svi meni i ostali proizvodi. Koristiti će i web servise ili API-je za dodjeljivanje kupona studentima koji su odradili ocjenjivanje. Također koristit će se neki web servisi ili API-ji koji će služiti za plaćanje narudžbi. Te naposljetku neki OS koji služi za samo pokretanje SZUUP-a. U slučaju da se koristi neka vrsta hardvera ili komunikacijskih tehnologija, onda bi mogli koristiti TCP/IP protokole kako bi  komunicirali sa poslužiteljom. Isto tako moguće da bi se koristilo i NFC za karitčno ili mobilno plaćanje.


## 2.2. Funkcije proizvoda
Glavne funkcije koje bi naše softversko rješenje tbalo imati su:
- Upravljanje narudžbama: Trebalo bi se omogućiti korisnicima da mogu kreirati, obrisati i pregledati narudžbe koje su krirali. Sve narudžbe koje su kreirane u sustavu i predane u proizvodnju bi se trebale pratiti kako bi studenti i zaposlenici znali koje je stanje pojedine narudžbe.
- Recenziranje/bodovanje: Treba se dopustiti studentima koji su naručili neku narudžbu da je mogu i ocjeniti na temelju okusa i količine (studenti mogu samo ocjeniti narudžbu koju su naručili). Te potrebno je omogučiti postavljanje komentara.
- Provjera korisnika: Potrebno je postaviti provjeru podataka za svaku prijavu u sustav. Provjera će se obavljati uz pomoć X-ice ili JMBAG-a te dodjeljene lozinke.
- Dijeljenje kupona: Za svako recenziranje/bodovanje narudžbe potrebno je tom studentu dodjeliti kupone za buduće narudžbe u menzi.
- Povratna informacija: Pružanje zaposlenicima povratne informacije na sva jela, kako bi se meni koji imaju ocjenu manju od tražene maknli.
- Tjedni plan: Kalendar na kojem piše koji su meni dostupni za pojedini dan.


## 2.3. Karakteristike korisnika
Neke grupe korisnika koji će koristiti softversko rješenje su: studenti, zaposlenici, neki administratori.
- Studenti: Neke opće karakteristike su korištenje usluga koje nudi menza, idu na fakultet. Razlike između studenata su: različite razine računalne pismenosti, iskustva u raznim područjima života, obrazovanje. Predviđena učestalost korištenja softverskog rješenja jest varirajuća. Neki student može koristiti jednom svakodnevno dok neki mogu koristiti i više puta u danu. Razina dozvola jest najniža. Omogućeno im je samo korištenje rješenja za stvaranje i upravljanje vlastitim narudžbama te ostavljanje recenzija. Neke funkcije koje će koristiti su: upravljanje narudžbama, recenziranje/bodovanje, povratna informacija.
- Zaposlenici: Opće karakteristike su rad u studentskom restoranu. Mogu se razlikovati prema radnom iskustvu, stažu i tehničkoj pismenosti. Neki zaposlenici su potpuno nepismeni s tehnologijom, dok drugi imaju neke računalne vještine. Predviđena učestalost korištenja softverskog rješenja jest da će zaposlenici koristiti sustav tijekom radnog vremena, svakodnevno. Razina dozvola jest srednja. Zaposlenici će imati pristup upravljanju narudžbama, praćenje statusa narudžbi, te evidenciju uobičajenih narudžbi. Neke funkcije koje će koristiti su: tjedni plan, upravljanje narudžbama.
- Administratori: Opće karakteristike jesu da su oni osobe odgovorne za održavanje i administraciju softverskog rješenja. Razlike su različite napredne tehničke vještine i iskustvo. Predviđena učestalost korištenja je da administratori će koristiti sustav prema potrebi. Razina dozvola je najveća. Administratori će imati pristup svim funkcijama sustava, uključujući administraciju korisnika, postavki sustava i sigurnosti.


## 2.4. Ograničenja
Neki aspekti koji mogu djelovati ograničavajuće na razvoj softverskog rješenja su:
- Zakonske i korporativne propise i regulative. GDPR odredbe. TO je neka potreba za poštivanjem zahtjeva vezanih uz zaštitu osobnih podataka korisnika u ovom slučaju studenata. Neki zakoni o plaćanju. Kako ne bi došlo do curenja podataka o bankovnim podatcima studenata. Te još kao dodatak neke implementacije sigurnosnih politika ili zakona kako bi se osigurala zaštita podataka korisnika i osjetljivih informacija.
- Hardverska ograničenja. Povezivost odnosno osiguravanje da će softversko rješenje funkcionirati te njegove performanse ostati iste čak i u uvjetima s ograničenom ili nestabilnom internet vezom te ostalim neočekivanim uvjetima. 
- Prilagodba drugim sustavima. Odnosno interakcija s postojećim sustavima. Potrebno je integrirati softversko rješenje s postojećim IS i bazama podataka kako bi se osigurala kompatibilnost te mogućnosti komunikacije. Te ako je neki sustav zastarjeo potrebna je promjena.


## 2.5. Pretpostavke i ovisnosti
Nekoliko pretpostavki i otvorenih pitanja koji mogu utjecati na zahtjeve navedene u dokumentu:
- Postoji mogućnost da se zakonski propisi vezani za zaštitu osobnih podataka promijene ili ažuriraju. Te otovreno pitanje bi bilo: kako će promjene u zakonskoj regulativi utjecati na zahtjeve vezane uz sigurnost i zaštitu podataka u softverskom rješenju?
- Moguće je da će korisničke potrebe i preferencije evoluirati tijekom vremena. Otvoreno pitanje je: kako će potencijalne promjene u korisničkim potrebama i očekivanjima utjecati na zahtjeve vezane uz funkcionalnosti softverskog rješenja?
- Promjene u financijskim okolnostima  ili budžetu mogu utjecati na raspoloživi proračun za razvoj softvera. Otvoreno pitanje je: kako bi promjene u budžetu utjecale na prioritetizaciju zahtjeva i opseg projekta?

## 2.6. Ostalo
Jedan dodatni aspekt koji pada na pamet bi bio:
- Korisnička podrška. Trebalo bi razmotriti kako da se pruži potrebne korisničke podrške i rješavanje problema korisnika, ako ih ima. Isto tako ako je potrebno kontaktiranje podrške. Tiskanje ili neki online priručnici za korištenje softverskog rješenja, često postavljana pitanja i sl.

# 3. Funkcionalni zahtjevi
Identifikator | FZ-1
-|-
Zahtjev | Sustav će omogućiti studentima kreiranje narudžbi iz dostupnog jelovnika za dan.
Obrazloženje | Kreiranje narudžbi omogućuje studentima da naruče hranu koju žele  iz današnjeg jelovnika.
Način provjere | Provjeriti jesu li studenti uspješno kreirali narudžbe te je li njihova narudžba uspješno spremljena u sustavu.
Prioritet [1-5] | 1
Izvor | Specifikacija projekta

Identifikator | FZ-2
-|-
Zahtjev | Sustav će omogućiti prijavu u sustav studenata putem korisničkog sučelja.
Obrazloženje | Prijava omogućuje studentima pristup funkcionalnostima sustava.
Način provjere | Provjeriti ako student unese svoje korisničke podatke je li uspješno prijavljen u sustav. Ukoliko nije uspješno prijavljen vraća se na početnu stranicu i ponavlja unos.
Prioritet [1-5] | 1
Izvor | Specifikacija projekta


Skica za prijavu u sustav: https://github.com/foivz/pi2024-zadace-Mjuric22/blob/master/Documentation/66309495-7a61-4e27-b9ec-0ca203954198.jpg

Identifikator | FZ-3
-|-
Zahtjev | Sustav će omogućiti prikaz svih narudžbi u realnom vremenu.
Obrazloženje | Prikaz svih narudžbi omogućuje zaposlenicima restorana praćenje trenutnih narudžbi.
Način provjere | Provjeriti je li korisnicima omogućen prikaz svih narudžbi u realnom vremenu te je li prikaz ažuriran automatski.povezana s identifikacijskim brojem korisnika.
Prioritet [1-5] | 1
Izvor | Specifikacija projekta

Identifikator | FZ-4
-|-
Zahtjev | Sustav će omogućiti studentima pregledavanje jelovnika s dostupnim meniima za dan.
Obrazloženje | Pregled jelovnika omogućuje studentima pregled ponude hrane za dan.
Način provjere | Provjeriti je li studentima omogućen pregled jelovnika putem korisničkog sučelja i je li prikazan današnji jelovnik.
Prioritet [1-5] | 2
Izvor | Specifikacija projekta


Skica zaslona prikaza jelovnika: https://github.com/foivz/pi2024-zadace-Mjuric22/blob/master/Documentation/a7f9f3a1-291d-4881-8e03-e7ec206bba0f.jpg
Identifikator | FZ-5
-|-
Zahtjev | Sustav će omogućiti studentima ocjenjivanje obroka nakon što su ga naručili i pojeli.
Obrazloženje | Ocjenjivanje obroka pruža povratne informacije restoranu o kvaliteti hrane.
Način provjere | Provjeriti je li studentima omogućeno ocjenjivanje obroka te je li njihova ocjena zabilježena u sustavu.
Prioritet [1-5] | 2
Izvor | Specifikacija projekta


Skica zaslona ocjenjivanja jela: https://github.com/foivz/pi2024-zadace-Mjuric22/blob/master/Documentation/66309495-7a61-4e27-b9ec-0ca203954198.jpg

Identifikator | FZ-6
-|-
Zahtjev | Sustav će omogućiti dodjeljivanje poklon bodova studentima nakon ocjenjivanja obroka.
Obrazloženje | Poklon bodovi se dodjeljuju studentima koji sudjeluju u ocjenjivanju kao neki oblik motivacije na ocjenjivanje.
Način provjere | Provjeriti je li sustav automatski dodijelio poklon bodove korisnicima nakon ocjenjivanja obroka.
Prioritet [1-5] | 2
Izvor | Specifikacija projekta

Identifikator | FZ-7
-|-
Zahtjev | Sustav će omogućiti unos novih jela u jelovnik.
Obrazloženje | Unos novih jela omogućuje restoranu ažuriranje jelovnika i prilagodbu ponude prema potrebama korisnika.
Način provjere | Provjeriti je li zaposlenicima restorana omogućen unos novih jela u sustav te je li unos uspješno spremljen.
Prioritet [1-5] | 2
Izvor | Specifikacija projekta


Skica zaslona za unos novih jela: https://github.com/foivz/pi2024-zadace-Mjuric22/blob/master/Documentation/48dfb73c-eb18-4cf3-a8ca-03e75a86acab.jpg

Identifikator | FZ-8
-|-
Zahtjev | Sustav će omogućiti prikaz statističkih podataka o ocjenama obroka po danima/tjednima/mjesecima.
Obrazloženje | Prikaz statističkih podataka omogućuje restoranu uvid u trendove u ocjenama obroka.
Način provjere | Provjeriti je li sustav omogućio prikaz statističkih podataka o ocjenama obroka po odabranom vremenskom razdoblju.
Prioritet [1-5] | 2
Izvor | Specifikacija projekta

Identifikator | FZ-9
-|-
Zahtjev | Sustav će omogućiti generiranje izvještaja s podacima ocjena obroka.
Obrazloženje | Izvještaji pružaju restoranu uvid u preferencije korisnika te pomažu u donošenju odluka oko održavanja pojedinih obroka.
Način provjere | Provjeriti je li sustav omogućio generiranje izvještaja o ocjenama obroka.
Prioritet [1-5] | 3
Izvor | Specifikacija projekta

Identifikator | FZ-10
-|-
Zahtjev | Sustav će omogućiti studentima korištenje poklon bodova za plaćanje narudžbi hrane.
Obrazloženje | Korištenje poklon bodova pruža korisnicima mogućnost besplatnog ili popusta na narudžbu hrane.
Način provjere | Provjeriti je li sustav omogućio korištenje poklon bodova prilikom plaćanja narudžbi te je li saldo bodova uspješno umanjen pri kupnji.
Prioritet [1-5] | 3
Izvor | Specifikacija projekta

## 3.1. Dinamika realizacije zahtjeva
U inicijalnoj verziji softvera planira se realizacija svih funkcionalnih zahtjeva navedenih kako bi se osigurala osnovna funkcionalnost sustava.

# 4. Nefunkcionalni zahtjevi 
## 4.1. Izgled softvera
- NFZ-1 Grafičko sučelje sustava mora biti intuitivno i studentu jednostavno za korištenje.

## 4.2.	Upotrebljivost softvera
- NZF-2 Softver će pružiti jasne i intuitivne upute i obrasce za unos podataka, posebno prilikom evaluacije rezultata od strane nastavnika.

## 4.3.	Performanse softvera
- NZF-3 Softver treba imati visoku skalabilnost kako bi podržao rastući broj korisnika i volumen podataka.
- NFZ-4 Softver mora imati brzo vrijeme odziva prilikom interakcije korisnika, osiguravajući nesmetano i fluidno korisničko iskustvo.

## 4.4.	Izvođenje softvera i okruženje
- NZF-5 Softver će biti izvediv na operacijskim sustavima Windows 10, macOS Big Sur i Ubuntu 20.04 LTS, Android, IOS.

## 4.5.	Sigurnost i privatnost
- NZF-6 Softver će implementirati sustav autentikacije koji omogućuje samo ovlaštenim korisnicima (nastavnicima) pristup rezultatima praćenja studenata.

# 5. Skice zaslona
## 5.1. Skica zaslona prijave studenta
![image](https://github.com/foivz/pi2024-zadace-Mjuric22/assets/162472875/ccc9e71b-fae5-435c-9cd2-7319aff6b553)

## 5.2. Skica zaslona ocjenjivanja jela
![image](https://github.com/foivz/pi2024-zadace-Mjuric22/assets/162472875/c2299fa9-16bb-42ce-a500-e073b2224e0e)

## 5.3. Skica zaslona jelovnika
![image](https://github.com/foivz/pi2024-zadace-Mjuric22/assets/162472875/cf1c51cc-d5b4-4669-9f0d-ec39a3402e18)

## 5.4. Skica zaslona meni-a
![image](https://github.com/foivz/pi2024-zadace-Mjuric22/assets/162472875/5e8a7963-6fb8-4bbf-834f-9b507fb93384)
