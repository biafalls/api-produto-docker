# 🐳 API Produto — Docker na prática para Backend Java

[![Java](https://img.shields.io/badge/Java-21-orange?logo=openjdk)](https://www.oracle.com/java/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3-brightgreen?logo=springboot)](https://spring.io/projects/spring-boot)
[![Docker](https://img.shields.io/badge/Docker-Containerização-2496ED?logo=docker)](https://www.docker.com/)
[![Docker Compose](https://img.shields.io/badge/Docker%20Compose-Orquestração-2496ED?logo=docker)](https://docs.docker.com/compose/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-4169E1?logo=postgresql)](https://www.postgresql.org/)

> Projeto desenvolvido durante o curso **Docker na prática para Backend Java**, da Alura, com foco na utilização de containers para estruturar e integrar ambientes de desenvolvimento de aplicações Backend Java.

---

## 📚 Sobre o projeto

Este repositório reúne a prática realizada durante o curso **[Docker na prática para Backend Java](https://cursos.alura.com.br/course/docker-desenvolvedores-java)**, da Alura.

O projeto utiliza como base uma **API de produtos desenvolvida com Java 21, Spring Boot 3 e Spring Cloud 2024**, que depende de diferentes serviços para seu funcionamento.

A proposta principal foi compreender como o **Docker pode ser utilizado no desenvolvimento Backend**, permitindo criar ambientes locais isolados e integrar serviços como banco de dados, mensageria, cache, armazenamento e monitoramento sem depender de instalações individuais desses recursos na máquina.

A prática evolui de uma aplicação Java executada localmente para um ambiente composto por múltiplos serviços, explorando a comunicação entre eles por meio de containers.

> 📌 **Contexto:** este é um projeto de estudo baseado na prática proposta pelo curso. O objetivo do repositório é registrar meu aprendizado e as tecnologias e conceitos trabalhados durante essa formação.

---

## 🎯 Objetivos de aprendizagem

Durante o desenvolvimento, os principais objetivos foram:

* Compreender os fundamentos do Docker e sua utilização no desenvolvimento Backend.
* Entender a diferença entre **imagens, containers e máquinas virtuais**.
* Criar ambientes de desenvolvimento mais isolados e consistentes.
* Trabalhar com imagens disponíveis no Docker Hub.
* Configurar serviços utilizando variáveis de ambiente.
* Integrar uma aplicação Spring Boot com serviços executados em containers.
* Orquestrar diferentes serviços utilizando Docker Compose.
* Criar imagens personalizadas para aplicações Java utilizando Dockerfile.
* Estabelecer comunicação entre diferentes containers.
* Trabalhar com persistência de dados em ambientes containerizados.
* Testar e depurar a aplicação durante sua execução.
* Utilizar containers para reproduzir uma infraestrutura local próxima da necessária pela aplicação.

---

# 🏗️ Arquitetura da aplicação

A aplicação utilizada no curso é uma **API responsável pelo gerenciamento de produtos**.

O projeto possui uma organização dividida em módulos, representada atualmente pelas pastas:

```text
api-produto-docker/
│
├── application/
├── domain/
├── infra/
├── Dockerfile
├── docker-compose.yml
└── pom.xml
```

Essa estrutura separa responsabilidades relacionadas à aplicação, ao domínio e à infraestrutura.

O repositório atual mantém essa organização em três módulos principais — `application`, `domain` e `infra` — além dos arquivos utilizados para configuração e execução do ambiente Docker.

---

## 🔗 Ecossistema utilizado

Ao longo da prática, a API foi integrada a diferentes serviços:

```text
                         ┌──────────────────────┐
                         │      API Produto     │
                         │   Java 21 + Spring   │
                         └──────────┬───────────┘
                                    │
              ┌─────────────────────┼─────────────────────┐
              │                     │                     │
              ▼                     ▼                     ▼
        PostgreSQL              RabbitMQ                Redis
        Banco de dados          Mensageria               Cache
              │
              │
              ├────────────── LocalStack
              │               Serviços AWS locais
              │
              └────────────── Zipkin
                              Monitoramento
```

Cada serviço possui uma responsabilidade específica dentro do ambiente da aplicação.

### 🐘 PostgreSQL

Utilizado como banco de dados da aplicação, permitindo trabalhar com persistência de informações em um ambiente executado por containers.

### 🐇 RabbitMQ

Utilizado para trabalhar com **mensageria**, permitindo explorar a comunicação assíncrona entre componentes e serviços.

### ⚡ Redis

Utilizado como serviço de **cache**, fazendo parte da infraestrutura necessária para a aplicação.

### ☁️ LocalStack

Utilizado para **simular serviços da AWS localmente**, permitindo desenvolver e testar integrações sem depender diretamente dos serviços reais da AWS durante a prática.

### 📊 Zipkin

Utilizado para **monitoramento e rastreamento das requisições**, auxiliando na observação do comportamento da aplicação distribuída.

---

# 🧰 Tecnologias e ferramentas

| Tecnologia/Ferramenta    | Utilização no projeto                           |
| ------------------------ | ----------------------------------------------- |
| ☕ **Java 21**            | Desenvolvimento da aplicação Backend            |
| 🌱 **Spring Boot 3**     | Construção da API                               |
| ☁️ **Spring Cloud 2024** | Recursos relacionados à integração da aplicação |
| 🐳 **Docker**            | Containerização e isolamento dos serviços       |
| 🧩 **Docker Compose**    | Orquestração do ambiente                        |
| 🐘 **PostgreSQL**        | Persistência de dados                           |
| 🐇 **RabbitMQ**          | Mensageria                                      |
| ⚡ **Redis**              | Cache                                           |
| ☁️ **LocalStack**        | Simulação local de serviços AWS                 |
| 📊 **Zipkin**            | Monitoramento e rastreamento                    |
| 💻 **IntelliJ IDEA**     | Desenvolvimento e debug                         |
| 📮 **Postman**           | Testes das requisições HTTP                     |
| 🔨 **Maven**             | Gerenciamento do projeto e build                |

---

# 🐳 Docker aplicado ao Backend Java

O principal aprendizado deste projeto foi perceber o Docker não apenas como uma ferramenta para "rodar aplicações", mas como uma forma de **estruturar o ambiente necessário para que uma aplicação Backend funcione**.

Uma aplicação pode depender de vários serviços:

```text
Aplicação Java
      │
      ├── Banco de dados
      ├── Mensageria
      ├── Cache
      ├── Armazenamento
      └── Monitoramento
```

Sem uma estratégia de isolamento, esses serviços poderiam precisar ser instalados e configurados individualmente na máquina de desenvolvimento.

Com Docker, cada serviço pode ser executado em seu próprio container:

```text
┌─────────────────────────────────────────────┐
│                  Docker                     │
│                                             │
│  ┌──────────┐ ┌─────────┐ ┌──────────┐     │
│  │PostgreSQL│ │RabbitMQ │ │  Redis   │ ... │
│  └──────────┘ └─────────┘ └──────────┘     │
│                                             │
└─────────────────────────────────────────────┘
```

Isso possibilita trabalhar com um ambiente mais previsível e reduz conflitos entre diferentes projetos e versões de serviços.

---

# 🖥️ Desenvolvimento do projeto

O ambiente de desenvolvimento foi configurado utilizando o **IntelliJ IDEA**, incluindo a importação do projeto, execução dos comandos Maven, acompanhamento da aplicação e utilização do debugger para investigar problemas durante a execução.

Durante a preparação do ambiente também foram trabalhados problemas relacionados à **JDK, inicialização da aplicação, configuração do DataSource e conexão com o banco de dados local**.

Essa etapa foi importante para compreender que a containerização não elimina a necessidade de configurar corretamente a aplicação: é necessário garantir que as configurações da aplicação e da infraestrutura estejam alinhadas.

---

## 💻 Ferramentas utilizadas na prática

Além do Docker e da IDE, o projeto utilizou ferramentas auxiliares para validar o funcionamento da aplicação.

### IntelliJ IDEA

Utilizado para:

* importar e organizar o projeto;
* executar comandos Maven;
* iniciar a aplicação;
* utilizar o debugger;
* analisar logs;
* investigar problemas de inicialização e conexão.

### Postman

Utilizado para realizar requisições HTTP e validar o comportamento da API.

Um dos testes realizados envolveu a criação de recursos e a validação do status:

```text
201 Created
```

### Terminal integrado da IDE

Durante a prática com o PostgreSQL, utilizei o **terminal integrado da IDE** para executar comandos e interagir com o banco.

O curso apresentou o uso do DBeaver para essa finalidade, mas a mesma etapa foi acompanhada utilizando o terminal, o que permitiu trabalhar diretamente com os comandos e entender melhor a comunicação com o banco executado em container.

---

# 📌 O que este projeto representa

Mais do que aprender comandos isolados do Docker, este projeto permitiu compreender o papel da **containerização dentro do fluxo de desenvolvimento Backend**.

A prática mostrou como uma aplicação Java pode depender de uma infraestrutura composta por diferentes serviços e como esses componentes podem ser organizados para funcionar em conjunto em um ambiente local.

Os próximos tópicos do README detalham como essa infraestrutura foi construída, configurada e executada durante o curso.

---

# 🐳 Infraestrutura com Docker

## 🖼️ Imagens Docker

Uma **imagem Docker** funciona como uma base para a criação de containers. Ela reúne os recursos necessários para executar determinado serviço, permitindo que o ambiente seja reproduzido de maneira consistente.

Durante o curso, foi trabalhada a busca por imagens no **Docker Hub**, observando principalmente:

* nome da imagem;
* versão disponível;
* documentação;
* compatibilidade com o projeto;
* preferência por imagens oficiais.

Um exemplo utilizado na configuração do PostgreSQL foi:

```yaml
image: postgres:14.20-alpine3.23
```

A especificação da versão é importante porque uma aplicação pode depender de determinado comportamento ou compatibilidade de uma versão específica.

---

## 📦 Containers

A partir de uma imagem, o Docker pode criar um **container**, que representa uma instância isolada daquele serviço.

A relação entre os conceitos pode ser resumida como:

```text
Imagem
   │
   ▼
Container
   │
   ▼
Serviço em execução
```

No ambiente desenvolvido durante o curso, diferentes serviços foram executados dessa maneira, evitando que cada um precisasse ser instalado diretamente no sistema operacional.

---

# 🌐 Docker Hub

O Docker Hub foi utilizado como fonte para localizar as imagens necessárias ao ambiente.

O processo trabalhado foi:

```text
Pesquisar imagem
      ↓
Verificar versão
      ↓
Selecionar imagem adequada
      ↓
Realizar pull
      ↓
Criar container
      ↓
Executar serviço
```

Um exemplo pelo terminal:

```bash
docker pull postgres:14.20-alpine3.23
```

A utilização de uma versão específica também ajuda a manter o ambiente previsível, evitando que uma atualização automática da imagem introduza incompatibilidades.

---

# ⚙️ Configuração por variáveis de ambiente

Containers frequentemente precisam receber informações de configuração durante sua execução.

No PostgreSQL, por exemplo:

```yaml
environment:
  POSTGRES_PASSWORD: ${DB_PASSWORD}
```

Nesse caso, o valor utilizado pelo container é obtido a partir da variável `DB_PASSWORD`.

Uma configuração externa pode ser utilizada, por exemplo:

```env
DB_PASSWORD=123456
```

Essa abordagem permite separar informações de configuração do arquivo de infraestrutura e facilita a adaptação do ambiente para diferentes cenários.

> 🔐 **Boa prática:** informações sensíveis, como senhas e credenciais, não devem ser versionadas diretamente no repositório. Arquivos como `.env` devem ser avaliados conforme a estratégia de configuração do projeto e, quando necessário, adicionados ao `.gitignore`.

---

# 🔌 Mapeamento de portas

Um container possui seu próprio ambiente de rede. Para permitir que um serviço seja acessado pela máquina local, podemos realizar o **mapeamento de portas**.

No PostgreSQL:

```yaml
ports:
  - '5432:5432'
```

A estrutura segue:

```text
porta_do_host : porta_do_container
```

Assim:

```text
5432:5432
```

significa:

```text
Máquina local
     │
     │ porta 5432
     ▼
Container PostgreSQL
     │
     │ porta 5432
     ▼
PostgreSQL
```

Esse recurso permite, por exemplo, que uma aplicação Java executada localmente consiga se comunicar com um PostgreSQL executado dentro de um container.

---

# 💾 Persistência com volumes

Containers são considerados recursos descartáveis: um container pode ser removido e posteriormente recriado.

Porém, os dados de um banco de dados precisam continuar existindo mesmo quando o container é recriado.

Para solucionar esse problema, o Docker disponibiliza os **volumes**, que permitem manter os dados separados do ciclo de vida do container.

Sem persistência:

```text
Container
   │
   └── Dados
        ↓
Container removido
        ↓
Dados perdidos
```

Com volume:

```text
Container
   │
   └── Dados
        │
        ▼
     Volume
        │
        ▼
Container removido
        │
        ▼
Novo container
        │
        ▼
Dados continuam disponíveis
```

Esse conceito é especialmente importante para serviços como o PostgreSQL, nos quais os dados não podem depender exclusivamente da existência de um determinado container.

---

# 🧩 Docker Compose

À medida que a aplicação passou a depender de vários serviços, executar e configurar cada container individualmente se tornaria trabalhoso.

O **Docker Compose** permite descrever esses serviços em um único arquivo de configuração, normalmente chamado:

```text
docker-compose.yml
```

ou:

```text
compose.yml
```

Em vez de executar cada serviço separadamente, o ambiente pode ser definido de maneira centralizada.

A estrutura básica utilizada no projeto segue o conceito:

```yaml
services:
  postgres:
    image: postgres:14.20-alpine3.23

  localstack:
    image: localstack/localstack
```

Cada entrada dentro de `services` representa um serviço que fará parte do ambiente.

---

# 🐘 PostgreSQL com Docker Compose

A configuração do PostgreSQL utilizada na prática possui:

```yaml
services:
  postgres:
    image: postgres:14.20-alpine3.23
    environment:
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    ports:
      - '5432:5432'
```

Essa definição reúne as principais configurações necessárias para executar o banco:

| Configuração        | Função                                  |
| ------------------- | --------------------------------------- |
| `services`          | Define os serviços do ambiente          |
| `postgres`          | Nome do serviço                         |
| `image`             | Imagem utilizada para criar o container |
| `environment`       | Variáveis de configuração               |
| `POSTGRES_PASSWORD` | Senha inicial do banco                  |
| `ports`             | Mapeamento da porta do PostgreSQL       |

---

# ☁️ LocalStack com Docker Compose

O **LocalStack** foi utilizado para simular serviços da AWS localmente.

Sua configuração foi adicionada ao mesmo ambiente:

```yaml
localstack:
  image: localstack/localstack
  ports:
    - '4566:4566'
    - '4510-4559:4510-4559'
```

Dessa forma, o serviço passa a fazer parte da mesma infraestrutura definida pelo Docker Compose.

O uso do LocalStack permite desenvolver e testar determinadas integrações com serviços da AWS sem precisar utilizar diretamente os recursos reais da nuvem durante o desenvolvimento local.

---

# 🐇 RabbitMQ, Redis e Zipkin

O mesmo princípio de configuração foi aplicado aos demais serviços necessários para a aplicação.

O ambiente do projeto passou a reunir:

```text
┌─────────────────────────────────────────┐
│             Docker Compose              │
│                                         │
│  ┌────────────┐   ┌──────────────┐      │
│  │ PostgreSQL │   │   RabbitMQ   │      │
│  └────────────┘   └──────────────┘      │
│                                         │
│  ┌────────────┐   ┌──────────────┐      │
│  │   Redis    │   │  LocalStack  │      │
│  └────────────┘   └──────────────┘      │
│                                         │
│              ┌──────────┐               │
│              │  Zipkin  │               │
│              └──────────┘               │
└─────────────────────────────────────────┘
```

Cada serviço possui uma função diferente dentro da infraestrutura:

* **PostgreSQL:** persistência;
* **RabbitMQ:** mensageria;
* **Redis:** cache;
* **LocalStack:** simulação de serviços AWS;
* **Zipkin:** rastreamento e monitoramento.

A vantagem do Compose é permitir que essas configurações sejam mantidas em um único ambiente declarativo.

---

# ▶️ Ciclo de execução com Docker Compose

Depois que os serviços estão definidos no arquivo Compose, podemos controlar o ambiente utilizando comandos do Docker Compose.

### Subir os serviços

```bash
docker compose up -d
```

A opção `-d` permite executar os containers em segundo plano.

### Verificar os containers

```bash
docker compose ps
```

Esse comando permite verificar quais serviços estão em execução.

### Parar e remover o ambiente

```bash
docker compose down
```

Esse comando encerra e remove os containers criados pelo Compose.

### Recriar o ambiente

Quando uma configuração é alterada, podemos executar novamente:

```bash
docker compose down
docker compose up -d
```

Assim, o ambiente é recriado utilizando a configuração atualizada.

---

# 🧠 Aprendizados sobre infraestrutura

A utilização do Docker Compose mostrou uma evolução importante em relação à execução manual dos serviços.

Em vez de tratar cada dependência separadamente:

```text
PostgreSQL → comando
RabbitMQ   → comando
Redis      → comando
LocalStack → comando
Zipkin     → comando
```

as configurações passam a fazer parte de uma definição centralizada:

```text
             docker-compose.yml
                     │
       ┌─────────────┼─────────────┐
       ▼             ▼             ▼
  PostgreSQL      RabbitMQ       Redis
       │             │             │
       └─────────────┼─────────────┘
                     ▼
               Ambiente local
```

Isso facilita a reprodução do ambiente, reduz a quantidade de configuração manual e torna mais simples iniciar ou reconstruir a infraestrutura necessária para a aplicação.

---

# 🐳 Containerização da aplicação Java

Até aqui, a infraestrutura necessária para a aplicação foi organizada utilizando containers. O próximo passo da prática foi levar a própria **aplicação Spring Boot** para esse ambiente.

Para isso, foi utilizado o **Dockerfile**, permitindo transformar a aplicação Java em uma imagem Docker própria.

---

## 📄 Dockerfile

O `Dockerfile` descreve as instruções necessárias para construir uma imagem personalizada da aplicação.

A ideia geral do processo é:

```text
Código da aplicação
        ↓
      Maven
        ↓
     Build
        ↓
      JAR
        ↓
   Dockerfile
        ↓
Imagem da aplicação
        ↓
   Container
        ↓
 API em execução
```

Dessa forma, a aplicação deixa de depender exclusivamente da configuração existente na máquina de desenvolvimento e passa a possuir uma imagem que pode ser executada dentro do ambiente Docker.

---

## 🔨 Construção da imagem

A construção da imagem é realizada utilizando:

```bash
docker build
```

Esse processo utiliza o `Dockerfile` como referência para criar uma imagem personalizada da API.

De forma conceitual:

```text
Dockerfile
    │
    ▼
docker build
    │
    ▼
Imagem da API
```

Depois da construção, a imagem fica disponível localmente para criação do container da aplicação.

Essa etapa permitiu compreender a diferença entre utilizar uma imagem pronta, como a do PostgreSQL, e **criar uma imagem própria para uma aplicação desenvolvida em Java**.

---

# 🔗 Aplicação + infraestrutura

Com a API também executada em container, a arquitetura passa a se aproximar de um ambiente distribuído:

```text
                       ┌─────────────────┐
                       │   API Produto   │
                       │ Spring Boot     │
                       └────────┬────────┘
                                │
            ┌───────────────────┼───────────────────┐
            │                   │                   │
            ▼                   ▼                   ▼
       PostgreSQL           RabbitMQ              Redis
            │                   │                   │
            └───────────────────┼───────────────────┘
                                │
                    ┌───────────┴───────────┐
                    ▼                       ▼
               LocalStack                 Zipkin
```

Nesse cenário, a aplicação não precisa tratar os serviços como processos instalados diretamente no sistema operacional. Eles fazem parte da infraestrutura que compõe o ambiente Docker.

---

# 🌐 Comunicação entre containers

Quando diferentes serviços precisam trabalhar juntos, eles precisam conseguir se localizar e estabelecer comunicação.

Por isso, foi trabalhada a criação de uma **rede compartilhada entre os containers**.

O conceito pode ser representado como:

```text
             Rede Docker
                  │
      ┌───────────┼───────────┐
      │           │           │
      ▼           ▼           ▼
     API       PostgreSQL   RabbitMQ
      │
      ├──────── Redis
      │
      ├──────── LocalStack
      │
      └──────── Zipkin
```

Dentro dessa rede, os serviços podem se comunicar utilizando os nomes definidos para eles na configuração do ambiente.

Isso é especialmente importante quando a aplicação deixa de ser executada diretamente na máquina e passa a fazer parte do mesmo ambiente containerizado que suas dependências.

---

# 🔄 Dependências entre serviços

A inicialização dos serviços também precisa considerar que determinados componentes dependem de outros.

No Docker Compose, essa relação pode ser declarada utilizando:

```yaml
depends_on:
```

Por exemplo:

```yaml
services:
  api:
    depends_on:
      - postgres
      - rabbitmq
      - redis
```

Nesse caso, a configuração expressa que a API possui dependências em relação a esses serviços.

> ⚠️ `depends_on` ajuda a organizar a ordem de inicialização dos containers, mas não significa necessariamente que o serviço dependente já esteja completamente pronto para receber conexões. A aplicação ainda precisa lidar corretamente com a disponibilidade de suas dependências.

---

# 🧪 Testando a aplicação

Depois de configurar a aplicação e seus serviços, foi necessário validar se a integração estava funcionando corretamente.

Os testes foram realizados utilizando diferentes estratégias.

### 📮 Requisições HTTP

O **Postman** foi utilizado para enviar requisições para a API.

Um dos cenários testados foi a criação de um produto, verificando o retorno esperado:

```text
201 Created
```

Esse tipo de validação permite verificar não apenas se a aplicação iniciou, mas também se uma operação completa conseguiu ser processada.

---

## 📋 Análise dos logs

Os logs foram utilizados para acompanhar o processamento das requisições.

Durante os testes, foi possível observar informações relacionadas a:

* recebimento das requisições;
* processamento da operação;
* comunicação com os serviços;
* persistência das informações;
* ocorrência de erros.

Os logs funcionam como uma importante fonte de diagnóstico quando uma aplicação distribuída não apresenta o comportamento esperado.

---

# 🐞 Debug da aplicação

Além dos logs, o **debugger do IntelliJ IDEA** foi utilizado para investigar o comportamento da aplicação durante sua execução.

O processo permitiu acompanhar o fluxo do código e verificar os valores durante o processamento.

A combinação das duas abordagens pode ser representada como:

```text
Requisição
    │
    ▼
Aplicação
    │
    ├── Debugger → acompanhar execução
    │
    └── Logs     → observar eventos
    │
    ▼
Serviços externos
    │
    ▼
Resultado
```

Essa etapa foi importante para identificar problemas de configuração e conexão que surgiram durante a preparação do ambiente.

---

# 🩺 Diagnóstico de problemas

A prática também envolveu situações em que a aplicação não conseguia iniciar corretamente.

Um dos problemas trabalhados estava relacionado ao **DataSource e à conexão com o banco de dados**.

Esse tipo de erro demonstra uma característica importante de aplicações que dependem de múltiplos serviços: a aplicação pode estar com o código correto, mas ainda assim não funcionar se sua infraestrutura ou configuração estiver incorreta.

O processo de diagnóstico envolveu verificar:

* disponibilidade do PostgreSQL;
* configurações de conexão;
* credenciais;
* portas;
* comunicação entre serviços;
* logs da aplicação;
* configuração do ambiente.

---

# 🔄 Reconfiguração do ambiente

Durante o desenvolvimento, alterações na infraestrutura podem exigir que os containers sejam recriados.

Um fluxo utilizado para aplicar mudanças foi:

```bash
docker compose down
docker compose up -d
```

O primeiro comando encerra e remove os containers gerenciados pelo Compose.

O segundo recria e inicia o ambiente utilizando a configuração atualizada.

Esse ciclo facilita a aplicação de mudanças na infraestrutura durante o desenvolvimento.

---

# 🔍 Validação completa

A validação final não consiste apenas em verificar se os containers estão ativos.

É necessário confirmar o funcionamento do fluxo completo:

```text
┌──────────────────┐
│  API inicia      │
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ Serviços estão   │
│ disponíveis      │
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ Comunicação      │
│ funcionando      │
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ Requisição HTTP  │
│ pelo Postman     │
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ Processamento    │
│ da aplicação     │
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ Persistência e   │
│ integrações      │
└──────────────────┘
```

Assim, a prática permitiu validar o ambiente desde a inicialização dos serviços até a execução de uma operação real da API.

---

# 🧠 Principais aprendizados

Ao finalizar essa etapa, os principais conhecimentos consolidados foram:

* criação de imagens próprias para aplicações Java;
* utilização de `Dockerfile`;
* execução de `docker build`;
* containerização de uma aplicação Spring Boot;
* integração entre aplicação e serviços externos;
* comunicação entre containers por meio de uma rede compartilhada;
* definição de dependências com `depends_on`;
* diagnóstico de problemas de infraestrutura;
* utilização de logs para investigação;
* utilização do debugger para acompanhar a execução;
* realização de testes HTTP com Postman;
* validação da persistência e integração entre os componentes;
* reconstrução do ambiente após alterações na configuração.

---

# 🎓 Conclusão

O curso permitiu compreender o Docker dentro de um cenário mais próximo do desenvolvimento Backend real, indo além da execução de um único container.

A prática mostrou como **aplicação, banco de dados, mensageria, cache, serviços simulados e monitoramento** podem fazer parte de um mesmo ambiente de desenvolvimento e ser integrados de maneira organizada.

A experiência também reforçou a importância de compreender não apenas o código da aplicação, mas todo o ambiente necessário para que ela seja executada, testada e depurada.

Com isso, o Docker passa a ser visto como parte do próprio **fluxo de desenvolvimento e entrega de aplicações Backend**, contribuindo para ambientes mais consistentes, reproduzíveis e fáceis de configurar.
