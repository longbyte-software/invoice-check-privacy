# PageSafe PDF – Privacybeleid

PageSafe PDF ("PageSafe" in de app) heette tot en met versie 1.0.1 Invoice Check. Het is dezelfde app.

[English](README.md) · [Deutsch](de.md) · [Español](es.md) · [Français](fr.md) · [Italiano](it.md) · **Nederlands** · [Polski](pl.md) · [Português](pt.md) · [Tiếng Việt](vi.md) · [日本語](ja.md)

**Uitgever:** LongByte Software
**Laatst bijgewerkt:** 26 december 2026
**Contact:** longle.152.work@gmail.com

## Uw bestanden

PageSafe opent en wijzigt uw pdf's, afbeeldingen en facturen op uw eigen computer. Bestanden, paginatekst, wachtwoorden, bestandsnamen, mapnamen, namen van leveranciers, bedragen, bankgegevens en belastingnummers worden nooit ergens naartoe verzonden. De enige uitzondering zijn de belastingnummers in de twee onlinecontroles hieronder, als u die inschakelt.

Sommige gegevens worden op uw computer opgeslagen, in de eigen mappen van de app (`com.invoicecheck.app` in `%APPDATA%` en `%LOCALAPPDATA%`):

- bankgegevens die u per leverancier als vertrouwd hebt aangemerkt, en de e-maildomeinen waar de vertrouwde facturen van de leverancier vandaan kwamen;
- namen van leveranciers, factuurnummers, datums en totaalbedragen die u hebt gecontroleerd, om dubbele facturen te vinden;
- uw notities over telefoongesprekken met leveranciers: datum, telefoonnummer, persoon, resultaat en notitie;
- hoeveel bestanden u deze maand hebt gecontroleerd (Gratis abonnement), met een korte code voor elk bestand in plaats van de naam;
- uw instellingen, met de naam die u voor rapporten hebt ingevuld, als u dat hebt gedaan;
- op hoeveel dagen de app nuttig was en wanneer de app voor het laatst om een beoordeling vroeg;
- de paden van de laatst geopende bestanden (getoond als recente bestanden; u kunt de lijst wissen);
- handtekeningen die u hebt gemaakt (als afbeelding, zodat u ze opnieuw kunt gebruiken; u kunt ze elk in de app verwijderen);
- pagina's die u hebt gescand en nog niet als pdf hebt opgeslagen, met hun volgorde, draaiing en uitsnede, zodat ze bij een crash niet verloren gaan (in de map `scans`). Ze worden verwijderd zodra u de pdf opslaat of de scan verwijdert;
- de laatst gebruikte scanner en scaninstellingen, en scanners die u via een adres hebt toegevoegd;
- kopieën van factuurbijlagen uit e-mails die u hebt gecontroleerd, zodat ze kunnen worden weergegeven. Ze worden verwijderd zodra de app de volgende keer start;
- een foutenlogboek (zie hieronder).

Als u de app verwijdert, worden deze mappen ook verwijderd. Bestanden die u zelf hebt opgeslagen, een gedeelde map en het pictogram op uw bureaublad blijven staan totdat u ze verwijdert.

## Foutenlogboek

Als er iets misgaat, schrijft de app een regel in een klein bestand op uw computer (`crash.log`): de tijd, de appversie, de plaats in het programma en de foutmelding. Bestandspaden, tekst tussen dubbele aanhalingstekens en e-mailadressen worden verwijderd uit meldingen van de schermen van de app. De app verzendt dit bestand nooit. "Logboek kopiëren" ("Copy error log") in Instellingen kopieert de laatste regels, met uw Windows-versie, zodat u ze in een bericht aan ons kunt plakken als u dat wilt.

## Bureaubladpictogram en klembord

Bij de eerste start zet de app uit de Microsoft Store eenmalig het pictogram van de app op uw bureaublad. U kunt het verwijderen of uitschakelen in Instellingen.

De app kopieert alleen tekst naar het klembord als u ervoor kiest iets te kopiëren. De app leest het klembord niet uit zichzelf. De app gebruikt de microfoon en de camera niet.

## Scannen

Scannen gebeurt alleen tussen uw computer en uw scanner. Zolang de scanweergave open is, vraagt de app aan Windows welke scanners zijn geïnstalleerd en aan uw lokale netwerk welke scanners er zijn (een standaard mDNS-vraag die apparaten in hetzelfde netwerk kunnen zien). Daarna praat de app rechtstreeks met de scanner die u kiest, om te lezen wat die kan, de scan te starten en de pagina's te ontvangen.

De app maakt alleen verbinding met adressen in uw lokale netwerk. Internetadressen worden geweigerd. Gescande pagina's gaan van de scanner naar uw computer en nergens anders heen. Voordat u de scanweergave opent, zoekt de app niet naar scanners.

## Optionele online btw-controle (standaard uitgeschakeld)

