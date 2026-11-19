# Harness, IDE, Agenci etc.

[← Rekomendacje](../README.md)

_Data utworzenia: 2026-06-22_

_Data ostatniej modyfikacji: 2026-07-10_

Większość obecnych "uprzęży" radzi sobie całkiem nieźle, nie widzę sensu rekomendacji pojedynczych narzędzi, bo zarówno Claude Code jak i Codex radzą sobie dobrze. To bardziej zależy od preferencji i w jaki sposób chcemy pracować. Obecnie widzę 3 rozwiązania:

- IDE lub plugin w IDE, np. Claude Code w VS Code, Codex w VS Code, Copilot, Kilo Code w VS Code, Cursor. Dawniej Copilot nie radził sobie tak dobrze z kontekstem, nie wiem jak jest teraz, ale zawsze można skorzystać z planu Copilota w innych pluginach w VS Code (wystarczy w ustawieniach pluginu podać jako providera GitHub Copilot — działa w Kilo Code, Roo Code),
- narzędzia TUI (terminal UI), Claude CLI, Codex CLi, Opencode, Pi, Grok Build,
- "Platformy orkiestracji agentów"? Nie wiem, czy można tak to nazwać, ale przykładem jest Antigravity 2.0 (lub Agent Manager mode z Antigravity 1.x). Aplikacje desktopowe jak Codex czy Claude — ograniczone funkcjonalności edytora tekstu (nie tak dobre jak w czystym IDE), praca polega bardziej na zarządzaniu agentami

Często dane narzędzie ma coś, czego nie mają inne, ale pod spodem to jakiś skill lub serwer MCP, który można zainstalować w każdym innym narzędziu... Tutaj wspomniałbym o zasadzie Pareta — 80% czasu korzystamy z 20% featurów, 20% czasu z 80% featurów (jest wiele featurów, które są "wow", ale nie korzystamy z nich wcale lub rzadko). Dlatego większość narzędzi radzi sobie wystarczająco dobrze z większością zadań programistycznych i polecam eksperymentować z nimi, żeby sprawdzić, które najbardziej nam pasuje.
Jeżeli ktoś rekomenduje narzędzie, a nie model, to w większości przypadków jest to błąd!

Jeżeli nadal nie jesteśmy zadowoleni z tego, jak działają te rozwiązania, zawsze możemy zbudować własne narzędzie. Wystarczy poszukać "Agents SDK" (przykład: https://developers.openai.com/api/docs/guides/agents)
