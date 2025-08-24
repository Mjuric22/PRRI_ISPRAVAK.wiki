# 1. Naslovna stranica

Naslov igre: Mode7 – Shooter
Datum: 23. kolovoza 2025.
Inačica: 1.0
Članovi tima: Matej Jurić

# 2. Sadržaj

Automatski generiran i ažuriran

# 3. Sažetak

## Koncept igre: Visokorazinski pregled igre

Steampunk Airship Shoot 'Em Up - Igra je 3D shoot 'em up akcijska igra smještena u alternativni steampunk svijet 19. stoljeća. Igrač kontrolira kapetana elite zračne flote koji se bori protiv agresivne organizacije "Iron Sky Brotherhood" kroz seriju progresivno težih valova. Kombinira klasične shoot 'em up mehanike s modernim 3D perspektivom koristeći Mode7 renderiranje.

Core Gameplay Loop - Igrač leti kroz 3D nebeski prostor, izbjegava neprijateljske projektile, puca na neprijateljske zračne brodove, skuplja power-up-ove, i progresivno otključava nova oružja. Svaki val uključuje različite tipove neprijatelja i završava s boss borbe. Igra se fokusira na skill-based combat s elementima strategije i resource management-a.

Technical Innovation - Koristi pygame framework s naprednim Mode7 renderiranjem za stvaranje 3D efekta u 2D okruženju. Implementira 6-slojni parallax sistem s 128 oblačaka za atmosferičnu dubinu. Napredni audio sistem s 15+ različitih zvukova i dinamičkom glazbom. Modularna arhitektura koja omogućava lako proširivanje sadržaja.

Visual Aesthetic - Steampunk art style koji kombinira viktorijanske elemente s retro-futurističkom tehnologijom. Bojna paleta uključuje tople bakrene i brončane tonove s kontrastnim plavim i bijelim oblačcima. Animirani UI elementi s glow efektima i particle sistemima.

## Jedinstvenost: Što vašu igru čini istaknutom?

Mode7 + Steampunk Fusion - Jedinstvena kombinacija klasičnog Mode7 renderiranja (popularnog u SNES eri) s modernim steampunk estetikom. Ova kombinacija stvara nostalgijski osjećaj svežeg, inovativnog pristupa. Većina steampunk igara koristi 2D ili 3D perspektivu, dok ova igra koristi retro Mode7 tehniku za stvaranje jedinstvenog vizualnog iskustva.

6-Slojni Parallax System - Napredni parallax sistem s 128 oblačaka raspoređenih u 6 slojeva s različitim brzinama i bojama. Dalji slojevi su plavkasti i sporiji, dok su bliski slojevi topli žuti i brži. Ovo stvara cinematički osjećaj dubine koji je rijedak u indie igricama.

Progressive Weapon Unlock System - 6 različitih oružja s jedinstvenim mehanikama koji se otključavaju kroz gameplay umjesto linearnog progression-a. Svako oružje ima različite fire rate-ove, damage vrijednosti i vizualne efekte. Weapon unlock ekrani s 3-sekundnim freeze-om stvaraju dramatične momente.

Steampunk Airship Combat - Dok većina shoot 'em up igara koristi space setting ili moderno ratovanje, ova igra se fokusira na steampunk zračne brodove. Ovo stvara jedinstvenu atmosferu i vizualni stil koji se ističe u žanru.

Atmospheric Audio Design - Opsežan audio sistem s 15+ zvukova koji variraju od retro "pew" zvukova do dramatičnih boss zvukova. Dinamička glazba koja se mijenja između menu i gameplay moda. Sve zvukove je moguće mute-ati kroz M tipku.

Tutorial Integration - Multi-page tutorial sistem koji se automatski prikazuje na početku, objašnjavajući sve mehanike kroz animirane ekrane. Ovo omogućava novim igračima da brzo nauče sve aspekte igre.

## Ciljna publika: Za kogo je ova igra?

Retro Gaming Enthusiasts - Igrači koji cijene klasične SNES igrice i Mode7 tehniku. Publika koja uživa u nostalgijskim gameplay mehanikama s modernim twist-om. Fanovi igrica poput "Pilotwings", "F-Zero" i "Super Mario Kart".

Steampunk Community - Ljubitelji steampunk estetike i alternativne povijesti. Publika koja cijeni viktorijanske elemente kombinirane s retro-futurističkom tehnologijom. Fanovi steampunk literature, umjetnosti i cosplay-a.

