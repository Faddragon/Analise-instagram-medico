# Análise de Instagram para médicos

Uma skill que analisa o seu Instagram e responde na hora:

- diagnóstico da bio e do perfil;
- a fórmula dos posts que mais funcionaram;
- as 3 mudanças que mais rendem, com exemplo pronto;
- 3 ganchos novos e 1 ideia de carrossel para a sua especialidade;
- alertas de conformidade com a Resolução CFM 2.454/2026 e a LGPD.

Funciona no **Claude Code** (com a assinatura do Claude, Pro ou Max) e também no Codex, Gemini e Antigravity. Não precisa programar nada.

---

## Passo 1. Instale o Claude Code (uma vez só)

Abra o **Terminal** (Mac) ou o **PowerShell** (Windows), cole a linha do seu sistema e aperte Enter.

**Mac:**
```
curl -fsSL https://claude.ai/install.sh | bash
```

**Windows (PowerShell):**
```
irm https://claude.ai/install.ps1 | iex
```

## Passo 2. Crie a pasta e baixe a skill (um comando)

Crie uma pasta chamada `meu-instagram`, abra o terminal dentro dela e cole a linha do seu sistema:

**Mac:**
```
curl -L https://github.com/Faddragon/Analise-instagram-medico/archive/refs/heads/main.tar.gz | tar xz --strip-components=1
```

**Windows (PowerShell):**
```
curl.exe -L -o s.zip https://github.com/Faddragon/Analise-instagram-medico/archive/refs/heads/main.zip; tar -xf s.zip --strip-components=1; del s.zip
```

A pasta fica com a skill em `.claude/skills/` (Claude Code) e em `.agents/skills/` (Codex, Gemini, Antigravity), mais os arquivos de instruções `CLAUDE.md`, `AGENTS.md` e `GEMINI.md`.

## Passo 3. Abra o Claude dentro da pasta

```
claude --chrome
```

Na primeira vez, entre com a sua conta do Claude. O `--chrome` deixa o Claude ler o Instagram pelo seu Chrome; para isso, instale antes a extensão **Claude in Chrome**: https://chromewebstore.google.com/detail/claude/fcoeoabgfenejglbffodgkkbkcdhcgfn . Sem a extensão, rode só `claude`: a skill tenta ler a página pública e, se não conseguir, pede prints.

## Passo 4. Peça a análise

```
analise meu perfil @seuperfil
```

Pode colar também o link de 1 a 3 posts que você acha que foram bem. A resposta fica salva em `instagram-analises/`.

---

## Prefere instalar uma vez e usar em qualquer pasta?

Dentro do Claude Code, cole:

```
/plugin install instagram-medico --marketplace Faddragon/Analise-instagram-medico
```

Depois é só pedir "analise meu perfil @seuperfil" em qualquer pasta, ou usar `/instagram-medico:analisar-instagram`.

## Codex, Gemini ou Antigravity

Faça o Passo 2 e abra a ferramenta dentro da pasta `meu-instagram`. Ela lê a skill em `.agents/skills/` e as instruções em `AGENTS.md` ou `GEMINI.md`. Peça "analise meu perfil @seuperfil".

---

## Segurança e regras

- **A skill só lê.** Não curte, não comenta, não segue e não publica nada.
- **Não pede nem guarda senha.** Ela não preenche o formulário de login do Instagram.
- Lê no ritmo de uma pessoa (um post por vez, no máximo 6) e para se o Instagram pedir para esperar.
- Se o seu Chrome estiver logado na sua conta, a skill avisa antes: navegador automatizado logado pode ir contra os termos de uso do Instagram. O caminho mais seguro é a leitura do perfil público ou prints.
- Números internos (alcance, salvamentos, visitas) vêm de prints do **Insights** ou da exportação oficial do Instagram (*Central de Contas > Suas informações e permissões > Baixar suas informações*).
- Toda sugestão segue CFM 2.454/2026 e LGPD: sem promessa de resultado, sem antes e depois, sem dado de paciente, sem superlativo ("o melhor", "o único"). O médico revisa e aprova antes de publicar.

---

## Licença

MIT. Veja o arquivo [LICENSE](LICENSE). Use, adapte e compartilhe à vontade, mantendo o aviso de licença.
