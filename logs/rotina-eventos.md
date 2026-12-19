
## 2026-11-06 (semana alvo: 9 a 15/11/2026)

- Fontes que responderam: 0 de 4. Portal BH, Clib, Agenda Cultural BH e Circuito Liberdade falharam por DNS (ENOTFOUND); os hosts não estão liberados na rede do ambiente da rotina. Confirmado também com curl.
- Eventos propostos: 0. Aprovados: 0. Reprovados: 0. A busca genérica não achou agenda confirmada com link real, então nada foi inventado.
- Eventos antigos removidos: 0 (nenhum terminava há mais de 14 dias).
- index.html não foi alterado, então o teste de sintaxe não foi necessário. A revisão (fase 3) foi dispensada por falta de entradas.
- Tag de backup: backup/pre-update-2026-11-06
- Pendente: liberar www.portalbelohorizonte.com.br, www.clib.com.br, www.agendaculturalbh.com.br e www.circuitoliberdade.com.br na rede do ambiente e atualizar o EVPAD da semana manualmente ou na próxima rodada.

## 2026-11-06, segunda rodada (semana alvo: 9 a 15/11/2026)

- Fontes que responderam: 4 de 4 (Portal BH abriu 5 páginas de evento; Clib, Agenda Cultural BH e Circuito Liberdade responderam sem eventos com link e dados confirmáveis; ccbb.com.br e minastenisclube.com.br seguem com erro de DNS).
- Eventos propostos: 6. Novos aprovados: 1 (Visita guiada ao Recinto de Imersão de Aves, Zoo BH, 14/11). Não adicionados: 3 já estavam no EVPAD (Meu Grito, A Foz do Contato, Mostra Entre Cantos e Resistências, Karamazovianas) e 1 (curso do Centro Cultural IDEA) por ter link não aberto e ser curso, não evento avulso.
- Reprovados na revisão: 0. A auditoria apontou que a coordenada nova do Nominatim para o Zoo estava errada (centro da cidade); corrigido mapeando `zoológico` para a chave `zoo` em `eventItems()`, e a coordenada nova foi descartada.
- Eventos antigos removidos: 0 (nenhum terminou há mais de 14 dias).
- Teste de sintaxe do JS: passou.
- Tag de backup: backup/pre-update-2026-11-06
- Pendente: domingo 8/11 e quarta 11/11 do Zoo (a fonte não lista as datas), preços e dias de eventos do CCBB (domínio sem acesso).

## 2026-11-06, terceira rodada (semana alvo: 9 a 15/11/2026)

- Fontes que responderam: 6 de 7. Palácio das Artes (3 propostos), Clib (7), Circuito Liberdade (2, CCBB), CCBB BH (4), Sesc Minas (2, completados pelo Clib), Cine Santa Tereza (1), Portal BH /eventos (1). Portal BH /eventos/gratuitos falhou com HTTP 404; as demais páginas do Portal BH só deram listagem.
- Eventos propostos: 16. Entraram 11 novos e 2 existentes (Karamazovianas, Eu e Meu Monstro) ganharam preço R$ 30 conferido no CCBB. Não entraram: Exposição de Longa Duração do CCBB (data de início inventada pelo pesquisador), Visões Táteis 5 (ano não confirmado na página), Cinema e Psicanálise Ata-me (página com data conflitante), Sonora Brasil (local e horário inconsistentes).
- Revisão (opus): 13 itens auditados, 12 aprovados e 1 reprovado em parte. Em "Mil maneiras de matar o tempo" o trecho "Diariamente, das 10h às 21h" não estava na página; foi trocado por "Em cartaz até 22/11." e o evento ficou.
- Eventos antigos removidos: 0 (nenhum terminou há mais de 14 dias).
- Geocodificação: Casa Fiat, Cine Santa Tereza e Alpendre 70 (bairro) resolvidos; Centro Cultural Unimed-BH Minas e Cine Theatro Brasil Vallourec caíram no centro da cidade (aproximado). Coordenada nova do Zoo descartada (errada, o Zoo usa a chave `zoo`).
- Teste de sintaxe do JS: passou.
- Tag de backup: backup/pre-update-2026-11-06 (cópia em backups/2026-11-06-2/, para não sobrescrever a anterior).

## 2026-11-09 (semana de 9/11 a 15/11)

