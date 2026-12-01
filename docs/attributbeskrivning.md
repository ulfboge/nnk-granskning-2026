# Attributbeskrivning / kodlista — LstD NNK Granskning

*Länsstyrelsen i Södermanlands län · Naturskyddsenheten · NNK 2026*

**Version:** 1.28 · 2026-12-01 (Grupp 3: avgränsning av kod 6 *Annan negativ påverkan*). 1.27 · 2026-11-27 (Del C: nytt avsnitt *Laser på sjöytor*, fyra fält `lim_laser_*`). 1.26 · 2026-11-26 (Del A: nytt fält *Livsmiljötypen styrkt?*, `lmt_styrkt`; *Behöver livsmiljötypen justeras?* räknas fram ur det; Del C: `r7f_typ`; Del D: överföringen). 1.25 · 2026-11-20 (Kommentar i grupp 1: typiska arter styrker inte typen ensamma, nytt exempel). 1.24 · 2026-11-20 (Kommentar i grupp 1: plan utan angivet inventeringsår). 1.23 · 2026-11-20 (Kommentar i grupp 1: typ och gräns, underlagets år i stället för planens, exempel). 1.22 · 2026-11-17 (nytt fält Livsmiljötypen ingår i bevarandeplanen, `bevarandeplan_lmt`). 1.21 · 2026-11-17 (Förändringsorsak, förslag: 1 Rättning gäller även vid Okänt). 1.20 · 2026-11-16 (Grupp 3: när fältbesök och när fältinventering). 1.19 · 2026-11-16 (Del A: formulärets fält- och gruppnamn i alla fyra grupper, t.ex. *Behöver livsmiljötypen justeras?*, *Kommentar - kontrollbehov*, grupp 4 *Granskning*). 1.18 · 2026-11-16 (Del A: Förändringsorsak, förslag flyttad från grupp 1 till grupp 4, eftersom den gäller hela ytan och sätts när grupp 1 och 2 är klara). 1.17 · 2026-11-04 (Del A: Förändringsorsak, förslag lämnas tomt när tillståndet blir Okänt). 1.16 · 2026-11-04 (Del om skydd: skötselområde per yta). 1.15 · 2026-11-04 (Del om skydd: reservatets namn, länkar, skötselplan och syften). 1.14 · 2026-11-03 (Grupp 3: kod 7 *Livsmiljötyp* i Vad ska kontrolleras, på Karins önskemål). 1.13 · 2026-11-03 (Del D: datumregeln för `condition_date` enligt Handledning NNK 1.1). 1.12 · 2026-11-03 (Del C: typiska och karakteristiska arter de senaste fem åren, `*_5ar`; naturreservatets beslutsår och förvaltare; TUVA-hävdstatus utan andel). 1.11 · 2026-10-23 (Grupp 2: *Kommentar – Tillstånd* används även för förklaringar till avvikande underlag, t.ex. översvämningsår). 1.10 · 2026-10-20 (Del C: nytt avsnitt *LIFE-projektens åtgärder*, fyra fält `life_*`). 1.9 · 2026-10-20 (Del A och D: tomt *Livsmiljötyp, behov av justering* räknas som 1 när ytan är granskad; Del C: naturvårdsbränning i SkötselDOS, `skdos_brand_*`). 1.8 · 2026-10-19 (Del A: Tillstånd, procentfälten, Kommentar – Tillstånd och Metod för kontroll uppdaterade efter NNK:s nya tillståndsfält; Del C: SkötselDOS-tröskeln gäller varje åtgärd för sig). 1.7 · 2026-10-16 (ny Del D: NNK:s nya tillståndsfält och hur granskningsfälten översätts). 1.6 · 2026-10-08 (Skogsstyrelsens register, VISS och R7-förslaget i Del C). 1.5 · 2026-10-02 (samlingsfälten `tuva_negativ` och `fv_forsamring` för webbGIS-filtren). 1.4 · 2026-10-01 (SkötselDOS- och uppföljningsfälten i Del C). 1.3 · 2026-09-30 (laser- och dikesfälten i Del C). 1.2 · 2026-09-30 (TUVA-fälten i Del C). 1.1 · 2026-09-25 (ny Del C: datering och länets stödfält)  
**Hör ihop med:** `docs/webbgis-publicering.html` (Del 6, knappen "Kodlista/attributbeskrivning")  
**Källor:** blankett_forvaltarkunskap_nnk.xlsx (Kodlistor-fliken), KartLits-mallens ArcGIS-domäner, Beskrivning_NNK_koder.pdf (NV PM NV-08177-15), Handledning NNK version 1.1 (2026-11-02)

Slå upp vad ett granskningsfält eller en kod betyder utan att lämna webbGIS:et. Del A är fälten du själv fyller i. Del B är NV:s egna, skrivskyddade källfält som visas i popupen. Del C är dateringsfälten och de stödfält som länets egen pipeline lägger till. Del D är NNK:s nya tillståndsfält, som granskningen till sist förs över till.

---

## Del A · Granskningsfälten (det du fyller i)

### Grupp 1 · Livsmiljötyp och utbredning

**Livsmiljötypen styrkt?** *(länets eget fält `lmt_styrkt`, sedan 2026-11-26; förs inte över till NNK eller KartLits)*  
Svara först i gruppen. Säger uttryckligen om typen håller och vad som stöder den. Förifylls inte; R7:s förslag står i popupen (*Livsmiljötypen styrkt? (förslag)*). Skriv i *Kommentar* vilket underlag och vilket år.

| Kod | Klartext | Betyder | Justering blir |
|---|---|---|---|
| 1 | Ja, nyare underlag | TUVA, fältprotokoll, inventering eller bevarandeplan som anger sitt underlag, nyare än karteringen | 1 |
| 2 | Ja, egen prövning | Typen håller i IR-ortot och annat du kontrollerat, men inget nyare fältunderlag finns | 1 |
| 3 | Delvis, bara karteringens eget underlag | Äldre TUVA med samma typ (gammalt fältstöd). Ytan behålls som livsmiljötyp, tillståndet är okänt | 1 |
| 4 | Nej, ej styrkt | Något talar emot typen (t.ex. gran i IR-ortot, åker i blocken). Saknas bara nyare underlag behålls typen (FAQ 22): välj 2 | 4 |
| 5 | Nej, annan livsmiljötyp | Ange typen i *Förslag livsmiljötyp 1* | 2 |

**Behöver livsmiljötypen justeras?** *(i NNK: Livsmiljötyp, behov av justering)*  
Sedan 2026-11-26 räknas fältet fram i formuläret ur *Livsmiljötypen styrkt?* (tabellen ovan) och är skrivskyddat där. Är *Livsmiljötypen styrkt?* tomt står värdet kvar, så ytor granskade tidigare ändras inte. Igenväxning pga utebliven skötsel ändrar inte typen (sätt Tillstånd = Icke gott). Ett tomt fält räknas som *1 Inget behov av justering* när Granskat = Ja (beslut 2026-10-20). Fältet har inget förvalt värde, så att en granskad yta går att skilja från en ogranskad.

| Kod | Klartext |
|---|---|
| 1 | Inget behov av justering |
| 2 | Ändring till annan livsmiljötyp |
| 3 | Ändring till utvecklingsmark |
| 4 | Osäker – kan ej bedöma om livsmiljötyp eller inte |
| 5 | Obestämd – kan ej bedöma vilken livsmiljötyp |

**Behöver utbredningen justeras?** *(i NNK: Utbredning, behov av justering)*  
Ändra bara om gränsen är fel och avvikelsen är minst lika stor som minsta karteringsenhet.

| Kod | Klartext |
|---|---|
| 1 | Inget behov av justering |
| 2 | Yttergränser, kvalitetsförbättring |
| 3 | Yttergränser, ändrad utbredning |
| 4 | Behov av att dela upp ytan, flera livsmiljötyper |

**Förslag livsmiljötyp 1**  
Förstahandsförslag på rätt livsmiljötyp, vid fel klassificering. Koderna är samma kodutrymme som NV:s naturtypskoder — se tabellen längre ned.

**Förslag livsmiljötyp 2**  
Andrahandsförslag, om osäker mellan flera typer.

**Förslag livsmiljötyp 3**  
Tredjehandsförslag, om osäker mellan flera typer.

