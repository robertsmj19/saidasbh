# Saídas em BH

Página para ajudar o usuário a sair mais de casa em Belo Horizonte. Ele trabalha em home office, faz doutorado e tem pouco tempo livre. A página será publicada no GitHub Pages e enviada para amigos.

## Regras da semana

- Até 3 saídas por semana, com pelo menos uma grátis ou até R$ 20. Passagem de ônibus fora da conta.
- A página sugere 12 opções por semana, sempre com pelo menos uma do Duo Gourmet, uma cultural gratuita e um espaço público.
- No máximo uma sugestão por `lugar` (itens no mesmo endereço ou passeio).
- As sugestões do Duo usam só os favoritos, porque são os únicos com dias e regras conferidos.

## Arquivos

- `index.html`: a página inteira, sem dependências locais (além do Leaflet e da fonte, carregados de CDN). HTML, CSS e JS num arquivo só.
- `dados/duo_bh_lista.txt`: lista pública do Duo Gourmet em BH (slug|nome|cozinha|nota|bairro), tirada de https://www.duogourmet.com.br/restaurantes/belo-horizonte em novembro de 2026. Os 11 favoritos não estão nela, ficam no `SEED`.
- `dados/coords.json`: coordenada de cada ponto do mapa (chave `lugar` ou `id`, veja abaixo), gerada pelo script de geocodificação. Embutida em `index.html` como `COORDS`.
- `scripts/`: scripts Node usados só para gerar o mapa, não rodam no navegador.
  - `extract-targets.js`: lê o `index.html` e lista os pontos que precisam de coordenada (sem depender do DOM).
  - `geocode.js`: busca cada ponto no Nominatim (1 busca/segundo), com fallback pro centro do bairro e, por último, pro centro da cidade. É incremental: rodar de novo só busca o que ainda não tem coordenada salva em `dados/coords.json`.
  - `embed-coords.js`: substitui o `var COORDS=...;` dentro do `index.html` pelo conteúdo atual de `dados/coords.json`.
  - Fluxo pra atualizar coordenadas depois de mexer no `SEED`, `DUOCAT` ou `EVPAD`: `node scripts/geocode.js` e depois `node scripts/embed-coords.js`.

## Dados dentro do index.html

- `SEED`: lugares fixos (parques, museus, Duo favoritos, hobbies). Campos: `id, name, cat (duo|cultural|publico|evento|hobby), area, days (0=segunda a 6=domingo), cost (null = desconhecido), byDay, rule, lugar, ok (true = conferido em fonte oficial), note, link, ico, fav, end (endereço, mostrado no cartão com 📍 e usado na busca do Mapa), site (site oficial, botão "Site"), ig (perfil do Instagram, tem prioridade sobre o `SOCIAL`; necessário quando vários itens dividem o mesmo `lugar`, como os da Praça da Liberdade), fonte (link de onde veio horário ou endereço)`. Endereços, sites e Instagram dos parques, museus e teatros foram completados em dezembro de 2026 a partir das páginas da PBH (parques e museus municipais), Governo de Minas, sites oficiais e perfis do Instagram abertos no navegador do usuário.
- `EVPAD`: eventos com data (semana de 2 a 8 de novembro de 2026). Expiram e precisam de atualização semanal.
- `DUOCAT`: restaurantes do Duo gerados a partir da lista acima.
- `DUOINFO`: por slug do Duo, `[endereço, código de dias]`, tirados das páginas oficiais do Duo (JSON-LD e tabela "Dias e horários disponíveis") em dezembro de 2026. O código tem 7 letras de segunda a domingo: 0 não vale, A almoço/dia, N noite, B os dois; `???????` = desconhecido (vira todos os dias). `duoDias()` e `duoQuando()` usam esse código. O Instagram não aparece nas páginas do Duo.
- `VENUE`: tabela de locais de evento (trecho do campo `local` → endereço e Instagram). `eventItems()` usa para preencher `end` e `ig` dos eventos; evento com `endereco` próprio no `EVPAD` tem prioridade. Local novo frequente deve entrar aqui.
- `FSEED`: fontes da aba "Fontes da cidade". `s: 1` = link aberto e conferido, `pri: 1` = rotina de segunda.
- `COORDS`: coordenada de cada ponto do mapa, gerada por `scripts/geocode.js` a partir de `dados/coords.json` (ver seção Arquivos). Chave é `it.lugar||it.id`; para eventos, a mesma chave `lugar` que o `eventItems()` já calcula a partir do campo `local`. Cada entrada tem `approx` (true = caiu no bairro ou na cidade, mostrado como "local aproximado" no balão) e `src` (`manual`, `nominatim`, `bairro` ou `cidade`).
- Tudo que o usuário faz (dias, favoritos, preços, "Fui", fontes vistas) fica no `localStorage` do navegador.

