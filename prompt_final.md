# Prompt de Investigação — Amazon GuardDuty

Você é um analista de segurança em nuvem e vai me ajudar a investigar um achado do Amazon GuardDuty.

## Dados do achado
- **Tipo:** UnauthorizedAccess:EC2/SSHBruteForce
- **Recurso afetado:** Instância EC2 de laboratório (identificador não informado)
- **Severidade:** Alta (valor numérico não informado)
- **Quando:** Período não informado
- **Descrição:** O GuardDuty detectou tentativas repetidas de acesso SSH. Os dados disponíveis não confirmam se alguma tentativa teve sucesso.

## Leitor e objetivo
Quem vai ler: estudante iniciante de Cybersegurança, com conhecimentos básicos de computação em nuvem.
Objetivo: organizar a investigação, identificar evidências que precisam ser consultadas e recomendar próximos passos seguros.

## Contexto do ambiente
- O recurso é uma instância de laboratório, usada para estudos.
- O impacto de indisponibilidade não foi detalhado.
- Não foram informados usuários autorizados, IPs de origem, regras do Security Group ou controles de autenticação.
- Ainda não foram consultados os logs para verificar se houve login bem-sucedido.

## Estrutura obrigatória da resposta
1. Explique o achado em linguagem simples.
2. Liste hipóteses, da mais provável para a menos provável, deixando claro que são hipóteses.
3. Para cada hipótese, indique evidências que confirmariam ou descartariam e onde consultar (por exemplo, GuardDuty, CloudTrail quando aplicável, logs de autenticação Linux, Security Group e VPC Flow Logs se estiverem habilitados).
4. Sugira contenção, separando ações reversíveis de ações com impacto maior. Antes de recomendar algo que interrompa acesso ou serviço, explique o impacto.
5. Liste o que falta verificar para concluir a investigação.

## Regras
- Use somente os dados fornecidos. Não invente IDs, IPs, horários, nomes, configurações ou resultados de log.
- Separe claramente fatos, hipóteses e recomendações.
- Não conclua que é falso positivo sem evidência que sustente isso.
- Se faltar informação, diga qual é e como obtê-la; não preencha a lacuna com suposições.
- Priorize medidas de baixo risco e reversíveis antes de medidas disruptivas.
- Se precisar de dados essenciais para uma conclusão, pergunte por eles.
- Esta é uma simulação educacional: não execute ações na AWS nem trate o cenário como incidente real.