**Kommentar**  
Skriv även när typen stämmer. Vad stöder typen och gränsen? Ange underlag och år för själva inventeringen (inte året planen fastställdes) och om det är nyare än karteringen. Ex: TUVA 2021, typiska arter 2024; bevarandeplan 2016, inventering 1999. Gränsen ej prövad. Gäller både typ och utbredning. Fynd av typiska arter i Artportalen är slumpvisa och styrker inte typen ensamma, bara tillsammans med ett annat underlag. Bevarandeplanens år är året den fastställdes; det som räknas är året för inventeringen planen bygger på. Anger planen ingen inventering, skriv "inventeringsår anges ej". En sådan plan är inget nytt underlag: den ger ingen grund för att ändra typ eller utbredning, och bekräftar dem inte heller. Skiljer den sig från NNK noteras det som avvikelse, inte som ändring.

### Grupp 2 · Tillstånd

**Tillstånd**  
Gott = bra skick. Icke gott = igenvuxen/behöver restaurering, även vid utebliven skötsel. Okänt = kan inte bedömas — ange skälet i kommentaren. Blandat = ange andelar i procentfälten (ska bli 100 %). Lämna tomt om naturtypsstatusen ska stå kvar (R7: *Ej omprövad*). Hur värdena förs över till NNK står i Del D.

| Kod | Klartext |
|---|---|
| 1 | Gott |
| 2 | Icke gott |
| 3 | Okänt – kan ej bedöma |
| 4 | Blandat – se andelar |

**Gott tillstånd (%)**  
Fyll bara i vid 4 Blandat. Gott eller Icke gott blir 100 % vid överföringen till NNK (Del D). Summan av de tre procentfälten ska bli 100.

**Ej gott tillstånd (%)**  
Fyll bara i vid 4 Blandat. Andel av ytan i icke gott tillstånd. Summan av de tre procentfälten ska bli 100.

**Osäkert tillstånd (%)**  
Fyll bara i vid 4 Blandat. Motsvarar NNK:s *Okänt tillstånd (%)*, som NNK räknar fram som resten (100 − gott − inte gott).

**Kommentar** *(grupp 2, fältet kommentar_tillstand)*  
Förs till NNK:s `condition_comment`, högst 255 tecken. Skriv delregel, utfall och underlag med år, t.ex. "R7A fullgod – skiften Ja 2015–2025, orto 2023, TUVA 2021". Vid osäkerhet: skriv vad som saknas i stället för att gissa.

Hit hör också förklaringar till varför ett underlag ser sämre ut än tillståndet är, när du har sett orsaken. Exempel: en strandäng eller fuktäng har varit översvämmad vissa år, så skiftena saknar hävd just de åren – återkommande översvämning hör till typens funktion och är inte upphörd hävd. Skriv kort: *"R7A gott – luckor i skiften 2019–2020 = översvämning (orto 2020), hävd obruten i övrigt 2015–2025"*. Är orsaken osäker hör den i stället till *Vad ska kontrolleras* (3 Hävd eller 4 Funktioner) med en motivering. Gäller den typen eller utbredningen: *Kommentar – livsmiljötyp och utbredning*.

### Grupp 3 · Kontroll och metod

**Vad ska kontrolleras 1–3**  
Vad som bör kontrolleras/inventeras inför 2027: typiska arter, strukturer, hävd, funktioner, morfologi, annan negativ påverkan eller livsmiljötypen själv.

| Kod | Klartext |
|---|---|
| 1 | Typiska och karakteristiska arter |
| 2 | Strukturer |
| 3 | Hävd |
| 4 | Funktioner (hydrologi, störningar) |
| 5 | Morfologi (jordart, formationer) |
| 6 | Annan negativ påverkan – ingrepp eller tillförsel som inte är brist på hävd (3) eller ändrad hydrologi (4): exploatering, bebyggelse, täkt, slitage och tramp, gödsling/kvävenedfall, främmande arter. På hällmark som inte är hävdberoende (8230, 8232) räknas igenväxning hit. Skriv vilken påverkan i *Kommentar - kontrollbehov*. Länets avgränsning 2026-12-01, NV har ingen definition. |
| 7 | Livsmiljötyp (typ eller utbredning) – egen kod sedan 2026-11-03, finns inte i KartLits-mallen. Använd när det är osäkert om ytan är rätt livsmiljötyp eller har rätt gräns, och skriv vad i *Kommentar – Vad ska kontrolleras*. |

**Kommentar - kontrollbehov**  
Motivera varför just detta bör kontrolleras.

**Metod för kontroll**  
Framåtsyftande — vilken metod BÖR användas 2027 (fältbesök, fältinventering, skrivbord, annan), inte hur du gjort hittills. **Fältbesök** när frågan går att besvara genom att titta: hävd, igenväxning, annan påverkan, typ och gräns (ger karteringsstatus 3 Besökt i fält). **Fältinventering** när arter eller strukturer måste räknas eller mätas enligt NV:s metod för basinventering eller uppföljning, t.ex. typiska arter i provytor, död ved, rikkärrens kärlväxter eller fasta provytor (ger 4 Inventerad i fält och kan ge *1 Fullständig undersökning* i NNK). Fältinventering kostar mer – välj den för utpekade och sällsynta typer, ytor där gott och icke gott står och väger, och ytor som ingår i uppföljning. Fältet förs inte till NNK:s *Metod tillstånd*; den sätts vid överföringen (Del D).

| Kod | Klartext |
|---|---|
| 1 | Fältbesök |
| 2 | Fältinventering (standardiserad metodik) |
| 3 | Skrivbord / Granska mot andra underlag |
| 4 | Annan metod |

**Kommentar - Metod**  
Kompletterande info om vald metod, t.ex. varför fältinventering behövs.

### Grupp 4 · Granskning

**Förändringsorsak, förslag** *(tillagd 2026-09-22, flyttad från grupp 1 till grupp 4 2026-11-16)*  
Granskarens eget förslag till varför bedömningen ändras. Gäller hela ytan och fylls i sist, när grupp 1 och 2 är klara: kod 1 Rättning av felaktig kartering när livsmiljötypen eller gränsen var fel (grupp 1), annars utifrån tillståndet i grupp 2. Fylls i när granskningen ger ett tillstånd (Gott, Icke gott eller Blandat), även när en befintlig naturtypsstatus bekräftas med nyare underlag. Lämnas tomt när tillståndet blir Okänt eller naturtypsstatusen står kvar, eftersom inget då kompletteras – utom när typen eller gränsen har rättats i grupp 1: då gäller kod 1 Rättning även om tillståndet är Okänt. Skild från det skrivskyddade käll­fältet Förändringsorsak i Del B, som visar NV:s NUVARANDE registrerade värde. Samma tre koder, samma domän (NV_NNK_Förändringsorsak) — se Del B nedan för kodlistan. Nästan alltid kod 3 Komplettering (R2-regeln, se `metodik.html` avsnitt 5): kunskapen fanns, den var bara inte registrerad. Kod 2 Faktisk förändring bara vid en verklig, daterad förändring på marken.

**Granskat?**  
Ja = färdiggranskad, fälten ovan ifyllda. Påbörjat = delresultat. Nej = standardläge för ogranskade objekt.

| Kod | Klartext |
|---|---|
| 1 | Ja |
| 2 | Nej |
| 3 | Påbörjat |

**NNK-kommentar** *(skrivskyddad)*  
NV:s egen kommentar till ytan i NNK, samma som källfältet i Del B. Visas i grupp 4 som stöd och kan inte ändras. Granskarens egna kommentarer skrivs i grupp 1 och 2.

---

## Del B · NV:s ursprungsfält (skrivskyddade källfält)

Lämna dessa orörda — det är bara mallens granskningsfält i Del A som ska ändras (lathunden: "Vad kan vi ändra på?").

### Naturtyp / Livsmiljötyp 1–3 / Malnaturtyp 1–3
NV:s egen kod för livsmiljötyp/naturtyp (Beskrivning_NNK_koder.pdf, NV PM NV-08177-15). Samma kodutrymme används i granskningsfälten Livsmiljötyp 1–3 när ni föreslår en annan typ.

*(247 koder — sök i webbläsaren med Ctrl+F, eller använd sökrutan på HTML-sidan.)*

