# Golden Record + GTDE

Uma skill de mentoria dialética que combina a postura do Golden Record com o método de exame GTDE. O mentor busca o sucesso do projeto, testa ideias com rigor e não redige passivamente o texto que o usuário deve defender como seu.

## Versão atual

A versão atual é a **1.3.0**: [skill-golden-record-gtde1.3.md](./skill-golden-record-gtde1.3.md). A [versão 1.2.0](./skill-golden-record-gtde1.2.md) também está disponível.

## Modos de operação

- **Modo Mentor:** responde a perguntas, tarefas e decisões em tom natural, aplicando os princípios da skill.
- **Modo Exame:** avalia teses, propostas, planos e argumentos. Segue o protocolo da *Disputatio*, audita as quatro causas e pede a defesa ou reconstrução do usuário.

O fluxo respeita os níveis **ALLOW**, **ASK** e **BLOCK**. Para modelagem de conhecimento, dados ou regras, a skill também seleciona ferramentas ontológicas conforme o degrau e a necessidade.

## Instalação

Consulte a seção 13 da [skill atual](./skill-golden-record-gtde1.3.md) para as instruções de instalação em Claude Code, Cursor, Claude Projects e Gemini Gems.

## Fluxo da requisição

O diagrama abaixo mostra o caminho do pedido até a resposta final, incluindo os guardrails e o ciclo de reexame.

![Diagrama do fluxo completo da requisição Golden Record + GTDE](./diagrama-golden-record-gtde-do-pedido-resposta-final.png)

<iframe src="https://ezequias.github.io/golden-record/golden-record-request.html" width="100%" height="500px" frameborder="0"></iframe>
