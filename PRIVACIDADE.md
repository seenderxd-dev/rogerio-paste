# Privacidade do Relic Paste (versão provisória do teste fechado)

Versão de 9 de dezembro de 2026, para a versão 0.8.0. O programa antes se chamava Rogério Paste.

**Esta é uma política provisória.** Hoje o Relic Paste é usado só pelo autor (Matheus) e por um grupo pequeno de amigos, num teste fechado. Ainda há pontos de privacidade, conformidade e documentação a revisar antes de qualquer distribuição pública. Antes disso, o programa vai passar por uma nova auditoria e este texto vai ser reescrito. Este documento não afirma que o Relic Paste cumpre a LGPD nem qualquer outra lei. Ele descreve o que o programa faz hoje.

## O que é o Relic Paste

Um painel para o Adobe Premiere Pro e o After Effects que cola o que você copiou (na timeline do Premiere, ou como camada nova no After). Ele tem três partes, todas no seu computador:
- o painel, dentro do Premiere ou do After;
- um programa auxiliar (o "ajudante");
- uma extensão do Google Chrome, opcional.

## O que ele usa só no seu computador (não vai para o autor)

- **A área de transferência**, quando você clica em PASTE: a imagem, o arquivo ou o endereço que você copiou. A imagem é gravada numa pasta ao lado do seu projeto e colocada na timeline ou na composição. Os arquivos provisórios são apagados depois de usar, ou em até 1 dia.
- **O nome do programa de onde a imagem foi copiada** (por exemplo, "chrome" ou "discord"). Serve só para decidir se o painel pergunta antes de buscar o original na internet. Não é guardado nem enviado.
- **Extensão do Chrome:** quando você clica com o botão direito numa imagem ou vídeo e escolhe "Jogar no Premiere/After", ela recebe **só o endereço (URL) dessa imagem ou vídeo**. Ela entrega esse endereço ao ajudante no seu próprio computador, e o ajudante passa para o painel. A extensão não lê as páginas que você visita e não manda nada para a internet.

## Conexões que ele faz com a internet

- **Com o site da imagem:** quando é preciso, o ajudante baixa a imagem, GIF ou vídeo original direto do site de onde ela veio. O site recebe o pedido como em qualquer visita: o seu endereço IP e o nome "RogerioPaste/<versão>". Não usa cookies, login nem sessão do navegador. Para imagens copiadas fora do navegador (Discord, e-mail), o painel pergunta antes.
- **Com o GitHub, para procurar versão nova:** ao abrir o painel, no máximo a cada 3 horas, ou quando você clica em "procurar versão nova". O GitHub recebe o seu IP e o nome do programa. Nada sobre você ou seus projetos vai junto. A versão nova só é instalada se você clicar em "Atualizar".
- **Com o Google, para o relatório de problemas:** veja abaixo.

## Relatório de problemas

### O que é guardado no seu computador
Quando alguma operação dá errado, o painel grava em `%LOCALAPPDATA%\ClipboardPaste`:
- o código do problema (por exemplo, `conversao_falhou`) e a operação (colar, Chrome, atualizar);
- a data e a hora, e quanto tempo a operação levou;
- as versões do Relic Paste, do Premiere ou do After e do Windows;
- um detalhe técnico do erro: o tipo do erro e onde ele aconteceu no programa. Antes de gravar, o painel troca por marcadores (`<caminho>`, `<arquivo>`, `<endereço>`, `<email>`, `<usuário>`) os caminhos de pasta, os nomes de arquivo de mídia e de projeto, os endereços de site, os e-mails e o seu nome de usuário do Windows. **Limitação:** essa troca procura padrões conhecidos e pode deixar passar parte de algum texto. Por exemplo, num nome de arquivo com espaços, as primeiras palavras podem ficar;
- **um número desta instalação**: 8 letras e números, sorteado na primeira vez. Ele não contém o seu nome nem dados do computador. Mas **é sempre o mesmo** enquanto o painel estiver instalado, então junta os relatórios do mesmo computador ao longo do tempo. Por isso os relatórios **não são anônimos**: são identificados por esse número. Ele aparece na tela "problemas".

O painel também conta quantas operações deram certo e quantas deram errado desde o último envio.

### Quando é enviado
- **Automático:** vem **ligado** nesta versão de teste. No máximo a cada 6 horas, os problemas guardados (até 100 por vez) e a contagem de operações são enviados. Não há aviso na primeira vez que o painel abre.
- **Manual:** na tela "problemas", o botão "Mandar agora" envia na hora o mesmo conteúdo.
- **Desligar:** na tela "problemas", desmarque "Mandar os problemas automaticamente para o autor". Desligado, nada é enviado, nem a contagem. Os problemas continuam guardados no seu computador.
- **Copiar relatório:** copia o texto para você mandar à mão, se quiser. Nada sai sozinho por esse botão.
- **Se o envio falhar** (sem internet, ou a planilha recusou), os relatórios continuam guardados e o painel tenta de novo depois.

### Para que serve
Para o autor descobrir o que mais dá errado nos computadores do teste e corrigir. Não é usado para propaganda, não é vendido e não é usado para outro fim.

### Para onde vai e quem tem acesso
- O envio vai, por HTTPS, para um script do Google Apps Script que grava numa planilha do Google na conta do autor.
- O Google recebe o pedido como em qualquer acesso, incluindo o seu endereço IP. A planilha não grava o IP.
- Quem pode ver os relatórios: o autor e o Google, como prestador do serviço.

### Por quanto tempo fica guardado
- **No seu computador:** os últimos 300 problemas e um registro de até cerca de 1 MB. O mais antigo sai sozinho. O número da instalação fica nas configurações do painel.
- **Na planilha do autor:** durante o teste fechado **não há exclusão automática**. Os relatórios ficam até o autor apagar.

## O que ele não faz

- Não tem conta, cadastro, anúncio nem análise de uso para propaganda.
- Não envia o que você copiou ou colou, nem nomes de projeto ou caminhos de pasta (com a limitação descrita acima).
- A extensão do Chrome não acessa o conteúdo das páginas.

## Como pedir informações ou exclusão

Fale com o Matheus, o autor, pelo mesmo canal em que você recebeu o Relic Paste. Informe o número da instalação, que aparece na tela "problemas". Ele pode dizer o que está guardado desse número e apagar.

Para apagar o que está no seu computador: desinstale pelo Windows (Configurações > Aplicativos > Relic Paste). O desinstalador pergunta se apaga também os registros locais.

## Limitações conhecidas desta fase

- Os relatórios são identificados pelo número da instalação: não são anônimos.
- A limpeza dos detalhes técnicos é por padrões e pode deixar passar parte de algum texto.
- O envio automático vem ligado sem pergunta na primeira abertura.
- Não há prazo de exclusão automática na planilha.
- O número da instalação fica nas configurações do painel e pode continuar lá depois de desinstalar (não conferido).
- O texto ainda não passou por revisão jurídica.
