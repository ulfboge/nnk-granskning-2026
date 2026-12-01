# Från förvaltarkunskap till NNK

*Metodik för att fånga in och registrera Naturvårdsenhetens kunskap om livsmiljötyper*

**Version 2.33 · 2026-12-01** · Gäller Natura 2000-områden och statliga naturreservat i Södermanlands län  
*Senaste ändring:* *Typ ej styrkt* behåller typen enligt FAQ 22 (klassning 1, justering 1, tillstånd okänt) i stället för Osäker (avsnitt 5). [Versionshistorik och källor](#om-dokumentet) längst ned.

---

## 1. Varför detta är rätt spår — och att det är sanktionerat

Naturvårdsverket säger uttryckligen att lokalkännedom är en godkänd kunskapskälla. Det är värt att ha citaten redo när du tar upp det internt:

> "För att säkerställa att rätt livsmiljötyp anges behövs ofta kompletterande information, **såsom lokalkännedom och/eller nyare fältinventeringar**."
> — Handledning för NNK, avsnitt 4.1

> "Utgå ifrån **befintlig kunskap från löpande förvaltning** och titta vid behov på kartunderlag, bevarandeplaner och skötselplaner."
> — Lathund granskning WebbGIS-KartLitS, *Utgångspunkter*

> "I bevarandeplaner, beslut och skötselplaner tillsammans med annan information som samlats in vid skyddsarbete, **förvaltning** eller vid uppföljning."
> — FAQ fråga 9, om vilken befintlig kunskap som ska användas

Och avgörande: karteringsstatus **2 – Granskad vid skrivbordet** definieras som *"Denna yta har granskats av länsstyrelsen baserat på kunskap från t ex andra inventeringar"*. Det finns alltså redan en färdig kod för precis den här sortens kunskap. Du behöver inte uppfinna någon konstruktion — du behöver bara använda den.

---

## 2. Vad NNK-uttaget säger om problemets storlek

Analys av `natura-2000: docs/underlag/kartering.csv` respektive `natura-2000: docs/underlag/naturtypskarta/NNK_YTA` — **samma lager**, 14 830 polygoner, hela länet, alla skyddsformer.

> **Viktigt om källan.** Detta är den **publika** Natura naturtypskartan, inte NNK Ajourhålla. Handledningen (avsnitt 1.3) säger att den publika versionen extraheras ur Ajourhålla och att *"några av attributen som finns i NNK Ajourhålla tas bort, såsom kommentarer och användaruppgifter"*. Tre fält är följaktligen tomma i samtliga 14 830 rader: `KOMMENTAR`, `NNK_KOMMEN` och `REDIGERARE`. **Det går alltså inte att dra slutsatsen att kommentarsfältet är oanvänt i länet** — det är borttaget ur exporten. Beviset ligger i datat: `REDIGERATA` (datum för attributredigering) har värden i 12 612 rader medan `REDIGERARE` (vem som redigerade) är tomt i alla 14 830. Attributen *har* redigerats; användaruppgifterna är strippade.
>
> **Konsekvens:** allt som rör grunder, kommentarer och vem som gjort vad går inte att läsa ur den publika exporten — det krävde ett uttag ur **NNK Ajourhålla** via ArcGIS Pro. Ett sådant länsuttag hämtades **2026-08-26** (se avsnitt 8–9) och innehåller `kommentar`, `nnk_kommentar` samt redigeringshistorik (`created_user`/`last_edited_user`/`last_edited_date`). Den publika versionen duger fortfarande bäst för en snabb översikt av utbredning, naturtyp, status och datum — frågor om grund och spårbarhet besvaras nu ur länsuttaget, inte genom att vänta på ett nytt.

Följande går däremot att läsa direkt ur den publika versionen, eftersom dessa fält inte strippas:

| Observation | Antal | Innebörd |
|---|---|---|
| Polygoner med `NATURTYPSS = 5` (ej bedömd status) | 13 266 (89 %) | |
| — varav karteringsstatus **2 Granskad vid skrivbordet** | **9 824** | Ytan har granskats, men tillståndet registrerades aldrig |
| — varav karteringsstatus **3 Besökt i fält** | 122 | |
| — varav karteringsstatus **4 Inventerad i fält** | 155 | |
| — varav karteringsstatus **5 Åtgärdas** | 141 | |
| — varav karteringsstatus 1 Ej granskad | 2 592 | |
| — varav karteringsstatus saknas | 432 | |

**a) 277 ytor har faktisk fältkunskap men saknar tillståndsbedömning.** Någon har varit på plats — och tillståndet finns inte i NNK. Kontrollerat 2026-10-19 i länsuttaget från Ajourhålla (2026-08-26, se avsnitt 8): grunden står inte där. 80 av de 277 ytorna har en kommentar, men det är basinventeringens korta fältanteckningar från 2007–2008 om typen ("alt 9820", "delv 9012?", "tall"). Ingen hänvisar till ett protokoll eller anger tillståndet, och `habitat_period_lastdata_end` är tom för alla 277. Ett tjugotal anteckningar nämner påverkan ("delv avv", "gallrad?", "igenväxande m björk", "fd bete?") och kan användas som signal vid granskningen, men inte som grund. 261 av ytorna har ursprung BIDOS. Fältbesöken är alltså basinventeringens egna, och protokollen är i så fall BIDOS-blanketterna. Vinsten här är mindre än det först såg ut: ytorna går in i R7-granskningen som alla andra (153 blir *typ ej styrkt*, 35 får ett utfall, 89 har koder som R7 inte gäller).

**b) 141 ytor har karteringsstatus 5 "Åtgärdas".** Här skiljer sig de två källorna åt, och båda betydelserna är relevanta:

- Den **publika produktbeskrivningen** kallar koden *"äldre kod som finns kvar från basinventeringen"* som betydde *"att det behövdes kompletterande uppgifter för att bestämma naturtypen"*.
- **Handledningen 2026** (tabell 7) beskriver den som länsstyrelsens administrativa stöd för ytor man bör återkomma till, och som *ska* kompletteras med en kommentar.

Datat pekar entydigt på den första: 139 av 141 har ursprung BIDOS, samtliga redigerades 2007–2008 (tre stycken 2019), och alla har naturtypsstatus 5. Det här är alltså **basinventeringens egen markering "vi kunde inte bestämma naturtypen här" — en dokumenterad kunskapslucka som stått öppen i nitton år.** Efter koppling till områdesidentitet (avsnitt 8) visar de sig ligga koncentrerat i sju objekt:

| Objekt | Antal ytor | Areal | Dominerande livsmiljötyper |
|---|---|---|---|
| SE0220129 Skärgårdsreservaten | 91 | 48,4 ha | 9070/9071/9072 trädklädd betesmark (33), 1630 strandäng (18), 8230/8231 hällmarkstorräng (14) |
| SE0220020 Strandstuviken | 25 | 35,9 ha | 1630 strandäng (15), 6910 öppen kultiverad gräsmark (5) |
| SE0220174 Marvikarna | 7 | 55,2 ha | 3110 näringsfattiga slättsjöar (2), 4810 obestämd hed/gräsmark (2) |
| SE0220602 Vilsta | 6 | 5,3 ha | 7142 kärr och gungflyn (4), 9070 trädklädd betesmark (2) |
| SE0220231 Rågö | 5 | 1,9 ha | 1630 strandäng (4) |
| SE0220337 Storhultet | 4 | 28,0 ha | 9080 lövsumpskog (3), 9010 taiga (1) |
| SE0220176 Tovhulta stormosse | 3 | 12,6 ha | 7110 högmossar (3) |

Fördelningen är talande: nästan uteslutande hävdberoende marker — precis den kategori FAQ fråga 11 sätter högst. Och den ligger i objekt som redan är prioritet 1 i arbetsplanen. **Det gör listan till den bästa öppningsfrågan i ett förvaltarsamtal.**

**c) FAQ fråga 4 kräver spårbarhet som den publika versionen inte kan visa.** Ni ska ange *vad som ligger till grund för bedömningen av utbredning*, *vad som ligger till grund för bedömningen av tillstånd*, och *hur aktuella dessa två bedömningar är*. Kontrollerat 2026-10-19 i länsuttaget från 2026-08-26: det är en verklig lucka, inte bara en effekt av den publika exporten. Av de 832 ytor som har naturtypsstatus fullgod eller icke fullgod har 365 en kommentar. Där statusen sattes 2018–2019 har nästan alla en kommentar (oftast "Restaurerad Life coast benefit 2013-2019"), men av de 472 som sattes 2008–2009 har bara 121 det. Uppgift om när underlaget togs fram (`habitat_period_lastdata_end`) saknas nästan helt. Grunden för de flesta äldre statusar går alltså inte att spåra i NNK. Regeln framåt: ingen ytredigering ska lämna kommentarsfältet tomt.

---

## 3. Flödet — två steg, inte ett

Förvaltarkunskap är i regel andrahandsinformation som du inte själv har verifierat. Den ska inte gå rakt in i den nationella databasen. Använd det tvåstegsflöde KartLitS är byggt för:

```
   FÖRVALTARE                DU                        NNK Ajourhålla
   (Naturvårdsenheten)       (Naturskyddsenheten)      (nationell databas)

   ┌─────────────┐    1     ┌──────────────────┐  3   ┌──────────────────┐
   │ Blankett /  │ ───────► │ WebbGIS-KartLitS │ ───► │ ArcGIS Pro       │
   │ samtal      │          │ granskningslager │      │ ut-/incheckning  │
   │             │          │  = FÖRSLAG       │      │  = SKARPT        │
   └─────────────┘          └──────────────────┘      └──────────────────┘
                                     │  2                      ▲
                                     ▼                         │
                             Avstämning: räcker            Endast det du
                             underlaget? Ska något         står bakom
                             fältkontrolleras först?
```

> **Granskningslagret för D-län.** `LstAB NNK granskning`, som nämns i den nationella Lathund granskning WebbGIS-KartLitS, är **Stockholms läns (AB) eget publicerade lager** — det används som illustrativt exempel i den nationella lathunden ("Se exemplet nedan för Stockholm"), inte ett gemensamt resurslager alla län delar. Enligt `Manual NNK mall för granskning.pdf` (i KartLitS-mallzippen) ska varje län själv begära ett eget uttag ur NNK Ajourhålla, kopiera in det i mallen och publicera ett eget hostat lager, namngivet med länets kod som prefix. Södermanlands eget lager — **`LstD NNK Granskning`**, plus ett tillhörande referenslager för skyddade områden — är byggt och publicerat: länsuttaget hämtades 2026-08-26 och lagren publicerades i Länsstyrelsens interna ArcGIS Enterprise-portal från och med 2026-09-01, med en tillhörande WebbGIS-app skapad via GK Konfigurator. Se `docs/webbgis-publicering.md` för hela publiceringsprocessen. Metadataposten i Geodatakatalogen (informationsklassning, åtkomst- och användningsrestriktioner) höll fortfarande på att stämmas av med GIS-avdelningen per 2026-09-11 — det påverkar inte att lagret går att använda för granskning.

**Varför två steg:**

- Granskningslagret är designat som ett *förslagslager* — dess rullistor heter "Livsmiljötyp, **behov av justering**" och "Tillstånd, **behov av justering**". Det är rätt hemvist för "förvaltaren tror att…".
- Lagret har fält som NNK saknar och som är byggda för just spårbarhet: `faltinventerare`, `egen_bet`, `kommentar_kontroll`, `Kommentar_metod`, `kommentar_livsmil_utbred`, samt `kontroll1–3` och `metod` för vad som återstår att kontrollera.
- Enligt FAQ fråga 9.1 är det granskningslagret som blir underlaget till planen för 2027. Kunskap som stannar där är alltså inte bortkastad — den är levererad.
- Om förvaltarens uppgift senare visar sig fel har du inte kontaminerat den nationella databasen.

**När hoppa direkt till steg 3?** När uppgiften är dokumenterad och du kan hänvisa till källan — ett uppföljningsprotokoll, en ängs- och betesmarksinventering, en skötselplan med daterad statusbeskrivning. Då är det inte hearsay utan ett kunskapsunderlag, och karteringsstatus sätts direkt enligt R3: oftast 2, och 4 bara om ytan själv är inventerad med NV:s metod.

De skriftliga underlag som länsstyrelsen själv har (TUVA, SkötselDOS, länsstyrelsens uppföljningar, uppföljningsplanernas målindikatorer, bevarandeplanerna) är redan kopplade per yta och vägs ihop i R7-förslaget (avsnitt 5). För dem består steget alltså av att granska förslaget: kontrollera villkoret (oftast ortot) och att underlaget verkligen gäller ytan. R7 är fortfarande ett utkast, så även dessa förs in som förslag i granskningslagret tills piloten är klar. Att hoppa direkt till steg 3 gäller främst underlag som förvaltaren har och som inte finns i de registren, t.ex. ett eget uppföljningsprotokoll eller en daterad statusbeskrivning i en skötselplan.

---

## 4. Fältmappning — vilken uppgift hamnar var

Kolumnnamnen i blanketten (`blankett_forvaltarkunskap_nnk.xlsx`) är valda så att de mappar rakt av.

