# Portal Acadêmico Personalizado

**Versão atual:** 0.1.2 — desenvolvimento inicial

Projeto pessoal e educacional de front-end, desenvolvido durante as férias da graduação em Sistemas de Informação, para aplicar os conhecimentos adquiridos no curso de HTML5 e CSS3 do Curso em Vídeo.

O objetivo é construir gradualmente um portal de organização acadêmica, praticando os fundamentos da web antes de avançar para tecnologias mais complexas.

> Este é um protótipo independente para aprendizagem. Não é um portal oficial da instituição, não possui integração com sistemas acadêmicos reais e não utiliza dados pessoais de alunos. O endereço institucional presente no HTML é ilustrativo.

## Funcionalidades atuais

- Página de boas-vindas e informações acadêmicas.
- Lista estática de disciplinas com suas descrições.
- Identificação dos semestres 2026.2 e 2027.1.
- Separadores temáticos e cores aplicadas aos textos.

O protótipo ainda não possui autenticação, consulta real de notas, banco de dados ou funcionalidades dinâmicas.

## Evolução local — imagens (24/12/2026)

Durante o estudo de imagens no módulo 1 do Curso em Vídeo, foi adicionada uma fotografia de biblioteca ao Portal Acadêmico na versão local do projeto.

- Inserção de imagem por meio da tag `img` e dos atributos `src` e `alt`.
- Organização do recurso em `imagens/biblioteca.webp`, com caminho relativo ao `index.html`.
- Correção de um erro de carregamento relacionado ao nome do arquivo.
- Conversão e otimização da imagem editada: WebP, 1000 × 750 pixels, aproximadamente 157 KB (redução de cerca de 94% em relação ao PNG editado de 2,66 MB).
- Aplicação de conceitos de acessibilidade, desempenho e experiência do usuário.

**Situação:** a imagem foi testada na versão local; a publicação da imagem e do HTML atualizado neste repositório ainda está pendente. A versão publicada continua identificada como 0.1.2.

### Créditos da imagem

- Fotografia original: **Czapp Árpád**, [Interior of a Wooden Library — Pexels](https://www.pexels.com/photo/interior-of-a-wooden-library-10419526/).
- Licença: [Pexels License](https://www.pexels.com/license/).
- Adaptação: inclusão de estudantes fictícios com inteligência artificial, seguida de redimensionamento e conversão para WebP.
- A imagem é ilustrativa e não representa instalações ou alunos da UNDB.

## Tecnologias e ferramentas

- HTML5 — estrutura e conteúdo.
- CSS inline — experimentação inicial de estilos.
- Visual Studio Code — edição de código.
- Git e GitHub — controle de versões e documentação.

## Como executar

Clone o repositório ou baixe os arquivos pelo GitHub:

```bash
git clone https://github.com/pedruck9-crypto/portal-academico.git
```

Abra a pasta e execute o arquivo `index.html` diretamente no navegador. Não há dependências nem instalação adicional.

## Organização

```text
portal-academico/
├── index.html
├── README.md
├── CHANGELOG.md
├── LOGBOOK.md
└── LICENSE
```

- [Histórico de versões](CHANGELOG.md)
- [Diário de desenvolvimento](LOGBOOK.md)

## Próximas etapas

- [ ] Publicar o HTML atualizado e o arquivo `imagens/biblioteca.webp` no repositório.
- [ ] Corrigir conteúdo localizado fora de `body` e `html`.
- [ ] Corrigir a ordem de fechamento de `p` e `s`.
- [ ] Melhorar a hierarquia dos títulos e o uso semântico de HTML.
- [ ] Posicionar corretamente os separadores em relação à lista.
- [ ] Substituir o endereço ilustrativo por um destino válido, quando houver.
- [ ] Separar estilos em um arquivo CSS e estudar responsividade.
- [ ] Implementar interatividade conforme o avanço em JavaScript.
- [ ] Avaliar futuras funcionalidades de organização de matérias, notas e tarefas.

## Versionamento

O projeto utiliza a convenção MAJOR.MINOR.PATCH como referência para organizar sua evolução. A série 0.x indica um projeto ainda em desenvolvimento inicial. A versão 0.1.2 é a identificação adotada para o estágio atual; as versões anteriores descritas no histórico correspondem a etapas locais de aprendizado.

## Autor
Projeto pessoal desenvolvido por Pedro Lucas, estudante de Sistemas de Informação da UNDB, com o objetivo de aplicar conhecimentos de desenvolvimento front-end.

Este projeto é independente, possui finalidade educacional e não tem vínculo oficial com os sistemas acadêmicos da instituição.

## Licença

O código do projeto é distribuído sob a [licença MIT](LICENSE). A fotografia de terceiros e sua adaptação permanecem sujeitas às condições da licença Pexels, não à licença MIT do código.