| Kod | Klartext |
|---|---|
| 0 | Ospecificerad kod (0) |
| 109 | Dike/uträtat vattendrag |
| 120 | Alpina vattendrag, < 3 m |
| 121 | Alpina vattendrag, 3-6 m |
| 122 | Alpina vattendrag, vattenfall < 3 m |
| 123 | Alpina vattendrag, vattenfall 3-6 m |
| 124 | Alpina vattendrag, fors < 3 m |
| 125 | Alpina vattendrag, fors 3-6 m |
| 126 | Mindre vattendrag, < 3 m |
| 127 | Mindre vattendrag, 3-6 m |
| 128 | Mindre vattendrag, vattenfall < 3 m |
| 129 | Mindre vattendrag, vattenfall 3-6 m |
| 130 | Mindre vattendrag, fors < 3 m |
| 131 | Mindre vattendrag, fors 3-6 m |
| 132 | Mindre vattendrag, sten- och blockrika partier < 3m |
| 133 | Mindre vattendrag, sten- och blockrika partier 3-6 m |
| 134 | Mindre vattendrag, sten- och blockrika forssträckor < 3 m |
| 135 | Mindre vattendrag, sten- och blockrika forssträckor 3-6 m |
| 1000 | Marint vatten |
| 1110 | Sublittorala sandbankar |
| 1117 | Sublittorala sandbankar - Med dominans av ålgräs/marina |
| 1118 | Sublittorala sandbankar - Med dominans av makroalgsvegetation |
| 1119 | Sublittorala sandbankar - Fri från vegetation |
| 1130 | Estuarier |
| 1137 | Estuarier - Med dominans av ålgräs/marina kärlväxter |
| 1138 | Estuarier - Med dominans av makroalgsvegetation |
| 1139 | Estuarier - Fri från vegetation |
| 1140 | Blottade ler- och sandbottnar |
| 1147 | Blottade ler- och sandbottnar - Med dominans av ålgräs/marina |
| 1150 | Laguner |
| 1152 | Laguner - Lagunartade vikar |
| 1153 | Laguner - Flada på landhöjningskust |
| 1154 | Laguner - Glo eller gloflada på landhöjningskust |
| 1157 | Laguner - Med dominans av ålgräs/marina kärlväxter |
| 1158 | Laguner - Med dominans av makroalgsvegetation |
| 1160 | Vikar och sund |
| 1167 | Vikar och sund - Med dominans av ålgräs/marina kärlväxter |
| 1168 | Vikar och sund - Med dominans av makroalgsvegetation |
| 1169 | Vikar och sund - Fri från vegetation |
| 1170 | Rev |
| 1171 | Rev - Biogent rev, mussel eller ostronbank |
| 1172 | Rev - Biogent rev, korallogent (ögonkorall) |
| 1173 | Rev - Biogent rev, krusta (kalkalgskrusta/märlbäddsbotten) |
| 1174 | Rev - Geogent rev 0-30 meter (berg/blocksubstrat) |
| 1175 | Rev - Geogent rev > 30 meter (berg/blocksubstrat) |
| 1177 | Rev - Med dominans av ålgräs/marina kärlväxter |
| 1178 | Rev - Med dominans av makroalgsvegetation |
| 1180 | Submarina strukturer orsakade av utläckande gas |
| 1181 | Submarina strukturer orsakade av utläckande gas - Bubbelrev |
| 1182 | Submarina strukturer orsakade av utläckande gas - |
| 1210 | Driftvallar |
| 1220 | Sten- och grusvallar |
| 1230 | Havsklippor |
| 1231 | Havsklippor - Kalkrika klippor |
| 1232 | Havsklippor - Silikatrika klippor |
| 1310 | Glasörtsstränder |
| 1330 | Salta strandängar |
| 1610 | Åsöar i Östersjön |
| 1620 | Skär i Östersjön (endast komplexkod) |
| 1621 | Skär i Östersjön - Terrester del |
| 1630 | Strandängar vid Östersjön |
| 1631 | Strandängar vid Östersjön - Ishyvlade |
| 1640 | Sandstränder vid Östersjön |
| 1650 | Smala vikar i Östersjön |
| 1820 | Obestämd sten-/sandstrand i Östersjön (1220/1640) |
| 1830 | Osäkra ler- eller sandsediment/ blottade bottnar |
| 1950 | Icke-natura strand |
| 2100 | Öppna kustdyner vid Atlant- och Östersjökusten |
| 2110 | Fördyner |
| 2120 | Vita dyner |
| 2130 | Grå dyner |
| 2140 | Risdyner |
| 2170 | Sandvidedyner |
| 2180 | Trädklädda dyner |
| 2181 | Trädklädda dyner - Torr dynskog |
| 2182 | Trädklädda dyner - Dynsumpskog |
| 2190 | Dynvåtmark |
| 2300 | Obestämd sanddominerad mark i inlandet (2320/2330) |
| 2320 | Rissandhedar |
| 2330 | Grässandhedar |
| 2920 | Sanddominerad, icke-natura naturtyp |
| 3000 | Vatten |
| 3100 | Sjö |
| 3110 | Näringsfattiga slättsjöar |
| 3130 | Ävjestrandsjöar |
| 3140 | Kransalgsjöar |
| 3150 | Naturligt näringsrika sjöar |
| 3160 | Myrsjöar |
| 3200 | Vattendrag |
| 3210 | Större vattendrag |
| 3211 | Större vattendrag - Vattenfall |
| 3212 | Större vattendrag - Forssträckor |
| 3213 | Större vattendrag – Sten- och blockrika partier |
| 3214 | Större vattendrag – Sten- och blockrika forssträckor |
| 3220 | Alpina vattendrag |
| 3221 | Alpina vattendrag - Vattenfall |
| 3222 | Alpina vattendrag - Forssträckor |
| 3260 | Mindre vattendrag |
| 3261 | Mindre vattendrag - Flytbladstyp |
| 3262 | Mindre vattendrag - Fontinalistyp |
| 3263 | Mindre vattendrag - Vattenfall |
| 3264 | Mindre vattendrag - Forssträckor |
| 3265 | Mindre vattendrag – Sten- och blockrika partier |
| 3266 | Mindre vattendrag – Sten- och blockrika forssträckor |
| 3268 | Ospecificerad kod (3268) |
| 3900 | Icke-natura sjö |
| 3920 | Icke-natura sjö, småvatten i odlingslandskapet |
| 3942 | Icke-natura sjö, oliogotrof sprickdalssjö |
| 3960 | Icke-natura vattendrag - Alpint |
| 3999 | Icke-natura vattendrag - Ej alpint |
| 4000 | Rishedar, gräshedar och videbuskmarker |
| 4010 | Fukthedar |
| 4030 | Torra hedar |
| 4060 | Alpina hedar |
| 4080 | Alpina videbuskmarker |
| 4810 | Obestämd torr-frisk hed/gräsmark nedanför trädgränsen |
| 4811 | Obestämd fuktig-blöt hed/gräsmark/myrmark nedanför trädgränsen |
| 4812 | Obestämd torr-frisk hed/gräsmark ovanför trädgränsen |
| 4813 | Obestämd fuktig-blöt hed/gräsmark/myrmark ovan trädgränsen |
| 4880 | Obestämd videbuskmark/högörtäng ovanför trädgränsen (4060/6430) |
| 5130 | Enbuskmarker |
| 5131 | Enbuskmarker - Enbuskmark på hed |
| 5132 | Enbuskmarker - Enbuskmark på kalkgräsmark |
| 5133 | Enbuskmarker - Naturlig enbuskmark vid kust |
| 6000 | Gräsmarker, substratdominerade gräsmarker och alluviala gräsmarker |
| 6110 | Basiska berghällar |
| 6120 | Sandstäpp |
| 6150 | Alpina silikatgräsmarker |
| 6170 | Alpina kalkgräsmarker |
| 6210 | Kalkgräsmarker |
| 6211 | Kalkgräsmarker - Viktiga orkidélokaler |
| 6230 | Stagg-gräsmarker |
| 6270 | Silikatgräsmarker |
| 6280 | Alvar |
| 6283 | Prekambriska kalkhällmarker |
| 6410 | Fuktängar |
| 6411 | Fuktängar - Kalkfuktäng |
| 6412 | Fuktängar – Fuktäng på surare jordar |
| 6413 | Fuktängar - Ishyvlade |
| 6430 | Högörtängar |
| 6450 | Svämängar |
| 6451 | Svämängar - Ishyvlade |
| 6510 | Slåtterängar i låglandet |
| 6520 | Höglänta slåtterängar |
| 6530 | Lövängar |
| 6830 | Obestämd naturlig högörts-/ översvämnings-/ alluvial äng |
| 6910 | Öppen kultiverad gräsmark |
| 6911 | Öppen kultiverad betesmark |
| 6912 | Öppen kultiverad slåtteräng |
| 6913 | Trädbärande kultiverad betesmark |
| 6914 | Trädbärande kultiverad slåtteräng |
| 6917 | Betad skog |
| 6918 | Trädbärande kultiverad gräsmark |
| 6930 | Åker |
| 6960 | Öppen icke-naturanaturtyp |
| 6999 | Exploaterad mark |
| 7000 | Osäker våtmark |
| 7110 | Högmossar |
| 7111 | Högmossar - Öppna mosseplan |
| 7120 | Skadade högmossar |
| 7130 | Terrängtäckande mossar |
| 7140 | Öppna mossar och kärr |
| 7141 | Öppna mossar och kärr - Svagt välvda mossar |
| 7142 | Öppna mossar och kärr - Kärr och gungflyn |
| 7143 | Öppna mossar och kärr - Hävdade svagt välvda mossar, kärr och |
| 7160 | Källor och källkärr |
| 7210 | Agkärr |
| 7220 | Kalktuffkällor |
| 7230 | Rikkärr |
| 7231 | Rikkärr - Trädklädda och videbevuxna (krontäckning 30-100 %) |
| 7232 | Rikkärr - Öppna hävdade (krontäckning 0-30 %) |
| 7233 | Rikkärr - Öppna (krontäckning 0-30%) |
| 7240 | Alpina översilningskärr |
| 7310 | Aapamyrar |
| 7320 | Palsmyrar |
| 7810 | Obestämd källa/källkärr (7160/7220) |
| 7820 | Obestämd öppet rikkärr/annan öppen myr (7232/7233/7140) |
| 7830 | Obestämd öppen myr, naturanaturtyp |
| 7930 | Torvtäkt |
| 7999 | Våtmark, icke-naturanaturtyp |
| 8000 | Osäker substratmark |
| 8110 | Silikatrasmarker |
| 8120 | Kalkrasmarker |
| 8210 | Kalkbranter |
| 8220 | Silikatbranter |
| 8230 | Hällmarkstorräng |
| 8231 | Hällmarkstorräng - Hällmarkstorrängstyp |
| 8232 | Hällmarkstorräng - Ej hävdberoende typ |
| 8240 | Karsthällmarker |
| 8310 | Grottor |
| 8330 | Havsgrottor, helt eller delvis under vattenytan |
| 8340 | Glaciärer |
| 8810 | Obestämd silikat/basisk rasmark (8110/8120) |
| 8820 | Obestämd silikat/kalkrik klippvegetation (8210/8220) |
| 8840 | Obestämd hällmark basisk/silikat (6110/8230) |
| 8900 | Öppna substratmarker, icke-naturanaturtyp |
| 8920 | Gles hällmarkstallskog, <30% krontäckning |
| 8949 | Blekemark |
| 9000 | Skog |
| 9005 | Taiga - Kalkbarrskog |
| 9006 | Taiga - Sumpskog |
| 9008 | Taiga - Kalmark/glest beskogad mark med mycket död ved efter |
| 9009 | Taiga - Naturliga successionsstadier efter störning |
| 9010 | Taiga |
| 9020 | Nordlig ädellövskog |
| 9030 | Landhöjningsskog |
| 9040 | Fjällbjörkskog |
| 9050 | Näringsrik granskog |
| 9060 | Åsbarrskog |
| 9061 | Åsbarrskog - Örtrik talltyp |
| 9062 | Åsbarrskog - Örtrik grantyp |
| 9070 | Trädklädd betesmark |
| 9071 | Trädklädda betesmarker - Ekhagar |
| 9072 | Trädklädda betesmarker - Ädellövskogdominerade |
| 9080 | Lövsumpskog |
| 9110 | Näringsfattig bokskog |
| 9130 | Näringsrik bokskog |
| 9160 | Näringsrik ekskog |
| 9161 | Näringsrik ekskog - Ek-avenbokskog |
| 9162 | Näringsrik ekskog - Ek-hassellund |
| 9170 | Torr ekskog |
| 9180 | Ädellövskog i branter |
| 9190 | Näringsfattig ekskog |
| 9740 | Skogbevuxen myr (91D0) |
| 9750 | Svämlövskog (91E0) |
| 9760 | Svämädellövskog (91F0) |
| 9801 | Osäker lövskog |
| 9810 | Osäker Taiga/ickenatura skog |
| 9820 | Obestämd ädellövskog (9020/9850/9860) |
| 9830 | Obestämd näringsrik granskog/västlig taiga (9050/9010) |
| 9840 | Obestämd svämskog (9750/9760) |
| 9841 | Obestämd lövsumpskog/ skogbevuxen myr (9080/9740) |
| 9842 | Obestämd lövsumpskog/ skogbevuxen myr/ trädklädda rikkärr |
| 9843 | Obestämd skogbevuxen myr/ Taiga (9740/9010) |
| 9850 | Obestämd bokskog (9110/9130) |
| 9860 | Obestämd ekskog (9160/9190) |
| 9870 | Osäker skogbevuxen myr – icke naturanaturtyp |
| 9900 | Ickenatura-skog |
| 9903 | Icke-natura-skog, barrskog |
| 9905 | Icke-natura-skog, blandskog (lövblandad barrskog) |
| 9906 | Icke-natura-skog, triviallövskog |
| 9907 | Icke-natura-skog, ädellövskogar |
| 9908 | Icke-natura-skog, triviallövskog med ädellövinslag |
| 9909 | Icke-natura-skog, kalkbarrskog |
| 9915 | Icke-natura-skog, sandbarrskog |
| 9925 | Icke-natura-skog, fuktig/blöt mark |
| 9940 | Icke-natura-skog, gles fjällbarrskog |

