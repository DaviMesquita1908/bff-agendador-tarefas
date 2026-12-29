# BFF do Agendador de Tarefas

## Sobre o Projeto

Esta aplicação implementa a camada BFF (Backend for Frontend) do sistema de gerenciamento e agendamento de tarefas. Desenvolvida com Java e Spring Boot, atua como intermediária entre o cliente e as APIs backend, centralizando a comunicação com os diferentes serviços.

Utiliza Spring Cloud OpenFeign para realizar a comunicação entre aplicações, contribuindo para a integração dos serviços e para a organização da arquitetura backend.

```mermaid
flowchart TD
    A[Cliente / Frontend] --> B[BFF]

    B --> C[API de Usuários]
    B --> D[API de Agendamento de Tarefas]
    B --> E[API de Notificações]

    C --> F[(PostgreSQL)]
    D --> G[(MongoDB)]
    E --> H[Envio de E-mails]
```

## Tecnologias Utilizadas

- Java
- Spring Boot
- Spring Web
- Spring Cloud OpenFeign

## Arquitetura e Repositórios Relacionados

O BFF integra uma solução backend composta por três APIs independentes, cada uma responsável por uma parte específica do sistema.

- **API de Agendamento de Tarefas:** responsável pela criação e gerenciamento de tarefas.
- **API de Usuários:** responsável pelo gerenciamento de usuários.
- **API de Notificações:** responsável pelo envio de notificações por e-mail.
- **BFF:** atua como intermediário entre o cliente e os serviços, organizando a comunicação com as APIs.

### Outros repositórios do sistema

- [API de Agendamento de Tarefas](https://github.com/DaviMesquita1908/agendador-tarefas)
- [API de Usuários](https://github.com/DaviMesquita1908/usuario)
- [API de Notificações](https://github.com/DaviMesquita1908/notificacao)

**Repositório principal:** [BFF do Agendador](https://github.com/DaviMesquita1908/bff-agendador-tarefas)
