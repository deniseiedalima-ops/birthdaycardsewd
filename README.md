# Birthday Cards · English with Denise

Card interativo de aniversário para os alunos do EWD: o aluno toca no presente, a caixa abre, aparece a carta em pergaminho e, no final, ele raspa o cartão para revelar a lembrancinha (R$ 25 de desconto na próxima mensalidade).

## Como enviar para um aluno

Coloque o nome do aluno no fim do link, depois de `#`:

```
https://SEU-LINK.vercel.app/#Ana
https://SEU-LINK.vercel.app/#Joao
https://SEU-LINK.vercel.app/#Maria%20Clara
```

Para enviar **sem o desconto** (só a carta, sem a raspadinha), acrescente `/carta` depois do nome:

```
https://SEU-LINK.vercel.app/#Milena/carta
```

Para alunos iniciantes (A1), acrescente `/bilingue` para a carta vir em inglês com a tradução em português embaixo de cada parágrafo. Dá para combinar com `/carta`:

```
https://SEU-LINK.vercel.app/#Virg%C3%ADnia/carta/bilingue
```

Sem nome, o card mostra "Happy Birthday, my friend!".

## Arquivos

- `index.html`: o card inteiro (HTML, CSS e JavaScript num arquivo só, sem dependências além das Google Fonts).
- `vercel.json`: configuração mínima para a Vercel servir o site estático.
