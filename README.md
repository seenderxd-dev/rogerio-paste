# Relic Paste

Painel pro Premiere Pro e pro After Effects que cola o que você copiou: imagem, print, GIF animado, WebP, vídeo (com o som) e efeito sonoro (MP3, WAV). Também cola a partir de um link e de um arquivo copiado no Explorer. Vem junto uma extensão do Chrome pra mandar imagem ou GIF pelo botão direito ("Jogar no Premiere/After").

- **No Premiere:** imagem e vídeo entram na timeline, na agulha; o som vai numa faixa de áudio livre.
- **No After Effects:** entra como camada nova no tempo atual, no tamanho original. Um Ctrl+Z desfaz tudo.
- **Com o Claude (IA):** o Claude acha memes, imagens e sons e cola pra você, até nos marcadores da timeline. Engrenagem do painel > Claude. Ele só cola de sites de mídia confiáveis (Tenor, Giphy, Pinterest, Google Imagens e outros), a não ser que você desmarque a caixinha.

Gratuito, da Cult Production. Antes se chamava Rogério Paste.

## Precisa ter

- Windows 10 ou 11, 64 bits
- Premiere Pro 2025 ou mais novo, e/ou After Effects 2025 ou mais novo (testado no 2025 e no 2026)
- Google Chrome, só pro "Jogar no Premiere/After"

## Instalar

1. Baixa o `RelicPaste-Setup-1.0.0.exe` em [Releases](https://github.com/seenderxd-dev/rogerio-paste/releases/latest).
2. Fecha o Premiere e o After, abre o instalador e escolhe o idioma.
3. Na tela "Onde usar o Relic Paste", as caixinhas **Premiere Pro** e **After Effects** já vêm marcadas. Desmarca a que você não quiser e clica em **Instalar**. Instala só na sua conta do Windows, sem pedir administrador.
4. No fim ele abre o passo a passo da extensão do Chrome. Se preferir, instala a extensão pela Chrome Web Store.
5. No programa: Janela > Extensões > Relic Paste.

O Windows pode mostrar a tela azul "O Windows protegeu o computador" porque o instalador não tem assinatura digital paga. Pra continuar: **Mais informações** > **Executar assim mesmo**.

Pra conferir o download, compara o SHA-256 do arquivo com o que aparece na página da versão em Releases.

Se o painel sumir depois de uma versão nova do Premiere/After, baixe o instalador de novo aqui.

## Relatórios de problema

Na primeira vez que o painel abre, ele pergunta: **"Mandar relatórios de problema para o autor?"** (**Sim, mandar** / **Não, obrigado**).

- Sem resposta ou com "Não", nada é enviado sozinho.
- Dá pra mudar depois na tela "problemas", na caixinha "Mandar os problemas automaticamente para o autor".
- O botão "Mandar agora", na mesma tela, manda na hora quando você clica (menos se você escolheu "Não"). "Copiar relatório" copia o texto pra você mandar à mão.

O relatório leva só códigos de erro, versões, tempos e um número sorteado da instalação. Nunca o que você copiou, nem nome de projeto, nem caminho de pasta.

## Atualizações

O próprio painel avisa quando sai versão nova e pergunta antes de atualizar. As versões são assinadas e o painel confere antes de trocar qualquer arquivo. A pasta `atualizacao` daqui é de onde ele confere.

## Desinstalar

Configurações do Windows > Aplicativos > Relic Paste > Desinstalar. O desinstalador pergunta se apaga também os registros locais. Depois, no Chrome, remove a extensão em `chrome://extensions`.

## Privacidade

Funciona no seu computador. A única coisa que pode ir pro autor é o relatório de problemas, e só se você aceitar. Detalhes em [PRIVACIDADE.md](PRIVACIDADE.md) (português) e [PRIVACY.md](PRIVACY.md) (English).

## Contato

contato@cultproduction.com.br

## Licença

Uso gratuito, inclusive comercial; todos os direitos reservados, sem garantia. Ver [LICENSE](LICENSE). O instalador inclui o FFmpeg, com a licença dele (LGPL); as licenças e a origem dele vão na pasta `docs` instalada junto (THIRD_PARTY.txt).
