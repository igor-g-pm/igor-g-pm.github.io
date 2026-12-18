# Modele

[← Rekomendacje](../README.md)

_Data utworzenia: 2026-06-22_

_Data ostatniej modyfikacji: 2026-12-18_

Prywatnie przez ostatnie 2.5 tygodni testowałem Gemini 4 Neon i jest to mój nowy wybór do codziennych zadań w prywatnych projektach. W projektach dla PeopleMore czy KSTA ze względu na subskrypcję Anthropica prawie wszystko robię Opusem 5.5, nawet zmiany wewnątrz pojedynczych plików — ewentualnie dostrajam effort, jeżeli zadanie jest łatwiejsze.

Od niedawna dostępna jest też Astra 6.3 — testowałem ją prywatnie przez ostatni tydzień i na tej podstawie mogę powiedzieć, że to obecnie najlepszy model, szczególnie przy 3D, grach itp. Przy backendzie nadal możemy korzystać z innych modeli, a do codziennej pracy Gemini 4 Neon i Opus 5.5 nadal są w zupełności ok.

Poniżej zostawiam komentarz, który został pierwotnie dodany do tej strony(zawiera uwagi odnośnie effortu więc częściowo może nadal być aktualny) ale tak jak zauważam powyżej, obecnie Opus 5.5 High/Medium jest wystarczający w większości przypadków.

> Modele powinniśmy dobierać w zależności od zadania. Poniżej podaję moje rekomendacje. Nie polecam korzystać z modeli przeznaczonych do prostszych zadań w trudniejszych zadaniach, natomiast korzystanie z mądrzejszych modeli w prostszych zadaniach jest ok — trzeba jedynie pamiętać, że to często może wiązać się z wyższym kosztem. Krótko mówiąc — nie ma co przepłacać w prostych zadaniach za mocniejsze modele.

> Często możemy wybrać też, jak dużo model ma myśleć (effort level). Startuj z medium i staraj się nie wybierać niczego więcej ponad High (zobacz wykres DeepSWE, gdzie widać, że xhigh często kosztuje znacznie więcej, a wynik jest tylko trochę lepszy). Do większości zadań to powinno wystarczyć, ale jak to nie działa, to zawsze możesz spróbować, czy "xhigh" czy "max" pomogło

## Programowanie - zmiany w wielu plikach

### Wskazane gdy dostępne

- Astra 6.3 - obecnie najlepszy model, super przy 3D, grach itp. (do codziennej pracy Gemini 4 Neon i Claude Opus 5.5 nadal są ok),
- Gemini 4 Neon - prywatnie mój wybór na co dzień, jeżeli masz do niego dostęp,
- Claude Opus 5.5 (medium lub high effort zazwyczaj wystarczy do codziennych prac) - do wszystkiego(backend, frontend, 3D, testy),
- Claude Fable 5.2 - do najtrudniejszych zadań,

### Zapasowe

- GLM 5.3 Flash, DeepSeek V4.1 Flash 1017 - alternatywy open-source,
- Sol 6.1 (OpenAI) - "poprawny" model, nie najlepszy, ale do wielu zadań będzie wystarczający. Często  wykorzystyje się modele OpenAI do review zmian, które zrobiły modele Anthropica,

### Zmiany wewnątrz jednego pliku

- Claude Opus 5.5 (można zmniejszyć effort na medium lub low),
- Claude Sonnet 5.5,



## Aktualizacje

- 2026-12-18 - Astra 6.3, Wskazane gdy dostępne, *dodano*
- 2026-12-09 - Gemini 4 Neon, Wskazane gdy dostępne, *dodano*
- 2026-11-19 - GPT-5.6 (Sol, Terra, Luna), Wskazane gdy dostępne, *usunięto*
- 2026-11-19 - Claude Fable 5, Wskazane gdy dostępne, *usunięto, zastąpiony przez Claude Fable 5.2*
- 2026-11-19 - GPT-5.5, Wskazane gdy dostępne, *usunięto*
- 2026-11-19 - Claude Opus 4.8, Wskazane gdy dostępne, *usunięto, zastąpiony przez Claude Opus 5.5*
- 2026-11-19 - Grok 4.5, Zapasowe, *usunięto*
- 2026-11-19 - Composer 2.5, Zapasowe, *usunięto*
- 2026-11-19 - GPT-5.4, Zapasowe, *usunięto*
- 2026-11-19 - GPT-5.3-Codex, Zapasowe, *usunięto*
- 2026-11-19 - Claude Opus 4.7, Zapasowe, *usunięto*
- 2026-11-19 - Claude Sonnet 4.6, Zmiany wewnątrz jednego pliku, *usunięto, zastąpiony przez Claude Sonnet 5.5*
- 2026-11-19 - Gemini 3.5-flash, Zmiany wewnątrz jednego pliku, *usunięto*