- Fontes (7): 6 responderam, 1 falhou. Portal BH /eventos/gratuitos deu 404 (a /eventos abriu, mas sem eventos datados da semana). Clib abriu só a primeira parte da listagem (sem paginação acessível). Em Circuito Liberdade, as páginas de IDEA, Minas Tênis Clube e MM Gerdau não abriram no ambiente.
- Eventos úteis por fonte: Portal BH 6 (só da listagem), Clib 2, Circuito Liberdade 4 (3 só da listagem), Palácio das Artes 5, CCBB 0 novos, Sesc Minas 2, Cine Santa Tereza 1.
- Propostos: 18. Cadastrados: 4 novos (Inter Alia, Exposição Picasso, Cineclube Comum: Visões Táteis 5, Sessão da Meia-Noite: Super Xuxa) e 1 atualização (grade de filmes do Cine Santa Tereza). Os demais ficaram de fora por não terem a página do próprio evento aberta (preço/data só da listagem), data inconsistente ou fora da semana (Cinema e Psicanálise, Reimagine Bach, Feira Pindorama, exposições só de listagem), preço acima de R$ 30 ou perfil de festa (Concertos Minas Tênis Clube R$ 34, Mahler e nós R$ 70, Quarta Livre).
- Revisão (opus): 5 itens auditados, 4 aprovados e 1 reprovado em parte. Exposição Picasso tinha local errado ("Sesc Mezanino", que virou Sesc Palladium) e data de abertura trocada (24/10); corrigidos e o evento ficou. Ajuste opcional no Cine Santa Tereza (título do filme de 11/11) aplicado.
- Eventos antigos removidos: 0.
- Geocodificação: o local novo "Sesc Mezanino" foi descartado junto com a correção; a coordenada do Zoológico (errada, o Zoo usa a chave `zoo`) também foi descartada. Nenhuma coordenada nova ficou.
- Teste de sintaxe do JS: passou.
- Tag de backup: backup/pre-update-2026-11-09 (cópia em backups/2026-11-09/).

## 2026-11-16 (semana de 16/11 a 22/11)

- Fontes (7): 6 responderam, 1 falhou. Portal BH /eventos/gratuitos deu 404; Portal BH /eventos só abriu a página 1 de 6 (2 eventos aproveitados). Clib abriu 2 de 20 páginas (5 eventos), Circuito Liberdade 0 próprios (só cruzamento com CCBB), Palácio das Artes 2, CCBB BH 5, Sesc Minas 2, Cine Santa Tereza 1.
- Propostos: 14. Já existiam no EVPAD: Viva Mauricio, Eu e Meu Monstro, Karamazovianas, Exposição Picasso e Quintalzinho de 19/11 (não duplicados). Não entraram: Exposição de Longa Duração do CCBB (data de início inventada) e Aconteceu, virou manchete (datas não constam na página).
- Cadastrados: 7 (Cine Santa Tereza, Encantaria ancestral, Sinfônica Pop, Velhas Entre Linhas, Afrodiáspora, Feira Pindorama, O Fenômeno Humano).
- Revisão (opus): 6 aprovados, 1 reprovado. O Fenômeno Humano foi removido por duplicar o `museu-puc` do SEED. Ajustes: nome do Cine Santa Tereza generalizado e hora_conhecida:false (sessões variam por dia); fonte Clib retirada da Sinfônica Pop (não conferida). Entraram 6 no final.
- Eventos antigos removidos: 0 (nenhum terminou há mais de 14 dias).
- Geocodificação: Feira Pindorama (aproximada, bairro). Coordenadas do Museu PUC (removido) e do Zoológico (errada, o Zoo usa a chave `zoo`) descartadas.
- Teste de sintaxe do JS: passou.
- Tag de backup: backup/pre-update-2026-11-16 (cópia em backups/2026-11-16/).


## 2026-11-18 (ajuste manual pelo chat)

- Sugestões passam de 6 para 12, e a área de sugestões ficou mais larga (até 1280 px, 4 cartões por linha no computador).
- Novas fontes acompanhadas: Ziriguidum (lets.events, lido pelo navegador do computador do usuário) e 3 Preto Bar (HojeAli; Sympla bloqueia leitura automática).
- Eventos novos: 2 do Ziriguidum (18/11 e 28/11) e 8 do 3 Preto (19/11 a 13/12), todos com `seg:1`, preço null.
- Geocodificação: Nominatim inacessível deste ambiente; Ziriguidum e 3 Preto caíram no centro da cidade (aproximado). Coordenada nova do Zoológico descartada (o Zoo usa a chave `zoo`).
- Teste de sintaxe do JS: passou. Teste das sugestões: 12 geradas, nenhum lugar repetido em 200 semanas simuladas.
- Tag de backup: backup/pre-update-2026-11-18 (cópia em backups/2026-11-18/).
## 2026-11-19 (rotina diária)

