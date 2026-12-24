---
slug: pt-br/real-world-development/cli
title: "GitHub Copilot CLI"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

O **[GitHub Copilot CLI](https://docs.github.com/copilot/concepts/agents/about-copilot-cli)** leva o GitHub Copilot ao terminal como um assistente de programação baseado em agentes. Ele explora bases de código, gera código, executa comandos e se conecta a ferramentas externas — tudo pela linha de comando, para que você mantenha o foco sem alternar para um editor gráfico.

Ao longo destas lições, você instalará e autenticará o Copilot CLI e fornecerá contexto do projeto com instruções personalizadas antes de usar o modo Plan para gerar um recurso de forma deliberada. Você conectará o servidor MCP do Playwright para testar o recurso em um navegador real e, em seguida, ampliará o Copilot com skills de agente reutilizáveis e agentes personalizados. Por fim, explorará comandos de barra para gerenciar contexto, modelos e compartilhamento, e concluirá revisando o que criou. Você também pode seguir uma [série opcional de três módulos sobre o GitHub Copilot CLI e o Foundry][foundry] para preparar um modelo, criar e implantar um agente hospedado e integrá-lo ao site.

## Lições

| Lição | Tópico | Descrição |
|----------|-------|-------------|
| [0. Pré-requisitos][ex0] | Configuração | Crie seu repositório e codespace |
| [1. Instalar o Copilot CLI][ex1] | Instalação | Instale e autentique o Copilot CLI |
| [2. Adicionar avaliações por estrelas][ex2] | Primeira alteração | Exiba a avaliação existente nos cards de jogos e integre seu primeiro pull request |
| [3. Modos de agente][ex3] | Modos de agente | Use Plan para definir a abordagem e Autopilot para implementar a filtragem |
| [4. Instruções personalizadas][ex4] | Contexto | Adicione uma instrução e veja como o Copilot CLI a segue |
| [5. Skills de agente][ex5] | Verificações repetíveis | Personalize a skill `quality-checks` e use-a para validar a filtragem |
| [6. Validar com o MCP do Playwright][ex6] | Ferramentas externas | Adicione o servidor MCP do Playwright e teste o recurso em um navegador |
| [7. Criar e usar um agente de QA][ex7] | Agentes | Crie um agente de QA reutilizável que combine instruções, skills e MCP |
| [8. Criar e integrar o PR do recurso][ex8] | Revisão e merge | Revise a filtragem e use o Agent Merge para gerenciar o PR |
| [9. Comandos de barra e ferramentas da CLI][ex9] | Recursos da CLI | Explore contexto, modelos, compartilhamento e delegação opcional ao agente de nuvem |
| [10. Encerramento e próximos passos][ex10] | Resumo | Revise os conceitos principais e os próximos passos |
| [Opcional: Incorporar o Foundry][foundry] | Agentes hospedados | Prepare um modelo, crie e implante um Backer Concierge baseado no catálogo e conecte-o ao site |

## Pré-requisitos

Antes de participar deste workshop, verifique se você tem:

- [ ] Uma conta do GitHub com um plano ativo **Copilot Student, Pro, Pro+, Business ou Enterprise**
- [ ] Familiaridade básica com operações de terminal e linha de comando
- [ ] O Git instalado e configurado

> [!TIP]
> Não tem um plano pago? Estudantes verificados podem obter o GitHub Copilot gratuitamente por meio do [GitHub Education][callout-student-plan-education]. O plano **Copilot Student** inclui os recursos de agente, MCP, revisão de código e Copilot CLI usados neste workshop, então você pode concluir todos os percursos com esse plano.

> [!NOTE]
> Se você usa o Copilot Business ou o Copilot Enterprise, verifique se o administrador habilitou o Copilot CLI.

## Começar

[**Comece pela Lição 0: Pré-requisitos →**][ex0]

[ex0]: 0-prerequisites/
[ex1]: 1-install-copilot-cli/
[ex2]: 2-add-star-rating/
[ex3]: 3-agent-modes/
[ex4]: 4-custom-instructions/
[ex5]: 5-agent-skills/
[ex6]: 6-mcp-playwright/
[ex7]: 7-qa-agent/
[ex8]: 8-create-pull-request/
[ex9]: 9-cli-power-tools/
[ex10]: 10-review/
[foundry]: 8-foundry-agent/
[callout-student-plan-education]: https://github.com/education/students
