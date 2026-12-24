# Changelog

Este arquivo registra as alterações relevantes do Portal Acadêmico Personalizado.

O histórico inicial foi reconstituído a partir das etapas locais de aprendizado; não representa releases anteriores publicadas no GitHub.

## [Não publicado]

### Planejado

- Corrigir a estrutura do documento HTML e a hierarquia de títulos.
- Revisar o posicionamento do elemento `hr` dentro da lista.
- Revisar o link ilustrativo.
- Iniciar a separação entre conteúdo HTML e estilos CSS.

## [0.2.0] — 2026-12-24

### Adicionado

- Fotografia ilustrativa de biblioteca em `imagens/biblioteca.webp`, com texto alternativo.
- Quebra de linha e emojis no parágrafo de despedida.
- Créditos e licença da fotografia no README.

### Alterado

- Otimização da imagem editada para WebP (1000 × 750 pixels, cerca de 157 KB).
- Normalização do nome do arquivo, evitando a extensão duplicada.

### Problemas conhecidos

- Permanecem os problemas estruturais de fechamento de elementos e conteúdo fora de `body`.

## [0.1.2] — 2026-12-20

### Adicionado

- Separadores temáticos com o elemento `hr`.
- Documentação do projeto: README, changelog e logbook.
- Licença MIT.

### Alterado

- Organização das descrições das disciplinas dentro dos elementos `li`.
- Identificação visual do semestre anterior com texto riscado, mantendo o novo semestre sem esse efeito.

### Problemas conhecidos

- Conteúdo fora da estrutura principal de `body` e `html`.
- Fechamento incorreto dos elementos `p` e `s` no trecho do semestre anterior.
- Necessidade de melhorar a hierarquia de títulos.
- Elemento `hr` diretamente dentro de `ul`.
- Texto e link ilustrativo ainda não representam serviços acadêmicos reais.

## [0.1.0] — Etapa inicial local

### Adicionado

- Primeira página HTML com informações acadêmicas, cabeçalhos, parágrafos e lista de disciplinas.
- Experimentos iniciais com estilos inline.

