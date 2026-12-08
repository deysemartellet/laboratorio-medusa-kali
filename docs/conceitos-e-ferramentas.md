# Conceitos e ferramentas

## Nmap

O Nmap é uma ferramenta de reconhecimento de rede. Em uma auditoria autorizada, pode ajudar a identificar hosts ativos, portas acessíveis e serviços expostos. A interpretação deve considerar o escopo autorizado e o contexto do ambiente.

Neste projeto, o Nmap é apresentado conceitualmente. Não são atribuídas saídas de comandos a uma execução real.

## Medusa

Medusa é uma ferramenta de auditoria de autenticação que pode testar a resistência de serviços a tentativas de login em ambientes autorizados. Seu uso deve ser restrito a laboratórios próprios ou explicitamente autorizados.

## Tipos de ataques relacionados

- **Força bruta (brute force):** tentativa sistemática de combinações de credenciais.
- **Password spraying:** tentativa de uma senha comum contra várias contas, evitando concentrar muitas tentativas em uma única conta.
- **Credential stuffing:** teste de pares usuário/senha obtidos de vazamentos anteriores em outros serviços.
- **Enumeração de usuários:** identificação de contas válidas a partir de diferenças nas respostas de um serviço.

## Diferenças importantes

Força bruta e password spraying não são sinônimos. A primeira costuma concentrar várias tentativas em uma conta ou conjunto de credenciais; o segundo distribui tentativas entre várias contas. Credential stuffing, por sua vez, reutiliza pares de credenciais previamente expostos.
