
##  1. Projektni plan
Kako bi se projekt uspješno i kvalitetno napravio potrebno je i strukturirano i smišljeno plan projekta napraviti, takav plan da se zna tko koji posao treba obaviti u koje vrijeme s kojim specifikacijama, zato postoji projektni plan.
Naš tim kao projektni zadatak ima izradu aplikacije za autobusna poduzeća, pomoću koje samo poduzeće lakše provodi svoje poslovanje. Projektni plan koji je točno i kvalitetno razrađen je ujedno i pola posla tako da će u nastavku sve potrebne informacije, tehnike, metode, strukture, itd. biti iznesene.
Tim se sastoji od 3 člana gdje svaki član im svoju ulogu.

* Voditelj: Domagoj Kušter
* Sustav za prijave korisnika: Dominik Langer
* Dodavanje, pregled i ispis podataka o zaposleniku: Dominik Langer
* Prodaja karata: Fabijan Josip Kraljić
* Prodaja mjesečnih karata posebnim skupinama: Fabijan Josip Kraljić
* Unos i pregled podataka o voznom parku: Domagoj Kušter
* Unos, ažuriranje, pregled i ispis prometnih relacija: Domagoj Kušter
* Organizacija autobusa prema izvanrednim relacijama: Dominik Langer

*Voditelj tima*: uloga voditelja je upravljanje slijedom cjelokupnog projekta, također opskrbljuje ostale članove potrebnim informacijama kako bi što trebalo izgledati kako što radi.

*Sustav za prijave*: Kod ulaska u aplikaciju potrebno je unijeti korisničko ime i lozinku kako bi se za pojedinu razinu ovlaštenja otvorio odgovarajući prozor. Tako bi se kontrolirao pristup podatcima i mogućnostima. Dođe li do zaposlenja novog službenika njegovi podaci bi se ažurirali u baze i odijelilo bi mu se korisničko ime i lozinka za pristup bazi.

*Dodavanje, pregled i ispis podataka o zaposleniku*: Ovisno o radnom mjestu zaposlenike dodaje administrator. Također oni mogu vidjeti svoju statistiku poput dostupnih godišnjih dana ili radnih sati i ruta vožnje.  

*Prodaja karata*: Zaposlenici na blagajni imaju mogućnost prodaje karata kroz našu aplikaciju.  

*Prodaja mjesečnih karata posebnim skupinama*: Prodaja mjesečnih karata odvaja se od obične prodaje karata jer se odvija samo prema određenim skupinama poput učenika, studenata, radnika i umirovljenika.

*Unos i pregled podataka o voznom parku*: Administrator ima jedini ovlasti unošenja novih vozila u tablicu voznog parka, dok bi je svi mehaničari trebali održavati i unositi podatke o servisu i informacijama o voznom parku.  

*Unos, ažuriranje, pregled i ispis prometnih relacija*: Funkcionalnost ispisa prometnih relacija omogućena je svim korisnicima aplikacije dok je unos i promjena istih moguća samo administratoru.

Organizacija autobusa prema izvanrednim relacijama: Menadžer odlučuje koji autobus se dodjeljuje na koju relaciju ovisno o potrebama korisnika usluge te se nakon toga javlja poruka serviserima da je taj autobus potrebno pripremiti.

## 2. Tehnologije i metodike razvoja

Za izradu projekta potrebne su odgovarajuće metode i tehnologije, te neka oprema, tehnike i slično kako bi mogli baratati ulaznim podacima sa računala, a na temelju njih dali odgovarajuće rezultate. Na temelju našeg sadašnjeg znanja i potreba za ovaj projekt odlučili smo se za sljedeće alate:
* Microsoft Visual Studio 2017
* C# (.net)
* GitHub
* Microsoft Office
* Microsoft SQL server
* Navicat Premium
* Microsoft Project

Prilikom odabira modela smo uzeli nekoliko faktora u obzir, kao što su opsežnost projekta, njegova složenost pojedinih komponenti itd.
Na kraju smo se odlučili za Vodopadni model, jer za ovu veličinu projekta svaki drugi model bi usporavao izradu istog. Pomoću tog modela možemo odmah pri završetku jedne faze krenut na sljedeću, s time da moramo paziti na to da se ne možemo vraćati na prethodne faze.

## 3. Planirane aktivnosti
Za planiranje slijeda aktivnosti nismo previše razmišljali o alatu već smo uzeli Excel koji je ugrađen u Microsoft Office. Unutra će biti navedene sve potrebne aktivnosti i njihove podaktivnosti, gdje će svaka biti posebno naznačena, uz to će za pojedinu aktivnost biti prikazane vrijeme izvođenja, te novčana sredstva koja su za pojedinu aktivnost potrebna kako bi se realizirala.

