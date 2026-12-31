# RSSrd Parser Studio

[English](../README.md) · [العربية](README.ar.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [فارسی](README.fa.md) · [Français](README.fr.md) · [עברית](README.he.md) · [हिन्दी](README.hi.md) · [Bahasa Indonesia](README.id.md) · [Italiano](README.it.md) · [日本語](README.ja.md)  
[한국어](README.ko.md) · [Nederlands](README.nl.md) · **Polski** · [Português](README.pt.md) · [Русский](README.ru.md) · [ไทย](README.th.md) · [Türkçe](README.tr.md) · [Українська](README.uk.md) · [Tiếng Việt](README.vi.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md)

![Ikona RSSrd Parser Studio](../icons/icon-128.png)

**Wizualny edytor szablonów wyodrębniania artykułów dla [RSSrd](https://github.com/ipbatman/RSSrd).**

Parser Studio pomaga skonfigurować przetwarzanie stron internetowych poszczególnych serwisów bez ręcznego analizowania HTML. Użytkownik wybiera kontener artykułu, zaznacza zbędne bloki, sprawdza wynik i eksportuje reguły do JSON. RSSrd korzysta z tego szablonu podczas wczytywania pełnego tekstu artykułów z odpowiedniej witryny.

Rozszerzenie działa w Google Chrome i Microsoft Edge w oparciu o Manifest V3. Nie wymaga osobnego serwera.

## Funkcje

- Wizualne zaznaczanie treści artykułu i elementów do wykluczenia.
- Przechodzenie między nadrzędnymi a podrzędnymi elementami HTML.
- Automatyczne tworzenie selektorów CSS z uwzględnieniem kontekstu elementów nadrzędnych.
- Ręczna edycja selektorów.
- Diagnostyka liczby dopasowań i podgląd zawartości znalezionych kontenerów.
- Doprecyzowanie zbyt szerokich selektorów.
- Wykrywanie konfliktów między wybranymi kontenerami a wykluczonymi przodkami.
- Podgląd tekstu na podstawie bieżącego DOM i osobno źródłowego HTML.
- Lokalne zapisywanie wersji roboczych dla każdej domeny.
- Import i eksport szablonów w formacie JSON v1.

## Instalacja

**Aktualna wersja: 0.2.0.**

1. Rozpakuj archiwum `RSSrd-Parser-Studio-v0.2.0.zip` do osobnego folderu. Archiwum zawiera tylko rozszerzenie przeglądarki, bez aplikacji RSSrd na Androida.
2. Otwórz stronę zarządzania rozszerzeniami:
   - Chrome: `chrome://extensions`;
   - Edge: `edge://extensions`.
3. Włącz **Tryb dewelopera**.
4. Kliknij **Załaduj rozpakowane**.
5. Wybierz folder `parser-studio`, w którym znajduje się plik `manifest.json`.
6. W razie potrzeby przypnij ikonę RSSrd Parser Studio do paska przeglądarki.

Aby zaktualizować, zastąp pliki zainstalowanego rozszerzenia nową wersją, kliknij przycisk ponownego wczytania rozszerzenia i odśwież otwartą stronę internetową.

Wydanie w oficjalnym sklepie z rozszerzeniami nie jest jeszcze dostępne.

## Tworzenie szablonu

### 1. Otwórz artykuł

Przejdź na stronę publikacji wybranego serwisu i kliknij ikonę Parser Studio. Edytor pojawi się nad otwartą stroną. Ponowne kliknięcie ikony lub przycisku zamknięcia wyłącza edytor.

### 2. Skonfiguruj zakres stosowania

Podaj nazwę szablonu, domeny i wzorzec ścieżki URL.

| Pole | Przykład | Przeznaczenie |
| --- | --- | --- |
| Nazwa | Smart-Lab | Nazwa szablonu |
| Domeny | `smart-lab.ru` | Dokładne nazwy hostów |
| Wzorzec adresu | `/blog/news/*` | Sekcja witryny, której dotyczy reguła |

Wzorzec `/*` obejmuje wszystkie ścieżki witryny. Jeśli serwis stosuje różne układy dla wiadomości i recenzji, utwórz oddzielne pliki szablonów dla tych sekcji.

### 3. Wybierz treść artykułu

1. Kliknij **+ Treść artykułu**.
2. Najedź kursorem na główny tekst i kliknij wybrany element.
3. W razie potrzeby użyj przycisków **↑ Rodzic** i **↓ Dziecko**, aby doprecyzować granice bloku.
4. Kliknij **Dodaj**.

Rozszerzenie utworzy selektor CSS i wpisze go w pole „Treść artykułu”. Można wybrać kilka kontenerów; zagnieżdżone dopasowania nie powinny powielać tekstu.

### 4. Wyklucz zbędne bloki

Kliknij **− Wykluczenie**, wybierz blok reklamowy, rekomendacje, formularz logowania lub inny zbędny element i kliknij **Dodaj**.

Powtórz czynność dla pozostałych bloków. Możesz również ręcznie wprowadzić selektory CSS, po jednym w każdym wierszu.

| Selektor | Co wybiera |
| --- | --- |
| `.advertisement` | Elementy z klasą advertisement |
| `#login-form` | Element z identyfikatorem login-form |
| `form[action="/login/"]` | Formularze z określonym atrybutem action |
| `div.topic > div.content` | Kontener content bezpośrednio wewnątrz topic |

Wykluczenia obowiązują w granicach wybranej treści. Jeśli wykluczony element jest przodkiem wybranego kontenera, edytor zasugeruje doprecyzowanie wyboru w celu zapewnienia zgodności z RSSrd.

### 5. Sprawdź selektory

W sekcji **Sprawdzanie selektorów** edytor pokazuje:

- liczbę dopasowań każdego selektora;
- znalezione kontenery i fragmenty ich tekstu;
- uwzględnione i wykluczone kontenery;
- wykluczenia przecinające się z treścią artykułu;
- konflikty zgodności.

Jeśli selektor znajduje kilka bloków, użyj przycisku **Zachowaj tylko ten blok** obok wybranego kontenera. Edytor spróbuje dobrać dokładniejszy selektor.

W przypadku konfliktu z wykluczeniem przodka doprecyzuj selektor treści artykułu lub kliknij **Wyklucz kontener bezpośrednio**. Eksport przy nierozwiązanym konflikcie jest blokowany.

### 6. Sprawdź wynik

Kliknij **Podgląd**, aby zobaczyć tekst wyodrębniany z bieżącego DOM strony.

Następnie kliknij **Źródłowy HTML**. Rozszerzenie spróbuje ponownie załadować stronę bez przesyłania danych uwierzytelniających i sprawdzić selektory w uzyskanym HTML bez wykonywania JavaScript.

Jest to szczególnie istotne w przypadku witryn o dynamicznym układzie: niektóre elementy istnieją w przeglądarce, lecz nie występują w HTML otrzymywanym przez RSSrd.

Sprawdź szablon na kilku publikacjach serwisu. Wersja robocza jest zapisywana lokalnie dla bieżącej domeny.

### 7. Wyeksportuj JSON

Kliknij **Eksportuj JSON**. Przeglądarka pobierze plik taki jak `smart-lab.ru.rssrd.json`.

Edytor blokuje eksport, jeśli wykryje konflikt wykluczenia przodka, pusty wynik bieżącej strony lub brak tekstu w już sprawdzonym źródłowym HTML. W przypadku kilku kontenerów wynikowych rozszerzenie poprosi o potwierdzenie eksportu.

Aby zmienić wcześniej utworzony szablon, kliknij **Importuj JSON** i wybierz plik z jedną regułą w formacie v1.

## Stosowanie szablonu w RSSrd

W wersji RSSrd obsługującej szablony użytkownika:

1. Przenieś plik JSON na urządzenie z Androidem.
2. Otwórz **Ustawienia → Szablony parsowania**.
3. Wybierz **Importuj JSON**.
4. Wskaż plik i ponownie pobierz pełny tekst artykułu, jeśli taka funkcja jest dostępna w Twojej wersji aplikacji.

RSSrd dopasowuje domenę i ścieżkę artykułu do reguł szablonów, wyodrębnia wybrane kontenery i usuwa wykluczone elementy. W razie braku odpowiedniej reguły lub użytecznego wyniku aplikacja może użyć wbudowanego automatycznego parsera.

> Parser Studio nie zastępuje RSSrd i nie modyfikuje samych kanałów RSS. Do korzystania z JSON potrzebna jest wersja RSSrd obsługująca format szablonów v1. Dostępność funkcji ponownego parsowania, tworzenia kopii zapasowych i zarządzania szablonami zależy od wersji aplikacji na Androida.

## Format JSON v1

Przykładowy szablon dla Smart-Lab:

```json
{
  "version": 1,
  "name": "smart-lab.ru",
  "hosts": ["smart-lab.ru"],
  "rules": [
    {
      "path": "/*",
      "body": ["div.topic > div.content"],
      "exclude": [
        "div.lock-card",
        "div.login-popup",
        "#login-form"
      ]
    }
  ]
}
```

| Pole | Typ | Przeznaczenie |
| --- | --- | --- |
| `version` | Liczba | Wersja formatu, obecnie 1 |
| `name` | Ciąg znaków | Nazwa szablonu |
| `hosts` | Tablica ciągów znaków | Dozwolone nazwy hostów |
| `rules` | Tablica obiektów | Reguły dla sekcji witryny |
| `rules[].path` | Ciąg znaków | Wzorzec ścieżki URL |
| `rules[].body` | Tablica ciągów znaków | Selektory CSS treści |
| `rules[].exclude` | Tablica ciągów znaków | Selektory CSS wykluczeń, może być pusta |

Domeny muszą być dokładnie zgodne. Znak `*` we wzorcu ścieżki odpowiada dowolnemu ciągowi znaków. Parametry zapytania i fragment URL nie wchodzą w skład wzorca.

W bieżącym edytorze można importować i eksportować jedną regułę naraz. JSON v1 dopuszcza kilka reguł, jednak edytor nie nadpisuje pliku z wieloma regułami: odrzuca taki import bez utraty danych.

Przykłady:

- [Przykład uniwersalny](example.rssrd.json)
- [Szablon Smart-Lab](smart-lab.example.rssrd.json)

## Rozwiązywanie typowych problemów

### W artykule pojawia się formularz logowania

W Smart-Lab ogólny selektor `div.content` pasuje zarówno do treści artykułu, jak i do bloku logowania.

Użyj dokładniejszego selektora:

```css
div.topic > div.content
```

W sekcji diagnostyki można zobaczyć oba dopasowania i zachować wybrany kontener. Dodatkowe wykluczenie `#login-form` jest przydatne tylko wtedy, gdy odpowiedni blok rzeczywiście przecina się z wybraną treścią artykułu.

### Tekst jest w przeglądarce, ale RSSrd go nie otrzymuje

Sprawdź źródłowy HTML. Jeśli publikacja ładuje się poprzez JavaScript lub wymaga uwierzytelnienia, struktura HTML dostępnego dla RSSrd może różnić się od DOM przeglądarki. Szablon nie wykonuje JavaScript i nie zapewnia dostępu do treści z ograniczonym dostępem.

## Weryfikacja w VirusTotal

Na dzień 31 grudnia 2026 r. żaden z 65 silników skanujących nie oznaczył pliku jako złośliwego (0/65).

- [VirusTotal – 0/65](https://www.virustotal.com/gui/file/066629a9921b7fe8aa4a0765e6bfcee80e0b8d4db6eca94a51f50489ca7a915a?nocache=1)
- ZIP: `RSSrd-Parser-v0.3.0.zip` · 60 407 bajtów
- SHA-256: `066629a9921b7fe8aa4a0765e6bfcee80e0b8d4db6eca94a51f50489ca7a915a`