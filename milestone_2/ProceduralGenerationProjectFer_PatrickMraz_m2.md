# Dokumentacija – Milestone 2: Sekundarni elementi i proceduralni detalji (Secondary Elements & Procedural Greebles)

**Projekt:** Procedural Sci-Fi Corridor and Tunnel Generator

**Alat:** Blender (Geometry Nodes & Procedural Hard-Surface Modeling)

## 1. Cilj druge faze (Milestone 2)

Cilj drugog milestonea bio je nadograditi primarnu strukturalnu ljusku hodnika iz prvog milestonea dodavanjem sekundarnih tehnoloških detalja, proceduralnih cijevnih i kabelskih sustava te integrirane LED rasvjete. Fokus je bio na razvoju tri zasebna, modularna **Blender Geometry Nodes** sustava koji omogućuju automatsko generiranje i pozicioniranje detalja na unutarnjim površinama tunela.

Umjesto ručnog dodavanja detalja na svaki pojedinačni tunelski segment, razvijeni sustavi koriste geometrijske karakteristike ulaznog modula, proceduralnu distribuciju točaka, generiranje krivulja i parametarsko instanciranje. Time se uspostavlja osnova za automatsko detaljiranje cijelog modularnog sustava tunela, bez potrebe za zasebnim ručnim modeliranjem svakog segmenta.

U ovoj fazi razvijena su tri zasebna Geometry Nodes sustava:

- **GN_Corridor_Detailing_Secondary_Greeble** – proceduralno postavljanje sekundarnih hard-surface detalja.
- **GN_Corridor_Detailing_Conduits** – proceduralno generiranje cijevi i kabelskih vodova.
- **GN_Corridor_Detailing_Lighting** – izrada uvučenih LED rasvjetnih kanala i pripadajućih emisionih elemenata.

Sva tri sustava trenutačno su razvijena i testirana na referentnom ravnom tunelskom segmentu **Corridor_Basic_1**.

## 2. Vizualna inspiracija i koncept

Vizualni smjer druge faze inspiriran je industrijskom i biomehaničkom estetikom znanstveno-fantastičnih okruženja, posebno dizajnom interijera i tehnoloških sustava iz serijala **Dead Space**.

Za razliku od relativno čistog primarnog presjeka tunela iz prvog milestonea, cilj sekundarnog detaljiranja bio je stvoriti vizualno slojevitiji, funkcionalno uvjerljiviji industrijski prostor. To se postiže kombiniranjem ponavljajućih strukturalnih elemenata, raznovrsnih površinskih greeble detalja, izloženih cijevi i kabela te linearne uvučene rasvjete.

Poseban naglasak stavljen je na to da detalji prate arhitekturu osnovnog tunela, umjesto da se pojavljuju nasumično ili međusobno preklapaju. Zbog toga se njihovo pozicioniranje temelji na odabranim površinama, definiranim područjima, udaljenostima od rubova te parametrima koji omogućuju kontrolu gustoće i rasporeda.

## 3. Tijek rada i implementacija koncepata (Workflow)

Izrada druge faze podijeljena je u tri glavna dijela, pri čemu je svaki implementiran kao zaseban Geometry Nodes sustav.

### 1. Proceduralno generiranje sekundarnih detalja (Secondary Greebles)

Razvijen je sustav za proceduralno postavljanje raznovrsnih hard-surface elemenata na unutarnje zidove i strop tunela.

