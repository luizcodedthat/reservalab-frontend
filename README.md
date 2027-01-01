# ReservaLab: frontend

Interface web do ReservaLab, sistema de reserva de laboratórios e de chamados de manutenção do IFPE Campus Palmares. Desenvolvida em Vue 3, consome a API do [reservalab-backend](https://github.com/luizcodedthat/reservalab-backend).

O projeto foi desenvolvido nas disciplinas Projeto de Desenvolvimento de Sistemas Web I e II, do curso de Análise e Desenvolvimento de Sistemas.

O sistema está disponível em [reservalab-frontend.netlify.app](https://reservalab-frontend.netlify.app).

## Funcionalidades

Cada perfil tem um painel próprio, com acesso às funções correspondentes:

| Perfil | Funções |
| --- | --- |
| Aluno | Consulta de laboratórios e abertura de chamados |
| Professor | Funções do aluno, mais criação e acompanhamento das próprias reservas |
| Secretaria e técnico | Gestão de laboratórios, usuários, reservas e chamados |

O formulário de reserva inclui uma sugestão de laboratório gerada por IA a partir da descrição da atividade. Um chat, também com IA, responde a dúvidas sobre o sistema.

## Como executar

Requisitos: Node 20.19 ou superior (na versão 22, a partir da 22.12) e o [backend](https://github.com/luizcodedthat/reservalab-backend) em execução.

Crie um arquivo `.env` na raiz do projeto com o endereço da API:

```bash
VITE_API_URL=http://localhost:8080/api/
```

Instale as dependências e inicie o servidor de desenvolvimento:

```bash
npm install
npm run dev
```

A aplicação fica disponível em `http://localhost:5173`, endereço liberado no CORS do backend.

Para gerar a versão de produção na pasta `dist`:

```bash
npm run build
```

## Organização do código

| Pasta | Conteúdo |
| --- | --- |
| `src/views` | Telas da aplicação |
| `src/components` | Componentes reutilizados nas telas |
| `src/stores` | Estado global, com Pinia |
| `src/services` | Regras de acesso aos dados |
| `src/api` | Chamadas HTTP e envio do token de autenticação |

A primeira versão utilizava o Firebase. Os arquivos restantes dessa integração, em `src/firebase` e `src/services`, não são usados pelas telas atuais.

## Autores

[Luiz Eduardo](https://github.com/luizcodedthat) e [Lucas Lins](https://github.com/LucasLins13).