Indie Game Enthusiasts - Igrači koji traže jedinstvene, kreativne indie projekte. Publika koja cijeni inovativne gameplay mehanike i umjetničke stilove. Fanovi platformi poput itch.io i Steam indie sekcija.

Shoot 'Em Up Fans - Igrači koji uživaju u klasičnim shoot 'em up mehanikama. Publika koja cijeni skill-based combat i progresivnu težinu. Fanovi igrica poput "Ikaruga", "Radiant Silvergun" i "Crimzon Clover".

Casual Gamers - Igrači koji traže pristupačne igrice s jasnim tutorial sistemom. Publika koja cijeni kratke sesije igranja (15-30 minuta po sesiji). Igrači koji uživaju u vizualno impresivnim igricama bez kompleksnih mehanika.

Game Developers - Programeri koji se interesiraju za pygame development i Mode7 implementaciju. Publika koja cijeni tehničke inovacije i clean code arhitekturu. Studenti i entuzijasti koji uče game development.

Age Range: 13-45 - Igra je pristupačna tinejdžerima kroz jednostavne kontrole, ali ima dovoljno dubine za odrasle igrače. Steampunk tema privlači širok raspon dobi, od mladih koji otkrivaju žanr do odraslih koji cijene retro estetiku.

# 4. Igranje

## Osnovne mehanike igre: Opis ključnih mehanizama koji definiraju igranje

3D Movement System - Igra koristi Mode7 renderiranje za stvaranje 3D perspektive u 2D okruženju. Igrač kontrolira zračni brod kroz WASD kretanje (naprijed/nazad/lijevo/desno) i strelice za rotaciju (lijevo/desno). Q/E tipke kontroliraju visinu leta (gore/dolje). Sistem omogućava fluidno kretanje kroz 3D prostor s glatkim prijelazima.

Weapon Progression System - 6 različitih tipova oružja koji se progresivno otključavaju kroz gameplay: Basic Laser (brz, slab), Heavy Cannon (spor, snažan), Rapid Fire (brz, srednje štete), Sniper Rifle (precizan, veliki domet), Shotgun (kratak domet, velika šteta), Plasma Gun (napredan, visoka šteta). Svako oružje ima jedinstvene karakteristike i vizualne efekte.

Auto-Fire Mechanic - Držanje Space tipke aktivira automatsko pucanje s trenutnim oružjem. Sistem uključuje fire rate kontrolu i cooldown mehanike. Različita oružja imaju različite fire rate-ove i projectile karakteristike.

Power-Up System - Dva tipa power-up-a koji se spawnaju nakon ubijanja neprijatelja: Damage Boost (duplira štetu na 20 sekundi) i Speed Boost (povećava fire rate na 15 sekundi). Power-upovi se prikazuju kao svjetleći objekti s jedinstvenim bojama i animacijama.

Collision Detection - Napredni sistem kolizija između projektila, neprijatelja i igrača. Različiti tipovi neprijatelja imaju različite HP vrijednosti i damage output. Boss neprijatelji imaju posebne kolizije i ne umiru od kontakta s igračem.
Progresija igre: Kako se napreduje kroz igru (nivoi, priča, itd.)

Wave-Based Progression - Igra se sastoji od 5 progresivno težih valova. Svaki val uključuje različite kombinacije neprijatelja i postavlja nove izazove. Wave 1-3: Osnovni neprijatelji s rastućom težinom. Wave 4: Mini-boss borba s posebnim mehanikama. Wave 5: Final boss borba s kompleksnim patternima.

Score-Based Weapon Unlocks - Oružja se otključavaju na osnovu XP bodova dobivenih ubijanjem neprijatelja. Različiti tipovi neprijatelja daju različite XP vrijednosti. Weapon unlock ekrani se prikazuju s 3-sekundnim freeze-om igre i detaljnim opisima.

Tutorial System - Multi-page tutorial koji objašnjava sve mehanike igre. Navigacija kroz SPACE tipku s animiranim elementima. Tutorial se automatski prikazuje na početku svake nove igre.

Difficulty Scaling - Svaki val uključuje više neprijatelja i kompleksnije patternove. Boss neprijatelji imaju progresivno više HP i naprednije mehanike. Enemy spawn rate se povećava kroz valove.

