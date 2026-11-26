# Documentação da SGD

Portal que organiza os guias, padrões e estudos da **Superintendência de Governo Digital (SGD)**, da
**SETDIG — Secretaria-Executiva de Transformação Digital**. Ele não guarda o conteúdo dos guias: resume cada assunto
e aponta para o site que tem o material completo.

Publicado em <https://fabioramos-02.github.io/documentacao-sgd/>.

## Como rodar

```bash
pip install -r requirements.txt
python -m mkdocs serve -a 127.0.0.1:8003
python -m mkdocs build --strict   # antes de publicar
```

O push no `master` publica pelo GitHub Actions (`.github/workflows/gh-pages.yml`).

## Regras

- `docs/catalogo.md` é a lista oficial de sites. Site novo: uma linha lá e um link na página do assunto.
- Resumo curto e link, nunca cópia do conteúdo de outro site.
- O site é público: sem cláusulas de contrato, UST, nomes de pessoas, credenciais ou endereços de ambiente interno.
- Visual copiado do `padrao-servicos-plataforma` (`docs/assets/css/segov.css`).

Design: [docs/design.md](docs/design.md).
