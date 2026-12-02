# Dashboard KVM – Andamento das atividades OPM's

Pacote pronto para publicar no GitHub Pages. Nenhum arquivo traz valores financeiros.

## O que tem no pacote

| Arquivo / pasta | Para que serve |
|---|---|
| `index.html` | O app completo: Resumo, Ciclos e mapa, Localidades / Preventiva, Preventivas Itaú, Atividades PADs e Chamados |
| `tv.html` | Versão para TV / Admooh (1920×1080, telas girando sozinhas) |
| `relatorios/` | Os 47 relatórios de preventiva em PDF, abertos pelos botões "Relatório" |
| `lib/` | Visualizador de PDF usado dentro do app (precisa ficar junto) |

Mantenha os quatro itens juntos, na mesma pasta. Se separar, os relatórios param de abrir.

## Como publicar (pelo site do GitHub, sem programas)

1. Abra o repositório `Painel_FInanceiro_OPM` no GitHub.
2. Clique em **Add file → Upload files**.
3. Descompacte o .zip no computador e arraste **a pasta inteira `andamento`** para a área de upload. O GitHub mantém as subpastas.
4. Escreva uma mensagem (por exemplo, "Painel de andamento") e clique em **Commit changes**.
5. Aguarde 1 a 2 minutos para o GitHub Pages atualizar.

## Links depois de publicado

- App: `https://wandersonkvmproav.github.io/Painel_FInanceiro_OPM/andamento/`
- Admooh / TV: `https://wandersonkvmproav.github.io/Painel_FInanceiro_OPM/andamento/tv.html`

Na TV dá para ajustar pelo link:
- `?tempo=20` muda o tempo de cada tela (em segundos, mínimo 5).
- `?tela=ciclos` fixa uma tela só (opções: `resumo`, `ciclos`, `preventivas`, `pads`, `chamados`).

Exemplo: `…/andamento/tv.html?tempo=20`

## Observações

- O GitHub Pages gratuito deixa o site público para quem tiver o link, mesmo com o repositório privado.
- Os dados ficam dentro dos arquivos. Para atualizar, gere um pacote novo e substitua os arquivos no GitHub (o upload de um arquivo com o mesmo nome sobrescreve o anterior).
- Dados: base de atividades até 10/11/2026; Bitrix, PADs e chamados atualizados em 02/12/2026.
