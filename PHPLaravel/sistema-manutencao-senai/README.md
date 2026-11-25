# Sistema de Manueteção SENAI - estudo do View Blade

## Criação do Projeto usando composer

```bash
composer create-project laravel/laravel sistema-manutencao-senai
```

## configurar `.env`

inserir as informações da base dados e a chave de criptografia caso necessário

```ini
DB_CONNECTION=pgsql
DB_HOST=127.0.0.1
DB_PORT=5432
DB_DATABASE=manutencao_senai
DB_USERNAME=postgres
DB_PASSWORD=postgres
```
>[!OBS]
> Criar o banco de dados `CREATE DATABASE manutencao_senai´

## Camada de modelos de domínio (`app/Models`)
Os models são reponsáveis por encapsular as regaras de negóco da aplicação, méodos de consulta e consistência dos dados


```mermaid
erDiagram

    Equipamento {
        bigint id PK
        string tag UK
        string nome
        string setor
        string criticidade
        string status
        datetime created_at
    }

    OrdensServico {
        bigint id PK
        string codigo UK
        string titulo
        bigint equipamento_id FK
        string tipo
        string prioridade
        string status
        string tecnico
        datetime data_abertura
        datetime prazo_limite
        datetime created_at
        datetime updated_at
    } 

    Equipamento ||--o{ OrdenServico : "possui"

```

Comando no artisan
`php artisan make:model Equipamento -m`
`php artisan make:model OrdemServico -m`

## Criação da camda de Controllers (`app/Http/Controllers`)

São métodos que aplicam a injeção de dependências e organizam a lógica antes de invocar a view correspondente

`php artisan make:controller DashboardController --resource`
`php artisan make:controller EquipamentoController --resource`
`php artisan make:controller OrdemServiocoController --resource`

