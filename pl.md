# PageSafe PDF - Polityka prywatności

PageSafe PDF (w aplikacji „PageSafe”) do wersji 1.0.1 nosił nazwę Invoice Check. To ta sama aplikacja.

[English](README.md) · [Deutsch](de.md) · [Español](es.md) · [Français](fr.md) · [Italiano](it.md) · [Nederlands](nl.md) · **Polski** · [Português](pt.md) · [Tiếng Việt](vi.md) · [日本語](ja.md)

**Wydawca:** LongByte Software
**Ostatnia aktualizacja:** 25 grudnia 2026
**Kontakt:** longle.152.work@gmail.com

## Twoje pliki

PageSafe otwiera i zmienia Twoje pliki PDF, obrazy i faktury na Twoim komputerze. Pliki, tekst stron, hasła, nazwy plików, nazwy folderów, nazwy dostawców, kwoty, dane bankowe i numery VAT nigdy nie są nigdzie wysyłane.

Niektóre dane są zapisywane na Twoim komputerze, we własnym folderze aplikacji (`%APPDATA%\com.invoicecheck.app`):

- dane bankowe, którym zaufałeś(-aś), przypisane do dostawcy;
- numery i kwoty sprawdzonych faktur, służące do wykrywania duplikatów;
- liczba plików sprawdzonych w tym miesiącu (plan Free);
- Twoje ustawienia;
- ścieżki ostatnio otwartych plików (widoczne jako ostatnie pliki; listę można wyczyścić);
- utworzone przez Ciebie podpisy (jako obrazy, aby można było użyć ich ponownie; każdy można usunąć w aplikacji);
- strony zeskanowane i jeszcze niezapisane jako PDF, wraz z kolejnością, obrotem i przycięciem, aby awaria nie spowodowała ich utraty (w folderze `scans`). Są usuwane po zapisaniu pliku PDF lub usunięciu skanu;
- ostatnio używany skaner i ustawienia skanowania oraz skanery dodane przez podanie adresu;
- kopie załączników faktur z sprawdzonych wiadomości e-mail, aby można je było wyświetlić. Są usuwane przy następnym uruchomieniu aplikacji.

Odinstalowanie aplikacji usuwa ten folder.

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

## Anonimowe dane o użytkowaniu (opcjonalne, domyślnie wyłączone)

Aplikacja pyta o zgodę, zanim cokolwiek wyśle. Jeśli wyrazisz zgodę, wysyła anonimowe zdarzenia, takie jak „sprawdzanie zakończone", „sprawdzanie nie powiodło się", „nie udało się otworzyć podglądu", „otwarto plik PDF" (z liczbą stron), „użyto narzędzia" (z nazwą narzędzia) lub „aplikacja uległa awarii w pliku X, wiersz Y". Pomagają nam one znajdować i naprawiać problemy.

Każde zdarzenie może zawierać: nazwę zdarzenia, wersję aplikacji, ustawienie języka Windows, losowy numer sesji zmieniający się przy każdym uruchomieniu aplikacji oraz krótkie kody, takie jak kolor wyniku, typ pliku (na przykład `pdf`) lub kod błędu.

Zdarzenia nigdy nie zawierają treści plików, nazw plików, ścieżek, nazw, kwot, numerów rachunków bankowych ani numerów podatkowych. Aplikacja usuwa przed wysłaniem każdą wartość, która nie wygląda jak krótki kod.

Zdarzenia są wysyłane do Aptabase ([aptabase.com](https://aptabase.com)), hostowanego w UE lub w USA. Aptabase nie używa plików cookie ani identyfikatorów urządzeń.

Możesz to wyłączyć w dowolnym momencie za pomocą przełącznika „Wysyłaj anonimowe dane o użytkowaniu" ("Send anonymous usage data") w lewym dolnym rogu aplikacji.

## Aktualizacje

Aktualizacje pochodzą z Microsoft Store. Aplikacja może zapytać Sklep, czy dostępna jest aktualizacja. Zasady te reguluje własne oświadczenie o ochronie prywatności firmy Microsoft.

## Zakupy

Zakupy odbywają się za pośrednictwem Microsoft Store. Nie widzimy Twoich danych płatniczych.

## Opinie

Przycisk „Opinia" ("Feedback") otwiera Twoją własną aplikację pocztową z wypełnioną wiadomością, oceną w gwiazdkach, wersją aplikacji i językiem aplikacji. Nic nie jest wysyłane, dopóki nie naciśniesz „Wyślij" w swojej aplikacji pocztowej. Nie jest dołączana żadna faktura ani plik. Twojego adresu e-mail używamy wyłącznie do udzielenia odpowiedzi i do ulepszania aplikacji.

Jeśli anonimowe dane o użytkowaniu są włączone, aplikacja zapisuje również informację, że przekazano opinię, wraz wyłącznie z oceną w gwiazdkach i tematem (na przykład „pomysł"), nigdy z Twoją wiadomością.

Oceny i recenzje są przekazywane za pośrednictwem Microsoft Store, zgodnie z warunkami firmy Microsoft.

## Dzieci

PageSafe nie jest przeznaczony dla dzieci. Świadomie nie zbieramy danych od dzieci.

## Zmiany

Jeśli niniejsza polityka ulegnie zmianie, nowa wersja zostanie opublikowana pod tym adresem z nową datą.

## Kontakt

Masz pytania? Napisz na adres longle.152.work@gmail.com.
