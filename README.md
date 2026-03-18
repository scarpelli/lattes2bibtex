# Lattes → BibTeX

Conversor de Currículo Lattes (XML) para BibTeX, pensado para importação no ORCID.

**[Acesse a ferramenta →](https://lattes2bibtex.github.io)**

## 🎯 O que faz

- Recebe o arquivo `.xml` exportado da Plataforma Lattes
- Converte a produção bibliográfica em formato BibTeX padrão
- Permite escolher quais tipos de produção incluir
- Gera arquivo `.bib` pronto para importar no ORCID
- **100% client-side** — processamento local, sem envio de dados

## 🚀 Como usar

1. Acesse a [Plataforma Lattes](https://lattes.cnpq.br) e exporte seu currículo em XML
2. Abra a ferramenta em [lattes2bibtex.github.io](https://lattes2bibtex.github.io)
3. Arraste (ou selecione) o arquivo `.xml`
4. Marque os tipos de produção que deseja converter
5. Copie ou baixe o arquivo `.bib` gerado
6. No ORCID, vá em *Works → Add → Import BibTeX*

## 📊 Tipos de produção suportados

| Tipo Lattes | BibTeX | ORCID |
|---|---|---|
| Artigos em periódicos | `@article` | journal-article |
| Artigos aceitos | `@article` | journal-article |
| Trabalhos em eventos | `@inproceedings` | conference-paper |
| Livros publicados | `@book` | book |
| Capítulos de livros | `@incollection` | book-chapter |
| Textos em jornais/revistas | `@article` | journal-article |
| Apresentações de trabalho | `@misc` | lecture-speech |
| Material didático | `@misc` | other |
| Traduções | `@misc` | other |
| Outras produções | `@misc` | other |

## 📁 Estrutura do projeto

```
lattes2bibtex.github.io/
├── index.html              # Aplicação principal
├── termos.html            # Termos de uso
├── privacidade.html       # Política de privacidade
├── README.md              # Este arquivo
├── CONTRIBUTING.md        # Guia de contribuição
├── .gitignore             # Arquivos ignorados pelo Git
└── assets/                # Recursos estáticos
    └── docs/              # Documentação (paleta de cores, etc)
        └── palette.txt
```

## 🔒 Privacidade

Todo o processamento é feito **localmente no navegador**. Nenhum dado é enviado a servidores externos.

Consulte a [Política de Privacidade](https://lattes2bibtex.github.io/privacidade.html) para mais detalhes.

## ⚙️ Tecnologias

- HTML5 + CSS3 + JavaScript vanilla
- Processamento client-side (DOM XML Parser)
- Font: [DM Sans](https://fonts.google.com/specimen/DM+Sans) + [DM Mono](https://fonts.google.com/specimen/DM+Mono)
- Paleta: Watermelon Sorbet ([Coolors](https://coolors.co/ef476f-ffd166-06d6a0-118ab2-073b4c))

## 📝 Limitações

Veja a seção "Limitações e campos suportados" na própria [aplicação](https://lattes2bibtex.github.io) para detalhes completos sobre:
- Campos do XML Lattes mapeados para BibTeX
- Tipos de produção não suportados
- Recomendações para uso com ORCID

## 📧 Contato

Para dúvidas, sugestões ou problemas: [lattes2bibtex@gmail.com](mailto:lattes2bibtex@gmail.com)

## 📄 Licença

Projeto de código aberto. Consulte os [Termos de Uso](https://lattes2bibtex.github.io/termos.html).

