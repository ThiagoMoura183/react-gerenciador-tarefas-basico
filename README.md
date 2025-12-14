# 📋 Gerenciador de Tarefas React

Um aplicativo de gerenciamento de tarefas desenvolvido em React, com interface moderna e responsiva utilizando Tailwind CSS. O projeto demonstra conceitos fundamentais do React, incluindo gerenciamento de estado, roteamento e persistência de dados.

## 🚀 Stacks Tecnológicas

- **React 19.2.0** - Biblioteca JavaScript para construção de interfaces de usuário
- **Vite 7.2.4** - Build tool e servidor de desenvolvimento de alta performance
- **React Router DOM 7.10.1** - Roteamento e navegação entre páginas
- **Tailwind CSS 4.1.18** - Framework CSS utilitário para estilização
- **Lucide React 0.561.0** - Biblioteca de ícones SVG para React
- **ESLint** - Ferramenta de linting para manter qualidade do código

## ⚛️ Recursos do React Aplicados

Este projeto utiliza e demonstra os seguintes recursos e conceitos do React:

### **Hooks Fundamentais**
- **`useState`** - Gerenciamento de estado local nos componentes
  - Utilizado em `App.jsx` para gerenciar a lista de tarefas
  - Utilizado em `AddTask.jsx` para controlar os campos de formulário

- **`useEffect`** - Efeitos colaterais e sincronização
  - Implementado em `App.jsx` para persistir tarefas no `localStorage` sempre que o estado é atualizado

### **Roteamento e Navegação**
- **React Router DOM** - Sistema de roteamento completo
  - `createBrowserRouter` - Configuração do roteador
  - `RouterProvider` - Provedor de rotas na aplicação
  - `useNavigate` - Hook para navegação programática entre páginas
  - `useSearchParams` - Hook para leitura de parâmetros de query string na URL

### **Conceitos de Componentização**
- **Componentes Funcionais** - Todos os componentes são funções
- **Props (Properties)** - Passagem de dados entre componentes
- **Composição de Componentes** - Reutilização e organização do código
- **Componentes Reutilizáveis** - `Button` e `Input` como componentes genéricos

## 📚 Bibliotecas e Dependências

### **Dependências Principais**

#### `react` e `react-dom`
- **Uso**: Biblioteca core do React para construção da interface e renderização no DOM
- **Versão**: 19.2.0

#### `react-router-dom`
- **Uso**: Sistema de roteamento para navegação entre páginas (`/` e `/detalhes`)
- **Recursos utilizados**: `createBrowserRouter`, `RouterProvider`, `useNavigate`, `useSearchParams`
- **Versão**: 7.10.1

#### `tailwindcss` e `@tailwindcss/vite`
- **Uso**: Framework CSS utilitário para estilização rápida e responsiva
- **Aplicação**: Classes utilitárias para layout, cores, espaçamento e responsividade
- **Versão**: 4.1.18

#### `lucide-react`
- **Uso**: Biblioteca de ícones SVG para React
- **Ícones utilizados**: `ChevronRightIcon`, `TrashIcon`, `CheckIcon`, `ChevronLeftIcon`
- **Versão**: 0.561.0

## 🎯 Funcionalidades

- ✅ **Adicionar Tarefas** - Criar novas tarefas com título e descrição
- ✅ **Marcar como Completa** - Alternar status de conclusão das tarefas
- ✅ **Deletar Tarefas** - Remover tarefas da lista
- ✅ **Ver Detalhes** - Navegar para página de detalhes da tarefa
- ✅ **Persistência Local** - Dados salvos automaticamente no `localStorage`
- ✅ **Validação de Formulário** - Validação de campos obrigatórios antes de adicionar

## 🛠️ Instalação e Execução

### Pré-requisitos

- **Node.js** (versão 18 ou superior recomendada)
- **npm** ou **yarn** como gerenciador de pacotes

### Passos para Executar o Projeto

1. **Clone o repositório** (ou navegue até a pasta do projeto):
```bash
cd Gerenciador_Tarefas_React
```

2. **Instale as dependências**:
```bash
npm install
```

3. **Inicie o servidor de desenvolvimento**:
```bash
npm run dev
```

4. **Acesse a aplicação**:
   - O Vite iniciará o servidor de desenvolvimento
   - Abra seu navegador em `http://localhost:5173` (ou a porta indicada no terminal)

### Scripts Disponíveis

- **`npm run dev`** - Inicia o servidor de desenvolvimento com Hot Module Replacement
- **`npm run build`** - Cria uma build de produção otimizada na pasta `dist`
- **`npm run preview`** - Visualiza a build de produção localmente
- **`npm run lint`** - Executa o ESLint para verificar qualidade do código

## 🎨 Tecnologias de Estilização

O projeto utiliza **Tailwind CSS** para estilização, proporcionando:
- Design responsivo e moderno
- Classes utilitárias para desenvolvimento rápido
- Customização fácil através de configuração
- Otimização automática no build de produção

## 📝 Notas Adicionais

- Os dados são persistidos automaticamente no `localStorage` do navegador
- A aplicação utiliza React Router para navegação entre páginas
- Componentes são organizados de forma modular e reutilizável
