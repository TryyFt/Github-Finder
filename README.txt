GitHub Finder

Projeto em desenvolvimento usando React + TypeScript para busca de
perfis de usuários do GitHub e exibição de informações públicas.

  ⚠️ Status: Em construção — novas funcionalidades serão adicionadas.

------------------------------------------------------------------------

🚀 Objetivo

Permitir que o usuário busque perfis do GitHub e visualize informações
como avatar, localização, seguidores, seguindo e futuros repositórios.

------------------------------------------------------------------------

🧰 Tecnologias Utilizadas

-   React
-   TypeScript
-   Vite
-   React Icons
-   GitHub API

------------------------------------------------------------------------

📂 Estrutura do Projeto (parcial)

src/ ├── components/ │ └── Search.tsx ├── routes/ │ └── Home.tsx ├──
types/ │ └── user.ts ├── App.tsx ├── main.tsx

------------------------------------------------------------------------

✨ Funcionalidades (até agora)

✅ Buscar usuário via input ✅ Buscar informações públicas via GitHub
API ✅ Exibir login do usuário retornado

🔜 Em breve: - Exibir avatar - Exibir localização - Listar
repositórios - Tratamento de erros (usuário não encontrado) - Layout
aprimorado

------------------------------------------------------------------------

▶️ Como rodar o projeto

Instalar dependências

npm install

Rodar em modo desenvolvimento

npm run dev

------------------------------------------------------------------------

📌 Tipos

export type userProps = { avatar_url: string; login: string; location:
string; followers: number; following: number; };

------------------------------------------------------------------------

📎 Endpoints Usados

GET https://api.github.com/users/{username}

------------------------------------------------------------------------

📄 Licença

Projeto apenas para estudos — sem licença definida ainda.

------------------------------------------------------------------------

📌 Observação

Este projeto ainda está em construção e será atualizado conforme novas
funcionalidades forem concluídas.
