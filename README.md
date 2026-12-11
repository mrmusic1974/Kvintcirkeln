# Kvintcirkeln – låtskrivarens ackordguide

En interaktiv kvintcirkel för musikundervisning och eget låtskrivande. Allt ligger i en enda `index.html` – ingen installation, inga beroenden. Öppna filen i en webbläsare, eller använd den publicerade versionen via GitHub Pages.

## Vad verktyget gör

- **Interaktiv kvintcirkel** – yttre ringen dur, inre ringen parallellmoll. Klicka på en tonart för att välja den; grannarna i cirkeln markeras eftersom de är nära släkt musikteoretiskt.
- **Ackorden i tonarten** – de sex ackorden (I, ii, iii, IV, V, vi) med funktionsbeteckningar och en kort förklaring av ackordets roll. Klicka på ett ackord för att höra det som arpeggio följt av blockackord med bas.
- **Kända ackordföljder** – pop-hiten (I–V–vi–IV), jazz/visa (ii–V–I), känslosam moll (vi–IV–I–V), 50-talsballaden (I–vi–IV–V) och fler. De spelas upp i den valda tonarten, så eleverna hör att samma följd fungerar överallt.
- **Bygg din egen ackordföljd** – lägg till ackord med **+**, spela upp i loop med tempo-reglage och sjung eller spela melodi över. Byt tonart mitt i – följden transponeras automatiskt.
- **Skaltoner för melodin** – tonerna i dur- eller mollskalan, klickbara för att höra dem.
- **Låtskrivarguide** – sex korta steg från tonartsval till modulation.

## Ljudet

Ljudet skapas direkt i webbläsaren med Web Audio API: en varm, pianoliknande syntes med övertonsserie, mjuk attack, naturlig decay och ett lätt rumsreverb. Ingen ljudfil behövs, så verktyget fungerar även offline efter att sidan laddats.

## I undervisningen

Verktyget är tänkt för elever som gör egna låtar och behöver hjälp att välja ackord på ett vedertaget musikteoretiskt sätt:

1. Låt eleven välja en tonart som passar rösten eller instrumentet.
2. Börja med en känd ackordföljd och låt eleven improvisera melodi över loopen.
3. Byt ut ett ackord mot ett grannackord i cirkeln och diskutera vad som händer med känslan.
4. Bygg en egen följd, testa den i flera tonarter och skriv text till.
5. Prata om funktionerna: tonika är hemma, dominant skapar spänning, subdominant lyfter.

Fungerar på Chromebook, dator, surfplatta och mobil.

## Teknik

- En enda fil: `index.html` med inline CSS och JavaScript.
- Kvintcirkeln ritas som SVG.
- Inga externa typsnitt, bibliotek eller spårning. Inga elevuppgifter eller persondata.
