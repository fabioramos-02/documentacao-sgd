# Orquestrador, X-Forms e X-Flows

**O que é:** as ferramentas para criar serviços na plataforma.

- **Orquestrador:** portal de desenvolvimento. A TI do órgão cria o repositório a partir de um template, já com login,
  Design System e pipeline, e publica a tela do serviço no portal.
- **X-Forms:** monta o formulário do serviço na tela, sem programar.
- **X-Flows:** leva os dados do formulário adiante: aprovação, e-mail ou envio para o sistema do órgão.

**Para quem:** TI e área de negócio do órgão, X-VIA e time SGD.

## Qual usar

| Serviço | Ferramenta |
|---|---|
| Formulário simples, sem regra própria | X-Forms + X-Flows |
| Regra de negócio ou tela própria | Orquestrador |
| Sistema do órgão já existe | X-Flows só envia os dados para ele |

## Onde ler

- Passo a passo, requisitos e homologação:
  [Padrão de serviço › Orquestrador](https://fabioramos-02.github.io/padrao-servicos-plataforma/orquestrador/) e
  [› X-Forms](https://fabioramos-02.github.io/padrao-servicos-plataforma/xforms/).
- Acesso ao GitLab e regras dos repositórios:
  [Governança](https://fabioramos-02.github.io/padrao-servicos-plataforma/governanca/).
- Padrão de formulário e manual do X-Forms: [Estudo de formulários](https://fabioramos-02.github.io/estudo-formularios/).
- Automação de uma secretaria nova no X-Flows: `estudo-x-flows` (repositório interno da SGD).

## Quem procurar

| Preciso de | Procure |
|---|---|
| Acesso ao GitLab | CSI-EAST, pela carta de serviço |
| Orquestrador, template ou pipeline | X-VIA |
| Aprovar o serviço e homologar | SGD (SETDIG) |