| Vad förvaltaren berättar | Blankettkolumn | Granskningslager (WebbGIS) | NNK Ajourhålla |
|---|---|---|---|
| "Det är rätt livsmiljötyp" | Stämmer livsmiljötyp | `lmt_styrkt` = 1, 2 eller 3 (vad som stöder typen, se nedan), som ger `justering` = *Inget behov av justering*. Ytor granskade före 2026-11-26: `justering` = 1, eller tomt när `granskat` = Ja (beslut 2026-10-20) | `NATURTYP` oförändrad |
| "Jag vet inte om det är livsmiljötypen" | – | `lmt_styrkt` = 4 *Nej, ej styrkt*, som ger `justering` = *Osäker* | `KARTERINGSSTATUS` = 5 Åtgärdas |
| "Det är egentligen 9070, inte 9010" | Föreslagen livsmiljötyp 1–3 | `lmt_styrkt` = 5 *Nej, annan livsmiljötyp*, som ger `justering` = *Ändring till annan livsmiljötyp*; `livsmiljötyp1–3` | `NATURTYP` |
| "Det är inte livsmiljötyp än, men kan bli" | Föreslagen livsmiljötyp 1–3 + Utvecklingsmark = Ja | `justering` = *Ändring till utvecklingsmark*, `livsmiljötyp1–3` blir målnaturtyper | `NATURTYPSS` = 3, `MALNATUR1–3` |
| "Den är i bra skick" | Tillstånd = Gott | `tillstand` (procentfälten behövs inte) | `condition_good` = 100 (`NATURTYPSS` = 1) |
| "Den är igenvuxen / behöver restaureras" | Tillstånd = Icke gott | `tillstand` (procentfälten behövs inte) | `condition_notgood` = 100 (`NATURTYPSS` = 2) |
| "Halva ytan är fin, halva har vuxit igen" | Andel gott / ej gott / osäker (%) | `procent_gott`, `procent_ej_gott`, `procent_osaker` | `condition_good`, `condition_notgood` (%). `condition_unknown` räknar NNK fram som resten. **Driftsatta 15 okt 2026** |
| "Jag vet inte" | Tillstånd = Okänt | `tillstand` = *Okänt (kan ej bedöma)* | `condition_good` = `condition_notgood` = 0 (okänt 100 %), `condition_method` = 4 Otillräcklig kunskap |
| "Gränsen stämmer inte" | Utbredning, behov av justering | `utbredning` | Geometri — **endast om ≥ minsta karteringsenhet** |
| **På vilken grund** hen vet det | Grund för bedömning | `kommentar_tillstand` | `condition_comment` (max 255 tecken), längre text i `KOMMENTAR`. `condition_method` sätts vid överföringen (se *Till NNK:s tillståndsfält*). `metod` och `Kommentar_metod` gäller kontrollen 2027 och förs inte dit |
| **När** hen senast var där | År för föregående bedömning | `habitat_period_lastdata_start` | Startdatum senaste inventering (ÅÅÅÅ-01-01 om bara året är känt). Slutdatum (`habitat_period_lastdata_end`) = datum för din bedömning, se avsnitt 6. Datum för själva tillståndsbedömningen i `condition_date` |
| **Vem** som bedömt | Bedömare | `faltinventerare` | `KOMMENTAR` (namn + roll) |
| **Varför** uppgiften ändras — nästan alltid att kunskapen fanns men aldrig registrerats | — (sätts av dig, se R2 i blanketten) | `forandringsorsak_forslag` (Förändringsorsak, förslag) | `FÖRÄNDRINGSORSAK` |
| "Det borde någon titta närmare på" | Vad ska kontrolleras | `kontroll1–3`, `kommentar_kontroll` | `KARTERINGS` = 5 + `KOMMENTAR` |
| Fri kommentar | Kommentar | `kommentar_tillstand` / `kommentar_livsmil_utbred` | `KOMMENTAR` |

`forandringsorsak_forslag` är granskarens eget förslag och ligger i formulärgruppen *4. Granskning* (flyttad från grupp 1 2026-11-16). Det fylls i sist: 1 Rättning om typen eller gränsen rättats i grupp 1 (även om tillståndet är Okänt), annars utifrån tillståndet i grupp 2, och tomt vid Okänt när inget rättats. Det är skilt från det skrivskyddade källfältet `forandringsorsak`, som visar NV:s nuvarande registrerade värde. Samma tre koder: 1 Rättning, 2 Faktisk förändring, 3 Komplettering. Välj 3 Komplettering i nästan alla fall; 2 bara vid en verklig, daterad förändring på marken.

**Skrivskyddade stödfält.** Granskningslagret har också några fält som länets egen pipeline fyller i (`02_koppla_nnk_skyddskategori.py`). Du ändrar dem aldrig, men de är bra att ha framför sig i samtalet:

| Fält (alias) | Innehåll | Motsvarighet i blanketten |
|---|---|---|
| `prio` (Prioklass NNK (P1-P4)) | Objektets prioritetsklass enligt arbetsplanen 5.2. Går att filtrera på i webbGIS | Kolumn A *Prio* |
| `bevarandeplan_ar` (Bevarandeplan, fastställd (år)) | Året för bevarandeplanens gällande version (fastställd eller senast uppdaterad). Finns för alla 197 områden | Kolumn K *År* (bevarandeplanens årtal) och kolumn L *Bevarandeplan (skrivbord)* |
| `area_ha` (Areal (ha)) | Polygonens areal, 2 decimaler | Kolumn G *Areal (ha)* (summerad per objekt och livsmiljötyp) |
| `naturtyp_kod_text` (Naturtyp (kod + klartext)) | T.ex. "9010 - Taiga" | Kolumn D–E *Kod*, *Livsmiljötyp* |

Blankettens kolumn J *Bevarandestatus* (bevarandetillståndet enligt bevarandeplanen) har ingen egen motsvarighet i lagret. Den är ett skrivbordsunderlag inför bedömningen av `tillstand` och är inget facit. Sedan blankettversion 1.9 finns alla 197 Natura 2000-objekt med, även de som saknar terrester livsmiljötyp (P4 m.fl.).

**Kodvärden för `Vad ska kontrolleras`** (från lathunden, tre likadana rullistor så flera val går att göra): Typiska och karakteristiska arter · Strukturer · Hävd · Funktioner (hydrologi, störningar) · Morfologi (jordart, formationer) · Annan negativ påverkan

**Annan negativ påverkan** (länets avgränsning 2026-12-01, NV har ingen definition): påverkan från ingrepp eller tillförsel som inte är brist på hävd (3) eller ändrad hydrologi (4). Till exempel exploatering, bebyggelse, täkt, slitage och tramp, gödsling eller kvävenedfall, nedskräpning och främmande arter. Skriv i *Kommentar - kontrollbehov* vilken påverkan det gäller. Avgränsningen ändras om NV ger besked.

*Se [Typiska och karakteristiska arter](typiska-arter.html) för artlistor per naturtyp, som stöd när detta väljs.*

**Kodvärden för `Metod för kontroll`**: Fältbesök · Fältinventering (standardiserad metodik) · Skrivbord / Granska mot andra underlag · Annan metod
*Obs: detta fält är framåtsyftande — det anger vilken metod som **bör** användas, inte hur du hittills gjort.*

---

## 5. Beslutsregler — där det går fel

### R1. Igenväxning på grund av utebliven skötsel ändrar inte livsmiljötypen

Detta är den vanligaste och allvarligaste fällan i förvaltarsamtal, eftersom en förvaltare naturligt säger "den ängen är ingen äng längre".

> "Behåll dock livsmiljötypen om en faktisk förändring beror på brist på 'nödvändiga bevarandeåtgärder' – det är inte en giltig anledning att ändra, snarare har länen skyldighet att vidta nödvändiga bevarandeåtgärder. Ytan är då förmodligen i 'Icke gott tillstånd' (restaureringsmark enligt basinventeringsmanualer)."
> — Lathunden, *Vad kan vi ändra på?*

**Rätt hantering:** livsmiljötypen står kvar, `NATURTYPSS` sätts till **2 – Icke fullgod**. FAQ fråga 22 säger samma sak: om prioriterade bevarandevärden håller på att förloras ska de återställas snarare än klassas om, särskilt när orsaken är brist på skötsel, praktiska överväganden eller omfattande störningar.

Konsekvensen om man gör fel: länets areal av hävdberoende livsmiljötyper krymper på papperet, restaureringsbehovet försvinner ur statistiken, och NRF-uppföljningen visar en förbättring som inte finns.

### R2. Förändringsorsak — nästan aldrig kod 2

Handledningen 5.4: attributet finns *"för att kunna identifiera och sammanställa verkliga arealförändringar för livsmiljötyper från kvalitetsförbättrande åtgärder i databasen"*.

| Situation | `FORANDRING` |
|---|---|
| Kunskapen fanns hos förvaltaren men var aldrig registrerad | **3 – Komplettering** |
| Karteringen var fel från början (flygbildstolkningen missade) | **1 – Rättning av felaktig kartering** |
| Naturen har faktiskt förändrats sedan karteringen | **2 – Faktisk förändring av bevarandestatus/naturtypsareal** |

Nästan all förvaltarkunskap är **kod 3**. Slarvar du och sätter kod 2 rapporterar länet in arealförändringar som aldrig hänt.

### R3. Karteringsstatus speglar underlaget, inte din ansträngning

| Underlag | `KARTERINGS` |
|---|---|
| Förvaltarens minnesbild, skötselplan, bevarandeplan, äldre inventering. Även aktuella inventeringar som inte gjorts på just ytan med NV:s metod, t.ex. TUVA (ängs- och betesmarksinventeringen) och länsstyrelsens egna uppföljningar på objektnivå | **2 – Granskad vid skrivbordet** |
| Förvaltaren har faktiskt varit på ytan nyligen och kan bedöma naturtypen | **3 – Besökt i fält** |
| Just den här ytan är inventerad i fält med NV:s metod för basinventering eller uppföljning (t.ex. uppföljning med NNK-ytan som provyta, konsultinventering enligt basinventeringsmanualen), och inventeringen är aktuell | **4 – Inventerad i fält** |
| Du vet att något är fel men inte vad | **5 – Åtgärdas** + obligatorisk kommentar |

Karteringsstatus beskriver hur noga *ytan* är granskad, inte hur bra underlaget är i sig (handledningen 5.3 och tabell 7: 2 = bedömd "baserat på kunskap från t ex andra inventeringar", 4 = "ytan har inventerats i fält med relevant metod inom basinventeringen, uppföljningen eller motsvarande"). TUVA har egen metod och beskriver hela TUVA-objektet, inte NNK-ytan, och ger därför 2. Beslut 2026-10-19.

Handledningen är tydlig med att kod 2 förutsätter att *"underlaget som använts bedöms vara så aktuellt att uppgifterna fortfarande är giltiga"*. En förvaltares minnesbild från 2015 av en hävdberoende mark är sannolikt inte aktuell — då är svaret okänt tillstånd plus kod 5, inte en gissning.

### R4. Osäkerhet dokumenteras, den gissas inte bort

> "Är ni inte säkra, och det inte går att prioritera fältinsatser för att inhämta tillräcklig kunskap om förhållandena idag är det bättre att behålla tidigare bedömning eller till exempel ange att tillståndet är okänt eller inte gott. Dokumentera vad ni är osäkra på, så det kan kontrolleras eller följas upp när det kan prioriteras."
> — FAQ fråga 22

Ett dokumenterat "okänt" med angiven anledning är en fullgod leverans 2026. En gissning är det inte.

### R5. Utvecklingsmark har två formella krav

Lathunden: *"Används målnaturtyper så förutsätts att Naturtypsstatus är satt till 'Utvecklingsmark' och att **Naturtyp utgörs av en icke-natura-naturtyp**."*

Alltså: en yta kan inte samtidigt vara livsmiljötyp 6270 och utvecklingsmark mot 6270. Är den redan livsmiljötyp är den livsmiljötyp — i gott eller icke gott tillstånd. Upp till tre målnaturtyper får anges (`MALNATUR1–3`).

I hela länet har idag bara 87 polygoner en angiven målnaturtyp i den publika exporten (103 i länsuttaget från 2026-08-26). Förvaltarna vet i regel mycket väl vilka ytor som är på väg åt rätt håll — det är en av de mest värdefulla sakerna att fråga om, och FAQ fråga 23 påpekar att ytor med påtaglig utvecklingspotential normalt är högre prioriterade för skydds- och skötselresurser.

**Målnaturtyp på en yta som redan är livsmiljötyp.** Handledningen (avsnitt 5.2) avråder från det, och vill att det i så fall finns en kommentar om varför. I länsuttaget gäller det 17 ytor med status fullgod eller icke fullgod. Popupen visar målnaturtypen, men R7-förslaget tar inte med fältet och väger inte in karterarens kommentar. Gör så här:

1. Läs *Kommentar (NNK)* i popupen. Fältet kan förklara varför värdet sattes.
2. Är målnaturtypen samma kod som ytan (14 av de 17): gör inget. Värdet tillför inget.
3. Är det en annan kod (3 av de 17): behandla det som en öppen fråga om typen, inte som ett mål. Låt typen stå tills underlag visar något annat, skriv i *Kommentar - livsmiljötyp och utbredning* vilken målnaturtyp NNK anger, och ta frågan med i fältbesöket eller till förvaltaren.
4. Visar sig ytan vara den andra typen: välj *Ändring till annan livsmiljötyp*. Är den ingen livsmiljötyp än, men kan bli det: följ de två kraven ovan. Står typen kvar bör målnaturtypen tas bort när ändringarna förs in i NNK.

### R6. Utpekade livsmiljötyper har ett särskilt skydd

> "Vi har ett särskilt ansvar för livsmiljötyper som legat till grund för utpekandet av ett Natura 2000-område och som tidigare har rapporterats för området. Det samma gäller prioriterade bevarandevärden som är en del av syfte och skäl för ett beslut om naturreservat. Livsmiljötyper som utgör prioriterade bevarandevärden bör karteras mer noggrant och **enbart ändras om tidigare bedömningar är uppenbart fel eller det faktisk skett en förändring**."
> — FAQ fråga 19

Kontrollera därför alltid bevarandeplanen innan du ändrar en utpekad typ. Länken finns i WebbGIS-lagret *NV Natura2000 områden*, raden `BEVPLAN` i attributtabellen.

### R7. Regelstyrd skrivbordsbedömning av naturtypsstatus — UTKAST

> **Utkast 2026-09-29.** Regeln används inte skarpt förrän piloten nedan är genomförd och fältkontrollerad. Bedömningar enligt R7 förs in som **förslag i granskningslagret**, inte direkt i NNK.

