# Análise de Instagram para médicos

Uma skill que analisa o seu Instagram passo a passo. Em uma pergunta ela pede o seu @, a sua especialidade e o seu objetivo. Depois pede, nesta ordem, **1 carrossel, 1 story e 1 vídeo**. Ela abre cada um no navegador da ferramenta (você pode assistir), olha os slides e as telas, lê os comentários e entrega:

- para cada conteúdo: o que viu, 3 pontos fortes, 3 pontos frágeis, o que os comentários dizem e um ajuste já reescrito;
- um relatório final com diagnóstico, notas, plano de 3 mudanças e 5 ganchos novos para a sua especialidade;
- uma comparação com perfis que você admira (um de autoridade no seu nicho e, se quiser, um de fora da medicina de que você gosta do jeito de falar), com adaptações já escritas no seu tom;
- alertas de conformidade com a Resolução CFM 2.454/2026 e a LGPD.

Foi feita para gastar pouco da sua assinatura: um conteúdo por vez, prints recortados e cada etapa salva em arquivo (`instagram-analises/`). Uma análise completa usa, em média, 30 a 50 mil tokens, e cada perfil de referência mais 15 a 25 mil.

**Login:** você mesmo entra na sua conta do Instagram na janela do navegador da ferramenta. A skill nunca digita nem guarda senha.

**Vídeo:** pelo navegador a IA vê o vídeo e lê o texto e as legendas na tela, mas não escuta o som. Para entender a fala, a skill pede sua autorização para instalar o ffmpeg e o Whisper (gratuitos) e transcreve o áudio no seu computador. Ela usa o seu próprio vídeo, pego da página do seu post ou do arquivo original. Sem isso, analisa pelo texto que aparece na tela.

**Story:** a skill tenta abrir o link com você logado. Se o story já tiver sumido (24 horas), ela pede prints ou uma gravação de tela.

Funciona no **Claude Code**, no **Codex**, no **Antigravity** e no **Gemini CLI**. Não precisa programar nada.

**Resumo:** instale a skill de dentro do app que você já usa (seção abaixo) ou baixe a pasta e abra na sua ferramenta (instalação manual). Depois escreva `analise meu perfil @seuperfil`.

---

## Importante: a skill precisa de um navegador para ver o post

Para ler os slides, as imagens e os comentários, a ferramenta precisa ter um **navegador** que a IA controle. Sem isso, ela só enxerga a tela de login do Instagram.

