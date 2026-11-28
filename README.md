# RPG — Mesa Digital

Protótipo web v0.1 de RPG de mesa 2D, em português. Nome provisório.

## Executar

Abra `index.html` em um navegador moderno ou sirva a raiz por um servidor HTTP local (`python -m http.server 8000`). Para publicação estática, habilite GitHub Pages em Settings > Pages > Deploy from a branch > main / (root). Não há dependências externas nem build nesta etapa.

## Recursos

- Campanhas independentes, fichas editáveis com seis atributos, nível, XP, vida, armadura e inventário.
- Dados D4, D6, D8, D10, D12, D20 e D100; bônus, dificuldade, vantagem/desvantagem e teste de atributo com proficiência opcional.
- Mapa 10x10 com miniaturas, NPCs, paredes e água; movimentação manual.
- Iniciativa, rodadas, turnos, diário de ações livres, notas e regras do mestre.
- Persistência em localStorage, exportação/importação JSON. Mantenha backups.

## Limitações da v0.1

Não possui multiplayer, autenticação, mestre IA, rolagens privadas, combate automatizado completo, editor de mapas avançado, APK ou PWA. Os testes de regras são genéricos, não reproduzem integralmente um sistema comercial. O mestre arbitra deslocamento, ações e consequências. A interface de mestre e jogador é compartilhada. O protótipo necessita de testes funcionais em navegadores e Android.

## Próximas etapas

1. Extrair motor de regras e estado para módulos testáveis; testes automatizados e regras configuráveis.
2. Separar permissões de mestre e jogador, ampliar mapa, fichas, condições, equipamentos e combate.
3. Implementar servidor autoritativo com protocolo de comandos/eventos, persistência e reconexão; sincronizar clientes por WebSocket.
4. Empacotar com Capacitor e implementar servidor local Android nativo; descobrir salas LAN/hotspot com entrada manual por IP como alternativa. Testar isolamento de clientes e restrições de rede Android. Nenhum servidor local é fornecido por GitHub Pages.
5. Implementar hospedagem multiplayer pela internet e mestre IA opcional, sem tornar a internet obrigatória para sessões locais.

## Oficina de recursos (v0.2)

- Azgaar: exporte o mapa em PNG ou JPEG e importe como fundo da grade. Fonte: https://azgaar.github.io/Fantasy-Map-Generator/ — MIT.
- Watabou One Page Dungeon: exporte PNG e importe como fundo da grade. Fonte: https://watabou.itch.io/one-page-dungeon — o autor permite o uso das imagens geradas.
- Universal LPC: exporte spritesheet PNG e Credits TXT. Na oficina, escolha quadro (64 px por padrão), confira a prévia e cole os créditos; selecione a licença compatível com seu uso e respeite eventuais obrigações de compartilhamento dos recursos. Fonte: https://liberatedpixelcup.github.io/Universal-LPC-Spritesheet-Character-Generator/.
- Kenney Tiny Dungeon: extraia o pacote CC0, selecione PNG individual ou recorte a folha de tiles em quadros de 16 px. Aplique a piso, parede, água ou miniatura. Fonte: https://kenney.nl/assets/tiny-dungeon.

As imagens são armazenadas junto à campanha em formato raster, incluídas nos backups JSON e exibidas sem chamadas externas durante a partida. O limite total de dados após importação é de aproximadamente 4 MB de texto JSON; use arquivos pequenos. O fundo visual é ajustado à grade quadrada 10x10; a geometria, escala e colisão não são importadas automaticamente. Sprites são quadros estáticos. Os geradores continuam externos: não estão incorporados ou automatizados. Nenhum pacote gráfico de terceiros foi redistribuído no repositório. A oficina ainda precisa de testes em navegador e Android.

## Interface de jogo (v0.3)

- Tela inicial de campanhas, mesa central e abas de dados, turnos, ficha, inventário, mestre e oficina.
- Gerador próprio de pixel art com quatro biomas (floresta, masmorra, vila e deserto), seed reproduzível e obstáculos; novas campanhas começam com floresta procedural. Campanhas anteriores mantêm seus terrenos e mapas importados.
- Miniaturas 2D estáticas geradas localmente, personalização de pele, cabelo, roupa e estilo, animação visual de rolagem e resumo de PV.
- Modos de interface mestre/jogador: somente alternância visual local, não controle de acesso nem multiplayer. Ações e regras continuam adjudicadas pelo mestre.
- Mantém o formato de dados e a chave de salvamento anteriores. Recomenda-se exportar backup antes de atualizar. O gerador próprio não incorpora código ou assets dos geradores externos; a importação manual da v0.2 continua disponível.
- Ainda não houve teste de execução em navegador ou Android; multiplayer, IA, APK e animações de movimento permanecem pendentes.

## V0.4 — Primeira aventura guiada

- Menu Jogar, Meus personagens, Minhas campanhas e Configurações.
- Criação guiada de personagem e campanha; três classes iniciais, atributos editáveis, aparência e inventário inicial.
- Aventura solo O Farol de Valeverde: três capítulos com testes D20, dificuldades, XP, consequências narrativas e progresso persistente.
- Mesa livre para mestre humano, painéis retráteis e mapa em destaque.
- Ações livres podem ser registradas no diário; o tutorial automatiza apenas escolhas previstas. Não possui mestre IA nem multiplayer; as opções de sala estão desabilitadas.
- Mantém a chave de salvamento e estrutura anterior. JavaScript passou na verificação sintática; ainda falta testar os fluxos em navegador e Android.
