Welcome to the Suitebundle-AFIL wiki!

User and Account at Scancloud needed - https://www.scancloud.se/

# Implementationsdokumentation
All beskrivning utgår från rollen Administrator. Dokumentet tar hänsyn till implementation om kunden har en scanningslösning, se överskriften Invoice Log.
I dokumentet kan det finnas angivelser till övriga bilagor som också berör attestlösningen.
<br><br>
## AFIL – INVOICE LOG
Vid användning av Scancloud installeras bundlingen AFIL–Invoice Log, nr 72452.
1. Installera bundlen
2. Skapa en kopia av sökningen ”Invoice Log search” (Fakturalogg sökning). Döp den till passande namn, ex Företagsnamnet Invoice Log.<br>
I sökningen måste följande rad läggas till under Results. Sedan kan sökningen anpassas efter kundens önskemål och behov:<br>
Invoice date | H:custbody_af_i_date
3. Gå till Konfigurera > Företag > Allmänna inställningar (Setup > Company > General preferences.)
Under fliken Anpassade inställningar (Custom preferences) > AFIL – Invoice Log ska den nya sökningen anges.

### HOLD-FUNKTIONEN
Efter uppdatering 2018 har en Holdkryssruta lagts till i Invoice Log. Denna rutan återfinns på leverantörerna för att stoppa att fakturor skapas automatiskt. Funktionen kommer att användas på de leverantörer som exempelvis har inköpsordrar.<br>
### SKAPA LEVERANTÖRSKREDITAR/ CREATE VENDOR CREDITS
Under de allmänna inställningarna finns möjlighet att ange att en leverantörskredit ska skapas automatiskt. Denna funktion rekommenderas inte att användas. Om man inte bockar i detta kommer leverantörsfakturorna att fastna i invoice log.<br>
### ALLMÄNNNA INSTÄLLNINGAR
1. Hittas under Konfigurera> Företag> Allmänna inställningar> Fliken Anpassade inställningar


