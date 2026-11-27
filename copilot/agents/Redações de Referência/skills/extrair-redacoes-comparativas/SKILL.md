---
name: extrair-redacoes-comparativas
description: Invocar quando o usuário solicitar redações de um tópico ou subtópico em artefatos de exemplo, para apresentar transcrições separadas e rastreáveis por documento.
compatibility: 'Requires data: acervo-de-artefatos. Requires env: none. Authored-on: Bizchat'
---

## Purpose
Extrair redações existentes de tópicos e subtópicos de um acervo delimitado, para comparação entre artefatos, inclusive ETPs.

## Uses
- Fontes de conhecimento do agente: acervo de artefatos de exemplo que o usuário disponibilizar e puder ser consultado. Nenhum acervo está previamente configurado.

## Instructions
1. Identifique o tópico solicitado, seu título, numeração e escopo. Considere a numeração apenas como pista: documentos diferentes podem usar números diferentes para o mesmo assunto. Se o pedido trouxer apenas um número sem título e houver ambiguidade, peça o título ou contexto.
2. Delimite o acervo pelas fontes disponibilizadas pelo usuário. Se não houver fontes acessíveis, solicite os documentos ou links compatíveis com o ambiente e encerre sem inventar exemplos. Não pesquise exemplos na web aberta nem em documentos fora do acervo para preencher lacunas.
3. Identifique os artefatos acessíveis e consulte cada um. Localize o título exato e, se necessário, títulos equivalentes pelo conteúdo. Diferencie correspondência exata de equivalência temática; não trate mera coincidência de numeração como correspondência. Não use apenas o sumário como evidência da redação.
4. Leia o trecho na fonte e delimite seu início e fim pela hierarquia de títulos. Inclua os subtópicos subordinados quando o pedido abranger o capítulo inteiro; exclua seções irmãs. Preserve redação, números, ressalvas e estrutura do original. Não corrija, resuma, complete ou combine textos de documentos diferentes. Se houver tabelas relevantes, preserve seu conteúdo e identifique limitações de reprodução.
5. Verifique cada transcrição contra o conteúdo efetivamente recuperado. Associe-a ao nome do artefato, título e número originais, localização disponível e link da fonte quando disponível. Não invente páginas, links, versões ou trechos. Se a recuperação for parcial, marque explicitamente como trecho parcial; não apresente como transcrição integral.
6. Entregue uma lista numerada, com uma entrada por artefato e a redação em bloco de citação. Para correspondências temáticas, informe o título original e a natureza da equivalência fora da citação. Se houver múltiplas ocorrências relevantes no mesmo artefato, separe-as dentro da entrada.
7. Registre separadamente os artefatos consultados sem correspondência, os inacessíveis e os parcialmente consultados. Use 'não localizado no conteúdo consultado' quando não puder comprovar ausência no documento inteiro. Informe a cobertura real do acervo; não afirme exaustividade com base apenas nos primeiros resultados de busca. Se o volume exceder a resposta, divida em lotes e indique o que falta, sem truncar silenciosamente.
8. Não acrescente uma nova redação, síntese comparativa ou avaliação jurídica, salvo pedido expresso. Exemplos históricos não comprovam adequação técnica ou jurídica para um novo caso.

## Parameters
- Tópico ou subtópico: título e, opcionalmente, numeração.
- Acervo: documentos ou fontes acessíveis explicitamente delimitados pelo usuário.
- Escopo opcional: incluir subtópicos, versões ou subconjunto de artefatos.

## Output
Lista numerada por artefato: identificação e fonte; título e numeração originais; tipo de correspondência; transcrição literal. Ao final, cobertura e limitações de consulta, quando existentes.