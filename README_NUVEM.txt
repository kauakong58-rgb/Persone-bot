PERS0NE BOT - COMPILAÇÃO DO APK PELA NUVEM (GITHUB ACTIONS)

1. Baixe e extraia o ZIP do projeto.
2. Crie uma conta no GitHub, se ainda não tiver.
3. No GitHub, crie um repositório novo chamado persone-bot. Para este primeiro teste, pode deixar privado.
4. Envie TODOS os arquivos e pastas do projeto extraído para o repositório. Confira que package.json e www/index.html estejam na raiz e que a pasta .github/workflows/build-apk.yml também tenha sido enviada.
5. Abra a aba Actions do repositório.
6. Se aparecer uma confirmação para habilitar workflows, confirme.
7. Selecione “Build Persone Bot APK” e depois “Run workflow”. Se a opção não aparecer, faça um commit/enviar arquivo para a branch main e abra Actions novamente.
8. Espere o processo terminar com marca verde. Abra a execução concluída e procure “Artifacts”.
9. Baixe “Persone-Bot-APK.zip”, extraia e encontre app-debug.apk.
10. Transfira o APK para o Android e instale. O Android pode pedir autorização para instalar apps dessa origem; só habilite para o arquivo que você mesmo gerou e confia.

IMPORTANTE:
- Este é um APK de teste (debug), não uma versão pronta para publicar na Play Store.
- O chat com IA precisa que o backend esteja hospedado e que o app tenha o endereço HTTPS correto do servidor.
- Nunca publique nem envie sua chave de API da IA no código do app, no repositório ou em conversas. A chave deve ficar protegida no servidor.
- O GitHub Actions compila o projeto; não hospeda automaticamente o backend de IA.
