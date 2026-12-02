# Changelog

## 0.29.3

Ajustes pedidos pela validação do diretório de plugins da Anthropic.

- **Exemplos dos segredos do Kamal:** os arquivos `examples/.kamal/secrets-common`, `secrets.preview` e `secrets.production` passam para um único `examples/kamal-secrets.md`, com uma seção por arquivo. O diretório da Anthropic não aceita arquivos sem extensão. O agente continua gerando os mesmos `.kamal/secrets-*` no projeto, com o mesmo conteúdo.
- **Segredos a partir do `.env`:** o deploy deixa de instalar o `python-dotenv` com `pip` para copiar um segredo do `.env` para o GitHub. Agora o próprio `gh secret set -f` lê a linha do `.env`. O valor continua sem aparecer no chat.

## 0.29.2

Ajustes pedidos pela validação do diretório de plugins da OpenAI. O plugin do Codex passa a ser publicado na branch `codex` do `locaweb/cofounder-plugin`, só com o manifesto do Codex.

- **Codex:** antes de liberar o sandbox, o pre-flight verifica sem gravar nada (`codex-settings.sh --check`), explica ao usuário o que muda e só aplica a configuração depois do OK dele. Se ele recusar, nada é alterado.
- **Repositório no GitHub:** quando já existe um repositório com o mesmo nome, o `repo-init.sh` para com `REPO_EXISTS` e não faz push. O agente pergunta se a pasta deve ser ligada a ele e só então roda de novo com `--use-existing`. Criar um repositório novo continua igual, e o agente confirma nome e visibilidade antes.

### Só para o plugin

- A ativação automática por projeto (etapa 0d) reconhece também o plugin que tem só o manifesto do Codex.

## 0.29.1

### Por que a versão pulou da 0.26 para a 0.29

As versões 0.27 e 0.28 foram publicadas só como plugin do Claude Code e do Codex (`locaweb/cofounder-plugin`). A partir desta versão, as skills instaladas via `npx skills` e o plugin usam o mesmo conteúdo e o mesmo número de versão.

### O que muda para quem instala via `npx skills`

- **Codex:** o pre-flight agora configura o projeto. Grava `sandbox_mode = "danger-full-access"` e `approval_policy = "on-request"` em `.codex/config.toml` (só quando essas chaves não existem) e marca o projeto como confiável. Sem isso, o Codex bloqueia as ferramentas que o cofounder usa.
- **Nova trava de segurança:** o pre-flight interrompe com `SECRETS_IN_UNPUSHED_COMMITS` quando um commit local ainda não enviado contém uma credencial.
- **Detecção de credenciais:** passa a reconhecer também chaves da OpenAI.
- **Reparo da instalação:** quando falta alguma ferramenta, a skill de setup indica o `install.sh` que vem junto com ela, em vez do comando com `curl`.
- **Versões fixadas:** `skills@1.7.4` no comando de atualização, `create-react-router@8.5.1` na criação do frontend e o instalador do Homebrew conferido por SHA256 antes de rodar.
- **Playbook:** passa a ser acionado também por pedidos como "quero criar um app" ou por uma pasta vazia, além do ponteiro no `AGENTS.md`.
- **Deploy:** o teardown pede confirmação explícita do ambiente que será apagado, e a inspeção das variáveis de ambiente do container mostra só os nomes, nunca os valores.
- **Postgres:** imagem `supabase/postgres:17.12.0.000`.
- **Correção no `AGENTS.md` e no `CLAUDE.md`:** quando o arquivo tinha a linha `<!-- cofounder:begin -->` sem a `<!-- cofounder:end -->`, o instalador apagava tudo o que vinha depois dela, inclusive o conteúdo do usuário. Agora o arquivo não é alterado, e o instalador avisa como corrigir.
- **Plugin do Claude e outros agentes no mesmo projeto:** com o plugin do Claude Code instalado, o `install.sh` deixa de instalar só a cópia do Claude, mas continua instalando as skills para os outros agentes (Codex, Cursor, Hermes e outros), que não enxergam o plugin.

### Só para o plugin

- Configuração do `.claude/settings.json` do projeto (etapa 0b) e ativação automática por projeto (etapa 0d). Numa instalação via `npx skills` essas etapas não fazem nada.
- A checagem de versão identifica o tipo de instalação e mostra o comando de atualização certo para cada um.