**Varför:** 6 847 av länets 7 673 delytor med Natura-naturtyp har *Ej bedömd status* (publika NNK-uttaget). De flesta kommer från BIDOS och har aldrig fått sin naturtypsstatus satt. Handledningen säger att naturtypsstatus ska uppdateras "om det är möjligt", och FAQ 13 godtar äldre underlag när risken för förändring är låg. Där underlaget räcker kan naturtypsstatus alltså sättas vid skrivbordet.

**Gäller:** ytor med Natura-naturtyp och Naturtypsstatus 5. Gäller **inte** marina typer (1110–1170, FAQ 16/29) eller obestämda/osäkra koder — de behöver typbestämning först.

**Förutsättning för alla grupper — typen ska vara rimlig.** Minst ett underlag som är nyare än karteringen och oberoende av den ska stödja typen: TUVA-objekt med samma typ, bevarandeplan som anger typen i området och själv anger sitt underlag (se *Bevarandeplanen som underlag* nedan) eller fältprotokoll. **Fynd av typiska arter räknas bara tillsammans med något av dessa** (ändrat 2026-11-20). Fynden i Artportalen är slumpvisa och ingen systematisk inventering, koordinaterna kan vara osäkra, och många T- och K-arter finns i flera livsmiljötyper. Ensamma står de i förslaget som indikation ("bara indikation, inget annat underlag"). Ändringen flyttade 352 ytor till *Typ ej styrkt*. **Gammalt fältstöd** (2026-11-20): ligger ytan till minst 90 % i ett TUVA-objekt med samma typ, men TUVA är äldre än karteringen (ÄoB 2002–2004), byggde basinventeringen typen på TUVA. Det är karteringens eget fältunderlag och ingen ny bekräftelse, men mer än en ren flygbildstolkning. Ytan får då *Till fält*: typen behålls som livsmiljötyp (klassning 1), tillståndet är okänt, och gammalt underlag ger aldrig fullgod, inte heller när ortot ser bra ut. Gäller 408 ytor som tidigare var *Typ ej styrkt*. För sjötyperna (3110–3160) räknas typiska arter för hela sjön, alltså alla sjöytor som rör varandra inom området, eftersom hela sjön är en livsmiljötyp (NV:s limniska FAQ). Ortofoto får inte motsäga den. BIDOS-ytor prövas mot gällande vägledning (för 9010 och 9050 versionen från februari 2026). Saknas nyare stöd blir utfallet *Typ ej styrkt*: R7 bedömer inte tillståndet, men **typen behålls** (FAQ 22: ändra en tidigare bedömning bara med mer kunskap; är ni osäkra, behåll den och ange tillståndet som okänt). Förslaget blir *Livsmiljötypen styrkt?* = Ja, egen prövning, justering 1, tillstånd Okänt och kontroll i fält (ändrat 2026-11-26; tidigare 4 Osäker och klassning 3, vilket nedgraderade 4 675 ytor utan ny kunskap). Det gäller oavsett om ytan har naturtypsstatus eller *Ej bedömd*; *Ej bedömd* är det normala i basinventeringen (90 % av BIDOS-ytorna med Natura-naturtyp) och säger inget om hur säker typen är. Bara om IR-ortot eller annat underlag motsäger typen: *Nej, ej styrkt*, Karteringsstatus 5 (*Åtgärdas*) och en kommentar.

**Registrering:** Karteringsstatus 2 (R3; även när TUVA eller en uppföljning avgör, eftersom bedömningen görs vid skrivbordet), Förändringsorsak 3 (R2). Kommentaren anger delregel (t.ex. "R7A") och källor med år.

**Utfall:** varje delregel ger *fullgod*, *icke fullgod* eller *till fält*. *Till fält* är ett fullgott utfall — FAQ 11 säger att man ska invänta NV:s och HaV:s metoder där tillståndet inte är tydligt (R4).

| Grupp (regel) | Typer |
|---|---|
| **Hävd** (R7A) | 1630, 4030, 5130, 5133, 6110, 6210, 6230, 6270, 6280, 6410, 6430, 6510, 8231, 9070, 9071, 9072 |
| **Skog** (R7B) | 2181, 9006, 9008, 9009, 9010, 9020, 9030, 9050, 9060, 9080, 9110, 9160, 9162, 9180, 9190, 9740, 9750 |
| **Våtmark** (R7C) — myr, våtmark, sjö | 3110, 3130, 3150, 3160, 3260, 7110, 7111, 7140, 7141, 7142, 7230, 7231 |
| **Stabila** (R7D) — strand, klippa, skär | 1220, 1230, 1232, 1620, 1621, 1640, 8210, 8220, 8230, 8232 |

> **Grupp är inte batch.** Batcherna S, A, B, C och D i arbetsplanen är arbetsordningen per Natura 2000-område. Grupperna ovan avgör vilken delregel som gäller för en enskild yta, och ett område innehåller ytor från flera grupper. Gruppen visas i popupen som *Bedömningsgrupp (R7)*.

#### R7A · Hävd

| Utfall | Villkor |
|---|---|
| Fullgod | Obruten hävd dokumenterad från att typen sattes till i dag (stödregister/miljöersättning de senaste tre åren, skötselavtal, SkötselDOS från 2020, eller välhävdad TUVA från 2020), ett aktuellt belägg för tillståndet (TUVA från 2020 utan negativa noteringar, eller en uppföljning högst 10 år gammal med alla punkter bra eller *utmärkt hävd*; för trädklädd betesmark 9070 även en inventering av skyddsvärda träd högst 10 år gammal som visar grova träd och efterträdare), och orto/IR-orto utan igenväxning, plöjning eller tecken på gödsling. |
| Icke fullgod | Hävden har upphört eller haft avbrott i tre år eller mer, ortot visar igenväxning, eller en uppföljning högst 10 år gammal anger att *akuta åtgärder krävs*. Typen behålls (R1). |
| Till fält | Underlagen motsäger varandra; hävd belagd men inget aktuellt belägg för tillståndet (TUVA före 2020, eller en uppföljning som anger att *åtgärder krävs*); hävd som har tagits upp igen efter ett uppehåll; 6430 där hävdberoendet är osäkert (ofta inte hävdberoende längs vattendrag). |

**Underlag för hävden — jordbruksskiften.** Granskningslagret har fältet *Hävd enligt jordbruksskiften* (`havd_skiften`), framräknat ur Jordbruksverkets årslager av jordbruksskiften 2015–2025 (grödkoder för bete och slåtter). Ett år räknas som hävdat när minst 50 % av ytan ligger på bete- eller slåtterskifte.

| Värde | Betyder | Så används det i R7A |
|---|---|---|
| Ja | Hävd varje år från typens startår, eller från 2015 | Uppfyller hävdvillkoret för *fullgod*. Kontrollera ändå orto och TUVA. |
| Delvis | Hävd vissa år men inte obrutet. Fältet *År utan bete/slåtter* visar vilka år som saknas | Ett enstaka luckår 2015 är troligen en brist i skiftesdata (färre skiften det året), inte ett uppehåll. Tre år eller mer utan hävd ger *icke fullgod* — utom när hävden har tagits upp igen och pågått minst tre år i följd fram till senaste skiftesåret (t.ex. efter en restaurering). Då är hävden inte upphörd, men tillståndet efter uppehållet är okänt: *till fält*. |
| Del av ytan (ny 2026-11-26) | Bete eller slåtter (nästan) varje år, men på 25–50 % av ytan | Ytan betas, men bara en del ligger på stödberättigat bete. Vanligt i 9070 och andra trädrika betesmarker, där trädrika partier räknas bort, och där Länsstyrelsen betar på egna avtal. Varken *Ja* eller *Nej* i R7A: jämför med SkötselDOS, TUVA och orto. Tidigare *Nej*, vilket gav *icke fullgod* på falsk grund (67 ytor, t.ex. Lindön 9070 med bete på 42 % i skiftena och 100 % i SkötselDOS). |
| Nej | Minst 10 % av ytan ligger på ett jordbruksskifte något år 2015–2025, men inget år ligger hälften av ytan på bete eller slåtter | Ytan ligger alltså delvis i jordbrukets stödsystem, men inte som betesmark eller äng – oftast åker eller vall. På skogs- och myrytor betyder det oftast bara att en kant av ytan ligger på åker, så värdet säger lite där. På hävdberoende typer tyder det på att hävden har upphört (eller att marken inte söks stöd för som betesmark): pröva *icke fullgod* mot ortot. Under 10 % räknas inte som träff, och ytan blir *Oklart* (ändrat 2026-10-13). |
| Oklart | Ingen skiftesträff alls | Bete utan stöd syns inte i skiftesdata. Inget belägg åt något håll — *till fält* om inget annat underlag finns. |

**Översvämningsår (ny 2026-10-23).** På strandängar och fuktängar (1630, 6410 m.fl.) hör återkommande översvämning till funktionen. Ett år då marken stod under vatten och inte kunde betas eller slås saknas ofta i skiftena, men är inte upphörd hävd. Ser du i ortot eller annat underlag att luckorna sammanfaller med översvämning kan du sätta tillståndet utifrån hävden övriga år, även om R7-förslaget blev *icke fullgod* eller *blandat*. Skriv det i *Kommentar – Tillstånd* med år och källa. Är du osäker: *till fält* med kontrollen Hävd eller Funktioner.

**Gödsling syns inte direkt i ortot.** IR-ortot visar hur kraftigt vegetationen växer, inte varför. Gödslad eller insådd gräsmark blir jämnt klarröd, som åkrarna intill, medan ogödslad naturbetesmark är mattare rosa till rödbrun och fläckig (se *Så läser du IR-ortot* i bedömningsguiden). Det är en indikation, inget belägg: sen sommar, fuktig mark och kvävefixerare ger också kraftig rodnad. Bättre underlag för gödsling är TUVA:s påverkansnotering (*produktionshöjande påverkan*), grödkoden i skiftena (vall) och förvaltarens kunskap.

*Vall senaste året* (grödkod 49, 50) är åkermark och en varningssignal, till exempel för 6270 och 6410, inte belägg för hävd. Skiftesdata ersätter inte skötselavtal och SkötselDOS, men täcker alla ytor och alla år på samma sätt.

**Underlag för hävden — TUVA.** Granskningslagret har också TUVA-fält (`tuva_objekt_id`, `tuva_inv_ar`, `tuva_havdstatus`, `tuva_havdregim`, `tuva_igenvaxning`, `tuva_naturtyp`, `tuva_paverkan`). De kommer från Jordbruksverkets ängs- och betesmarksinventering, senaste inventering per objekt (uttag 2026-08-21), och kopplas till den NNK-yta som objektet överlappar mest, med samma tröskel som för sitecode (minst 1 % av ytan eller 0,25 ha). 2 425 av länets 15 837 ytor har träff, och 1 964 av dem inventerades före 2011. TUVA beskriver marken som den var vid inventeringen, skiftena visar om den hävdats år för år 2015–2025. Använd dem tillsammans:

*Vad som syns i popupen (sedan 2026-11-03):* sektion 8 visar bara TUVA-objekt, inventeringsår och länken *Öppna i TUVA*, och raden *TUVA* i sektion 2b visar år och hävdstatus utan procent. Hävdregim, igenväxning, påverkan och naturtyper finns kvar i lagret och används av R7-förslaget, men visas inte, eftersom de gäller hela TUVA-objektet och inte NNK-ytan. Behöver du dem för tabellen nedan, läs dem i TUVA:s objektrapport via länken.

| Läge | Så används det i R7A |
|---|---|
| TUVA från 2020, välhävdad, utan negativa noteringar | Uppfyller TUVA-villkoret för *fullgod*, och räknas som belägg för hävd även där skiftena saknas (bete utan stöd). Gränsen 2020 är densamma som i KartLits-underlaget. |
| TUVA från 2020 med negativ notering | Hävden kan vara belagd, men tillståndet är inte det: *till fält*. Visar TUVA-objektet tydlig igenväxning på en del av objektet gäller det även när hävdstatusen är *Välhävdad* — procenten i hävdstatusen avser objektet, inte NNK-ytan. |
| TUVA före 2020, högst 15 år | Styrker typen och att marken hävdades då, men räcker inte för *fullgod*. Tillståndet avgörs av skiftena och ortot. Ger de inget tydligt svar: *till fält*. |
| TUVA äldre än 15 år | Räknas inte som aktuellt underlag. Finns inget annat underlag (skiften *Oklart*, inget skötselavtal eller SkötselDOS, ortot otydligt) blir utfallet ***till fält***. Gäller även när TUVA-objektet ser välhävdat ut. |
| Negativ notering i TUVA | *Ingen hävd*, *Ohävdad (restaurerbar)*, *Ej aktuell*, igenväxning *Tydlig* eller *Igenväxt*, tydlig produktionshöjande påverkan (gödsling) eller tillskottsutfodring. Igenväxning och påverkan läser du i objektrapporten (*Öppna i TUVA*), inte i popupen. Pröva *icke fullgod* mot skiftena och ortot. Visar skiftena *Ja* efter inventeringsåret kan hävden ha tagits upp igen: *till fält*. |
| Skiften *Oklart* men TUVA-träff | 307 ytor. Bete utan stöd syns inte i skiftena men kan finnas i TUVA. Välhävdad TUVA från 2020 räknas som belägg för hävd i dag; äldre TUVA visar bara hävden vid inventeringen. |
| Skiften och TUVA säger emot varandra | T.ex. skiften *Ja* och TUVA *Ingen hävd*, eller skiften *Nej* (eller *Delvis* med tre år eller mer utan hävd) och TUVA från 2020 *Välhävdad*: *till fält*. |

Fältet visar det TUVA-objekt som täcker mest av ytan. Överlappar ytan flera objekt (`tuva_antal_objekt` > 1, 169 ytor) ska de andra också kontrolleras i TUVA. Naturtyperna i `tuva_naturtyp` gäller hela TUVA-objektet, inte NNK-ytan, och visas inte i popupen. Samma typ där räknas som ett av beläggen för att typen är rimlig (förutsättningen ovan), men säger inget om var i objektet den ligger. TUVA har inga strukturerade uppgifter om skötselbehov, bara fritext i objektrapporten (länken *Öppna i TUVA* i popupen).