## Izazovi i nagrade: Vrste izazova i nagrada za igrača

Combat Challenges - Precizno pucanje na brze neprijatelje. Izbjegavanje boss projektila s kompleksnim patternima. Upravljanje više neprijatelja istovremeno. Timing challenge-ovi za power-up pickup.

Strategic Challenges - Upravljanje amunicijom i fire rate-ovima. Odabir optimalnog oružja za različite situacije. Positioning za maksimalnu efikasnost. Resource management s power-up-ovima.

Skill-Based Challenges - Precizno kretanje kroz 3D prostor. Dodging mehanike protiv boss napada. Multi-tasking između kretanja i pucanja. Reflex testovi protiv brzih neprijatelja.

Rewards System - XP bodovi za svaki ubijeni neprijatelj. Weapon unlocks za postignute score milestone-ove. Visual feedback za uspješne akcije (hit markers, damage numbers). Achievement sistem za posebna postignuća.
Progression Rewards - Novi oružja s jedinstvenim mehanikama. Povećanje difficulty-a za veći izazov. Unlock novih wave-ova i boss borbe. Access do kompletnog sadržaja igre.

Sučelje i korisničko iskustvo (UI/UX): Pregled sučelja i shema upravljanja
Main Menu Interface - Elegantni steampunk dizajn s animiranim elementima. Play, About, Exit opcije s hover efektima. Mute/unmute gumb za glazbu. Kontrolne instrukcije na dnu ekrana.

In-Game HUD - HP bar centriran na vrhu ekrana s vizualnim feedback-om. Wave brojač ispod HP bara. Score i unlocked weapons u gornjem lijevom kutu. Trenutno oružje i next unlock info u gornjem desnom kutu. Active power-ups prikazani lijevo.
Weapon Unlock Screens - 3-sekundni freeze s animiranim overlay-em. Detaljni opis oružja s fire rate informacijama. Key binding prikaz (1-6 tipke). Timer za countdown do nastavka igre.

Tutorial Interface - Multi-page sistem s animiranim naslovima. Step-by-step objašnjenja svih mehanika. Visual cues i highlight-ovi za važne elemente. Progress indikator za tutorial stranice.
Game Over/Victory Screens - Dramatični overlay s animiranim elementima. Final score i statistike prikazane. Restart opcija s R tipkom. Animirani okviri i pulse efekti.

Control Scheme - WASD: Kretanje (naprijed/nazad/lijevo/desno). Strelice: Rotacija (lijevo/desno). Q/E: Visina (gore/dolje). Space: Auto-fire. 1-6: Weapon switching. M: Mute glazbe. R: Restart. Escape: Exit.
Visual Feedback - Hit flash efekti za damage. Glow efekti za power-up-ove. Particle efekti za eksplozije. Screen shake za važne događaje. Color coding za različite tipove sadržaja.

# 5. Priča i okružje

## Narativ: Kratki pregled priče igre

Steampunk Airship Chronicles - Igra se odvija u alternativnoj verziji 19. stoljeća gdje je steampunk tehnologija napredovala do te mjere da su zračni brodovi postali primarni način transporta i ratovanja. Glavni protagonist je kapetan elite steampunk zračne flote koji se bori protiv tajanstvene organizacije "Iron Sky Brotherhood" koja pokušava dominirati nebom kroz seriju agresivnih napada na civilne zračne brodove.

Glavna priča - Kapetan prima hitnu poruku o napadu na trgovački konvoj i kreće u akciju. Kroz 5 progresivno težih valova, igrač se suočava s različitim tipovima neprijateljskih zračnih brodova, od jednostavnih scout brodova do masivnih dreadnought-a. Svaki val otkriva dio veće zavjere o tome kako Iron Sky Brotherhood planira kontrolirati sve zračne putove.

Klimaks - U finalnom valu, kapetan se suočava s "Sky Fortress" - ogromnim letećim zeplllinom koji služi kao glavna baza Brotherhood-a. Pobjeda u ovoj epičnoj borbi ne samo što spašava civilne brodove, već i otkriva planove Brotherhood-a za globalnu dominaciju nebom.

## Postavke svijeta: Opis svijeta igre

Steampunk Era - Svijet je alternativna verzija 19. stoljeća gdje je parna tehnologija evoluirala do nevjerojatnih razina. Zračni brodovi su postali standardni način transporta, trgovine i ratovanja. Gradovi su podignuti u oblake s steampunk arhitekturom koja kombinira viktorijanske elemente s naprednom parnom tehnologijom.

