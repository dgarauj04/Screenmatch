# Screenmatch 🎬

O **Screenmatch** é uma aplicação Java desenvolvida para buscar informações sobre séries e episódios através da API do OMDB. O projeto permite converter dados JSON em objetos Java, manipular coleções de dados, realizar filtragens avançadas e persistir informações em um banco de dados relacional.

## 📋 Funcionalidades

- **Busca de Séries:** Consulta séries pelo nome diretamente na API externa.
- **Detalhamento de Temporadas:** Busca automática de todos os episódios e temporadas vinculados à série.
- **Top 5 Séries:** Listagem das melhores séries baseada na avaliação.
- **Filtros Personalizados:** Busca de séries por gênero, número de temporadas e avaliação mínima.
- **Histórico de Buscas:** Armazenamento das séries pesquisadas em banco de dados local para consulta offline.

## 🛠️ Tecnologias Utilizadas

* **Java 17:** Linguagem principal do projeto.
* **Spring Boot 3:** Framework para agilizar o desenvolvimento e gerenciamento de dependências.
* **Spring Data JPA:** Para abstração da camada de persistência e facilidade em consultas ao banco.
* **PostgreSQL:** Banco de dados relacional utilizado para armazenar os dados das séries.
* **Jackson:** Biblioteca para desserialização de dados JSON.
* **OMDB API:** Fonte de dados externa para informações de cinema e TV.

## 🚀 Como Executar o Projeto

1. **Clone o repositório:**
   ```bash
   git clone [https://github.com/dgarauj04/Screenmatch.git](https://github.com/dgarauj04/Screenmatch.git)
   ```
2. **Obtenha uma chave da API:**

* Crie uma conta em OMDb API.

* Obtenha sua API_KEY.

3. **Configure as Variáveis de Ambiente:** No seu sistema ou na IDE, configure as seguintes variáveis:

* DB_HOST: endereço do seu banco de dados.
* DB_USER: seu usuário do Postgres.
* DB_PASSWORD: sua senha do Postgres.
* OMDB_API_KEY: sua chave obtida no passo anterior.

4. **Execute a aplicação: Você pode rodar através da sua IDE favorita ou via terminal:**

```Bash
./mvnw spring-boot:run
``` 
   
