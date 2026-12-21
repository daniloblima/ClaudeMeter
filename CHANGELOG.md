# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Notas do fork (daniloblima)

Este cabeçalho fica sem colchetes de propósito: o `release.yml` tira a versão do primeiro `## [x.y.z]` do arquivo, e uma entrada com colchetes aqui mudaria a versão publicada.

### 17/12/2026 - App parou de atualizar; fork sincronizado com o original v1.4.0

Problema: o ClaudeMeter instalado (v1.3.0 do fork, de fevereiro) parou de atualizar o uso.

Causa provável: quando uma janela de uso não tem consumo, o claude.ai devolve `resets_at: null`. O mapeador em `UsageAPIResponse.swift` tratava isso como campo obrigatório ausente e bloqueava a atualização inteira. O original corrigiu em 18/05/2026 (commit c385a9a, v1.3.1). Não confirmado pela mensagem de erro do app, que não grava nada no log do macOS; chave de sessão do claude.ai vencida é a segunda hipótese. A chave do Claude Code não tem relação: o app usa o cookie `sessionKey` do claude.ai.

Solução: merge de `upstream/main` (15 commits, até a v1.4.0) sem conflito. O horário de reinício em São Paulo (`resetTimeFormatted` em `UsageLimit.swift`, usado em `UsageCardView.swift`) foi preservado. Push feito e testes do GitHub Actions passaram.

Pendente: gerar o app. Não há Xcode nesta máquina, e o workflow `Release ClaudeMeter` (run 50150044766) falhou duas vezes, às 17h27 e 17h42, porque o GitHub não alocou runner macOS por falta de capacidade. Próximo passo: rodar `gh run rerun 50150044766 -R daniloblima/ClaudeMeter`, baixar o zip da release v1.4.0 do fork e substituir `/Applications/ClaudeMeter.app`. Alternativa, se continuar falhando: instalar a v1.4.0 do original (sem o horário de São Paulo) até a do fork sair.

18/12/2026: terceira tentativa, às 08h51, falhou do mesmo jeito. O workflow `Test` do commit de 17/12 às 18h16 também falhou por falta de runner. Em 17/12 às 17h27 um `Test` conseguiu runner `macos-latest` e passou em 2 minutos, então a falta de capacidade é intermitente e não bloqueio da conta.

18/12/2026, 10h56: Danilo rodou "Re-run all jobs" pela página do GitHub e a release v1.4.0 do fork saiu às 10h29. Zip baixado em `_trabalho/release-1.4.0/`, versão 1.4.0 conferida no `Info.plist` e `America/Sao_Paulo` presente no binário. O app antigo foi para `_trabalho/backups/ClaudeMeter-1.3.0.app`, e o novo foi instalado em `/Applications` e aberto.

### 18/12/2026 - v1.4.0 instalada continuou falhando: "Server returned invalid response"

Problema: com a v1.4.0 instalada e a chave de sessão recolocada, o app mostrava "Server returned invalid response".