- Fontes: Ziriguidum verificado no navegador do computador (1 evento em "Próximos eventos": 28/11, já no EVPAD). 3 Preto Bar não verificado: o pedido de permissão do WebFetch para o HojeAli expirou sem resposta; nenhuma outra via foi tentada.
- Eventos novos: 0.
- Eventos removidos: 0 (nenhum terminou há mais de 14 dias).
- Teste de sintaxe: não necessário (EVPAD sem mudança).
- Tag de backup: backup/pre-update-2026-11-19 (local, cópia em backups/2026-11-19/). Sem commit, nada mudou no EVPAD.

## 2026-11-22 (rotina diária)

- Fontes: Ziriguidum verificado no navegador do computador (1 evento em "Próximos eventos": 28/11, já no EVPAD). 3 Preto Bar não verificado: o pedido de permissão do WebFetch para o HojeAli expirou sem resposta; nenhuma outra via foi tentada.
- Eventos novos: 0.
- Eventos removidos: 10, todos de 5 a 7/11 (Projeto Quintalzinho no Jângal, Forró da Autêntica, Mariana Nunes e Marcelo Veronez interpretam Rita Lee, Elefante Groove, Bossa Sempre Nova, Cineclube Ibero-Americano, Chico Chico, Água Viva, Orquestra Mineira de Rock, Whindersson Nunes). EVPAD ficou com 45 eventos.
- social.json regenerado (build-social + embed-social). Sem local novo, geocodificação não rodou.
- Teste de sintaxe do JS: passou.
- Tag de backup: backup/pre-update-2026-11-22 (cópia em backups/2026-11-22/).

## 2026-11-23 (rotina semanal, semana de 23 a 29/11)

- Fontes (7): 6 responderam, 1 parcial. Portal BH /eventos abriu (só a página 1 de 8; 1 evento aproveitado) e /eventos/gratuitos deu 404. Clib abriu (páginas 1 a 3 de 17; 6 eventos). Circuito Liberdade abriu (1 evento; MM Gerdau e Centro Cultural Unimed não verificados, sites não resolveram). Palácio das Artes: 2 eventos. CCBB BH: 4 eventos ("Carregar mais" não percorrido). Sesc Minas: 2 eventos. Cine Santa Tereza: 3 sessões do forumdoc.
- Eventos propostos pelo planejamento: 18. Já existentes no EVPAD (Viva Mauricio, Karamazovianas, Picasso): 3, sem mudança. Descartados por mim por dado fraco: Casa dos Quadrinhos (página do evento não aberta) e Aconteceu, virou manchete (sem datas). Entraram para revisão: 10 (3 do forumdoc foram agrupados em 1).
- Revisão (1 rodada): 7 aprovados, 3 reprovados e removidos: Exposição de Longa Duração CCBB (duplica o `ccbb` do SEED e aparece na terça, dia fechado), forumdoc.bh no Cine Santa Tereza (obs com erro no dia 26/11), Visita guiada ao Cemitério do Bonfim (a visita é só domingo 29/11 às 9h, a entrada espalhava pela semana). Os dois últimos podem voltar corrigidos na próxima rodada. Ajustes menores nos aprovados: "Lírico na Cidade" (nome da página) e link do Clib em "Salve a Compositora" (origem do preço).
- Entraram 7 eventos. Preço null em Série BH Instrumental, Filarmônica em Câmara 6 e Elogio ao amor (página não confirma).
- Eventos antigos removidos: 4 (FIQ BH, Fase de crescimento, O filho, a mãe e o bicho, Espetáculo Pai). EVPAD ficou com 48.
- Geocodificação: Sala Minas Gerais e Igreja Batista do Barro Preto (exatas, conferidas no Barro Preto). Cemitério do Bonfim descartado junto com o evento. social.json regenerado.
- Teste de sintaxe do JS: passou.
- Tag de backup: backup/pre-update-2026-11-23 (cópia em backups/2026-11-23/).

## 2026-11-25 (rotina diária)