- **Claude app para desktop (aba Code):** já tem navegador próprio.
- **Claude Code no terminal:** abra com `claude --chrome` e instale a extensão [Claude in Chrome](https://chromewebstore.google.com/detail/claude/fcoeoabgfenejglbffodgkkbkcdhcgfn).
- **Chat do claude.ai:** só vê o post com a extensão Claude in Chrome. Sem ela, prefira o app para desktop.
- **Codex e Antigravity:** use o navegador que a ferramenta oferecer.

Se não houver navegador, a skill avisa logo no início e pede prints de todos os slides e dos comentários, em vez de analisar só a legenda.

**Login:** post público abre sem login. Para ver mais comentários ou o seu perfil completo, **você mesmo** entra na sua conta na janela do navegador da ferramenta; a skill nunca digita nem guarda senha. Atenção: automação com a conta logada pode ir contra os termos de uso do Instagram, por isso a skill lê devagar, um post por vez, e nunca curte, comenta ou segue.

---

## Jeito mais fácil: instalar de dentro do app (sem terminal)

Abra o app que você já usa, siga o caminho dele e depois escreva `analise meu perfil @seuperfil`. Não precisa baixar pasta nem abrir terminal.

### Claude Code (terminal) — um comando

Com o Claude Code aberto, cole:

```
/plugin install instagram-medico --marketplace Faddragon/Analise-instagram-medico
```

Ou, direto no terminal, sem abrir o Claude:

```
claude plugin install instagram-medico --marketplace Faddragon/Analise-instagram-medico
```

Os dois são comandos oficiais do Claude Code (versão 2.1.275 ou mais nova; se der erro, atualize com `claude update`).

### Claude app para desktop (aba Code) — uma mensagem

Na aba **Code**, com qualquer pasta aberta, cole esta mensagem:

```
Instale a skill analisar-instagram para mim: baixe a pasta skills/analisar-instagram do repositório público https://github.com/Faddragon/Analise-instagram-medico e copie para ~/.claude/skills/analisar-instagram/ sem alterar o SKILL.md. Depois confirme que o arquivo existe.
```

O Claude baixa e instala sozinho na pasta pessoal de skills (`~/.claude/skills/`), que vale para o app e para o terminal. *(Esse é um pedido ao próprio Claude, não um instalador oficial; o resultado é o mesmo de copiar a pasta à mão. Prefere o caminho oficial? Use o de baixo.)*

### Claude no site ou no chat do app (claude.ai, Cowork)

No chat não existe comando de uma linha para instalar plugin; o caminho oficial são 3 cliques:

1. Abra https://claude.ai/customize/plugins
2. **Add > Add marketplace** e cole: `Faddragon/Analise-instagram-medico`
3. Adicione o plugin **instagram-medico**.

A skill fica na sua conta e aparece no chat, no Cowork e também no Claude Code, sem instalar de novo. Disponível nos planos pagos do Claude.

### Codex (app para desktop)

No app do Codex, cole esta mensagem:

```
$skill-installer install https://github.com/Faddragon/Analise-instagram-medico/tree/main/skills/analisar-instagram
```

O instalador de skills oficial do Codex baixa a skill e ela fica disponível a partir da próxima mensagem. Se ele pedir permissão para acessar a internet, aprove. Se der erro, use o texto da seção "Qualquer outro agente" abaixo.

### Antigravity (app para desktop, Mac e Windows)

O Antigravity não tem um instalador de skills dentro do app descrito na documentação oficial. O caminho é pedir ao próprio agente que instale. Abra o app, crie ou abra qualquer projeto e cole:

```
Baixe a pasta skills/analisar-instagram do repositório público https://github.com/Faddragon/Analise-instagram-medico e copie para ~/.gemini/config/skills/analisar-instagram/ (a pasta global de skills do Antigravity). Não altere o conteúdo do SKILL.md. Depois confirme que o arquivo ~/.gemini/config/skills/analisar-instagram/SKILL.md existe.
```

*(Caminho baseado na documentação oficial de skills do Antigravity; o método de pedir ao agente não é um fluxo oficial de instalação, então confira se o arquivo foi criado.)*

### Qualquer outro agente (Gemini CLI, Cursor e similares)

Cole no agente:

```
Baixe a pasta skills/analisar-instagram do repositório público https://github.com/Faddragon/Analise-instagram-medico e instale como skill global no local que você lê skills (por exemplo ~/.agents/skills/analisar-instagram/). Não altere o conteúdo do SKILL.md.
```

Se nada disso funcionar no seu app, use os passos abaixo.

---

## Instalação manual (pasta + ferramenta)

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
- O login no Instagram é sempre feito por você. A skill avisa antes: navegador automatizado logado pode ir contra os termos de uso do Instagram. O caminho mais seguro é a leitura do post público ou prints.
- Comentários são resumidos por tema, sem citar @ nem relato de saúde de ninguém (LGPD).
- Números internos (alcance, salvamentos, visitas) vêm de prints do **Insights** ou da exportação oficial do Instagram (*Central de Contas > Suas informações e permissões > Baixar suas informações*).
- Toda sugestão segue CFM 2.454/2026 e LGPD: sem promessa de resultado, sem antes e depois, sem dado de paciente, sem superlativo ("o melhor", "o único"). O médico revisa e aprova antes de publicar.

---

## Licença

MIT. Veja o arquivo [LICENSE](LICENSE). Use, adapte e compartilhe à vontade, mantendo o aviso de licença.
