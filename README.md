# Nova

Assistente de desktop para Windows: uma barra no topo da tela, com conversa por texto e voz, controles do sistema e um rosto que reage ao que acontece.

> **Versão beta.** Este repositório guarda só as versões para baixar e as notas de cada uma. O código não fica aqui.

## Baixar

Abra a **[última versão](../../releases/latest)** e baixe o `Nova-Setup-<versão>.exe`.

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
