```markdown
# ⚙️ SENAI Maintenance Flow

Sistema web desenvolvido em **Laravel** para a gestão e monitoramento de manutenção fabril (baseado em TPM - Manutenção Produtiva Total), permitindo o controle rigoroso de ativos industriais, máquinas, criticidades e o fluxo completo de Ordens de Serviço (O.S.).

---

## 🚀 Funcionalidades Principais

* **Painel de Controle (Dashboard):** Visão executiva com indicadores-chave de desempenho (KPIs) em tempo real sobre a disponibilidade da planta e chamados críticos.
* **Catálogo de Equipamentos:** Inventário detalhado de máquinas, controle de TAGs de patrimônio, setores fabris, níveis de criticidade e status operacionais.
* **Gestão de Ordens de Serviço (O.S.):** Abertura, acompanhamento de prazos, tipos de intervenção (Preventiva, Corretiva, Preditiva), prioridades e técnicos responsáveis.
* **Componentes Blade Reutilizáveis:** Arquitetura limpa utilizando componentes Blade para cartões de KPI, etiquetas dinâmicas de status e prioridade, e alertas do sistema.

---

## 🛠️ Tecnologias Utilizadas

* **PHP 8.2+**
* **Laravel 10 / 11 / 13**
* **PostgreSQL** (Banco de dados relacional)
* **Blade Templating Engine**
* **HTML5 & CSS3** (Interface responsiva e moderna com tema industrial escuro)

---

## 📂 Estrutura do Projeto

```text
senai-maintenance-flow/
├── app/
│   ├── Http/Controllers/       <- Controladores (Dashboard, Equipamentos, Ordens)
│   └── Models/                 <- Modelos Eloquent (Equipamento, OrdemServico)
├── database/
│   └── migrations/             <- Migrações do PostgreSQL
├── resources/
│   └── views/
│       ├── components/         <- Componentes visuais reutilizáveis (KPIs, Badges, Alerta)
│       ├── dashboard/          <- Painel de controle executivo
│       ├── equipamentos/       <- Gestão e inventário de máquinas
│       ├── ordens/             <- Gestão de chamados e O.S.
│       └── layouts/            <- Layout mestre compartilhado
└── routes/
    └── web.php                 <- Rotas da aplicação