- **Distribucija zidnih elemenata:** Korištenjem `Distribute Points on Faces` sustava generiraju se pozicije za instanciranje detalja na odabranim unutarnjim zidnim površinama. Odabir površina temelji se na materijalnim selekcijama, čime se omogućuje odvajanje različitih zona za postavljanje detalja.
- **Instanciranje elemenata iz kolekcija:** Različiti setovi greeble elemenata učitavaju se putem `Collection Info` čvorova i instanciraju na generirane točke. Na taj se način omogućuje korištenje biblioteka modularnih detalja bez potrebe za ručnim pozicioniranjem svakog pojedinačnog objekta.
- **Kontrola rubova i razmaka:** Dodana je logika za održavanje minimalne udaljenosti između elemenata i rubova pojedinih zidnih površina. Time se smanjuje mogućnost da detalji prelaze preko otvora, rubova panela ili završavaju na susjednim plohama.
- **Posebna obrada većih elemenata:** Veći box greeble elementi imaju zasebnu logiku distribucije, uključujući kontrolu gustoće i izbjegavanje određenih područja kako bi se smanjilo neželjeno preklapanje s ostalim detaljima.
- **Stropni elementi prema definiranim točkama:** Za preciznije pozicioniranje stropnih detalja uvedeno je korištenje vertex grupa odnosno pripadajućih atributa `Vent_Duct_Points` i `Ventilator_Points`. Ventilacijski kanali i ventilatori postavljaju se isključivo na pripadajuće označene pozicije, dok parametar `Ceiling Density` kontrolira vjerojatnost njihova pojavljivanja.
- **Randomizacija:** Korištenjem zajedničkog `Greeble Seed` parametra moguće je mijenjati raspored i izbor detalja uz zadržavanje reproduktivnog proceduralnog rezultata.

| GN_Corridor_Detailing_Secondary_Greeble | Postavke modifikatora |
| :---: | :---: |
| ![Prikaz Greeblesa u tunelu](Secondary_Greebles.png) | ![Postavke Greeblesa](Secondary_Greebles_Settings.png) |

### 2. Proceduralni sustav cijevi i kabela (Conduits)

Drugi razvijeni sustav zadužen je za generiranje proceduralnih cijevnih i kabelskih vodova koji prate unutarnju arhitekturu hodnika.

- **Proceduralno generiranje putanja:** Sustav izračunava pozicije i putanje vodova na temelju dimenzija ulaznog tunelskog segmenta. Time se omogućuje prilagodba cijevi različitim širinama, visinama i duljinama hodnika.
- **Generiranje geometrije iz krivulja:** Putanje se pretvaraju u stvarnu geometriju pomoću `Curve to Mesh` tehnike, uz korištenje profilnih krivulja za definiranje presjeka cijevi i kabela.
- **Varijacije putanja:** Korištenjem Noise Texture i `Set Position` čvorova uvode se kontrolirane nepravilnosti i valovitost putanja. To omogućuje prirodniji raspored izloženih instalacija umjesto potpuno ravnih i uniformnih vodova.
- **Distribucija više vodova:** Parametar `Pipe & Cable Density` kontrolira broj generiranih vodova, dok `Conduit Spacing` upravlja njihovim međusobnim razmakom.
- **Kontrola položaja:** Parametri `Wall Inset`, `Ceiling Inset` i `Wall Height Factor` omogućuju prilagodbu položaja cijevi i kabela u odnosu na unutarnje površine tunela.
- **Varijacije dimenzija:** `Conduit Radius` i `Radius Variation` omogućuju kontrolu osnovnog promjera te varijacija debljine pojedinih vodova. (Ovo je još problematično, postavka ne reagira.)
- **Kontrola završetaka:** `End Margin` omogućuje završavanje cijevi prije krajnjih granica tunelskog segmenta, čime se ostavlja prostor za pravilno spajanje susjednih modularnih elemenata.

| GN_Corridor_Detailing_Conduits | Postavke modifikatora |
| :---: | :---: |
| ![Prikaz Conduitsa u tunelu](Conduits.png) | ![Postavke Conduitsa](Conduits_Settings.png) |

### 3. Uvučena LED rasvjeta (Recessed Emission Lighting)

Treći sustav razvijen je za proceduralnu izradu integriranih LED rasvjetnih kanala na lijevoj i desnoj strani tunela te na stropnoj površini.

