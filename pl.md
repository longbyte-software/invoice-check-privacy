# PageSafe PDF - Polityka prywatności

PageSafe PDF (w aplikacji „PageSafe”) do wersji 1.0.1 nosił nazwę Invoice Check. To ta sama aplikacja.

[English](README.md) · [Deutsch](de.md) · [Español](es.md) · [Français](fr.md) · [Italiano](it.md) · [Nederlands](nl.md) · **Polski** · [Português](pt.md) · [Tiếng Việt](vi.md) · [日本語](ja.md)

**Wydawca:** LongByte Software
**Ostatnia aktualizacja:** 26 grudnia 2026
**Kontakt:** longle.152.work@gmail.com

## Twoje pliki

PageSafe otwiera i zmienia Twoje pliki PDF, obrazy i faktury na Twoim komputerze. Pliki, tekst stron, hasła, nazwy plików, nazwy folderów, nazwy dostawców, kwoty, dane bankowe i numery podatkowe nigdy nie są nigdzie wysyłane. Jedynym wyjątkiem są numery podatkowe w dwóch opisanych niżej sprawdzeniach online, jeśli je włączysz.

Niektóre dane są zapisywane na Twoim komputerze, we własnych folderach aplikacji (`com.invoicecheck.app` w `%APPDATA%` i `%LOCALAPPDATA%`):

- dane bankowe, którym zaufałeś(-aś), przypisane do dostawcy, oraz domeny e-mail, z których przyszły zaufane faktury dostawcy;
- nazwy dostawców oraz numery, daty i kwoty sprawdzonych faktur, służące do wykrywania duplikatów;
- Twoje notatki o rozmowach telefonicznych z dostawcami: data, numer telefonu, osoba, wynik i notatka;
- liczba plików sprawdzonych w tym miesiącu (plan Free), z krótkim kodem każdego pliku zamiast jego nazwy;
- Twoje ustawienia, wraz z nazwą wpisaną do raportów, jeśli została podana;
- liczba dni, w których aplikacja była przydatna, oraz to, kiedy ostatnio poprosiła o ocenę;
- ścieżki ostatnio otwartych plików (widoczne jako ostatnie pliki; listę można wyczyścić);
- utworzone przez Ciebie podpisy (jako obrazy, aby można było użyć ich ponownie; każdy można usunąć w aplikacji);
- strony zeskanowane i jeszcze niezapisane jako PDF, wraz z kolejnością, obrotem i przycięciem, aby awaria nie spowodowała ich utraty (w folderze `scans`). Są usuwane po zapisaniu pliku PDF lub usunięciu skanu;
- ostatnio używany skaner i ustawienia skanowania oraz skanery dodane przez podanie adresu;
- kopie załączników faktur z sprawdzonych wiadomości e-mail, aby można je było wyświetlić. Są usuwane przy następnym uruchomieniu aplikacji;
- dziennik błędów (patrz niżej).

Odinstalowanie aplikacji usuwa te foldery. Pliki zapisane przez Ciebie, folder współdzielony i ikona na pulpicie pozostają, dopóki ich nie usuniesz.

## Dziennik błędów

Gdy coś pójdzie nie tak, aplikacja zapisuje wiersz w małym pliku na Twoim komputerze (`crash.log`): czas, wersję aplikacji, miejsce w programie i komunikat o błędzie. Ścieżki plików, tekst w podwójnym cudzysłowie i adresy e-mail są usuwane z komunikatów interfejsu aplikacji. Aplikacja nigdy nie wysyła tego pliku. Opcja „Kopiuj dziennik" ("Copy error log") w Ustawieniach kopiuje ostatnie wiersze wraz z wersją systemu Windows, aby można było wkleić je do wiadomości do nas, jeśli zechcesz.

## Ikona na pulpicie i schowek

Przy pierwszym uruchomieniu aplikacja z Microsoft Store jeden raz umieszcza swoją ikonę na pulpicie. Możesz ją usunąć lub wyłączyć w Ustawieniach.

Aplikacja kopiuje tekst do schowka tylko wtedy, gdy zdecydujesz się coś skopiować. Sama nie odczytuje schowka. Nie używa mikrofonu ani kamery.

## Skanowanie

Skanowanie odbywa się wyłącznie między Twoim komputerem a Twoim skanerem. Gdy widok skanowania jest otwarty, aplikacja pyta system Windows o zainstalowane skanery i pyta sieć lokalną, jakie skanery w niej są (standardowe zapytanie mDNS, widoczne dla urządzeń w tej samej sieci). Następnie łączy się bezpośrednio z wybranym przez Ciebie skanerem, aby odczytać jego możliwości, rozpocząć skanowanie i odebrać strony.

Aplikacja łączy się tylko z adresami w Twojej sieci lokalnej. Odrzuca adresy internetowe. Zeskanowane strony trafiają ze skanera na Twój komputer i nigdzie indziej. Zanim otworzysz widok skanowania, aplikacja nie szuka skanerów.

## Opcjonalne sprawdzanie VAT online (domyślnie wyłączone)

Jeśli w Ustawieniach włączysz opcję „Sprawdzaj numery VAT UE online (VIES)" ("Check EU VAT numbers online (VIES)"), aplikacja wyśle numery VAT znalezione na fakturze do usługi VIES Komisji Europejskiej, aby sprawdzić, czy są zarejestrowane. Nie jest wysyłane nic więcej: ani plik, ani kwota, ani dane bankowe. Zobacz [oświadczenie o ochronie prywatności VIES](https://ec.europa.eu/taxation_customs/vies/).

## Opcjonalne sprawdzanie ABN online (domyślnie wyłączone)