Als u in Instellingen de optie "Btw-nummers in de EU online controleren (VIES)" ("Check EU VAT numbers online (VIES)") inschakelt, stuurt de app de btw-nummers die op een factuur staan naar de VIES-dienst van de Europese Commissie, om na te gaan of ze zijn geregistreerd. Er wordt niets anders verzonden: geen bestand, geen bedrag, geen bankgegevens. Zie de [VIES-privacyverklaring](https://ec.europa.eu/taxation_customs/vies/).

## Optionele online ABN-controle (standaard uitgeschakeld)

Als u in Instellingen de optie "Australische ABN's online controleren (ABN Lookup)" ("Check Australian ABNs online (ABN Lookup)") inschakelt, stuurt de app de Australische bedrijfsnummers (ABN's) die op een factuur staan naar de dienst ABN Lookup van het Australian Business Register, om na te gaan of ze actief zijn en bij wie ze horen. Er wordt niets anders verzonden. Zie de [privacyinformatie van ABN Lookup](https://abr.business.gov.au/).

## Uiterlijk van facturen

Om te waarschuwen wanneer een factuur er anders uitziet dan eerdere facturen van een leverancier, slaat de app per leverancier de naam op van het programma waarmee elke factuur is gemaakt, de namen van de lettertypen en het papierformaat. Dit blijft in de map van de app (of in uw gedeelde map), net als de overige leveranciersgegevens.

## Opdrachtregel (Pro)

De opdrachtregel werkt zoals de app: hij leest bestanden op uw computer en toont of bewaart het resultaat op uw computer. Er wordt niets verzonden.

## Gedeelde map (optioneel)

Als u in Instellingen een gedeelde map kiest, worden vertrouwde bankgegevens, de factuurgeschiedenis en notities over terugbelafspraken in die map opgeslagen in plaats van alleen op deze computer. Iedereen die die map kan openen, kan ze lezen. De app uploadt de map nergens naartoe; uw synchronisatiedienst (bijvoorbeeld OneDrive) doet dat wel, onder zijn eigen voorwaarden.

## Bewaakte map (optioneel, Pro)

Als u in Instellingen een map kiest om te bewaken, zoekt de app daar naar nieuwe facturen zolang de app open is en controleert ze op uw computer.

## Anonieme gebruiksgegevens (optioneel, standaard uitgeschakeld)

De app vraagt toestemming voordat er iets wordt verzonden. Als u akkoord gaat, verzendt de app anonieme gebeurtenissen, zoals "een controle is voltooid", "een controle is mislukt", "het voorbeeld kon niet worden geopend", "een pdf is geopend" (met het aantal pagina's), "een hulpmiddel is gebruikt" (met de naam van het hulpmiddel) of "de app is vastgelopen in bestand X, regel Y". Ze helpen ons problemen te vinden en op te lossen.

Elke gebeurtenis kan het volgende bevatten: de naam van de gebeurtenis, de appversie, de taalinstelling van Windows, een willekeurig sessienummer dat verandert telkens wanneer de app start, en korte codes of getallen zoals de kleur van het resultaat, het bestandstype (bijvoorbeeld `pdf`), het aantal bestanden, of u Pro hebt, of een foutcode.

Gebeurtenissen bevatten nooit de inhoud van bestanden, bestandsnamen, paden, namen, bedragen, bank- of belastingnummers. De app verwijdert elke waarde die niet op een korte code lijkt voordat er iets wordt verzonden.

Gebeurtenissen worden verzonden naar Aptabase ([aptabase.com](https://aptabase.com)), gehost in de EU of de VS. Aptabase gebruikt geen cookies of apparaat-id's.

U kunt dit op elk moment uitschakelen met de schakelaar "Anonieme gebruiksgegevens verzenden" ("Send anonymous usage data") linksonder in de app.

## Updates

Updates komen van de Microsoft Store. De app kan de Store vragen of er een update beschikbaar is. Daarvoor geldt de eigen privacyverklaring van Microsoft.

## Aankopen

Aankopen verlopen via de Microsoft Store. De app vraagt de Store of u Pro hebt en hoeveel extra controles u nog over hebt. Wij zien uw betaalgegevens niet.

## Feedback

De knop "Feedback" ("Feedback") opent uw eigen e-mailapp, met uw bericht, uw sterrenscore, de appversie en de taal van de app al ingevuld. Er wordt niets verzonden totdat u in uw e-mailapp op Verzenden drukt. Er wordt geen factuur of bestand bijgevoegd. Wij gebruiken uw e-mailadres alleen om u te antwoorden en om de app te verbeteren.

Als anonieme gebruiksgegevens zijn ingeschakeld, registreert de app ook dat er feedback is gegeven, uitsluitend met de sterrenscore en het onderwerp (bijvoorbeeld "idee"), nooit uw bericht.

De app kan u om een beoordeling vragen, hoogstens twee keer. Beoordelingen en recensies verlopen via de Microsoft Store, onder de voorwaarden van Microsoft. Als anonieme gebruiksgegevens zijn ingeschakeld, registreert de app alleen of het beoordelingsvenster van de Store is gebruikt of gesloten, nooit uw beoordeling.

## Kinderen

PageSafe is niet bedoeld voor kinderen. Wij verzamelen niet bewust gegevens van kinderen.

## Wijzigingen

Als dit beleid wordt gewijzigd, wordt de nieuwe versie op https://github.com/longbyte-software/invoice-check-privacy geplaatst met een nieuwe datum. De kopie in de app verandert met de volgende update.

## Contact

Vragen? Schrijf naar longle.152.work@gmail.com.