Causa (confirmada pela issue #40 do original, aberta em 18/12/2026): desde cerca de 16/12/2026 o claude.ai devolve `resets_at` sem fração de segundo (`2026-12-17T06:20:00+00:00`). O `ISO8601DateFormatter` com `.withFractionalSeconds` devolve `nil` para esse formato, o mapeador lança `MappingError.missingCriticalField`, e o `UsageService` converte em `NetworkError.invalidResponse`. Nada vai para o log, porque o HTTP é 200 e o JSON decodifica. A hipótese de 17/12 (`resets_at: null`) era um problema real, mas não o deste caso. Instalar a versão oficial não resolveria, porque o código é o mesmo nesse trecho.

Solução: aplicado o PR #41 do original (lukecoopz, ainda não aceito pelo autor em 18/12): tenta o formato com fração e depois o sem fração. O mesmo PR tira o `kSecAttrAccessGroup` literal `$(AppIdentifierPrefix)com.claudemeter`, que nunca se expandia e atrapalhava gravar a chave em build sem assinatura. Versão 1.4.1.

Lição: antes de culpar fork ou chave, olhar as issues abertas do original. O erro genérico do app esconde a causa, e quem usa o original costuma reportar no mesmo dia.

Pendente em 18/12/2026, 11h33: gerar o app da 1.4.1. O run 50311009823 falhou duas vezes, às 11h03 e às 11h18, por falta de runner macOS. Próximo passo: "Re-run all jobs" na página do run (ou `gh run rerun 50311009823 -R daniloblima/ClaudeMeter`), baixar `ClaudeMeter-1.4.1.zip`, guardar o app 1.4.0 em `_trabalho/backups/` e instalar em `/Applications`.

18/12/2026, 15h38: resolvido o gargalo do GitHub. Danilo tentou o re-run várias vezes à tarde, sem sucesso. O `release.yml` passou de `runs-on: macos-latest` (fila arm64, sem capacidade) para `macos-15-intel`. Pegou runner na hora e gerou a v1.4.1 em 4 minutos. Instalada em `/Applications`, com a 1.4.0 guardada em `_trabalho/backups/ClaudeMeter-1.4.0.app`.

Descoberta: apesar do `-arch x86_64 -arch arm64` no workflow, o binário gerado no runner Intel saiu só `x86_64` (`lipo -archs`). Roda no M3 Pro pelo Rosetta, que está instalado. Se o original aceitar a correção, ou se a fila arm64 voltar, vale voltar o `runs-on` para `macos-latest` e gerar de novo, para ter o binário nativo. O binário só Intel é solução provisória, porque depende do Rosetta.

18/12/2026, 15h54: Danilo confirmou que a 1.4.1 está funcionando, com os números de uso aparecendo.

### Como gerar a versão nativa para Mac com chip da Apple, quando precisar

Para retomar no futuro. Hoje a 1.4.1 instalada é só Intel e roda pelo Rosetta.

1. Voltar a linha 8 do `.github/workflows/release.yml` de `runs-on: macos-15-intel` para `runs-on: macos-latest`.
2. Acrescentar no `CHANGELOG.md` uma entrada `## [1.4.2] - AAAA-MM-DD` acima da `[1.4.1]`, porque o workflow tira a versão do primeiro `## [x.y.z]` e não regrava uma release com tag que já existe.
3. Commit, push e rodar o workflow `Release ClaudeMeter` (`gh workflow run release.yml -R daniloblima/ClaudeMeter --ref main`, ou o botão "Run workflow" na aba Actions do GitHub).
4. Se faltar runner arm64 de novo ("The job was not acquired by Runner of type hosted"), tentar outro dia ou voltar para a fila Intel.
5. Baixar o zip da release, conferir com `lipo -archs ClaudeMeter.app/Contents/MacOS/ClaudeMeter` que aparece `arm64`, guardar o app atual em `_trabalho/backups/` e instalar em `/Applications`. O Mac vai pedir a senha das Chaves uma vez: "Permitir Sempre".

Outra saída: se o autor original aceitar o PR #41 (issue #40), trazer o `upstream/main` com merge, como em 17/12, e gerar a partir daí.

### 21/12/2026 - Versão nativa gerada (1.4.2) sem depender da fila arm64

O roteiro acima foi seguido às 14h55: `runs-on` de volta para `macos-latest` e entrada `[1.4.2]`. O run 50863386346 ficou 15 minutos sem runner arm64 e falhou, como em 17 e 18/12.

Solução: gerar o app para chip da Apple no próprio runner Intel. Na 1.4.1 o binário saiu só `x86_64` porque o xcodebuild considerou só um dos `-arch` repetidos. O `release.yml` passou a usar `ARCHS="arm64 x86_64" ONLY_ACTIVE_ARCH=NO` e voltou para `macos-15-intel`. Run 50866365373, 3 minutos. `lipo -archs` mostra `x86_64 arm64`. Instalada às 15h15 em `/Applications`; `lsappinfo` confirma `Arch=ARM64`, nativo. A 1.4.1 está em `_trabalho/backups/ClaudeMeter-1.4.1.app`.

Isso substitui o roteiro acima: a configuração atual do `release.yml` já gera o app universal pela fila Intel, que até aqui sempre teve vaga. Para a próxima versão, basta a entrada nova no `CHANGELOG.md` e rodar o workflow.

Atenção: `liboah.dylib` aparece no `vmmap` de processos nativos também (o Finder tem), então não serve para dizer se um app roda pelo Rosetta. Quem diz é `lsappinfo info -app <nome>` (campo `Arch`).

## [1.4.2] - 2026-12-21

### Changed

- Universal build (Apple Silicon and Intel) via `ARCHS="arm64 x86_64" ONLY_ACTIVE_ARCH=NO`; 1.4.1 was Intel-only

## [1.4.1] - 2026-12-18

### Fixed

- Parse `resets_at` timestamps without fractional seconds (upstream PR #41)
- Keychain queries no longer pass an unexpanded access group literal

## [1.4.0] - 2026-05-19

### Added

- Import Claude sessions from browsers signed in to claude.ai
- Accept pasted Cookie headers containing `sessionKey` during setup

## [1.3.2] - 2026-05-18

### Added

- Add monochrome menu bar icon mode

## [1.3.1] - 2026-05-18

### Fixed

- Handle null usage reset timestamps after Claude usage windows reset
- Use native small refresh spinner sizing in the popover
- Show precise reset durations for longer usage windows

## [1.3.0] - 2026-02-02

### Added

- Demo mode launcher and updated screenshots

## [1.2.1] - 2026-01-20

### Changed

- Release workflow now extracts version and release notes automatically from CHANGELOG.md

## [1.2.0] - 2026-01-16

### Added

- Pacing risk indicator to usage cards

### Changed

- Rename README directory to docs

### Fixed

- Skip snapshot tests due to rendering differences
- Disable code signing for test workflow

### CI

- Add test workflow to run Xcode tests on push

## [1.1.2] - 2026-01-14

### Changed

- Replace MenuBarExtra with NSStatusItem/NSPopover for improved menu bar behavior
- Modernize app lifecycle and testing architecture

### Added

- Notification tap-to-open functionality

## [1.1.1] - 2026-01-04

### Fixed

- Only show loading spinner when no data exists in menu bar

## [1.1.0] - 2026-01-02

### Added

- Configurable menu bar icon styles
- Homebrew tap distribution
- GitHub Pages landing page

## [1.0.7] - 2025-12-24

### Added

- Export usage data to ~/.claudemeter/usage.json for external tools
- os.log logging for API error debugging

### Fixed

- Force refresh usage data on app boot

## [1.0.6] - 2025-11-26

### Added

- Code signing and notarization to release workflow

## [1.0.5] - 2025-11-25

### Changed

- Replace Opus tracking with Sonnet

### Added

- Tooltip showing exact reset time

### Fixed

- NSUserNotificationsUsageDescription configuration

## [1.0.4] - 2025-11-19

### Fixed

- Change NotificationService from actor to @MainActor class for improved reliability

## [1.0.3] - 2025-11-19

### Fixed

- Improve settings persistence
- Improve notification permission handling

## [1.0.2] - 2025-11-19

### Fixed

- Replace ProgressView with static SF Symbol
- Adjust staleness threshold
- Force UserDefaults sync

## [1.0.1] - 2025-11-18

### Changed

- Clarify Claude.ai plan usage vs developer API in documentation

## [1.0.0] - 2025-11-18

### Added

- Initial ClaudeMeter macOS menu bar app
- Real-time usage monitoring for 5-hour session, 7-day weekly, and Sonnet-specific usage limits
- Menu bar integration with clean, color-coded usage indicator
- Smart notifications with configurable alerts at warning and critical thresholds (defaults: 75% and 90%)
- Auto-refresh with automatic usage updates every 1-10 minutes (customizable)

[1.4.0]: https://github.com/eddmann/ClaudeMeter/compare/v1.3.2...v1.4.0
[1.3.2]: https://github.com/eddmann/ClaudeMeter/compare/v1.3.1...v1.3.2
[1.3.1]: https://github.com/eddmann/ClaudeMeter/compare/v1.3.0...v1.3.1
[1.3.0]: https://github.com/eddmann/ClaudeMeter/compare/v1.2.1...v1.3.0
[1.2.1]: https://github.com/eddmann/ClaudeMeter/compare/v1.2.0...v1.2.1
[1.2.0]: https://github.com/eddmann/ClaudeMeter/compare/v1.1.2...v1.2.0
[1.1.2]: https://github.com/eddmann/ClaudeMeter/compare/v1.1.1...v1.1.2
[1.1.1]: https://github.com/eddmann/ClaudeMeter/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/eddmann/ClaudeMeter/compare/v1.0.7...v1.1.0
[1.0.7]: https://github.com/eddmann/ClaudeMeter/compare/v1.0.6...v1.0.7
[1.0.6]: https://github.com/eddmann/ClaudeMeter/compare/v1.0.5...v1.0.6
[1.0.5]: https://github.com/eddmann/ClaudeMeter/compare/v1.0.4...v1.0.5
[1.0.4]: https://github.com/eddmann/ClaudeMeter/compare/v1.0.3...v1.0.4
[1.0.3]: https://github.com/eddmann/ClaudeMeter/compare/v1.0.2...v1.0.3
[1.0.2]: https://github.com/eddmann/ClaudeMeter/compare/v1.0.1...v1.0.2
[1.0.1]: https://github.com/eddmann/ClaudeMeter/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/eddmann/ClaudeMeter/releases/tag/v1.0.0
