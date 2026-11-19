# Modele

[← Rekomendacje](../README.md)

_Data utworzenia: 2026-06-22_

_Data ostatniej modyfikacji: 2026-07-10_

Modele powinniśmy dobierać w zależności od zadania. Poniżej podaję moje rekomendacje. Nie polecam korzystać z modeli przeznaczonych do prostszych zadań w trudniejszych zadaniach, natomiast korzystanie z mądrzejszych modeli w prostszych zadaniach jest ok — trzeba jedynie pamiętać, że to często może wiązać się z wyższym kosztem. Krótko mówiąc — nie ma co przepłacać w prostych zadaniach za mocniejsze modele.

Często możemy wybrać też, jak dużo model ma myśleć (effort level). Startuj z medium i staraj się nie wybierać niczego więcej ponad High (zobacz wykres DeepSWE, gdzie widać, że xhigh często kosztuje znacznie więcej, a wynik jest tylko trochę lepszy). Do większości zadań to powinno wystarczyć, ale jak to nie działa, to zawsze możesz spróbować, czy "xhigh" czy "max" pomogło

## Programowanie - zmiany w wielu plikach

### Wskazane gdy dostępne

- GPT-5.6 (cała rodzina: Sol, Terra, Luna) - do najtrudniejszych zadań, według benchmarków ten sam poziom co Fable, przy niższym koszcie per 1M in/out token, niższym generowaniu tokenów(UWAGA: osobiście jeszcze nie testowałem więc to polecenie jest na podstawie benchmarków oraz tego co widziałem, że było generowane przez innych ludzi podczas pracy z tymi modelami),
- Claude Fable 5 - do najtrudniejszych zadań,
- GPT-5.5 (Według mnie najlepszy model, wygrywa w DeepSWE pod względem inteligencji, ilości tokenów, które potrzebuje, żeby rozwiązać zadanie, oraz kosztu per zadanie),
- Claude Opus 4.8 (Bardzo mocny model, porównywalny pod względem inteligencji z GPT-5.5, zazwyczaj potrzebuje więcej tokenów i kosztuje więcej per zadanie według benchmarków, dlatego jest umieszczony niżej),

### Zapasowe

- Grok 4.5 - jestem jedynie po kilku godzinach testowania, w prywatnych testach rozwiązywał zadania, z którymi inne modele(wykluczam najwyższe modele Claudea i GPT) z których korzystałem miały problemy, całkiem szybki, dobra jakość outputu, zamierzam potestować dłużej jeżeli nic nowego i wartego uwagi się nie pojawi,
- Composer 2.5 (Czarny koń: testuję go przez pewien okres w Grok Build zanim zacząłem testować Groka 4.5, radzi sobie nieźle przy tworzeniu aplikacji od podstaw i ewentualnych prośbach o nowe featury, jednocześnie jest bardzo tani — 0.5$/M Input, 2.5$/M Output; model jest fine-tunowany w celach programistycznych i wyłącznie do tego powinien być wykorzystywany),
- GPT-5.4, GPT-5.3-Codex,
- Claude Opus 4.7,

## Zmiany wewnątrz jednego pliku

W tej kategorii nadal korzystałbym z powyższych modeli, ewentualnie dołożyłbym kilka, ale korzystał z nich tylko, gdy miałbym problem z powyższymi (gdyż tamte są bardziej inteligentne, a jednocześnie stosunkowo tanie per zadanie)

- Claude Sonnet 4.6,
- Gemini 3.5-flash (ogólnie odradzam, gdyż produkuje bardzo dużo tokenów per zadanie, ale jeżeli nie mamy wyjścia, bo np. Gemini jest wyborem klienta, to potrafię zrozumieć taki wybór),
