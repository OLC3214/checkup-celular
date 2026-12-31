# 📱 Check-up Celular — app Android de segurança e limpeza

App Android que faz um **check-up completo do celular**: encontra apps espiões e suspeitos, confere a segurança do aparelho, limpa lixo e libera memória — tudo em português e com explicações simples para quem não é técnico.

**Tecnologias:** Kotlin · GitHub Actions (gera e assina o APK sozinho) · GitHub Releases (o app se atualiza sozinho) · API do VirusTotal · base pública de stalkerware ([AssoEchap](https://github.com/AssoEchap/stalkerware-indicators)) · teste automático no emulador Android

**O que eu fiz:** tive a ideia para atender clientes pelo WhatsApp, defini as funções e as regras de "vírus confirmado x suspeito", testei no emulador e montei o build e a atualização automáticos. Programei com a ajuda do **Claude Code**.

---

## Duas varreduras
- **Rápida (~15 s):** apps instalados, banco de apps espiões conhecidos, segurança básica e pasta Download.
- **Completa (1–5 min):** tudo da rápida + VirusTotal (~70 antivírus, chave grátis), assinatura dos apps,
  imitação de apps famosos, memória inteira (abre cada APK por dentro), root, VPN e certificados.

## Otimizar
Fecha apps em segundo plano (libera RAM), mostra espaço livre, limpa lixo, lista apps parados há 30+ dias,
apps com mais cache e apps fora da economia de bateria.

## Vírus confirmados x suspeitos
- **Confirmado:** o app está no banco de apps espiões da Echap ou 3+ antivírus do VirusTotal acusam.
- **Suspeito:** sinais de risco (fora da loja, escondido, acessibilidade...), mas sem prova.

Banco de apps espiões: [AssoEchap/stalkerware-indicators](https://github.com/AssoEchap/stalkerware-indicators), licença CC-BY 4.0.

## Detalhes
1. **Apps suspeitos** – lista apps instalados fora da loja, escondidos (sem ícone), com Acessibilidade ligada,
   administradores do aparelho, leitores de SMS/notificações. Botão para desinstalar direto.
2. **Segurança** – senha de tela, depuração USB, opções do desenvolvedor, idade da atualização de segurança.
3. **Limpeza** – acha APKs esquecidos, miniaturas e temporários e apaga com confirmação. Atalho para limpar cache dos apps.

## Como gerar o APK (sem instalar nada no PC)
1. Crie uma conta no github.com e um repositório novo (pode ser privado).
2. Envie esta pasta inteira para o repositório (botão "Add file > Upload files").
3. Vá na aba **Actions** > "Gerar APK" > espere ficar verde (uns 4 minutos).
4. Clique na execução e baixe **CheckupCelular-apk** em "Artifacts". Dentro tem o `app-debug.apk`.

Ou, no Android Studio: File > Open nesta pasta > Build > Build APK.

## Instalar no celular da pessoa
Mande o APK (WhatsApp manda como documento), toque nele e autorize "instalar apps desconhecidos".
Depois de usar, dá pra desinstalar o Check-up e desligar de novo essa permissão.