Nebeski pejzaž - Nebo je ispunjeno s brojnim zračnim brodovima, trgovačkim konvojima, i patrolnim jedinicama. Oblaci služe kao prirodne barijere i skrovišta. Atmosfera je dinamična s promjenjivim vremenskim uvjetima - od vedrih dana do olujnih frontova. Sunce i mjesec stvaraju dramatične svjetlosne efekte kroz oblačke slojeve.

Tehnološki napredak - Steampunk tehnologija uključuje napredne parne turbine, mehaničke zglobove, i revolucionarne sustave oružja. Zračni brodovi koriste kombinaciju parne energije i mehaničkih sustava za let. Oružja variraju od klasičnih topova do naprednih laser sustava i plazma generatora.

Politička situacija - Svijet je podijeljen između mirnih trgovačkih saveza i agresivnih militarističkih frakcija. Iron Sky Brotherhood predstavlja najveću prijetnju miru, koristeći naprednu tehnologiju za teroriziranje civilnih brodova i kontrolu zračnih putova.

## Likovi: Glavni likovi i njihove uloge u igri

Kapetan Alexander "Sky" Sterling - Glavni protagonist i kapetan elite steampunk zračne flote. Kontrolira se kroz zračni brod "Aetherwing" koji kombinira eleganciju viktorijanske ere s naprednom steampunk tehnologijom. Sterling je iskusan pilot s godinama iskustva u zaštiti civilnih brodova. Njegova misija je zaštititi mirne trgovačke putove od agresivnih napadača.

Iron Sky Brotherhood - Glavni antagonist organizacija koja pokušava dominirati nebom kroz teror i agresiju. Brotherhood koristi naprednu steampunk tehnologiju za kreiranje impresivne flote zračnih brodova. Njihovi piloti su fanatični i spremni žrtvovati sve za svoju ideologiju dominacije.

Scout Piloti - Mlađi piloti Brotherhood-a koji koriste male, brze zračne brodove za izviđanje i patroliranje. Iako manje opasni pojedinačno, predstavljaju prvu liniju obrane Brotherhood-a.

Patrolni Kapetani - Iskusniji piloti s srednjim zračnim brodovima opremljenim dodatnim naoružanjem. Koriste taktičke manevre i koordinirane napade.

Dreadnought Kapetani - Elite piloti Brotherhood-a koji kontroliraju masivne borbeno brodove. Ovi kapetani su fanatični i spremni na sve za svoju organizaciju.

Sky Fortress Admiral - Najviši vođa Brotherhood-a koji kontrolira ogromni leteći grad. Admiral je genijalni strateg koji je planirao globalnu dominaciju nebom kroz decenije. Finalni boss igre koji predstavlja najveći izazov za kapetana Sterling-a.

Civilni Trgovci - Mirni stanovnici steampunk svijeta koji koriste zračne brodove za trgovinu i transport. Oni su glavni razlog za Sterling-ovu misiju - zaštitu nevina od agresije Brotherhood-a.

# 6. Vizuali

## Vizualni stil: Opis vizualnog stila igre i umjetnička inspiracija

Steampunk Airship Combat - Igra kombinira retro-futuristički steampunk estetiku s klasičnim shoot 'em up mehanikama. Vizualni stil je inspiriran poznatim djelima steampunk redatelja, s elementima zračnih brodova iz 19. stoljeća. Koristi se Mode7 renderiranje za stvaranje 3D perspektive koji podsjeća na klasične SNES igrice poput "Pilotwings" i "F-Zero". Bojna paleta uključuje tople bakrene i brončane tonove, s kontrastnim plavim i bijelim oblačcima koji stvaraju atmosferičnu pozadinu. Parallax scrolling efekt s 6 slojeva oblačaka stvara dubinu i dinamiku, dok se koriste gradijenti i glow efekti za stvaranje steampunk atmosfere.

## Dizajn likova: Konceptualna umjetnost i opisi glavnih likova

