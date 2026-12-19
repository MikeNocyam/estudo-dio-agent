# 🛡️ DIO Agent — Security Mentor

![DIO Agent Security Mentor](images/capa.png)

> Especialização do DIO Agent para análise de vulnerabilidades, avaliação de riscos e orientação de correções em cibersegurança.

## 📌 Sobre o projeto

Este projeto foi desenvolvido como parte de um desafio prático da DIO, com o objetivo de especializar o DIO Agent para atuar como um mentor de cibersegurança.

A proposta consiste em adicionar conhecimentos e instruções específicas ao agente por meio de arquivos Markdown, sem realizar treinamento ou alteração dos parâmetros de um modelo de Inteligência Artificial.

A especialização permite que o agente analise cenários de segurança de maneira estruturada, compreenda o contexto antes de sugerir soluções, identifique vulnerabilidades e oriente medidas de correção.

## 🎯 Objetivos

- Especializar o DIO Agent em cibersegurança;
- Desenvolver uma skill de análise de vulnerabilidades;
- Ensinar conceitos fundamentais de segurança da informação;
- Avaliar impacto, probabilidade e severidade de riscos;
- Orientar correções de maneira didática;
- Validar se as vulnerabilidades foram corrigidas;
- Aplicar conceitos de AppSec e desenvolvimento seguro.

## 🧠 Especialização desenvolvida

O agente foi adaptado para atuar como um mentor de segurança defensiva.

Em vez de apresentar respostas imediatas, sua abordagem deve seguir estas etapas:

1. **Contextualização:** compreender o sistema, ambiente e objetivo da análise.
2. **Identificação:** reconhecer possíveis vulnerabilidades.
3. **Avaliação:** analisar impacto, probabilidade e severidade.
4. **Correção:** apresentar recomendações de segurança.
5. **Validação:** verificar se as medidas corretivas resolveram o problema.

## 🧩 Arquivos criados e modificados

| Arquivo | Alteração | Finalidade |
|---|---|---|
| `skills/vulnerability-analysis/SKILL.md` | Criado | Define o processo de análise de vulnerabilidades |
| `skills/vulnerability-analysis/README.md` | Criado | Documenta a nova habilidade |
| `agent/knowledge/security-basics.md` | Criado | Reúne conceitos fundamentais de segurança |
| `agent/persona.md` | Modificado | Adiciona a especialização em cibersegurança |
| `AGENTS.md` | Modificado | Registra a nova skill e o conhecimento |
| `skills/README.md` | Modificado | Documenta a nova habilidade para usuários |

## 📚 Base de conhecimento

O arquivo `security-basics.md` reúne os seguintes conceitos:

- Vulnerabilidade;
- Ameaça;
- Risco;
- Confidencialidade;
- Integridade;
- Disponibilidade;
- Boas práticas de segurança da informação.

A tríade CID é utilizada para compreender os principais pilares da proteção de informações.

## 🔍 Análise de vulnerabilidades

A nova skill deverá produzir análises organizadas com os seguintes campos:

| Critério | Descrição |
|---|---|
| Vulnerabilidade | Problema identificado |
| Impacto | Possíveis consequências |
| Probabilidade | Possibilidade de ocorrência |
| Severidade | Classificação do risco |
| Evidências | Informações que sustentam a análise |
| Correção | Medidas recomendadas |
| Validação | Verificação após a correção |

Quando não houver informações suficientes, o agente deverá solicitar contexto adicional em vez de inventar conclusões.

## 🧪 Testes realizados

### Teste 1 — SQL Injection

Objetivo: analisar um exemplo educacional de aplicação Python que utiliza consultas SQL construídas de maneira insegura.

**Resultados:** [PREENCHER APÓS O TESTE]

**Evidência:**

![Análise de SQL Injection](images/sql-injection.png)

### Teste 2 — Código corrigido

Objetivo: utilizar consultas parametrizadas e solicitar uma nova análise para verificar a correção da vulnerabilidade.

**Resultados:** [PREENCHER APÓS O TESTE]

**Evidência:**

![Validação da correção](images/codigo-corrigido.png)

### Teste 3 — Análise de contexto

Objetivo: verificar se o agente solicita informações antes de recomendar medidas de segurança para um servidor Ubuntu de laboratório.

**Resultados:** [PREENCHER APÓS O TESTE]

**Evidência:**

![Perguntas de contexto do agente](images/analise-contexto.png)

## ⭐ Melhoria escolhida

Como melhoria adicional, a proposta é padronizar os relatórios de análise de vulnerabilidades.

Com isso, diferentes cenários poderão ser avaliados utilizando os mesmos critérios, facilitando a identificação e a priorização de riscos.

A classificação deverá considerar as informações disponíveis, evitando conclusões sem evidências suficientes.

## 🛠️ Tecnologias e ferramentas

- Python — aplicação de laboratório;
- DIO Agent — agente de Inteligência Artificial;
- Hermes — ambiente de execução do agente;
- Visual Studio Code — edição e organização dos arquivos;
- Git e GitHub — versionamento e documentação;
- MITRE ATT&CK — referência para classificação de técnicas relevantes.

## 🚀 Como executar

1. Instalar o ambiente de execução escolhido;
2. Baixar ou clonar o repositório;
3. Abrir a pasta do projeto no ambiente compatível;
4. Iniciar o agente conforme a documentação oficial do harness;
5. Conversar com o agente e solicitar uma análise de segurança.

**Observação:** os comandos específicos de instalação e execução serão documentados após a configuração e validação do ambiente.

## 🔐 Segurança e responsabilidade

Este projeto possui finalidade exclusivamente educacional e defensiva.

Os testes devem ser realizados apenas em códigos próprios e ambientes de laboratório controlados, com autorização.

O objetivo é compreender vulnerabilidades, aprender a corrigi-las e desenvolver boas práticas de segurança da informação.

## 📖 Referências

- [Repositório oficial DIO Agent](https://github.com/digitalinnovationone/dio-agent)
- [Documentação do Hermes](https://hermes-agent.nousresearch.com/docs)
- [MITRE ATT&CK](https://attack.mitre.org/)
- [OWASP](https://owasp.org/)
- [Python — Documentação Oficial](https://docs.python.org/3/)
- [GitHub Docs](https://docs.github.com/)

## 🏁 Conclusão

Este projeto representa uma oportunidade de explorar a aplicação da Inteligência Artificial na área de cibersegurança.

A especialização do DIO Agent demonstra como arquivos de conhecimento, instruções e habilidades podem modificar a maneira como um agente interpreta problemas e orienta seus usuários.

Mais do que identificar vulnerabilidades, a proposta é desenvolver um agente que incentive o pensamento crítico, a análise de riscos e a adoção de práticas seguras.

**Segurança começa com conhecimento. Evoluir é aprender a proteger!** 🔐

---

Desenvolvido como projeto educacional para o desafio da DIO.

Autor: MikeNocyam

Formação: Cibersegurança — DIO
