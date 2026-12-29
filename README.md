# HUNTERA Companion

Navegador para Windows feito para o [HUNTERA](https://huntera.com.br): até **4 contas** numa janela só, um **modo leve** para PC fraco e um painel com os dados das suas hunts e do seu patrimônio.

Projeto independente, sem vínculo com o HUNTERA.

## ⬇️ Baixar
Vá em **[Releases](../../releases/latest)** e baixe `HUNTERA-Companion-Setup-<versão>.exe`.

- Windows 10 ou 11 (64 bits). Não precisa de administrador nem de Node.js.
- Na primeira vez o Windows pode mostrar **"O Windows protegeu o computador"**, porque o instalador não tem assinatura digital paga. Clique em **Mais informações → Executar assim mesmo**.
- Confira o arquivo pelo SHA-256 publicado em cada Release.

## O que ele faz
- **4 contas isoladas:** cada conta tem o próprio login e os próprios dados, então entrar numa não derruba a outra. O login fica salvo no seu PC, e dá para entrar com o Google.
- **Mosaico, Abas e Análise:**
  - Mosaico mostra as contas lado a lado, todas no layout de desktop do jogo;
  - Abas mostra uma por vez;
  - Análise mostra só os dados, com o jogo de todas as contas parado de desenhar e elas continuando a caçar.
- **Economia e Ultra Light:** a conta que não está na tela para de desenhar o jogo e sai da memória RAM. Com a janela minimizada, isso vale para todas. Com 4 contas no jogo, medimos cerca de 4,7 GB no mosaico, 1,1 GB com ele minimizado e 0,7 GB na Análise.
- **Análise**, da operação inteira (até 2 parties de 4), de uma party ou de um personagem:
  - **Painel:** patrimônio, lucro e o que fazer para lucrar mais. Cada conclusão mostra as provas e o grau de confiança.
  - **Ao vivo:** lucro e XP por hora, dano, vida, mana, stamina e drops de cada personagem.
  - **Onde caçar:** prevê quanto cada hunt do jogo renderia por hora para a sua party, com a faixa, o risco e a certeza de cada previsão. Escolha uma e veja a barra, as poções, o equipamento e os imbuements de cada personagem para ela. Uma aba mostra a previsão conferida com as hunts que vocês já fizeram.
  - **Guia da hunt, com a party primeiro:** abre com a party inteira: o lucro por hora, o papel de cada um, o que trocar e, para cada personagem, a barra de ações em código. É copiar e colar no jogo, em "Import a set from code…". Dali você desce para cada personagem, com a Roda do Destino desenhada, os pontos de cada fatia e a ordem de preencher. A roda também sai como código do planejador do site do Tibia; no HUNTERA, os pontos são postos à mão.
  - **Um personagem:** segue o lugar onde ele está e diz o que usar ali: as magias e runas na ordem da barra, qual poção e em que porcentagem de vida e mana, munição, equipamento, imbuements e ajustes de batalha. Leva em conta a área de cada magia, runa e flecha, a fraqueza dos monstros, o dano que você leva, o preço das poções e o que você já veste, e mostra o que mudar na sua barra atual. A recomendação se refaz quando você muda a barra, a roda, um item ou a maestria. O app só recomenda: quem configura é você.
  - **A prova de cada recomendação:** gráficos de quais magias valem o turno e de quanto cada parte da roda rende por hora. Clique em uma para ver a conta. O valor da roda é estimado pelo dano medido; quando você troca de roda, o app compara as hunts de antes e depois.
  - **Alcance das magias:** quantos monstros cada magia acertou, comparado com quantos poderia acertar em uma posição melhor.
  - **A melhor combinação para lucrar:** escolhe tudo junto (itens, tier da arma, imbuements, munição, poções, Roda do Destino e maestria da arma) para a party render mais gold por hora gastando o mínimo. Diz também quem da party cura mais barato e o que parar de usar, porque custa mais do que devolve. Separa o que é de graça, o que é barato e o que é investimento, com o preço e em quantos dias se paga. O ganho sai como faixa, porque só o servidor sabe se mais dano vira mais loot naquele lugar. Para a conta ficar completa, abra uma vez, com o app aberto: a janela da roda, a janela Weapon Proficiency e o santuário de imbuements.
  - **Bestiário:** quais bestiaries fazer, em que ordem e a que custo, para ganhar +1% de dano por monstro.
    - **Premium primeiro:** só entram as horas que sobram depois de garantir a premium de 30 dias de todas as contas, no ritmo mais lento medido. Se não sobra nada, a tela diz isso e quando vai sobrar.
    - **Roteiro pronto:** as hunts para montar no roteiro do jogo, quantas voltas, quando trocar e quais fases pagar.
    - **Catálogo:** todos os monstros, com busca, e o andamento de cada personagem. Cada número diz se veio do jogo, se foi medido ou se é estimativa. Até você entrar no jogo com esta versão, abates e preços são estimados pelo Tibia.
    - O app não monta o roteiro nem paga fase: quem faz isso no jogo é você.
  - **Bosses:** quais valem a pena, com fraqueza, posição de cada um, caminho, exigências e loot. Escolha os seus e receba a ordem, a conta do roteiro, onde gastar pontos e uma barra única por personagem, em código. Vida, golpes e chance de loot são do Tibia, porque o jogo não envia esses números.
  - **Premium:** quando vence em cada conta, quantas coins faltam e o caminho mais barato até elas, com as taxas: comprar no leilão, criar uma ordem de compra, vender gold no RMT e comprar na loja, ou pagar a loja direto.
  - **Preço da coin:** candles de 1 hora, 4 horas e 1 dia, média de 9, setups 9.1 a 9.4 e price action, com um placar que mostra quantas vezes cada sinal acertou aqui. O jogo só mostra o preço com o mercado aberto, então o gráfico depende de você abrir o mercado de vez em quando.
  - **Economizar:** o que sobra por hora depois do imbuement, o destino de cada loot em código, preys paradas, material de imbuement mais barato e até quanto vale pagar por stamina.
  - **Hunts:** onde vale mais a pena caçar e quais formações rendem mais.
  - **Gastos:** cada categoria e cada item, e o que sai mais barato no mercado.
  - **O que comprar:** para cada personagem, quais itens e imbuements valem o preço que estão no leilão agora, pelo dano que ele leva e causa nas hunts, e em quantos dias se pagam. Os atributos e o preço médio chegam quando você entra no jogo; abrir o leilão atualiza para a menor venda do momento.
  - **Investimentos:** se a troca de item, o tier ou o imbuement se pagou, comparando antes e depois.
  - **Mercado:** guardar coin ou vender gold, preço da coin e itens do seu loot que um comprador paga melhor que o NPC. Anúncio sem comprador não conta como ganho.
  - **RMT:** quem está vendendo gold e itens por dinheiro no jogo, por quanto, e como isso se compara ao leilão. Entra quando você abre a aba RMT.
  - **Personagens** e **Dano e skills:** o que melhorar em cada um e as combinações de skills que dão mais dano.
  - **Patrimônio:** gold por party, baú, coins e vendas por dinheiro. Transferências entre os seus personagens não contam como lucro.
  - **Projeções:** ganho esperado em 7, 30 e 90 dias, com a faixa de variação.
  - **Dados do jogo:** o que o app lê de cada personagem, quando cada leitura se atualiza e tudo o que o jogo envia, com as ideias do que ainda dá para usar.
  - **Com o app fechado:** ao voltar, mostra quanto gold e XP cada personagem ganhou enquanto isso.
  - **Valores em gold, R$ ou US$**, pela cotação lida no jogo ou pela que você digitar.
- **Avisos do Windows** (desligados por padrão): conta saiu do jogo, personagem morreu, personagem parado na hunt, stamina baixa.
- **Backup do histórico** pelo próprio app.

## O que ele NÃO faz
- **Não joga por você:** nada de bot, macro, movimentação, combate, coleta, uso de item ou login automático. Você clica em **Jogar** em cada conta.
- **Não mexe no jogo:** não injeta scripts e não envia nada ao servidor. Os dados vêm só da leitura da conexão do próprio cliente oficial, a mesma que a aba Network do navegador mostra. Das páginas, ele lê só duas respostas: a lista de personagens (de onde sai o vencimento da premium) e a tabela de pacotes de coins.
- **Não usa conexão própria com o servidor:** o jogo roda sempre na página oficial.
- **Não guarda senha** e não copia os seus cookies. O login é feito por você, no site oficial.
- **Respeita o limite oficial de 4 contas.**

## Privacidade
- Tudo fica só no seu PC, em `%APPDATA%\HUNTERA Companion\`. Nada é enviado para fora.
- Além do site do jogo, o app só consulta as Releases deste repositório no GitHub, para procurar atualizações. Nenhum dado seu vai nessa consulta.
- Nomes de outros jogadores não são gravados, com duas exceções: o comprador de uma venda que **você** confirmou e o vendedor de uma oferta do RMT, que o app apaga quando a oferta sai do ar ou depois de 7 dias sem ser vista.
- O conteúdo do chat e das mensagens privadas não é usado nem guardado. Para a tela Dados do jogo, o app só conta quantas mensagens de cada tipo chegaram e quais campos elas têm, sem os valores.

## Atualizar
**A partir da versão 0.9.2, o app se atualiza sozinho:**
- Ao abrir, e a cada 6 h, ele procura uma versão nova aqui nas Releases e baixa em segundo plano.
- Quando terminar, aparece o botão **Atualizar** na barra lateral.
- O app nunca reinicia sozinho no meio do jogo. Se você não clicar, a atualização é instalada quando você fechar o app.
- Para procurar na hora, use **Ajustes → Procurar atualização**.

Versões até a 0.9.1 não se atualizam sozinhas: baixe a mais nova uma vez e rode por cima. Seus dados e logins continuam.

## Backup e restauração
- **Fazer backup:** use **Ajustes → Fazer backup**. Os logins não entram no backup.
- **Restaurar:**
  1. Feche o app.
  2. Copie o arquivo do backup para `%APPDATA%\HUNTERA Companion\data\companion.db`.
  3. Apague `companion.db-wal` e `companion.db-shm`, se existirem.
  4. Abra o app.

## Desinstalar
Use **Configurações → Aplicativos → HUNTERA Companion → Desinstalar**. Para apagar também o histórico e os logins, apague a pasta `%APPDATA%\HUNTERA Companion\`.
