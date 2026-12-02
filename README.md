# EduPresença — Sistema de Gestão Acadêmica
## Integrante

- Igor Leite

## Sobre o projeto

O EduPresença é um projeto desenvolvido para a disciplina de Sistemas Distribuídos e Mobile.

A ideia foi criar uma aplicação com uma proposta voltada ao ambiente acadêmico, utilizando uma interface simples e organizada. Durante o desenvolvimento, trabalhei tanto na parte visual quanto na comunicação entre o frontend e a API.

O sistema permite cadastrar, visualizar, editar e excluir registros. Também conta com um banco de dados para armazenar as informações, evitando que os dados sejam perdidos ao fechar a aplicação.

Além da aplicação principal, o projeto foi utilizado para colocar em prática outros conteúdos da disciplina, como organização do código em camadas, utilização do Nginx e monitoramento com Prometheus e Grafana.

## Tecnologias utilizadas

As principais tecnologias utilizadas no desenvolvimento foram:

- **Python e FastAPI:** responsáveis pelo funcionamento da API.
- **SQLite:** utilizado para armazenar os registros.
- **HTML, CSS e JavaScript:** utilizados na criação da interface.
- **Uvicorn:** responsável por executar a aplicação.
- **Nginx:** utilizado para trabalhar com proxy reverso e balanceamento de carga.
- **Prometheus:** utilizado para coletar métricas da API.
- **Grafana:** utilizado para visualizar as informações em dashboards.
- **Loguru:** utilizado para registrar informações e erros.
- **Docker Compose:** utilizado para executar os serviços de monitoramento.

## Funcionalidades

Na interface do EduPresença, é possível realizar as seguintes operações:

- Cadastrar novos registros.
- Visualizar os registros cadastrados.
- Editar informações de um registro.
- Cancelar uma edição antes de salvar.
- Excluir registros.
- Alterar o status entre ativo e inativo.

A interface foi desenvolvida com uma identidade visual acadêmica, buscando deixar a utilização mais agradável e organizada.

## Organização dos arquivos

Para facilitar a manutenção e a compreensão do projeto, o código foi dividido em arquivos com responsabilidades diferentes.

- `app/main.py`: inicialização da aplicação FastAPI.
- `app/database.py`: conexão com o banco de dados e criação das tabelas.
- `app/models.py`: definição dos modelos de dados.
- `app/routes/registros.py`: operações relacionadas aos registros.
- `app/routes/frontend/index.html`: página principal do EduPresença.
- `monitoring/prometheus.yml`: configuração do Prometheus.
- `docker-compose.yml`: configuração dos serviços de monitoramento.
- `nginx/nginx.conf`: configuração do Nginx.

## Como executar o projeto

Para executar a aplicação, é necessário ter Python e o gerenciador de pacotes `uv` instalados.

Primeiro, abra o terminal na pasta do projeto e execute:

```bash
pip install uv
uv sync
```

Depois, inicie a API com o comando:

```bash
uv run uvicorn app.main:app --host 0.0.0.0 --port 8000
```

Com o servidor iniciado, a aplicação ficará disponível na porta 8000.

## Documentação da API

Durante o desenvolvimento, utilizei a documentação automática do FastAPI para visualizar e testar as operações disponíveis.

Com a API em execução, basta acessar:

`http://localhost:8000/docs`

A documentação permite testar as rotas sem precisar utilizar outra ferramenta.

| Método | Endpoint | Função |
|---|---|---|
| POST | `/registros` | Cadastrar um registro |
| GET | `/registros` | Listar os registros |
| GET | `/registros/{id}` | Consultar um registro específico |
| PUT | `/registros/{id}` | Editar um registro |
| DELETE | `/registros/{id}` | Excluir um registro |

## Atividade com Nginx

Outra parte desenvolvida no projeto foi a configuração do Nginx.

Nessa etapa, trabalhei com o conceito de proxy reverso, utilizando o Nginx para receber as requisições e encaminhá-las para as instâncias da API.

Também foram explorados:

- Balanceamento de carga entre duas instâncias.
- Cache de respostas HTTP.
- Limitação da quantidade de requisições.

Essa atividade ajudou a entender melhor como um intermediário pode organizar e distribuir o acesso a uma aplicação.

## Observabilidade com Prometheus e Grafana

Também implementei recursos de observabilidade para acompanhar o funcionamento da API.

O Prometheus ficou responsável por coletar as métricas disponibilizadas pela aplicação, enquanto o Grafana foi utilizado para apresentar essas informações em um dashboard.

A API disponibiliza as métricas pelo endpoint:

`/metrics`

No dashboard do Grafana, foram trabalhados três indicadores:

- **Vazão:** quantidade de requisições processadas.
- **Taxa de erros:** respostas HTTP com códigos 4xx e 5xx.
- **Latência média:** tempo de resposta das requisições.
### Consultas utilizadas no Grafana

**1. Vazão de requisições**
```promql
sum(rate(http_requests_total[5m]))
sum(rate(http_requests_total{status=~"4xx|5xx"}[5m]))

sum(rate(http_request_duration_seconds_sum[5m]))
/
sum(rate(http_request_duration_seconds_count[5m]))



Para executar os serviços de monitoramento, utilizei:

```bash
docker compose up -d
```

Os serviços ficam disponíveis nas seguintes portas:

- API: 8000.
- Prometheus: 9090.
- Grafana: 3000.

## Considerações finais

O desenvolvimento deste projeto foi uma oportunidade de colocar em prática os conteúdos estudados durante a disciplina.

Ao longo das atividades, trabalhei com criação de APIs, banco de dados, organização dos arquivos, interface web, Nginx e ferramentas de monitoramento.

Além de desenvolver as funcionalidades, também pude entender melhor como as diferentes partes de uma aplicação se comunicam e como acompanhar seu funcionamento.

O EduPresença reúne esse aprendizado em um projeto que foi sendo desenvolvido e aprimorado ao longo das atividades da disciplina.
## Integração entre Frontend e Backend

O frontend foi desenvolvido com HTML, CSS e JavaScript e se comunica diretamente com a API criada em FastAPI por meio de requisições HTTP utilizando `fetch()`.

As operações permitem cadastrar, listar, editar e excluir registros. Os dados são processados pelo backend e armazenados no banco de dados SQLite.
## Códigos de Status HTTP

A API utiliza códigos HTTP para indicar o resultado das operações:

| Código | Significado | Quando ocorre |
|---|---|---|
| 200 | OK | Consulta, edição ou exclusão realizada com sucesso |
| 201 | Created | Registro cadastrado com sucesso |
| 400 | Bad Request | Dados inválidos ou título vazio |
| 404 | Not Found | Registro não encontrado |
| 500 | Internal Server Error | Erro interno durante o processamento |