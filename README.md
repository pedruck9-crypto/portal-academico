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

Distribuído sob a [licença MIT](LICENSE).
