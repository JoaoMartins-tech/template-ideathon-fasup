# Nome do Projeto: [Escreva aqui o nome do projeto]
> **[Escreva aqui a proposta de valor em 1 frase — Ex: Recupere objetos perdidos no campus]**

---

## Equipe — Ideathon FASUP (GTI 1º + ADS 3º)
- **Integrante 1 (Curso/Período):** Nome Completo — [LinkedIn](url) | [GitHub](url)
- **Integrante 2 (Curso/Período):** Nome Completo — [LinkedIn](url) | [GitHub](url)
- **Integrante 3 (Curso/Período):** Nome Completo — [LinkedIn](url) | [GitHub](url)
- **Integrante 4 (Curso/Período):** Nome Completo — [LinkedIn](url) | [GitHub](url)
- **Integrante 5 (Opcional):** Nome Completo — [LinkedIn](url) | [GitHub](url)

---

## 1. Problema e Solução
- **Problema Real (A dor do dia a dia):** [Descreva em 1 ou 2 frases o problema que vocês observaram]
- **Solução Proposta (O nosso MVP):** [Explique o que o sistema faz para resolver esse problema]
- **Público-Alvo:** [Quem vai usar o sistema?]

---

## 2. Dois Casos de Uso Principais
- **Caso de Uso 01 (Ação principal):** [Ex: Cadastrar item encontrado no campus]
- **Caso de Uso 02 (Consulta/Ação secundária):** [Ex: Buscar e reivindicar objeto perdido]

---

## 3. Lógica do Sistema
- **Regra de Decisão (`if / else`):**
  - **Se (if):** [Condição] → [Ação do sistema]
  - **Senão (else):** [Alternativa do sistema]
- **Laço de Repetição (`for / while`):**
  - [Explique o que o sistema percorre item por item — Ex: Para cada registro salvo no banco, exibe um card na tela até percorrer toda a lista]

---

## 4. Banco de Dados e LGPD
- **Quais dados serão salvos no banco?**
  - **Tabela Usuário:** [Ex: `id_usuario`, `nome_usuario`, `matricula`, `contato` — apenas o mínimo necessário, sem CPF ou dados sensíveis]
  - **Tabela Item:** [Ex: `id_item`, `nome_item`, `descricao`, `local_encontrado`, `data_recebimento`]
- **LGPD na Prática:**
  - **Minimização:** [Por que esses dados são indispensáveis e quais dados sensíveis foram evitados?]
  - **Consentimento:** [Como o usuário autoriza o uso na tela? Ex: *Checkbox obrigatório explicando a finalidade antes de salvar*]
  - **Descarte:** [Quando os dados pessoais são excluídos ou anonimizados? Ex: *Após a entrega/conclusão do atendimento*]

---

## 5. Entrega e Vitrine (GitHub Pages)
- **Link da Landing Page no ar:** [Acesse aqui](https://seu-usuario.github.io/nome-do-repositorio/)
- **Como a página representa o MVP:**
  - Exibe a proposta de valor principal no topo (*Hero*).
  - Apresenta os **2 casos de uso**, o **carrossel de fluxo (Excalidraw)** e uma vitrine estática simulando os cards gerados pelo laço de repetição.
  - Inclui o aviso transparente de **LGPD** e a seção da equipe.

---

## Tecnologias Utilizadas
- HTML5 & CSS3 (Landing Page)
- JavaScript (Carrossel dinâmico do Excalidraw)
- Git & GitHub / GitHub Pages (Versionamento e Hospedagem)
- Modelagem Relacional (SQL) & Lógica de Programação

---

## Boas Práticas Aplicadas pela Equipe
- **Organização de Arquivos e Imagens:** Nomes sem espaços ou acentos (ex.: `01-casos-uso.png`, `equipe.jpg`) salvos dentro da pasta `img/`, evitando caminhos locais do computador que quebram no GitHub Pages.
- **Git e Commits Claros:** Commits pequenos e frequentes com mensagens descritivas (ex.: `feat: atualiza textos do hero`, `fix: corrige link do repositorio`, `docs: preenche README do projeto`).
- **Código Limpo (HTML/CSS/JS):** Alteração cuidadosa apenas nos trechos indicados (`TROQUE AQUI`), preservando tags de abertura/fechamento no HTML e aspas/vírgulas nos objetos do `script.js`.
- **LGPD e Segurança:** Uso exclusivo de dados fictícios ou mínimos na vitrine e no banco de dados, sem expor CPF, senhas ou contatos pessoais reais em repositórios públicos.
