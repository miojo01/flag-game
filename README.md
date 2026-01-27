# 🏳️ Flag Game (Jogo das Bandeiras)

![React](https://img.shields.io/badge/react-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB)
![Vite](https://img.shields.io/badge/vite-%23646CFF.svg?style=for-the-badge&logo=vite&logoColor=white)
![JavaScript](https://img.shields.io/badge/javascript-%23323330.svg?style=for-the-badge&logo=javascript&logoColor=%23F7DF1E)

Um jogo de quiz interativo para testar seus conhecimentos sobre bandeiras de países ao redor do mundo. Desenvolvido para praticar consumo de APIs, manipulação de estados no React e lógica de renderização.

## 📸 Demonstração

![Preview do Projeto](./public/screenshot.png)

## 🛠️ Funcionalidades

-   **Geração Aleatória:** A cada rodada, 3 países são sorteados aleatoriamente.
-   **Consumo de API Real:** Utiliza a [FlagCDN](https://flagcdn.com/) para buscar códigos e imagens das bandeiras atualizadas.
-   **Sistema de Pontuação:** Contador dinâmico de acertos e erros.
-   **Feedback Visual:** Indicação imediata se o jogador acertou ou errou, com transição automática para a próxima rodada.

## 🚀 Tecnologias Utilizadas

-   **[React](https://reactjs.org/):** Biblioteca para construção da interface.
-   **[Vite](https://vitejs.dev/):** Ferramenta de build rápida para o ambiente de desenvolvimento.
-   **[FlagCDN](https://flagcdn.com/):** API pública para obter os códigos e imagens das bandeiras.
-   **CSS3:** Estilização responsiva e efeitos visuais (como o "glow" no container).

## 📦 Como rodar o projeto localmente

Siga os passos abaixo para baixar e rodar o jogo no seu computador:

### Pré-requisitos
Você precisa ter o [Node.js](https://nodejs.org/) instalado em sua máquina.

### Instalação

1. **Clone o repositório:**
   ```bash
   git clone [https://github.com/miojo01/flag-game](https://github.com/miojo01/flag-game)

2. **Entre na pasta do projeto:**
   ```bash
   cd flag-game

3. **Instale as depêndencias:**
   ```bash
   npm install

4. **Rode o servidor de desenvolvimento:**
   ```bash
   npm run dev

5. **Acesse o projeto:**

## 🧠 Aprendizados
Este projeto foi fundamental para consolidar conhecimentos em:

- Ciclo de vida do React (useEffect).
- Lógica de programação assíncrona (fetch API).
- Manipulação de Arrays e Objetos (filtros, map, Object.entries).
- Prevenção de loops infinitos e vazamento de memória em componentes.