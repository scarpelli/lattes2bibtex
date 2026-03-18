# Guia de Contribuição

## 📁 Estrutura de Pastas

```
lattes2bibtex.github.io/
├── index.html              # Aplicação principal (single-page app)
├── termos.html            # Termos de uso
├── privacidade.html       # Política de privacidade
├── README.md              # Documentação principal
├── CONTRIBUTING.md        # Este arquivo
├── .gitignore             # Arquivos ignorados pelo Git
└── assets/                # Recursos estáticos do site
    └── docs/              # Documentação técnica
        └── palette.txt    # Paleta de cores do projeto
```

## 🎨 Design System

### Paleta de Cores
**Watermelon Sorbet** ([ver no Coolors](https://coolors.co/ef476f-ffd166-06d6a0-118ab2-073b4c))

- **Pink** (`#ef476f`): Alertas e status negativos
- **Golden** (`#ffd166`): Destaques e avisos
- **Emerald** (`#06d6a0`): Sucesso e CTAs secundários
- **Ocean Blue** (`#118ab2`): Links e CTAs primários
- **Dark Teal** (`#073b4c`): Texto principal e header

Consulte `assets/docs/palette.txt` para referência completa com variações.

### Tipografia
- **Corpo**: DM Sans (400, 500, 600, 700)
- **Código**: DM Mono (400, 500)
- Via Google Fonts

### Espaçamento
- Container: max-width 960px
- Padding base: 1.5-2rem
- Border radius: 12px

## 🔧 Boas Práticas

### HTML
- Usar HTML semântico (`<header>`, `<main>`, `<section>`, `<footer>`)
- IDs para manipulação JS, classes para estilização
- Acessibilidade: usar `<label>`, `aria-*` quando necessário

### CSS
- Inline no `<style>` (single-page app)
- Ordem: Reset → Variables → Layout → Components → Utilities
- Usar CSS variables para cores e medidas
- Mobile-first quando aplicável

### JavaScript
- Vanilla JS, sem dependências externas
- IIFE para encapsulamento
- Comentários para seções principais
- Consistência: camelCase para variáveis/funções

### Commits
Use Conventional Commits:
- `feat:` nova funcionalidade
- `fix:` correção de bug
- `docs:` documentação
- `style:` formatação (sem mudança de código)
- `refactor:` refatoração
- `test:` testes

Exemplos:
```
feat: add support for teaching materials
fix: correct encoding for special characters
docs: update README with new structure
style: improve card spacing
```

## 🧪 Testes Manuais

1. Exporte um arquivo XML do [Currículo Lattes](https://lattes.cnpq.br)
2. Arraste o XML para a ferramenta
3. Teste todos os tipos de checkbox
4. Verifique o BibTeX gerado
5. Teste botões Copiar e Baixar
6. Navegue entre páginas (termos/privacidade)
7. Teste responsividade (mobile/tablet/desktop)

## 📤 Pull Requests

1. Fork o repositório
2. Crie uma branch: `git checkout -b feat/minha-feature`
3. Faça commit: `git commit -m 'feat: add new feature'`
4. Push: `git push origin feat/minha-feature`
5. Abra um PR com descrição clara

## 🚀 Deploy

O site é hospedado via GitHub Pages diretamente da branch `main`. Commits na main disparam deploy automático.

**URL**: https://lattes2bibtex.github.io

## 📧 Suporte

Dúvidas ou problemas: [lattes2bibtex@gmail.com](mailto:lattes2bibtex@gmail.com)