**Sammanhang — åtgärdsprogrammen för hotade arter (ÅGP).** *Ny 2026-11-11.* Sektion 2b har fyra rader ur ÅGP-materialet på G: (`agp_*`): särskilt skyddsvärda träd, rikkärrsinventeringen 2008–2011, ÅGP-arter i ytan och antal ÅGP-dokument för området. De påverkar inte R7-förslaget. Använd dem som stöd för att typen är rimlig (t.ex. grova träd och efterträdare i 9070) och när du väljer vad som ska kontrolleras i fält. De ersätter inte belägget för hävd.

**Underlag för hävden — SkötselDOS.** Sedan 2026-10-01 har granskningslagret fält ur Metrias SkötselDOS-uttag. `skdos_havd_typ` och `skdos_havd_senaste_ar` visar utförd bete eller slåtter enligt reservatsförvaltningen (424 ytor, 150 hävdberoende; åtgärderna ska sedan 2026-10-20 täcka minst 10 % av ytan, andelen i `skdos_andel_overlapp`). Det är det underlag som skiftena saknar för bete utan stöd. `uppf_*` sammanfattar uppföljningspunkterna för naturtyper (målindikatorer, 2015–2022) inom ytan (101 ytor).

**Underlag för tillståndet — länsstyrelsens uppföljningar.** *Ny 2026-10-14.* Daterade uppföljningar som länsstyrelsen själv låtit göra, t.ex. ängs- och betesmarksuppföljningen 2018 (hävdstatus per lokal: *utmärkt hävd*, *åtgärder krävs*, *akuta åtgärder krävs*) och strandängsuppföljningen 2019 (andel provytor med typiska och negativa arter). De kopplas per område och naturtyp; uppföljningar utan naturtyp gäller områdets hävdtyper. Högst 10 år gamla: *akuta åtgärder krävs* ger *icke fullgod* (villkor: att ortot inte visar att bristerna åtgärdats sedan dess), *åtgärder krävs* hindrar *fullgod*, *utmärkt hävd* räknas som aktuellt belägg. Uppföljningar där bara GPS-punkter finns kvar (rikkärren 2008) används inte.

