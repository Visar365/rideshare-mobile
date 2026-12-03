# RideShare — Java 12 · Validimi dhe siguria mobile

## Çfarë ndërtova dhe çfarë verifikova

Ky raport përshkruan projektin RideShare që gjendet në `aplikacioni/`. Shqyrtova kodin dhe skemën e Java 11 për të përgatitur provat e Java 12. Nuk i ekzekutova skenarët me databazë Neon ose me dy sesione të kyçura, prandaj rezultatet e mëposhtme të provave shënohen qartë si të paprovuara. Pamjet e simulimit në materialin mësimor nuk janë prova nga aplikacioni im.

Në implementimin ekzistues, `src/lib/njoftimet.ts` e dërgon pranimin te funksioni PostgreSQL `rideshare_pergjigju`. Funksioni kontrollon rolin dhe pronësinë e shoferit, ndryshon statusin e kërkesës dhe ul vendet në të njëjtin funksion të databazës. Butoni në ndërfaqe nuk është kontroll sigurie: kërkesa mund të thirret jashtë ndërfaqes, prandaj serveri dhe databaza duhet të verifikojnë sesionin, rolin, pronësinë dhe kapacitetin.

## Përgatitja e provës

Në të dhënat demo të kodit shfaqen udhëtimet `1` (2 vende, shoferi demo), `2` (1 vend, pa shofer të caktuar) dhe `3` (0 vende). Këto janë të dhëna në memorie për zhvillim lokal, jo prova në Neon. ID-të demo të roleve në kod janë `90000001` (shofer) dhe `90000002` (udhëtar); ato nuk përfaqësojnë llogari reale. Nuk krijova udhëtim ose kërkesa të reja dhe nuk hapa dy sesione prove.

Skema `schema-java11.sql` pret tabelat e Java 5 dhe Java 11. Për provë me bazë të dhënash duhen profile udhëtarësh të veçantë, shofer pronar dhe kërkesa në pritje. Mos vendos në raport cookies, token-e, kredenciale ose të dhëna personale.

## Provat

### Rasti 1 · Pranimi i vlefshëm

- **Gjendja para/pas:** Nuk u ekzekutua; nuk kam vlera të matura për ID-në, statusin ose vendet.
- **Pritshmëria nga kodi:** Shoferi pronar pranon një kërkesë në pritje; `rideshare_pergjigju` ul vendet me 1, ndryshon statusin në `pranuar` dhe krijon njoftim.
- **Rileximi dhe përsëritja:** Nuk u provuan në aplikacion. Nga funksioni, kërkesa që nuk është më `ne_pritje` refuzohet, ndaj përsëritja e së njëjtës ID pritet të mos ulë përsëri vendet. Kjo duhet konfirmuar me gjendjen e databazës.

### Rasti 2 · Serveri refuzon veprimin e palejuar

- **Veprimi nga sesioni i udhëtarit, pa sesion dhe me ID të pavlefshme:** Nuk u provuan. Nuk kam kod HTTP ose mesazh real për të raportuar.
- **Pritshmëria nga kodi:** `pergjigjuKerkeses` kthen `false` nëse profili mungon ose nuk ka rolin `shofer`; funksioni në databazë kontrollon gjithashtu shoferin pronar. Rruga e veprimit nuk i beson rolit të dërguar nga klienti.
- **Kufizim i vërejtur në shqyrtimin statik:** ID-ja e kërkesës dërgohet në funksion pa validim formati në `pergjigjuKerkeses`. Funksioni nuk gjen kërkesë të tillë dhe kthen dështim, por sjelljen dhe mesazhin përfundimtar duhet t’i provoj.

### Rasti 3 · Vendi i fundit, vetëm një fitues

