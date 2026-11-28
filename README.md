# ⏱️ Timesheet — controle de horas para equipes de engenharia

App web (e em breve iPhone) para uma equipe de projetos registrar as horas trabalhadas, acompanhar o consumo de cada
projeto e aprovar os lançamentos. Nasceu de um problema real que vejo no trabalho: em uma área de **engenharia de
automação industrial**, as horas eram controladas em planilhas soltas e ninguém sabia, a tempo, quando um projeto
estava estourando.

> 🔒 **Este repositório é uma vitrine.** O código-fonte é privado (o app está em teste com uma equipe real).
> Todas as imagens abaixo usam **dados fictícios**.

![Flutter](https://img.shields.io/badge/Flutter_Web-02569B?style=flat-square&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Render](https://img.shields.io/badge/Render-46E3B7?style=flat-square&logo=render&logoColor=black)

---

## 📸 Telas

**Acompanhamento da equipe** — grade dia a dia por pessoa e projeto, colorida pelo consumo das horas e pelo prazo
![Acompanhamento da equipe](screenshots/gestao.jpg)

**Aprovação** — o gestor aprova ou rejeita os lançamentos em lote
![Aprovação](screenshots/aprovacao.jpg)

<table>
<tr>
<td width="50%"><b>Projetos</b> — horas previstas × realizadas, com alerta de estouro<br><img src="screenshots/projetos.jpg" alt="Projetos"></td>
<td width="50%"><b>Relatórios</b> — por projeto, atividade e pessoa, com exportação CSV<br><img src="screenshots/relatorios.jpg" alt="Relatórios"></td>
</tr>
<tr>
<td width="50%"><b>Apontamento</b> — início, fim e intervalo, ou cronômetro<br><img src="screenshots/apontamento.jpg" alt="Apontamento"></td>
<td width="50%"><b>Login</b><br><img src="screenshots/login.jpg" alt="Login"></td>
</tr>
</table>

## ✨ O que o app faz

- **Apontamento de horas** por início/fim/intervalo ou por **cronômetro** (com pausa), guardado no servidor.
- **Fluxo de aprovação**: lançamentos enviados → aprovados/rejeitados pelo gestor; corrigir um aprovado exige
  justificativa, para manter a rastreabilidade.
- **Orçamento por projeto e por pessoa**: cores de alerta (≤70% verde, até 90% amarelo, acima vermelho, estourado
  roxo) combinadas com o prazo.
- **Workload e capacidade**: calculadora de prazo em dias úteis (com folga e ausências) e ocupação da equipe nas
  próximas 4 semanas.
- **Avisos de prazo por e-mail**, enviados todo dia por uma tarefa agendada.
- **Relatórios** por projeto, atividade e funcionário (faturável × não faturável) com exportação CSV.
- **Perfis de acesso** (colaborador, gestor, desenvolvedor), troca de senha obrigatória no primeiro acesso, sessão de 30 dias.
- **Fórum interno** para relatos de erro e sugestões, com prints e comentários.
- **Cópia de segurança** completa do banco em ZIP e **importação** de projetos/catálogo SAP por CSV.

## 🏗️ Arquitetura

```mermaid
flowchart LR
    U[Navegador / iPhone] --> A[App Flutter<br/>GitHub Pages]
    A -- HTTPS / JSON --> B[API FastAPI<br/>Render]
    B --> D[(PostgreSQL<br/>Neon)]
    B --> M[E-mail<br/>Brevo]
    G[GitHub Actions] -- deploy --> A
    G -- avisos diários --> B
```

| Camada | Escolhas |
|---|---|
| **Front-end** | Flutter Web (Material 3 Expressive), uma base de código para web e iOS; interop JS moderno (`package:web`), compatível com Wasm |
| **Back-end** | FastAPI; **toda regra de negócio fica na API**, o app só calcula o que mostra enquanto a pessoa digita |
| **Banco** | Mesmo SQL em SQLite (local) e PostgreSQL (produção); migrações que só acrescentam colunas, nunca apagam dados |
| **CI/CD** | GitHub Actions compila o app e publica no GitHub Pages a cada push; a API faz auto-deploy no Render |
| **Rotinas** | Workflows agendados: aviso de prazo diário por e-mail e "keep-alive" no horário comercial |
| **Qualidade** | **150+ testes automatizados** (pytest na API, testes de widget no Flutter), rodando também contra PostgreSQL |

## 📈 Em números

- **74+ commits** em ~1 mês (out–nov/2026), **32 versões** entregues a partir do retorno dos usuários.
- Em teste com uma equipe real de projetistas; melhorias pedidas pelo fórum dentro do app.

## 🤖 Sobre o desenvolvimento

O app foi desenvolvido por mim com assistência de IA (**Claude Code**): eu levantei os requisitos com a equipe,
tomei as decisões de produto e de arquitetura e revisei e testei cada entrega; a IA acelerou a escrita do código.

## 👤 Autor

**Carlos Henrique Bresio** — Documentation Analyst migrando para desenvolvimento ·
[LinkedIn](https://www.linkedin.com/in/carlos-henrique-bresio-8a7057191/) ·
[Portfólio](https://ocarloshenriqueb.github.io/Meu-Portifolio/)

© 2026 Carlos Henrique Bresio. Todos os direitos reservados. As imagens deste repositório não podem ser reutilizadas sem autorização.