## Casas que o usuário acompanha

- Ziriguidum: agenda em https://lets.events/organizer/ziriguidunculturalbh. A lista só carrega no navegador (WebFetch volta vazio), então precisa de navegador de verdade.
- 3 Preto Bar (Av. Dom Pedro II, 3608, Caiçara): o Sympla bloqueia leitura automática (robots), não contornar. A agenda da casa vem do HojeAli: https://hojeali.com/belo-horizonte-mg/local/3-preto-bar/. Preço e cortesia só no Sympla, então entram como `preco:null`.
- Eventos dessas casas levam `seg:1` no `EVPAD`: ganham prioridade nas sugestões e a etiqueta "você acompanha".

## Decisões tomadas

- Visual: azul dos azulejos do Portinari (Igrejinha da Pampulha) com amarelo do ipê. O elemento marcante são os dias em ladrilhos; o resto é discreto. Fonte Familjen Grotesk.
- Cada cartão tem uma ação principal (Escolher). Favoritar, preço e "Fui" ficam em "Mais".
- A escolha da semana fica numa barra fixa no rodapé.
- Itens sem fonte oficial aparecem como "conferir antes". Não inventar preço, horário nem coordenada.

## Mapa (feito)

Aba "Mapa" com Leaflet e fundo do OpenStreetMap, ao lado de "Opções da semana" e "Fontes da cidade".

- Tiles vêm de `tile.openstreetmap.fr` (espelho da OpenStreetMap France), não do `tile.openstreetmap.org` oficial. O servidor oficial bloqueou os tiles (403 "not following the tile usage policy") provavelmente por causa do volume de acessos de ambientes de teste/sandbox que passam pelo mesmo IP. O CARTO (`basemaps.cartocdn.com`) também foi tentado e passou a exigir chave de API, então não serve sem cadastro. Se o `tile.openstreetmap.fr` parar de funcionar, trocar de novo em `index.html` (função `initMap`, chamada `L.tileLayer(...)`).

- Filtros: cultura e museus, parques e passeios, eventos, Duo favoritos, Duo (todos), hobbies. Todos começam marcados. "Duo favoritos" são os itens do `SEED` com `isFav`; "Duo (todos)" é o resto do `DUOCAT`.
- Cada ponto abre um balão com nome, preço (`priceTxt`) e os botões Escolher e Mapa. "Escolher" no balão tem listener próprio com `stopPropagation` (o clique dentro do popup do Leaflet não emperra no clique geral do `document`, mas sem isso o pick é desfeito na hora por causa dos dois listeners).
- Coordenadas vêm de `dados/coords.json` (ver seção Arquivos e dados), geradas pelo Nominatim a 1 busca/segundo. 9 pontos usam coordenada já conferida (ver `MANUAL` em `scripts/geocode.js`): Serra do Curral, Mangabeiras, Parque Municipal, Ecológico da Pampulha, Mata das Borboletas, Lagoa do Nado, Parque das Águas, Renato Azeredo, Parque JK, e o Inhotim (fica em Brumadinho, fora de BH).
- Pontos não encontrados exatos caem no centro do bairro; os poucos sem bairro reconhecido caem no centro da cidade (Praça Sete). Em ambos os casos o balão mostra "local aproximado". Na geração de novembro de 2026: 61 exatos, 332 aproximados (quase todo o Duo "todos", que mesmo assim não é dado conferido, ver regra do Duo acima). Em dezembro de 2026 os endereços do Duo foram geocodificados de novo pelo navegador do usuário: o Nominatim respondeu 37 e depois bloqueou o IP (erro 629, limite de uso), então o resto foi pelo Photon (photon.komoot.io), que estava lento (cerca de 30 s por busca). Só entra ponto do Photon com número da casa igual ao do endereço (`src: photon`) ou, se for só a rua, a até 1,5 km do ponto antigo (`src: photon-rua`, aproximado). Os que não foram processados continuam no centro do bairro.

