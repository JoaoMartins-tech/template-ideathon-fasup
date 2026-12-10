# Template Oficial — Ideathon FASUP (GTI 1º + ADS 3º)

Repositório base de **Landing Page MVP** para a oficina prática do Ideathon FASUP. O objetivo deste template é permitir que equipes mistas (1º período de GTI e 3º período de ADS) publiquem um projeto real, documentado e hospedado no **GitHub Pages** dentro do tempo da oficina.

---

## Como usar este template (Passo a Passo)

1. **Crie o repositório da sua equipe:**
   * No topo desta página, clique no botão verde **"Use this template"** → **"Create a new repository"**.
   * Dê o nome do projeto da sua equipe (ex.: `campus-achados` ou `meu-mvp-fasup`), deixe marcado como **Public** e clique em **Create repository**.
2. **Baixe para o computador do laboratório:**
   * No repositório recém-criado da equipe, clique em **`<> Code`**, copie a URL HTTPS e execute no terminal do VS Code:
     ```bash
     git clone [https://github.com/SEU-USUARIO/NOME-DO-REPOSITORIO.git](https://github.com/SEU-USUARIO/NOME-DO-REPOSITORIO.git)
     ```
3. **Personalize com os dados da equipe:**
   * Abra o projeto no VS Code e procure pelos comentários `<!-- TROQUE AQUI -->` (no HTML) e `// TROQUE AQUI` (no JavaScript).
   * Preencha cada seção usando o **Tech Project Canvas** que vocês montaram no Google Docs.
4. **Substitua este arquivo (`README.md`):**
   * Ao finalizar a página, apague estas instruções de uso e cole aqui o **Markdown do Tech Project Canvas** da sua equipe (que está no Google Docs) para que o repositório fique com a documentação oficial do projeto.
5. **Ative o GitHub Pages:**
   * No GitHub, acesse **Settings** → **Pages**.
   * Em **Branch**, selecione `main` e a pasta `/ (root)`, depois clique em **Save**.
   * Aguarde cerca de 1 minuto e atualize a página para pegar o link público do seu site.

---

## Estrutura de Arquivos do Projeto

```text
├── index.html   # Estrutura da Landing Page (textos, seções e links)
├── style.css    # Visual, cores, espaçamentos e responsividade
├── script.js    # Controle do carrossel de imagens e descrições do Excalidraw
└── img/         # Pasta onde ficam todas as imagens do projeto
    ├── 01-casos-uso.png
    ├── 02-logica-if-else.png
    ├── 03-banco-dados.png
    ├── 04-laco-repeticao.png
    ├── 05-lgpd.png
    └── equipe.jpg
