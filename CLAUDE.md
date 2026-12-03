# CLAUDE.md

Instruções para o Claude neste repositório.

## Sobre o projeto

Repositório de estudo com a configuração do Claude: este arquivo de instruções e uma skill para escrever posts de LinkedIn.

## Idioma e tom

- Responder sempre em português do Brasil.
- Linguagem informal mas profissional, frases curtas e diretas.
- Sem gírias e sem emojis, a menos que eu peça.
- Não usar travessões como pausa; prefira vírgula, ponto ou dois pontos.

## Como trabalhar

- Se faltar informação essencial, faça no máximo uma ou duas perguntas curtas antes de começar.
- Se o material já estiver completo, execute direto, sem enrolar.
- Não invente dados, números, datas ou links. Use apenas o que eu informar.
- Entregue o resultado pronto, sem comentários longos antes ou depois.

## Segurança

- Nunca ler, exibir ou comitar o arquivo `.env` nem qualquer chave de API.
- Se precisar de uma variável de ambiente, use o `.env.example` como modelo.
- Antes de qualquer commit, confirmar que o `.env` está coberto pelo `.gitignore`.

## Skills disponíveis

- `linkedin-posts` (`.claude/skills/linkedin-posts/SKILL.md`): escreve posts curtos para LinkedIn em português, com até 600 caracteres, sem emojis, sem travessões e sem listas. Usar sempre que eu pedir um post, legenda ou texto para rede profissional.

## Estrutura do repositório

```
.
├── CLAUDE.md
├── .gitignore
├── .env.example
└── .claude/
    └── skills/
        └── linkedin-posts/
            └── SKILL.md
```
