# Auditoria & Fronteira — IA na Gestão de Projetos

Aplicação web interativa (100% client-side, sem backend e sem API paga) que transforma os conceitos de três credenciais de IA generativa do PMI® em duas ferramentas práticas de pensamento crítico e governança:

- **Demo ao vivo:** https://labarboza14.github.io/auditoria-fronteira-ia-pm/

## Por que este projeto existe

Em vez de criar mais uma "biblioteca de prompts" ou um chatbot dependente de chaves de API que expiram ou mudam de modelo, este case foca no elo mais crítico da adoção de IA em projetos: **revisão humana, governança e critério para decidir quando não automatizar**.

O projeto sintetiza aprendizados concluídos nas três credenciais:
- *Generative AI Overview for Project Managers* (PMI®)
- *Practical Application of Generative AI for Project Managers* (PMI®)
- *PMI® Fundamentals: Seven Patterns of AI Projects*

## O que tem na aplicação

### 1. Teste seu olhar (Auditoria Humana)
Seis cenários inspirados em exemplos ilustrativos de entregáveis de gestão de projetos (EVM, User Story, Matriz Poder/Interesse, Caminho Crítico, RTM/Scope Creep e Diagrama de Ishikawa). A pessoa escolhe entre aprovar ou segurar a saída fluida da IA, vê o erro escondido, o conceito PMI® associado e copia um prompt revisado.

![Aba 1 — Teste seu olhar](assets/preview-teste-olhar.png)

### 2. Classifique sua tarefa (Radar da Fronteira Irregular)
Triagem objetiva em 6 perguntas com travas automáticas de LGPD, reversibilidade e dimensão humana. Devolve a classificação em uma matriz visual 2×2 (*delegável com revisão leve*, *co-criação human-in-the-loop* ou *exclusivamente humana*), conecta ao pilar do Triângulo de Talentos e gera um cartão copiável em Markdown.

![Aba 2 — Classifique sua tarefa](assets/preview-classifique-tarefa.png)

## Decisões técnicas e de governança

- **Zero backend e zero chaves de API:** HTML, CSS e JavaScript puros em um único arquivo `index.html`, fácil de hospedar, auditar e manter no ar sem custo.
- **Privacidade por padrão:** nenhum dado digitado ou selecionado é enviado para servidores externos ou armazenado em banco de dados.
- **Auditabilidade:** todo o critério de classificação e revisão está transparente no próprio código-fonte.

## Como executar localmente

Abra o arquivo `index.html` diretamente no navegador — não há instalação de pacotes nem etapa de build.

## Nota de transparência e atribuição

Este é um projeto independente de estudo e portfólio, **sem afiliação, patrocínio ou endosso oficial do Project Management Institute (PMI®)**. Os cenários da Aba 1 foram adaptados com finalidade educativa para reforçar a premissa central destacada pelo próprio material de apoio do PMI®: exemplos gerados por IA são ilustrativos, e cabe ao gerente de projetos revisar os resultados, ajustar prompts e manter supervisão contínua.


