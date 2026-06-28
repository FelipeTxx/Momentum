# Momentum - Manual de Aprendizado

> Este documento não ensina apenas como desenvolver o Momentum.
>
> Ele ensina como aprender a desenvolver um software profissional do zero.

---

# Antes de começar

Existe uma coisa muito importante que você precisa entender.

Você **NÃO** vai construir o Momentum.

Você vai construir centenas de pequenos problemas que, juntos, formarão o Momentum.

Essa diferença muda completamente a forma de estudar.

Nunca pense:

> "Hoje vou fazer o sistema de autenticação."

Pense:

> "Hoje vou aprender como uma aplicação sabe quem é o usuário."

Nunca pense:

> "Hoje vou fazer o sistema de mapas."

Pense:

> "Hoje vou aprender como armazenar coordenadas geográficas."

O projeto é apenas uma consequência do aprendizado.

---

# Como aprender qualquer funcionalidade

Sempre siga esta ordem.

## 1. Entenda o problema.

Não abra o IntelliJ.

Não abra o Spring.

Pegue papel.

Faça desenhos.

Faça perguntas.

Exemplo:

"Como um aplicativo sabe que um usuário existe?"

"Como ele guarda uma senha?"

"Como ele sabe que alguém está logado?"

Só depois de entender o problema você começa a estudar.

---

## 2. Descubra qual tecnologia resolve esse problema.

Exemplo.

Problema:

"O aplicativo precisa guardar usuários."

Tecnologia:

PostgreSQL.

Outro exemplo.

Problema:

"O aplicativo precisa receber requisições."

Tecnologia:

Spring Boot.

Outro.

Problema:

"O aplicativo precisa lembrar quem está logado."

Tecnologia:

JWT.

Nunca estude uma tecnologia sem saber por que ela existe.

---

## 3. Faça um mini projeto.

Este talvez seja o passo mais importante.

Antes de implementar qualquer coisa no Momentum, crie um projeto descartável.

Exemplo.

Vai aprender JWT?

Crie um projeto chamado

jwt-study

Vai aprender Docker?

Crie um projeto chamado

docker-study

Vai aprender JPA?

Crie um projeto chamado

jpa-study

Esses projetos servem apenas para experimentar.

Quando aprender o conceito, jogue fora.

Depois implemente corretamente no Momentum.

---

## 4. Implemente no Momentum.

Agora sim.

Você já sabe resolver o problema.

O Momentum deixa de ser um laboratório.

Ele vira um software.

---

# A ordem que eu seguiria

## Fase 1 — Preparação

Objetivo:

Conseguir iniciar um projeto Spring.

Aprenda:

* Como criar um projeto pelo Spring Initializr.
* Como importar no IntelliJ.
* Como rodar a aplicação.
* Como funciona Maven.
* Estrutura de pastas.

No final desta fase você não terá nenhuma funcionalidade.

Mas terá um projeto funcionando.

---

## Fase 2 — Entender o Spring

Agora você vai aprender o básico.

Não faça banco de dados ainda.

Aprenda apenas:

* Controller
* RequestMapping
* GET
* POST
* JSON
* ResponseEntity

Faça uma API simples.

Exemplo.

GET /hello

POST /teste

O objetivo é entender como uma requisição chega até sua aplicação.

---

## Fase 3 — Banco de Dados

Agora surge um problema.

Até agora tudo some quando você reinicia a aplicação.

Você precisa guardar informações.

Aprenda:

PostgreSQL

Depois

Spring Data JPA

Depois

Hibernate

Agora crie uma tabela simples.

User

Nada além disso.

Não faça autenticação ainda.

Aprenda apenas a salvar dados.

---

## Fase 4 — Arquitetura

Agora reorganize o projeto.

Aprenda:

Controller

↓

Service

↓

Repository

↓

Database

Entenda por que essa separação existe.

Refatore tudo.

Essa etapa é muito importante.

---

## Fase 5 — CRUD

Agora sim.

Crie o primeiro módulo do Momentum.

Usuário.

Implemente.

Criar.

Editar.

Excluir.

Buscar.

Sem login.

Sem senha.

Sem JWT.

Apenas CRUD.

---

## Fase 6 — Validação

Agora descubra um problema.

O usuário pode cadastrar um email vazio.

Isso é errado.

Aprenda.

Validation.

Bean Validation.

Tratamento de erros.

Exceptions.

Agora seu CRUD parece profissional.

---

## Fase 7 — Segurança

Agora sim.

O usuário existe.

Agora ele precisa fazer login.

Aprenda:

Spring Security

Password Encoder

JWT

Autorização

Este é o primeiro módulo realmente complexo.

---

## Fase 8 — Docker

Agora imagine outra pessoa tentando rodar seu projeto.

Ela precisa instalar Java.

Banco.

Configurar tudo.

Muito ruim.

Aprenda Docker.

Coloque PostgreSQL dentro de um container.

Depois coloque sua aplicação também.

Agora qualquer pessoa consegue rodar seu projeto.

---

## Fase 9 — Flyway

Você percebe outro problema.

Cada pessoa cria o banco de um jeito.

Aprenda Flyway.

Agora o banco nasce automaticamente.

Isso é exatamente como empresas trabalham.

---

## Fase 10 — Swagger

Sua API já possui muitos endpoints.

Você não lembra mais todos.

Aprenda Swagger.

Agora sua documentação nasce automaticamente.

---

# Só agora comece o Momentum

Perceba uma coisa.

Você ainda não criou Agenda.

Nem Hábitos.

Nem Treinos.

Nem Mapas.

Você apenas construiu uma plataforma sólida.

É exatamente isso que empresas fazem.

---

# Como desenvolver cada módulo

Sempre siga exatamente esta sequência.

## Primeiro

Desenhe.

Exemplo.

Agenda.

Pergunte:

O que é um evento?

O que ele possui?

Título.

Descrição.

Data.

Hora.

Usuário.

Local.

Pronto.

Você acabou de descobrir sua Entity.

---

## Depois

Faça o banco.

Nunca comece pelo Controller.

Primeiro pense no dado.

---

## Depois

Repository.

---

## Depois

Service.

---

## Depois

Controller.

---

## Depois

Teste.

---

# Nunca faça isso

"Vou assistir um curso inteiro de Spring."

Não.

Você vai esquecer tudo.

Estude apenas o suficiente para resolver o próximo problema.

---

# Quando usar IA

A IA deve ser sua mentora.

Não sua programadora.

Nunca peça:

"Faça meu código."

Pergunte:

"Por que usamos DTO?"

"Por que existe Service?"

"Como funciona JWT?"

"Como modelar esse relacionamento?"

Aprenda primeiro.

Depois escreva o código.

---

# O ciclo perfeito

Durante todo o desenvolvimento do Momentum, siga este ciclo.

Problema

↓

Pesquisa

↓

Mini projeto

↓

Momentum

↓

Refatoração

↓

Git Commit

↓

Documentação

↓

Próximo problema

Repita esse processo durante meses.

É exatamente assim que softwares reais evoluem.

---

# A última regra

Nunca tenha medo de apagar código.

Seu primeiro código será ruim.

Seu segundo será melhor.

Seu terceiro será muito melhor.

Isso não significa que você está falhando.

Significa apenas que você está aprendendo.

O Momentum não é um projeto para provar que você já sabe tudo.

Ele é um projeto para registrar tudo o que você aprendeu ao longo da sua jornada como desenvolvedor.
