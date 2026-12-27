<p align="center">
  <img src="icone.png" alt="Clareira" width="180">
</p>

<h1 align="center">Clareira</h1>

<p align="center">
  App para Android para assistir vídeos sem anúncios, com miniplayer, tela cheia e telinha.<br>
  <a href="https://github.com/AntonioHKZ/clareira-releases/releases/latest"><b>Baixar a última versão</b></a>
</p>

Ele abre como um app comum, em tela cheia, e mantém sua conta conectada. Aqui ficam as versões para baixar.

**Baixe o `Clareira-<versão>.apk` da [última versão](https://github.com/AntonioHKZ/clareira-releases/releases/latest)** (parte Assets da página), direto pelo celular.

## O que ele faz

- **Sem anúncios** nos vídeos.
- **Quadrinho (miniplayer):** continue navegando enquanto o vídeo toca.
- **Telinha fora do app**, com tocar, pausar, voltar e avançar 10 segundos.
- **Tela cheia ao girar o celular**, com a lista de mais vídeos ao arrastar para cima.
- **Som com a tela apagada**, se você ligar a opção na engrenagem do vídeo.
- **Controles no fone, na tela de bloqueio e na notificação.**
- **Aviso de versão nova**, com a instalação pelo próprio app.

## Como instalar

1. Baixe o `Clareira-<versão>.apk` pelo link acima e toque no arquivo (ele fica em **Downloads** ou no app **Meus Arquivos**).
2. **Apareceu "Por segurança, seu telefone não pode instalar apps desconhecidos"?** Toque em **Configurações**, ative **Permitir desta fonte**, volte e toque em **Instalar**.
3. **O Play Protect avisou que o app é desconhecido?** Toque em **Mais detalhes** e depois em **Instalar mesmo assim**. Isso acontece com qualquer app que não vem da Play Store.
4. Na primeira abertura o celular precisa de internet. O app termina de se configurar sozinho e recarrega a página em alguns segundos.
5. **Para atualizar:** a partir da versão 1.4, o app avisa quando sai uma versão nova. Toque em **Baixar e instalar** e sua conta continua conectada. Na primeira vez, o Android pede para ativar **Permitir desta fonte**, e o Play Protect pode pedir para analisar o app. Para procurar na hora, segure o ícone e toque em **Procurar versão nova**. Se você tem a 1.3 ou anterior, baixe o APK por aqui e instale por cima.
6. **Para desinstalar:** segure o ícone do Clareira e toque em **Desinstalar**.

## Encontrou um erro?

Segure o ícone do Clareira e toque em **Relatar erro**. O seu app de e-mail abre com tudo preenchido: é só tocar em **Enviar**. O relatório vai para **clareira.appvid@gmail.com** e traz só informações técnicas do app e do celular, nunca o que você assistiu.

## Sua conta está segura?

Sim. O login é feito **direto na página oficial do Google**, como em qualquer navegador:

- Sua senha vai **direto para o Google**. O Clareira nunca vê nem guarda sua senha.
- **Não temos acesso a nenhum dado da sua conta**: nem e-mail, nem histórico, nem o que você assiste.
- O app **não envia nada para nós**. A única exceção é o **Relatar erro**, que só sai do seu celular se você mesmo tocar em Enviar, e traz apenas informações técnicas do app e do celular.
- **Aviso de versão nova:** no máximo uma vez por dia, o app pergunta ao GitHub (este site) se saiu uma versão nova. O GitHub vê o seu endereço de internet, como qualquer site que você abre. Nada da sua conta nem do que você assiste vai junto.
- Seu login fica salvo só no seu celular, como no navegador.

## Como foi feito

O código do Clareira é privado, mas aqui vai um resumo de como ele funciona por dentro:

- **Kotlin, para Android.** O app é nativo, com a interface própria do player: quadrinho que dá para arrastar, tela cheia ao girar o celular, telinha (Picture-in-Picture) e gestos de arrastar para minimizar e para ver mais vídeos.
- **Motor do Firefox (GeckoView), em vez do WebView do Android.** É o mesmo motor do Firefox para celular, e é ele que permite usar extensões dentro do app.
- **uBlock Origin** para bloquear os anúncios. Ele é instalado e atualizado sozinho, e o app só abre a primeira página depois que o bloqueador está pronto.
- **Uma extensão própria** para os detalhes da interface: conversa entre o app e a página, gestos e esconder ofertas pagas.

Alguns desafios do caminho:

- **Fazer o vídeo começar sozinho**, sem anúncio e rápido, ao tocar num vídeo.
- **Gastar menos bateria e esquentar menos:** o app pede vídeos num formato que o chip do celular decodifica com economia e limita a qualidade ao tamanho da tela.
- **Quando o Android fecha partes do app para liberar memória**, o vídeo volta sozinho do ponto em que estava.
- **Privacidade desde o começo:** o app não tem servidor, não coleta nada, e o relatório de erro nunca registra endereços, buscas ou títulos de vídeos.

Funciona no Android 8 ou mais novo, em celulares de 64 bits (praticamente todos dos últimos anos).

> Projeto pessoal e independente, sem relação com o YouTube, o Google ou a Mozilla.
