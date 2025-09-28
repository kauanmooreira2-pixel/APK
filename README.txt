Motorista App — PWA (pré-empacotado)
Arquivos neste pacote:
- index.html
- manifest.json
- sw.js
- icons/icon-192.svg
- icons/icon-512.svg

Como usar:
1) Extraia este ZIP para uma pasta local.
2) Abra index.html no navegador do tablet (use um servidor local ou hospede em um serviço estático). 
   - Exemplo rápido: use o app 'Simple HTTP Server' no Android ou copie para um servidor web.
3) Para transformar em APK (opção 1 - recomendado):
   - Publique os arquivos em um host (GitHub Pages, Netlify, Vercel) para ter uma URL pública.
   - Vá em https://www.pwabuilder.com e insira a URL pública. Siga as instruções para gerar APK para Android.
4) Alternativa (sem publicar): usar um conversor local como "Web2Apk" ou empacotadores que aceitam arquivos locais - muitos exigem criar keystore.
5) Import/Export CSV: use botões no app para exportar seus dados e subir manualmente ao Google Sheets (ou importar do Sheets).

Observações:
- O app salva registros localmente (localStorage). Se quiser sincronização automática com Google Sheets, me avise que eu preparo um script que usa Google Apps Script para receber registros via POST.
- Se quiser, eu posso hospedar esses arquivos e gerar a URL pública pra você (preciso que autorize).