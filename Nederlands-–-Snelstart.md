# Nederlands – Snelstart

Hass-Cleaner onderzoekt bestanden, entities, apparaten en Recorder-gegevens in Home Assistant.

> **Let op:** controleer iedere selectie en maak bij voorkeur eerst een volledige Home Assistant-back-up. Gebruik is op eigen risico.

## Installeren

1. Ga naar **Instellingen → Apps → App store → Repositories**.
2. Voeg toe:

   `https://github.com/dkwolf1/Hass-Cleaner`

3. Installeer en start **Hass-Cleaner**.
4. Schakel eventueel **Tonen in zijbalk** in.

## Veilig beginnen

1. Kies **Nieuwe scan**.
2. Bekijk **Scanresultaten**.
3. Lees bij iedere categorie de voorbeelden en het advies.
4. Selecteer alleen onderdelen die je begrijpt.
5. Kies **Opschoning voorbereiden**.
6. Maak bij voorkeur een volledige back-up.
7. Test eerst met één oud logbestand of herkenbaar cachebestand.
8. Controleer daarna **Quarantaine** en voer een hersteltest uit.

## Belangrijk

- Scannen verandert niets.
- `unavailable` of `unknown` betekent niet automatisch dat een entity weg kan.
- Beschermde Home Assistant-bestanden zijn niet selecteerbaar.
- Bestanden gaan eerst naar quarantaine.
- Na de bewaartermijn wordt niets automatisch verwijderd.
- Entityverwijdering heeft geen individuele undo; herstel vereist een Home Assistant-back-up.
- Recorder-opschoning gebruikt de officiële `recorder.purge`-actie.

## Rapporten

- Markdown: lezen en delen
- CSV: filteren in Excel
- JSON: technische analyse

## Hulp en fouten melden

https://github.com/dkwolf1/Hass-Cleaner/issues

De volledige documentatie staat in het Engels in deze wiki.