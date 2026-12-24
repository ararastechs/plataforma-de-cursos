# Planejamento — Rotas da API

## Tecnologias

| Camada | Tecnologia |
|---|---|
| Back-end | Node.js |
| Framework | Express |

## Autenticação

| Método | Rota | Acesso | Responsabilidade |
|---|---|---|---|
| `POST` | `/auth/register` | Público | Criar conta de aluno |
| `POST` | `/auth/login` | Público | Autenticar usuário |
| `POST` | `/auth/logout` | Autenticado | Encerrar sessão |
| `GET` | `/auth/me` | Autenticado | Consultar usuário autenticado |

## Usuários

| Método | Rota | Acesso | Responsabilidade |
|---|---|---|---|
| `GET` | `/users/me` | Autenticado | Consultar próprio perfil |
| `PATCH` | `/users/me` | Autenticado | Atualizar próprio perfil |
| `PATCH` | `/users/:id/role` | `ADMIN` | Alterar função de um usuário |
| `GET` | `/users` | `ADMIN` | Listar usuários com paginação |
| `GET` | `/users/:id` | `ADMIN` | Consultar usuário |
| `DELETE` | `/users/:id` | `ADMIN` | Desativar ou excluir usuário conforme a política |

## Cursos

| Método | Rota | Acesso | Responsabilidade |
|---|---|---|---|
| `GET` | `/courses` | Público | Listar cursos publicados |
| `GET` | `/courses/:courseId` | Público | Consultar detalhes de curso publicado |
| `POST` | `/courses` | `INSTRUCTOR` ou `ADMIN` | Criar curso |
| `PATCH` | `/courses/:courseId` | Dono do curso ou `ADMIN` | Atualizar curso |
| `DELETE` | `/courses/:courseId` | Dono do curso ou `ADMIN` | Excluir ou arquivar curso |
| `PATCH` | `/courses/:courseId/publish` | Dono do curso ou `ADMIN` | Publicar curso após validações |

## Aulas

| Método | Rota | Acesso | Responsabilidade |
|---|---|---|---|
| `GET` | `/courses/:courseId/lessons` | Público para prévias; matriculado para conteúdo completo | Listar aulas |
| `POST` | `/courses/:courseId/lessons` | Dono do curso ou `ADMIN` | Criar aula |
| `GET` | `/lessons/:lessonId` | Matriculado, dono do curso ou `ADMIN` | Consultar aula |
| `PATCH` | `/lessons/:lessonId` | Dono do curso ou `ADMIN` | Atualizar aula |
| `DELETE` | `/lessons/:lessonId` | Dono do curso ou `ADMIN` | Excluir aula |

## Compras e Matrículas

| Método | Rota | Acesso | Responsabilidade |
|---|---|---|---|
| `POST` | `/courses/:courseId/purchases` | `STUDENT` | Iniciar compra simulada |
| `GET` | `/purchases/me` | Autenticado | Consultar próprias compras |
| `GET` | `/purchases/:purchaseId` | Dono da compra ou `ADMIN` | Consultar compra |
| `POST` | `/purchases/:purchaseId/confirm` | Fluxo interno/admin de simulação | Simular confirmação de pagamento |
| `GET` | `/enrollments/me` | `STUDENT` | Listar cursos em que está matriculado |
| `GET` | `/courses/:courseId/enrollment` | `STUDENT` | Verificar própria matrícula |

## Progresso

| Método | Rota | Acesso | Responsabilidade |
|---|---|---|---|
| `GET` | `/courses/:courseId/progress` | Matriculado | Consultar progresso no curso |
| `PUT` | `/lessons/:lessonId/progress` | Matriculado | Marcar aula como concluída ou atualizar progresso |

## Categorias

| Método | Rota | Acesso | Responsabilidade |
|---|---|---|---|
| `GET` | `/categories` | Público | Listar categorias |
| `POST` | `/categories` | `ADMIN` | Criar categoria |
| `PATCH` | `/categories/:categoryId` | `ADMIN` | Atualizar categoria |
| `DELETE` | `/categories/:categoryId` | `ADMIN` | Excluir categoria, respeitando cursos associados |

## Regras Gerais de Segurança

| Nº | Regra |
|---|---|
| 1 | Autenticar o usuário antes de acessar rotas privadas |
| 2 | Verificar a função e a propriedade do recurso em cada operação protegida |
| 3 | Nunca confiar em `role`, `userId`, preço ou status de pagamento enviados pelo cliente |
| 4 | Validar e normalizar os dados de entrada |
| 5 | Limitar tamanho das requisições e frequência das tentativas de login |
| 6 | Usar transações nas operações que alteram compra e matrícula |
| 7 | Não retornar `passwordHash` nas respostas |
| 8 | Padronizar status HTTP e mensagens de erro |
| 9 | Documentar a API com OpenAPI/Swagger |
| 10 | Escrever testes para cenários de autorização, principalmente tentativas de acesso indevido |

## Ordem de Implementação Sugerida

| Ordem | Etapa |
|---|---|
| 1 | Autenticação e perfil |
| 2 | Cursos e aulas (CRUD e permissões) |
| 3 | Catálogo público |
| 4 | Compra simulada e matrícula |
| 5 | Proteção de acesso às aulas |
| 6 | Progresso do aluno |
| 7 | Categorias, avaliações e funcionalidades adicionais |
