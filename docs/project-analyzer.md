# project-analyzer

Spec: [`specs/project-analyzer.md`](../specs/project-analyzer.md) · Agente: [`adapters/claude-code/project-analyzer.md`](../adapters/claude-code/project-analyzer.md)

Cinco auditores (segurança, performance, qualidade, testes, arquitetura) geram relatórios de débitos técnicos em pt-BR. A segurança usa o **OWASP Top 10:2025** (`https://top10.owasp.org/`) como referência, com matriz de cobertura das 10 categorias. Toda issue traz `arquivo:linha`, nível de confiança (`Confirmado`/`Provável`/`Suspeito`) e, na segurança, o rótulo `OWASP A0X:2025`.

A auditoria é **somente leitura** no projeto-alvo. Executa só testes e auditores de dependência locais.

## Onde ficam os relatórios

Eles descrevem vulnerabilidades reais, então **nunca** são gravados no projeto auditado nem em pasta versionável. O caminho é resolvido em tempo de execução, sem depender de SO:

1. `relatorios_dir` informado na invocação;
2. variável `AUDIT_REPORTS_DIR`;
3. padrão: `<diretório pessoal>/agents-reports/<app>/<AAAA-MM-DD-HHmm>/` (`HOME` em Linux/macOS, `USERPROFILE` no Windows).

O agente se recusa a gravar dentro de uma working tree Git, cria a pasta com permissão restrita ao usuário e avisa se ela estiver em pasta sincronizada na nuvem.

## Arquivos gerados

`resumo.md` (severidades, top 10, matriz OWASP, limitações) · `security.md` · `performance.md` · `quality.md` · `test-coverage.md` · `architecture.md`

## Entrada

| Campo | Obrigatório | Descrição |
|---|---|---|
| `caminho` | sim | projeto-alvo |
| `relatorios_dir` | não | pasta base dos relatórios |
| `areas` | não | subconjunto: `seguranca`, `performance`, `qualidade`, `testes`, `arquitetura` |
| `repo_agentes` | não | local deste repositório, se o agente não o achar |
