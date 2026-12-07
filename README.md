# Cloud AFK

Painel web/PWA em português para controlar futuramente **um Android virtual remoto**.

## Estado real do projeto

**Protótipo de interface — ainda não é um celular na nuvem.**

- [x] Interface responsiva com tema preto e roxo.
- [x] Manifesto PWA e service worker.
- [x] Campo para endereço WebSocket seguro (`wss://`).
- [x] Painel só libera comandos depois de receber `session_ready` do servidor.
- [ ] Servidor Android virtual hospedado.
- [ ] Transmissão da tela por WebRTC.
- [ ] Canal autenticado para comandos remotos.
- [ ] Testes de estabilidade e funcionamento prolongado.

## Como a conexão deverá funcionar

O navegador envia uma mensagem inicial ao servidor:

```json
{"type":"client_hello","app":"Cloud AFK","version":"0.3","capabilities":["remote_commands","webrtc_video"]}
```

O servidor só deve confirmar uma sessão realmente pronta enviando:

```json
{"type":"session_ready"}
```

Também pode encerrar a sessão com `{"type":"session_closed"}` ou informar um erro com `{"type":"error","message":"..."}`.

**Importante:** abrir a conexão WebSocket não significa que existe um Android ligado. O servidor ainda precisa ser construído e implantado. O vídeo exigirá negociação WebRTC (ou tecnologia equivalente), e os comandos precisam de autenticação e validação no servidor.

## Próxima etapa técnica

Escolher e testar uma infraestrutura Android remota que possa executar uma instância Android real. Antes de prometer uso 24 horas, será necessário verificar custo, limites de sessão, política de uso, persistência e disponibilidade. Não há hospedagem gratuita 24/7 garantida.

## Publicação

O projeto pode ser publicado como site estático pelo GitHub Pages. O Pages hospeda apenas os arquivos da interface; não hospeda o Android virtual nem executa Roblox.

## Segurança

- Use somente um endpoint próprio e confiável com HTTPS/WSS.
- Não coloque senhas, tokens ou chaves privadas no código do site.
- O servidor deverá autenticar o usuário e limitar os comandos aceitos.
- Use o Roblox conforme as regras da plataforma.