Umjesto jednostavnog postavljanja emisionih površina, izrađena je slojevita geometrijska konstrukcija koja vizualno predstavlja uvučeni rasvjetni profil.

- **Konstrukcija rasvjetnog kanala:** Generiraju se osnovna potporna geometrija, kućište kanala i pripadajuće gornje i donje vodilice. Elementi su parametarski dimenzionirani kako bi tvorili konzistentan rasvjetni profil.
- **Emisioni elementi:** Unutar kanala generiraju se zasebne LED emisione površine koje predstavljaju izvor vidljive svjetlosti. Njihova geometrija i položaj prilagođavaju se dimenzijama rasvjetnog kućišta.
- **Pozicioniranje na tunelu:** Sustav izračunava pozicije lijevog, desnog i stropnog rasvjetnog kanala na temelju dimenzija ulaznog tunela. Time se omogućuje automatsko prilagođavanje različitim dimenzijama modularnih segmenata.
- **Materijali:** Odvojeni su ulazi za `Housing Material` i `Emission Material`, čime je omogućena neovisna kontrola izgleda kućišta i emisionih površina.
- **Parametarska konstrukcija:** Širina kanala, širina emitera, dimenzije vodilica, dubina osnovnog profila i visina pojedinih elemenata kontroliraju se zasebnim parametrima.
- **Priprema izvora stvarne rasvjete:** U sustav je uključena zasebna logika za instanciranje Area Light izvora na lijevoj, desnoj i stropnoj poziciji. Time je postavljena osnova za stvarno osvjetljavanje unutarnjih površina tunela, uz emisionu geometriju koja ostaje vidljivi dio LED sustava.

| GN_Corridor_Detailing_Lighting | Postavke modifikatora |
| :---: | :---: |
| ![Prikaz Lighting Stripova u tunelu](Lighting_Strips.png) | ![Postavke Lighting Stripova](Lighting_Strips_Settings.png) |

## 4. Parametarske kontrole

Za sva tri sustava izloženi su parametri koji omogućuju neovisno podešavanje gustoće, dimenzija, položaja i proceduralnih varijacija.

**Secondary Greebles:**

- **Wall Density:** Kontrolira gustoću sekundarnih elemenata na zidnim površinama.
- **Wall Minimum Distance:** Definira minimalni razmak između instanciranih zidnih elemenata.
- **Wall Edge Margin:** Kontrolira udaljenost elemenata od rubova odabranih zidnih površina.
- **Ceiling Density:** Kontrolira vjerojatnost pojavljivanja stropnih elemenata na označenim pozicijama.
- **Ceiling Minimum Distance:** Kontrolira minimalni razmak između stropnih elemenata.
- **Box Density:** Kontrolira učestalost većih box greeble elemenata.
- **Screws Per Edge:** Upravlja brojem vijaka postavljenih uz rubove.
- **Greeble Seed:** Kontrolira proceduralnu randomizaciju rasporeda i izbora elemenata.

**Conduits:**

- **Conduit Radius:** Osnovni radijus generiranih cijevi i kabela.
- **Pipe & Cable Density:** Kontrolira broj generiranih vodova.
- **Conduit Spacing:** Upravlja razmakom između pojedinih vodova.
- **Radius Variation:** Kontrolira varijacije promjera.
- **Wall Inset / Ceiling Inset:** Podešavaju udaljenost vodova od zidnih i stropnih površina.
- **Wall Height Factor:** Upravlja visinskim položajem zidnih vodova.
- **Noise Scale:** Kontrolira razinu detalja proceduralne valovitosti.
- **Wall Waviness / Ceiling Waviness:** Kontroliraju intenzitet deformacije putanja.
- **End Margin:** Kontrolira udaljenost završetaka vodova od krajeva tunelskog segmenta.
- **Greeble Seed:** Omogućuje promjenu proceduralnog rasporeda.

**LED Lighting:**

