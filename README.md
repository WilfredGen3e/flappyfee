# Flappy Fee 🧚

Twee 8-bit spelletjes in pastelkleuren met **Fee Flapje**, gemaakt als schoolproject. In het menu kies je:

- 🌸 **Fladderen**: vlieg tussen de bloemen door en pak de glinsters voor extra punten.
- ✨ **Glinsterregen**: vang vallende glinsters en ontwijk de regendruppels. Je hebt 3 hartjes; een vallend hartje geeft er één terug.
- ⭐ **Wolkenjacht**: vlieg door een tunnel en schiet de boze wolkjes weg met je toverstaf. Ze worden groter als ze dichterbij komen, en later komen er dikkere wolken die meer treffers nodig hebben.

▶️ **Spelen:** https://wilfredgen3e.github.io/flappyfee/

## Besturing
- **Fladderen**: tik, klik of spatie
- **Glinsterregen** en **Wolkenjacht**: schuif met je vinger of muis, of gebruik de pijltjes (← →). In Wolkenjacht schiet de staf vanzelf.
- **⌂** of **Esc**: terug naar het menu
- **F** of ⛶: volledig scherm
- **M** of 🔊: geluid aan/uit

Het spel is bedoeld voor liggend scherm en past zich automatisch aan op iPhone, iPad en laptop.
Tip voor iPhone: kies in Safari *Deel → Zet op beginscherm*, dan start het spel schermvullend.

## Zelf aanpassen
Alles staat in `index.html`. Bovenaan het script staan de instellingen van beide spelletjes (zwaartekracht, ruimte tussen de bloemen, valsnelheid, aantal hartjes, schietsnelheid). Verander een getal en kijk wat er gebeurt.
De fee, bloemen en glinsters zijn getekend als pixelrijtjes (`BODY`, `WING`, `BLOOM_ROWS`, `DROP`, `HEART_ROWS`): elke letter is een kleur, een punt is doorzichtig.
