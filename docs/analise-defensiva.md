# Análise defensiva

## Sinais que merecem investigação

- Várias falhas de autenticação em curto intervalo.
- Tentativas distribuídas entre muitas contas a partir de uma mesma origem.
- Tentativas em contas inexistentes ou desativadas.
- Acesso em horários ou locais incomuns, quando comparados ao padrão esperado.
- Uma autenticação bem-sucedida após uma sequência de falhas.

Um único evento não confirma um ataque. A análise deve correlacionar usuário, origem, serviço, horário, volume e contexto.

## Perguntas para a investigação

1. Quais contas foram afetadas?
2. As tentativas vieram da mesma origem ou de origens diferentes?
3. Houve autenticação bem-sucedida depois das falhas?
4. O comportamento afetou FTP, SMB, aplicação web ou mais de um serviço?
5. Há atividade semelhante em outros registros?

## Medidas de mitigação

- Habilitar MFA sempre que possível.
- Aplicar políticas de senha fortes e bloquear senhas conhecidas como comprometidas.
- Implementar limitação de tentativas e controles contra automação.
- Configurar bloqueio ou atraso progressivo com cuidado para evitar negação de serviço contra usuários legítimos.
- Desabilitar serviços desnecessários e restringir exposição de rede.
- Revisar permissões e contas antigas.
- Centralizar e monitorar logs de autenticação.
- Criar alertas para padrões anormais de falha e sucesso.

## Perspectiva SOC

O papel do analista é validar o alerta, reunir evidências, determinar o escopo, avaliar possível comprometimento e registrar as ações tomadas. A resposta deve seguir os procedimentos da organização e preservar os registros relevantes.
