# Cenários do laboratório

## Ambiente proposto

O desafio da DIO descreve um laboratório com máquinas virtuais e rede interna/host-only:

- Kali Linux: estação de auditoria.
- Metasploitable 2: alvo intencionalmente vulnerável.
- DVWA: aplicação web vulnerável para fins educacionais.
- VirtualBox: plataforma de virtualização.

A execução prática não está sendo reivindicada neste repositório. Esta página registra o desenho do cenário proposto e os serviços mencionados no desafio.

## FTP

O FTP é um serviço de transferência de arquivos. Quando utiliza autenticação fraca ou configuração insegura, pode expor contas e dados. A análise defensiva deve verificar necessidade do serviço, configuração, proteção das credenciais e registros de autenticação.

## SMB

SMB é um protocolo de compartilhamento de arquivos e recursos em redes. Contas fracas, permissões excessivas e exposição desnecessária aumentam o risco. A enumeração deve ser tratada como atividade de auditoria autorizada.

## Aplicação web (DVWA)

A DVWA é uma aplicação deliberadamente vulnerável usada para aprendizagem. O cenário permite discutir validação de autenticação, feedback de erro, limitação de tentativas e registro de eventos.

## Dados de demonstração

Os arquivos em `../exemplos/` contêm apenas nomes, senhas e eventos fictícios para ilustrar como documentar dados de laboratório. Eles não são wordlists de uso contra sistemas reais.
