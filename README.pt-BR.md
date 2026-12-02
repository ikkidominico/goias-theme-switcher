<div align="center">

# 🌗 Goiás Theme Switcher

**Um alternador de tema claro/escuro com sotaque goiano — criado para praticar gerenciamento de estado global no React com a Context API.**

[🇬🇧 English](README.md) · 🇧🇷 Português

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-5-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3-06B6D4?logo=tailwindcss&logoColor=white)
![MUI](https://img.shields.io/badge/MUI-5-007FFF?logo=mui&logoColor=white)
![Licença: MIT](https://img.shields.io/badge/Licen%C3%A7a-MIT-green)

</div>

---

## 📖 A história

Toda aplicação, em algum momento, precisa compartilhar um estado entre componentes que não se comunicam diretamente. O alternador de tema é o exemplo clássico: o botão fica no **cabeçalho**, mas o **conteúdo da página** e o **rodapé** precisam reagir a ele.

Criei este projeto para dominar esse padrão com a **Context API** do React — e dei um pouco de personalidade a ele. Em vez de um simples "Claro / Escuro", a tela mostra **"Claridél"** e **"Escuridél"**: uma brincadeira com o sotaque de **Goiás**, meu estado natal, onde as palavras ganham aquele *"-él"* característico. O rodapé completa: *Made with ❤ in Cork* — escrito enquanto eu morava na Irlanda.

É um projeto pequeno com um propósito claro: **uma única fonte de verdade, vários consumidores, zero prop drilling.**

## ✨ Funcionalidades

- 🔀 **Troca de tema com um clique** usando o `Switch` do Material UI no cabeçalho
- 🌍 **Estado global do tema** compartilhado via React Context — cabeçalho, página e rodapé sempre sincronizados
- 🎨 **Estilização utility-first** com classes do Tailwind CSS aplicadas condicionalmente por tema
- 📱 **Tipografia responsiva** que escala em 5 breakpoints (`text-5xl` → `text-9xl`)
- 🛡️ **Código tipado** com TypeScript em modo `strict` e ESLint
- ⚡ **Experiência de desenvolvimento rápida** com Vite + SWC e Hot Module Replacement

## 🧠 Como funciona

```mermaid
flowchart TD
    A["App.tsx<br/>useState('light')<br/>toggleTheme()"] -->|ThemeContext.Provider| B[Página Home]
    B --> C["Header<br/>MUI Switch → chama toggle"]
    B --> D["Seção principal<br/>Claridél / Escuridél"]
    B --> E["Footer"]
    C -. atualiza o estado .-> A
```

1. **`App.tsx`** é dono do estado (`light` | `dark`) e da função que o alterna.
2. Ele expõe ambos por meio do **`ThemeContext.Provider`** — a única fonte de verdade.
3. **`Header`**, **`Home`** e **`Footer`** leem o contexto com `useContext` e escolhem suas classes do Tailwind (`bg-white`/`bg-black`, `text-black`/`text-white`) de acordo com o tema atual.
4. Quando o usuário aciona o switch, o estado muda uma única vez e **todos os consumidores são re-renderizados automaticamente** — sem passar props pela árvore.

## 🛠️ Stack

| Camada | Tecnologia | Por quê |
| --- | --- | --- |
| Biblioteca de UI | **React 18** | Componentização + Context API para estado compartilhado |
| Linguagem | **TypeScript 5** (strict) | Erros detectados em tempo de compilação, código autodocumentado |
| Build | **Vite 5** + **SWC** | Servidor de desenvolvimento quase instantâneo e builds rápidos |
| Estilização | **Tailwind CSS 3** | Estilos rápidos, consistentes e responsivos com classes utilitárias |
| Componentes | **Material UI 5** | Componente `Switch` acessível e pronto para produção |
| Tipografia | **Roboto** via Fontsource | Fonte auto-hospedada, sem requisições externas |
| Qualidade de código | **ESLint** + `typescript-eslint` + regras de React Hooks | Boas práticas e uso correto de hooks |

## 📂 Estrutura do projeto

```
src/
├── App.tsx                  # Estado do tema + Context Provider
├── main.tsx                 # Ponto de entrada, estilos globais e fontes
├── contexts/
│   └── ThemeContext.tsx     # Definição do contexto e valor padrão
├── pages/
│   └── Home/index.tsx       # Tela principal que reage ao tema
└── components/
    ├── Header/index.tsx     # Alternador de tema (MUI Switch)
    └── Footer/index.tsx     # Rodapé com tema
```

O código é organizado por responsabilidade — **contextos**, **páginas** e **componentes reutilizáveis** — uma estrutura que escala naturalmente conforme novas telas e funcionalidades são adicionadas.

## 🚀 Como executar

**Pré-requisitos:** Node.js 18+ e Yarn (ou npm).

```bash
# Clone o repositório
git clone https://github.com/ikkidominico/goias-theme-switcher.git
cd goias-theme-switcher

# Instale as dependências
yarn install

# Inicie o servidor de desenvolvimento
yarn dev
```

Acesse a URL exibida no terminal (por padrão `http://localhost:5173`).

### Scripts disponíveis

| Comando | Descrição |
| --- | --- |
| `yarn dev` | Inicia o servidor de desenvolvimento com HMR |
| `yarn build` | Verifica os tipos com `tsc` e gera o build de produção |
| `yarn preview` | Serve o build de produção localmente |
| `yarn lint` | Executa o ESLint sem tolerância a warnings |

## 💡 O que aprendi

- Como **elevar o estado** e compartilhá-lo via **Context**, evitando passar props por todos os níveis
- Como **tipar um React Context** com TypeScript e definir valores padrão seguros
- Como combinar **Tailwind CSS** com uma **biblioteca de componentes (MUI)** no mesmo projeto
- Como construir **layouts responsivos** com breakpoints do Tailwind e alturas calculadas com `calc()`
- Como configurar um toolchain front-end moderno: **Vite + SWC + TypeScript strict + ESLint**

## 🗺️ Próximos passos

Ideias que eu implementaria para evoluir o projeto:

- [ ] **Persistir a escolha do usuário** no `localStorage` para manter o tema após recarregar a página
- [ ] **Respeitar a preferência do sistema** com `prefers-color-scheme` na primeira visita
- [ ] Usar a **variante nativa `dark:`** do Tailwind para simplificar a lógica de classes condicionais
- [ ] Extrair um **hook customizado `useTheme()`** com o tipo `'light' | 'dark'`
- [ ] Sincronizar o **tema do MUI** com o tema da aplicação
- [ ] Adicionar **testes unitários** com Vitest + React Testing Library
- [ ] Fazer **deploy** na Vercel/Netlify com link de demonstração ao vivo

## 👤 Autor

**Luiz Henrique Dominico** — Desenvolvedor Front-end

[![GitHub](https://img.shields.io/badge/GitHub-ikkidominico-181717?logo=github)](https://github.com/ikkidominico)

## 📄 Licença

Este projeto está sob a [Licença MIT](LICENSE).
