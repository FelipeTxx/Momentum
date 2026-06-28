# Momentum - Roadmap de Desenvolvimento

## O que é o Momentum?

Momentum é uma plataforma de organização pessoal focada em transformar a rotina em progresso.

A ideia principal não é ser um aplicativo de tarefas, um calendário ou um aplicativo fitness. Esses são apenas módulos.

O verdadeiro objetivo do Momentum é responder uma pergunta simples:

> "Como posso transformar qualquer atividade da minha rotina em dados que mostrem minha evolução?"

O usuário organiza sua rotina normalmente.

Ele cria compromissos.

Cria hábitos.

Planeja treinos.

Marca locais importantes.

Quando chega a hora de uma atividade, o aplicativo pode acompanhar seu deslocamento, registrar distância, tempo e percurso. Ao chegar ao destino, novas opções aparecem automaticamente, como iniciar um treino ou concluir um hábito.

Toda ação gera informação.

Essas informações se transformam em estatísticas, histórico, metas e, futuramente, um sistema completo de progressão com níveis, conquistas e recompensas.

O Momentum não pretende competir com o Strava, TickTick ou Google Agenda.

Ele pretende unir pequenas partes de cada um em uma experiência única, onde organização e atividade física trabalham juntas.

Durante o desenvolvimento, qualquer nova tecnologia estudada deverá ser incorporada ao projeto.

O projeto nunca será considerado "pronto". Ele crescerá conforme o desenvolvedor crescer.

---

# Filosofia de desenvolvimento

Este documento NÃO é uma lista de tarefas.

É um caminho.

Você pode alterar a ordem.

Adicionar módulos.

Remover funcionalidades.

Refatorar tudo.

Nada aqui é obrigatório.

A única regra é:

> Nunca adicionar algo apenas porque parece legal.

Toda funcionalidade deve resolver um problema ou ensinar uma tecnologia importante.

Sempre que surgir uma dúvida, pergunte:

"Isso melhora o produto?"

ou

"Isso melhora meu aprendizado?"

Se a resposta for "não", provavelmente essa funcionalidade pode esperar.

---

# Objetivo da versão 1.0

A versão 1.0 deve permitir que uma pessoa utilize o aplicativo diariamente.

Ela não precisa ser bonita.

Ela não precisa possuir gamificação.

Ela só precisa funcionar.

Ao final da versão 1.0 o usuário deve conseguir:

* criar conta
* fazer login
* organizar sua agenda
* criar hábitos
* cadastrar locais importantes
* registrar deslocamentos
* visualizar seu histórico

Se isso funcionar bem, a primeira versão estará concluída.

---

# Tecnologias da versão 1

Backend

* Java 21
* Spring Boot
* Spring Security
* JWT
* Spring Data JPA
* Hibernate
* PostgreSQL
* Flyway
* Docker
* Swagger
* JUnit

Frontend

Pode ser qualquer um.

Não faz diferença.

Pode até começar usando apenas Swagger.

O foco principal é o backend.

---

# Etapa 0 - Fundamentos

Antes de pensar em funcionalidades, construa uma base sólida.

Aprenda:

* organização em camadas
* Controller
* Service
* Repository
* DTO
* Entity
* Exceptions
* Validation

Objetivo:

Entender como uma aplicação Spring funciona.

---

# Etapa 1 - Autenticação

Primeiro o aplicativo precisa conhecer seus usuários.

Aprenda:

* cadastro
* login
* senha criptografada
* JWT
* autorização

Depois que isso funcionar:

Implemente Login com Google.

Não faça isso antes.

---

# Etapa 2 - Agenda

Agora o usuário possui uma vida organizada.

Crie eventos.

Aprenda:

* datas
* horários
* filtros
* paginação
* ordenação

Não copie o Google Agenda.

Faça somente o necessário.

---

# Etapa 3 - Hábitos

Agora um evento pode ser recorrente.

Exemplos:

