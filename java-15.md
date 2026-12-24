# RideShare — Java 15

## Çfarë ndërtova

Java 15 përmbledh demonstrimin dhe shpjegimin e rrjedhës së kërkesës për udhëtim. Në kodin e shqyrtuar, udhëtari mund të krijojë kërkesë për një udhëtim; serveri kontrollon rolin dhe identitetin e sesionit. Për njoftimet ka endpoint-e për lexim dhe shënim si të lexuar, ndërsa shoferi mund t’i përgjigjet kërkesës përmes logjikës server-side. Këto janë rrjedha të implementuara në kod, por nuk i verifikova duke i ekzekutuar në UI.

## Provat që bëra

### Prova 1: Demoja ka një fillim, veprim dhe rezultat të qartë

**Rrjedha e planifikuar për demonstrim:** Nis me një udhëtar të identifikuar dhe një udhëtim me vende të lira; udhëtari dërgon kërkesën; shoferi hap kërkesat në pritje dhe përgjigjet; udhëtari rifreskon njoftimet dhe hap njoftimin.

**Pritshmëria:** Kërkesa krijohet vetëm për rol udhëtari, përgjigjja pranohet vetëm nga shoferi që ka të drejtë mbi udhëtimin, dhe njoftimi shfaq statusin e përditësuar.

**Çfarë ndodhi realisht:** Nuk e ekzekutova demonstrimin në shfletues, prandaj nuk ka rezultat funksional për t’u raportuar. Nga kontrolli statik, `njoftimet.ts` importon pesë funksione demo që nuk eksportohen në `demo.ts`. Kjo shkakton gabimet TS2305 të regjistruara në raportin Java 14 dhe e pengon verifikimin e rrjedhës demo. Ky përshkrim nuk është provë se skenari kalon.

### Prova 2: Shpjegimi i kontributit

Mund ta shpjegoj rrjedhën pa hapur kodin: aplikacioni merr kërkesën nga udhëtari, kontrollon sesionin dhe rolin në server, ruan kërkesën në databazë ose përdor degën demo lokale, pastaj shoferi përgjigjet dhe udhëtarit i paraqitet njoftimi. Kontrolli i rolit dhe pronësisë bëhet në server, që klienti të mos vendosë vetë nëse veprimi lejohet.

Për këtë raport verifikova vetë emrat dhe rrjedhën e funksioneve në `aplikacioni/src/lib/njoftimet.ts`, `aplikacioni/src/lib/demo.ts` dhe komponentin `Njoftimet.tsx`. Pjesa e shpjegimit u hartua me ndihmën e AI; nuk pretendoj se çdo rresht i kodit është shkruar nga unë.

### Prova 3: Linku i demos dhe kufizimet

**Repository:** https://github.com/Visar365/rideshare-mobile

**Demo publike:** Nuk gjeta URL publike të verifikueshme për këtë version. Prandaj nuk po jap link demo dhe nuk pretendoj se publikimi u kontrollua.

**Kufizimet e verifikuara:** `package.json` nuk ka skript `test`. Java 14 dokumenton se `npm run typecheck` dështoi për eksportet demo që mungojnë dhe `npm run build` dështoi nga instalimi lokal i Next.js. Nuk u krye ekzekutim CI apo provë në Neon për Java 15. Gjendja demo ruhet vetëm në memorien e procesit lokal dhe nuk është provë për databazë të qëndrueshme.

## Ku gjendet puna

Kodi është në repository-n e mësipërm, nën `aplikacioni/src/lib/njoftimet.ts`, `aplikacioni/src/app/api/njoftimet/`, `aplikacioni/src/app/udhetimi/[id]/kerkesa/actions.ts` dhe `aplikacioni/src/components/Njoftimet.tsx`. Raporti i javës 14 gjendet te `java-14.md`. Këto skedarë janë ndryshime lokale të paverifikuara në kopjen e kontrolluar; HEAD ishte `688ff95be1ecddd1b046568355be1f6a3eab6fe8`, ndaj ky SHA nuk përfaqëson kodin lokal të Java 15.

## Çfarë mbetet për përmirësim

Duhet të plotësohen eksportet demo që mungojnë dhe të bëhet instalim i pastër i varësive. Më pas duhen ekzekutuar kontrollet, provuar rrjedha me role udhëtari dhe shoferi, dhe dokumentuar një URL publike vetëm nëse publikimi kryhet e verifikohet. Deri atëherë, demonstrimi dhe rezultatet e skenarëve mbeten të paprovuara.

## Ndihma nga AI (Artificial Intelligence – inteligjencë artificiale)

Përdora AI për të lexuar modelin e raportit dhe për të ndihmuar në përmbledhjen e kodit dhe kufizimeve. Kontrollova skedarët e projektit dhe informacionin e Git-it; nuk ekzekutova test, build apo demonstrim gjatë plotësimit të këtij raporti. Rezultatet e komandave të mëparshme përmenden siç janë dokumentuar te Java 14 dhe nuk paraqiten si kontrolle të përsëritura.
