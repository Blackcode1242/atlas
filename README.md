# Atlas — tutorial de uso

O Atlas é uma extensão de exploração para Owlbear Rodeo. O mestre configura um mapa e seus pins. Os jogadores abrem esse mapa em tela cheia e podem mover o marcador compartilhado do grupo.

## Publicar no GitHub Pages

1. Abra **Settings → Pages** neste repositório.
2. Em **Build and deployment**, escolha **Deploy from a branch**.
3. Selecione **main** e **/(root)**, depois clique em **Save**.
4. Confira se \`https://blackcode1242.github.io/atlas/manifest.json\` mostra o manifesto.

## Instalar no Owlbear

1. No Owlbear, abra seu perfil e escolha **Add Extension**.
2. Cole \`https://blackcode1242.github.io/atlas/manifest.json\`.
3. Adicione o Atlas e habilite a extensão na sala.

## Configuração do mestre

1. Na sala, clique no ícone do Atlas.
2. Escolha uma imagem da **Biblioteca Owlbear** ou clique em **Enviar imagem**. Após o envio, selecione a imagem para usá-la.
3. Informe o nome da cidade, escolha uma imagem para o marcador do grupo e selecione uma das três animações semi 3D (sanfona, cartaz ou livro). Os botões **Remover mapa** e **Remover marcador** limpam cada item.
4. Clique em **Editar pins** para abrir o mapa em tela cheia.
5. Clique em **＋ Colocar pin** e depois no ponto do mapa. Selecione o pin para editar nome, informações públicas e notas privadas.
6. Escolha o estado: **Oculto** (só o mestre vê), **Visível · descrição básica** (jogadores veem o pin e uma mensagem padrão) ou **Revelado** (jogadores veem as informações públicas).

As alterações são salvas automaticamente.

## Jogadores

Clique no ícone do Atlas para abrir o mapa em tela cheia. Use a roda do mouse ou os controles **− / +** para ajustar o zoom. Arraste o mapa quando ampliado para explorar outras áreas. O botão **⌖** redefine zoom e posição. Passe o mouse sobre um pin ou toque nele para ver as informações liberadas. Arraste o marcador do grupo para compartilhar uma nova posição em tempo real.

## Privacidade e salvamento

Pins ocultos e notas privadas ficam no armazenamento local do navegador do mestre. A cena recebe apenas o mapa, os pins visíveis, descrições reveladas e posição do grupo. A configuração privada ainda não é transferida para outro dispositivo.

O Atlas salva os dados públicos nos metadados da cena ativa, não nos metadados da sala. Cada cena tem sua própria configuração de mapa. Dados de versões anteriores são aproveitados na primeira abertura pelo mestre, quando ainda estão disponíveis no navegador ou na sala.

## Se algo não aparecer

- Confirme que a extensão está habilitada na sala e que há uma cena aberta.
- Depois de enviar uma imagem, selecione-a na janela da biblioteca para associá-la ao mapa.
- Para criar pins, abra **Editar pins**, clique em **＋ Colocar pin** e depois no mapa.
- Recarregue a sala do Owlbear depois que o GitHub Pages publicar uma nova versão.


## Cobertura e títulos no mapa (0.5.10)

No modo **Editar pins**, o mestre pode usar a seção **Cobertura e títulos**:
- **Pincel** e **Polígono** criam uma cobertura com textura de giz seco, formada por rasuras em zigue-zague, traços de pressão variável e pontas esvanecidas.
- **Borracha** revela o mapa por onde o mestre arrasta; sliders ajustam pincel e borracha e **Revelar tudo** apaga toda a cobertura com animação.
- **Desfazer** e **Refazer** controlam alterações de cobertura e títulos.
- **Título** permite nomear regiões; selecione o título no painel para alterar texto, tamanho, cor e alinhamento; arraste-o no mapa para reposicionar.

Sobreposições são unificadas para que pinceladas repetidas não escureçam a mesma área. A textura simula giz seco sobre o papel, com pequenas partículas e traços em zigue-zague que perdem força nas pontas. As apagadas ficam limitadas às coberturas existentes no momento: uma nova pincelada pode cobrir novamente uma região revelada. Coberturas e títulos são sincronizados com os jogadores e salvos como dados vetoriais vinculados à cena.