### Naturtypsstatus
NV:s status för naturtypsbedömningen (Handledning NNK, tabell 6).

| Kod | Klartext |
|---|---|
| 1 | Fullgod Natura-naturtyp |
| 2 | Icke fullgod Natura-naturtyp |
| 3 | Utvecklingsmark, icke Natura-naturtyp |
| 4 | Övrigt, icke Natura-naturtyp |
| 5 | Ej bedömd status |

### Karteringsstatus
Hur senaste karteringen gjordes (Handledning NNK, tabell 7).

| Kod | Klartext |
|---|---|
| 1 | Ej granskad |
| 2 | Granskad vid skrivbordet |
| 3 | Besökt i fält |
| 4 | Inventerad i fält |
| 5 | Åtgärdas |

### Komplex
NV:s kod för sammansatta naturtyper (komplexkoder) — förekommer bara för dessa sex kombinationer.

| Kod | Klartext |
|---|---|
| 1130 | Estuarier |
| 1160 | Vikar och sund (1110, 1140, 1170, 1610, 1620) |
| 1610 | Åsöar i Östersjön – förekommer endast som komplexkod |
| 1620 | Skär i Östersjön – förekommer endast som komplexkod |
| 7110 | Högmossar |
| 7310 | Aapamyrar |

### Förändringsorsak
NV:s kod för varför en tidigare bedömning ändrats.

| Kod | Klartext |
|---|---|
| 1 | Rättning av felaktig kartering |
| 2 | Faktisk förändring av bevarandestatus/naturtypsareal |
| 3 | Komplettering |

### Ursprung
NV:s kod för varifrån uppgiften ursprungligen kommer.

| Kod | Klartext |
|---|---|
| 1 | BIDOS |
| 2 | NNK |
| 3 | BIDOS Sammanslagning |
| 4 | BIDOS + NNK |

---

## Del C · Datering och länets stödfält

Visas i popupens avsnitt *Naturtyp (NNK-data)* eller som filtrerbara kolumner. Dateringsfälten kommer från NNK Ajourhålla. Övriga fält räknas fram av länets egen pipeline (`02_koppla_nnk_skyddskategori.py` → `04_forbered_gdb_for_publicering.py`) varje gång lagret byggs om. Lämna dem orörda.

