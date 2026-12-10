# Fit Town

App mobile de wellness gamificado. Cada pessoa tem um boneco em pixel art, uma casinha e amigos num bairro. Os treinos (Apple Health e Health Connect) viram pontos e moedas, e as moedas compram roupas, tênis e comidas para personalizar o boneco e a casa.

> **Status:** MVP em desenvolvimento. Este repositório é só uma apresentação pública do projeto; o código-fonte fica em um repositório privado por enquanto.

## Como funciona

- **Boneco em pixel art:** corpo masculino ou feminino, jovem, adulto ou idoso, com uma classe esportiva (corrida, academia, CrossFit, Hyrox, natação, lutas, ciclismo ou futebol).
- **Treinos viram pontos e moedas:** lemos apenas treinos (não passos) do Apple Health (iOS) e do Health Connect (Android). Garmin e outros relógios chegam por essas duas fontes.
- **Loja:** moedas compram roupas, tênis e comidas. O bolo é liberado com 1000 pontos na semana, e comidas saudáveis dão bônus.
- **Bairro:** casinha e amigos, com perfil público opcional (privado é o padrão).
- **Tom do app:** celebramos o que a pessoa fez. Não usamos linguagem de punição nem de restrição alimentar.

## Stack

| Camada | Tecnologias |
| --- | --- |
| App | React Native, Expo (Expo Router), TypeScript, Zustand, TanStack Query, `expo-secure-store` |
| API | Node.js, TypeScript, Fastify, Zod, Prisma, PostgreSQL |
| Saúde | `react-native-health` (iOS) e `react-native-health-connect` (Android), atrás de uma camada única `HealthService` |
| Push | `expo-notifications` com Firebase Cloud Messaging |
| Monorepo | pnpm workspaces (`app/`, `api/` e `shared/`) |

## Princípios de design

1. Os pontos são sempre calculados no servidor, com regras configuráveis e teto diário. O app nunca calcula pontos.
2. A API não expõe atividades de uma pessoa a outra. Visitantes veem só o perfil público, respeitando a visibilidade escolhida.
3. Toda entrada é validada com Zod, todo recurso tem o dono conferido e as rotas têm limite de requisições.
4. Login sem senha por código de 6 dígitos enviado por e-mail, com validade e limite de tentativas.

## Roadmap

Fora do MVP: tempo real via WebSocket (depois do lançamento), integração direta com Garmin (fase futura) e integração com o Strava, usada apenas para gerar pontuação. A pontuação é pública, mas as atividades que deram origem a ela não são exibidas a outras pessoas.

## Contato

Feito por [Sabrina Vaz](https://github.com/sabrinavazc).

## Licença

Ainda não definida. Todos os direitos reservados à autora.