| Läge | Så används det i R7A |
|---|---|
| SkötselDOS bete/slåtter senast 2020 eller senare | Belägg för hävd, likvärdigt med skiften *Ja* för de år som står i SkötselDOS. Tillsammans med typen rimlig och utan negativ notering: kandidat till *fullgod*. |
| Skiften *Nej*/*Oklart* men SkötselDOS bete | 53 hävdberoende ytor. SkötselDOS väger tyngre än skiftena för bete utan stöd. Kontrollera att åtgärden verkligen ligger på ytan (ortot) och inte bara på reservatet. |
| SkötselDOS utan år eller äldre än 2020 | Visar att ytan har skötts, men inte att den sköts nu. Avgörs av skiftena och ortot, annars *till fält*. |
| Uppföljning med punkter *Dålig* | 17 ytor. Pröva *icke fullgod* för de målindikatorer som brister. Punkterna är från 2015–2022, så kontrollera om skötseln ändrats sedan dess. |
| Uppföljning med enbart *Bra* | Stöd för *fullgod*, om uppföljningen är högst 10 år gammal. |

Åtgärder i SkötselDOS är ibland ritade större än den yta som faktiskt betas. Åtgärder på 200 ha eller mer är därför bortfiltrerade, men en stor fålla kan fortfarande täcka skog som inte betas.

#### R7B · Skog

| Utfall | Villkor |
|---|---|
| Fullgod | Ingen avverkning, gallring eller dikning sedan karteringen (Skogsstyrelsens avverkningsanmälningar och utförda avverkningar, laserdata, orto). Fri utveckling säkerställd (reservat, biotopskydd, naturvårdsavtal). Minst ett stöd för strukturerna, t.ex. sluten äldre skog i laserdata eller typiska arter i Artportalen. **Gäller inte 9010 och 9050**, se nedan. |
| Icke fullgod | Avverkning, gallring, dikning eller granplantering i lövtyper inom ytan efter karteringen. För 9740 och 9750 även dikning eller reglering. |
| Till fält | Ingen synlig påverkan, men strukturerna går inte att bedöma vid skrivbordet (t.ex. död ved i 9010 och 9050 enligt de nya kraven, se nedan). |

**Undantag: 9010 och 9050 kan inte bli fullgod vid skrivbordet.** Gäller 9010 med undertyperna 9006, 9008 och 9009, 9050, och den obestämda koden 9830 (9050/9010). Enligt NV:s vägledningar från 2026-02-19 ska en förekomst uppfylla *samtliga* klassningskrav för att vara livsmiljötypen. Död ved är ett av dem, alltså ett krav för typen och inte bara en del av tillståndet:

- **9010 Taiga:** en påtaglig mängd död ved som har varit död längre än ett år (bedöms efter de ekologiska förutsättningarna på platsen), och död ved av särskild betydelse för taigans arter, t.ex. grov död ved, förrötade lågor, ved i flera nedbrytningsstadier, senvuxen eller brandpåverkad ved. Kvalitetskravet gäller inte lövsuccessioner, mängdkravet gäller alltid.
- **9050 Örtrik skog med gran:** död ved som har varit död längre än ett år och som är av olika kvaliteter.

Död ved går inte att fastställa vid skrivbordet, varken i laserdata, orto eller registren. Därför:

| Läge | Utfall |
|---|---|
| Avverkning, gallring eller dikning efter karteringen | *Icke fullgod*, som för övriga skogstyper. |
| Ingen synlig påverkan | *Till fält*, även om laserdata visar sluten äldre skog och typiska arter finns. |
| Ingen synlig påverkan och indirekt stöd för död ved (vedlevande signal- eller rödlistade arter i Artportalen, fältbeskrivning, skötselplan) | *Till fält*, med kommentaren *typen trolig, död ved ej kontrollerad*. Prioritera ytan i fält. |

**Svar från NV (2026-10-09, preliminärt).** Frågan om befintliga NNK-ytor (karterade mot 2011 års kriterier) ska prövas om mot 2026-kriterierna ställdes via KartlitsN2000. NV svarar att de nya kriterierna inte bara gäller nya förekomster, men att NV lutar åt en generell riktlinje: det som redan är bedömt som 9010 behöver inte prövas mot de nya kriterierna, om man inte har uppenbar kännedom om något som gör att ytan avviker mycket. Ett samlat budskap ska ges på temawebbinariet i november. Hur en yta ska redovisas medan död ved inte är bekräftad, och om en yta som inte klarar död ved-kraven ska redovisas som minskad utbredning eller som inte gott tillstånd, har NV inte svarat på än. NV:s fältmanual testas i mitten av oktober och ska vara klar före årsskiftet, för användning 2027.

Tills budskapet i november finns behandlas alla 9010- och 9050-ytor enligt tabellen ovan. Blir riktlinjen som NV lutar åt gäller död ved-kravet inte typen för befintliga ytor. Då behöver undantaget ovan och förutsättningen *typen ska vara rimlig* för 9010 omprövas.

**Underlag för skogen — laserdata.** Granskningslagret har laserfält för skogsytorna (gruppen Skog, 2 918 ytor), framräknade ur Skogsstyrelsens Skogliga grunddata (10 m-raster). Länet är laserskannat två gånger: första nationella skanningen 2010–2012 och Laserdata Skog 2020 (på några ställen 2023). Nästa skanning av Södermanland görs 2026. Bara pixlar som ligger helt inom ytan räknas. 158 ytor är för små (färre än tre hela pixlar) och har tomma fält. Värdena är skattningar från en modell, inte mätningar i fält.

| Fält | Betyder | Så används det i R7B |
|---|---|---|
| `laser_hojd_medel` (dm), `laser_volym_medel` (m³sk/ha), `laser_grundyta_medel` (m²/ha), `laser_diameter_medel` (cm) | Medelvärde för ytan i den senaste skanningen (`laser_skanning_ar`) | Stöd för *sluten äldre skog*, ett av stöden för strukturerna vid *fullgod*. Volym och diameter skiljer gammal grov skog från tät medelålders skog bättre än höjden, som planar ut tidigt. Jämför mot typens median i länet: för 9010 är den 16 m, 161 m³sk/ha och 20 cm; för 9050 och 9060 kring 24 m, 360–400 m³sk/ha och 32 cm. |
| `laser_hojdforandring_medel` (dm) | Medelhöjden i senaste skanningen minus den äldsta, under `laser_forandring_period` (t.ex. 2010-2020). Negativt = sänkning | Normal tillväxt ger några dm till 1–2 m (median +0,7 m). Sänkning i medelvärdet tyder på ingrepp eller störning i en stor del av ytan. |
| `laser_andel_sankt` (%) | Andel av ytan där höjden sjunkit mer än 5 m mellan skanningarna | Fångar avverkning och kraftig gallring, även ingrepp som inte krävt anmälan, och störningar som storm och granbarkborre. |
| `laser_flagga` | *Möjlig avverkning*: minst 10 % av ytan eller minst 0,1 ha sänkt. *Möjlig gallring*: grundytan har minskat minst 3 m²/ha och 15 % medan medelhöjden inte sjunkit mer än 1 m. *Osäker (lövat/olövat)*: se begränsningar nedan | Flaggad yta prövas mot orto och Skogsstyrelsens underlag. Bekräftas ingreppet efter karteringen: *icke fullgod*. Kan orsaken vara naturlig störning (storm, brand, insekter): *till fält*, eftersom det kan vara en del av typens dynamik. Flaggan ensam räcker aldrig för *icke fullgod*, den pekar bara ut ytan för kontroll. Tom flagga är inget belägg för att inget har hänt, se nedan. |

*Rastren i webbGIS:et.* *SKS Skogliga Grunddata 3.1 – Grundyta_gron* har ingen användbar legend; den visar bara rastrets tekniska värdeintervall (−2 147 483 648 till 2 147 483 647). Läs den så här: ljust gult är låg grundyta (gles eller ung skog, hygge), mörkgrönt är hög grundyta (tät, grov skog), och ofärgat är vatten, öppen mark eller ingen data. Grundyta (m²/ha) är summan av stammarnas tvärsnittsyta i brösthöjd, alltså inte trädhöjd. Hög grundyta betyder mycket virke per hektar och går ofta men inte alltid ihop med hög skog. Skalan är relativ och har inga klassgränser, så siffror per yta läser du i popupen (`laser_grundyta_medel`). Är du osäker på riktningen: klicka på ett hygge och en gammal skog och jämför värdena.

*Avverkning och gallring.* Skogsstyrelsens avverkningsinformation (avverkningsanmälningar och utförda avverkningar, som tas fram ur satellitbilder varje år) är det snabbaste underlaget och täcker tiden efter 2020, som laserdata inte gör förrän nästa skanning. Laserdata kompletterar: den mäter höjd och täthet direkt och fångar ingrepp som inte kräver anmälan och gallringar som satellitdetekteringen missar. Trösklarna är låsta sedan 2026-10-09. Kalibrerat mot utförda avverkningar mellan skanningarna (23 ytor med avverkning på minst 0,1 ha eller 10 % av ytan) flaggas 13 av 23, och 13 av 70 flaggade ytor finns i Skogsstyrelsens register. Strängare trösklar prövades: med kravet minst 10 % *och* minst 0,1 ha sänkt flaggas 24 ytor, men bara 6 av de 23 avverkade fångas, och precisionen stiger bara till 25 %. Bättre precision går inte att få med trösklarna, eftersom facit är ofullständigt: registret bygger på satellitbilder och saknar mindre ingrepp, stormfällning, röjning och död skog, som alla syns som sänkt höjd i laserdata. De 57 flaggade ytorna utan träff i registret kan alltså vara verkliga förändringar, naturliga störningar eller naturvårdsåtgärder, och ska kontrolleras i orto. Därför ger laserflaggan ensam aldrig *icke fullgod*: R7-förslaget sätter då låg säkerhet med villkoret att ingreppet syns i ortot, och först en utförd avverkning i registret som laserdata också flaggar ger hög säkerhet. Gallringsflaggan går inte att kalibrera på samma sätt, eftersom gallringar inte finns i registret. Trädhöjdslagren i webbGIS (*SKS Trädhöjd 3_1*, röd och grön) är två färgskalor av samma höjd och inget förändringsskikt. De visar hur skogen ser ut men är inget belägg för ingrepp. (Trädhöjdslagren togs bort ur appen före 2026-10-19.)

*Naturvårdsbränning (ny 2026-10-20).* En naturvårdsbränning eller brandefterliknande åtgärd sänker höjden i laserdata och kan ge utslag i Skogsstyrelsens satellitdetektering, men den är en åtgärd för typen, inte ett ingrepp. I 9010 är branden en del av typens funktion. Fälten `skdos_brand_typ`, `skdos_brand_ar` och `skdos_brand_andel` visar utförda bränningar och brandefterliknande åtgärder i SkötselDOS som täcker minst 10 % av ytan (LIFE Taiga, Life2Taiga, LIFE Coast Benefit m.fl.; 115 ytor). R7-förslaget räknar då inte laserflaggan som ingrepp om bränningen gjordes senast samma år som den senaste skanningen (eller om året saknas), och inte en utförd avverkning i registret som ligger högst ett år från bränningen. I stället blir det en kontroll: jämför ortot före och efter. Exempel: Fjällmossen brändes 2015 inom LIFE Taiga, mellan skanningarna 2010 och 2020, och flaggades tidigare som *möjlig avverkning*.

*Våtmarksåtgärder (ny 2026-10-23).* Länsstyrelsens våtmarksåtgärder i skyddade områden (våtmarkssatsningen, märkta *VÅMÅ* i SkötselDOS) är åtgärder för typen, inte ingrepp. En utförd hydrologisk åtgärd – igenlagda diken, återvätning – som täcker minst 10 % av ytan gör att R7B inte räknar ett dike som ingrepp (9740/9750), och inte heller laserns sänkta höjd om åtgärden gjordes senast samma år som skanningen eller om året saknas: träd kan dö när vattennivån höjs. I stället blir det kontroller i ortot och terrängskuggningen. Har ett dike eller en laserflagga förklarats på det sättet blir utfallet aldrig *fullgod* utan *till fält*, eftersom åtgärdens effekt inte syns vid skrivbordet. 225 NNK-ytor har en hydrologisk åtgärd i SkötselDOS, 204 av dem utförd, mest skog och fuktängar. Året saknas i SkötselDOS och tas ur åtgärdsnamnet eller ur en genomgång av länsstyrelsens VÅMÅ-mappar per område; en åtgärd efter skanningen förklarar inte en sänkning före den.

**Underlag för skogen — Skogsstyrelsens register (2026-10-08).** Granskningslagret har fält ur Skogsstyrelsens öppna register för alla ytor: utförd avverkning (`skr_utford_ar`, `skr_utford_typ`, `skr_utford_ha`), avverkningsanmälan (`skr_anmald_ar`, `skr_anmald_typ`, `skr_anmald_ha`) och biotopskydd eller naturvårdsavtal som täcker minst halva ytan (`skr_skydd`, `skr_skydd_ar`). En avverkning eller anmälan räknas om den täcker minst 0,1 ha eller 10 % av ytan, samma tröskel som kalibreringen av laserflaggan. 109 av länets 2 918 skogsytor har en utförd avverkning på ytan (de flesta 2021–2025), 14 har en aktuell anmälan och 21 har biotopskydd eller naturvårdsavtal.

| Läge | Så används det i R7B |
|---|---|
| Utförd avverkning efter karteringen | *Icke fullgod*, om ortot bekräftar ingreppet. Flaggar laserdata samma yta är underlaget starkt. |
| Avverkningsanmälan | Inget belägg för ingrepp — anmälan säger att avverkning *får* ske. Kontrollera i ortot och i lagret *SKS Avverkningsinformation* om den är utförd. |
| Biotopskydd, naturvårdsavtal eller naturreservat | Fri utveckling säkerställd, ett av villkoren för *fullgod*. Saknas skydd: *till fält*. |

**Begränsningar:**
- **Död ved** syns inte tillförlitligt i laserdata. För 9010 och 9050 är död ved ett klassningskrav (vägledningarna februari 2026). Laserdata kan stödja sluten äldre skog, men utfallet blir alltid *till fält*, se undantaget ovan.
- **Trädslag.** Laserdata skiljer inte gran från löv. Granplantering eller granföryngring i lövtyper (9020, 9160, 9180, 9190 m.fl.) bedöms med Nationella marktäckedata och satellitdata, inte laser.
- **Lövat eller olövat läge.** Delar av länet skannades 2010 i lövat läge och allt 2020–2023 i olövat. I lövträd ger det skenbar sänkning och minskad grundyta. I lövdominerade typer (9020, 9080, 9110, 9160, 9162, 9180, 9190, 9750) där den äldsta skanningen var lövad ersätts därför flaggan med *Osäker (lövat/olövat)* (115 ytor). Pröva dem i orto.

#### R7C · Våtmark

*Igenlagda diken (ny 2026-10-23).* Har en myr diken men en utförd hydrologisk åtgärd i SkötselDOS (våtmarkssatsningen), blir förslaget *till fält* i stället för *icke fullgod*: dikena är igenlagda och tillståndet beror på om åtgärden har fått effekt, vilket först syns efter några år. Kontrollen är att jämföra ortot före och efter åtgärden.

| Utfall | Villkor |
|---|---|
| Fullgod | Myr och kärr: inga diken, torvtäkt eller vägar i eller i anslutning till ytan (IR-orto, laser) och ingen igenväxning. Sjöar och vattendrag: ekologisk status god eller hög i VISS och opåverkad hydromorfologi. |
| Icke fullgod | Diken som påverkar ytan, VISS-status måttlig eller sämre på grund av faktorer som är avgörande för typen, eller rikkärr där nödvändig hävd har upphört. |
| Till fält | Rikkärr (7230) generellt, om provytedata saknas eller ger en blandad bild. |
| Avvaktar riktlinjer | Sjöar och vattendrag, se nedan. Tabellen över VISS längre ner gäller först när HaV/NV:s riktlinjer finns. |

**Underlag för rikkärr – RestoREDs florauppföljning 2022 (2026-10-20).** LIFE RestoRED följde upp floran i fyra rikkärr i juni 2022, före restaureringen: Bärstakärret, Lenellstorpskärret, Pilgöljan och Sjösakärren. Metoden var Naturvårdsverkets manual för uppföljning av myrar, med cirka 50 provytor per område och typiska och negativa indikatorarter registrerade per provyta. Provytorna är kopplade till NNK-ytorna, och R7C använder andelen provytor med typisk respektive negativ art när ytan har minst 10 provytor:

| Provytorna visar | Utfall |
|---|---|
| Typisk art i högst 10 % och negativ art i minst 50 % | *Icke fullgod*, säkerhet medel. Finns också dike blir säkerheten medel i stället för låg |
| Typisk art i minst 50 % och negativ art i högst 30 % | *Fullgod*, säkerhet medel, om IR-ortot inte visar igenväxning sedan 2022. Finns dike räknas provytorna som motargument |
| Annat | *Till fält* |

Datan beskriver läget före restaureringen. Villkoret är därför alltid att RestOREDs uppföljning efter restaureringen inte visar annat. Projektets milstolpe D2.1 kräver att den uppföljningen görs i minst ett område per län senast september 2026 och redovisas i NNK. Provytor som ligger i en NNK-yta av annan typ och har typiska rikkärrsarter ger kontrollen *pröva gränsen mot 7230*.

**Underlag för sjöar och vattendrag (2026-10-08).** Ekologisk status 2022–2027 finns i webbGIS:et i gruppen *Vatten (VISS)*: sjöar, vattendrag och avrinningsområden. Små sjöar är oftast inte egna vattenförekomster och saknas då i sjölagret. Utfallet blir då *till fält*. VISS-statusen för avrinningsområdet får bara användas som indicier: måttlig eller sämre status med näringspåverkan i området skrivs i kommentaren ("till fält, sannolikt påverkad"), men räcker aldrig ensam för *fullgod* eller *icke fullgod*. Kemisk status används inte, eftersom den är "ej god" nästan överallt på grund av kvicksilver.

**Akvatiska livsmiljötyper, besked från HaV och NV (2026-11-04).** HaV:s besked 2026-11-02 och FAQ om akvatiska livsmiljötyper 1.1 (2026-11-03): gör inga nya eller ändrade polygoner, och uppdatera inte vattendragens avgränsning enligt bankfullbredd. Nationellt underlag för limniska typer kommer tidigast 2028. Ange livsmiljötyp i befintliga polygoner och dokumentera vilka förekomster som saknar polygon och var tillståndet är okänt. Vänta med tillståndet: HaV och NV ger riktlinjer för skrivbordsbedömning senare i höst, och fältbesök bedöms inte möjliga inom uppdraget utom som stickprov. Beslut 2026-11-05: R7 bedömer därför inte tillståndet för sjöar och vattendrag (3110–3160, 3210, 3220, 3260). Ytor med *Ej bedömd* får utfallet *avvaktar riktlinjer*, och i formuläret står Tillstånd som Okänt. Ytor med status får *ej omprövad* och statusen står kvar. *Typ ej styrkt* finns kvar, eftersom typen får prövas. VISS och MVM står kvar i motivet som upplysning. Regeln tas bort när riktlinjerna finns.

*Fält i granskningslagret (D2.5, kopplade sedan 2026-10-09):* `viss_id`, `viss_ekostatus`, `viss_styrande` (den kvalitetsfaktor som sätter naturtypsstatusen), `viss_miljoproblem`, `viss_biologi_klassad`, `viss_tillforlitlighet`, `viss_klassning_ar`, `viss_hydromorf` och `viss_aro_status`. Sjöar kopplas till den vattenförekomst de överlappar mest; vattendrag (3260) är linjer i VISS och kopplas på längst sträcka inom ytan.

| VISS visar | Utfall |
|---|---|
| God eller hög ekologisk status, hydromorfologi god | *Fullgod*, om hydromorfologin inte är påverkad på annat sätt |
| Måttlig eller sämre, och den styrande faktorn är avgörande för typen: näring för 3150 och 3160, försurning för 3110 och 3130, hydromorfologi för 3260 | *Icke fullgod* |
| Låg tillförlitlighet, enbart expertbedömning eller enbart fisk, eller biologin inte klassad | Svagt underlag: *till fält*, eller utfallet ovan med låg säkerhet |
| Ingen egen vattenförekomst | *Till fält*. Avrinningsområdets status skrivs som indicier i kommentaren |

**Underlag för diken.** Markhöjdmodellen från laserskanningen (Lantmäteriets höjdmodell, 1 m) är det bästa underlaget för diken, eftersom diken syns i terrängskuggningen även under krontak, där de inte syns i orto. Granskningslagret har två dikesfält för skogsytorna (gruppen Skog) och myrarna i gruppen Våtmark (7110–7231), framräknade ur Skogsstyrelsens AI-karterade diken, som bygger på just höjdmodellen (Naturvårdsverkets bearbetade vektorversion, länsfil för Södermanland): `diken_m_inom` (meter dike inom ytan) och `diken_m_50m` (meter dike i en 50 m bred zon runt ytan). 749 av 3 208 ytor har dike inom ytan och ytterligare 868 har dike bara i zonen runt. Fälten räknar alla dikestyper, även vägdiken. Karteringen missar diken som är igenvuxna eller kulverterade och tar ibland med naturliga bäckar, så dikena kontrolleras i terrängskuggning (Lantmäteriets höjdmodell eller Skogsstyrelsens dikeskarta i kartan) innan de ger *icke fullgod*. Ett dike i zonen runt en myr kan dränera myrkanten och räknas som *i anslutning till ytan*.

Som kontroll av att sumpskogstyperna (9006, 9080, 9740, 9750) och myrarna ligger blött används Markfuktighetskartan (SLU och Skogsstyrelsen). Ligger en stor del av ytan i klasserna frisk eller torr, och det finns diken, är det ett tecken på att ytan dränerats.

#### R7D · Stabila

| Utfall | Villkor |
|---|---|
| Fullgod | Orto från senaste och tidigare omdrev visar ingen exploatering, täkt, bebyggelse eller igenväxning. Får bedömas gruppvis per objekt med en gemensam kommentar. |
| Icke fullgod | Exploatering, slitage eller igenväxning som påverkar typen. |
| Till fält | Sällan. |

**Hällmarkstorräng och basiska berghällar** (beslut 2026-09-29, efter NV:s vägledningar): 6110 är enligt vägledningen "i de flesta fall beroende av ett extensivt bete" och bedöms enligt R7A, liksom den hävdade undertypen 8231. 8232 (*Ej hävdberoende typ*) bedöms enligt R7D. 8230 utan undertyp bedöms på **krontäckning och igenväxning** — under 30 % krontäckning och ingen tydlig igenväxning i orto ger fullgod — eftersom vägledningen beskriver typen som störningsberoende men naturligt gles på grund av tunt jordlager och torka, särskilt vid kusten. Ligger en 8230-yta i betesmark eller ett TUVA-objekt prövas den även enligt R7A. Arbetsplanens lista över hävdberoende typer (bilaga 3) påverkas inte — den styr prioriteringen, inte bedömningen.

*Kontrollkod:* R7D sätter *Vad ska kontrolleras* 6 Annan negativ påverkan. På hällmark som inte är hävdberoende (8230 utan undertyp, 8232) räknas igenväxning dit, eftersom den inte beror på upphörd hävd. På 8231, 6110 och 8230-ytor i betesmark eller TUVA-objekt gäller i stället 3 Hävd (R7A).

#### Bevarandeplanen som underlag

*Utkast 2026-10-06, del av R7.*

Popupen visar året för planens gällande version på raden *Bevarandeplan, fastställd (år)* (`bevarandeplan_ar`): fastställelsen, eller den senaste uppdateringen om planen uppdaterats. Året är utläst ur planerna själva och finns för alla 197 områden. 185 planer är från 2016 eller senare, 3 från 2014–2015 (två av dem är reservatens skötselplaner som också gäller som bevarandeplan) och 9 från 2005–2009.

**Fastställelseåret är inte året för underlaget** (ändrat 2026-10-14). Året är ett beslutsdatum — 90 av länets planer fastställdes samma dag, 2016-12-21 — och säger inte när typen eller tillståndet bedömdes. Nästan ingen plan anger vad tillståndsbedömningen bygger på, och de inventeringar planerna hänvisar till är i regel från 1990-talet och början av 2000-talet. Samma princip gäller i KartLits-underlaget till Naturvårdsverket 2027. För de planer som anger ett tillstånd finns den senaste inventering planen hänvisar till utläst (internt underlag), och det är det året R7 räknar med.

**Typen.** Planen räknas som stöd för att typen är rimlig (förutsättningen ovan) bara om alla villkoren är uppfyllda:

1. Den gällande versionen är fastställd **efter karteringen** av ytan. För BIDOS-ytor är karteringen i regel från 2009–2011.
2. Planen anger **själv vad bedömningen bygger på**, och det är ett eget underlag, inte bara basinventeringen eller regeringsbeslutet. Skriver planen att bedömningsunderlaget är bristfälligt, eller att inventering behövs för att avgöra om typen uppfyller kraven, räknas den inte som stöd för den typen.
3. Det underlaget är **nyare än karteringen**. Är den senaste inventering planen hänvisar till äldre än karteringen stöder planen inte typen.

**Anger planen inte vad den bygger på stöder den inte typen** (ändrat 2026-11-20). Nästan inga av länets planer anger det. Typbeskrivningen kommer då sannolikt från basinventeringen, alltså samma källa som BIDOS-ytorna i NNK, och är inget oberoende stöd. Av de 121 typerna med tillstånd i planerna pekar bara Himlingeåsen (besök 2018 och TUVA), Hålvetten-Näsnaren och Stortrön (vattenförvaltningens klassning 2013) ut sitt underlag. Tidigare blev en plan utan utläst inventeringsår *Villkorat*, och R7 räknade typen som styrkt tills planen var läst. Det gällde 678 ytor. Nu blir de *Typ ej styrkt*, och den som läser planen och hittar ett eget, nyare underlag kan ändå godta typen.

Villkor 2 och 3 går bara att pröva i själva dokumentet. Läs därför planens avsnitt om typen, om bevarandeåtgärder och referenslistan (steg 3 i bedömningsguiden).

**Tillståndet.** Planens bevarandetillstånd per typ (*Gynnsamt*, *Ej gynnsamt*, *Okänt*; blankettens kolumn *Bevarandestatus*) är ett myndighetsomdöme som inte går att datera. Ett bevarandemål är inte heller detsamma som gott tillstånd (NV:s preliminära vägledning 2026-09-02). R7 använder därför aldrig planens tillstånd som eget belägg: det står i motivet med den senaste inventering planen hänvisar till ("bevarandeplan (fastställd 2016, senaste inventering 2000): gynnsamt"), och det styrker utfallet bara där ett nyare skrivbordsunderlag — hävd i skiften, SkötselDOS, TUVA från 2020, avverkning — pekar åt samma håll. Säger planen *Ej gynnsamt* och övriga underlag *fullgod* är det en motsägelse, och säkerheten blir låg.

#### R7-omprövning · ytor som redan har naturtypsstatus

*Naturtypsstatus* är NNK-fältet för tillstånd: 1 Fullgod, 2 Icke fullgod, 3 Utvecklingsmark, 4 Övrigt, 5 Ej bedömd. Det är inte livsmiljötypen, som står i fältet `naturtyp`. *Ej omprövad* betyder att naturtypsstatusen står kvar oprövad, och *underlaget pekar mot …* visar vad nyare underlag ensamt hade gett.

*Beslut 2026-10-06.*

Gäller ytor med Natura-naturtyp och Naturtypsstatus 1 *Fullgod* eller 2 *Icke fullgod*. I länets NNK-uttag (2026-08-26) är det 838 ytor, de flesta från basinventeringen (BIDOS).

*Naturtypsstatusen är inte daterad i sig.* Den visar bedömningen när den gjordes. Hur gammal den är får läsas ur andra fält. De tre första står i popupen under *Naturtyp (NNK-data)*; sektionen *Bedömning vid skrivbordet (R7)* sammanfattar dem på raden *Naturtypsstatusens ålder*:

| Fält | Vad det säger om åldern |
|---|---|
| Slutdatum senaste inventering | Rätt fält för när typen och naturtypsstatusen senast bedömdes. Tomt för nästan alla ytor än så länge. |
| Ursprung | *BIDOS* betyder att naturtypsstatusen sattes i basinventeringen, i länet i regel karterad 2007–2011. Året 2012 i NNK är flytten till NNK, inte en inventering. |
| Attribut senast ändrade (`nnk_andrad_ar`, året ur NV:s `last_edited_date`, i *Naturtypsstatusens ålder*) | Senaste gången något attribut på ytan ändrades i NNK. Ger ett ungefärligt år när slutdatum saknas, men kan vara ett tekniskt datum från en inläsning. Använd det som "senast", inte som bevis för att någon bedömde ytan då. |
| Karteringsstatus | *Hur* bedömningen gjordes (2 skrivbord, 3 besök, 4 inventering), inte *när*. *Granskad vid skrivbordet* betyder att typ och naturtypsstatus senast sattes utan fältbesök. |

*Regeln:*

1. **Den befintliga naturtypsstatusen är inget belägg för sig själv.** Att vid skrivbordet bekräfta en naturtypsstatus från 2009 utan nytt underlag är ett antagande, inte en bedömning.
2. **Bekräfta** (behåll naturtypsstatusen och föreslå nytt slutdatum) bara när underlag som är *nyare än naturtypsstatusen* uppfyller samma villkor som delregeln för gruppen kräver för det utfallet. En hävdyta med *Fullgod* bekräftas alltså bara med obruten hävd i skiften eller SkötselDOS, ett orto utan igenväxning och TUVA högst 10 år gammal (R7A). 9010 och 9050 kan inte bekräftas som *fullgod* vid skrivbordet (R7B).
   **Skog och stabila (beslut 2026-11-26):** *Fullgod* bekräftas eller föreslås inte vid skrivbordet när typen inte är styrkt av nyare underlag. Laser och IR-orto visar att inget negativt har hänt, men inte strukturer, död ved, gamla träd eller typiska arter, som är det som gör en skogs- eller stabil livsmiljötyp fullgod. Ytan får *Ej omprövad* (naturtypsstatusen står kvar) med *Vad ska kontrolleras* 2 Strukturer och 1 Typiska arter och metod 1 Fältbesök: skatta grov död ved och gamla träd, leta typiska arter och se om gran vuxit in. Fältinventering först om tillståndet ska mätas med provytor eller andelar, om ytan är stor eller varierad, eller om resultatet ska användas som uppföljning. Exempel: Lindön 9020, Fullgod från BIDOS 2009 (granskad vid skrivbordet), med laser 2020 och en bevarandeplan som bygger på muntliga uppgifter. Gäller 94 ytor (tidigare 76 *Bekräfta fullgod* och 18 *Ändra till fullgod*). Hävd och våtmark berörs inte: där finns årliga belägg som skiften och SkötselDOS.
3. **Föreslå ändrad naturtypsstatus** bara när nyare underlag tydligt visar något annat, till exempel *Fullgod* → *Icke fullgod* när skiftena visar *Nej* och ortot visar igenväxning. För utpekade typer gäller FAQ 19 (R6): ändra bara vid uppenbart fel eller faktisk förändring. *Icke fullgod* → *Fullgod* kräver samma underlag som punkt 2.
4. **Räcker inte underlaget:** låt naturtypsstatusen stå, föreslå inget nytt slutdatum och skriv i *Kommentar – Tillstånd*: "Naturtypsstatus från BIDOS/[år] ej omprövad (står kvar) — [vad som saknas]". Fyll i *Vad ska kontrolleras* och *Metod för kontroll*. Det är ett godtagbart utfall (FAQ 22, R4).
5. **Kommentaren** anger "R7-omprövning", delregeln och källor med år, t.ex. "R7-omprövning R7A: bekräftad fullgod — skiften Ja 2015–2025, orto 2023, TUVA 2019".

Omprövningen förs in som förslag i granskningslagret, precis som övriga R7-bedömningar, och omfattas av samma pilot.

**Ytor med gammal fältdata:** 277 ytor har Karteringsstatus 3 eller 4 men ändå *Ej bedömd status*. 261 av dem kommer från BIDOS, så fältdatan är i regel från 2007–2011 och räcker inte ensam som aktuellt underlag (R3). Den styrker att typen var rätt, men naturtypsstatusen prövas enligt delreglerna ovan.

#### Förslag per yta (R7-förslag)

*Ny 2026-10-08.* Skriptet `bygg_r7_forslag.py` (i det interna natura-2000-repot) tillämpar delreglerna ovan på de underlag som finns per yta: skiften, TUVA, SkötselDOS och uppföljning, laserdata och diken, Skogsstyrelsens register, floraväkteri, typiska arter, bevarandeplanens år och typer, och VISS när den är kopplad. Det ger för varje yta som R7 gäller för:

| Del | Innehåll |
|---|---|
| Utfall | *Fullgod*, *Icke fullgod*, *Till fält* eller *Typ ej styrkt* för ytor med *Ej bedömd status*. *Bekräfta …*, *Ändra till …* eller *Ej omprövad* för ytor som redan har naturtypsstatus fullgod eller icke fullgod (R7-omprövning). Ändring av en utpekad typ markeras med FAQ 19. |
| Säkerhet | *Hög* (flera samstämmiga underlag), *Medel* (ett underlag, eller ett villkor som ska prövas), *Låg* (underlagen säger emot varandra eller är svaga). |
| Villkor | Det skriptet inte kan pröva, oftast ortot: "om IR-ortot inte visar igenväxning, plöjning eller gödsling". |
| Typen styrkt av nyare underlag | *Ja* eller *Nej* (*Villkorat* utgick 2026-11-20, se *Bevarandeplanen som underlag*). Vid *Nej* visas också vad tillståndet blir om typen bekräftas. *Nej* betyder inte att typen är fel: den behålls (*Livsmiljötyp, behov av justering* = 1) om inget talar emot den (FAQ 22). Kolumnen hette tidigare *Typen rimlig* (bytt 2026-10-22). Sedan 2026-11-26 står förslaget till formulärfältet *Livsmiljötypen styrkt?* i popupen (`r7f_typ`): *Ja, nyare underlag* när nyare underlag stöder typen, *Delvis, bara karteringens eget underlag* vid gammalt fältstöd, *Nej, ej styrkt* vid *Typ ej styrkt*, annars *Ja, egen prövning* (typen behålls enligt FAQ 22, eller en försämring ändrar inte typen). Granskaren väljer själv; fältet förifylls inte. |
| Förslag till formuläret | Livsmiljötyp och utbredning, Tillstånd, Vad ska kontrolleras 1–3, Metod och Förändringsorsak med koder, och en färdig *Kommentar – Tillstånd* med delregel och källor med år. |
| Kontrollera | Manuella kontroller med det lager i webbGIS där de görs, t.ex. "IR-orto senaste år: öppen hävdad mark utan igenväxning? [LM Ortofoton årsvis IR]". |

Förslaget visas i popupen (sektion *Bedömning vid skrivbordet (R7)*, raden *Förslag (R7)*; motiv och kontroller togs bort ur popupen 2026-11-03 så att granskaren gör bedömningen själv) och i en intern Excel-fil med områdessök, en summering per område och en flik per batch. Formulärfälten fylls fortfarande i av granskaren. Förslaget är inget belägg i sig — det är en sammanställning av beläggen. Skriptet tolkar inte ortofoto och bedömer inte död ved. Bevarandeplanerna läses maskinellt: planens egna förbehåll om underlaget per naturtyp hittas med textsökning (OCR för inskannade sidor), och där planen gåtts igenom används den senaste inventering den hänvisar till. Båda är förslag som granskaren bekräftar – citatet ur planen står i Excel-filen.

**Ändrat 2026-10-14:** bevarandeplanen dateras med den senaste inventering den hänvisar till, TUVA räknas som aktuellt från 2020, länsstyrelsens uppföljningar och återupptagen hävd ingår (se R7A). I en provkörning ändrades förslaget för drygt 4 % av R7-ytorna, främst fler *Typ ej styrkt* där planen var det enda stödet för typen men bygger på inventeringar äldre än karteringen. Sedan 2026-10-16 ligger Excel-filens tabeller i egna flikar (*1 Ytorna* – *5 Till NNK*), och *Områdessök* har en översikt per yta.

**Läget efter körningen 2026-10-20 (med VISS, MVM, LIFE och naturvårdsbränningar):** 6 902 ytor omfattas av R7. 274 av dem ligger utanför Natura 2000 och naturreservat (*Ingår inte*), 5 817 ska bedömas och 811 ska omprövas. Av de 5 817 har 4 390 inget underlag nyare än karteringen som stöder typen (*Typ ej styrkt*), främst skog (9010, 1 185 ytor), skär och klippor (1621, 1 137) och hällmarker (8230, 532), där varken TUVA, typiska arter eller en ny bevarandeplan finns. Förutsättningen *typen ska vara rimlig* styr alltså mer än delreglerna. Om ortot får räcka som stöd för typen i gruppen Stabila och för skog med laserdata är en fråga för piloten. Tills vidare gäller regeln som den står, och kolumnen *Om typen bekräftas* visar vad utfallet blir om typen godtas.

#### Till NNK:s tillståndsfält (förslag)

*Ny 2026-10-16.* NNK:s nya tillståndsfält driftsattes 15 oktober 2026 (fältlista och domäner exporterade 16 oktober ur NNK_Ajourhalla_Visning). R7-förslaget översätter varje yta till de fälten. Det är ett **förslag** som förs in i NNK först när granskningen är klar och NV:s vägledning medger det (FAQ fråga 32). Det står i förslagsfilens flik *5 Till NNK* och i steg 8 i den interna bedömningsguiden.

| NNK-fält | Typ | Förslaget |
|---|---|---|
| `condition_good` (Gott tillstånd, %) | heltal | 100 vid *fullgod*, annars 0 |
| `condition_notgood` (Inte gott tillstånd, %) | heltal | 100 vid *icke fullgod*. Vid *blandat* den andel ingreppet berör (avverkning eller sänkt trädhöjd i laser). Annars 0 |
| `condition_unknown` (Okänt tillstånd, %) | skrivskyddat | Räknas fram av NNK som 100 − gott − inte gott. *Till fält* och *typ ej styrkt* blir alltså 100 % okänt |
| `condition_method` (Metod tillstånd) | domän | 2 *Huvudsakligen extrapolering från en begränsad mängd data* när säkerheten är hög, 3 *Expertutlåtande (mycket begränsade data)* vid medel eller låg säkerhet, 4 *Otillräcklig kunskap* vid *till fält* och *typ ej styrkt*. 1 *Fullständig undersökning* används inte vid skrivbordet |
| `naturtypstyp` (Klassning av naturtyp) | domän | 1 *Livsmiljötyp*, även vid *typ ej styrkt* (FAQ 22, sedan 2026-11-26). 3 *Osäker livsmiljötyp – annan naturtyp* bara när granskaren svarat *Nej, ej styrkt* |
| `condition_comment` | text, **max 255 tecken** | Delregel, år och utfall, sedan så många hela underlag med år som får plats. Hela motivet står kvar i granskningslagret och kan föras till `KOMMENTAR` |
| `condition_date` | datum | Datum för underlaget bedömningen bygger på, inte registreringsdagen (Handledning NNK 1.1, bilaga 1). Bygger förslaget på bevarandeplanen anges planens datum, på TUVA eller inventering dess år. År och helst månad ska stämma; dagen får sättas till den 1:a. Vid en ny bedömning anges dagens datum |

*Ej omprövad* lämnas tom. Statusen står kvar, och inget nytt tillstånd registreras.

Två saker är inte avgjorda. NV har inte beskrivit hur naturtypsstatus 1 och 2 ska förhålla sig till procentfälten, inte heller i handledningen version 1.1. Och valet mellan metod 2 och 3 för skrivbordsbedömningar bör stämmas av mot NV:s vägledning (webbinariet i november). Handledningen 1.1 räknar *expertbedömning vid skrivbordet med stöd av relevanta underlag* som 2 *Begränsad undersökning* och förvaltarens kännedom eller mycket begränsade data som 3, vilket stämmer med regeln ovan. Handledningen säger också att tillstånd bara anges för livsmiljötyper. Om *typ ej styrkt* (klassning 3) ska ha metod 4 eller lämnas tom är därför en fråga till NV. Översättningen ändras på ett ställe (`nnk_falt()` i `bygg_r7_forslag.py`) om NV ger besked.

#### Pilot innan regeln används skarpt

Hävdtyperna (R7A) i batch B (ängs- och hagmark i inlandet), 100 ytor med *Ej bedömd status*. 30 av dem fältkontrolleras, slumpat men med fler ur *icke fullgod* och *till fält*. Regeln godkänns om minst 27 av 30 stämmer på fullgod/icke fullgod och ingen yta visar sig ha fel typ. Annars justeras regeln innan den används på andra grupper.

Fältkontrollen görs i eget fältarbete 2027. Det blir inget konsultuppdrag hösten 2026 (beslut 2026-10-09), så R7 förblir ett utkast och förslagen stannar i granskningslagret under 2026.

#### Oklart i NV:s underlag
- Naturtypsstatus 1 definieras nu som gynnsam bevarandestatus i området. I basinventeringen betydde den att större delen av ytan uppfyller kriterierna. NV skriver själva att skillnaden "kan diskuteras".
- NNK:s nya tillståndsattribut (procent gott, inte gott och okänt, metod, datum och kommentar) driftsattes 15 oktober 2026. Hur naturtypsstatus 1 och 2 ska förhålla sig till procentfälten är fortfarande inte beskrivet. R7-bedömningarna stannar därför som förslag i granskningslagret, med en färdig översättning till NNK-fälten (*Till NNK:s tillståndsfält*), tills granskningen är klar.

---

## 6. Datering — det som glöms bort

Två nya fält i NNK, *Startdatum/Slutdatum senaste inventering av naturtypen*, motsvarar `habitat_period_lastdata_start` / `_end` i granskningslagret:

> "Slut representerar senast det gjordes en bedömning och start gången före det. Har det skett en faktisk förändring ska datumen representera den tidsperiod inom vilken förändringen skedde. Eftersom det är nya fält är dessa tomma idag, **uppdatera framför allt slutdatum när ni granskar**."
> — Handledningen, bilaga 1

**I praktiken (rättat 2026-11-18):**

- **Slutdatum** = datum för din bedömning av typ och utbredning, normalt den dag du granskar ytan. Vid en faktisk förändring: slutet på perioden då den skedde.
- **Inget nytt slutdatum när naturtypsstatusen inte omprövas (2026-11-27).** Räcker underlaget inte för att bekräfta eller ändra naturtypsstatusen enligt delregeln för gruppen (avsnitt 5, R7-omprövning punkt 2–4), låter du slutdatum vara som det är, även om du har tittat på ortot, skiftena eller SkötselDOS och rekommenderar fältbesök. Skriv i stället "Naturtypsstatus från BIDOS/[år] ej omprövad (står kvar) — [vad som saknas]" i *Kommentar – Tillstånd*. Annars ser en status från basinventeringen ut att vara bedömd i år, i popupen och i NNK. Exempel: en hävdyta med *Fullgod* där IR-orto över tid och bete i SkötselDOS talar för fortsatt hävd men TUVA från 2020 eller senare saknas: ej omprövad, fältbesök, inget nytt slutdatum.
- **Startdatum** = föregående bedömning, till exempel förvaltarens senaste besök, TUVA, en uppföljning eller basinventeringen. Popupens *Senaste kända inventering (förslag till Startdatum)* är ett förslag till detta fält.
- **Bara året känt:** datumfälten tar inte bara år. Använd ÅÅÅÅ-01-01 för startdatum och ÅÅÅÅ-12-31 för ett slutdatum, så att perioden täcker hela året, och skriv "bara året känt" i kommentaren. Det är länets egen konvention, inte NV:s.
- **Skrivbordsgranskning** syns i NNK genom karteringsstatus 2 *Granskad vid skrivbordet* (R3), som sätts vid överföringen. Formuläret har inget eget fält för det. Börja kommentaren med delregeln, t.ex. "R7A:", så att grunden syns även i NNK.

Det här är den enda mekanism som gör FAQ fråga 4:s krav på *"hur aktuella dessa två bedömningar är"* besvarbart. Fråga alltid förvaltaren om årtal, även när svaret blir "någon gång runt 2018". Ett osäkert årtal är oändligt mycket bättre än inget.

---

## 7. Så lägger du upp samtalet

**Före (30 min per objekt):**

1. Ta fram objektet i WebbGIS-KartLitS, tänd `LstD NNK Granskning` och `NV Naturtypskartan NNK`
2. Läs bevarandeplanen — vilka livsmiljötyper är utpekade och vilka bevarandemål finns
3. Filtrera blanketten till objektets rader
4. Markera raderna med karteringsstatus 3, 4 eller 5 — de har en historia

**Under (45–60 min per förvaltare, flera objekt):**

1. Börja med **Åtgärdas-ytorna** — "basinventeringen kunde inte bestämma naturtypen här, vet du vad det är?" Det är den bästa öppningsfrågan som finns: den är konkret, den erkänner att kunskapen finns hos dem, och den gäller en lucka som stått öppen sedan 2008.
2. Gå igenom hävdberoende marker objekt för objekt: hävdas den, av vem, hur länge till, vad är trenden
3. Fråga efter **dokument du inte känner till**: uppföljningsprotokoll, ÄoB-blanketter, konsultrapporter, gamla skötselplansbilagor, foton. Handledningen kallar det kompletterande information — det är guld och ligger ofta på en enhets-mapp ingen letat i.
4. Fråga specifikt om **utvecklingsmark**: vilka ytor är på väg att bli livsmiljötyp, vilka har ni restaurerat
5. Fråga om **gränser** bara där det rör större arealer — under minsta karteringsenhet är det inte värt tiden
6. Avsluta med: vad borde vi kontrollera i fält, och vilka objekt kan vi lämna som de är

**Efter (30 min per objekt):**

1. För in i granskningslagret samma vecka — minnesbilder av andras minnesbilder blir snabbt oanvändbara
2. Sätt `faltinventerare` = förvaltarens namn, inte ditt
3. Sätt `habitat_period_lastdata_start` = året förvaltaren angav (ÅÅÅÅ-01-01 om bara året är känt) och `habitat_period_lastdata_end` = datum för din bedömning (avsnitt 6)
4. Sätt `forandringsorsak_forslag` = 3 Komplettering, om inte naturen faktiskt har förändrats
5. Skriv `Kommentar_metod` i klartext: *"Uppgift från NN, förvaltare, samtal 2026-09-xx. Bygger på hens fältbesök hösten 2024 samt skötselplan 2019."*
6. Skicka tillbaka en avstämning på det du fört in — förvaltaren ska känna igen sin egen uppgift

---

## 8. Områdesidentitet — löst, men bara för den publika versionen

Varken `natura-2000: docs/underlag/kartering.csv` eller `natura-2000: docs/underlag/naturtypskarta/NNK_YTA` innehåller något områdes-ID. Det är inget fel i din export — den publika NNK har helt enkelt inte fältet. Kopplingen görs i stället geometriskt.

**Detta är gjort:** `natura-2000: scripts/analysis/koppla_omraden.py` hämtar det rikstäckande SCI-lagret från Naturvårdsregistret, filtrerar till Södermanland (197 områden) och kopplar varje NNK-yta till det Natura 2000-område den har störst arealöverlapp med.

| Resultat | |
|---|---|
| Ytor kopplade till Natura 2000 | 9 609 |
| Ytor utanför Natura 2000 | 5 221 (21 724 ha) — ligger i naturreservat och nationalpark utan N2000-överlapp |
| Områden med träff | 197 av 197 |
| Ytor som skär flera områden | 3 — tilldelade det med störst överlapp |
| Ytor delvis utanför beslutsgränsen | 82 — `andel_inom < 0,95`; karteringen går ibland utanför gränsen, vilket produktbeskrivningen avsnitt 2.2 varnar för |

**Validering:** summan av den klippta arealen inom Natura 2000 blir 44 798 ha, mot 44 852 ha i Naturvårdsverkets statistikuttag per 2026-01-20. Avvikelsen är 0,1 % och beror på att gränserna hämtats vid olika tillfällen. Kopplingen håller.

Utdata: `data/nnk/nnk_yta_med_sitecode.gpkg` och `.csv` med fälten `SITECODE`, `OMRADE`, `BEVPLAN` (direktlänk till bevarandeplanen), `area_ha`, `overlapp_ha`, `andel_inom` och `antal_omraden`.

**Det som återstår:**

| Behov | Hur |
|---|---|
| `NVRID` för de 5 221 ytorna utanför N2000 | Samma metod mot NVR-lagret från Naturvårdsregistret — behövs inför naturreservatsspåret 2027 (arbetspaket G) |
| Koppla `KOMMENTAR`, `NNK_KOMMEN`, `REDIGERARE` samt de nya daterings-/prioritetsfälten till sitecode-nivån | **Löst (konstaterat 2026-10-02).** Granskningslagret (`natura-2000: deliveries/nnk_granskning_sodermanland_20260901/`) bygger på länsuttaget ur NNK Ajourhålla 2026-08-26. `02_koppla_nnk_skyddskategori.py` ger varje polygon `n2000_sitecode` (minst 1 % av ytan eller 0,25 ha inom området), och `kommentar`, `nnk_kommentar`, `created_user`/`last_edited_user`/`last_edited_date` samt `habitat_priority_*` följer med per polygon. Gjordes i jobbdatorkedjan, inte genom att köra om `koppla_omraden.py` |
| `habitat_period_lastdata_start` / `_end` | Finns i länsuttaget från 2026-08-26, men tomma för nästan alla ytor — fylls i takt med förvaltarsamtalen (avsnitt 6–7) |
| `habitat_priority_all`, `habitat_priority_6210_7130` | Finns i länsuttaget från 2026-08-26 |

Länsuttaget ur Ajourhålla finns sedan 2026-08-26 och spårbarheten på polygonnivå finns nu i granskningslagret. Kvar av tabellen ovan är `NVRID` för ytorna utanför N2000 (naturreservatsspåret) och `habitat_period_lastdata_*`, som fylls i takt med förvaltarsamtalen.

---

## 9. Innan incheckning i NNK

Från handledningen avsnitt 3.3 och checklistan i 2.3:

### Teknisk uppkoppling — NNK i ArcGIS Pro

Handledningens "checka ut" och "kör toolboxen" (3.3) är i praktiken detta (källa: `NNK_i_ArcGIS_Pro_arbetsbeskrivning_v1_5.pdf`, flyttad 2026-08-26 till `natura-2000/docs/underlag/handledning/`):

1. Öppna LST:s interna geoportal-mall **"LST NNK i ArcGIS Pro – Projektmall"** (lst-geoportal.lansstyrelsen.se), hämta `.aptx`-mallen och skapa ett nytt projekt från den.
2. Koppla upp mot servern under Catalog → Servers → "services on nnk.naturvardsverket.se.ags", inloggning med Vic Natur-kontot.
   Produktionsmiljö: `https://nnk.naturvardsverket.se/arcgis/services` · Acceptanstest-/utbildningsmiljö: `https://testnnk.naturvardsverket.se/arcgis/services` (användarnamn med suffix `_utb`).
3. Sök upp området i kartvyn, spara ett bokmärke, och ta ut en **lokalkopia** ("Download Map") — då kopplas Ajourhalla-lagren bort från den centrala servern till en lokal databas på din dator.
4. Kör Toolbox-verktyg 1, **"Skapa arbetsdatabas utifrån lokalkopian"** — det är `NNK_Arbetsdatabas` (med topologiregler) du faktiskt editerar i, inte lokalkopian direkt.
5. Editera, kör topologikontroll (se checklistan nedan), kör sedan verktyg 2 **"Validera attribut"** och verktyg 3 **"Ladda in kartering inför synkronisering"**, och synkronisera tillbaka. En central administratör godkänner uppladdningen innan den syns för andra i Ajourhalla.

Kräver minst en **Standard-licens** i ArcGIS Pro (Basic räcker för att skapa feature-tjänst och ladda ner data, men Toolboxen — inklusive topologiregler — kräver Standard) samt ArcGIS Pro 3.5.

**Genomfört i praktiken:** flödet ovan har körts två gånger — 2026-08-26 för det länsuttag som ligger till grund för avsnitt 2 och 8, och 2026-09-01 för att bygga granskningslagret `LstD NNK Granskning` i avsnitt 3.

**Om ett område helt saknas i NNK** (inte bara behöver rättas) är det nykartering, inte redigering av befintlig yta: mejla underlag till `nnk-kartering@metria.se` så lägger de in området, varefter det går att justera som vanligt.

- [ ] Kör toolboxen i ArcGIS Pro på det utcheckade området — reglerna kontrolleras där
- [ ] Alla obligatoriska attribut ifyllda med godkända värden (undantag: fritextfälten)
- [ ] Inga överlapp mellan ytor; inga glapp; linjer och ytor korsar inte sig själva
- [ ] Topologifel: prioritera överlapp, åtgärda hål > 0,25 ha och remsor > 10 m, strunta i mindre
- [ ] `FORANDRING` satt på allt du ändrat — se R2
- [ ] `KARTERINGS` uppdaterad — se R3
- [ ] Slutdatum för senaste bedömning ifyllt — se avsnitt 6
- [ ] `KOMMENTAR` ifylld med grund och källa — inte tom, aldrig mer tom
- [ ] Tillstånd: `condition_good` + `condition_notgood` högst 100, `condition_method` vald, `condition_date` satt och `condition_comment` högst 255 tecken (standardtexten "Automatsatt värde" ersatt)
- [ ] Systematiska fel i grundkarteringen rapporterade till `NNK-kartering@metria.se`

> **Tidsordning:** de nya tillståndsattributen är driftsatta sedan 15 oktober 2026. En lokalkopia eller arbetsdatabas som togs ut före det datumet saknar fälten – ta i så fall ut en ny. Det du hämtar från och med 15 oktober har dem. Registrera *tillstånd* först när granskningen av området är klar (FAQ fråga 32). Utbredning, livsmiljötyp, karteringsstatus, förändringsorsak och kommentarer kan du registrera direkt.

---

## 10. Vad detta ger till årets leverans

FAQ fråga 9 vill ha svar på fem frågor, och förvaltardialogen bidrar direkt till fyra av dem:

| FAQ-fråga | Vad dialogen ger |
|---|---|
| Vilka insatser krävs och vem gör det | Förvaltarna kan säga vad de själva kan bidra med inom ordinarie förvaltning |
| Er prioritering — var är det viktigast att samla in ny kunskap | De vet vilka marker som är på väg åt fel håll |
| Vilka antaganden och generaliseringar kan göras | *"Alla betesmarker med aktivt jordbruksstöd och pågående hävd antas vara i gott tillstånd"* är den sortens generalisering som bara kan formuleras med förvaltarnas underlag — och som avlastar mest om NV accepterar den |
| Vad gör ni själva, vad behöver ni hjälp med | Skiljelinjen blir konkret när man vet vad som redan är känt |

---

## Om dokumentet

**Hör ihop med:** [arbetsplanen](arbetsplan.html) (arbetspaket H), [webbGIS-publicering](webbgis-publicering.html), [bedömningsguiden](../bedomningsguide.html), `blanketter/blankett_forvaltarkunskap_nnk.xlsx` och `natura-2000: scripts/analysis/koppla_omraden.py`.

### Bygger på

- Handledning för NNK (NV, version 1.1 2026-11-02, NV-26-002862; version 1.0 2026-07-03)
- Lathund granskning WebbGIS-KartLitS (2026-07-10)
- FAQ om uppdraget v1.1 (2026-07-03)
- NNK publik produktbeskrivning
- Manual NNK mall för granskning (KartLitS-mallzippen)
- NNK i ArcGIS Pro, arbetsbeskrivning v1.5

### Versionshistorik

- **2.33** (2026-12-01) — avsnitt 4: avgränsning av kontrollkod 6 *Annan negativ påverkan*. Avsnitt 5, R7D: igenväxning på icke hävdberoende hällmark (8230, 8232) kodas som 6, på 8231/6110 och hällmark i betesmark som 3 Hävd.
- **2.32** (2026-11-27) — avsnitt 6: inget nytt slutdatum när naturtypsstatusen inte omprövas (R7-omprövning punkt 4). Förtydligar att "slutdatum = datum för din bedömning" bara gäller när bedömningen faktiskt prövar typen och statusen.
- **2.31** (2026-11-26) — avsnitt 5: *Typ ej styrkt* behåller typen (FAQ 22). Förslaget blir Ja, egen prövning, justering 1, klassning 1 och tillstånd okänt i stället för 4 Osäker och klassning 3 (4 675 ytor). *Nej, ej styrkt* bara när något talar emot typen.
- **2.30** (2026-11-26) — avsnitt 5, R7A: nytt värde *Del av ytan* i hävd enligt skiften (bete varje år på 25–50 % av ytan, tidigare *Nej*). 67 ytor, 20 nya R7-utfall, främst *Icke fullgod* som blir *Typ ej styrkt* eller *Till fält*.
- **2.29** (2026-11-26) — avsnitt 5, R7-omprövning: *Fullgod* bekräftas eller föreslås inte vid skrivbordet för skog och stabila när typen inte är styrkt. 94 ytor går till *Ej omprövad* med fältbesök för strukturer och typiska arter (först fältinventering, ändrat samma dag).
- **2.28** (2026-11-26) — avsnitt 4 och 5: nytt formulärfält *Livsmiljötypen styrkt?* (`lmt_styrkt`, länets eget). Granskaren svarar uttryckligen om typen är styrkt och hur; *Livsmiljötyp, behov av justering* räknas fram ur svaret. R7:s förslag i popupen (`r7f_typ`).
- **2.27** (2026-11-20) — avsnitt 5, förutsättningen för R7: *Gammalt fältstöd* — TUVA med samma typ, äldre än karteringen, minst 90 % överlapp ger *Till fält* med klassning 1 i stället för *Typ ej styrkt* (408 ytor).
- **2.26** (2026-11-20) — BIDOS: "ofta 15–20 år gammal" ersatt med länets karteringsperiod 2007–2011; 2012 är flytten till NNK.
- **2.25** (2026-11-20) — avsnitt 5, förutsättningen för R7: typiska arter styrker typen bara tillsammans med TUVA, fältprotokoll eller en plan med eget underlag. 352 ytor går till *Typ ej styrkt* (Fullgod 102 → 52, Till fält 347 → 64).
- **2.24** (2026-11-20) — avsnitt 5, *Bevarandeplanen som underlag*: planen stöder typen bara när den själv anger vad bedömningen bygger på och underlaget är nyare än karteringen. *Villkorat* utgår; 678 ytor går till *Typ ej styrkt*, 365 ytor får ett annat R7-utfall.
- **2.22** (2026-11-13) — avsnitt 5, R7A: vilka TUVA-uppgifter som syns i popupen sedan 2026-11-03 (igenväxning, påverkan och naturtyper läses i objektrapporten), och ÅGP-raderna i sektion 2b som sammanhang utan påverkan på R7-förslaget.
- **2.21** (2026-11-05) — avsnitt 5, R7C: sjöar och vattendrag får *avvaktar riktlinjer*, inget tillstånd bedöms.
- **2.20** (2026-11-04) — avsnitt 5, R7C: akvatiska livsmiljötyper enligt HaV:s besked 2026-11-02 och FAQ akvatiska 1.1.
- **2.19** (2026-11-03) — avsnitt 5, *Till NNK:s tillståndsfält*: `condition_date` är underlagets datum enligt Handledning NNK 1.1, inte registreringsdagen. Handledningens beskrivning av metod 2 och 3 och att tillstånd bara anges för livsmiljötyper inlagt bland de öppna frågorna.
- **2.18** (2026-11-02) — avsnitt R5: arbetsgång för målnaturtyp på ytor som redan är livsmiljötyp; antalet ytor med målnaturtyp även enligt länsuttaget.
- **2.17** (2026-10-23) — avsnitt 5, R7A: luckor i skiftena som beror på översvämning är inte upphörd hävd; förklaringen skrivs i *Kommentar – Tillstånd*.
- **2.16** (2026-10-23) — avsnitt 5, R7B och R7C: utförda våtmarksåtgärder (VÅMÅ) i SkötselDOS räknas inte som ingrepp; dike eller laserflagga som förklaras av åtgärden ger *till fält*, aldrig *fullgod*. Året tas ur SkötselDOS-namnet eller en genomgång av VÅMÅ-mapparna på G:. 68 ytor fick nya motiv eller kontroller, 5 ändrat utfall.
- **2.15** (2026-10-22) — avsnitt 5, R7-förslaget: kolumnen *Typen rimlig* heter *Typen styrkt av nyare underlag*, med förtydligandet att *Nej* inte betyder att typen är fel.
- **2.14** (2026-10-21) — avsnitt 5, R7: siffrorna från första körningen (2026-10-08, utan VISS) ersatta med läget efter körningen 2026-10-20. Texten om Excel-filens *Områdessök* rättad (tabellerna ligger i egna flikar sedan 2026-10-16).
- **2.13** (2026-10-20) — avsnitt 5, R7A: en inventering av skyddsvärda träd (högst 10 år gammal, med grova träd och efterträdare) räknas som aktuellt belägg för tillståndet i trädklädd betesmark. Hävden måste ändå vara belagd. Gäller i dag LIFE RestOREDs inventering i Gripsholms hjorthage 2022.
- **2.12** (2026-10-20) — avsnitt 5, R7C: RestOREDs florauppföljning av rikkärr 2022 som underlag (provytor med typiska och negativa arter).
- **2.11** (2026-10-20) — R7B: naturvårdsbränning och brandefterliknande åtgärder i SkötselDOS räknas inte som ingrepp. Avsnitt 4: tom *Livsmiljötyp, behov av justering* och Granskat = Ja betyder ingen ändring av typen. SkötselDOS-hävden kräver 10 % täckning (se R7A).
- **2.10** (2026-10-19) — avsnitt 2a och 2c: kommentarsfälten i länsuttaget från Ajourhålla kontrollerade; grunden står inte där för de 277 fältbesökta ytorna, och de flesta statusar från 2008–2009 saknar kommentar. Avsnitt 3: hur R7-förslaget förhåller sig till att hoppa direkt till steg 3. R7A: *Nej* i skiftena förklarat med 10 %-gränsen från 2026-10-13, och att gödsling bara syns indirekt i IR-ortot. R7B: hur Grundyta_gron ska läsas i webbGIS:et. R3: karteringsstatus 4 bara när ytan själv är inventerad med NV:s metod; TUVA och övriga lånade inventeringar ger 2, i linje med avsnitt 3 och R7. Avsnitt 4: fältmappningen för tillståndet rättad – procentfälten fylls bara i vid blandat, och `metod` gäller kontrollen 2027 och förs inte till `condition_method`.
- **2.9** (2026-10-16) — typiska arter räknas per sjö för 3110–3160. "naturtypsstatus" i stället för "status" i R7-avsnittet, och förklaring av *ej omprövad*. NNK:s nya tillståndsfält är driftsatta: fältmappningen i avsnitt 4, nytt avsnitt *Till NNK:s tillståndsfält (förslag)* i 5, tidsordning och checklista i 9.
- **2.8** (2026-10-14) — avsnitt 5, R7: samma skrivbordsprinciper som KartLits-underlaget 2027. Bevarandeplanens fastställelseår räknas inte som året för underlaget (nytt villkor 3 för typen; planens tillstånd aldrig eget belägg, åldersgränserna för planen borttagna). R7A: TUVA aktuellt från 2020, välhävdad TUVA från 2020 räknas som hävd, återupptagen hävd ger *till fält*, nytt underlag *länsstyrelsens uppföljningar*.
- **2.7** (2026-10-09) — avsnitt 5, R7B: laserflaggans trösklar låsta efter jämförelse av varianter mot Skogsstyrelsens utförda avverkningar; laserflaggan ensam räcker inte för *icke fullgod*.
- **2.6** (2026-10-09) — avsnitt 5, R7B: NV:s preliminära svar om 9010/9050 och 2026-kriterierna (befintliga ytor behöver troligen inte prövas om, budskap i november; fältmanual före årsskiftet).
- **2.5** (2026-10-09) — avsnitt 5, R7-piloten: fältkontrollen görs 2027, inget konsultuppdrag hösten 2026.
- **2.4** (2026-10-08) — avsnitt 5, R7: nytt avsnitt *Förslag per yta (R7-förslag)*. R7B: Skogsstyrelsens register (utförd avverkning, avverkningsanmälan, biotopskydd, naturvårdsavtal) som fält. R7C: VISS-fälten och utfallsregeln när VISS-kopplingen körts.
- **2.3** (2026-10-08) — avsnitt 5, R7C: underlag för sjöar och vattendrag (VISS ekologisk status i webbGIS:et, avrinningsområdet som indicier för små sjöar).
- **2.2** (2026-10-06) — avsnitt 5, R7: nytt avsnitt *Bevarandeplanen som underlag* (när planen stöder typen, åldersgränser för planens tillstånd som för TUVA). Fastställelseåret för alla 197 planer utläst ur PDF:erna (`bevarandeplan_platser.csv`, skriptet `hamta_bevarandeplan_datum.py` i natura-2000).
- **2.1** (2026-10-06) — avsnitt 5, R7: grupperna heter Hävd, Skog, Våtmark och Stabila i stället för A–D (krockade med batcherna); ny delregel *R7-omprövning* för ytor som redan har status.
- **2.0** — avsnitt 5, R7B: död ved är ett klassningskrav för 9010 och 9050 enligt NV:s vägledningar 2026-02-19, så de typerna kan inte bli *fullgod* vid skrivbordet.
- **1.9** — avsnitt 5, R7A: SkötselDOS (utförd bete/slåtter och uppföljning av målindikatorer) som fält i granskningslagret.
- **1.8** — avsnitt 5, R7B och R7C: laserdata (Skogsstyrelsens Skogliga grunddata, två omdrev) och diken som fält i granskningslagret, med tabell för hur de används.
- **1.7** — avsnitt 5, R7A: TUVA som fält i granskningslagret och hur det används tillsammans med skiftena (TUVA äldre än 15 år ger *till fält* om inget annat underlag finns).
- **1.6** — avsnitt 5, R7A: hävd enligt jordbruksskiften som underlag (fältet `havd_skiften` i granskningslagret).
- **1.5** — avsnitt 5: ny regel R7 (utkast) för regelstyrd skrivbordsbedömning av naturtypsstatus.
- **1.4** — avsnitt 4 och 7: nya fält i granskningslagret (`forandringsorsak_forslag` samt de skrivskyddade stödfälten `prio`, `bevarandeplan_ar`, `area_ha`, `naturtyp_kod_text`) och blankettens kolumner Bevarandestatus/År.
- **1.3** — avsnitt 2, 3 och 8 uppdaterade: länsuttaget ur NNK Ajourhålla hämtades 2026-08-26 och granskningslagret för D-län är byggt och publicerat — väntar inte längre på detta.
