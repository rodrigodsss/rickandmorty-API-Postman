# 🛸 Rick and Morty API — Automação de Testes com Postman

![Rick and Morty API](https://img.shields.io/badge/API-Rick%20%26%20Morty-brightgreen?style=for-the-badge)
![Postman](https://img.shields.io/badge/Postman-Collection-FF6C37?style=for-the-badge&logo=postman&logoColor=white)
![Tests](https://img.shields.io/badge/Testes-67%20Automatizados-blue?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Ativo-success?style=for-the-badge)

> Collection completa de testes automatizados para a [Rick and Morty API](https://rickandmortyapi.com), cobrindo todos os endpoints REST disponíveis com validações de schema, dados e comportamentos de erro.

---

## 📋 Índice

- [Sobre o Projeto](#-sobre-o-projeto)
- [Tecnologias](#-tecnologias)
- [Estrutura da Collection](#-estrutura-da-collection)
- [Endpoints Cobertos](#-endpoints-cobertos)
- [Testes Implementados](#-testes-implementados)
- [Como Usar](#-como-usar)
- [Variáveis de Coleção](#-variáveis-de-coleção)
- [Evidências](#-evidências)
- [Autor](#-autor)

---

## 🎯 Sobre o Projeto

Este projeto é uma automação de testes de API desenvolvida para fins de portfólio profissional na área de **Quality Assurance (QA)**. A [Rick and Morty API](https://rickandmortyapi.com) é uma API REST pública baseada na série animada de mesmo nome, e foi escolhida por possuir endpoints bem documentados, sem necessidade de autenticação e com respostas JSON ricas para validação.

### Objetivos

- Demonstrar domínio em testes de API com Postman
- Cobertura de cenários positivos e negativos (happy path + error path)
- Validação de contrato (schema), dados e desempenho
- Uso de variáveis, scripts de pré-requisito e scripts de teste
- Organização profissional de uma collection para portfólio

---

## 🛠 Tecnologias

| Ferramenta | Versão | Uso |
|---|---|---|
| [Postman](https://www.postman.com/) | v10+ | Criação e execução da collection |
| JavaScript (Chai.js) | ES6 | Scripts de teste (`pm.test`) |
| Rick and Morty REST API | v1 | API alvo dos testes |

---

## 📁 Estrutura da Collection

```
🛸 Rick and Morty API — Portfolio Collection
│
├── 👤 Characters
│   ├── GET - Listar Todos os Personagens
│   ├── GET - Buscar Personagem por ID
│   ├── GET - Múltiplos Personagens por ID
│   ├── GET - Filtrar por Nome
│   ├── GET - Filtrar por Status (Alive)
│   ├── GET - Filtrar por Espécie (Human)
│   ├── GET - Filtro Combinado (Status + Gênero)
│   └── GET - Personagem Inexistente (404) ⚠️
│
├── 🌍 Locations
│   ├── GET - Listar Todas as Localizações
│   ├── GET - Buscar Localização por ID
│   ├── GET - Múltiplas Localizações por ID
│   ├── GET - Filtrar por Nome
│   ├── GET - Filtrar por Tipo (Planet)
│   └── GET - Localização Inexistente (404) ⚠️
│
├── 📺 Episodes
│   ├── GET - Listar Todos os Episódios
│   ├── GET - Buscar Episódio por ID
│   ├── GET - Múltiplos Episódios por ID
│   ├── GET - Filtrar por Nome
│   ├── GET - Filtrar por Temporada (S02)
│   └── GET - Episódio Inexistente (404) ⚠️
│
└── 🔗 Base URL
    └── GET - Todos os Recursos Disponíveis
```

> ⚠️ Requests marcados testam cenários de erro esperados (HTTP 404)

---

## 🌐 Endpoints Cobertos

### Base URL
```
https://rickandmortyapi.com/api
```

| Recurso | Endpoint | Método |
|---|---|---|
| Todos os recursos | `/` | GET |
| Personagens | `/character` | GET |
| Personagem por ID | `/character/{id}` | GET |
| Múltiplos personagens | `/character/1,2,3` | GET |
| Localizações | `/location` | GET |
| Localização por ID | `/location/{id}` | GET |
| Múltiplas localizações | `/location/1,2,3` | GET |
| Episódios | `/episode` | GET |
| Episódio por ID | `/episode/{id}` | GET |
| Múltiplos episódios | `/episode/1,2,3` | GET |

### Query Parameters suportados

| Recurso | Parâmetro | Exemplo |
|---|---|---|
| Characters | `name`, `status`, `species`, `gender`, `type` | `?status=alive&gender=female` |
| Locations | `name`, `type`, `dimension` | `?type=Planet` |
| Episodes | `name`, `episode` | `?episode=S02` |

---

## ✅ Testes Implementados

Cada request possui um conjunto de testes automatizados. Abaixo estão as categorias de validações:

### 🔵 Validações de HTTP

```javascript
pm.test('Status code é 200', function () {
    pm.response.to.have.status(200);
});

pm.test('Content-Type é application/json', function () {
    pm.expect(pm.response.headers.get('Content-Type')).to.include('application/json');
});

pm.test('Tempo de resposta menor que 3000ms', function () {
    pm.expect(pm.response.responseTime).to.be.below(3000);
});
```

### 🟢 Validações de Schema

```javascript
pm.test('Primeiro personagem possui campos obrigatórios', function () {
    const character = pm.response.json().results[0];
    pm.expect(character).to.have.property('id');
    pm.expect(character).to.have.property('name');
    pm.expect(character).to.have.property('status');
    pm.expect(character).to.have.property('species');
    pm.expect(character).to.have.property('image');
    pm.expect(character).to.have.property('episode');
});
```

### 🟡 Validações de Dados

```javascript
pm.test('Status do personagem é Alive, Dead ou unknown', function () {
    const status = pm.response.json().status;
    pm.expect(['Alive', 'Dead', 'unknown']).to.include(status);
});

pm.test('Formato do código do episódio é válido (SxxExx)', function () {
    pm.expect(episode.episode).to.match(/^S[0-9]{2}E[0-9]{2}$/);
});
```

### 🔴 Validações de Erro (Cenários Negativos)

```javascript
pm.test('Status code é 404 para ID inexistente', function () {
    pm.response.to.have.status(404);
});

pm.test('Mensagem de erro está presente', function () {
    const jsonData = pm.response.json();
    pm.expect(jsonData).to.have.property('error');
    pm.expect(jsonData.error).to.eql('Character not found');
});
```

### 📊 Resumo de Cobertura

| Categoria de Teste | Quantidade |
|---|---|
| Validação de status HTTP (200) | 19 |
| Validação de status HTTP (404) | 3 |
| Validação de Content-Type | 4 |
| Validação de tempo de resposta | 4 |
| Validação de schema (campos) | 12 |
| Validação de dados/valores | 18 |
| Validação de formato (regex) | 2 |
| Variáveis dinâmicas salvas | 1 |
| **Total de testes** | **~63** |

---

## 🚀 Como Usar

### Pré-requisitos

- [Postman](https://www.postman.com/downloads/) instalado (versão 10 ou superior)
- Conexão com a internet (API pública, sem autenticação)

### Passo a passo

**1. Clone ou baixe o repositório**
```bash
git clone https://github.com/rodrigodsss/rickandmorty-API-Postman.git
```

**2. Importe a collection no Postman**

- Abra o Postman
- Clique em **Import** (canto superior esquerdo)
- Selecione o arquivo `RickAndMorty_API_Collection.postman_collection.json`
- Clique em **Import**

**3. Execute os testes**

**Opção A — Request individual:**
- Expanda a collection na sidebar
- Clique em qualquer request
- Clique em **Send**
- Visualize os resultados na aba **Test Results**

**Opção B — Collection Runner (todos de uma vez):**
- Clique com o botão direito na collection
- Selecione **Run collection**
- Clique em **Run Rick and Morty API**
- Acompanhe os resultados em tempo real

---

## ⚙️ Variáveis de Coleção

As variáveis abaixo são configuradas automaticamente ou podem ser ajustadas manualmente:

| Variável | Valor Padrão | Descrição |
|---|---|---|
| `baseUrl` | `https://rickandmortyapi.com/api` | URL base da API |
| `characterId` | `1` | ID padrão para testes de personagem |
| `locationId` | `1` | ID padrão para testes de localização |
| `episodeId` | `1` | ID padrão para testes de episódio |
| `totalCharacters` | *(dinâmico)* | Preenchido automaticamente após `GET /character` |

Para alterar, vá em: **Collection → Variables → Edit**

---

## 📌 Observações Técnicas

- A API não requer autenticação (chave de API ou token)
- Todos os endpoints são somente leitura (`GET`)
- A paginação retorna 20 itens por página por padrão
- O parâmetro `page` pode ser utilizado para navegar: `?page=2`
- Filtros são case-insensitive para o campo `name`
- IDs múltiplos são separados por vírgula diretamente na URL: `/character/1,2,3`

---

## 📂 Estrutura do Repositório

```
rick-and-morty-postman/
│
├── RickAndMorty_API_Collection.postman_collection.json
└── README.md
```

---

## 👤 Autor

Desenvolvido como projeto de portfólio em **Automação de Testes de API**.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Conectar-0077B5?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/rodrigo-sousa-qa/)
[![GitHub](https://img.shields.io/badge/GitHub-Perfil-181717?style=for-the-badge&logo=github)](https://github.com/rodrigodsss)

---

## 📄 Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

---

> **API:** [rickandmortyapi.com](https://rickandmortyapi.com) — Criada por Axel Fuhrmann. Rick and Morty é criado por Justin Roiland e Dan Harmon para Adult Swim.
