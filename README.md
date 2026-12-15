# Sailing Era (风帆纪元) – polskie spolszczenie

Nieoficjalne, darmowe spolszczenie gry **Sailing Era** (GY Games / bilibili).
Przetłumaczone: cały interfejs, zadania, przedmioty i opisy, wszystkie dialogi (wątki wszystkich pięciorga bohaterów),
zdarzenia wypraw lądowych i kronika (encyklopedia) – ponad 34 tysiące tekstów, ok. 2,4 mln znaków.
Do czcionek gry (także napisów na mapie i tekstów zakończeń) dodano polskie litery.

> **Po co to powstało?** Spolszczenie powstało z myślą o **dostępności gier dla polskich graczy**:
> gra nie ma oficjalnego polskiego tłumaczenia, a jej fabuła, dialogi i opisy to ogrom tekstu,
> który bez znajomości języka trudno śledzić. Projekt jest niekomercyjny.

## Czego nie da się przetłumaczyć
**Większość gry jest po polsku.** Nieprzetłumaczona pozostaje tylko garstka rzadkich komunikatów,
które twórcy zapisali na stałe po chińsku i których nie da się podmienić.
Zdarzą się więc pojedyncze chińskie lub japońskie komunikaty. Po angielsku zostają też napisy wtopione w grafiki
(np. niektóre logotypy) oraz umowa licencyjna.

## Instalacja
1. Wejdź w **[Releases](../../releases/latest)**, pobierz `SailingEra-spolszczenie-vX.Y.zip` i rozpakuj go.
2. **Windows (10 / 11):** zamknij grę i kliknij dwukrotnie `zainstaluj.bat`. Jeśli Windows ostrzeże przed plikiem z internetu,
   wybierz „Więcej informacji” → „Uruchom mimo to”.
   **Linux / Steam Deck (gra działa przez Proton):** w terminalu `./zainstaluj.sh` (bez `xdelta3` użyje wbudowanego Pythona).
3. W grze w ustawieniach wybierz język **Polski** (stoi w miejscu japońskiego).

Instalator sam znajdzie grę (biblioteki Steam, także Flatpak i inne dyski), sprawdzi sumy kontrolne plików
(czy to obsługiwana wersja gry – jeśli nie, przerwie i niczego nie zmieni), zrobi kopie zapasowe oryginałów (`*.oryginal`, ok. 145 MB)
i nałoży łatki. Odinstalowanie: `odinstaluj.bat` / `./odinstaluj.sh` albo w Steam
„Właściwości → Zainstalowane pliki → Sprawdź spójność plików gry”.

## Ważne
- Paczka zawiera **łatki** (różnice względem oryginalnych plików), nie pliki gry. Potrzebujesz własnej, legalnej kopii gry (Steam, app 2161440, build 12609440).
- Jedna z łatek zmienia `GameAssembly.dll`: poprawia łamanie wierszy, żeby nie dzieliło wyrazów na polskich literach
  i nie zostawiało samotnej interpunkcji na początku linii.
- Po aktualizacji gry przez Steam spolszczenie może zostać nadpisane. Uruchom wtedy instalator ponownie; jeśli zmieniła się wersja gry, instalator to wykryje i będzie potrzebna nowa wersja spolszczenia.

## O projekcie
Tłumaczenie i narzędzia: **bezafalafell** oraz **LLenka AI** (pomoc w czytaniu ekranu i wyłapywaniu błędów i literówek), z pomocą AI Claude (Anthropic) przy tłumaczeniu, czcionkach i instalatorze.
Zgłoszenia błędów i uwagi do tłumaczenia: zakładka [Issues](../../issues).

Gra należy do jej twórców. To nieoficjalny projekt fanowski, niezwiązany z GY Games ani bilibili. Jeśli właściciel praw sobie tego nie życzy,
wystarczy kontakt przez [Issues](../../issues), a projekt zostanie usunięty.

## Licencja
Tłumaczenie, instalatory i skrypty: [CC BY-NC-SA 4.0](LICENSE) (uznanie autorstwa, bez użycia komercyjnego, na tych samych zasadach).
Licencja nie obejmuje samej gry ani jej zasobów.
