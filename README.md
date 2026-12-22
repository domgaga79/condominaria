# Condominaria Express

[Guia de instalação, arquitetura e homologação](docs/ARQUITETURA.md)

[![CI](https://github.com/domgaga79/condominaria/actions/workflows/ci.yml/badge.svg)](https://github.com/domgaga79/condominaria/actions/workflows/ci.yml)


Sistema de gestão de condomínios com painel administrativo e portal do morador. A interface usa React e Vite. A API usa NestJS e Prisma.

[Conhecer a Condominaria Express](https://condominaria.bacuridigital.com/) · Selecione **Acessar demonstração** para abrir o Portal do Morador.

## Telas principais

As capturas usam dados fictícios do ambiente de demonstração.

| Painel administrativo | Portal do morador |
| --- | --- |
| ![Painel administrativo com acesso aos módulos de gestão](docs/screenshots/painel-administrativo.jpg) | ![Portal do morador com alertas e atalhos](docs/screenshots/portal-do-morador.jpg) |
| Visão geral da operação do condomínio. | Alertas, cobranças, comunicados e serviços da unidade. |

| Financeiro | Portaria |
| --- | --- |
| ![Módulo financeiro com cobranças e lançamentos](docs/screenshots/financeiro.jpg) | ![Módulo de portaria com visitantes e encomendas](docs/screenshots/portaria.jpg) |
| Categorias, lançamentos e acompanhamento de cobranças. | Visitantes, autorizações de acesso e encomendas. |

| Reservas | Governança |
| --- | --- |
| ![Painel de gestão das reservas de espaços comuns](docs/screenshots/reservas.jpg) | ![Painel de governança com assembleias e votações](docs/screenshots/governanca.jpg) |
| Espaços comuns, agenda e reservas. | Assembleias, pautas e votações. |

## Frontend

Execute `npm ci` e `npm run build` em `condominaria-express-web/` para gerar o portal. Os atalhos de demonstração aparecem ao configurar os e-mails de teste nas variáveis `VITE_DEMO_EMAIL_*`. Informe a senha no formulário de login.

## Integração contínua

O CI valida o schema Prisma, gera o client e compila a API NestJS; também compila o portal React/Vite e roda ESLint. Usa Node.js 22 e os arquivos de lock. A URL do banco é fictícia, apenas para validar o schema, sem conexão ou migrações. Não executa o smoke HTTP, não publica o portal e não realiza deploy. Consulte [GitHub Actions](https://github.com/domgaga79/condominaria/actions/workflows/ci.yml) para acompanhar os resultados.


<!-- BACURI-COPYRIGHT-BEGIN -->

## Direitos autorais e licenciamento

**Copyright (c) 2026 Bacuri Digital - Iuri Abreu Garcia.**

Todos os direitos reservados sobre o codigo
proprietario de titularidade de seus autores.

O uso comercial do codigo proprietario depende
de autorizacao expressa ou licenciamento.

Consulte [Direitos autorais](COPYRIGHT.md).

Licencas de terceiros e direitos anteriormente
concedidos permanecem respeitados.

**Contratacao e demonstracoes:**
https://bacuridigital.com

<!-- BACURI-COPYRIGHT-END -->
