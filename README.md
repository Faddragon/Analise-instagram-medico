# Análise de Instagram para médicos

Uma skill que analisa o seu Instagram e responde na hora:

- diagnóstico da bio e do perfil;
- a fórmula dos posts que mais funcionaram;
- as 3 mudanças que mais rendem, com exemplo pronto;
- 3 ganchos novos e 1 ideia de carrossel para a sua especialidade;
- alertas de conformidade com a Resolução CFM 2.454/2026 e a LGPD.

Funciona no **Claude Code**, no **Codex**, no **Antigravity** e no **Gemini CLI**. Não precisa programar nada.

**Resumo:** baixe esta pasta (Passo 1), abra a pasta na ferramenta que você usa (Passo 2) e escreva `analise meu perfil @seuperfil` (Passo 3).

---

## Passo 1. Baixe a pasta

Escolha um dos jeitos.

**Sem terminal (mais fácil):** nesta página do GitHub, clique no botão verde **Code > Download ZIP**. Descompacte e renomeie a pasta para `meu-instagram`.

> Atenção: no Mac as pastas `.claude` e `.agents` ficam ocultas. Isso é normal; elas estão lá. Para ver, aperte `Cmd + Shift + .` no Finder.

**Com terminal (um comando):** crie uma pasta `meu-instagram`, abra o terminal dentro dela e cole a linha do seu sistema.

Mac (Terminal):
```
curl -L https://github.com/Faddragon/Analise-instagram-medico/archive/refs/heads/main.tar.gz | tar xz --strip-components=1
```

Windows (PowerShell):
```
curl.exe -L -o s.zip https://github.com/Faddragon/Analise-instagram-medico/archive/refs/heads/main.zip; tar -xf s.zip --strip-components=1; del s.zip
```

A pasta fica com a skill em `.claude/skills/` (Claude Code) e em `.agents/skills/` (Codex, Gemini, Antigravity), mais as instruções em `CLAUDE.md`, `AGENTS.md` e `GEMINI.md`.

> Como abrir o terminal dentro da pasta: no **Mac**, clique com o botão direito na pasta no Finder > *Serviços* > *Novo Terminal na Pasta*. No **Windows**, abra a pasta no Explorador de Arquivos, clique com o botão direito num espaço vazio > *Abrir no Terminal*.

---

## Passo 2. Abra a pasta na sua ferramenta

Escolha **uma** opção. Em todas, a instalação é feita uma vez só.

### Opção A. Claude (app para desktop) — recomendado para quem não usa terminal

Precisa de assinatura do Claude (Pro, Max ou superior).

1. Baixe e instale o app: [Mac](https://claude.ai/claude-code/desktop-download?platform=mac) · [Windows](https://claude.ai/claude-code/desktop-download?platform=win)
2. Entre com a sua conta e abra a aba **Code**.
3. Embaixo da caixa de mensagem, clique no seletor de pasta > **Open a folder** e escolha `meu-instagram`.

O app tem um navegador próprio, então consegue abrir o Instagram sem extensão.

### Opção B. Claude Code no terminal

Instale (uma vez):

Mac:
```
curl -fsSL https://claude.ai/install.sh | bash
```
Windows (PowerShell):
```
irm https://claude.ai/install.ps1 | iex
```

Abra o terminal dentro da pasta `meu-instagram` e rode:
```
claude --chrome
```
Na primeira vez, entre com a sua conta do Claude. O `--chrome` deixa o Claude ler o Instagram pelo seu Chrome; para isso instale antes a extensão [Claude in Chrome](https://chromewebstore.google.com/detail/claude/fcoeoabgfenejglbffodgkkbkcdhcgfn). Sem a extensão, rode só `claude`: a skill tenta ler a página pública e, se não der, pede prints.

### Opção C. Codex (OpenAI)

Usa a assinatura do ChatGPT (Plus, Pro, Business, Edu ou Enterprise).

Instale (uma vez):

Mac:
```
curl -fsSL https://chatgpt.com/codex/install.sh | sh
```
Windows (PowerShell):
```
powershell -ExecutionPolicy ByPass -c "irm https://chatgpt.com/codex/install.ps1 | iex"
```

Abra o terminal dentro da pasta `meu-instagram` e rode:
```
codex
```
Na primeira vez, escolha **Sign in with ChatGPT**.

Prefere app? O Codex tem app para desktop: rode `codex app` ou baixe na [página do Codex App](https://chatgpt.com/codex?app-landing-page=true) e abra a pasta `meu-instagram` nele. *(Os passos de abrir a pasta dentro do app do Codex não estão descritos na documentação oficial; siga o que o app mostrar.)*

### Opção D. Antigravity (Google)

**App para desktop:**
1. Baixe em [antigravity.google/download](https://antigravity.google/download) (Mac 13 ou mais novo, Windows 10/11).
2. Entre com a sua conta Google.
3. Na barra lateral esquerda, clique em **New Project** > **Add Folder**, escolha `meu-instagram` e clique em **Create**.

**Terminal (Antigravity CLI):**

Mac:
```
curl -fsSL https://antigravity.google/cli/install.sh | bash
```
Windows: use o instalador da aba *Windows* em [antigravity.google/docs/cli-getting-started](https://antigravity.google/docs/cli-getting-started). *(Comando de Windows não confirmado aqui.)*

Abra o terminal dentro da pasta `meu-instagram` e rode:
```
agy
```

### Opção E. Gemini CLI (Google)

Precisa do [Node.js](https://nodejs.org) 20 ou mais novo instalado.

Instale (uma vez), no Mac ou no Windows:
```
npm install -g @google/gemini-cli
```
(No Mac também dá com `brew install gemini-cli`.)

Abra o terminal dentro da pasta `meu-instagram` e rode:
```
gemini
```

---

## Passo 3. Peça a análise

Em qualquer uma das opções, escreva:

```
analise meu perfil @seuperfil
```

Pode colar também o link de 1 a 3 posts que você acha que foram bem. A resposta fica salva em `instagram-analises/`.

No Claude Code também funciona o atalho `/analisar-instagram @seuperfil`.

---

## Atalho para quem usa Claude Code: instalar uma vez e usar em qualquer pasta

Dentro do Claude Code, cole:

```
/plugin install instagram-medico --marketplace Faddragon/Analise-instagram-medico
```

Depois é só pedir "analise meu perfil @seuperfil" em qualquer pasta, ou usar `/instagram-medico:analisar-instagram`.

---

## Segurança e regras

- **A skill só lê.** Não curte, não comenta, não segue e não publica nada.
- **Não pede nem guarda senha.** Ela não preenche o formulário de login do Instagram.
- Lê no ritmo de uma pessoa (um post por vez, no máximo 6) e para se o Instagram pedir para esperar.
- Se o seu navegador estiver logado na sua conta, a skill avisa antes: navegador automatizado logado pode ir contra os termos de uso do Instagram. O caminho mais seguro é a leitura do perfil público ou prints.
- Números internos (alcance, salvamentos, visitas) vêm de prints do **Insights** ou da exportação oficial do Instagram (*Central de Contas > Suas informações e permissões > Baixar suas informações*).
- Toda sugestão segue CFM 2.454/2026 e LGPD: sem promessa de resultado, sem antes e depois, sem dado de paciente, sem superlativo ("o melhor", "o único"). O médico revisa e aprova antes de publicar.

---

## Licença

MIT. Veja o arquivo [LICENSE](LICENSE). Use, adapte e compartilhe à vontade, mantendo o aviso de licença.
