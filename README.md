# ReservaLab: frontend

Interface do ReservaLab, o sistema de reserva de laboratórios e chamados que a gente fez para o IFPE Palmares. Foi construída em Vue 3 e conversa com a API do [reservalab-backend](https://github.com/luizcodedthat/reservalab-backend).

Dá para ver o sistema no ar em [reservalab-frontend.netlify.app](https://reservalab-frontend.netlify.app).

## O que dá para fazer

Cada perfil entra no próprio painel e vê só o que usa:

- Alunos consultam os laboratórios e abrem chamados.
- Professores também reservam e acompanham as próprias reservas.
- Secretaria e técnicos cuidam do resto: laboratórios, usuários e as reservas de todo mundo.

Na hora de reservar, dá para descrever o que você precisa e receber uma sugestão de laboratório feita por IA. O botão de chat no canto da tela responde dúvidas sobre o sistema.

## Como rodar

Você precisa do Node 20.19 ou mais novo (na linha 22, a partir do 22.12) e do [backend](https://github.com/luizcodedthat/reservalab-backend) rodando.

Crie um arquivo `.env` na raiz com o endereço da API:

```bash
VITE_API_URL=http://localhost:8080/api/
```

Depois:

```bash
npm install
npm run dev
```

O site abre em `http://localhost:5173`. Mantenha essa porta, porque é a que o backend libera para desenvolvimento.

Para gerar a versão de produção, use `npm run build`. O resultado vai para a pasta `dist`.

## Por dentro do código

As telas ficam em `src/views` e chamam as stores do Pinia, em `src/stores`. Dali o pedido passa por `src/services` e chega em `src/api`, que faz as chamadas HTTP e coloca o token em cada uma.

O projeto começou com o Firebase no lugar do backend. Ainda há arquivos daquela época em `src/firebase` e `src/services`, mas as telas não usam mais nenhum deles.

## Quem fez

[Luiz Eduardo](https://github.com/luizcodedthat) e [Lucas Lins](https://github.com/LucasLins13).
