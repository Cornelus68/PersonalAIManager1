# PERSONAL AI MANAGER – Android starter 0.1.0

Proiect inițial Android pentru Xiaomi 17T. Include:
- interfață Compose în limba română;
- dictare vocală prin serviciul de recunoaștere instalat pe Android;
- răspuns vocal TTS în română (dacă vocea română este instalată);
- istoric conversațional păstrat local.

## Limitări importante ale acestei versiuni
Aceasta este o fundație UI, NU un agent AI complet și NU conține încă modelul Gemma.
Răspunsul din chat este momentan un mesaj demonstrativ. Modelul local trebuie integrat și testat separat.
Dictarea poate folosi serviciul de recunoaștere al telefonului și poate necesita internet, în funcție de motorul vocal instalat.
Nu există încă execuție autonomă în fundal, căutare web sau APK compilat.

## Deschidere și compilare
1. Instalează Android Studio pe un calculator.
2. Deschide folderul proiectului `PersonalAIManager-Android`.
3. Lasă Gradle să sincronizeze proiectul.
4. Folosește JDK 17 și Android SDK 35.
5. Conectează telefonul cu USB debugging activat sau folosește un emulator.
6. Apasă Run pentru instalare sau Build > Build APK(s).

## Următoarea etapă tehnică
Integrarea Gemma 3n E2B Instruct prin LiteRT-LM pentru Android. Compatibilitatea și viteza trebuie măsurate pe Dimensity 8500-Ultra; se va folosi backend-ul CPU/GPU disponibil dacă accelerarea NPU nu este suportată.

## Compilare fără calculator (opțional, prin GitHub Actions)
Proiectul include `.github/workflows/build-apk.yml`.
Poți încărca proiectul într-un repository GitHub de pe telefon, apoi:
1. Deschide repository-ul în GitHub.
2. Intră la Actions și activează workflows dacă ți se cere.
3. Alege `Build Android APK` > `Run workflow`.
4. După terminare, descarcă artefactul `PersonalAIManager-debug`.
5. Extrage APK-ul și instalează-l pe Xiaomi. Android poate cere permisiunea de instalare din sursa folosită.

Acest flux de compilare nu percepe taxă pentru utilizarea obișnuită în limitele gratuite GitHub Actions; limitele contului GitHub se pot schimba.