Academia

Estudar Java

Dormir cedo

Caminhar

Aprenda:

* recorrência
* repetição
* histórico
* conclusão diária

Aqui começam as regras de negócio.

---

# Etapa 4 - Locais

O usuário poderá cadastrar locais importantes.

Exemplos:

Casa

Faculdade

Academia

Parque

Aprenda:

* latitude
* longitude
* geolocalização
* cálculos de distância

Ainda não existe mapa.

Somente coordenadas.

---

# Etapa 5 - Rotas

Agora entra a parte divertida.

Quando o usuário iniciar um deslocamento:

o aplicativo começa a receber coordenadas.

Aprenda:

* salvar pontos
* calcular distância
* calcular tempo
* velocidade média

Não tente reproduzir o Strava.

Faça o mínimo necessário.

---

# Etapa 6 - Treinos

Ao chegar na academia.

O usuário pode iniciar um treino.

Cada treino possui:

exercícios

séries

repetições

peso

tempo

Aprenda:

* relacionamentos
* entidades complexas
* histórico

---

# Etapa 7 - Estatísticas

Agora os dados começam a gerar valor.

Exemplos:

Horas estudadas

Dias consecutivos

Quilômetros caminhados

Quilômetros pedalados

Treinos realizados

Hábitos concluídos

Essa etapa ensinará consultas, agregações e processamento de dados.

---

# Etapa 8 - Refatoração

Quando tudo estiver funcionando.

Pare.

Olhe para trás.

Refatore.

Provavelmente você encontrará:

classes grandes

métodos enormes

nomes ruins

duplicação

Essa talvez seja a etapa que mais ensina.

---

# Como estudar cada etapa

Nunca comece programando.

Sempre siga esta sequência.

## 1

Entenda o problema.

"O que preciso resolver?"

---

## 2

Pesquise.

Leia documentação.

Assista vídeos.

Faça pequenas experiências.

---

## 3

Planeje.

Desenhe entidades.

Faça diagramas.

Escreva ideias.

---

## 4

Implemente.

Sem preocupação com perfeição.

---

## 5

Teste.

Veja o que quebra.

Corrija.

---

## 6

Refatore.

Melhore o código.

---

## 7

Documente.

Explique o que aprendeu.

Faça commits bem escritos.

---

# Como usar o Git

Nunca faça commits enormes.

Prefira pequenas evoluções.

Exemplos:

feat: create user authentication

feat: implement JWT authentication

feat: add habit entity

feat: create workout module

fix: validate event dates

refactor: separate workout service

docs: update API documentation

Isso cria um histórico bonito para recrutadores.

---

# Regra mais importante do projeto

Sempre que aprender uma tecnologia nova, pergunte:

"Existe alguma forma natural de utilizar isso dentro do Momentum?"

Exemplos.

Aprendeu Redis?

Cache para estatísticas.

Aprendeu RabbitMQ?

Processar estatísticas em segundo plano.

Aprendeu WebSocket?

Atualizar localização em tempo real.

Aprendeu Scheduler?

Lembretes automáticos.

Aprendeu AWS S3?

Guardar imagens dos usuários.

Aprendeu Elasticsearch?

Pesquisar atividades rapidamente.

Aprendeu Docker Compose?

Subir toda a infraestrutura.

Assim, o projeto cresce junto com seu conhecimento.

---

# Quando considerar a versão 1.0 pronta?

Quando uma pessoa conseguir:

* criar uma conta;
* organizar sua semana;
* registrar hábitos;
* cadastrar locais;
* registrar um deslocamento;
* visualizar seu histórico.

Se tudo isso funcionar, pare.

Faça deploy.

Escreva documentação.

Crie um README excelente.

Só então comece a pensar na versão 2.0.

O objetivo nunca foi construir o maior aplicativo possível.

O objetivo é construir um software que conte, através da sua evolução, a história da sua evolução como desenvolvedor.