- Fontes: Ziriguidum verificado no navegador do computador (2 eventos em "Próximos eventos": 26/11 e 28/11; o de 28/11 já estava no EVPAD). 3 Preto Bar não verificado: o pedido de permissão do WebFetch para o HojeAli expirou sem resposta; nenhuma outra via foi tentada.
- Eventos novos: 1. "Quinta: DJ Vhinny convida", Ziriguidum, 26/11 às 22h, preço null (https://lets.events/e/quinta-dj-vhinny-convida/).
- Eventos removidos: 3 (Segunda no Cine apresenta Amores Expressos, 9/11; Abertura do 12º Presépio Colaborativo, 10/11; Cineclube Comum: Visões Táteis 5, 10/11). EVPAD ficou com 46 eventos.
- social.json regenerado (build-social + embed-social). Local já conhecido, geocodificação não rodou.
- Teste de sintaxe do JS: passou.
- Tag de backup: backup/pre-update-2026-11-25 (cópia em backups/2026-11-25/).

## 2026-11-26 (rotina diária)

- Fontes: Ziriguidum verificado no navegador do computador (2 eventos em "Próximos eventos": 26/11 e 28/11, ambos já no EVPAD). 3 Preto Bar não verificado: o pedido de permissão do WebFetch para o HojeAli expirou sem resposta; nenhuma outra via foi tentada.
- Eventos novos: 0.
- Eventos removidos: 1 (2º Encontro da Música Mineira, a grande final, 11/11). EVPAD ficou com 45 eventos.
- social.json regenerado (build-social + embed-social), sem mudança. Sem local novo, geocodificação não rodou.
- Teste de sintaxe do JS: passou.
- Tag de backup: backup/pre-update-2026-11-26 (cópia em backups/2026-11-26/).

## 2026-11-27 (rotina diária)

- Fontes: Ziriguidum verificado no navegador do computador (1 evento em "Próximos eventos": 28/11, já no EVPAD). 3 Preto Bar não verificado: o pedido de permissão do WebFetch para o HojeAli expirou sem resposta; nenhuma outra via foi tentada.
- Eventos novos: 0.
- Eventos removidos: 1 (Projeto Quintalzinho no Jângal, 12/11). EVPAD ficou com 41 eventos (contagem direta das entradas; a de 26/11 devia ser 42, não 45).
- social.json regenerado (build-social + embed-social), sem mudança. Sem local novo, geocodificação não rodou.
- Teste de sintaxe do JS: passou.
- Tag de backup: backup/pre-update-2026-11-27 (cópia em backups/2026-11-27/).

## 2026-11-30 (rotina semanal, semana de 30/11 a 6/12)

- Fontes: 7 de 7 abriram, com ressalvas. Portal BH 2 eventos usados (/eventos/gratuitos deu 404); Clib 9 (só 2 de 18 páginas de listagem vistas, 5/12 e 6/12 não apareceram); Circuito Liberdade 0 novos; Palácio das Artes 3 (listagem sem data nem preço, só 6 páginas abertas); CCBB BH 0 novos (já cadastrados, "Carregar mais" não expandido); Sesc Minas 1 (Karnak); Cine Santa Tereza 0 (sem sessões de 30/11 a 6/12 publicadas). Alguns itens vieram por mais de uma fonte.
- Eventos propostos: 14. Aprovados: 12. Reprovados: 2, descartados.
  - Mostra 5º Recorte FAMA BH: página e PDF não informam o local.
  - Banda Karnak: Show Mesozóico: o link do Sesc não traz preço nem unidade; preço e local vinham da Clib, que não estava no objeto. Pode entrar na próxima rodada com o link da Clib (https://clib.com.br/eventos/banda-karnak-show-mesozoico, R$ 35, 21h, Sesc Palladium).
- Eventos antigos removidos: 10 (terminaram antes de 16/11). EVPAD ficou com 46.
- Geocodificação rodou: 1 ponto novo exato (Museu Inimá de Paula) e 4 aproximados por bairro (Jack Rock Bar, Rota 677, CâmeraSete, Ponto Cultural CDL), todos coerentes com o bairro. social.json regenerado.
- Teste de sintaxe do JS: passou (antes e depois da revisão).
- Tag de backup: backup/pre-update-2026-11-30 (cópia em backups/2026-11-30/).

## 2026-12-01 (rotina diária)

- Fontes: Ziriguidum verificado no navegador do computador (3 eventos em "Próximos eventos": 3/12, 23/12 e 30/12). 3 Preto Bar não verificado: o pedido de permissão do WebFetch para o HojeAli expirou sem resposta; nenhuma outra via foi tentada.
- Eventos novos: 3, todos do Ziriguidum, preço null.
  - "Quinta: DJ Vhinny convida", 3/12 às 22h (https://lets.events/e/quinta-dj-vhinny-convida-2/).
  - "Quarta especial: Fim de ano no Ziriguidum", 23/12 às 22h (https://lets.events/e/quarta-especial-fim-de-ano-no-ziriguidun/).
  - "Quarta especial: Fim de ano no Ziriguidum", 30/12 às 22h (https://lets.events/e/quarta-especial-fim-de-ano-no-ziriguidun-2/).
- Eventos removidos: 0 (nenhum terminou antes de 17/11). EVPAD ficou com 49 eventos.
- social.json regenerado (build-social + embed-social), sem mudança. Local já conhecido, geocodificação não rodou.
- Teste de sintaxe do JS: passou.
- Tag de backup: backup/pre-update-2026-12-01 (cópia em backups/2026-12-01/).

## 2026-12-02 (rotina diária)

- Fontes: Ziriguidum verificado no navegador do computador (5 eventos em "Próximos eventos": 3/12, 23/12, 26/12, 30/12 e 2/1). 3 Preto Bar não verificado: o pedido de permissão do WebFetch para o HojeAli expirou sem resposta; nenhuma outra via foi tentada.
- Eventos novos: 2, ambos do Ziriguidum, preço null.
  - "Sábado: DJs", 26/12 às 22h (https://lets.events/e/sabado-djs-4/).
  - "Sábado: DJs", 2/1/2027 às 22h (https://lets.events/e/sabado-djs-5/).
- Eventos removidos: 0 (nenhum terminou antes de 18/11). EVPAD ficou com 51 eventos.
- social.json regenerado (build-social + embed-social), sem mudança. Local já conhecido, geocodificação não rodou.
- Teste de sintaxe do JS: passou. CRLF preservado.
- Tag de backup: backup/pre-update-2026-12-02 (cópia em backups/2026-12-02/).

## 2026-12-03 (rotina diária)

- Fontes: Ziriguidum verificado no navegador do computador (5 eventos em "Próximos eventos": 3/12, 23/12, 26/12, 30/12 e 2/1, todos já no EVPAD). 3 Preto Bar não verificado: a leitura do HojeAli via WebFetch voltou sem conteúdo; nenhuma outra via foi tentada.
- Eventos novos: 0.
- Eventos removidos: 3 (terminaram antes de 19/11): Encantaria ancestral: Nzinga 40 anos (18/11), Sinfônica Pop: Celebrando a Liberdade, com Sandra Sá (18/11), Quarta especial: Baile da Vem Vem (Ziriguidum, 18/11). EVPAD ficou com 48 eventos.
- social.json regenerado (build-social + embed-social), sem mudança. Sem local novo, geocodificação não rodou.
- Teste de sintaxe do JS: passou. CRLF preservado.
- Tag de backup: backup/pre-update-2026-12-03 (cópia em backups/2026-12-03/).

## 2026-12-04 (rotina diária)

- Fontes: Ziriguidum verificado no navegador do computador (5 eventos em "Próximos eventos": 5/12, 23/12, 26/12, 30/12 e 2/1). 3 Preto Bar não verificado: o pedido de permissão do WebFetch para o HojeAli expirou sem resposta; nenhuma outra via foi tentada.
- Eventos novos: 1, do Ziriguidum, preço null.
  - "Sábado: DJs Vhinny, Adriano e Yuga", 5/12 às 22h (https://lets.events/e/sabado-djs-vhinny-adriano-yuga/).
- Eventos removidos: 3 (terminaram antes de 20/11): Projeto Quintalzinho no Jângal (19/11), Feira Pindorama (19/11), Samba da Jú, Quintal de Casa com Simplicidade Samba (3 Preto, 19/11). EVPAD ficou com 46 eventos.
- social.json regenerado (build-social + embed-social), sem mudança. Sem local novo, geocodificação não rodou.
- Teste de sintaxe do JS: passou. CRLF preservado.
- Tag de backup: backup/pre-update-2026-12-04 (cópia em backups/2026-12-04/).

## 2026-12-06 (rotina diária)

- Fontes: Ziriguidum verificado no navegador do computador (4 eventos em "Próximos eventos": 23/12, 26/12, 30/12 e 2/1, todos já no EVPAD). 3 Preto Bar não verificado: o pedido de permissão do WebFetch para o HojeAli expirou sem resposta; nenhuma outra via foi tentada.
- Eventos novos: 0.
- Eventos removidos: 4 (terminaram antes de 22/11): Velhas Entre Linhas (20/11), Afrodiáspora: Edição Consciência Negra (20/11), Consciência Negra do 3Preto (3 Preto, 20/11), Samba tradicional + final da Sul-Americana (3 Preto, 21/11). EVPAD ficou com 41 eventos.
- social.json regenerado (build-social + embed-social), sem mudança. Sem local novo, geocodificação não rodou.
- Teste de sintaxe do JS: passou. CRLF preservado.
- Tag de backup: backup/pre-update-2026-12-06 (cópia em backups/2026-12-06/).

## 2026-12-07 (rotina semanal, semana de 7 a 13/12)

- Fontes (de 7): 6 abriram, 1 falhou. Portal BH: /eventos abriu (só a página 1 de 7 lida, 1 evento), /eventos/gratuitos deu 404. Clib: 5 de 18 páginas lidas, 13 eventos (Sesc coberto por ele). Circuito Liberdade: abriu, 0 eventos (listagem sem preço nem link próprio). Palácio das Artes: 1 evento (já estava no EVPAD). CCBB BH: 2 eventos ("Carregar mais" não acionado; "A Vingança das Ninfas" não aberta). Sesc Minas: 403, não abriu. Cine Santa Tereza: 1 evento. Cobertura incompleta: Clib 6 a 18 e Portal BH 2 a 7 não foram lidos.
- Eventos propostos: 16 pelo subagente. 3 já existiam no EVPAD (Viva Mauricio, Picasso, Viva o Filme) e não foram duplicados; 13 novos.
- Auditoria: 13 aprovados, 0 reprovados. Ajuste após a revisão: Natal BH Iluminada passou a hora_conhecida:false, para o horário 18h30 (só da abertura) não aparecer em todos os dias.
- Eventos antigos removidos: 5 (terminaram antes de 23/11): Eu e Meu Monstro, 55ª Mostra Japão, Mil maneiras de matar o tempo, Cine Santa Tereza programação de 17 a 22/11, 7 anos do Caldeirão do Simplicidade.
- Geocodificação: 5 locais novos (2 exatos: Pindorama e Parque das Mangabeiras; 3 por bairro). social.json regenerado.
- Teste de sintaxe do JS: passou. CRLF preservado.
- Tag de backup: backup/pre-update-2026-12-07 (cópia em backups/2026-12-07/).

## 2026-12-08 (rotina diária)

- Fontes: Ziriguidum verificado no navegador do computador (4 eventos em "Próximos eventos": 23/12, 26/12, 30/12 e 2/1, todos já no EVPAD). 3 Preto Bar não verificado: o pedido de permissão do WebFetch para o HojeAli expirou sem resposta; nenhuma outra via foi tentada.
- Eventos novos: 0.
- Eventos removidos: 0 (nenhum terminou antes de 24/11). EVPAD segue com 50 eventos.
- EVPAD sem mudança: build-social, embed-social e geocodificação não rodaram. Sem commit.
- Teste de sintaxe do JS: passou.
- Tag de backup: backup/pre-update-2026-12-08 (cópia em backups/2026-12-08/).

## 2026-12-09 (rotina diária)

- Fontes: Ziriguidum verificado no navegador do computador (4 eventos em "Próximos eventos": 23/12, 26/12, 30/12 e 2/1, todos já no EVPAD). 3 Preto Bar não verificado: o pedido de permissão do WebFetch para o HojeAli expirou sem resposta; nenhuma outra via foi tentada.
- Eventos novos: 0.
- Eventos removidos: 2 (terminaram antes de 25/11): Série BH Instrumental e XXIV Prêmio da Música Instrumental Mineira (24/11), Filarmônica em Câmara 6 (24/11). EVPAD ficou com 48 eventos.
- social.json regenerado (build-social + embed-social), sem mudança. Sem local novo, geocodificação não rodou.
- Teste de sintaxe do JS: passou. CRLF preservado.
- Tag de backup: backup/pre-update-2026-12-09 (cópia em backups/2026-12-09/).
- Complemento do mesmo dia: 3 Preto Bar verificado depois pelo navegador do computador (HojeAli). 3 eventos novos, preço null: Estraga Ceia 2026 do 3PRETO (24/12, 12h), Natal do 3PRETO (25/12, 16h), Último Samba do Ano do 3PRETO (27/12, 16h). Teste de sintaxe passou, CRLF preservado.

## 2026-12-11 (rotina diária)

- Fontes: Ziriguidum e 3 Preto Bar (HojeAli) verificados no navegador do computador. Ziriguidum: 4 eventos (23/12, 26/12, 30/12, 2/1), todos já no EVPAD; o de 26/12 mudou de link na lets.events (sabado-djs-4 para sabado-04), link atualizado. 3 Preto Bar: 5 eventos, 1 novo.
- Eventos novos: 1. Samba da Ju - Edição Forró Pé de Samba! (3 Preto Bar, 11/12, 20h30, preço null).
- Eventos removidos: 4 (terminaram antes de 27/11): Projeto Quintalzinho no Jângal (26/11), Quinta: DJ Vhinny convida (26/11), Lírico na Cidade (25/11), Final de Ano, Coral Sesc (25/11). EVPAD ficou com 48 eventos.
- social.json regenerado (build-social + embed-social), sem mudança. Local já tinha coordenada, geocodificação não rodou.
- Teste de sintaxe do JS: passou. CRLF preservado.
- Tag de backup: backup/pre-update-2026-12-11 (cópia em backups/2026-12-11/).

## 2026-12-12 (rotina diária)

- Fontes: Ziriguidum e 3 Preto Bar (HojeAli) verificados no navegador do computador. Ziriguidum: 4 eventos (23/12, 26/12, 30/12, 2/1), todos já no EVPAD. 3 Preto Bar: 4 eventos (13/12, 24/12, 25/12, 27/12), todos já no EVPAD.
- Eventos novos: 0.
- Eventos removidos: 1 (terminou antes de 28/11): Salve a Compositora! Negra Mina (27/11). EVPAD ficou com 47 eventos.
- social.json regenerado (build-social + embed-social), sem mudança. Sem local novo, geocodificação não rodou.
- Teste de sintaxe do JS: passou. CRLF preservado.
- Tag de backup: backup/pre-update-2026-12-12 (cópia em backups/2026-12-12/).

## 2026-12-13 (rotina diária)

- Fontes: Ziriguidum e 3 Preto Bar (HojeAli) verificados no navegador do computador. Ziriguidum: 4 eventos (23/12, 26/12, 30/12, 2/1), todos já no EVPAD. 3 Preto Bar: 4 eventos (13/12, 24/12, 25/12, 27/12), todos já no EVPAD.
- Eventos novos: 0.
- Eventos removidos: 1 (terminou antes de 29/11): Especial de aniversário Vhinny, Trio Dona Zefa (Ziriguidum, 28/11). EVPAD ficou com 46 eventos.
- social.json regenerado (build-social + embed-social), sem mudança. Sem local novo, geocodificação não rodou.
- Teste de sintaxe do JS: passou. CRLF preservado.
- Tag de backup: backup/pre-update-2026-12-13 (cópia em backups/2026-12-13/).

## 2026-12-14 (rotina semanal, semana de 14 a 20/12)

- Fontes (de 7): 7 abriram, com cobertura parcial. Portal BH /eventos: 2 eventos (só a página 1 de 7); Portal BH /eventos/gratuitos: erro 404; Clib: 2 (páginas 1 e 2 de 16); Circuito Liberdade: 4 (só a primeira de duas páginas, todos do CCBB); Palácio das Artes: 4; CCBB BH: 4 (o "Carregar mais" não abriu); Sesc Minas: 1; Cine Santa Tereza: 1 (item agregado). Clube de Jazz do Café não resolveu (domínio bloqueado na rede da sessão).
- Eventos propostos: 14. Já existiam no EVPAD e não foram duplicados: Viva Mauricio, A Alma Boa de Setsuan, Feira Pindorama. Descartado na triagem: 24º MUMIA (a página só diz "dezembro", sem dias). Enviados à revisão: 10. Aprovados: 9. Reprovado: 1.
- Reprovado: Cine Santa Tereza, programação de 15 a 20/12. A página diz que a programação é gratuita e a entrada estava com preco null, e a regra é descartar o reprovado em vez de refazer. Fica para a próxima rodada com preco 0.
- Eventos novos: 9 (Exposição de Longa Duração do CCBB, A Vingança das Ninfas, Concertos de Natal OSMG, Mundos Fantásticos, A Vida de Brian, Dois Franciscos, FIT BH Ato 1, Exposição Ju Cabeleireiro, Mibh Baden e Vinicius).
- Eventos antigos removidos: 2 (terminaram antes de 30/11): Mostra de cinema Entre Cantos e Resistências, Caldeirão do Simplicidade + Arlindinho e Banda.
- Coordenadas novas: Teatro Marília, Centro de Arte Popular (exatas) e Cine Theatro Brasil Vallourec (aproximada, bairro). Conferidas, coerentes com o endereço. social.json regenerado.
- Teste de sintaxe do JS: passou. CRLF preservado.
- Tag de backup: backup/pre-update-2026-12-14 (cópia em backups/2026-12-14/).

## 2026-12-15 (rotina diária)

- Fontes verificadas (navegador do computador do usuário): Ziriguidum (https://lets.events/organizer/ziriguidunculturalbh) e 3 Preto Bar (https://hojeali.com/belo-horizonte-mg/local/3-preto-bar/).
- Eventos novos: Ziriguidum, "Quinta: DJ Vhinny" (17/12, 22h, https://lets.events/e/quinta-dj-vhinny-40/) e "Sexta: Direto da Vitrola com os DJs Vhinny, Paulinho (SP) e Ehsan (Munique)" (18/12, 22h, https://lets.events/e/sexta-edicao-direto-da-vitrola-com-os-djs-vhinny-paulinho-sp-e-ehsan-munique/). 3 Preto: nada novo (Estraga Ceia, Natal e Último Samba do Ano já estavam no EVPAD).
- Removidos (mais de 14 dias): Recital da Academia Filarmônica (30/11).
- build-social e embed-social rodados; sem local novo, geocode não rodado. Teste de sintaxe do JS: ok.
- Backup: tag backup/pre-update-2026-12-15, cópias em backups/2026-12-15/.

## 2026-12-17 (rotina diária)

- Fontes verificadas (navegador do computador do usuário): Ziriguidum (https://lets.events/organizer/ziriguidunculturalbh), 6 eventos (17/12 a 2/1), todos já no EVPAD; 3 Preto Bar (https://hojeali.com/belo-horizonte-mg/local/3-preto-bar/), 6 eventos.
- Eventos novos (3 Preto): "O último Samba da Ju do ano!" (18/12, 20h30), "Quintal 3PRETO: Último Samba do Ano de BH" (30/12, 19h), "Primeiro Samba do Ano: aniversário de 5 anos da Resenha do Edgar" (1/1, 16h).
- Removidos (mais de 14 dias): Concertos da Liberdade: Juventude e Fantasia (2/12), Quarta Jack! Harde + Velotrol (2/12). EVPAD ficou com 55 eventos.
- build-social e embed-social rodados; sem local novo, geocode não rodado. Teste de sintaxe do JS: ok. CRLF preservado.
- Backup: tag backup/pre-update-2026-12-17, cópias em backups/2026-12-17/.

## 2026-12-18 (rotina diária)

- Fontes verificadas (navegador do computador do usuário): Ziriguidum (https://lets.events/organizer/ziriguidunculturalbh), 5 eventos (18/12 a 2/1), todos já no EVPAD; 3 Preto Bar (https://hojeali.com/belo-horizonte-mg/local/3-preto-bar/), 8 eventos.
- Eventos novos (3 Preto): "Samba Tradicional - O Melhor Sábado do Mundo" (19/12, 18h), "Caldeirão do Simplicidade + Samba da Januário" (20/12, 16h).
- Removidos (mais de 14 dias): Quinta: DJ Vhinny convida, Quintalzinho do Jângal + Índio, Lírico no Museu, Concerto de Final de Ano da Orquestra de Câmara Sesc (todos 3/12). EVPAD ficou com 53 eventos.
- build-social e embed-social rodados; sem local novo, geocode não rodado. Teste de sintaxe do JS: ok. CRLF preservado.
- Backup: tag backup/pre-update-2026-12-18, cópias em backups/2026-12-18/.

## 2026-12-19 (rotina diária)

- Fontes verificadas (navegador do computador do usuário): Ziriguidum (https://lets.events/organizer/ziriguidunculturalbh), 4 eventos (23/12 a 2/1), todos já no EVPAD; 3 Preto Bar (https://hojeali.com/belo-horizonte-mg/local/3-preto-bar/), 7 eventos, todos já no EVPAD.
- Eventos novos: 0. Corrigido o link do HojeAli de "Primeiro Samba do Ano: aniversário de 5 anos da Resenha do Edgar" (1/1), que mudou de endereço na página da casa.
- Removidos (mais de 14 dias): Rock Friday: Mixtape & Lurex, Festival de Cinema Francês do Brasil: A Casa das Mulheres, Show com a Roda do Raul (todos 4/12). EVPAD ficou com 50 eventos.
- build-social e embed-social rodados, sem mudança; sem local novo, geocode não rodado. Teste de sintaxe do JS: ok. CRLF preservado.
- Backup: tag backup/pre-update-2026-12-19, cópias em backups/2026-12-19/.
