# JogaJunto: do arquivo ao aplicativo

Esta pasta tem o JogaJunto offline pronto para virar aplicativo. Há dois caminhos.

## Caminho A: instalar pelo navegador (grátis, sem loja)

O app ganha ícone na tela inicial, abre em tela cheia e funciona sem internet.

1. Coloque a pasta `www` em qualquer hospedagem de site com https. Opções gratuitas: Netlify Drop (app.netlify.com/drop), GitHub Pages ou Cloudflare Pages. Você só precisa enviar o conteúdo da pasta `www`.
2. Abra o endereço que o serviço gerar no celular.
3. Android (Chrome): menu de três pontinhos, "Instalar app" ou "Adicionar à tela inicial".
4. iPhone (Safari): botão de compartilhar, "Adicionar à Tela de Início".
5. Abra uma vez com internet. Depois disso, funciona sem conexão.

## Caminho B: app de loja (Android e iPhone)

Precisa de um computador. Instale o Node.js e rode, dentro desta pasta:

    npm install
    npx cap add android
    npx cap add ios
    npx cap sync

**Android:** instale o Android Studio, rode `npm run android` e use Build > Generate Signed Bundle / APK. Para publicar na Google Play, a conta de desenvolvedor custa uma taxa única (cerca de US$ 25).

**iPhone:** precisa de um Mac com Xcode. Rode `npm run ios`. Para publicar na App Store, a conta Apple Developer custa cerca de US$ 99 por ano.

Dica: se preferir não fazer isso à mão, abra esta pasta no Claude Code e peça "gere o APK e o projeto iOS do JogaJunto".

## Importante

- Os dados ficam no aparelho. Use Sincronizar > Baixar arquivo como backup e para trocar jogos com o amigo.
- Ao publicar nova versão do app, mude `jogajunto-v1` para `jogajunto-v2` em `www/sw.js`, para o celular atualizar.
- `icon-1024.png` é o ícone em tamanho grande para as lojas.