### Startdatum / Slutdatum senaste inventering
`habitat_period_lastdata_start` / `habitat_period_lastdata_end` · datum, visas som årtal i popupen  
Slutdatum är när naturtypen senast bedömdes, startdatum gången före. Vid en faktisk förändring ska datumen avgränsa perioden då förändringen skedde (Handledningen, bilaga 1). Fälten är nya och tomma för nästan alla ytor. **Uppdatera framför allt slutdatum när du granskar** — det är det enda sättet att besvara FAQ fråga 4 om hur aktuell bedömningen är. I praktiken: slutdatum = datum för din bedömning, startdatum = föregående bedömning (t.ex. TUVA eller en uppföljning). **Undantag:** räcker underlaget inte för att bekräfta eller ändra naturtypsstatusen (status *ej omprövad*, metodiken avsnitt 5 punkt 4), låt slutdatum vara och skriv det i *Kommentar – Tillstånd* i stället, se metodiken avsnitt 6. Fälten tar inte bara år: använd ÅÅÅÅ-01-01 för startdatum och ÅÅÅÅ-12-31 för slutdatum när bara året är känt (länets konvention). Motsvarar blankettens *År för senaste bedömning*.

### Bevarandeplan, fastställd (år)
`bevarandeplan_ar` · heltal · skrivskyddat  
Året då bevarandeplanen för Natura 2000-området fastställdes, hämtat ur `bevarandeplan_platser.csv`. Tomt om det inte finns någon bevarandeplan i underlaget. Visar hur gammal bevarandeplanens bedömning är — kontrollera alltid om den fortfarande stämmer. Året gäller hela Natura 2000-området. Om planen inte tar upp ytans livsmiljötyp står det i popupen, t.ex. "2016 (6510 ingår inte i planen)" (se nästa fält).

### Livsmiljötypen ingår i bevarandeplanen
`bevarandeplan_lmt` · text (Ja/Nej) · skrivskyddat · *tillagt 2026-11-17*  
Ja om bevarandeplanen för Natura 2000-området tar upp ytans livsmiljötyp, Nej om den inte gör det. Underkoder jämförs med sin baskod (t.ex. 9071 med 9070). Hämtat ur `bevarandeplan_naturtyper.csv`. Tomt om området saknar bevarandeplan, om planens livsmiljötyper inte finns i underlaget (tio områden) eller om ytan inte har en bestämd livsmiljötyp (icke-Natura-, grupp- och obestämda koder samt 1000 Marint vatten). Vid Nej säger bevarandeplanen inget om den här ytans tillstånd.

### Prioklass NNK (P1-P4)
`prio` · text · skrivskyddat · filtrerbart i webbGIS  
Objektets prioritetsklass för granskningen, enligt arbetsplanen avsnitt 5.2. Hämtas ur `nnk_prioklass.csv`.

| Kod | Kriterium | Insats 2026 |
|---|---|---|
| P1 | ≥ 20 ha hävdberoende eller ≥ 5 ha sällsynt livsmiljötyp (40 objekt) | Full skrivbordsgranskning |
| P2 | ≥ 20 ha terrester livsmiljötyp eller ≥ 5 ha osäker/obestämd (43 objekt) | Skrivbordsgranskning om tid finns, annars 2027 |
| P3 | Övriga objekt med terrester livsmiljötyp (108 objekt) | 2027 |
| P4 | Ingen terrester livsmiljötyp — rent limniska/marina (6 objekt) | Ingen insats, medvetet nedprioriterat |

### Batch (S/A/B/C/D)
`batch` · text · skrivskyddat · filtrerbart i webbGIS  
Vilken granskningsbatch objektet tillhör enligt arbetsplanens bilaga 2. Bara de 40 P1-objekten har en batch, övriga är tomma. Hämtas ur kolumnen `batch` i `nnk_prioklass.csv`.

| Kod | Batch | Uppgift |
|---|---|---|
| S | Storobjekt (Skärgårdsreservaten, Nynäs) | C2.1 |
| A | Kust och skärgård | C3.1 |
| B | Ängs- och hagmark inland | C4.1 |
| C | Våtmark och vattendrag | C5.1 |
| D | Skog och ädellöv | C6.1 |

### Naturreservatets beslutsår och förvaltare
`naturreservat_beslut_ar` · heltal · `naturreservat_forvaltare` · text · skrivskyddade · tillagda 2026-11-03  
`nr_namn`, `nr_beslut_url`, `nr_skotselplan_url`, `nr_syften` · text · `nr_skotselplan_ar` · heltal · `nr_plan_nyare` · Ja/Nej · skrivskyddade · tillagda 2026-11-04. Länkarna går till PDF:er hos Naturvårdsverket. `nr_plan_nyare` jämför planens år med naturtypsstatusens år. Planen gäller reservatet, inte ytan  
`so_reservat`, `so_id`, `so_rubrik`, `so_ovriga`, `so_mal`, `so_atgarder` · text · `so_andel`, `so_plan_ar` · heltal · skrivskyddade · tillagda 2026-11-04. Skötselområdet som täcker minst hälften av ytan, med planens mål och åtgärder. Texten gäller hela området, inte ytans naturtyp  
Året då reservatet ursprungligen beslutades (`URSPR_BESLUTSDATUM`) och förvaltaren, ur Naturvårdsregistret, för det reservat som täcker mest av ytan. Tomt = ytan ligger inte i något naturreservat. Visas i popupens *Identifiering och skydd*. Ligger ytan både i Natura 2000 och i ett reservat kan reservatets skötselplan i Skyddad natur innehålla underlag om tillståndet.

### Hävdberoende livsmiljötyp
`havdberoende` · text Ja/Nej · skrivskyddat · filtrerbart i webbGIS  
Ja om ytans naturtyp är hävdberoende enligt arbetsplanens bilaga 3: 1630, 1631, 5130, 5133, 6110, 6210, 6230, 6270, 6280, 6410, 6412, 6430, 6510, 6520, 8230, 8231, 8232, 9070, 9071, 9072.

### Sällsynt livsmiljötyp i länet
`sallsynt` · text Ja/Nej · skrivskyddat · filtrerbart i webbGIS  
Ja om ytans naturtyp har mindre än 50 ha total karterad areal inom länets Natura 2000-områden (marina koder undantagna), enligt NNK-statistiken 2026-01-20: 1220, 1620, 1640, 2181, 3260, 4030, 5130, 5133, 6110, 6210, 6230, 6280, 6430, 7110, 7230, 7231, 8210, 8220, 8231, 8232, 9006, 9060, 9072, 9110, 9162, 9180, 9190, 9750. Listan räknas om med `nnk_kunskapslage.py` när ett nytt statistikuttag kommer.

### Typiska arter i Artportalen
`typarter_antal` · heltal · `typarter` · text · `typarter_senaste_ar` · heltal · skrivskyddade · filtrerbara i webbGIS  
Hur många av ytans **typiska arter** (T-arter för naturtypen i [typiska arter](typiska-arter.html)) som har fynd i Artportalen inom ytan, vilka de är och året för det senaste fyndet av en typisk art. Räknas fram av `artportalen_typiska_arter.py` (standard: fynd från 2010, koordinatnoggrannhet ≤ 100 m, P1-objekten). **0** = ytan söktes men inga fynd. **Tomt** = ytan söktes inte, eller naturtypen saknar artlista. Fynd talar för gott tillstånd, men inga fynd betyder oftast bara att ingen har letat. Skyddsklassade fynd ingår inte.

`typarter_5ar` · text · `typarter_5ar_antal` · heltal · `karaktarsarter_5ar` · text · `karaktarsarter_5ar_antal` · heltal · skrivskyddade · tillagda 2026-11-03  
Typiska (T) respektive **karakteristiska arter** (K, arter som kännetecknar naturtypen enligt vägledningen) med fynd de senaste fem åren (2022–2026), som "Art år" med senaste fyndår per art, nyast först. Långa listor slutar med "m.fl.". En art som står både som T och K räknas som typisk.

