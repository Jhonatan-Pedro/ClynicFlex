# 🏥 ClynicFlex

> Sistema de agendamento de consultas com dashboards personalizados para médicos e pacientes | desenvolvido no **Senac** como Trabalho de Conclusão de Curso de Desenvolvimento de Software.

---

##  Acesse a Aplicação

**Deploy:** [https://clincflex.onrender.com](https://clincflex.onrender.com)


---

## 📸 Preview do Projeto

### 🌐 Site

<p align="center">
  <img src="docs/imagens/hero.png" alt="Site - Seção 1" width="900"/>
</p>

<p align="center">
  <img src="docs/imagens/missao.png" alt="Site - Seção 2" width="900"/>
</p>

<p align="center">
  <img src="docs/imagens/servicos.png" alt="Site - Seção 3" width="900"/>
</p>

---

### 🔐 Tela de Login / Cadastro

<p align="center">
  <img src="docs/imagens/login.png" alt="Formulário de Login e Cadastro" width="900"/>
</p>

---

### 🧑‍⚕️ Dashboard do Médico

<p align="center">
  <img src="docs/imagens/medico.png" alt="Dashboard do Médico" width="900"/>
</p>

---

### 🧑‍💼 Dashboard do Paciente

<p align="center">
  <img src="docs/imagens/paciente.png" alt="Dashboard do Paciente" width="900"/>
</p>

---

## 📌 Sobre o Projeto

O **ClynicFlex** é uma plataforma web de agendamento online desenvolvida para demonstrar, de forma funcional, como seria um sistema real de agendamento de consultas. O projeto conta com uma **Site** institucional apresentando os serviços da plataforma e um sistema completo de autenticação e dashboards personalizados para cada perfil de usuário.

Por ser um projeto acadêmico com foco em demonstração, toda a lógica de autenticação e dados foi implementada com **dados mock**, simulando fielmente o comportamento de um sistema com backend e banco de dados reais — sem a necessidade de um servidor externo.

### O que é possível fazer na aplicação?

- Conhecer os serviços pela **landing page** institucional
- Realizar **cadastro como Paciente ou Médico**
- Fazer **login** e ser redirecionado ao dashboard correspondente ao seu perfil
- Testar o fluxo completo **como Paciente** diretamente pelo cadastro
- Explorar o **dashboard do Médico** mediante cadastro com esse perfil
- Cada tipo de usuário possui um **painel personalizado** com informações e funcionalidades distintas

---

## 🎯 Objetivos do Projeto

- Aplicar na prática os conhecimentos adquiridos ao longo da formação no Senac
- Desenvolver uma solução que reflita um problema real do mercado de saúde
- Criar uma interface moderna, responsiva e com foco em experiência do usuário (UX/UI)
- Demonstrar domínio sobre arquitetura front-end, componentização e gerenciamento de estado
- Simular um fluxo de autenticação e autorização por perfis de usuário

---

## ⚙️ Funcionalidades

### 🌐 Site
- Apresentação visual dos serviços da plataforma
- Seções institucionais com informações sobre o sistema
- Call to action para envio de possíveis mensagens (via formulário) | Não possui backend integrado até o momento

### 🔐 Autenticação (Mock)
- Cadastro de **Paciente** e **Médico**
- Login com redirecionamento por perfil de usuário
- Dados simulados sem necessidade de backend

### 🧑‍⚕️ Dashboard do Médico
- Visão geral de agendamentos e consultas
- Personalização da conta
- Gerenciamento da agenda médica

### 🧑‍💼 Dashboard do Paciente
- Visualização de consultas agendadas
- Histórico de atendimentos
- Interface simplificada

---

## 🛠️ Tecnologias Utilizadas

| Tecnologia | Para quê serve |
|---|---|
| **React 18** | Biblioteca principal para construir a interface com componentes reutilizáveis |
| **TypeScript** | Adiciona tipagem ao JavaScript, prevenindo erros e facilitando manutenção |
| **Vite** | Ferramenta de build ultrarrápida para desenvolvimento e empacotamento |
| **Tailwind CSS** | Framework de estilização utilitário para criar layouts de forma ágil |
| **shadcn/ui** | Coleção de componentes visuais prontos (botões, modais, formulários) |
| **React Router** | Gerencia a navegação entre páginas sem recarregar o site (SPA) |
| **React Hook Form + Zod** | Gerenciamento e validação de formulários com regras tipadas |
| **TanStack React Query** | Gerenciamento de requisições assíncronas e cache de dados do servidor |
| **Lucide React** | Biblioteca de ícones leves e consistentes em SVG |
| **Recharts** | Criação de gráficos e visualização de dados nos dashboards |
| **date-fns** | Manipulação e formatação de datas (agendamentos, calendário) |
| **Framer Motion / Sonner** | Notificações animadas (toasts) para feedback ao usuário |

---

## 🧠 Diferenciais do Projeto

-  Interface moderna com identidade visual voltada à área da saúde
-  Dois perfis de usuário distintos, cada um com sua própria experiência
-  Dashboards com gráficos reais usando Recharts
-  Simulação de autenticação com controle de rotas por perfil
-  Performance elevada com Vite + React 18
-  Layout totalmente responsivo para desktop e mobile
-  Arquitetura componentizada com boas práticas de desenvolvimento

---

## 🧪 Como Testar a Aplicação

### Testando como **Paciente**
1. Acesse a aplicação pelo link de deploy
2. Clique em **"Cadastrar"**
3. Preencha o formulário selecionando o perfil **Paciente**
4. Após o cadastro, realize o login e explore o dashboard do paciente

### Testando como **Médico**
1. Acesse a aplicação pelo link de deploy
2. Clique em **"Cadastrar"**
3. Preencha o formulário selecionando o perfil **Médico**
4. Após o cadastro, realize o login e explore o dashboard do médico

> 💡 Os dados são simulados (mock) — nenhuma informação é salva em servidor.

---

## 📦 Como Rodar Localmente

```bash
# Clone o repositório
git clone https://github.com/seu-usuario/clynicflex.git

# Acesse a pasta do projeto
cd clynicflex

# Instale as dependências
npm install

# Execute o servidor de desenvolvimento
npm run dev
```

> O projeto estará disponível em `http://localhost:5173`

---

## 👥 Equipe de Desenvolvimento

Projeto desenvolvido como conslusão de curso na instituição **Senac — Desenvolvimento de Software**:

| Nome | GitHub |
|---|---|
| Jhonatan Pedro | [@Jhonatan-Pedro](https://github.com/Jhonatan-Pedro) |
| Guilherme Oliveira | [@dripzinnnnakak](https://github.com/dripzinnnnakak) |
| Pedro Paulo | [@SkinlessIowa](https://github.com/SkinlessIowa) |

---

## 📄 Licença

Distribuído sob a licença MIT. Consulte o arquivo [`LICENSE.txt`](LICENSE.txt) para mais informações.

---

© 2026 ClynicFlex. Desenvolvido por Jhonatan Pedro, Guilherme Oliveira e Pedro Paulo. 