# Web Investigation

## Plataforma

CyberDefenders

## Objetivo

Investigar um incidente de segurança a partir de um arquivo PCAP,
identificando a atividade maliciosa, o atacante, as técnicas utilizadas
e as evidências relacionadas ao comprometimento.

## Contexto

A investigação foi realizada sobre tráfego HTTP de um servidor web.

Durante a análise foram identificadas requisições contendo tentativas
de SQL Injection, enumeração de informações do banco de dados e execução
de comandos no servidor.

## Escopo

- Análise do tráfego de rede
- Requisições HTTP
- Atividade relacionada a SQL Injection
- Enumeração do banco de dados
- Identificação das ações realizadas pelo atacante

## Principais Findings

- Tentativa de SQL Injection contra a aplicação web
- Enumeração de bancos e tabelas através de `INFORMATION_SCHEMA`
- Tentativa de execução de comandos através de `xp_cmdshell`
- Tentativa de leitura do arquivo `/etc/passwd`

## Principais IOCs

- IP de origem associado à atividade maliciosa
- URI contendo payloads de SQL Injection
- Referência à ferramenta SQLMap

## MITRE ATT&CK

- T1190 - Exploit Public-Facing Application
- T1059 - Command and Scripting Interpreter

## Evidências

As evidências visuais da investigação estão armazenadas em:

`evidence/`

Entre elas estão filtros utilizados no Wireshark e requisições HTTP
relevantes identificadas durante a análise.

## Conclusão

A análise do PCAP revelou atividade compatível com exploração de uma
aplicação web através de SQL Injection.

O atacante realizou etapas de enumeração do banco de dados e tentou
executar comandos no servidor, incluindo uma tentativa de leitura do
arquivo `/etc/passwd`.

A sequência observada permitiu reconstruir parte da atividade do
atacante e identificar oportunidades de detecção e resposta.

## Lições Principais

- Utilização de filtros específicos no Wireshark reduz significativamente
  o tempo de investigação.
- Termos característicos da técnica podem ser utilizados como pivôs de
  investigação.
- `INFORMATION_SCHEMA` foi utilizado como indicador da etapa de
  enumeração do banco de dados.
- A análise deve partir do objetivo investigativo e utilizar as
  evidências do PCAP para validar as hipóteses.