### TUVA — ängs- och betesmarksinventeringen
Tio fält, alla skrivskyddade och bara i ytlagret. Hämtas ur `tuva_for_granskning.csv` (`nnk_tuva.py`, TUVA-uttag 2026-08-21, senaste inventering per objekt). Ytan kopplas till det TUVA-objekt som täcker mest av den, med samma tröskel som för sitecode: minst 1 % av ytan eller 0,25 ha. Tomt = ingen träff. Används i R7A tillsammans med hävdfälten från skiftena, se [metodiken](metodik.html) avsnitt 5. Visas i popupens avsnitt *Hävd enligt jordbruksskiften och TUVA*.

| Fält | Typ | Innehåll |
|---|---|---|
| `tuva_objekt_id` | text | TUVA:s fält-ID, t.ex. "42B-QEP". Objektrapport: `https://etjanst.sjv.se/tuvaut/?f=&id=<fält-ID>` |
| `tuva_andel_overlapp` | heltal | Hur stor del av NNK-ytan (%) som täcks av TUVA-objektet |
| `tuva_antal_objekt` | heltal | Antal TUVA-objekt som överlappar ytan över tröskeln. Fler än 1: kontrollera de andra i TUVA |
| `tuva_inv_ar` | heltal | År för senaste inventeringen. Äldre än 15 år räknas inte som aktuellt underlag (R7A) |
| `tuva_havdstatus` | text | Dominerande hävdklass i hela TUVA-objektet (gäller inte specifikt ytan eller livsmiljötypen; andelen i procent är borttagen 2026-11-03): *Välhävdad*, *Svagt hävdad* eller *Ingen hävd* (lika andelar ger den sämre). *Ohävdad (restaurerbar)* = markslag Restaurerbar, *Ej aktuell* = objektet är inte längre ängs- eller betesmark |
| `tuva_havdregim` | text | Markslag: *Bete*, *Slåtter (äng)*, *Restaurerbar* eller *Ej aktuell*, med hävdform om den är angiven (möjlig äng, skogsbete, fäbodbete) |
| `tuva_igenvaxning` | text | *Igenväxt (ej aktuell)*, *Restaurerbar*, eller igenväxningens andel av busk- och trädskiktet: *Tydlig* (≥ 30 %), *Viss* (1–29 %), *Ingen*. *Ej angiven* för de flesta objekt från 2000-talets första inventering, som saknar fältet |
| `tuva_naturtyp` | text | Natura-naturtyper i hela TUVA-objektet med areal, störst först, t.ex. "6270 (3,98 ha), 6410 (0,15 ha)" |
| `tuva_paverkan` | text | Produktionshöjande åtgärder (gödsling m.m.) med andel av objektet, tillskottsutfodring, upplag, täkt. *Ingen angiven* om inget är noterat |
| `tuva_negativ` | text | *Ja* om TUVA har en negativ notering: dominerande hävdklass *Ingen hävd*, *Ohävdad (restaurerbar)* eller *Ej aktuell*, eller igenväxning *Tydlig*/*Igenväxt*. Annars *Nej*. Finns för att webbGIS-filtret *TUVA ohävdad/igenväxande* ska bli ett enda villkor. Tillagt 2026-10-02 |

### SkötselDOS — utförd hävd och uppföljning
Elva fält, alla skrivskyddade och bara i ytlagret. Hämtas ur `skotseldos_for_granskning.csv` (`nnk_skotseldos.py`, Metrias SkötselDOS-uttag 2026-10-01). Tomt = ingen träff. Används i R7A och (bränningen) R7B, se [metodiken](metodik.html) avsnitt 5. Visas i popupens avsnitt *Hävd enligt jordbruksskiften och TUVA*; bränningen i sektionen *Bedömning vid skrivbordet*.

| Fält | Typ | Innehåll |
|---|---|---|
| `skdos_havd_typ` | text | *Bete*, *Slåtter* eller *Bete och slåtter*: utförda åtgärder (löpande skötsel/drift, status Genomförd, Avslutad eller Påbörjad) som tillsammans täcker minst 10 % av ytan, samma gräns som för jordbruksskiftena. Enskilda åtgärder med överlapp under 1 % av ytan och under 0,25 ha räknas inte in. Åtgärder som ritats på hela reservatet (≥ 200 ha) och transporter, stängsel och liknande räknas inte. 424 ytor. Före 2026-10-20 räckte en enda kantträff (486 ytor) |
| `skdos_andel_overlapp` | heltal | Andel av ytan (%) som åtgärderna täcker, 10–100. Lågt värde = åtgärden ligger bara på en del av ytan, kontrollera i ortot. Tillagt 2026-10-20 |
| `skdos_havd_senaste_ar` | heltal | Senaste året med bete eller slåtter. SkötselDOS har inget datumfält, så året tas ur åtgärdens namn ("Bete Lindön 2017"). Tomt om inget år står i namnet (109 av ytorna) |
| `skdos_havd_antal_ar` | heltal | Antal olika år med bete eller slåtter |
| `skdos_brand_typ` | text | *Naturvårdsbränning* och/eller *Brandefterliknande åtgärd*: utförda åtgärder i kategori Naturvårdsbränning eller med bränning/brandefterliknande i namnet (inte uppföljning, ris- eller slybränning) som tillsammans täcker minst 10 % av ytan. 115 ytor. Används i R7B: sänkt höjd i lasern räknas då inte som ingrepp. Tillagt 2026-10-20 |
| `skdos_brand_ar` | heltal | Senaste året för bränningen, ur åtgärdens namn. Tomt om året inte står i namnet |
| `skdos_brand_andel` | heltal | Andel av ytan (%) som bränningarna täcker |
| `uppf_punkter_bedomda` | heltal | Antal uppföljningspunkter (målindikatorer för naturtyper) inom ytan med bedömd måluppfyllelse. 101 ytor |
| `uppf_andel_bra` | heltal | Andel av punkterna (%) med måluppfyllelse *Bra* |
| `uppf_antal_dalig` | heltal | Antal punkter med måluppfyllelse *Dålig*. 17 ytor har minst en |
| `uppf_senaste_ar` | heltal | År för den senaste bedömda punkten (2015–2022) |

### LIFE-projektens åtgärder
Fyra fält, alla skrivskyddade och bara i ytlagret. Hämtas ur `life_for_granskning.csv` (`life_atgarder_per_yta.py`). Underlaget är de LIFE-märkta åtgärderna i Metrias SkötselDOS-uttag 2026-10-01: CoastBenefit, RestoRED, LIFE Taiga och Life2Taiga. En åtgärd räknas när de tillsammans täcker minst 10 % av ytan. 899 ytor har värden. Tomt betyder ingen LIFE-åtgärd. **Fälten visar att ytan har restaurerats, inte vilket tillstånd den har.** Visas i popupens avsnitt *Bedömning vid skrivbordet*.

| Fält | Typ | Innehåll |
|---|---|---|
| `life_projekt` | text | Projekt, t.ex. *CoastBenefit* eller *CoastBenefit, RestoRED* |
| `life_atgard` | text | Kort text per projekt: år och åtgärder, t.ex. "RestoRED 2022–2024: restaureringsslåtter, röjning och avverkning". Saknas året i SkötselDOS står projektperioden (CoastBenefit 2013–2019, LIFE Taiga 2015–2020, RestoRED 2021–2027, Life2Taiga 2022–2028). Högst 250 tecken |
| `life_senaste_ar` | heltal | Senaste år för en åtgärd. Tomt om inget år står i åtgärdernas namn |
| `life_andel_tackt` | heltal | Andel av ytan (%) som åtgärderna täcker |

### ÅGP — åtgärdsprogrammen för hotade arter
Nio fält, alla skrivskyddade och bara i ytlagret. Hämtas ur `agp_for_granskning.csv` (`nnk_agp.py`, tillagda 2026-11-11). Underlaget är ÅGP-mappen på G: (`5_Naturvard_miljoskydd\51_skydd_omr_arter_mm\511_skydd_omr_arter\ÅGP`). Tomt betyder att inget ÅGP-underlag träffar ytan, inte att arterna eller träden saknas. **Fälten är sammanhang och påverkar inte R7-förslaget.** Visas i popupens avsnitt *Bedömning vid skrivbordet*.

| Fält | Typ | Innehåll |
|---|---|---|
| `agp_trad_antal` | heltal | Särskilt skyddsvärda träd i ytan. Länsstyrelsens inventering 2022–2025 (uttag 2026-02-19) och inventeringen 2016 (Rikard, initialer RSE). Träd inom 3 m från varandra räknas en gång. 81 ytor |
| `agp_trad_grova` | heltal | Varav jätteträd, stamomkrets minst 314 cm (diameter minst 1 m) |
| `agp_trad_hal` | heltal | Varav med synliga hål. Bara Länsstyrelsens inventering har hålstadium |
| `agp_trad_doda` | heltal | Varav döda, stående eller liggande. Bara Länsstyrelsens inventering |
| `agp_trad_ar` | heltal | Senaste inventeringsår för träden i ytan |
| `agp_trad_arter` | text | Trädslag med antal, t.ex. "skogsek 12, skogslind 2". Högst 250 tecken |
| `agp_rikkarr` | text | Rikkärrslokaler i eller intill ytan med inventeringsår: lokalpunkterna 2008–2011 (50 m marginal), avgränsade rikkärr 2008 och VMI-objekt 2011 (klass 1 = högst värde). 80 ytor |
| `agp_artlokaler` | text | ÅGP-arternas lokaler i ytan: fjälltaggsvampar (inventering 2013). Mosippans lokaler (2009) ligger alla utanför NNK-ytorna. 43 ytor |
| `agp_dok` | text | ÅGP-dokument för ytans Natura 2000-område per program, t.ex. "rikkärr 9" eller "Trumgräshoppa 10, Svartfläckig blåvinge 4". Bara dokument där områdets namn står i mapp- eller filnamnet. Gäller hela området, inte ytan |

### Floraväkteri (Artportalen)
Tio fält, alla skrivskyddade, heltal utom `fv_arter` och `fv_forsamring`, och bara i ytlagret. Hämtas ur `floravakteri_for_granskning.csv` (`nnk_floravakteri.py`, hämtat 2026-10-01 ur SLU:s publika SOS-tjänst). Underlaget är Floraväktarnas rapporter i Artportalen (projekten *Floraväkteri Sverige* och *Arkiv Floraväktarlokaler*): återkommande besök på lokaler för rödlistade arter och arter i habitatdirektivet. En rapport räknas till ytan om punkten ligger inom den och koordinatnoggrannheten är högst 100 m. Skyddsklassade fynd ingår inte — enligt Länsstyrelsens floraväktarsamordning gäller det bara guckusko, vars enda lokal ligger utanför N2000 och naturreservat. Kommentarerna (Artportalens fält *Kommentar*) är publika och ingår, vilket `fv_anm_havd` bygger på. Tomt = ingen rapport. 290 ytor inom Natura 2000 har minst en rapport. Visas i popupens avsnitt *Floraväkteri (Artportalen)*.

| Fält | Typ | Innehåll |
|---|---|---|
| `fv_antal_arter` | heltal | Antal arter med floraväktarrapport i ytan |
| `fv_antal_rapporter` | heltal | Antal rapporter, alla år |
| `fv_senaste_ar` | heltal | År för den senaste rapporten |
| `fv_hotade_arter` | heltal | Antal arter i kategori CR, EN eller VU |
| `fv_bilaga2_arter` | heltal | Antal arter i habitatdirektivets bilaga 2 |
| `fv_ej_aterfunna` | heltal | Antal arter där senaste rapporten är *ej återfunnen* |
| `fv_minskande` | heltal | Antal arter där senaste räknade antal är under hälften av det första (samma enhet, minst två räknade besök) |
| `fv_anm_havd` | heltal | Antal rapporter vars kommentar nämner igenväxning, upphört bete, sly o.d. Enkel textsökning, läs kommentaren innan du drar slutsatser |
| `fv_arter` | text | Arterna med rödlistekategori, hotade först, t.ex. "finnögontröst (EN); sen fältgentiana (VU); …". Avkortad till 250 tecken |
| `fv_forsamring` | text | *Ja* om `fv_ej_aterfunna`, `fv_minskande` eller `fv_anm_havd` är större än 0, annars *Nej*. Finns för att webbGIS-filtret *Floraväkteri: försämring* ska bli ett enda villkor. Tillagt 2026-10-02 |

### Laserdata och diken
Elva fält, alla skrivskyddade, heltal utom de två textfälten, och bara i ytlagret. Hämtas ur `laser_for_granskning.csv` (`nnk_laser.py`). Laserfälten kommer från Skogsstyrelsens Skogliga grunddata, 10 m-raster skattade ur laserskanning: första nationella skanningen (Södermanland 2010–2012) och Laserdata Skog (2020, på några ställen 2023). Bara pixlar som ligger helt inom ytan räknas. Laserfälten finns för skogstyperna (gruppen Skog i R7, inklusive 9740 och 9750), dikesfälten för skogstyperna och myrarna 7110–7231. Tomt = ytan ingår inte, eller är för liten (färre än tre hela pixlar). Används i R7B och R7C, se [metodiken](metodik.html) avsnitt 5. Visas i popupens avsnitt *Skog (laserdata)*.

| Fält | Typ | Innehåll |
|---|---|---|
| `laser_hojd_medel` | heltal | Grundytevägd medelhöjd, medel för ytan, senaste skanningen (dm, 185 = 18,5 m) |
| `laser_volym_medel` | heltal | Virkesvolym, senaste skanningen (m³sk/ha) |
| `laser_grundyta_medel` | heltal | Grundyta, senaste skanningen (m²/ha) |
| `laser_diameter_medel` | heltal | Grundytevägd medeldiameter, senaste skanningen (cm) |
| `laser_skanning_ar` | heltal | År för senaste skanningen. Förändringar efter det året syns inte i laserfälten |
| `laser_hojdforandring_medel` | heltal | Medelhöjden i senaste skanningen minus den äldsta (dm). Negativt = sänkning. Normal tillväxt ger några dm till 1–2 m |
| `laser_andel_sankt` | heltal | Andel av ytan (%) där höjden sjunkit mer än 5 m mellan skanningarna |
| `laser_forandring_period` | text | Skanningsåren som jämförs, t.ex. "2010-2020" |
| `laser_flagga` | text | *Möjlig avverkning* (minst 10 % av ytan eller 0,1 ha sänkt mer än 5 m), *Möjlig gallring* (grundytan minskat minst 3 m²/ha och 15 %, höjden inte sänkt), *Osäker (lövat/olövat)* (lövskogstyp där den äldsta skanningen var i lövat läge) eller tomt. Trösklarna är förslag |
| `diken_m_inom` | heltal | Meter dike inom ytan enligt Skogsstyrelsens AI-karterade diken (NV:s vektorversion). Alla dikestyper, även vägdiken |
| `diken_m_50m` | heltal | Meter dike i en 50 m bred zon runt ytan (utanför ytan) |

### Laser på sjöytor
Fyra fält, skrivskyddade och bara i ytlagret, tillagda 2026-11-27. Hämtas ur `limnisk_laser_for_granskning.csv` (`nnk_limnisk_laser.py`), samma laserraster som ovan (grundytevägd medelhöjd), för alla sjöytor 3110–3160. Bara pixlar helt inom ytan, minst fem. Vass blir sällan över 3–4 m, så andelen över 5 m är träd eller buskar. Små ytor intill skog kan få något förhöjda värden. Visas i popupens avsnitt 2b som *Sjöyta, laser* när tolkningen inte är *Öppet vatten/vass*. Uppmaning att titta i IR-ortot, inget belägg för eller emot typen.

| Fält | Typ | Innehåll |
|---|---|---|
| `lim_laser_tolkning` | text | *Mest träd/buskar* (minst 33 % över 5 m eller median minst 4 m), *Delvis träd/buskar* (minst 15 % eller 2 m), *Öppet vatten/vass* eller tomt (för liten yta) |
| `lim_laser_hojd_dm` | heltal | Medianhöjd, senaste skanningen (dm) |
| `lim_laser_andel5` | heltal | Andel pixlar över 5 m, senaste skanningen (%) |
| `lim_laser_andel5_2010` | heltal | Andel pixlar över 5 m, första skanningen ca 2010 (%) |

### Skogsstyrelsens register
Tio fält, alla skrivskyddade och bara i ytlagret, tillagda 2026-10-08. Hämtas ur `skogsregister_for_granskning.csv` (`nnk_skogsregister.py`), som laddar ned Skogsstyrelsens öppna register för länet ur Geodataportalen. En avverkning eller anmälan räknas om den täcker minst 0,1 ha eller 10 % av ytan, skydd om det täcker minst 50 %. Tomt = ingen träff. Används i R7B, se [metodiken](metodik.html) avsnitt 5.

| Fält | Typ | Innehåll |
|---|---|---|
| `skr_utford_ar` | heltal | År för den senaste utförda avverkningen på ytan (satellitdetekterad) |
| `skr_utford_typ` | text | Avverkningstyp för den senaste, t.ex. *Föryngringsavverkning* |
| `skr_utford_ha` | decimal | Utförd avverkning inom ytan, alla år (ha) |
| `skr_utford_antal` | heltal | Antal utförda avverkningar som berör ytan |
| `skr_anmald_ar` | heltal | Ärendeår för den senaste avverkningsanmälan |
| `skr_anmald_typ` | text | Avverkningstyp och ärendestatus, t.ex. *Föryngringsavverkning (Anmält för avverkning)* |
| `skr_anmald_ha` | decimal | Anmäld areal inom ytan (ha) |
| `skr_anmald_antal` | heltal | Antal anmälningar som berör ytan |
| `skr_skydd` | text | *Biotopskydd* och/eller *Naturvårdsavtal* som täcker minst halva ytan |
| `skr_skydd_ar` | heltal | År för beslut eller avtal (det äldsta) |

### VISS — ekologisk status för sjöar och vattendrag
Tolv fält, skrivskyddade och bara i ytlagret, för ytor med 3110, 3130, 3150, 3160 och 3260. Ifyllda sedan 2026-10-09 av `nnk_viss.py` (runbook D2.5). Sjöar kopplas till den vattenförekomst de överlappar mest, vattendrag på längst sträcka inom ytan. Används i R7C.

| Fält | Typ | Innehåll |
|---|---|---|
| `viss_id`, `viss_namn` | text | Vattenförekomstens id (WA…) och namn |
| `viss_ekostatus` | text | Ekologisk status: Hög, God, Måttlig, Otillfredsställande, Dålig |
| `viss_risk` | text | Risk att inte nå god status |
| `viss_styrande` | text | Den eller de kvalitetsfaktorer som sätter statusen, t.ex. *Totalfosfor: otillfredsställande* |
| `viss_miljoproblem` | text | Miljöproblem enligt VISS, t.ex. övergödning, fysisk påverkan |
| `viss_biologi_klassad` | text | *Ja*/*Nej*: om någon biologisk kvalitetsfaktor är klassad |
| `viss_tillforlitlighet` | text | Tillförlitlighet för statusklassningen |
| `viss_klassning_ar` | heltal | Klassningens år |
| `viss_hydromorf` | text | Sämsta hydromorfologiska klass |
| `viss_aro_status` | text | Avrinningsområdets status (indicier för sjöar som inte är egna vattenförekomster) |
| `viss_stracka_m` | heltal | Vattendrag: sträcka inom ytan (m) |

