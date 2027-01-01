# mkit

Kit de marketing para restaurantes: materiais digitais e físicos (post, cartaz, promoção), categorias, calendário editorial, geração a partir de modelos, exportação (texto, imagem e PDF gerados no navegador), lixeira recuperável e métricas de uso, oferecido aos restaurantes parceiros da plataforma.

## Estado

Ideia preservada, fora do ERP/PDV por enquanto. O MKit nasceu dentro do repositório do Delivery; em 31 de dezembro de 2026 Bruno decidiu resetar o Delivery e reconstruí-lo a partir do ERP/PDV, que já funciona, e guardar o MKit em repositório próprio para não se perder nem travar esse caminho. Este repositório é essa preservação: o material que já existia, copiado como estava, sem feature nova.

Quando o MKit voltar, ele volta daqui.

## O que tem aqui

A estrutura espelha a do repositório de origem, para o material continuar legível no contexto em que foi escrito:

| Pasta                          | Conteúdo                                                                                                                              |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------- |
| `apps/web/app/mkit`            | Telas do MKit no Next.js: página de apresentação, materiais (painel, formulário de geração, seção de calendário) e rota de calendário |
| `apps/web/lib`                 | Lógica do navegador: calendário editorial, renderização/exportação de imagem e PDF, compartilhamento                                  |
| `apps/web/tests/unit`          | Testes unitários da lógica do navegador                                                                                               |
| `apps/api/src`                 | Rotas e regras da API do MKit e os modelos de geração de material                                                                     |
| `apps/api/migrations`          | Migrações do banco (D1/SQLite): materiais, eventos de calendário, categorias, meio digital/físico e lixeira                           |
| `apps/api/migrations-rollback` | Rollbacks das mesmas migrações                                                                                                        |
| `apps/api/test`                | Testes da API: materiais, editorial e métricas                                                                                        |
| `packages/contracts/src`       | Contratos zod do MKit: tipos de material, meio, status, criação e atualização                                                         |

## Dependências do repositório de origem

Este material não roda sozinho ainda; ele foi extraído, não desacoplado. No Delivery ele dependia de:

- `@delivery/contracts` e `@delivery/domain` (contratos e regras puras, incluindo `sanitizeText`);
- schema e autenticação da API (`db/schema`, `db/orders-schema`, `auth`), com Drizzle sobre D1 e a tabela `restaurants`;
- componentes de interface do app web (`@/components/ui/*`) e `lucide-react`.

Desacoplar isso é trabalho da retomada, não desta preservação.

## Formatação

Pre-commit com formatador (Prettier, mesmo estilo do repositório de origem: sem ponto e vírgula, largura 120):

```sh
pre-commit install
pre-commit run --all-files
```