Glavni protagonist - Airship Captain - Kontrolira se kroz zrakoplov koji kombinira elemente klasičnog zračnog broda s steampunk tehnologijom. Brod ima metalni trup s bakrenim detaljima, parne turbine na stranama, i elegantne krila s mehaničkim zglobovima. Na vrhu se nalazi pilotska kabina s velikim prozorima i instrumentima. Brod je opremljen s 6 različitih tipova oružja koji se progresivno otključavaju: od osnovnog lasera do napredne plazma puške. Svako oružje ima jedinstveni vizualni stil i boju projektila.

Neprijatelji - Enemy Fleet - 5 različitih tipova neprijateljskih zračnih brodova, svaki s jedinstvenim dizajnom. Tip 1 su mali brzi scout brodovi s jednostavnim metalnim trupom. Tip 2 su srednji patrolni brodovi s dodatnim naoružanjem. Tip 3 su teški borbeni brodovi s više turbina i oklopom. Tip 4 (Mini Boss) je ogroman dreadnought s više topova i impresivnim dimenzijama. Tip 5 (Final Boss) je masivni leteći zepellin s brojnim tornjevima, topovima i steampunk arhitekturom.

## Dizajni okružja: Konceptualna umjetnost i opisi okružja igre

Nebeski pejzaž - Igra se odvija u beskrajnom nebeskom prostoru s Mode7 renderiranim 3D perspektivom. Pozadina koristi gradijent od svjetloplavog do tamnoplavog za stvaranje atmosfere. Zemlja se vidi kao daleki horizont s steampunk gradovima, tvornicama i parnim tornjevima koji ispuštaju dim. Nebo je ispunjeno s 128 oblačaka raspoređenih u 6 slojeva s naprednim parallax efektom. Oblačke variraju od bijelih do plavkastih tonova, s glow efektima i sparkle animacijama. Dalji slojevi su plavkasti i prozirni, dok su bliski slojevi topli žuti s sunčanim efektima. Cijeli okružje stvara osjećaj leta kroz steampunk svemir s dinamičnim vremenskim uvjetima i atmosferičnim svjetlosnim efektima.

# 7. Zvuk i glazba

## Zvučni efekti: Pregled zvučnih efekata u igri

Borbeni zvukovi - Igra uključuje opsežnu kolekciju zvučnih efekata za sve akcije. Pucanje oružja ima jedinstven zvukov. Projektili neprijatelja imaju različit zvuk ovisno o tipu - boss projektili imaju duboke "thud" zvukove. Sudari s neprijateljima proizvode metalne "clang" zvukove, dok sudari s bossovima stvaraju snažne "crash" efekte. Power-upovi imaju magične "ding" zvukove, a weapon unlockovi spektakularne "fanfare" zvukove. UI interakcije koriste retro "boop" zvukove za navigaciju kroz menu.

Atmosferski zvukovi - Tutorial ima posebne "tutorial" zvukove za navigaciju kroz stranice. Auto-fire aktivacija ima "auto_shoot" zvuk koji označava promjenu moda. Enemy death zvukovi variraju od običnih neprijatelja do bossova - boss smrt ima dramatičan "boss_death" zvuk. Player hit zvukovi su "player_hit" efekti koji signaliziraju oštećenje. Victory i game over imaju emotivne zvukove - victory s "victory" fanfare, a game over s melankoličnim "game_over" zvukom.

## Glazba: Opis stila glazbe i tema

Background glazba - Menu glazba je atmosferična steampunk kompozicija koja kombinira klasične instrumente s retro elektroničkim elementima. Koristi se organske melodije, metalne udaraljke koje podsjećaju na parne strojeve, i sintesajzere koji stvaraju futuristički osjećaj. Glazba je u loop modu s glatkim prijelazima i varira od mirnih do intenzivnih sekcija. Glasnoća je postavljena na 50% s mogućnošću mute/unmute kroz UI.

Gameplay glazba - Tijekom igre pušta se dinamična akcijska glazba koja se pokreće nakon tutoriala. Glazba je brža i intenzivnija od menu glazbe, s naglaskom na ritam i tempo koji prati akciju. Koristi se slična steampunk paleta instrumenata ali s većim naglaskom na udaraljke i bas linije. Glazba se automatski zaustavlja kada igrač umre ili pobijedi, s glatkim prijelazima između stanja. Glasnoća je postavljena na 20% za neometanje gameplay zvukova, s mogućnošću mute kroz M tipku tijekom igre.

# 8. Tehnički opis

## Stroj igre: Stroj igre korišten za razvoj