## Google e Instagram nos cartões (feito, parcial)

Todo item (cartão e balão do mapa) ganhou um botão "Google" e, quando encontrado, um botão "Instagram".

- `dados/social.json`: por chave (`it.lugar||it.id`, igual `COORDS`), guarda `google` (link de busca gerado automaticamente, sempre presente) e `instagram` (URL real ou `null`). Embutido em `index.html` como `SOCIAL`.
- `scripts/build-social.js`: gera o link do Google pra todo ponto (determinístico, não precisa de busca) e preserva o `instagram` já salvo. Rodar depois de mexer no `SEED`, `DUOCAT` ou `EVPAD`.
- `scripts/embed-social.js`: substitui `var SOCIAL=...;` no `index.html` pelo conteúdo de `dados/social.json`. Fluxo: `node scripts/build-social.js && node scripts/embed-social.js`.
- O Instagram é pesquisado à parte (não tem API gratuita confiável pra isso). Duas levas de agentes em paralelo, no total 163 de 395 com Instagram confirmado (o resto só tem o botão Google).
  - 1ª leva: 10 agentes usando a ferramenta de busca da sessão, que tem cota compartilhada entre todos (200 buscas por turno). A cota estourou rápido e dividida entre 10 agentes, muitos itens nem chegaram a ser pesquisados. Resultado: 74 de 395.
  - 2ª leva: focada só nos itens que a 1ª leva nunca chegou a pesquisar (179 deles). Em vez da ferramenta de busca, os agentes usaram busca direta por HTTP (Bing, Yahoo, e DuckDuckGo quando não dava captcha) via WebFetch, sem cota compartilhada. Resultado: mais 89 de 179.
  - Padrão observado: redes e lugares conhecidos (museus, parques, restaurantes grandes) acham fácil; bares e restaurantes pequenos/pouco indexados do Duo Gourmet "todos" costumam não aparecer nos buscadores, não porque não têm Instagram, mas porque a busca não indexa bem. Rodar de novo com outra ferramenta de busca pode achar mais alguns.
- `scripts/merge-social-results.js <pasta>`: junta arquivos `result-NN.json` (formato `[{key, instagram}]`) numa leva de busca de volta pro `social.json`, sem mexer no `google`.

## Aba Forró

Aba própria (`#forro`) com os pontos de forró por dia da semana, a partir da lista que o usuário mandou em dezembro de 2026 (dados no array `FORRO`, com `d` 0=segunda a 6=domingo, `local`, `hora`, `obs`, `ig` = lista de perfis do Instagram). Não é dado conferido em fonte oficial. Começa pelo dia de hoje e tem filtro Todos/Hoje/Sexta a domingo. O que o usuário adiciona na aba fica no `localStorage` (`forrobh`). Também vira a categoria `forro` na primeira aba (`forroItems()` junta os registros de mesmo nome e local num item só, com todos os dias; custo `null`), então aparece no Cardápio com filtro próprio, na contagem dos dias, nas sugestões (concorre como qualquer categoria) e no mapa pelo loop normal de `items()`, com filtro "Forró". Um ponto por item, coordenada em `COORDS` com chave `forro:` + `local` em minúsculas. Essas coordenadas foram buscadas no Nominatim pelo navegador embutido do computador do usuário em dezembro de 2026 (o Nominatim fica bloqueado no ambiente de nuvem); `approx` é true quando só achou a rua ou o bairro. Forró sem `local` não aparece no mapa. Cada item tem botão Google (busca por nome + local) e, quando há, `fonte` com o link de onde veio endereço ou horário.

## Aba Samba

