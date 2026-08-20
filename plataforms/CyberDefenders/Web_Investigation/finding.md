# Finding

## FIND-001

### Título

Exploração da aplicação web através de SQL Injection

### Severidade

High

### Descrição

Foi identificada atividade maliciosa contra a aplicação web através de
requisições HTTP contendo payloads de SQL Injection.

O atacante realizou consultas utilizando `UNION ALL SELECT` e
`INFORMATION_SCHEMA` para obter informações do banco de dados.

Também foi identificada uma tentativa de execução de comandos através
de `xp_cmdshell`, incluindo uma tentativa de leitura do arquivo
`/etc/passwd`.

### Impacto

A atividade demonstra tentativa de exploração da aplicação web,
enumeração do banco de dados e execução de comandos no servidor.

### Evidências

- EVID-001
- EVID-002
- EVID-003

### IOCs

- IOC-001
- IOC-002

### MITRE ATT&CK

- T1190
- T1059

### Recomendações

- Validar e corrigir vulnerabilidades de SQL Injection na aplicação.
- Restringir funcionalidades perigosas como `xp_cmdshell`.
- Revisar logs da aplicação e do servidor web.
- Correlacionar a atividade identificada com outros eventos do ambiente.