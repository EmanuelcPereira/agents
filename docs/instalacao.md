# Instalação dos agentes (Claude Code)

Para quem usa o Claude Code. Outras LLMs não precisam instalar nada: leia `AGENTS.md` ou veja `uso-manual.md`.

Subagentes do Claude Code são descobertos em `~/.claude/agents/` (todos os seus projetos) ou `.claude/agents/` (só o projeto atual). Os arquivos estão em `adapters/claude-code/`.

## 1. Clone o repositório

```bash
git clone <url-do-repositório> agents
cd agents
```

## 2. Instale os agentes (escolha uma opção)

**macOS / Linux**

```bash
# Opção A: link simbólico. Atualiza junto com o repositório (recomendado)
mkdir -p ~/.claude/agents
for a in rules-generator docs-generator project-analyzer; do
  ln -sf "$(pwd)/adapters/claude-code/$a.md" ~/.claude/agents/$a.md
done

# Opção B: cópia. Instalação isolada; não acompanha atualizações
mkdir -p ~/.claude/agents
cp adapters/claude-code/*.md ~/.claude/agents/
```

**Windows (PowerShell)**: link simbólico exige modo desenvolvedor ou administrador; a cópia sempre funciona.

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.claude\agents" | Out-Null
Copy-Item adapters\claude-code\*.md "$env:USERPROFILE\.claude\agents\"
```

Para instalar só em um projeto, use `<seu-projeto>/.claude/agents/` no lugar de `~/.claude/agents/`.

> **Migrando de uma versão anterior?** Links criados para `agents/*.md` quebram: o diretório agora é `adapters/claude-code/`. Refaça o passo 2.

## 3. Informe onde está o repositório

Os agentes leem os specs deste repositório. Defina uma vez (adicione ao `~/.zshrc`/`~/.bashrc` para persistir):

```bash
export AGENTS_REPO="$(pwd)"
```

```powershell
# PowerShell, persistente para o usuário
[Environment]::SetEnvironmentVariable("AGENTS_REPO", (Get-Location).Path, "User")
```

O agente localiza o repositório nesta ordem: campo `repo_agentes` da invocação, variável `AGENTS_REPO`, ou a pasta atual (e as superiores) que contenha `specs/<spec>.md`. Se não achar, ele para e pede o local.

## 4. Confirme

Abra o Claude Code, rode `/agents` e verifique que `rules-generator`, `docs-generator` e `project-analyzer` aparecem na lista.
