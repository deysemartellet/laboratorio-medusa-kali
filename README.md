# Laboratório de Auditoria de Autenticação com Kali Linux

Projeto educacional desenvolvido a partir do desafio da DIO sobre simulação de ataques de força bruta com Medusa e Kali Linux.

O objetivo é documentar conceitos de reconhecimento de serviços, ataques contra autenticação e, principalmente, medidas de prevenção e detecção.

> **Transparência:** este repositório contém documentação didática e dados sintéticos. Os exemplos identificados como *simulados* não representam uma execução real do Kali Linux, do Nmap ou do Medusa.

## Objetivos

- Compreender os conceitos de força bruta, password spraying e credential stuffing.
- Conhecer o papel do Nmap no reconhecimento de hosts, portas e serviços.
- Entender a finalidade do Medusa em auditorias autorizadas.
- Estudar cenários envolvendo FTP, SMB e aplicações web.
- Identificar sinais de tentativas suspeitas de autenticação.
- Registrar recomendações de mitigação.

## Escopo do laboratório

O desafio propõe um ambiente controlado com máquinas virtuais, como Kali Linux e Metasploitable 2, além de uma aplicação vulnerável como DVWA. A topologia e os resultados deste repositório são descritos de forma didática; não há alegação de que as VMs tenham sido executadas nesta entrega.

## Conteúdo

| Arquivo | Descrição |
|---|---|
| [Conceitos e ferramentas](docs/conceitos-e-ferramentas.md) | Nmap, Medusa e tipos de ataques |
| [Cenários do laboratório](docs/cenarios-do-laboratorio.md) | FTP, SMB e aplicação web |
| [Análise defensiva](docs/analise-defensiva.md) | Indicadores, investigação e mitigação |
| [Dados sintéticos](exemplos/) | Exemplos fictícios para leitura e documentação |

## Estrutura

```text
laboratorio-medusa-kali/
├── README.md
├── docs/
│   ├── conceitos-e-ferramentas.md
│   ├── cenarios-do-laboratorio.md
│   └── analise-defensiva.md
├── exemplos/
│   ├── user.txt
│   ├── password.txt
│   └── eventos-simulados.txt
└── imagens/
    └── kali-linux-simulacao.png
```

## Aviso de uso

Todo teste de segurança deve ocorrer em sistemas próprios ou com autorização explícita, preferencialmente em uma rede isolada. Não utilize listas de credenciais ou ferramentas de auditoria contra serviços de terceiros.

## Aprendizados

O foco deste projeto é relacionar o funcionamento de ferramentas de auditoria com os riscos de autenticação e com os controles que ajudam equipes de segurança, especialmente Blue Team e SOC, a detectar e reduzir esses riscos.
