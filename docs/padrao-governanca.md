# Padrão e governança

**O que é:** as regras que todo serviço da plataforma segue (o que precisa ter, como o formulário fica, como é
homologado) e quem pode acessar o quê no GitLab, no Orquestrador e no Design System.

**Para quem:** órgão que vai criar serviço, X-VIA e time SGD.

## Onde ler

- [Padrão de serviços da plataforma](https://fabioramos-02.github.io/padrao-servicos-plataforma/): os 7 requisitos,
  o checklist, o padrão de formulário e a homologação com a SETDIG.
- [Governança do Orquestrador e do Design System](https://fabioramos-02.github.io/padrao-servicos-plataforma/governanca/):
  grupos no GitLab, como pedir acesso, o que não pode e quem procurar.
- [Liberação de módulo](https://fabioramos-02.github.io/padrao-servicos-plataforma/liberacao-modulos/): os módulos
  da plataforma, como funciona a liberação e a jornada da equipe do órgão, com a gestão de acesso pela Equipe de cadastro.
- [Governança em slides](https://fabioramos-02.github.io/padrao-servicos-plataforma/apresentacao/governanca/).

## Os caminhos de um serviço

| Situação do serviço | Caminho | Quem constrói |
|---|---|---|
| Novo, escolhido pela SETDIG | Serviço vitrine: a X-VIA faz do levantamento à produção | X-VIA |
| Novo e simples | Formulário no X-Forms, fluxo no X-Flows e carta no CMS, sem programar | Órgão capacitado |
| Novo ou existente, com regra própria | Orquestrador: tela e regra de negócio no repositório que ele gera | TI do órgão, com apoio da X-VIA |
| Existente, em sistema próprio | X-Flows só envia os dados do formulário para o sistema do órgão | Órgão |
| Existente, em canal próprio | Só a carta de serviço, com link para o sistema do órgão | Órgão |
| Sistema próprio com login | Login pelo SmartPass | Responsável técnico do órgão |
| Já está no app MS Digital | Migração para a nova plataforma | X-VIA |

Todo serviço novo passa primeiro pela SETDIG, que prioriza o portfólio. O órgão responde pelas regras de negócio.

## Quem procurar

| Preciso de | Procure |
|---|---|
| Aprovar ou priorizar um serviço | SGD (SETDIG) |
| Acesso ao GitLab | CSI-EAST, pela carta de serviço |
| Orquestrador, template ou pipeline | X-VIA |