```

---

## 📦 Como Instalar e Executar o Projeto

### 1. Clonar o repositório e instalar dependências

```bash
git clone [https://github.com/seu-usuario/senai-maintenance-flow.git](https://github.com/seu-usuario/senai-maintenance-flow.git)
cd senai-maintenance-flow
composer install

```

### 2. Configurar o arquivo de ambiente

```bash
cp .env.example .env
php artisan key:generate

```

### 3. Configurar o Banco de Dados (PostgreSQL)

Crie o banco de dados no PostgreSQL:

```sql
CREATE DATABASE senai_maintenance_flow;

```

Edite o arquivo `.env` com as suas credenciais:

```env
DB_CONNECTION=pgsql
DB_HOST=127.0.0.1
DB_PORT=5432
DB_DATABASE=senai_maintenance_flow
DB_USERNAME=postgres
DB_PASSWORD=sua_senha

```

### 4. Executar as Migrations

```bash
php artisan migrate

```

### 5. Iniciar o Servidor de Desenvolvimento

```bash
php artisan serve

```

Acesse no navegador: `http://127.0.0.1:8000`

---

## 📝 Rotas da Aplicação

| Método | Rota | Descrição |
| --- | --- | --- |
| `GET` | `/` | Painel Geral / Dashboard com KPIs |
| `GET / POST` | `/equipamentos` | Listagem e cadastro de novos equipamentos |
| `GET / PUT / DELETE` | `/equipamentos/{id}` | Edição, atualização e remoção de máquinas |
| `GET / POST` | `/ordens` | Listagem e abertura de Ordens de Serviço |
| `GET / PUT` | `/ordens/{id}` | Ficha técnica e atualização de status de O.S. |

```

```

## 🧪 Roteiro de Testes e Validação (QA)

Abaixo está o checklist de validação funcional, de segurança e de arquitetura Blade para garantir que todas as entregas da aplicação estejam operando conforme o esperado.

### ✅ Teste 1 — Renderização do Painel Principal
* **Ação:** Acesse `http://localhost:8000/`.
* **Resultado Esperado:** O navegador é redirecionado automaticamente para `/dashboard`. Os 4 cartões de KPIs são renderizados via `<x-card-kpi>` exibindo suas respectivas cores e métricas.

![alt text](image.png)
---

### ✅ Teste 2 — Validação do Layout Mestre Compartilhado
* **Ação:** Navegue entre os links **Dashboard**, **Equipamentos** e **Ordens de Serviço** no menu.
* **Resultado Esperado:** A barra superior e o rodapé permanecem idênticos sem quebrar a estrutura básica, aplicando dinamicamente a classe CSS `.ativo` no link correspondente à rota atual (`request()->routeIs(...)`).

![alt text](image-1.png)
![alt text](image-2.png)
![alt text](image-3.png)
---

### ✅ Teste 3 — Auditoria de Laço e Alternância de Linhas com `$loop`
* **Ação:** Acesse `http://localhost:8000/equipamentos`.
* **Resultado Esperado:** A tabela de máquinas renderiza as linhas alternando as cores de fundo através de `$loop->even`, e o primeiro item da listagem exibe a etiqueta `[Top 1]` via `$loop->first`.

![alt text](image-4.png) - tabela vazia
![alt text](image-5.png) - quando adicionado um cadastro
---

### ✅ Teste 4 — Tratamento de Lista Vazia com `@forelse`
* **Ação:** Acesse `http://localhost:8000/ordens?status=inexistente`.
* **Resultado Esperado:** A view exibe a mensagem de feedback definida dentro do bloco `@empty`: *"Nenhuma ordem de serviço localizada com os critérios selecionados"*.

![alt text](image-6.png)
---

### ✅ Teste 5 — Auditoria de Defesa Ativa Contra XSS
* **Ação:** Cadastre uma nova O.S. pelo formulário em `/ordens/create` utilizando o seguinte payload no campo título:
  ```html
  <script>alert('Ataque XSS!');</script>
  ```

Em seguida, acesse `/ordens`.

* **Resultado Esperado:** O código HTML/JS é exibido literalmente no corpo da tabela como texto puro. Nenhum alerta é executado pelo navegador, comprovando a eficácia do escape automático (`{{ }}`) do Blade.

![alt text](image-7.png)
---

### ✅ Teste 6 — Inspeção das Views Compiladas em Cache

* **Ação:** Abra o diretório `storage/framework/views` no VS Code.
* **Resultado Esperado:** Presença de arquivos `.php` com hashes criptográficos gerados pelo motor do Blade contendo chamadas nativas de `echo e($variavel)`.

![alt text](image-8.png)
---

### ✅ Teste 7 — Teste do Comando de Limpeza de Cache

* **Ação:** Execute no terminal:
```bash
php artisan view:clear

```

* **Resultado Esperado:** O terminal retorna a mensagem `"Compiled views cleared successfully"`. Ao recarregar a página no navegador, novos arquivos compilados são gerados instantaneamente no diretório de cache.

![alt text](image-9.png)
---

### ✅ Teste 8 — Injeção Dinâmica de Scripts com `@push` e `@stack`

* **Ação:** Acesse a ficha técnica de uma O.S. cadastrada clicando em **Ver Ficha** em `http://localhost:8000/ordens`, abra o DevTools (`F12` ➔ aba **Elements**) e role até o final da tag `<body>`.
* **Resultado Esperado:** O bloco `<script>` responsável pelo botão de impressão foi injetado exatamente na posição marcada pela diretiva `@stack('scripts')` no layout mestre.

![alt text](image-10.png)


