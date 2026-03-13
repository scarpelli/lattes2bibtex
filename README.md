# Lattes → BibTeX

Conversor de Currículo Lattes (XML) para BibTeX, pensado para importação no ORCID.

**[Acesse a ferramenta aqui →](https://SEU-USUARIO.github.io/lattes2bibtex/)**

## O que faz

- Recebe o arquivo `.xml` exportado da Plataforma Lattes
- Converte a produção bibliográfica em formato BibTeX padrão
- Permite escolher quais tipos de produção incluir
- Gera arquivo `.bib` pronto para importar no ORCID

## Tipos de produção suportados

| Tipo Lattes | BibTeX | ORCID |
|---|---|---|
| Artigos em periódicos | `@article` | journal-article |
| Artigos aceitos | `@article` | journal-article |
| Trabalhos em eventos | `@inproceedings` | conference-paper |
| Livros publicados | `@book` | book |
| Capítulos de livros | `@incollection` | book-chapter |
| Textos em jornais/revistas | `@article` | journal-article |
| Traduções | `@misc` | other |
| Dissertações e teses | `@mastersthesis` / `@phdthesis` | dissertation |
| Outras produções | `@misc` | other |

## Como usar

1. Acesse a [Plataforma Lattes](https://lattes.cnpq.br) e exporte seu currículo em XML
2. Abra a ferramenta e arraste (ou selecione) o arquivo `.xml`
3. Marque os tipos de produção que deseja converter
4. Copie ou baixe o arquivo `.bib` gerado
5. No ORCID, vá em *Works → Add → Import BibTeX*

## Deploy no GitHub Pages

1. Faça fork ou clone deste repositório
2. Vá em *Settings → Pages*
3. Em *Source*, selecione `main` branch e pasta `/ (root)`
4. O site estará disponível em `https://seu-usuario.github.io/lattes2bibtex/`

## Privacidade

Todo o processamento é feito **localmente no navegador**. Nenhum dado é enviado a servidores externos.

## Limitações

Veja a seção "Limitações e campos suportados" na própria aplicação para detalhes completos.

## Licença

MIT