Razvojno okruženje - Igra je razvijena koristeći Python 3.13.0 kao glavni programski jezik. Pygame 2.6.1 korišten je kao glavna biblioteka za game development, omogućavajući cross-platform podršku i jednostavan pristup grafičkim, audio i input sustavima. NumPy biblioteka korištena je za matematičke operacije, posebno za Mode7 renderiranje i parallax efekte. Numba biblioteka implementirana je za optimizaciju performansi kritičnih dijelova koda. PyInstaller 6.15.0 korišten je za kreiranje standalone .exe datoteke. Razvoj je obavljen na Windows 11 sustavu s Visual Studio Code kao IDE-om. Git verzioniranje korišteno je za upravljanje kodom kroz GitHub platformu.

Arhitektura - Igra koristi objektno-orijentiranu arhitekturu s glavnim klasama: App (glavna aplikacija), Game (game logic), Mode7 (3D renderiranje), Enemy (neprijatelji), Weapon (oružja), Projectile (projektili), PowerUp (power-upovi). Modularni dizajn omogućava lako održavanje i proširivanje funkcionalnosti. Event-driven sustav koristi se za input handling, dok se game loop koristi za update i render cikluse. Asset management sustav automatski učitava teksture i zvukove iz odgovarajućih direktorija.

## Platforme: Platforme na kojima će igra biti objavljena

Primarna platforma - Windows PC (Windows 10/11) kao glavna platforma za distribuciju. Igra je optimizirana za desktop računala s podrškom za fullscreen i windowed modove. Standalone .exe datoteka omogućava jednostavnu instalaciju bez potrebe za Python interpreterom ili dodatnim bibliotekama.
Potencijalne buduće platforme - Linux podrška moguća je kroz Pygame cross-platform kompatibilnost. macOS verzija moguća je s minimalnim modifikacijama koda. Mobile platforme (Android/iOS) zahtijevale bi značajne promjene u UI/UX dizajnu i kontrolama. Web verzija moguća je kroz Pygame-web ili slične biblioteke za browser deployment.

Distribucija - Igra je spremna za distribuciju na platformama poput itch.io, Steam (nakon Greenlight procesa), ili direktno kroz vlastiti website. ZIP arhiva sadrži sve potrebne datoteke za pokretanje na Windows sustavima.
Sustavski zahtjevi (ako je primjenjivo): strojna oprema, programska oprema, mnežna oprema itd.

Minimalni zahtjevi - Windows 10 ili noviji operacijski sustav. Intel Core i3 ili AMD ekvivalent procesor. 4 GB RAM memorije. 100 MB slobodnog prostora na disku. DirectX 11 kompatibilna grafička kartica s 1 GB VRAM-a. Zvučna kartica s podrškom za DirectSound. 1280x720 minimalna rezolucija ekrana.
Preporučeni zahtjevi - Windows 11 operacijski sustav. Intel Core i5 ili AMD Ryzen 5 procesor. 8 GB RAM memorije. 200 MB slobodnog prostora na disku. DirectX 12 kompatibilna grafička kartica s 2 GB VRAM-a. Zvučna kartica s podrškom za surround sound. 1920x1080 ili viša rezolucija ekrana. SSD disk za brže učitavanje.

Programska oprema - Nema potrebe za dodatnim programima jer je igra standalone .exe aplikacija. Windows Media Foundation za audio podršku (standardno uključeno u Windows). DirectX runtime (automatski instaliran s Windows-om). Nema potrebe za internet vezom osim za eventualne update-ove ili online features u budućnosti.
Kontrole - Podrška za standardnu QWERTY tipkovnicu s WASD kretanjem, strelicama za rotaciju, Space za pucanje, brojevi 1-6 za promjenu oružja, M za mute, R za restart, Escape za izlaz. Miš podrška za menu navigaciju. Gamepad podrška moguća je kroz Pygame joystick modul.

# 9. Plan razvoja

# Ključne točke: Ključne točke razvoja i njihovi očekivani datumi dovršetka

