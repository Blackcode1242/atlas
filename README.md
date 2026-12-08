# Atlas

Extensão para mapas de exploração no Owlbear Rodeo.

## Primeira versão

- O mestre escolhe um mapa da biblioteca Owlbear ou envia uma imagem.
- O mestre coloca pins, escolhe se ficam ocultos, visíveis com descrição básica ou revelados, e edita as informações dos lugares.
- O mestre escolhe uma de três transições de abertura e a imagem do marcador do grupo.
- Jogadores abrem seu visualizador pelo ícone da extensão.
- O marcador do grupo pode ser movido por qualquer jogador e sua posição é compartilhada em tempo real.

## Desenvolvimento local

Sirva esta pasta por um servidor HTTP local, configure os endereços do `manifest.json` para esse servidor e adicione o manifesto ao perfil do Owlbear como extensão de desenvolvimento. A extensão usa o SDK oficial `@owlbear-rodeo/sdk` v3.

## Dados e privacidade

Pins ocultos e descrições ainda não reveladas ficam no armazenamento local do navegador do mestre. Apenas o mapa e os dados que os jogadores podem ver são publicados nos metadados da sala. Para usar o editor do mestre em outro dispositivo, será necessário exportar/importar a configuração ou adicionar armazenamento próprio.

Os metadados da sala têm limite compartilhado entre extensões. O Atlas guarda apenas URLs de imagens, texto e posições; os arquivos de imagem permanecem na biblioteca do Owlbear.