![Slika 1. Planirane aktivnosti](https://imgur.com/a/W5tkTqV)

Kod našeg projekta imamo 6 glavnih procesa, a to su Planiranje projekta, Realizacija projekta, Modeliranje, Razvoj aplikacije, Izrada projektne dokumentacije, te Prezentacija projekta. Svaki proces ima svoje aktivnosti i podaktivnosti koje će se opisati na sljedećih nekoliko stranica.
Na početku imamo BUStop koji sažima početni datum i završni datum cjelokupnog projekta, ukupno vrijeme i cijenu. Početak projekta predstavlja datum početka izrade istog.

1.	Planiranje projekta je ustvari početna točka projekta gdje se tim upoznaje sa okruženjem s kojim će raditi, te se određuje osnovni nacrt budućeg sustava (modeli podataka i procesa).
* Sastanak tima – okupljanje članova tima i upoznavanje sa samom sferom u kojoj će raditi kako bi se lakše snalazili prilikom provođenja projekta
* Sastanak tima s klijentom i određivanje korisničkih zahtjeva – je točka u kojoj smo u aktivnom razgovoru s klijentom tj. kupcem. U toj točci se treba utvrditi koje funkcionalnosti kupac želi, koji je vizualni identitet aplikacije itd., u našem slučaju su to početna predavanja kod kojeg se upoznajemo s smjernicama za projekt.
* Sastanak tima - utvrđivanje korisničkih zahtjeva – ponovno okupljanje tima kako bi se utvrdilo jesu li svi članovi tima ispravno informirani o tome što se traži od nas.
* Pisanje projektne dokumentacije – je zapisivanje svega onog što se prikupilo na sastancima prije, sve ono što potkrepljuje aplikaciju
* Sastanak tima – pregled projektne dokumentacije – prezentiranje svega utvrđenog te dodjela poslova pojedinim članovima koji se moraju odraditi u vremenskim rokovima.
* Ispravljanje i dorada projektne dokumentacije – otklanjanje manjih pogrešaka i konačno utvrđivanje onoga što treba napraviti.
2.	Realizacija projekta – koja sadrži više podprocesa, kao što je modeliranje i razvoj aplikacije. Naveden proces se provodi do kraja projekta.
3.	Modeliranje – Kod prve točke smo ugrubo odredili kako bi sustav trebao izgledati i što bi sve trebao sadržavati, a sad počinjemo izrađivati sami sustav, prvo njegova unutarnja logika zatim stvarni sustav. To znači da će ovdje biti prikazani modeli podataka i naravno procesa, na temelju čeka se izrađuje fizički model, odnosno stvarna aplikacija.
* Analiza sustava – proučimo sadašnju dokumentaciju i sadašnji poslovni sustav određenog poduzeća iz čeka razlučimo poslovne procese koji određuju financijski, operativni učinci koji nastaju na svakodnevnoj bazi unutar poslovanja, te što se dogodi prilikom prekida istoga.
* Izrada dijagrama -  ovdje ćemo se bazirati na trima dijagramima, a to su Izrada slučaja korištenja, Dijagrama aktivnosti i dijagrama klasa, uz to imamo i provjeru istih.
  * Izrada dijagrama slučaja korištenja – ovdje ćemo prikazati funkcionalnosti samog sustava s strane gledišta samog korisnika, odnosno njegovu interakciju s  sustavom.
  * Izrada dijagrama aktivnosti – slijed aktivnosti koje se izvršava u samom sustavu kako bi se neka funkcionalist postigla.
  * Izrada dijagrama klasa - prikaz onoga što sadrži i stvarni sustav i novi programski, te koji su međusobni odnosi među njima
* Izrada ERA modela – izrada modela entiteta i veza, koji se zatim prebacuje u relacijski model
* Generiranje SQL skripte	- kad smo napravili ERA model onda možemo na temelju tog generirati SQL skriptu uz pomoć koje kreiramo stvarnu bazu podataka s kojom kasnije radimo.
* Stvaranje vizualnog identiteta aplikacije -  nacrt ekrana, kako će izgledati te kakav će raspored samih elemenata na ekranu biti.
* Ažuriranje projektne dokumentacije – sve što se dosad novog napravilo svrstava se u dosadašnju dokumentaciju, slike i pripadajući sadržaj.

4.	Razvoj aplikacije – u navedenoj točci pretvaramo svu navedenu teoriju i dijagrame u stvarnost, odnosno stvarnu funkcionalnu aplikaciju. Budući da se radi o vodopadnom modelu i ne možemo se vračati i izmjenjivati prethodne faze, potrebno je sve napravljeno testirati prije nego što se ide na sljedeću fazu, tj. funkcionalnost.
5.	Izrada projektne dokumentacije – sakupljanje svega što je dosad napravljeno, te pisanje tehničke dokumentacije koja se u cjelokupnu dokumentaciju svrstava. Te eventualno ispravljanje manjih grešaka. U tom trenutku aplikacija treba biti spremna i treba ispravno i propisno raditi.
## 4. Terminski plan projekta

Na Slici 1 je prikazan sav vremenski slijed aktivnosti, kad se i kojim redoslijedom izvršavaju, no vizualno je teško zaključiti kad što treba obaviti. Zato prilažemo gantogram koji je prikazan na Slici 2 koji vizualno dočara kojim se redoslijedom projekt izvršava. Svi datumi koji se nalaze u projektu su ovisni o nama glavnom datumu, a to je obrana projekta.
U samom gantogramu su vidljive kontrolne točke (milestonesi) koji predstavljaju završetak neke određene faze u projektu, npr. Planiranje projekta, Modeliranje, itd.

## 5. Troškovi izrade projekta
U troškove izrade projekta uračunali smo troškove rada i trošak korištenja računala. Sve programe potrebne za izradu već imamo ili su besplatni pa nemamo troškove. Sveukupan iznos troškova je 45.730,00 kn bez PDV-a. 
## 6.	Modeliranje programske domene
Kod modeliranja programske domene ustvari radimo analizu poslovne domene nekog poduzeća kojim opsujemo zaprimljene korisničke zahtjeve. Modeliranje UML dijagrama vršimo u alatu Visual Paradigm čime dobivamo arhitekturu i strukturu nove aplikacije.
### 6.1.	Dijagram slučajeva Korištenja
Dijagram slučajeva korištenja kao što ime već govori, prikazuje odnos sudionika (korisnika) i slučajeva korištenja, a sve je prikazano s gledišta korisnika. Time prikazujemo funkcionalnosti novog sustava koje će kasniji korisnik koristiti, te je bitno što se obavlja u sustavu a ne kako.

Dijagram slučajeva korištenja je polazna točka za sve ostale dijagrame, on ustvari daje statički pogled na slučajeve korištenja u sustavu čime se određuju kasniji dijagrami, a time i funkcionalnosti sustava.

Na slici 3. je prikazan naš dijagram slučajeva korištenja za aplikaciju koja upravlja dijelom poslovanja nekog autobusnog prijevoznog poduzeća. Također su na dijagramu prikazani svi sudionici, tj. korisnici buduće aplikacije, te pripadajuće slučajeve korištenja.
### 6.2.	Detaljni opisi slučajeva korištenja
Nakon što smo napravili dijagram slučajeva korištenja, slijede detaljni opisi svakog pojedinog slučaja korištenja, te će se na temelju tih opisa kasnije izrađivati dijagrami aktivnosti, koje ćemo dalje modelirati.
### 6.3.	Dijagrami aktivnosti
*Neki tekst*
# Software Requirements Specification za BUSstop
## Verzija 0.1 odobrena, kreirao Dominik Langer

## 7.	Uvod
Glavna svrha ove dokumentacije da što bolje specificira zahtjeve naše aplikacije tako da one budu razumljive svim čitateljima. Potrebno je da bude dovoljno sažeta za jednostavno čitanje, ali i dovoljno detaljna kako bi inženjeri aplikacije mogli pročitati sve zahtjeve. Zahtjeve je potrebno kronološki i detaljno specificirati kako bi se iz njih mogla kreirati kvalitetna aplikacija. Glavnim ulagačima u samu aplikaciju treba biti jasno što se unutar same aplikacije događa i u što oni investiraju. Aplikacija „BUSstop“ namijenjena je podršci poslovanja autobusnih prijevoznika i praćenju gotovo svih stavki poslovanja.
### 7.1.	Svrha i Ciljevi
Glavna svrha ove aplikacije kako je već gore navedeno je da olakša poslovanje i bude podrška u poslovanju autobusnih prijevoznika. Uvidjevši nedostatak iskorištenosti informacijskih sustava u autobusnom prijevozništvu odlučili smo reagirati na taj nedostatak i popuniti ga našom aplikacijom. Ciljevi koji su zadani:
1.	Kreiranje kvalitetne i stabilne aplikacije koja bi modernizirala način izdavanja karata za prijevoz autobusima. Modernizacija i potpuno implementacija postojećeg sustava koji se ne koristi u punoj mjeri.
2.	Omogućiti administratoru, direktorima, menadžerima i drugom nadležnom osoblju da ima pogled nad gotovo cijelom bazom podataka, dok bi voza
3.	i, radnici na blagajni, serviseri i drugi radnici na hijerarhijski nižim radnih mjestima imali pregled onim podacima koji su njima od koristi poput izdavanja karata, radnih sati, linija vožnje.
4.	Kreiranje pregleda radnih sati pojedinog vozača i ranih sati pojedinog autobusa
## 8.	Cjelokupni opis
### 8.1.	Perspektiva proizvoda
Razlog razvoja aplikacije je olakšavanje i unapređivanje trenutnog sustava za izdavanje karata u sustavu autobusnog prijevoza. Ova aplikacija je nadogradnja već postojeće aplikacije koja nije u potpunosti implementirana i ne koristi se u praksi. Pruža i proširene mogućnosti za ostale korisnike. Služi kao poveznica između samih vozača autobusa i prodavača karata.
### 8.2.	Osobine i mogućnosti proizvoda
Glavne osobine naše aplikacije su mogućnost izdavanja karata, praćenje koliko je pojedini vozač sati proveo na putu i koliko je pojedini autobus sati proveo vozeći.
### 8.3.	Klase korisnika
Klasa korisnika koja će najčešće koristiti našu aplikaciju su sami prijevoznici koji žele unaprijediti svoj sustav prijevoza i rada sa kupcima karata. Prijevoznici će imati i pregled svojeg cijelog voznog parka kojeg posjeduju i koliko je pojedino vozilo vremena provelo na cesti kako bi se moglo bolje utvrditi koja vozila se više troše, a koja manje.
### 8.4.	Operativna okruženja
Implementacija će biti na računalima koji posjeduju operativni sustav Windows 7 ili noviji. Preporuča se korištenje operativnog sustava „Windows 10“ zbog najbolje optimizacije u pogledu korištenja same aplikacije.
### 8.5.	Korisnička dokumentacija
Unutar same aplikacije korisnicima je na raspolaganju „Help“ pomoć u korištenju same aplikacije koja se pokreće na pritisak tipke F1. Za svaku funkcionalnost „Help“ je drugačiji i objašnjava kako koristi taj dio aplikacije, kako unositi podatke i kako baratati samom aplikacijom. Korisnici će također biti upoznati sa načinom korištenja aplikacije kroz edukaciju koja će trajati jedan dan. Ovim putem bi se omogućilo da zaposlenici dobiju kvalitetan uvid u korištenje aplikacije i da imaju mogućnost pitati ako im neki dio same aplikacije nije jasan.
## 9.	Osobine sustava
Glavne usluge koje sustav pruža je izdavanje karata, prikaz koliko je pojedini vozač proveo vremena vozeći i koliko je pojedini autobus proveo vozeći.

Funkcionalni zahtjevi našeg proizvoda su omogućiti različitim korisnicima mogućnost prijave u naš sustav ovisno o položaju koji unutar svoje organizacije obnašaju. Vrste korisnika će se razlikovati unutar baze podataka unutar posebne tablice koja definira profesiju zaposlenika. Svaki korisnički račun zaštiti će se jedinstvenom lozinkom koju će pružiti visoku razinu sigurnosti naše aplikacije. Samim zaposlenicima omogućiti će se uvid u statistiku dostupnih godišnjih dana, radnih sati i ruta vožnje tokom jednog tjedna. Navedeni podaci ažurirati će se na tjednoj bazi. Zaposlenicima koji će biti zaduženi za prodaju karata imati će mogućnost prodaje istih putem naše aplikacije. Ako se radi o posebnim korisnicima koji koriste mjesečne karte, njih svrstavamo u posebnu skupinu kupaca, kao što su učenici, studenti, umirovljenici, invalidi itd. Vozni park naših klijenata mora biti uvijek dostupan za pregled. Osim pregleda dostupnih vozila sustav će moći doći do ispisa svih relacija koje su vožene tokom dana, također moći će se i vršiti izmjena relacija, ali ta će mogućnost biti dostupna samo administratoru. Postoji i posebni zahtjevi koji se mogu pojaviti unutar našeg sustava to su izvanredne relacije. Za obradu tih izvanrednih relacija sustav mora omogućiti ispis dostupnih vozila na taj datum i tog kapaciteta putnika koji je potrebno prevesti.