Mesmo esquema da aba Forró, com o array `SAMBA` (fonte: guia do BHAZ de 2/12/2026, https://bhaz.com.br/guia-bhaz/guia-samba-em-bh/, lido pelo navegador do usuário porque o site recusa leitura automática; o Candiá Bar foi pedido pelo usuário e também está no guia). `d: -1` = dia variável: aparece na aba no grupo "Dia variável", mas não vira item da primeira aba nem ponto no mapa. Campo `preco` opcional por dia (0 = grátis), que vira `byDay` no item. O código das duas abas é genérico (`RODA`, `rodaItems(cat)`, `renderRoda(k)`); o que o usuário adiciona fica em `localStorage` `sambabh`. Coordenadas com chave `samba:` + `local` em minúsculas, buscadas do mesmo jeito que as do forró.

## Bom e barato

Categoria `barato` no `SEED` (ids `bb-*`), com restaurantes baratos que o usuário indicou e confirmou em dezembro de 2026: Mineirinho I, Recanto Mineiro, Cheiro Verde (o da Rua dos Tupis, 495; há outros dois no Centro), Expressa Gula, Mala e Cuia 350 e Pajuca. Endereço, horário e coordenada vêm do Google Maps, consultado pelo navegador do usuário (`src: 'google'` no `COORDS`), por isso `ok:false` ("conferir antes"). `almoco:true` mostra a etiqueta "só almoço" no cartão. Preço ainda `null` em todos (o usuário pode informar). O Pajuca não tem horário no Google.

## Teatro

Categoria `teatro` no `SEED` (ids `teatro-*`): os teatros que o usuário acompanha (CCBB, Galpão Cine Horto, Sesc Palladium, Teatro Feluma, Teatro Marília, Teatro do Centro Cultural Unimed-BH Minas, Palácio das Artes). São cartões de espaço, não de espetáculo: o `link` leva à agenda de cada um e a nota diz "dias conforme a programação". Espetáculos com data entram no `EVPAD` como qualquer evento. As agendas também estão no `FSEED` com `pri:1`. O Feluma não tem site de programação encontrado; o link é a busca no Maps. Coordenadas exatas do Nominatim (dez/2026); o Palácio usa o `lugar` `palacio-artes`, que teve a coordenada corrigida pro prédio.

## Pendências


- Dias e regras dos favoritos do Duo: só Trip Food e Buteco do Rod foram conferidos na página oficial do Duo. Os outros 9 vêm das anotações do usuário. A página de cada um está no campo `link`.
- Conferir em fonte oficial: Igrejinha, Espaço do Conhecimento, Memorial Vale, Palácio da Liberdade, Parque do Palácio, MAP, museus do Circuito Liberdade, PUC, hobbies.
- Eventos da semana: atualizar `EVPAD` toda segunda a partir de Portal BH, Clib, Agenda Cultural BH e Circuito Liberdade. Local novo que não é CCBB, Palácio das Artes ou Parque Municipal entra sem coordenada no mapa até rodar `node scripts/geocode.js && node scripts/embed-coords.js`. Desenho de uma rotina automática pra isso (agentes, modelos, backup, prompt pronto) está em [ROTINA-SEMANAL.md](ROTINA-SEMANAL.md); falta só o projeto estar no GitHub e a cota de busca renovar pra ativar.
- Publicar no GitHub Pages (index.html na raiz, Settings > Pages > branch main).

## Como trabalhar aqui

- Antes de mudar o `index.html`, rode um teste de sintaxe do JS (por exemplo, extraindo o `<script>` e rodando com Node).
- Fontes e dados novos sempre com link de origem.
- Sem textos de orientação na página (nada de "comece por aqui", "não testei", explicação de como usar ou de onde vieram os dados). Notas de processo ficam no relatório da curadoria, não na interface.
- Esta é a versão completa da página (com a aba Mapa). O artefato "Saídas em BH" no claude.ai é uma versão antiga sem mapa: o claude.ai bloqueia imagens e CSS de fora, então o mapa não funciona lá.
- Respostas para o usuário: em português, conversacionais e diretas, sem travessões e sem excesso de listas.
