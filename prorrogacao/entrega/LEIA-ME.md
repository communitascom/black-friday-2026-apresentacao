# BF 2026 Vanzolini | prorrogação, peças exportadas

Black Friday prorrogada até sexta, 4/12/2026 (23h59). Até 70% OFF, cupons BF40 (MBAs), BF50 (certificação) e BF70 (curta duração). Comunicação a partir de terça, 1/12.
Variações: "grafico" (sem personagem) e "leticia" (com personagem). Selo PRORROGADA em magenta, 70% em ciano, faixa "Mais uma chance: até sexta, 4/12" e botão "Aproveite agora".

| Pasta | Conteúdo |
|---|---|
| 01-kv | KV 4:5 (1080x1350), gráfico e Letícia, mais o PDF de apresentação do KV |
| 02-anuncios | 4:5, 1:1, 9:16 e LinkedIn 1200x627, gráfico e Letícia (8 PNG) |
| 03-posts | feed 4:5 (gráfico) e stories 9:16 (Letícia) de ter 1/12, qui 3/12 e sex 4/12 (6 PNG) |
| 04-animacoes | 10 s, 1:1 e 9:16, gráfico e Letícia (4 MP4) |
| 05-selos | GIFs animados 40, 50 e 70% com PRORROGADA, em 80, 160 e 400 px (9 GIF) |
| 06-emails | 8 HTMLs por público (A a D), imagens, e a folha de textos `copy-emails-prorrogacao.md` |
| 07-banners | Banners 728x90 (desktop) e 300x250 (mobile): PNG 1x e 2x e GIF animado leve (53 KB e 70 KB, 6 s em loop); `fonte/` tem o HTML e os scripts |

## E-mails
- Públicos: A (pediram cupom, sem negócio no CRM), B (pediram cupom, negócio aberto), C (leads da campanha, sem cupom), D (restante da base).
- Envios: A1 ter 1/12, A2 qui 3/12, A3 sex 4/12, B1 ter 1/12, B2 sex 4/12, C1 ter 1/12, C2 sex 4/12, D1 ter 1/12. Sempre de manhã.
- As imagens do topo estão no WordPress (conteudo.vanzolini.org.br/wp-content/uploads/2026/11/bf26-prorrog-hero-leticia.jpg e -grafico.jpg, IDs 7263 e 7264); os HTMLs já usam essas URLs. Cópia com caminho local em `lp-bf2026/emails/07-prorrogacao/_versoes/caminho-local/`.
- Variáveis do RD: `{{ lead.cf_bf26_cupom }}`, `{{ lead.cf_bf26_curso }}`, `{{ lead.cf_bf26_curso_url }}`. Falta validar a sintaxe no assunto com um envio de teste.
- O link de descadastro é inserido pelo RD (comentário no rodapé de cada HTML).
- UTM: utm_source=rd-station, utm_medium=email, utm_campaign=bf26-prorrogacao, utm_content=id do e-mail, utm_term=público.

## Pendente de validação
Textos de quinta e sexta nos posts (selos "FALTAM 2 DIAS" e "ÚLTIMO DIA"), ajustes das LPs de MBAs, cupons estendidos até 4/12 pela Vanzolini.
