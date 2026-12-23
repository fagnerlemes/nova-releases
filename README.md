# Nova

![Oi. Eu sou a NOVA. Sua assistente no Windows](imagens/01-capa.jpg)

Assistente de desktop para Windows: uma barra no topo da tela, com conversa por texto e voz, controles do sistema e um rosto que reage ao que acontece.

> **Versão beta.** Este repositório guarda só as versões para baixar e as notas de cada uma. O código não fica aqui.

## Conheça

### NOVA Dock

Um Dock no lugar da barra do Windows.

![Monitor com o NOVA Dock no pé da tela](imagens/02-dock.jpg)

### Arquivos, com conferência antes

Você pede, ela mostra o que vai mudar e só faz depois do seu aceite. Precisa de uma chave do Gemini ou da OpenAI.

![Pedido para organizar uma pasta, com os botões Cancelar e Autorizar](imagens/03-organizacao.jpg)

### Seu dia

![Cartão de bom dia com hora, lembrete e clima](imagens/04-bom-dia.jpg)

### Música na barra

![Player de música aberto abaixo da barra](imagens/05-musica.jpg)

### Busca, arquivos, luzes e PC

![Quatro painéis: busca, envio de arquivos, iluminação e estado do computador](imagens/06-comandos.jpg)

*Imagens de demonstração, com dados fictícios.*

## Baixar

Baixe o **[instalador mais recente](https://github.com/fagnerlemes/nova-releases/releases/tag/v1.35.0)** (`Nova-Setup-1.35.0.exe`). Depois de instalada, a própria Nova avisa das versões novas.

- Windows 11, 64 bits. No Windows 10 ela ainda não foi testada.
- O instalador tem cerca de 370 MB, porque traz a voz e o reconhecimento de fala que funcionam sem internet.
- Na primeira vez, o Windows pode mostrar "O Windows protegeu o computador". Clique em **Mais informações** e depois em **Executar assim mesmo**. O aviso aparece porque o instalador ainda não tem certificado de editor.

## Atualizações

Depois de instalada, a Nova procura versões novas aqui e avisa quando houver uma. Nada é baixado sem o seu aceite.

- Correções pequenas chegam como **patch**, de poucos MB. De tempos em tempos sai um instalador completo.
- Todo arquivo é **assinado**. A Nova confere a assinatura e recusa qualquer arquivo alterado.
- Se um patch deixar a Nova sem abrir, a versão anterior volta sozinha.
- Para procurar, a Nova só baixa arquivos deste repositório. Ela não envia nome, e-mail, chaves nem dados do PC. A procura automática pode ser desligada em **Configurações > Atualizações**.

## Privacidade

As conversas, as preferências e as chaves das APIs ficam no seu PC. O que sai depende do que você liga: o cérebro na nuvem (OpenAI ou Gemini, com a sua chave), a pesquisa na internet, o clima e as integrações. Com o cérebro local (Ollama), a conversa não sai do PC.

## Licenças

A Nova usa componentes de terceiros, como Electron, Piper, eSpeak NG e whisper.cpp. Os avisos e licenças vão junto da instalação, na pasta `resources\licencas`.
