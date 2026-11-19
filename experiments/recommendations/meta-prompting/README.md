# Meta prompting

[← Rekomendacje](../README.md)

_Data utworzenia: 2026-06-22_

_Data ostatniej modyfikacji: 2026-11-19_

**TL;DR:** Najnowsze modele są często uczone w oparciu o aktualne trendy, a jednoczesnie modele są coraz inteligetniejsze. W wielu przypadkach korzystanie z tych frameworków z nowszymi modelami oznacza dłuższy czas oczekiwania i większy koszt, a jednocześnie taki sam, a czasami nawet gorszy efekt. Najlepiej przetestować na swoim use-case'ie czy to nam pomaga czy raczej przeszkadza.

### Wstęp historyczny.

Gdy modele wchodziły na rynek, nie były tak inteligentne jak obecnie. W tamtym okresie powstał hack, żeby dodawać do prompta frazę "think deeply" lub "think step by step", co symulowało złożone myślenie i poprawiało jakość odpowiedzi. Po tej sytuacji modele domyślnie dodawały ukryte "thought tokens", które wymuszały myślenie na modelach — nazywamy to "Chain of Thought".
To przykład iteracji, gdzie prompt engineering usprawniał jakość generowanych odpowiedzi na tyle, że zdecydowano się na domyślne wykorzystywanie tego podejścia w późniejszych modelach. Podobnie jest z "uprzężami" jak Codex czy Claude Code — gdy pojawia się coś, co poprawia jakość generowanego kodu, często taka funkcjonalność jest przenoszona do innych pluginów.

Wydaje mi się, że podobnie sprawa ma się z meta promptingiem. Na początku mieliśmy wiele frameworków, które usystematyzowały naszą pracę, wprowadzały pewne ramy, pewne procesy — jak tworzony był plan oraz to, jak AI go wykonuje (krok po kroku). Natomiast mam też wrażenie, że podobna obsługa została dodana do narzędzi i modeli, z których korzystamy, i teraz często otrzymujemy podobne wyniki, jednocześnie bez potrzeby generowania planu z wykorzystaniem frameworków do meta promptingu.
Jeżeli nadal chcemy mieć ładnie rozpisany plan lub chcemy pracować jak w dużym korpo, gdzie wszystko ma swój proces, przez który trzeba przejść, to nadal możemy skorzystać z tych frameworków — jednak pytanie, czy narzut czasu oraz koszt przekłada się na jakość?

Obecnie narzędzia i modele są na tyle zaawansowane, że nie polecam korzystania z frameworków do meta promptingu, jednakże pewnie są zadania, w których może być pomocny, dlatego nie skreślam ich całkowicie. No i oczywiście zawsze można potestować raz na jakiś czas, żeby sprawdzić, czy są jakieś zmiany :)

Informacyjnie lista popularnych narzędzi z tej kategorii:
- [get-shit-done](https://github.com/gsd-build/get-shit-done)
- [Superpowers](https://github.com/obra/Superpowers)
- [spec-kit](https://github.com/github/spec-kit)
- [openspec](https://github.com/Fission-AI/openspec)
- [bmad-method](https://github.com/bmad-code-org/bmad-method)
