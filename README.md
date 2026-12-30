# Nova

![Oi. Eu sou a NOVA. Sua assistente no Windows](imagens/01-capa.jpg)

Assistente de desktop para Windows: uma barra no topo da tela, com conversa por texto e voz, controles do sistema e um rosto que reage ao que acontece.

Site: **[einova.com.br](https://einova.com.br)**

> **Versão beta.** Este repositório guarda só as versões para baixar e as notas de cada uma. O código não fica aqui.

## Conheça

### NOVA Dock

Um Dock no lugar da barra do Windows.

![Monitor com o NOVA Dock no pé da tela](imagens/02-dock.jpg)



https://github.com/user-attachments/assets/b41e0aad-2ce2-472a-bb8b-bb9d818c7db2



### Arquivos, com conferência antes

Você pede, ela mostra o que vai mudar e só faz depois do seu aceite. Precisa de uma chave do Gemini ou da OpenAI.

![Pedido para organizar uma pasta, com os botões Cancelar e Autorizar](imagens/03-organizacao.jpg)


https://github.com/user-attachments/assets/1cef8c40-1348-4ecb-850d-1b9563e4ec9f



### Seu dia

![Cartão de bom dia com hora, lembrete e clima](imagens/04-bom-dia.jpg)


https://github.com/user-attachments/assets/35ce4672-e2ee-4b9f-9780-41f37735b38e



### Música na barra

![Player de música aberto abaixo da barra](imagens/05-musica.jpg)


https://github.com/user-attachments/assets/447f755b-3224-41e3-88d4-8d24a177362d



### Busca, arquivos, luzes e PC

![Quatro painéis: busca, envio de arquivos, iluminação e estado do computador](imagens/06-comandos.jpg)


https://github.com/user-attachments/assets/a41f4247-7e1e-4f54-932a-2d6f3bc2fc32




https://github.com/user-attachments/assets/d4cb9780-0f9f-4916-be8c-16610a6b676e



### NOVA no celular Android

Converse com a NOVA, jogue arquivos do celular para o PC e do PC para o celular e use os controles dele. Vem desligado: ative em **Configurações > Integrações** e leia o QR code.

*Imagens e vídeos de demonstração, com dados fictícios.*

## Baixar

Baixe o **[instalador mais recente](https://github.com/fagnerlemes/nova-releases/releases/tag/v1.46.0)** (`Nova-Setup-1.46.0.exe`). Na primeira abertura, ela mede o PC e sugere o que deixar ligado. Depois, a própria Nova avisa das versões novas.

- Windows 11, 64 bits. No Windows 10 ela ainda não foi testada.
- O instalador tem cerca de 350 MB, porque traz o reconhecimento de fala que funciona sem internet. A voz em português é baixada no primeiro uso (354 MB); até lá, ela responde por escrito.
- Na primeira vez, o Windows pode mostrar "O Windows protegeu o computador". Clique em **Mais informações** e depois em **Executar assim mesmo**. O aviso aparece porque o instalador ainda não tem certificado de editor.

## Acesso por convite

Desde a versão 1.42.0, a Nova pede uma ativação com o e-mail e o código do convite. Num PC novo, ela pede isso ao abrir.

- Quem já usava a Nova tem até **31/01/2027** para ativar.
- Cada pessoa pode usar a Nova em até 3 PCs.
- Dúvidas: novadock.acesso@gmail.com

## Atualizações

Depois de instalada, a Nova procura versões novas aqui e avisa quando houver uma. Nada é baixado sem o seu aceite.

- Correções pequenas chegam como **patch**, de poucos MB. De tempos em tempos sai um instalador completo.
- Todo arquivo é **assinado**. A Nova confere a assinatura e recusa qualquer arquivo alterado.
- Se um patch deixar a Nova sem abrir, a versão anterior volta sozinha.
- Para procurar, a Nova só baixa arquivos deste repositório. Ela não envia nome, e-mail, chaves nem dados do PC. A procura automática pode ser desligada em **Configurações > Atualizações**.

## Privacidade

Para ativar e conferir o acesso, a Nova envia ao servidor de acesso o seu e-mail, o código e um identificador do PC. Conversas e chaves das APIs não vão para ele.

As conversas, as preferências e as chaves das APIs ficam no seu PC. O que sai depende do que você liga: o cérebro na nuvem (OpenAI ou Gemini, com a sua chave), a pesquisa na internet, o clima e as integrações. Com o cérebro local (Ollama), a conversa não sai do PC.

Com uma chave **grátis** do Gemini, o Google pode usar as suas conversas para melhorar os produtos dele. Com a chave paga, não. Evite dados sigilosos na chave grátis.

**Relatar problema:** nada é enviado sozinho. Você vê o que vai junto antes de clicar em Enviar. Saiba como usamos os dados no [aviso de privacidade](https://einova.com.br/privacidade).

## Licenças

A Nova usa componentes de terceiros, como Electron, Piper, eSpeak NG, Kokoro e whisper.cpp. Os avisos e licenças vão junto da instalação, na pasta `resources\licencas`.
