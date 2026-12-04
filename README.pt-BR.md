<div align="center">

<img src="app-icon.png" alt="FiveDollars" width="96" />

# FiveDollars

**HTTP · SQL · Redis · agentes de IA. Uma janela, tudo local.**

Um API client gratuito e focado em privacidade, com cliente de banco de dados e um
cockpit para os seus agentes de código. Sem conta, sem proxy, sem nuvem.

[![Última versão](https://img.shields.io/github/v/release/LeandroDettmer/FiveDollars?label=versão&color=10b981&labelColor=0d1117)](https://github.com/LeandroDettmer/FiveDollars/releases/latest)
[![Plataformas](https://img.shields.io/badge/plataformas-macOS%20·%20Windows%20·%20Linux%20·%20Web-2d2d30?labelColor=0d1117)](https://fivedollars.dev/install)
[![Downloads](https://img.shields.io/github/downloads/LeandroDettmer/FiveDollars/total?color=2d2d30&labelColor=0d1117)](https://github.com/LeandroDettmer/FiveDollars/releases/latest)
[![VS Marketplace](https://img.shields.io/visual-studio-marketplace/v/LeandroDettmer.fivedollars?label=VS%20Code&color=2d2d30&labelColor=0d1117)](https://marketplace.visualstudio.com/items?itemName=LeandroDettmer.fivedollars)
[![npm](https://img.shields.io/npm/v/fivedollars-mcp?label=MCP&color=2d2d30&labelColor=0d1117)](https://www.npmjs.com/package/fivedollars-mcp)

<a href="https://github.com/LeandroDettmer/FiveDollars/releases/latest"><img src="https://img.shields.io/badge/⬇%20Baixar-última%20versão-10b981?style=for-the-badge&labelColor=0d1117" alt="Baixar a última versão" /></a>
&nbsp;
<a href="https://app.fivedollars.dev"><img src="https://img.shields.io/badge/▶%20App%20web-sem%20instalar-2d2d30?style=for-the-badge&labelColor=0d1117" alt="Abrir o app web" /></a>

[Site](https://fivedollars.dev) · [Documentação](https://fivedollars.dev/docs) · [Versões](https://github.com/LeandroDettmer/FiveDollars/releases/latest) · [Reportar um problema](https://github.com/LeandroDettmer/FiveDollars/issues)

[English](README.md) · **Português (Brasil)**

<br />

<img src="assets/readme/api-client.gif" alt="API client do FiveDollars: árvore da collection e mensagens WebSocket, SSE e MQTT chegando" width="900" />

</div>

<br />

## Por que o FiveDollars

|  |  |
|---|---|
| 🆓 **Gratuito** | Sem conta, sem trial, sem preço por usuário. |
| 🔒 **Local primeiro** | Collections, environments e tokens ficam no seu disco. As requests vão direto ao destino, sem proxy. |
| 🤖 **IA do seu jeito** | Os recursos de IA usam o CLI `claude`, `codex` ou `gemini` que já está na sua máquina. Sem chave de API, nada passa por nós. |
| 📦 **Migre em minutos** | Importa Postman, Insomnia, OpenAPI, HAR, cURL e Hoppscotch. |
| 🖥️ **Em todo lugar** | Desktop nativo (Tauri + Rust), app no navegador e extensão para VS Code / Cursor, com o mesmo formato de workspace. |

<br />

## 🌐 API client

REST, GraphQL, **WebSocket, SSE e MQTT** como tipos de request nativos. Doze
esquemas de autenticação (OAuth 1/2, AWS SigV4, Digest, NTLM, JWT…) definidos uma
vez na pasta e herdados por tudo que está abaixo. Tela dividida, várias janelas e
paleta de comandos.

<table>
<tr>
<td width="50%" valign="top">

**Environments e variáveis**

`{{baseUrl}}` e `{{token}}` em qualquer lugar: URL, headers, body, auth. Cada
environment tem uma cor, então staging e produção nunca se confundem.

<img src="assets/readme/environments.gif" alt="Variáveis de environment resolvidas numa request" width="100%" />

[Documentação →](https://fivedollars.dev/docs/environment-variables)

</td>
<td width="50%" valign="top">

**Scripts e testes**

JavaScript isolado antes ou depois da request, asserções sem código e alerta
quando a resposta muda de formato.

<img src="assets/readme/scripts.gif" alt="Scripts de pré-request e pós-resposta" width="100%" />

[Documentação →](https://fivedollars.dev/docs/pre-post-request-scripts)

</td>
</tr>
<tr>
<td width="50%" valign="top">

**Runner**

Rode uma pasta em sequência ou em paralelo, com delay, iterações ou uma execução
por linha de um JSON. Continua rodando em segundo plano.

<img src="assets/readme/runner.gif" alt="Progresso do runner da collection" width="100%" />

[Documentação →](https://fivedollars.dev/docs/run-collection-runner)

</td>
<td width="50%" valign="top">

**Diagramas executáveis**

Ligue requests, consultas SQL e agentes num canvas, passe valores de um passo para
o outro e rode o fluxo inteiro.

<img src="assets/readme/diagram.gif" alt="Canvas de diagrama executando uma cadeia de requests" width="100%" />

[Documentação →](https://fivedollars.dev/docs/request-flow-diagram)

</td>
</tr>
<tr>
<td width="50%" valign="top">

**Importe de tudo**

Postman v2.1, Insomnia, OpenAPI / Swagger, HAR, cURL e Hoppscotch. Exporta de
volta para o Postman.

<img src="assets/readme/import.gif" alt="Importando collections do Postman e do Insomnia" width="100%" />

[Documentação →](https://fivedollars.dev/docs/import-postman-collection)

</td>
<td width="50%" valign="top">

**E mais**

- Agendamentos ("a cada 30 minutos", "às 09:00")
- Git sync no seu próprio repositório, ou sync com criptografia ponta a ponta
- Compartilhar uma collection pelo GitHub
- Dados fake para testes e variáveis privadas
- Documentação em Markdown gerada da collection

</td>
</tr>
</table>

<br />

## 🗄️ Clientes de banco de dados

<sub>Beta · só no desktop</sub>

**SQL** para PostgreSQL, MySQL, SQLite e SQL Server: autocomplete que conhece o
schema, `EXPLAIN` em grafo, edição das células do resultado como planilha com
commit quando você quiser, e trava para `DELETE`/`UPDATE` sem `WHERE`.

<div align="center">
<img src="assets/readme/sql-client.gif" alt="Cliente SQL: árvore do schema, editor de consulta e grade de resultados" width="900" />
</div>

**Redis** com senha, usuário ACL e TLS: navegue pelas chaves com `SCAN` paginado,
em lista ou árvore de namespaces, abra o valor pelo tipo (hash, list, set, zset,
stream, RedisJSON) com TTL ao vivo, e use o console com autocomplete. Comandos
perigosos pedem confirmação, e conexões de produção podem ficar somente leitura.

<div align="center">
<img src="assets/readme/redis-client.gif" alt="Navegador de chaves do Redis mostrando um hash" width="640" />
</div>

Os dois salvam a aba inteira como um nó na sua collection. As senhas ficam no
cofre de segredos do app, nunca no arquivo do workspace.
[Documentação do SQL →](https://fivedollars.dev/docs/sql-client)

<br />

## 🤖 FiveCoding: um cockpit para os seus agentes de código

<sub>Beta · só no desktop</sub>

Até **9 terminais reais** lado a lado rodando Claude Code, Codex, Gemini CLI ou
qualquer comando. Um Claude **maestro** abre os outros panes, despacha tarefas para
os scouts e recolhe os relatórios por um MCP local.

<div align="center">
<img src="assets/readme/fivecoding.gif" alt="Cockpit FiveCoding: maestro despachando scouts, medidor de tokens e alterações do git" width="900" />
</div>

- **PTYs de verdade.** A TUI original do agente, com atalhos, `/comandos` e cores.
- **Worktrees isolados.** Vários agentes no mesmo repositório, cada um na sua branch.
- **As sessões voltam.** Reabra o app e cada pane retoma de onde parou, com o histórico.
- **Medidor de tokens ao vivo** e o `git diff` de cada pane ao lado do terminal que o gerou.
- **Salvo na collection.** Reabra o mesmo cockpit com um clique.

[Documentação do FiveCoding →](https://fivedollars.dev/docs/fivecoding-agent-cockpit)

<table>
<tr>
<td width="50%" valign="top">

### ⌚ Five Watch

Uma janelinha flutuante na borda da tela, visível mesmo com o app em segundo
plano. Um anel por agente mostra quanto do limite de uso já foi, e ele pulsa
quando um agente está esperando a sua resposta.

<img src="assets/readme/five-watch.gif" alt="Anéis de uso do Five Watch e card de detalhe" width="100%" />

</td>
<td width="50%" valign="top">

### 📱 Acesso pelo celular

Ligue o servidor na rede local, leia o QR code e acompanhe o cockpit pelo celular
no mesmo Wi-Fi: veja e digite nos panes, navegue e envie as suas requests.
Desligado por padrão e protegido por token.

<img src="assets/readme/phone-access.gif" alt="Celular espelhando o cockpit e enviando uma request" width="100%" />

</td>
</tr>
</table>

<br />

## 🎙️ Assistente de voz

<sub>Opcional · macOS e Windows</sub>

Segure `⌘⇧M` (`Ctrl+Shift+M` no Windows) e diga o que quer: "troca pro staging"
ou "traduz mesa". O reconhecimento de fala roda **no seu computador**. Toda
mudança passa pelas mesmas ações da paleta de comandos, com desfazer. O guia aponta
o próximo botão em outros apps, um passo por vez, e nunca clica por você.

<table>
<tr>
<td width="50%"><img src="assets/readme/voice-assistant.gif" alt="Comando de voz trocando o environment ativo" width="100%" /></td>
<td width="50%"><img src="assets/readme/voice-guide.gif" alt="Guia por voz apontando um menu em outro app" width="100%" /></td>
</tr>
</table>

[Documentação do assistente de voz →](https://fivedollars.dev/docs/voice-assistant)

<br />

## 🔌 Servidor MCP

O `fivedollars-mcp` deixa o Claude, o Cursor e outros assistentes lerem e rodarem
as suas requests salvas, importarem specs, transformarem as rotas de um
repositório numa collection e pilotarem o cockpit do FiveCoding. Tudo que um
assistente cria cai numa **caixa de entrada do MCP** para você aprovar antes.

```json
{
  "mcpServers": {
    "fivedollars": { "command": "npx", "args": ["-y", "fivedollars-mcp"] }
  }
}
```

[Documentação do MCP →](https://fivedollars.dev/docs/use-with-claude-cursor-mcp)

<br />

## ⬇️ Instalação

| Plataforma | Como |
|---|---|
| **macOS** | `.dmg` da [última versão](https://github.com/LeandroDettmer/FiveDollars/releases/latest) ou de [fivedollars.dev/install](https://fivedollars.dev/install) |
| **Windows** | Instalador `.exe` da [última versão](https://github.com/LeandroDettmer/FiveDollars/releases/latest) |
| **Linux** | `.AppImage` ou `.deb` da [última versão](https://github.com/LeandroDettmer/FiveDollars/releases/latest) |
| **Navegador** | [app.fivedollars.dev](https://app.fivedollars.dev), sem instalar nada |
| **VS Code / Cursor** | `code --install-extension LeandroDettmer.fivedollars` |

O app se atualiza sozinho. Os clientes SQL e Redis, o FiveCoding, o Five Watch, o
assistente de voz e a IA dentro do app são só do desktop.

<details>
<summary><b>Solução de problemas</b></summary>

<br />

| Problema | Solução |
|---|---|
| O macOS diz que o app está danificado | `xattr -cr /Applications/FiveDollars.app` |
| O MCP não encontra o workspace | Abra o app uma vez para criar os dados do workspace |
| As tools do MCP não aparecem | Reinicie o Claude / Cursor depois de editar a config do MCP |
| A aba SQL, Redis ou FiveCoding não aparece | São só do desktop, escondidas no app web e no VS Code |
| O FiveCoding não consegue abrir um agente | Confira se `claude`, `codex` ou `gemini` está no seu `PATH` |

</details>

<br />

## 🔒 Privacidade

Os seus dados ficam na sua máquina. As requests vão direto para a URL de destino.
A IA roda pelo seu CLI local e segredos nunca entram no prompt, só os nomes das
variáveis. Tokens do GitHub ficam no keychain do sistema. A telemetria é opcional e
pode ser desligada nas configurações. Veja o [SECURITY.md](SECURITY.md) para
reportar uma vulnerabilidade.

<br />

---

<div align="center">

**[Baixar](https://github.com/LeandroDettmer/FiveDollars/releases/latest)** · **[App web](https://app.fivedollars.dev)** · **[Documentação](https://fivedollars.dev/docs)** · **[Problemas](https://github.com/LeandroDettmer/FiveDollars/issues)**

<sub>Feito com React, TypeScript, Tauri 2 e Rust · Local primeiro · Gratuito</sub>

</div>
