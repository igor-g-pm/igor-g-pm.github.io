# Harness, IDE, Agenci etc.

[← Rekomendacje](../README.md)

_Data utworzenia: 2026-06-22_

_Data ostatniej modyfikacji: 2026-12-09_

**TL;DR:** Osobiście polecam korzystanie z jakiegoś ADE, bo zwiększa efektywność pracy — można pracować nad kilkoma projektami jednocześnie, a przy tym nie trzeba otwierać wielu terminali osobno, bo są one zarządzane właśnie z poziomu ADE. Obecnie korzystam z [Orca](https://onorca.dev/).

---

Większość obecnych "uprzęży" radzi sobie całkiem nieźle, nie widzę sensu rekomendacji pojedynczych narzędzi, bo zarówno Claude Code jak i Codex radzą sobie dobrze. To bardziej zależy od preferencji i w jaki sposób chcemy pracować. Obecnie widzę 3 rozwiązania:

- IDE lub plugin w IDE, np. [Claude Code w VS Code](https://code.claude.com/docs/en/vs-code), [Codex w VS Code](https://developers.openai.com/codex/ide), [Copilot](https://github.com/features/copilot), [Kilo Code](https://kilo.ai/) w VS Code, [Cursor](https://cursor.com/). Dawniej Copilot nie radził sobie tak dobrze z kontekstem, nie wiem jak jest teraz, ale zawsze można skorzystać z planu Copilota w innych pluginach w VS Code (wystarczy w ustawieniach pluginu podać jako providera GitHub Copilot — działa w Kilo Code, [Roo Code](https://roocode.com/)),
- narzędzia TUI (terminal UI), [Claude CLI](https://code.claude.com/docs/en/overview), [Codex CLI](https://developers.openai.com/codex/cli), [Opencode](https://opencode.ai/), [Pi](https://github.com/badlogic/pi-mono), [Grok Build](https://x.ai/cli),
- ADE (Agentic Development Environment) — praca polega bardziej na zarządzaniu agentami (często kilkoma równolegle, każdy w osobnym git worktree) niż na samodzielnym edytowaniu kodu, funkcjonalności edytora tekstu są ograniczone (nie tak dobre jak w czystym IDE). Nazwę spopularyzował [Warp](https://www.warp.dev/) w 2025 roku, a obecnie jest używana dla całej kategorii (lista: [awesome-ade](https://github.com/kyrolabs/awesome-ade)). Przykłady:
  - [Orca](https://onorca.dev/) — osobiście z niego korzystam, bo w środku można używać dowolnych harnessów (można łączyć Claude Code z Codexem, Grok CLI itp.), ma możliwość podłączenia kilku komputerów przez SSH, a jednocześnie mam dostęp do Orca przez aplikację mobilną,
  - [Herdr](https://github.com/herdrdev/herdr) — multiplekser terminala (jak tmux) dla agentów, pokazuje stan każdego agenta (pracuje / czeka / zablokowany),
  - [Antigravity](https://antigravity.google/) 2.0 (lub Agent Manager mode z Antigravity 1.x),
  - [aplikacja desktopowa Codex](https://developers.openai.com/codex/app),

Często dane narzędzie ma coś, czego nie mają inne, ale pod spodem to jakiś skill lub serwer MCP, który można zainstalować w każdym innym narzędziu... Tutaj wspomniałbym o zasadzie Pareta — 80% czasu korzystamy z 20% featurów, 20% czasu z 80% featurów (jest wiele featurów, które są "wow", ale nie korzystamy z nich wcale lub rzadko). Dlatego większość narzędzi radzi sobie wystarczająco dobrze z większością zadań programistycznych i polecam eksperymentować z nimi, żeby sprawdzić, które najbardziej nam pasuje.
Jeżeli ktoś rekomenduje narzędzie, a nie model, to w większości przypadków jest to błąd!

Jeżeli nadal nie jesteśmy zadowoleni z tego, jak działają te rozwiązania, zawsze możemy zbudować własne narzędzie. Wystarczy poszukać "Agents SDK", przykłady:

- [OpenAI Agents SDK](https://developers.openai.com/api/docs/guides/agents) (Python, TypeScript),
- [Vercel AI SDK](https://ai-sdk.dev/) (TypeScript) — niezależny od dostawcy modeli,
- [Google ADK](https://google.github.io/adk-docs/) (Agent Development Kit),
- [LangGraph](https://www.langchain.com/langgraph) — popularny przy bardziej rozbudowanych, wieloetapowych agentach,
- [Mastra](https://mastra.ai/) (TypeScript), [Pydantic AI](https://ai.pydantic.dev/) (Python),

## Boty (agenci ogólnego przeznaczenia)

Osobną kategorią są "boty" — agenci, którzy nie służą tylko do programowania, ale wykonują zadania w naszym imieniu, często na własnej wirtualnej maszynie (przeglądarka, terminal, pliki), z której mogą korzystać tak jak my. Przykłady:

- [Grok Bot](https://x.ai/news/introducing-grok-bot) (xAI) — bot działa na trwałym komputerze w chmurze i może korzystać z aplikacji oraz stron tak jak my,
- [Hermes Agent](https://github.com/NousResearch/hermes-agent) (Nous Research, open-source) — od ostatniej aktualizacji Hermes Desktop jest dostępny także przez web UI, dzięki czemu mamy dostęp do botów oraz do wirtualnej maszyny, z której bot może korzystać (podobnie jak w Grok Bocie), bez instalowania aplikacji desktopowej,
- alternatywy open-source dla Grok Bota:
  - [OpenBot](https://openbot.run/) — polski projekt, darmowa aplikacja desktopowa uruchamiająca agentów jako zespół na naszym komputerze, z wykorzystaniem posiadanej subskrypcji (ChatGPT, Claude, Gemini, Grok) albo własnego modelu,
  - [OpenMausBot](https://github.com/milind-soni/OpenMausBot) — z wirtualną maszyną, z której mogą korzystać boty,
  - [Rakazo](https://github.com/elie222/rakazo) — z możliwością wyboru własnego modelu i sandboxa,

Osobiście nadal korzystam z [Orca](https://onorca.dev/), w którym również można tworzyć boty. Wróciłem też dzisiaj do testowania Hermesa — czekałem właśnie na to, żeby boty były dostępne bez instalowania Hermes Desktopa — ale nie mam jeszcze wyrobionej opinii.
