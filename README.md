# FlipperDroid

**FlipperDroid** es una aplicación Android desarrollada en Kotlin (Jetpack Compose), inspirada en el conocido dispositivo **Flipper Zero**. Aporta un amplio conjunto de herramientas de pruebas de seguridad inalámbrica y de hardware a los smartphones Android, aprovechando sus radios nativas (NFC, BLE, Wi-Fi, IR) y, cuando está disponible, root.

<p align="center">
  <img src="https://github.com/Jeremiznoo/FlipperDroid/blob/main/src/main/ic_launcher-playstore.png">
</p>

---

## Descargar

- **[Descargar última versión (APK)](https://github.com/miguelavn/FlipperDroid-2.0/releases/latest)**
- **[Ver todas las versiones](https://github.com/miguelavn/FlipperDroid-2.0/releases)**

| Versión | APK | Cambios |
|---------|-----|---------|
| 2.2.0 | [Descargar APK](https://github.com/miguelavn/FlipperDroid-2.0/releases/download/v2.2.0/FlipperDroid-2.0-unlock.apk) | Lector EMV con PAN completo; README en español |

---

## Descripción general

FlipperDroid convierte un teléfono Android moderno en una alternativa flexible y portátil al Flipper Zero para los protocolos que un teléfono *sí* puede hablar. Sigue un principio rector: **ser honesto sobre las capacidades** — las funciones que necesitan root, un emisor IR, modo monitor o hardware externo lo comprueban y lo indican, en lugar de no hacer nada en silencio.

---

## Funciones

### NFC / RFID (13.56 MHz)
- **Mifare Classic**: lectura con UID + volcado completo, y **ataque de diccionario de claves** (claves comunes).
- **NDEF**: lectura y **escritura** (texto / URL), formateo de etiquetas.
- **Clonado de UID** a tarjetas "magic".
- Exportación de volcados como texto plano o como archivo **`.nfc`** compatible con Flipper.
- Lectura de tarjetas bancarias contactless **EMV** (PAN completo) y **emulación de tarjeta host (HCE)**.

### Bluetooth LE
- **BLE Spam** — Apple Continuity, Samsung EasySetup, **Microsoft SwiftPair**, **Google Fast Pair**.
- **Escáner BLE + Explorador GATT** — descubre servicios/características, lee / escribe / se suscribe.
- Emisor **BLE Beacon** — iBeacon, Eddystone-URL, datos de fabricante personalizados.
- **Teclado BLE (HID)** — el teléfono actúa como teclado inalámbrico Bluetooth para un PC/tablet emparejado.

### Wi-Fi
- Escaneo de redes con señal / canal / seguridad.
- **Analizador WiFi** — gráfico de ocupación de canales 2.4/5 GHz, más **spoofing de MAC** (root).
- **Wardriving** — combina escaneo Wi-Fi + GPS y exporta un **CSV de Wigle/WiGLE**.
- **WiFi Deauther** — el deauth real necesita root + un chipset con capacidad de modo monitor/injection (raro en teléfonos); la app informa honestamente del requisito que falta.
- **Evil Portal** — un hotspot local + servidor HTTP integrado que sirve una página de inicio de sesión cautiva y captura las credenciales enviadas (solo pruebas autorizadas).

### Herramientas de red
- **`nmap`** incluido (root), más **ping / escaneo de puertos / DNS / traceroute** mediante sockets puros, **Wake-on-LAN**, **tabla ARP** y **barrido de ping de subred**.

### Infrarrojos
- Un mando universal simple de TV (NEC) con teclado numérico.
- Un mando con **base de códigos `.ir`**: 13 mandos incluidos (LG, Samsung, Sony, TCL, Toshiba, Vizio, Philips, JVC, Panasonic, Roku, Apple TV, proyector Epson, A/C Coolix genérico), soporte para **importar archivos `.ir` de Flipper-IRDB** y un "barrido de encendido". Codificadores: NEC, NECext, Samsung32, Sony SIRC, RC5, JVC, Kaseikyo (Panasonic), Apple, Coolix. *(Requiere un dispositivo con emisor IR.)*

### BadUSB
- Un intento legacy de USB-Host, y una implementación real de **USB Gadget** (**root** + gadget HID del kernel en `/dev/hidgX`) controlada por un **parser de DuckyScript**.

### Utilidades
- **Detector de skimmers** — detecta módulos Bluetooth serie baratos (HC-05/HC-06, etc.) usados en skimmers de tarjetas.
- **Escáner de QR / código de barras** (cámara).
- **Generador de contraseñas** (criptográficamente seguro) con salida en QR.
- **Bóveda 2FA / TOTP** — códigos RFC 6238, importación `otpauth://`, los secretos se quedan en el dispositivo.
- **Visor de archivos Flipper** — analiza e inspecciona archivos `.nfc`, `.sub`, `.ir`.
- **Registros** — registro de actividad central y exportable.
- Configuración personalizable (tema, mantener pantalla encendida, …).

> Sub-GHz (300–900 MHz), RFID LF de 125 kHz, iButton/1-Wire y GPIO **no** son posibles con las radios internas de un teléfono — necesitan hardware externo. Ver [`ANDROID_CAPABILITIES.md`](ANDROID_CAPABILITIES.md).

---

## Requisitos

- Android 10 o superior recomendado (`minSdk` 24; algunos módulos se restringen a una API superior).
- **Root** para: `nmap`, Wi-Fi deauth, spoofing de MAC y BadUSB por USB-Gadget.
- Hardware específico para algunos módulos: un **emisor IR** (Infrarrojos), USB Host (BadUSB legacy), BLE, NFC.
- Probado con LineageOS en un Google Pixel 7 rooteado.

---

## Uso y descargo de responsabilidad legal

**Esta aplicación está destinada estrictamente a fines educativos, de investigación y de pruebas de penetración legales.**
El uso indebido de este software para acceso no autorizado, emulación o ataques a dispositivos o sistemas de terceros está estrictamente prohibido. El desarrollador no se hace responsable de las consecuencias derivadas de un uso ilegal. La app muestra una pantalla de aceptación legal en el primer inicio.

---

## Compilación

```bash
./gradlew assembleDebug          # compila el APK debug
./gradlew installDebug           # compila e instala en un dispositivo conectado
./gradlew testDebugUnitTest      # ejecuta los tests unitarios JVM (no necesita dispositivo)
```

`local.properties` debe apuntar al Android SDK local (`sdk.dir`). Ver [`CLAUDE.md`](CLAUDE.md) para notas de arquitectura y [`ROADMAP.md`](ROADMAP.md) para lo implementado y lo que viene.

---

## Estructura del proyecto

```
FlipperDroid/
├── src/main/
│   ├── java/com/example/flipperdroid/
│   │   ├── Main.kt          # MainActivity + Compose NavHost
│   │   ├── view/            # un *Screen.kt por funcionalidad
│   │   ├── viewmodel/       # un ViewModel por funcionalidad (StateFlow)
│   │   ├── nfc/             # lector EMV, utilidades Mifare, servicio HCE
│   │   ├── model/           # motor de anuncios BLE
│   │   ├── infrared/        # codificadores de protocolos IR + parser .ir
│   │   ├── flipper/         # lectores-escritores de archivos .nfc / .sub de Flipper
│   │   ├── security/        # generador TOTP
│   │   ├── util/            # AppLog
│   │   └── ui/theme/        # tema Compose
│   ├── assets/              # binarios de nmap, infrared/*.ir, textos legales
│   └── AndroidManifest.xml
├── src/test/                # tests unitarios JVM (LogicUnitTest)
├── build.gradle.kts         # configuración de compilación Kotlin DSL
└── gradlew / gradlew.bat    # Gradle wrapper
```

## Licencia

Este proyecto se publica bajo la **Licencia MIT**. Ver el archivo [`LICENSE`](LICENSE) para más detalles.

---

## Agradecimientos

- Al proyecto Flipper Zero por la inspiración funcional, y a la comunidad **Flipper-IRDB** por las referencias de códigos IR.
- A LineageOS y al ecosistema open source de Android.
- A F-Droid por apoyar la distribución de software libre.

---

## Capturas de pantalla
