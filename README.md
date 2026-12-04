# Olá, eu sou o João Pedro! 👋

![Profile Views](https://komarev.com/ghpvc/?username=vieiratq&color=blue)

**Desenvolvedor back-end 💻 · Analista de Sistemas e Automações na [Huribi Contadores Associados](https://github.com/HURIBI-CONTADORES-ASSOCIADOS)**
🎓 Estudante de Engenharia de Software (Uninter)

Desenvolvo sistemas internos, APIs e automações para o setor contábil e fiscal: integrações com SERPRO, e-CAC, Onvio, Domínio e Microsoft 365, além de filas de processamento, infraestrutura com Docker e soluções com IA.

---

### 💼 Experiência em destaque

#### 🏢 Sistema Huribi — plataforma fiscal interna *(código privado da empresa)*

Sistema usado pela equipe do escritório para automatizar rotinas fiscais e administrativas das empresas clientes.

**Domínio e integrações**
- Integração com a API **Integra Contador (SERPRO)** e com o **e-CAC**, usando autenticação por certificado digital A1 (PKCS#12): situação fiscal (SITFIS), DCTFWeb (conferência, assinatura e transmissão), emissão de guias DARF e FGTS e certidões negativas.
- Processamento de XML fiscal, geração de PDFs (ReportLab/pypdf) e planilhas (openpyxl).
- Integração com o **Onvio (Thomson Reuters) sem API oficial**: mapeei os endpoints HTTP internos que o próprio front-end do Onvio usa e criei uma **extensão Chrome (Manifest V3)** que captura o JWT da sessão autenticada do usuário. Com esse token, o sistema faz as requisições direto, por fora da interface, para sincronizar empresas, contatos, conversas e tarefas.
- Integração com **SharePoint/Microsoft 365** para armazenamento e backup de documentos.

**Arquitetura** *(migração para filas em andamento)*
- Serviços em **Docker Compose**: front-end servido por **Nginx**, gateway **Node.js + Express 5 + TypeScript + Prisma** (autenticação, permissões e sessões) e API **Python/Flask** com as rotinas fiscais.
- Processamento assíncrono com **Celery + Redis**, com 3 filas isoladas (`fiscal`, `xml`, `geral`) e um worker dedicado para cada uma, para que uma consulta lenta ao SERPRO não trave o processamento de XML.
- **Transactional outbox** no **PostgreSQL**: a tarefa e o evento são gravados na mesma transação, e um publicador lê com `SELECT ... FOR UPDATE SKIP LOCKED` e envia para o Redis. Se o broker cair, nenhum pedido se perde.
- Workers com `acks_late`, `prefetch=1` e `reject_on_worker_lost`: uma tarefa só sai da fila depois de concluída, e se o worker morrer ela volta para a fila.
- Serviço de dados **somente leitura** para um agente de IA no **n8n**, com consultas fixas, colunas permitidas e filtro de dados sensíveis.

**Segurança e qualidade**
- Senhas com **Argon2**, **2FA (TOTP)**, login Microsoft, rate limiting no gateway e validação dos arquivos enviados.
- **372 testes** (pytest) em 32 módulos, usando SQLite temporário e credenciais fictícias. Nenhum teste toca SERPRO ou dados reais.
- **CI no GitHub Actions**: lint (ruff), pytest, type-check (`tsc`), `pip-audit`, `npm audit` e varredura de segredos com **gitleaks** em todo push/PR, mais uma execução semanal para pegar CVEs novas.
- Rotinas de backup e restauração documentadas.

#### 📊 Sistema BBC — plataforma para uma contabilidade digital *(código privado)*

Interface principal entre os clientes e a equipe da contabilidade. Os cálculos continuam no Domínio; o sistema recebe, organiza e encaminha informações, documentos e solicitações.

**Produto**
- **Site institucional**, **Portal do Cliente** (chamados rastreáveis com status e histórico, envio e download de documentos, pendências) e **Painel da Contabilidade** com controle de acesso por perfil (cliente, contador, administrador).
- Assistente de atendimento com consulta de CNPJ, cache das respostas e limite de consultas.

**Back-end**
- API **Express 5 + TypeScript (ESM) + Prisma ORM + PostgreSQL**, com migrações SQL versionadas.
- Sessões com `express-session` persistidas no PostgreSQL (`connect-pg-simple`), senhas com **bcrypt** e rate limiting por IP no login.
- Senhas de certificados digitais criptografadas em repouso com **AES-256-GCM**. A chave fica só em variável de ambiente.
- Upload de documentos com **Multer** e armazenamento no **SharePoint** via **Microsoft Graph**.
- WhatsApp via **WAHA** (engine NOWEB) + **n8n**: as mensagens chegam por **webhook assinado com HMAC** e são gravadas em um banco separado de leads.
- Testes de rotas, middlewares e serviços com o test runner nativo do Node (`node:test` + tsx).

**Front-end**
- Portal do Cliente em **React 19 + Vite + Tailwind CSS 4 + shadcn/ui**, testado com Vitest. Landing page em HTML/CSS/JS puro.

**Infra e segurança**
- **Docker Compose** em VPS. Banco, API e painéis expostos apenas em `127.0.0.1` ou na rede interna do Docker.
- **Nginx** consulta a API (`/api/sessao`) antes de entregar páginas protegidas: a autorização é feita no servidor, não escondendo botão no front.
- Proxy HTTPS (Caddy/Cloudflare Tunnel) na borda, cabeçalhos de segurança e acesso administrativo ao WAHA apenas por túnel SSH.
- Decisões técnicas registradas em ADRs (`DECISOES.md`), com data, motivo e status.

---

### 🚀 Projetos pessoais

- **[⏱️ Sistema de Ponto Eletrônico](https://github.com/vieiratq/sistema_ponto_eletronico):** cliente-servidor para autenticação de empresas e registro de ponto (Node.js, TypeScript, Express, PostgreSQL).
- **[✅ TaskFlow](https://github.com/vieiratq/Task-Manager):** gerenciador de tarefas com autenticação, sessões, proteção de rotas e CRUD (Node.js, PostgreSQL).

---

### 💻 Tecnologias que já utilizo

**Back-end**

![NodeJS](https://img.shields.io/badge/node.js-6DA55F?style=for-the-badge&logo=node.js&logoColor=white)
![TypeScript](https://img.shields.io/badge/typescript-%23007ACC.svg?style=for-the-badge&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/javascript-%23323330.svg?style=for-the-badge&logo=javascript&logoColor=%23F7DF1E)
![Express.js](https://img.shields.io/badge/express.js-%23404d59.svg?style=for-the-badge&logo=express&logoColor=%2361DAFB)
![Prisma](https://img.shields.io/badge/Prisma-3982CE?style=for-the-badge&logo=Prisma&logoColor=white)
![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![Flask](https://img.shields.io/badge/flask-%23000.svg?style=for-the-badge&logo=flask&logoColor=white)
![Celery](https://img.shields.io/badge/celery-%23a9cc54.svg?style=for-the-badge&logo=celery&logoColor=ddf4a4)

**Banco de dados e filas**

![PostgreSQL](https://img.shields.io/badge/postgresql-%23316192.svg?style=for-the-badge&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/mysql-4479A1.svg?style=for-the-badge&logo=mysql&logoColor=white)
![SQLite](https://img.shields.io/badge/sqlite-%2307405e.svg?style=for-the-badge&logo=sqlite&logoColor=white)
![Redis](https://img.shields.io/badge/redis-%23DD0031.svg?style=for-the-badge&logo=redis&logoColor=white)

**Infra e DevOps**

![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/nginx-%23009639.svg?style=for-the-badge&logo=nginx&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=for-the-badge&logo=Cloudflare&logoColor=white)
![Git](https://img.shields.io/badge/git-%23F05033.svg?style=for-the-badge&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/github%20actions-%232671E5.svg?style=for-the-badge&logo=githubactions&logoColor=white)

**Integrações e automação**

![JWT](https://img.shields.io/badge/JWT-black?style=for-the-badge&logo=JSON%20web%20tokens)
![SharePoint](https://img.shields.io/badge/Microsoft_SharePoint-0078D4?style=for-the-badge&logo=microsoft-sharepoint&logoColor=white)
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)

**Front-end**

![React](https://img.shields.io/badge/react-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB)
![TailwindCSS](https://img.shields.io/badge/tailwindcss-%2338B2AC.svg?style=for-the-badge&logo=tailwind-css&logoColor=white)
![HTML5](https://img.shields.io/badge/html5-%23E34F26.svg?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/css3-%231572B6.svg?style=for-the-badge&logo=css3&logoColor=white)

### 🌱 O que estou aprendendo no momento

![Java](https://img.shields.io/badge/java-%23ED8B00.svg?style=for-the-badge&logo=openjdk&logoColor=white)

- Arquitetura e segurança de APIs
- Processamento assíncrono e filas
- Modelagem de bancos de dados
- Boas práticas de código e organização de projetos

---

### 📫 Como me encontrar

- **Email:** joaovieirapedro1@gmail.com
- **LinkedIn:** [linkedin.com/in/vieiratq](https://www.linkedin.com/in/vieiratq/)

---

### 📈 Atividade no GitHub

<div align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=vieiratq&theme=dracula" alt="GitHub Streak" />
</div>
