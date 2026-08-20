# Timeline

## EVT-001

### Timestamp

[Timestamp identificado no PCAP]

### Evento

Requisição HTTP contendo tentativa de SQL Injection contra a aplicação
`search.php`.

### Fonte

Wireshark / PCAP

### Evidências relacionadas

- EVID-002

### Findings relacionados

- FIND-001

---

## EVT-002

### Timestamp

[Timestamp identificado no PCAP]

### Evento

Enumeração dos bancos disponíveis através de
`INFORMATION_SCHEMA.SCHEMATA`.

### Fonte

Wireshark / PCAP

### Evidências relacionadas

- EVID-003

### Findings relacionados

- FIND-001

---

## EVT-003

### Timestamp

[Timestamp identificado no PCAP]

### Evento

Enumeração de tabelas através de
`INFORMATION_SCHEMA.TABLES`.

### Fonte

Wireshark / PCAP

### Evidências relacionadas

- EVID-002

### Findings relacionados

- FIND-001

---

## EVT-004

### Timestamp

[Timestamp identificado no PCAP]

### Evento

Tentativa de execução de comandos no servidor através de `xp_cmdshell`,
incluindo tentativa de leitura de `/etc/passwd`.

### Fonte

Wireshark / PCAP

### Evidências relacionadas

- EVID-002

### Findings relacionados

- FIND-001