- **Udhëtim me 1 vend dhe dy kërkesa:** Nuk u krijua dhe nuk u provua në databazë.
- **Thirrje paralele dhe rezultatet:** Nuk u nisën thirrje të mbivendosura; nuk ka përgjigje reale ose pamje të Network-ut për t’i raportuar.
- **Pritshmëria nga kodi:** Funksioni bllokon kërkesën e synuar me `FOR UPDATE`, pastaj ul vendet vetëm me kushtin `vende > 0`. Kërkesa tjetër për vendin e fundit duhet dështojë pasi vendi konsumohet. Njoftimet dhe statusi ndryshohen në të njëjtin funksion SQL, por këtë sjellje nën garë nuk e kam konfirmuar praktikisht.
- **Rileximi nga udhëtarët dhe rendi i kundërt:** Nuk u provuan.

## Ku gjendet puna

Rrugët relative ndaj `aplikacioni/`:

- `src/lib/njoftimet.ts` — verifikon profilin dhe rolin, krijon kërkesa dhe thërret funksionin e përgjigjes.
- `src/lib/session.ts` dhe `src/lib/lejet.ts` — marrin sesionin/profilin dhe rolin nga ana e serverit.
- `src/app/panel/actions.ts` — veprimet e panelit; pranimi kalon te funksioni i bibliotekës.
- `schema-java11.sql` — tabelat `kerkesat` dhe `njoftimet`, kufizimet unike dhe `rideshare_pergjigju`.
- `src/lib/demo.ts` — simulimi lokal në memorie; nuk zëvendëson provën me databazë.

Në `rideshare_pergjigju`, rreshti i kërkesës kyçet, kontrollohet që kërkesa të jetë në pritje dhe që udhëtimi t’i takojë shoferit. Për pranim, ulja e vendeve ka kushtin `vende > 0`; më pas ndryshohen statusi dhe njoftimi. Funksioni SQL është një transaksion i vetëm i databazës. Skema Java 11 ka `UNIQUE (udhetim_id, udhetar_id)` për të mos krijuar dy kërkesa të të njëjtit udhëtar për të njëjtin udhëtim. Nuk gjeta në projekt link të publikuar të aplikacionit.

## Prova me kolegun

Nuk u bë provë me koleg. Nuk kam ID ose rend të zgjedhur, parashikim të regjistruar, rezultat apo feedback për të raportuar. Ky hap mbetet për t’u kryer me të dhëna prove.

## Kufizimi dhe hapat e ardhshëm

Puna u shqyrtua në kod, por nuk u provua me sesione të veçanta ose databazë. Për ta mbyllur verifikimin duhet ekzekutuar skema në një bazë prove, matur gjendja para dhe pas çdo skenari, provuar dështimi pa sesion dhe nga udhëtari, dhe nisur dy pranime njëkohësisht për dy kërkesa të ndryshme që konkurrojnë për një vend. Duhet ruajtur vetëm përgjigjja reale dhe gjendja përfundimtare; nëse një provë dështon, raportohet dështimi dhe jo pritshmëria si rezultat.

Simulimi lokal i përdorur gjatë zhvillimit ruan gjendjen vetëm në memorie dhe nuk provon sjelljen e PostgreSQL/Neon nën konkurrencë. Pamjet e dhëna me detyrën janë udhëzime dhe shembuj të simulimit mësimor, jo dëshmi e ekzekutimit të këtij projekti.

## Ndihma nga AI (Artificial Intelligence – inteligjencë artificiale)

Përdora AI për të shqyrtuar skedarët e projektit dhe për të hartuar këtë raport. Përshkrimet e kodit u krahasuan me `njoftimet.ts`, `session.ts`, `schema-java11.sql` dhe skemën e udhëtimeve. AI nuk ekzekutoi prova dhe asnjë rezultat i matur nuk është sajuar.

## Pas dorëzimit të parë

Linku i Issue-t, commit-i i kontrolluar dhe përmirësimet pas feedback-ut do të shtohen pasi të kryhen. Këto të dhëna nuk janë dhënë ende.
