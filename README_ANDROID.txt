Persone Bot — preparação Android com Capacitor

Este pacote é o código-fonte preparado para gerar um projeto Android/APK. Não é APK compilado. É necessário computador com Node.js, Android Studio e Android SDK.

Passos:
1. Instale Node.js 18+ e Android Studio/SDK.
2. Extraia o ZIP e abra terminal nesta pasta.
3. Execute: npm install
4. Execute: npx cap add android
5. Execute: npx cap sync android
6. Execute: npx cap open android
7. No Android Studio, espere o Gradle sincronizar. Rode em emulador/celular ou use Build > Build Bundle(s) / APK(s) > Build APK(s).
8. Para IA real, hospede o backend Node do pacote Persone_Bot_IA.zip com HTTPS e variável OPENAI_API_KEY. Depois configure a URL do backend no app, em ⚙️ Conexão.

O app inclui interface, lista/criação de bots, chat, histórico e memória editável. O servidor precisa estar online para IA/histórico. A chave fica somente no backend.

Antes de publicar, implemente autenticação, limites de uso, segurança de dados, moderação e política de privacidade.
