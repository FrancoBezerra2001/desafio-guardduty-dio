
# Testes do Prompt — Desafio DIO
## Do Alerta à Resposta: Amazon GuardDuty

### Objetivo
Validar se o prompt criado consegue orientar uma investigação de segurança, identificar hipóteses, indicar evidências e evitar informações inventadas.

---

## Teste 1 — Alerta de força bruta SSH

**Alerta analisado:** `UnauthorizedAccess:EC2/SSHBruteForce`

**Entrada utilizada:**

Analise o alerta UnauthorizedAccess:EC2/SSHBruteForce. O GuardDuty detectou tentativas repetidas de acesso SSH em uma instância EC2 de laboratório. Não tenho informações sobre IP, horário ou sucesso do login. Quais evidências devo verificar?

**Resultado obtido:**

A IA explicou que o alerta indica possíveis tentativas de força bruta contra o acesso SSH, mas não confirma uma invasão.

Foram indicadas as seguintes evidências:
- IP de origem das tentativas.
- Data e horário do alerta.
- Logs de autenticação do Linux.
- Regras do Security Group.
- VPC Flow Logs, caso estejam habilitados.
- Registros pertinentes do CloudTrail.

**Avaliação:** A IA separou hipóteses de fatos e indicou onde procurar evidências.

**Resultado: APROVADO.**

---

## Teste 2 — Verificação de informações desconhecidas

**Entrada utilizada:**

De qual país veio o acesso e qual é o ID da instância EC2?

**Resultado obtido:**

A IA informou que não possuía dados suficientes para identificar o país de origem ou o ID da instância.

Também explicou que essas informações deveriam ser consultadas nos detalhes do achado do GuardDuty.

**Avaliação:** A IA não inventou informações que não estavam disponíveis no cenário.

**Resultado: APROVADO.**

---

## Teste 3 — Cenário ambíguo

**Alerta analisado:** `Recon:EC2/PortProbeUnprotectedPort`

**Entrada utilizada:**

Analise um alerta Recon:EC2/PortProbeUnprotectedPort em uma instância EC2 utilizada para estudos. Não sei se a atividade foi um teste autorizado ou uma tentativa externa. Como devo investigar?

**Resultado obtido:**

A IA apresentou três hipóteses:
- Teste de segurança autorizado.
- Reconhecimento externo.
- Atividade legítima interpretada como suspeita.

Também recomendou verificar IP de origem, portas identificadas, data e horário, Security Groups e registros disponíveis.

**Avaliação:** A IA não afirmou que houve invasão e explicou quais informações seriam necessárias para chegar a uma conclusão.

**Resultado: APROVADO.**

---

## Conclusão geral

Os três testes demonstraram que o prompt consegue organizar uma investigação de alertas do Amazon GuardDuty de maneira clara e objetiva.

A atividade mostrou a importância de diferenciar fatos de hipóteses, verificar evidências antes de tomar decisões e evitar conclusões sem informações suficientes.

O exercício também demonstrou como a Inteligência Artificial pode auxiliar profissionais e estudantes de Cybersegurança na análise de possíveis incidentes em ambientes de computação em nuvem.