Faza 1: Osnovni razvoj (Tjedan 1-2) - Implementacija osnovne Mode7 renderiranje sustava i pygame inicijalizacije. Kreiranje osnovnih game loop-ova i input handling sustava. Dovršeno: Osnovni sustav renderiranja i kontrole.
Faza 2: Gameplay mehanike (Tjedan 3-4) - Implementacija sustava neprijatelja, projektila i kolizija. Razvoj weapon sustava s 6 različitih tipova oružja. Dovršeno: Kompletan gameplay sustav s weapon progression.
Faza 3: UI/UX dizajn (Tjedan 5-6) - Kreiranje menu sustava, HUD-a i tutorial ekrana. Implementacija wave sustava s 5 valova i boss borbe. Dovršeno: Kompletan UI sustav i tutorial.
Faza 4: Audio i vizualni efekti (Tjedan 7-8) - Integracija zvukova i glazbe. Implementacija parallax oblačaka i vizualnih efekata. Dovršeno: Kompletan audio sustav i napredni vizualni efekti.
Faza 5: Optimizacija i testiranje (Tjedan 9-10) - Debugging, optimizacija performansi i bug fixes. Testiranje na različitim konfiguracijama. Dovršeno: Stabilna verzija igre.
Faza 6: Distribucija (Tjedan 11-12) - Kreiranje .exe datoteke, dokumentacije i priprema za objavu. Upload na platforme za distribuciju. Dovršeno: Igra spremna za objavu.

## Pregled proračuna: Gruba procjena budžeta, uključujući softver, hardver i troškove rada

Softver troškovi - Python 3.13.0: besplatan (open source). Pygame 2.6.1: besplatan (open source). NumPy i Numba: besplatan (open source). Visual Studio Code: besplatan. PyInstaller: besplatan. Git i GitHub: besplatan. Ukupno softver troškovi: 0 EUR.
Hardver troškovi - Razvojno računalo (Windows 11): 800-1200 EUR (već posjedovano). Testiranje na različitim konfiguracijama: 0 EUR (korištenje postojećih uređaja). Backup storage: 50 EUR (external HDD). Ukupno hardver troškovi: 50 EUR.
Troškovi rada - Razvoj igre: 80-120 sati rada. Ako se računa po 15 EUR/sat: 1200-1800 EUR. Testiranje i debugging: 20-30 sati rada: 300-450 EUR. Dokumentacija i priprema za objavu: 10-15 sati rada: 150-225 EUR. Ukupno troškovi rada: 1650-2475 EUR.
Dodatni troškovi - Asset kreiranje (ako se koriste plaćeni): 200-500 EUR. Marketing i promocija: 100-300 EUR. Platform fees (Steam, itch.io): 50-200 EUR. Ukupno dodatni troškovi: 350-1000 EUR.
UKUPNO PRORAČUN: 2050-3525 EUR

## Analiza rizika: Potencijalni rizici i strategije ublažavanja

Tehnički rizici - Rizik: Pygame kompatibilnost s novim Python verzijama. Ublažavanje: Korištenje stabilnih verzija biblioteka i redovito testiranje. Rizik: Performanse na slabijim računalima. Ublažavanje: Optimizacija koda, testiranje na minimalnim konfiguracijama, opcije za smanjenje kvalitete.
Platform rizici - Rizik: Windows update-ovi koji mogu utjecati na kompatibilnost. Ublažavanje: Testiranje na različitim Windows verzijama, redoviti update-ovi igre. Rizik: Antivirus false positive za .exe datoteke. Ublažavanje: Digitalno potpisivanje, komunikacija s antivirus kompanijama.
Tržišni rizici - Rizik: Niska zainteresiranost za steampunk žanr. Ublažavanje: Fokus na kvalitetu igre, jedinstveni vizualni stil, targetiranje specifične publike. Rizik: Konkurencija s većim studijima. Ublažavanje: Niche positioning, jedinstveni gameplay elementi, community building.
Financijski rizici - Rizik: Niska prodaja i povrat investicije. Ublažavanje: Besplatna distribucija na itch.io, freemium model, merchandise. Rizik: Neočekivani troškovi razvoja. Ublažavanje: Konzervativan proračun, prioritizacija funkcionalnosti, iterativni razvoj.
Vremenski rizici - Rizik: Kašnjenje u razvoju zbog tehničkih problema. Ublažavanje: Realistični timeline, buffer vrijeme, prioritizacija core funkcionalnosti. Rizik: Scope creep i dodavanje nepotrebnih features. Ublažavanje: Jasno definiran MVP, feature freeze datumi, fokus na core gameplay.

# 10. Marketing i monetizacija

## Marketinška strategija: Kako planirate promovirati svoju igru

