# E-mails da prorrogação BF 2026 (até 04/12)

Envio sempre de manhã. Variáveis RD: `{{ lead.cf_bf26_cupom }}`, `{{ lead.cf_bf26_curso }}`, `{{ lead.cf_bf26_curso_url }}`. UTM: `utm_campaign=bf26-prorrogacao`, `utm_content` = id do e-mail, `utm_term` = público.


## A. Pediram cupom e sem negócio no CRM (`utm_term=cupom-sem-negocio`)

**a1-cupom-prorrogado** | ter 01/12 (manhã)
- Assunto: Seu cupom {{ lead.cf_bf26_cupom }} foi prorrogado: vale até sexta, 4/12
- Pré-cabeçalho: O mesmo desconto no curso que você escolheu, agora até sexta às 23h59.
- Faixa: Prorrogado até sexta, 4/12
- Título: A Black Friday foi prorrogada, e o seu cupom também.
- Texto: Você pediu o cupom para {{ lead.cf_bf26_curso }}. O desconto é o mesmo, só ganhou mais alguns dias. É mais uma chance de garantir o curso com preço de Black Friday.
- Botão: Garantir o curso agora + Tirar uma dúvida no WhatsApp (WhatsApp)

**a2-faltam-2-dias** | qui 03/12 (manhã)
- Assunto: Faltam 2 dias: seu cupom {{ lead.cf_bf26_cupom }} vale até sexta
- Pré-cabeçalho: Depois de sexta, 4/12, o curso volta ao preço normal.
- Faixa: Faltam 2 dias
- Título: Você tem mais 2 dias para aproveitar o desconto.
- Texto: O seu cupom para {{ lead.cf_bf26_curso }} vale até sexta, às 23h59. Depois disso, o curso volta ao preço normal, e alguns cursos têm vagas limitadas.
- Botão: Garantir o curso agora + Tirar uma dúvida no WhatsApp (WhatsApp)

**a3-ultimo-dia** | sex 04/12 (manhã)
- Assunto: Último dia: seu cupom {{ lead.cf_bf26_cupom }} acaba hoje às 23h59
- Pré-cabeçalho: Garanta o curso que você escolheu com o desconto da Black Friday.
- Faixa: Último dia
- Título: Hoje é o último dia para você usar o seu cupom.
- Texto: Use o {{ lead.cf_bf26_cupom }} em {{ lead.cf_bf26_curso }} até as 23h59. A partir de amanhã, o curso volta ao preço normal.
- Botão: Garantir o curso agora + Tirar uma dúvida no WhatsApp (WhatsApp)


## B. Pediram cupom e com negócio aberto no CRM (`utm_term=cupom-negocio-aberto`)

**b1-cupom-estendido** | ter 01/12 (manhã)
- Assunto: Seu cupom foi estendido até sexta, 4/12
- Pré-cabeçalho: Retome de onde parou: o desconto do curso que você escolheu vale até sexta, às 23h59.
- Faixa: Cupom estendido até 4/12
- Título: A vantagem do seu cupom continua valendo.
- Texto: A Black Friday Vanzolini foi prorrogada e o seu cupom para {{ lead.cf_bf26_curso }} ganhou mais tempo. Se você já conversou com a nossa equipe, é só retomar de onde parou.
- Botão: Continuar minha inscrição + Falar com a nossa equipe (WhatsApp)

**b2-ultimo-dia** | sex 04/12 (manhã)
- Assunto: Último dia para usar o seu cupom {{ lead.cf_bf26_cupom }}
- Pré-cabeçalho: Se ainda tem dúvida sobre o curso, a nossa equipe responde pelo WhatsApp hoje.
- Faixa: Último dia
- Título: Hoje é o seu último dia para garantir o desconto.
- Texto: Reservamos o {{ lead.cf_bf26_cupom }} para você fazer {{ lead.cf_bf26_curso }} com preço de Black Friday, e ele vale até as 23h59 de hoje. Se ainda tem dúvida, a nossa equipe responde pelo WhatsApp e ajuda você a decidir.
- Botão: Garantir o curso agora + Falar com a nossa equipe (WhatsApp)


## C. Leads da campanha que não pediram cupom (`utm_term=lead-campanha-sem-cupom`)

**c1-mais-uma-chance** | ter 01/12 (manhã)
- Assunto: Mais uma chance: até 70% de desconto nos cursos Vanzolini até sexta, 4/12
- Pré-cabeçalho: A Black Friday foi prorrogada. Peça seu cupom e escolha o curso.
- Faixa: Prorrogado até sexta, 4/12
- Título: Mais uma chance: a Black Friday Vanzolini foi prorrogada.
- Texto: Prorrogamos a oferta: você garante até 70% de desconto em cursos selecionados. É só escolher o curso, pedir o cupom na página da oferta e usá-lo na inscrição.
- Botão: Quero meu cupom

**c2-ultimo-dia** | sex 04/12 (manhã)
- Assunto: Último dia da Black Friday Vanzolini: até 70% de desconto até as 23h59
- Pré-cabeçalho: Hoje é a última chance de pedir o cupom e garantir o curso.
- Faixa: Último dia
- Título: Hoje é o último dia da Black Friday Vanzolini.
- Texto: Peça o seu cupom na página da oferta e use na inscrição até as 23h59. Alguns cursos têm vagas limitadas.
- Botão: Pedir meu cupom agora


## D. Restante da base (`utm_term=base-geral`)

**d1-geral-prorrogada** | ter 01/12 (manhã)
- Assunto: A Black Friday Vanzolini foi prorrogada: até 70% de desconto até sexta, 4/12
- Pré-cabeçalho: Mais uma chance de escolher o seu curso com cupom de desconto.
- Faixa: Prorrogado até sexta, 4/12
- Título: A Black Friday foi prorrogada.
- Texto: Se você ainda não aproveitou, ainda dá tempo: até 70% de desconto em cursos selecionados, com cupons de 40%, 50% ou 70% conforme o curso. Escolha o seu e peça o cupom na página da oferta.
- Botão: Ver cursos e pedir meu cupom
