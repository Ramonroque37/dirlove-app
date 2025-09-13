# Como gerar APK (Android) – Capacitor

## Pré-requisitos
- Node.js 18+
- Java JDK 17
- Android Studio com SDK/Plataforms e Build-Tools instalados

## Passos (local)
```bash
npm install
npm run build:web
npm run cap:add:android   # apenas na primeira vez
npm run cap:sync
npm run android:debug     # gera APK debug em android/app/build/outputs/apk/debug/
```

Para abrir no Android Studio:
```bash
npm run cap:open:android
```
Depois, em **Build > Build Bundle(s)/APK(s) > Build APK(s)**.

## Assinatura (release)
- Crie um keystore e configure `android/app/build.gradle` para assinatura release, ou use o assistente do Android Studio.
- Para gerar App Bundle (AAB): `npm run android:bundle`

## Onde encontro o APK?
- **Debug**: `android/app/build/outputs/apk/debug/app-debug.apk`
- **Release** (após configurar assinatura): `android/app/build/outputs/apk/release/app-release.apk`
