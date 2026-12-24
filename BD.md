# Planejamento — Banco de Dados

## Tecnologias

| Tecnologia | Uso |
|---|---|
| PostgreSQL | Banco de dados |
| Prisma | ORM |

## Tabelas e Campos

### User

| Campo | Tipo | Restrição | Descrição |
|---|---|---|---|
| `id` | UUID | Chave primária | Identificador único do usuário |
| `name` | VARCHAR | Obrigatório | Nome do usuário |
| `email` | VARCHAR | Único e obrigatório | E-mail do usuário |
| `passwordHash` | VARCHAR | Obrigatório | Hash seguro da senha |
| `role` | ENUM | Obrigatório | `STUDENT`, `INSTRUCTOR` ou `ADMIN` |
| `createdAt` | TIMESTAMP | Obrigatório | Data de criação |
| `updatedAt` | TIMESTAMP | Obrigatório | Data de atualização |

### Category

| Campo | Tipo | Restrição | Descrição |
|---|---|---|---|
| `id` | UUID | Chave primária | Identificador único da categoria |
| `name` | VARCHAR | Único e obrigatório | Nome da categoria |
| `slug` | VARCHAR | Único e obrigatório | Identificador da categoria para URL |
| `createdAt` | TIMESTAMP | Obrigatório | Data de criação |

### Course

| Campo | Tipo | Restrição | Descrição |
|---|---|---|---|
| `id` | UUID | Chave primária | Identificador único do curso |
| `instructorId` | UUID | FK para `User.id`, obrigatório | Instrutor responsável pelo curso |
| `categoryId` | UUID | FK para `Category.id`, opcional | Categoria do curso |
| `title` | VARCHAR | Obrigatório | Título do curso |
| `slug` | VARCHAR | Único e obrigatório | Identificador do curso para URL |
| `description` | TEXT | Obrigatório | Descrição do curso |
| `price` | INTEGER | Obrigatório | Valor em centavos |
| `coverImageKey` | VARCHAR | Opcional | Chave ou caminho da imagem de capa |
| `status` | ENUM | Obrigatório | `DRAFT`, `PUBLISHED` ou `ARCHIVED` |
| `createdAt` | TIMESTAMP | Obrigatório | Data de criação |
| `updatedAt` | TIMESTAMP | Obrigatório | Data de atualização |

### Lesson

| Campo | Tipo | Restrição | Descrição |
|---|---|---|---|
| `id` | UUID | Chave primária | Identificador único da aula |
| `courseId` | UUID | FK para `Course.id`, obrigatório | Curso ao qual a aula pertence |
| `title` | VARCHAR | Obrigatório | Título da aula |
| `description` | TEXT | Opcional | Descrição da aula |
| `videoKey` | VARCHAR | Obrigatório | Chave ou caminho do vídeo no armazenamento |
| `position` | INTEGER | Obrigatório | Posição da aula dentro do curso |
| `durationSeconds` | INTEGER | Opcional | Duração da aula em segundos |
| `createdAt` | TIMESTAMP | Obrigatório | Data de criação |
| `updatedAt` | TIMESTAMP | Obrigatório | Data de atualização |

### Purchase

| Campo | Tipo | Restrição | Descrição |
|---|---|---|---|
| `id` | UUID | Chave primária | Identificador único da compra |
| `userId` | UUID | FK para `User.id`, obrigatório | Usuário que realizou a compra |
| `courseId` | UUID | FK para `Course.id`, obrigatório | Curso adquirido |
| `amount` | INTEGER | Obrigatório | Valor cobrado em centavos |
| `status` | ENUM | Obrigatório | `PENDING`, `PAID`, `CANCELLED` ou `REFUNDED` |
| `idempotencyKey` | VARCHAR | Único e obrigatório | Evita registrar duas vezes a mesma solicitação |
| `createdAt` | TIMESTAMP | Obrigatório | Data de criação |
| `updatedAt` | TIMESTAMP | Obrigatório | Data de atualização |

### Enrollment

| Campo | Tipo | Restrição | Descrição |
|---|---|---|---|
| `id` | UUID | Chave primária | Identificador único da matrícula |
| `userId` | UUID | FK para `User.id`, obrigatório | Usuário matriculado |
| `courseId` | UUID | FK para `Course.id`, obrigatório | Curso da matrícula |
| `purchaseId` | UUID | FK para `Purchase.id`, opcional | Compra relacionada à matrícula |
| `createdAt` | TIMESTAMP | Obrigatório | Data de criação da matrícula |

### LessonProgress

| Campo | Tipo | Restrição | Descrição |
|---|---|---|---|
| `id` | UUID | Chave primária | Identificador único do progresso |
| `userId` | UUID | FK para `User.id`, obrigatório | Usuário cujo progresso está sendo registrado |
| `lessonId` | UUID | FK para `Lesson.id`, obrigatório | Aula associada ao progresso |
| `completedAt` | TIMESTAMP | Opcional | Data de conclusão da aula |
| `updatedAt` | TIMESTAMP | Obrigatório | Data de atualização do progresso |

## Relacionamentos Principais

| Origem | Cardinalidade | Destino | Descrição |
|---|---|---|---|
| `User` | 1:N | `Course` | Um instrutor pode criar vários cursos |
| `Category` | 1:N | `Course` | Uma categoria pode agrupar vários cursos |
| `Course` | 1:N | `Lesson` | Um curso pode possuir várias aulas |
| `User` | 1:N | `Purchase` | Um usuário pode realizar várias compras |
| `Course` | 1:N | `Purchase` | Um curso pode ser comprado por vários usuários |
| `User` | N:N | `Course` | Relação feita por meio de `Enrollment` |
| `User` | N:N | `Lesson` | Relação feita por meio de `LessonProgress` |
| `User` | 1:N | `Review` | Um usuário pode escrever várias avaliações |
| `Course` | 1:N | `Review` | Um curso pode receber várias avaliações |

## Regras Importantes

| Nº | Regra |
|---|---|
| 1 | Somente `ADMIN` pode criar e modificar cursos |
| 2 | Somente cursos com status `PUBLISHED` devem aparecer no catálogo público |
| 3 | Somente alunos matriculados podem acessar aulas privadas |
| 4 | O servidor deve verificar a matrícula em toda requisição protegida de aula |
| 5 | Não confiar no preço enviado pelo navegador: buscar o preço atual no banco e registrar o valor cobrado no servidor |
| 6 | Validar se a aula pertence ao curso indicado na URL |
| 7 | Nunca armazenar senhas em texto puro; guardar apenas um hash seguro |
| 8 | Usar inteiro em centavos ou `Decimal` para valores monetários; não usar `Float` |
| 9 | Aplicar paginação e limites nas listagens |