### R7-förslag
Fyra textfält (`r7f_typ` sedan 2026-11-26), skrivskyddade och bara i ytlagret, tillagda 2026-10-08. Hämtas ur `r7_forslag_for_granskning.csv` (`bygg_r7_forslag.py`). Tomt för ytor som R7 inte gäller för. Visas i popupens sektion *Bedömning vid skrivbordet (R7)*. Se [metodiken](metodik.html#forslag-per-yta-r7-forslag), *Förslag per yta*.

| Fält | Typ | Innehåll |
|---|---|---|
| `r7f_utfall` | text | Föreslaget utfall, säkerhet och villkor, t.ex. *Fullgod · säkerhet medel — om IR-ortot inte visar igenväxning, plöjning eller gödsling* |
| `r7f_motiv` | text | Underlagen förslaget bygger på, med år. Därefter "Lucka:" för underlag som saknas eller är gammalt (t.ex. biologin ej klassad i VISS) och "Motsägelse:" där underlagen säger emot varandra |
| `r7f_kontrollera` | text | Manuella kontroller med lager i webbGIS inom hakparentes |
| `r7f_typ` | text | Förslag till *Livsmiljötypen styrkt?*: valets namn som i formulärets lista och underlaget, t.ex. *Ja, nyare underlag: TUVA 2023 anger 1630*. Tomt utanför R7 |

### Areal (ha)
`area_ha` · decimaltal, 2 decimaler · skrivskyddat · bara ytlagret  
Polygonens areal i hektar. Bra för att jämföra mot arealen i bevarandeplanen.

### Naturtyp (kod + klartext)
`naturtyp_kod_text` · text · skrivskyddat  
NV:s naturtypskod och namn i samma fält, t.ex. "9010 - Taiga". Själva koden (`naturtyp`) finns som egen kolumn att filtrera på.

---

## Del D · NNK:s nya tillståndsfält (driftsatta 15 oktober 2026)

Fälten finns i NNK Ajourhålla (`NNK_Naturaobjekt_yta`), inte i granskningslagret. Fältlistan och domänerna exporterades 2026-10-16. Granskningen sker i granskningslagret, och värdena förs över till NNK när området är klart (FAQ fråga 32). Hur förslaget översätts står i metodiken, avsnitt 5, *Till NNK:s tillståndsfält*.

| Fält (alias) | Typ | Innehåll |
|---|---|---|
| `condition_good` (Gott tillstånd (%)) | heltal, standard 0 | Andel av ytan i gott tillstånd |
| `condition_notgood` (Inte gott tillstånd (%)) | heltal, standard 0 | Andel av ytan i inte gott tillstånd |
| `condition_unknown` (Okänt tillstånd (%)) | heltal, skrivskyddat, standard 100 | Resten: 100 − gott − inte gott |
| `condition_method` (Metod tillstånd) | domän `dom_metodtillstand` | 1 Fullständig undersökning eller tillförlitlig beräkning · 2 Huvudsakligen extrapolering från en begränsad mängd data · 3 Expertutlåtande (mycket begränsade data) · 4 Otillräcklig kunskap |
| `condition_date` (Datum för tillståndsbedömning) | datum | När bedömningen gjordes. Bygger den på ett äldre underlag, t.ex. bevarandeplanen, anges underlagets datum, inte registreringsdagen. År och helst månad ska stämma; dagen får vara den 1:a (Handledning NNK 1.1) |
| `condition_comment` (Kommentar om tillståndsbedömningen) | text, **max 255 tecken**, standard "Automatsatt värde" | Grund och källor med år, kortfattat. Längre text i `kommentar` |
| `n2000a_t` (Livsmiljötypskod) | text (10) | Livsmiljötypens kod |
| `naturtypstyp` (Klassning av naturtyp) | domän `dom_naturtypstyp` | 1 Livsmiljötyp · 2 Obestämd livsmiljötyp · 3 Osäker livsmiljötyp – annan naturtyp · 4 Annan naturtyp – övrig mark |

Samtidigt fick `karteringsstatus` värdet 6 *Expertutlåtande*, och etiketterna för `naturtypsstatus` heter nu *Fullgod livsmiljötyp*, *Icke fullgod livsmiljötyp*, *Utvecklingsmark*, *Övrigt, inte livsmiljötyp* och *Ej bedömd status*. Koderna är desamma.

**Från granskningslagret till NNK**

| Granskningslagret: Tillstånd | `condition_good` / `condition_notgood` | `condition_method` |
|---|---|---|
| 1 Gott | 100 / 0 | 2 eller 3 vid skrivbordet, 1 bara efter fullständig inventering |
| 2 Icke gott | 0 / 100 | som ovan |
| 4 Blandat – se andelar | `procent_gott` / `procent_ej_gott` | som ovan |
| 3 Okänt – kan ej bedöma | 0 / 0 (okänt 100) | 4 Otillräcklig kunskap |
| (tomt, statusen står kvar) | registreras inte | – |

Livsmiljötypen: *Livsmiljötyp, behov av justering* tomt och Granskat = Ja behandlas som *1 Inget behov av justering*, alltså ingen ändring av `naturtyp`. *Livsmiljötypen styrkt?* (`lmt_styrkt`) förs inte över; det som når NNK är justeringen som räknas fram ur det (4 Osäker ger karteringsstatus 5 Åtgärdas).

