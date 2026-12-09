# Relic Paste

Painel pro Premiere Pro e pro After Effects que cola o que você copiou: imagem, print, GIF animado e WebP. Também cola vídeo a partir de um link. Vem junto uma extensão do Chrome pra mandar imagem ou GIF pelo botão direito ("Jogar no Premiere/After").

- **No Premiere:** entra na timeline, na agulha.
- **No After Effects:** entra como camada nova no tempo atual, no tamanho original. Um Ctrl+Z desfaz tudo.

Antes se chamava Rogério Paste. Ainda tá em fase de teste.

## Precisa ter

- Windows 10 ou 11, 64 bits
- Premiere Pro 2025 ou 2026, e/ou After Effects 2025 ou 2026
- Google Chrome, só pro "Jogar no Premiere/After"

## Instalar

1. Baixa o `RelicPaste-Setup-0.8.0.exe` em [Releases](https://github.com/seenderxd-dev/rogerio-paste/releases).
2. Fecha o Premiere e o After, abre o instalador e escolhe o idioma.
3. Marca pra onde quer o painel: **Premiere Pro**, **After Effects** ou os dois. Clica em **Instalar**. Instala só na sua conta do Windows, sem pedir administrador.
4. No fim ele abre o passo a passo da extensão do Chrome.
5. No programa: Janela > Extensões > Relic Paste.

O Windows pode mostrar a tela azul "O Windows protegeu o computador" porque é uma versão de teste ainda sem assinatura digital. Pra continuar: **Mais informações** > **Executar assim mesmo**.

Pra conferir o download, compara o SHA-256 do arquivo com o que aparece na página da versão em Releases.

## Atualizações

O próprio painel avisa quando sai versão nova e pergunta antes de atualizar. As versões são assinadas e o painel confere antes de trocar qualquer arquivo. A pasta `atualizacao` daqui é de onde ele confere.

## Desinstalar

Configurações do Windows > Aplicativos > Relic Paste > Desinstalar. Depois, no Chrome, remove a extensão em `chrome://extensions`.

## Privacidade

Funciona no seu computador. A única coisa que vai pro autor é um relatório de problemas (códigos de erro, versões e tempos; nada do que você copiou, nem nome de projeto, nem caminho de pasta), e dá pra desligar no próprio painel, em "problemas". Detalhes em [PRIVACIDADE.md](PRIVACIDADE.md).

## Deu problema?

No painel, clica em "problemas" e depois em "Mandar agora" (ou "Copiar relatório" pra mandar o texto).

## Licença

Uso gratuito, todos os direitos reservados. O instalador inclui o FFmpeg (LGPL); as licenças e a origem dele vão na pasta `docs` instalada junto (THIRD_PARTY.txt).
