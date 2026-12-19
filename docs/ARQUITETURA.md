# Arquitetura e ambiente de homologação

## Componentes

```mermaid
flowchart LR
  U[Administrador ou morador] --> P["Portal React /portal/"]
  P -->|HTTP JSON e JWT| A["NestJS /api"]
  A --> V["Validação de DTOs e autenticação"]
  V --> M["Módulos de gestão"]
  M --> R[Prisma]
  R --> B[(MySQL ou MariaDB)]
```

| Caminho | Responsabilidade |
|---|---|
| [condominaria-express-web](../condominaria-express-web/) | React 19, Vite, TypeScript, rotas e componentes do portal |
| [condominaria-express-api](../condominaria-express-api/) | NestJS 10, controladores e serviços |
| [schema Prisma](../condominaria-express-api/prisma/schema.prisma) | Entidades e relacionamentos MySQL |
| [módulos](../condominaria-express-api/src/modules/) | Autenticação, condomínios, moradores, financeiro, portaria, reservas, assembleias e votações |

## Preparação da API em ambiente descartável

Use Node.js 22 (versão empregada no CI), npm e uma instância MySQL/MariaDB de teste, com banco vazio e usuário limitado a esse banco. Os comandos abaixo pressupõem Linux/macOS ou WSL; a rotina de build usa comandos POSIX.

```bash
git clone https://github.com/domgaga79/condominaria.git
cd condominaria/condominaria-express-api
npm ci
```

Crie localmente um arquivo `.env` (não o versione). Variáveis necessárias para a inicialização:

```dotenv
DATABASE_URL="mysql://USUARIO_TESTE:SENHA_TESTE@127.0.0.1:3306/BANCO_TESTE"
JWT_SECRET="SUBSTITUA_POR_UM_SEGREDO_ALEATORIO_FORTE"
PORT=3000
```

Substitua todos os marcadores e codifique caracteres especiais da senha na URL. Guarde o segredo apenas no ambiente local. A configuração do Prisma lê DATABASE_URL e o NestJS lê JWT_SECRET. Para validar sem alterar banco:

```bash
npx prisma validate
npx prisma generate
npm run build
```

O repositório não fornece histórico de migrations Prisma nem seed inicial identificados. Para um **banco novo, vazio e descartável**, pode-se preparar a estrutura declarada no schema com `npx prisma db push`, após confirmar a conexão correta; nunca faça isso contra produção. Não use flags de perda de dados. A criação de contas de homologação e dados demonstrativos exige provisionamento separado, ainda não documentado como processo reproduzível.

Inicie `npm run start:dev` e, em outro terminal, consulte:

```bash
curl -f http://127.0.0.1:3000/api/health
```

O endpoint executa SELECT 1 e retorna status do banco. Erro 503 sinaliza indisponibilidade da conexão. O healthcheck não autentica nem comprova a cobertura dos módulos.

## Portal e validação

Em outro terminal, a partir da raiz do clone:

```bash
cd condominaria-express-web
npm ci
VITE_API_URL=/api npm run build
npm run lint
```

A saída é `dist/`; a base Vite é `/portal/`. Para validar integração real utilize um host de homologação com proxy reverso de `/api/` ao NestJS e arquivos estáticos em `/portal/`, com fallback de SPA para `/portal/index.html`. O Vite não configura proxy local no código atual; o CORS da API permite explicitamente os domínios oficiais. Não amplie as origens indiscriminadamente para contornar o problema. Um servidor local separado demanda configuração de proxy/origem específica de desenvolvimento.

## Verificação e limites

- [CI aprovado](https://github.com/domgaga79/condominaria/actions/runs/50428067979): build API/web, validação e geração Prisma, ESLint sem erros e com 12 avisos.
- O CI usa URL fictícia e não provisiona o banco; não testa login, autorização entre condomínios ou fluxos reais.
- Antes de homologar: testar perfis de usuário, isolamento de condomínio, cobranças, portaria, reservas, assembleias, falhas de rede e rotas profundas da SPA.
- O comando de smoke da API possui URL remota padrão. Se utilizado, informe explicitamente SMOKE_API_URL de homologação; revise seus endpoints antes da execução.
- Implantação e migração de banco são etapas separadas, com backup e validação de restauração. Nenhum deploy foi executado para preparar este guia.