Jeśli w Ustawieniach włączysz opcję „Sprawdzaj australijskie numery ABN online (ABN Lookup)" ("Check Australian ABNs online (ABN Lookup)"), aplikacja wyśle australijskie numery identyfikacji przedsiębiorstw (ABN) znalezione na fakturze do usługi ABN Lookup należącej do Australian Business Register, aby sprawdzić, czy są aktywne i do kogo należą. Nie jest wysyłane nic więcej. Zobacz [informacje o ochronie prywatności ABN Lookup](https://abr.business.gov.au/).

## Wygląd faktur

Aby ostrzegać, gdy faktura wygląda inaczej niż wcześniejsze faktury danego dostawcy, aplikacja zapisuje dla każdego dostawcy nazwę programu, który utworzył każdą fakturę, nazwy czcionek oraz rozmiar papieru. Dane te pozostają w folderze aplikacji (lub w Twoim folderze współdzielonym), tak jak pozostałe dane dostawców.

## Wiersz poleceń (Pro)

Wiersz poleceń działa tak samo jak aplikacja: odczytuje pliki na Twoim komputerze i wyświetla lub zapisuje wynik na Twoim komputerze. Niczego nie wysyła.

## Folder współdzielony (opcjonalnie)

Jeśli w Ustawieniach wybierzesz folder współdzielony, zaufane dane bankowe, historia faktur i notatki z kontaktu zwrotnego są przechowywane w tym folderze, a nie tylko na tym komputerze. Każdy, kto może otworzyć ten folder, może je odczytać. Aplikacja nie przesyła folderu nigdzie; robi to Twoja usługa synchronizacji (na przykład OneDrive), zgodnie z własnymi warunkami.

## Obserwowany folder (opcjonalnie, Pro)

Jeśli w Ustawieniach wybierzesz folder do obserwowania, aplikacja szuka w nim nowych faktur, gdy jest otwarta, i sprawdza je na Twoim komputerze.

## Anonimowe dane o użytkowaniu (opcjonalne, domyślnie wyłączone)

Aplikacja pyta o zgodę, zanim cokolwiek wyśle. Jeśli wyrazisz zgodę, wysyła anonimowe zdarzenia, takie jak „sprawdzanie zakończone", „sprawdzanie nie powiodło się", „nie udało się otworzyć podglądu", „otwarto plik PDF" (z liczbą stron), „użyto narzędzia" (z nazwą narzędzia) lub „aplikacja uległa awarii w pliku X, wiersz Y". Pomagają nam one znajdować i naprawiać problemy.

Każde zdarzenie może zawierać: nazwę zdarzenia, wersję aplikacji, ustawienie języka Windows, losowy numer sesji zmieniający się przy każdym uruchomieniu aplikacji oraz krótkie kody lub liczby, takie jak kolor wyniku, typ pliku (na przykład `pdf`), liczba plików, informacja, czy masz Pro, lub kod błędu.

Zdarzenia nigdy nie zawierają treści plików, nazw plików, ścieżek, nazw, kwot, numerów rachunków bankowych ani numerów podatkowych. Aplikacja usuwa przed wysłaniem każdą wartość, która nie wygląda jak krótki kod.

Zdarzenia są wysyłane do Aptabase ([aptabase.com](https://aptabase.com)), hostowanego w UE lub w USA. Aptabase nie używa plików cookie ani identyfikatorów urządzeń.

Możesz to wyłączyć w dowolnym momencie za pomocą przełącznika „Wysyłaj anonimowe dane o użytkowaniu" ("Send anonymous usage data") w lewym dolnym rogu aplikacji.

## Aktualizacje

Aktualizacje pochodzą z Microsoft Store. Aplikacja może zapytać Sklep, czy dostępna jest aktualizacja. Zasady te reguluje własne oświadczenie o ochronie prywatności firmy Microsoft.

## Zakupy

Zakupy odbywają się za pośrednictwem Microsoft Store. Aplikacja pyta Sklep, czy masz Pro i ile dodatkowych sprawdzeń Ci pozostało. Nie widzimy Twoich danych płatniczych.

## Opinie

Przycisk „Opinia" ("Feedback") otwiera Twoją własną aplikację pocztową z wypełnioną wiadomością, oceną w gwiazdkach, wersją aplikacji i językiem aplikacji. Nic nie jest wysyłane, dopóki nie naciśniesz „Wyślij" w swojej aplikacji pocztowej. Nie jest dołączana żadna faktura ani plik. Twojego adresu e-mail używamy wyłącznie do udzielenia odpowiedzi i do ulepszania aplikacji.

Jeśli anonimowe dane o użytkowaniu są włączone, aplikacja zapisuje również informację, że przekazano opinię, wraz wyłącznie z oceną w gwiazdkach i tematem (na przykład „pomysł"), nigdy z Twoją wiadomością.

Aplikacja może poprosić Cię o ocenę, najwyżej dwa razy. Oceny i recenzje są przekazywane za pośrednictwem Microsoft Store, zgodnie z warunkami firmy Microsoft. Jeśli anonimowe dane o użytkowaniu są włączone, aplikacja zapisuje tylko, czy okno oceny Sklepu zostało użyte, czy zamknięte, nigdy Twoją ocenę.

## Dzieci

PageSafe nie jest przeznaczony dla dzieci. Świadomie nie zbieramy danych od dzieci.

## Zmiany

Jeśli niniejsza polityka ulegnie zmianie, nowa wersja zostanie opublikowana pod adresem https://github.com/longbyte-software/invoice-check-privacy z nową datą. Kopia w aplikacji zmienia się wraz z następną aktualizacją.

## Kontakt

Masz pytania? Napisz na adres longle.152.work@gmail.com.
