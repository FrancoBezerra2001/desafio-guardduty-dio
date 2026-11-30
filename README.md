# Desafio DIO — Do Alerta à Resposta

## Objetivo
Criar um prompt que ajude um estudante iniciante a investigar um alerta do Amazon GuardDuty, separando fatos, hipóteses, evidências e recomendações.

## Cenário de laboratório
Foi escolhido, para simulação, o achado `UnauthorizedAccess:EC2/SSHBruteForce`, relacionado a tentativas repetidas de acesso SSH a uma instância EC2 de laboratório. Não são usados dados reais nem é necessário acessar uma conta AWS.

## Arquivos do projeto
- `prompt_final.md` — prompt pronto para copiar e usar em uma IA.
- `testes.md` — três testes de validação e resultados esperados.

## Como usar
1. Abra `prompt_final.md`.
2. Copie o prompt e cole em uma IA.
3. Leia a análise e confira se a IA respeitou os limites e não inventou informações.
4. Faça os três testes descritos em `testes.md`.
5. Se for publicar no GitHub, crie um repositório público e envie estes arquivos.

## Aprendizado
Um alerta do GuardDuty não significa, sozinho, que houve invasão. É importante investigar as evidências antes de tomar medidas. Um prompt bem escrito ajuda a manter a análise organizada, reduz suposições e orienta decisões de resposta mais seguras.

> Projeto educacional com dados fictícios. Nenhuma ação foi executada em AWS.
