# Atlas — tutorial de uso

O Atlas é uma extensão de exploração para Owlbear Rodeo. O mestre configura o mapa e seus pins; cada jogador pode abrir o mapa em tela cheia e mover o marcador compartilhado do grupo.

## 1. Publicar o Atlas no GitHub Pages

1. Abra **Settings → Pages** neste repositório.
2. Em **Build and deployment**, escolha **Deploy from a branch**.
3. Selecione a branch \`main\` e a pasta \`/(root)\`, depois clique em **Save**.
4. Aguarde a publicação. Confira se \`https://blackcode1242.github.io/atlas/manifest.json\` mostra o manifesto da extensão.

## 2. Adicionar ao Owlbear Rodeo

1. No Owlbear, abra seu perfil e escolha **Add Extension**.
2. Cole \`https://blackcode1242.github.io/atlas/manifest.json\`.
3. Adicione o Atlas e habilite a extensão na sala em que vai jogar.

## 3. Configuração do mestre

1. Clique no ícone do Atlas na sala.
2. Em **Imagem do mapa**, escolha uma imagem da Biblioteca Owlbear. Para importar um arquivo novo, clique em **Enviar imagem** e depois selecione a imagem que acabou de enviar.
3. Dê um nome ao mapa, escolha uma imagem para o marcador do grupo e selecione uma das três animações de abertura.
4. Clique em **Editar pins**. No mapa em tela cheia, use **＋ Colocar pin** e clique no ponto desejado.
5. Selecione o pin para editar seu nome, informações públicas e notas privadas.
6. Escolha o estado do pin:
   - **Oculto:** só o mestre vê o pin.
   - **Visível · desconhecido:** jogadores veem o pin e recebem a mensagem padrão.
   - **Revelado:** jogadores veem o pin e as informações públicas.

A configuração é salva automaticamente.

## 4. Jogadores

Clique no ícone do Atlas para abrir o mapa em tela cheia. Toque em um pin visível para ler as informações disponíveis. Arraste o marcador do grupo para atualizar a posição compartilhada; quem estiver com o mapa aberto recebe a mudança em tempo real.

## Privacidade e salvamento

Os pins ocultos e as notas privadas do mestre ficam no armazenamento local do navegador do mestre. O Atlas publica na cena apenas o mapa, os pins que os jogadores podem ver, as descrições já reveladas e a posição do grupo. Assim, os segredos não são enviados aos jogadores.

A configuração privada ainda fica neste navegador. Para usar o editor em outro dispositivo, será necessário criar uma função de exportar/importar.

## Se algo não aparecer

- Confirme que está usando o Atlas dentro de uma sala do Owlbear e que a extensão está habilitada nela.
- Depois de enviar uma imagem, escolha-a pela **Biblioteca Owlbear**. O envio sozinho não seleciona o mapa.
- Pins só podem ser colocados no modo **Editar pins**: clique em **＋ Colocar pin** e então no mapa.
- Se o mapa não carregar, tente selecioná-lo novamente pela biblioteca e confirme que a imagem aparece na prévia do mestre.
