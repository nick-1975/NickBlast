# NickBlast

Eén bericht, iedereen persoonlijk. NickBlast is een webpagina waarmee je een groep mensen elk een eigen WhatsApp-bericht stuurt, met hun naam erin, en ze in één keer in je Google Contacten zet, in een groep naar keuze.

Online: https://nick-1975.github.io/NickBlast/

## Hoe het werkt

1. Lijst invoeren: Excel-bestand kiezen, plakken of typen. Vier kolommen: voornaam, tussenvoegsel, achternaam, telefoonnummer.
2. Kies het land voor nummers zonder landcode, of geef aan dat de nummers al een landcode hebben.
3. Schrijf het bericht met `{voornaam}`, `{achternaam}` of `{naam}`.
4. Zet iedereen in Google Contacten, in een groep zoals "insjallah 2026". Zonder Google kan het ook met een .vcf-bestand.
5. Per persoon opent een knop WhatsApp met het bericht al ingevuld. Jij drukt zelf op verzenden.

## Privacy

De pagina heeft geen server. De lijst staat alleen in de browser op je telefoon (localStorage) en verdwijnt met "Alles wissen". Gegevens gaan alleen naar Google (als je die koppeling gebruikt) en naar WhatsApp (bij het versturen). Er staan geen namen, nummers of sleutels in deze repository.

## Google-koppeling instellen (eenmalig)

1. Google Cloud Console: nieuw project, People API aanzetten.
2. OAuth-toestemmingsscherm: External, testmodus, eigen Gmail-adres als testgebruiker.
3. Client aanmaken van het type Web application, met als Authorized JavaScript origin `https://nick-1975.github.io`.
4. Client-ID in de app plakken onder "Google-koppeling instellen".

## Gebruikt

- Google Identity Services en de Google People API
- SheetJS (xlsx 0.18.5, via cdnjs) voor het inlezen van Excel-bestanden
- wa.me-links van WhatsApp
