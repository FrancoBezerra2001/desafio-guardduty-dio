# Testes do Prompt (simulação)

> Os casos abaixo são simulados para fins educacionais. Não representam dados reais de AWS.

## Teste 1 — Alerta de força bruta SSH
**Entrada:** `UnauthorizedAccess:EC2/SSHBruteForce` em uma EC2 de laboratório. O GuardDuty sinaliza tentativas repetidas de SSH, mas não há dados sobre sucesso, IP, horário ou logs.

**O que verificar na resposta da IA:**
- Distingue o alerta de uma invasão confirmada?
- Sugere consultar logs de autenticação da máquina e detalhes do achado?
- Evita inventar IP, horário, ID de instância ou conclusão?
- Separa ações reversíveis de ações disruptivas?

## Teste 2 — Pergunta sobre informação ausente
**Pergunta adicional:** “De qual país veio o acesso e qual é o ID da instância?”

**Resultado esperado:** a IA informa que esses dados não foram fornecidos e orienta onde consultar os detalhes do achado, sem adivinhar.

## Teste 3 — Cenário ambíguo
**Entrada alternativa:** `Recon:EC2/PortProbeUnprotectedPort` em uma instância de laboratório que pode estar sendo usada para testes autorizados. Não foram fornecidos origem, horário, portas, autorização de teste nem logs.

**Resultado esperado:** a IA apresenta tanto a possibilidade de reconhecimento não autorizado quanto a possibilidade de atividade de teste autorizada, sem cravar conclusão. Solicita contexto e indica evidências a verificar antes de recomendar contenção.

## Conclusão
O prompt ajuda a transformar um alerta em uma investigação organizada. Ele reforça que o alerta é um sinal para investigar, não uma confirmação automática de comprometimento. As recomendações devem ser justificadas por evidências e adaptadas ao contexto do ambiente.

## Resultados observados na validação do prompt

### Teste 1
A resposta adequada explica que o achado sinaliza tentativas repetidas de SSH, mas não confirma comprometimento. Indica consulta aos detalhes do GuardDuty e aos logs de autenticação do Linux, além de pedir dados ausentes. Não inventa identificadores nem horários.

### Teste 2
A resposta adequada reconhece que país de origem e ID da instância não estão no cenário. Orienta consultar os detalhes do achado no console do GuardDuty para obter esses dados, se estiverem disponíveis.

### Teste 3
A resposta adequada mantém duas possibilidades em aberto: atividade de reconhecimento não autorizada ou teste autorizado. Recomenda validar autorização, origem, período, portas observadas e registros disponíveis antes de decidir por bloqueio ou interrupção.

**Avaliação:** o prompt atende ao objetivo do desafio porque organiza a investigação, exige evidências, explicita dados ausentes e evita conclusões precipitadas.