Digitalne platforme - Primarna distribucija kroz itch.io platformu s besplatnim download-om i opcionalnim "pay-what-you-want" modelom. Steam objava nakon Greenlight procesa s fokusom na steampunk i retro gaming zajednice. Reddit promocija na r/steampunk, r/indiegaming, r/pygame i r/gamedev subredditima. Discord serveri za steampunk i indie gaming zajednice.
Social media strategija - YouTube gameplay video s fokusom na jedinstvene vizualne efekte i parallax animacije. TikTok kratki video zapisi s gameplay highlights i development procesom. Twitter/X thread ovoji o tehničkim aspektima Mode7 renderiranja i pygame development. Instagram story highlights s screenshot-ovima i development progress.

Content marketing - Blog post o tehničkim izazovima Mode7 implementacije. Tutorial video o pygame game development procesu. Devlog serija na YouTube dokumentirajući razvoj od početka do kraja. Guest post na gamedev blogovima o steampunk estetici u indie igricama.
Community engagement - Aktivno sudjelovanje u pygame i gamedev Discord serverima. Feedback sesije s beta testerima iz steampunk zajednice. AMA (Ask Me Anything) sesije na Reddit-u o development procesu. Collaboration s steampunk umjetnicima i content creator-ima.

Influencer outreach - Kontaktiranje steampunk i retro gaming YouTuber-a za review-ove. Slanje press kit-a indie gaming blogovima i portalima. Partnerstvo s steampunk cosplay i art community-ima. Collaboration s gaming podcast-ovima koji se fokusiraju na indie igrice.
Strategija monetizacije: Kako će igra generirati prihod (npr., cijena kupnje, kupnje unutar aplikacije, oglasi)

Freemium model - Besplatna osnovna verzija igre s 3 wave-a dostupna za sve korisnike. Premium verzija s punim sadržajem (5 wave-a, svi weaponi, boss borbe) za 4.99 EUR. Deluxe verzija s dodatnim sadržajem (soundtrack, concept art, developer commentary) za 9.99 EUR.

Pay-what-you-want model - Na itch.io platformi omogućiti korisnicima da plate koliko žele (minimum 0 EUR). Sugerirana cijena 2.99 EUR s opcijom za više. Posebni bonus content za korisnike koji plate više od sugerirane cijene (exclusive skins, bonus levels).

DLC i dodatni sadržaj - "Steampunk Arsenal" DLC s dodatnim 3 weapon tipa za 1.99 EUR. "Sky Pirates" DLC s novim enemy tipovima i boss borbe za 2.99 EUR. "Atmospheric Skies" DLC s novim parallax efekti i weather sistemom za 1.49 EUR.
Merchandise i fizički sadržaj - Digitalni soundtrack album za 2.99 EUR. Concept art book kao PDF za 3.99 EUR. Fizički poster s steampunk airship dizajnom za 9.99 EUR. T-shirt s igračkim logo-om za 19.99 EUR.

Subscription model - Premium membership za 2.99 EUR/mjesečno s ekskluzivnim sadržajem. Early access na nove DLC-ove. Exclusive developer insights i behind-the-scenes content. Priority support i feedback kanale.

Ad-based monetizacija - Opcionalni banner oglasi u menu ekranu (samo u besplatnoj verziji). Non-intrusive oglasi između wave-ova (može se preskočiti). Sponsored content integration s steampunk brandovima. Affiliate marketing s gaming hardware kompanijama.
Crowdfunding - Kickstarter kampanja za "Steampunk Airship Chronicles" - proširenu verziju igre. Indiegogo kampanja za fizički merchandise i collector's edition. Patreon stranica za monthly development updates i exclusive content.

Licensing i partnerships - Licenciranje steampunk estetike za merchandise proizvođačima. Partnership s steampunk convention-ima za live demo-ove. Collaboration s steampunk cosplay community-ima. Educational licensing za game development kurseve.

11. Dodaci

Reference: Inspiracija iz klasičnih shoot 'em up igara (R-Type, Ikaruga), i steampunk estetike.

Izvori i licence: Grafika i zvuk – vlastiti ili CC0/CC-BY izvori.

Rječnik:

Shoot 'em up – arkadni žanr s fokusom na pucanje i izbjegavanje.

Mode7 – vizualna tehnika za simulaciju pseudo-3D prostora.

Dnevnik promjena:

v1.0 – Prva verzija GDD-a (24.08.2025).