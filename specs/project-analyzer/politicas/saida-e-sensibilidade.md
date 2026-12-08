# Política: saída e sensibilidade

Os relatórios descrevem vulnerabilidades exploráveis e o mapa da aplicação. Tratar como material sensível do início ao fim.

## 1. Onde gravar (portável, nunca versionável)

É proibido fixar caminho de sistema operacional (`/Users/...`, `C:\...`, `~/Downloads`) e presumir separador de caminho. Resolver em tempo de execução, usando o primeiro que existir:

1. `relatorios_dir`, informado pelo usuário ou por quem chamou.
2. Variável de ambiente `AUDIT_REPORTS_DIR`.
3. Padrão: `<HOME>/agents-reports/`. `HOME` vem do ambiente (`HOME` no Linux e macOS, `USERPROFILE` no Windows) ou da API da linguagem (`os.homedir()`, `Path.home()`, `os.UserHomeDir()`).

Montar o caminho final com a API de junção de caminhos da plataforma: `<base>/<nome-da-app>/<AAAA-MM-DD-HHmm>/`.
- Nome da aplicação em kebab-case, sem acentos.
- Uma pasta por execução; execuções anteriores nunca são sobrescritas.
- Na pasta da aplicação, `decisoes.json` é atualizado entre execuções (`politicas/decisoes.md`), com o mesmo cuidado de sensibilidade dos relatórios.

## 2. Validações antes de gravar

Qualquer falha nos itens 1 a 3 interrompe e pede outro destino.

1. Caminho absoluto e resolvido: sem `..`, sem link simbólico apontando para dentro do projeto.
2. Fora do projeto alvo.
3. Fora de qualquer working tree Git. A partir do ancestral existente mais próximo, `git -C <dir> rev-parse --is-inside-work-tree` deve falhar ou retornar `false`. Não confiar em `.gitignore`.
4. **Aviso** (não bloqueia): pasta sincronizada ou compartilhada (OneDrive, iCloud, Dropbox, Google Drive, compartilhamento de rede). No Windows, avisar também se o caminho estiver em Downloads, Desktop ou Documents, que em máquinas corporativas costumam ser redirecionados para o OneDrive.
5. Permissão restrita ao usuário:
   - **POSIX:** criar com `chmod 700` e conferir.
   - **Windows:** conferir com `icacls <dir>`. Se houver acesso de grupos amplos (ex.: `Everyone`, `Users`, `Authenticated Users`), remover a herança e conceder acesso só ao usuário atual: `icacls <dir> /inheritance:r /grant:r "%USERNAME%:(OI)(CI)F"`. Registrar o resultado.

## 3. O que nunca fazer

- Gravar relatório, ficha, superfície ou rascunho dentro do projeto alvo.
- Criar `.gitignore`, hooks ou qualquer arquivo no repositório auditado.
- Copiar saídas brutas de ferramentas para a pasta de relatórios. Elas ficam no temporário e são apagadas.
- Enviar o relatório ou trechos dele para buscas web, serviços de IA externos, tickets públicos ou chats abertos.

## 4. Busca de segredos nos relatórios (Fase 6)

1. `gitleaks dir <pasta-da-execucao> --redact` deve terminar sem achados.
2. Buscar também estes padrões nos arquivos gerados (qualquer ocorrência bloqueia a entrega até ser trocada por `<REDACTED:tipo>`):

```text
AKIA[0-9A-Z]{16}                                  # chave AWS
-----BEGIN [A-Z ]*PRIVATE KEY-----                # chave privada PEM
gh[pousr]_[A-Za-z0-9]{36,}                        # token GitHub
glpat-[A-Za-z0-9_-]{20,}                          # token GitLab
xox[abprs]-[A-Za-z0-9-]{10,}                      # token Slack
eyJ[A-Za-z0-9_-]{10,}\.[A-Za-z0-9_-]{10,}\.       # JWT
(?i)(password|passwd|senha|secret|token|api[_-]?key)\s*[:=]\s*['"][^'"<]{8,}['"]
```

## 5. Retenção e compartilhamento

- Retenção: recomendar no resumo descartar a pasta após a correção dos achados P0/P1 ou em até 90 dias.
- Compartilhar só com a equipe responsável, por canal com acesso restrito.
- Opcional: se a variável `AUDIT_REPORTS_AGE_RECIPIENT` estiver definida e a ferramenta `age` estiver disponível, gerar também `<execucao>.tar.age` e informar o usuário. Não apagar os arquivos em texto claro sem pedido.
- O resumo e cada relatório trazem o aviso de sensibilidade (ver templates).

## 6. Temporários

Regras do diretório temporário em `politicas/execucao-isolada.md`, seção 1: nome aleatório, permissão `700`, limpeza garantida na Fase 6. A ficha e a superfície de ataque ficam só nele, nunca na pasta de relatórios.
