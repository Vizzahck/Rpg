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
