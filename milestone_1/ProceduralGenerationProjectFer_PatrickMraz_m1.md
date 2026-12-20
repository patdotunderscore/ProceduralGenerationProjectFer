# Dokumentacija – Milestone 1: Primarna strukturna ljuska (Primary Structural Shell)

**Projekt:** Procedural Sci-Fi Corridor and Tunnel Generator

**Alat:** Blender (Geometry Nodes & Procedural Hard-Surface Modeling)

## 1. Cilj prve faze (Milestone 1)

Cilj prvog milestonea bio je izraditi osnovnu modularnu arhitektonsku ljusku znanstveno-fantastičnog hodnika (zidove, pod i stropne ploče) te postaviti temelje za proceduralno generiranje rasporeda hodnika. Umjesto ručnog modeliranja cijelog kompleksa, fokus je stavljen na stvaranje čistih, međusobno kompatibilnih modularnih blokova (*hard-surface* geometrija s kosinama i uvučenim okvirima) koji se putem sustava **Blender Geometry Nodes** mogu automatski instancirati i spajati duž proizvoljne krivulje ili linijske mreže.

## 2. Vizualna inspiracija i koncept

Dizajn presjeka hodnika i strukturalnih rebara inspiriran je industrijskom estetikom iz knjige *Star Wars: The Blueprints*. Prepoznatljiv osmerokutni (ukošeni) profil tunela s vanjskim potpornim rebrima i čistim unutarnjim plohama omogućuje dobru čitljivost prostora i pruža idealnu osnovu za kasnije dodavanje sekundarnih detalja (*greebles*), cijevi i rasvjete u sljedećim fazama projekta.


## 3. Tijek rada i implementacija koncepata (Workflow)

Izrada u prvom milestoneu podijeljena je u dva glavna dijela:

1. **Izrada osnovnog seta modularnih elemenata:**

   * Dizajniran je osnovni profil tunela sastavljen od ravnih panela, kosina (*bevels*) i uvučenih geometrijskih okvira koji čine glavni volumen hodnika.

   * Na temelju istog presjeka izrađena je biblioteka kompatibilnih modularnih segmenata: ravni segmenti različitih duljina, kutni zavoji ($45^\circ$ i $90^\circ$), T-raskrižja, četverostruka križanja (+ spojnice) te završni elementi (*Corridor_End*). Svi moduli dijele identične dimenzije spojnih rubova kako bi se besprijekorno uklapali bez preklapanja ili rupa u geometriji.

2. **Parametarsko instanciranje putem Geometry Nodes:**

   * Korištenjem *Geometry Nodes* sustava postavljena je proceduralna mreža koja na temelju ulazne putanje (krivulje ili mrežnog grafa) automatski prepoznaje vrstu čvorišta (ravni dio, zavoj, T-spoj ili križanje) i na odgovarajuće pozicije instancira pripadajuće module.

   * Ovakav pristup omogućuje nedestruktivno mijenjanje tlocrta hodnika i trenutačno ažuriranje cijele 3D strukture.

### Pregled modularnih segmenata

| Ortografski prikaz biblioteke modula | Perspektivni prikaz pojedinačnih segmenata |
| :---: | :---: |
| ![Ortografski prikaz modula](Corridors.png) | ![Perspektivni prikaz modula](Corridors_Side.png) |

### Detalj osnovnog presjeka i profila tunela

![Detalj unutarnjeg i vanjskog profila hodnika](Interior.png)

## 4. Parametarske kontrole

U trenutnoj verziji modela izloženi su sljedeći ključni parametri za upravljanje geometrijom:

* **Broj segmenata / duljina hodnika (*Corridor Segment Count / Length*):** Upravlja ponavljanjem i ukupnom duljinom ravnih sekcija duž vodilice.

* **Širina i visina hodnika (*Corridor Width & Height*):** Omogućuje skaliranje i prilagodbu unutarnjih proporcija zidnih, podnih i stropnih panela.

* **Dubina kosina i okvira (*Panel Bevel / Inset Depth*):** Kontrolira izraženost *hard-surface* detalja i strukturalnih rebara na primarnoj ljusci. (Ovo je odlučeno da neće biti implementirano jer je suvišno s obzirom na trenutni dizajn tunela.)

![Postavke geometry nodes modifikatora](GN_Settings.png)

## 5. Rezultat

Rezultat prvog milestonea je funkcionalan, parametarski upravljiv sustav primarnih strukturalnih modula (ukupno 16 referentnih objekata s optimiziranom topologijom od 6.969 poligona). Sustav uspješno generira složene, višerazinske i zakrivljene konfiguracije hodnika uz očuvanje čistih spojeva među segmentima, čime je postavljena stabilna osnova za dodavanje kablova, cijevi i rasvjete u Milestoneu 2.

### Primjer proceduralno generiranog sustava hodnika

![Proceduralno generirani kompleks hodnika](SampleOfProceduralGeneration.png)
