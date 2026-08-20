# MITRE ATT&CK

## T1190 - Exploit Public-Facing Application

### Tática

Initial Access

### Técnica

Exploit Public-Facing Application

### Descrição

Exploração da aplicação web através de requisições HTTP contendo
payloads de SQL Injection.

### Evidências relacionadas

- EVID-002
- EVID-003

### Findings relacionados

- FIND-001

---

## T1059 - Command and Scripting Interpreter

### Tática

Execution

### Técnica

Command and Scripting Interpreter

### Descrição

Tentativa de execução de comandos no servidor através de `xp_cmdshell`,
incluindo a tentativa de leitura do arquivo `/etc/passwd`.

### Evidências relacionadas

- EVID-002

### Findings relacionados

- FIND-001