- **Housing Material / Emission Material:** Odvojeno kontroliraju materijale kućišta i emisionih površina.
- **Wall Surface Offset / Ceiling Surface Offset:** Kontroliraju udaljenost rasvjetnih kanala od pripadajućih površina.
- **Wall Strip Height Offset:** Upravlja visinskim položajem zidnih LED traka.
- **End Margin / Emitter End Inset:** Kontroliraju završetak kanala i uvlačenje emisionog elementa.
- **Channel Width / Emitter Width:** Kontroliraju širinu kućišta i emisione površine.
- **Rail Width / Rail Height:** Definiraju dimenzije vodilica.
- **Base Depth / Emitter Thickness:** Kontroliraju dubinu osnovnog profila i debljinu emitera.

Ovi parametri omogućuju prilagođavanje detalja bez potrebe za izmjenama unutarnje strukture Geometry Nodes sustava.

## 5. Rezultat

Rezultat drugog milestonea je razvoj tri odvojena, proceduralno upravljiva Geometry Nodes sustava koji proširuju osnovnu arhitekturu tunela sekundarnim tehnološkim detaljima, cijevnim i kabelskim instalacijama te uvučenom LED rasvjetom.

Sustavi su izrađeni tako da koriste geometriju i dimenzije ulaznog tunelskog segmenta za izračun pozicija i generiranje pripadajućih detalja. Time je postavljena osnova za nedestruktivno detaljiranje modularnih elemenata i kasnije automatsko generiranje raznovrsnih unutarnjih konfiguracija.

Trenutačno je implementacija ostvarena na referentnom elementu **Corridor_Basic_1**, na kojem su razvijene i testirane osnovne funkcionalnosti sva tri sustava. Međutim, ovi sustavi još nisu primijenjeni na ostatak biblioteke tunelskih elemenata niti su u potpunosti integrirani u glavni Maze Generator Geometry Nodes sustav.

![Kombinacija modifikatora](Combination.png)

## 6. Sljedeći koraci (Next Steps)

Sljedeća faza rada usmjerena je na proširenje i integraciju razvijenih sustava u cjelokupnu proceduralnu arhitekturu projekta.

1. **Primjena na ostale modularne elemente:** Sva tri Geometry Nodes sustava potrebno je primijeniti na preostale elemente biblioteke tunela, uključujući ravne segmente različitih dimenzija, kutne elemente od 45° i 90°, T-raskrižja, četverostruka križanja i završne module. Referentni `Corridor_Basic_1` neće biti potrebno ponovno obrađivati jer na njemu već postoji razvijena implementacija.
2. **Prilagodba različitim geometrijama:** Potrebno je provjeriti i prilagoditi pozicioniranje, orijentaciju i završetke detalja na elementima različitih oblika. Posebnu pažnju treba posvetiti kutnim i spojnim modulima, gdje se putanje cijevi, kabeli i rasvjetni kanali moraju pravilno prilagoditi geometriji bez preklapanja ili neželjenih prekida.
3. **Objedinjavanje Geometry Nodes sustava:** Tri sustava potrebno je povezati u jedinstvenu glavnu Geometry Nodes strukturu za detaljiranje, s objedinjenim i pregledno organiziranim parametrima.
4. **Integracija s Maze Generatorom:** Završni korak je potpuno povezivanje sustava sekundarnog detaljiranja s glavnim Maze Generator Geometry Nodes sustavom. Time će svaki generirani tunelski modul automatski dobiti odgovarajuće greeble detalje, cijevi, kabele i LED rasvjetu bez potrebe za zasebnim ručnim dodavanjem ili pokretanjem pojedinačnih sustava.

Nakon dovršetka ovih koraka, proceduralni generator neće upravljati samo primarnom strukturnom ljuskom tunela, već i njezinim sekundarnim tehnološkim detaljima, čime će se ostvariti cjelovitiji i vizualno uvjerljiviji proceduralni sci-fi okoliš.
