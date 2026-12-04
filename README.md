<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,20,24&height=190&section=header&text=V%C3%A9u&fontColor=ffffff&fontSize=78&desc=Per-app%20privacy%20for%20rooted%20Android%20%C2%B7%20LSPosed%20%2B%20Zygisk&descSize=18&descAlignY=70" alt="Véu" width="100%" />

<br/>

<a href="https://github.com/Xposed-Modules-Repo/io.github.bahlucas_devops.veu/releases/latest"><img src="https://img.shields.io/github/v/release/Xposed-Modules-Repo/io.github.bahlucas_devops.veu?style=for-the-badge&label=RELEASE&labelColor=16161d&color=6c5ce7" alt="Release" /></a>
<a href="#english"><img src="https://img.shields.io/badge/ANDROID-8.0%2B-16161d?style=for-the-badge&logo=android&logoColor=3ddc84" alt="Android 8+" /></a>
<a href="https://github.com/LSPosed/LSPosed"><img src="https://img.shields.io/badge/LSPOSED-API%20101%2B-16161d?style=for-the-badge&logo=magisk&logoColor=00b894" alt="LSPosed" /></a>
<a href="https://veuprivacidade.com.br"><img src="https://img.shields.io/badge/WEBSITE-veuprivacidade.com.br-16161d?style=for-the-badge&logo=firefoxbrowser&logoColor=0984e3" alt="Website" /></a>

<br/><br/>

<a href="https://veuprivacidade.com.br"><img src="https://img.shields.io/badge/%E2%96%B6%20TRY%20FREE%20FOR%201%20HOUR-no%20card%20needed-6c5ce7?style=for-the-badge&labelColor=6c5ce7&color=00b894" alt="Try free for 1 hour" /></a>

<br/><br/>

<a href="#english"><img src="https://flagcdn.com/w40/us.png" width="34" alt="English" /></a>&nbsp;&nbsp;
<a href="#portugu%C3%AAs"><img src="https://flagcdn.com/w40/br.png" width="34" alt="Português" /></a>&nbsp;&nbsp;
<a href="#espa%C3%B1ol"><img src="https://flagcdn.com/w40/es.png" width="34" alt="Español" /></a>

</div>

<img src="https://capsule-render.vercel.app/api?type=rect&color=6c5ce7&height=2&width=100%25" width="100%" />

## English

> **Véu** gives every app you choose its own stable device identity, so apps can't link you across installs or with each other. What an app sees stays the same whether it asks from Java, native code or a shell command.

### What it does

| | Feature | Description |
|:--:|---|---|
| <img src="https://img.shields.io/badge/-ID-6c5ce7?style=flat-square" height="18"/> | **Per-app identifiers** | Android ID, Advertising ID, App Set ID, IMEI/MEID, serial, Bluetooth & Wi-Fi, baseband — own values per app, kept until you reset |
| <img src="https://img.shields.io/badge/-HW-0984e3?style=flat-square" height="18"/> | **Device profile** | Pick a real model; brand, model, build and fingerprint follow (Android version stays real so apps keep working) |
| <img src="https://img.shields.io/badge/-GEO-00b894?style=flat-square" height="18"/> | **Per-app region** | Time zone and language per app |
| <img src="https://img.shields.io/badge/-1.0.10-e17055?style=flat-square" height="18"/> | **Photos without location** | Strips embedded location from photos the app receives |
| <img src="https://img.shields.io/badge/-1.0.10-e17055?style=flat-square" height="18"/> | **Hide your network** | Option so the app can't see your router or local network |
| <img src="https://img.shields.io/badge/-DBG-636e72?style=flat-square" height="18"/> | **Hide debugging** | USB debugging, developer options and debug flags look off |
| <img src="https://img.shields.io/badge/-ZYG-00b894?style=flat-square" height="18"/> | **Full consistency (Zygisk)** | Same values in native code, `getprop`, `settings` and file reads — not just Java |
| <img src="https://img.shields.io/badge/-TEST-6c5ce7?style=flat-square" height="18"/> | **Self-test** | See exactly what each protected app reads, from inside the app |
| <img src="https://img.shields.io/badge/-1.0.10-e17055?style=flat-square" height="18"/> | **AI help** | Built-in assistance to set up protection |

### Plans

Start with **1 free hour**, no card. Then:

| Plan | Price (USD) | |
|---|:--:|---|
| Monthly | **$5.99** | entry point |
| Quarterly | **$13.99** | |
| **Yearly** · 2 devices | **$34.99** | <img src="https://img.shields.io/badge/MOST%20CHOSEN-6c5ce7?style=flat-square"/> less than half the monthly rate |
| Family · 5 devices | **$54.99** | best per device |
| Lifetime · 2 devices | **$89.99** | pay once, use forever |

<div align="center"><a href="https://veuprivacidade.com.br"><img src="https://img.shields.io/badge/START%20YOUR%20FREE%20HOUR-6c5ce7?style=for-the-badge&color=00b894"/></a></div>

### Get started in 3 steps

1. Install the APK from the latest release and enable it in **LSPosed**.
2. Flash `veu-zygisk-vX.Y.Z.zip` of the **same version** in your root manager.
3. Reboot, open Véu, sign in and choose the apps to protect.

> **!** Always install the app and the Zygisk module of the **same version** together.

### Requirements

- Android **8.0+** (API 26+), arm64 recommended
- Root (**Magisk**, **KernelSU** or **APatch**) with **LSPosed** (libxposed API 101+)
- The **Véu Zygisk** module of the same version (attached to every release)
- A Véu license (sign in inside the app)

### Channels

- **Release:** stable builds.
- **Pre-release:** betas. In LSPosed, turn on beta updates to receive them.

### What Véu does NOT do

Véu protects privacy. It does **not** fake Play Integrity, key attestation or root-detection results, and it does **not** hide root, LSPosed or Zygisk.

<img src="https://capsule-render.vercel.app/api?type=rect&color=6c5ce7&height=2&width=100%25" width="100%" />

## Português

> O **Véu** dá a cada app que você escolhe uma identidade de aparelho própria e estável, para que nenhum app ligue você entre instalações ou com outros apps. O que o app vê é o mesmo pelo Java, pelo código nativo e pelo shell.

### O que faz

| | Recurso | Descrição |
|:--:|---|---|
| <img src="https://img.shields.io/badge/-ID-6c5ce7?style=flat-square" height="18"/> | **IDs por app** | Android ID, ID de publicidade, App Set ID, IMEI/MEID, serial, Bluetooth e Wi-Fi, baseband — valores próprios por app, mantidos até você resetar |
| <img src="https://img.shields.io/badge/-HW-0984e3?style=flat-square" height="18"/> | **Perfil de aparelho** | Escolha um modelo real; brand, model, build e fingerprint acompanham (versão do Android fica real p/ não quebrar apps) |
| <img src="https://img.shields.io/badge/-GEO-00b894?style=flat-square" height="18"/> | **Região por app** | Fuso horário e idioma por aplicativo |
| <img src="https://img.shields.io/badge/-1.0.10-e17055?style=flat-square" height="18"/> | **Fotos sem localização** | O app não recebe a localização embutida nas suas fotos |
| <img src="https://img.shields.io/badge/-1.0.10-e17055?style=flat-square" height="18"/> | **Esconder sua rede** | Opção para o app não enxergar seu roteador nem sua rede local |
| <img src="https://img.shields.io/badge/-DBG-636e72?style=flat-square" height="18"/> | **Ocultar depuração** | USB debugging, opções de desenvolvedor e flags de debug aparecem desligadas |
| <img src="https://img.shields.io/badge/-ZYG-00b894?style=flat-square" height="18"/> | **Coerência total (Zygisk)** | Mesmos valores no nativo, no `getprop`, no `settings` e na leitura de arquivos — não só no Java |
| <img src="https://img.shields.io/badge/-TEST-6c5ce7?style=flat-square" height="18"/> | **Autoteste** | Veja dentro do app exatamente o que cada app protegido enxerga |
| <img src="https://img.shields.io/badge/-1.0.10-e17055?style=flat-square" height="18"/> | **Ajuda com IA** | Assistência integrada para configurar a proteção |

### Planos

Comece com **1 hora grátis**, sem cartão. Depois:

| Plano | Preço (USD) | |
|---|:--:|---|
| Mensal | **$5,99** | porta de entrada |
| Trimestral | **$13,99** | |
| **Anual** · 2 aparelhos | **$34,99** | <img src="https://img.shields.io/badge/MAIS%20ESCOLHIDO-6c5ce7?style=flat-square"/> menos da metade do mensal |
| Família · 5 aparelhos | **$54,99** | melhor por aparelho |
| Vitalícia · 2 aparelhos | **$89,99** | pague uma vez, use pra sempre |

<div align="center"><a href="https://veuprivacidade.com.br"><img src="https://img.shields.io/badge/COMECE%20SUA%20HORA%20GR%C3%81TIS-6c5ce7?style=for-the-badge&color=00b894"/></a></div>

### Comece em 3 passos

1. Instale o APK da última release e ative no **LSPosed**.
2. Flashe o `veu-zygisk-vX.Y.Z.zip` da **mesma versão** no seu root manager.
3. Reinicie, abra o Véu, entre e escolha os apps a proteger.

> **!** Sempre instale o app e o módulo Zygisk da **mesma versão** juntos.

### Requisitos

- Android **8.0+** (API 26+), arm64 recomendado
- Root (**Magisk**, **KernelSU** ou **APatch**) com **LSPosed** (libxposed API 101+)
- Módulo **Véu Zygisk** da mesma versão (vai anexado em toda release)
- Licença do Véu (entre dentro do app)

### Canais

- **Release:** builds estáveis.
- **Pre-release:** betas. No LSPosed, ligue beta updates para recebê-los.

### O que o Véu NÃO faz

O Véu protege privacidade. Ele **não** falsifica Play Integrity, key attestation ou resultados de detecção de root, e **não** esconde root, LSPosed ou Zygisk.

<img src="https://capsule-render.vercel.app/api?type=rect&color=6c5ce7&height=2&width=100%25" width="100%" />

## Español

> **Véu** le da a cada app que elijas su propia identidad de dispositivo, estable, para que las apps no puedan vincularte entre instalaciones ni entre sí. Lo que ve una app es lo mismo desde Java, desde código nativo o desde la shell.

### Qué hace

| | Función | Descripción |
|:--:|---|---|
| <img src="https://img.shields.io/badge/-ID-6c5ce7?style=flat-square" height="18"/> | **IDs por app** | Android ID, ID de publicidad, App Set ID, IMEI/MEID, serial, Bluetooth y Wi-Fi, baseband — valores propios por app, hasta que los reinicies |
| <img src="https://img.shields.io/badge/-HW-0984e3?style=flat-square" height="18"/> | **Perfil de dispositivo** | Elige un modelo real; brand, model, build y fingerprint lo siguen (la versión de Android se mantiene real para no romper apps) |
| <img src="https://img.shields.io/badge/-GEO-00b894?style=flat-square" height="18"/> | **Región por app** | Zona horaria e idioma por aplicación |
| <img src="https://img.shields.io/badge/-1.0.10-e17055?style=flat-square" height="18"/> | **Fotos sin ubicación** | Quita la ubicación incrustada de las fotos que recibe la app |
| <img src="https://img.shields.io/badge/-1.0.10-e17055?style=flat-square" height="18"/> | **Ocultar tu red** | Opción para que la app no vea tu router ni tu red local |
| <img src="https://img.shields.io/badge/-DBG-636e72?style=flat-square" height="18"/> | **Ocultar depuración** | Depuración USB, opciones de desarrollador y flags de debug aparecen apagadas |
| <img src="https://img.shields.io/badge/-ZYG-00b894?style=flat-square" height="18"/> | **Coherencia total (Zygisk)** | Mismos valores en nativo, `getprop`, `settings` y lectura de archivos — no solo en Java |
| <img src="https://img.shields.io/badge/-TEST-6c5ce7?style=flat-square" height="18"/> | **Autotest** | Mira dentro de la app exactamente qué ve cada app protegida |
| <img src="https://img.shields.io/badge/-1.0.10-e17055?style=flat-square" height="18"/> | **Ayuda con IA** | Asistencia integrada para configurar la protección |

### Planes

Empieza con **1 hora gratis**, sin tarjeta. Luego:

| Plan | Precio (USD) | |
|---|:--:|---|
| Mensual | **$5,99** | puerta de entrada |
| Trimestral | **$13,99** | |
| **Anual** · 2 dispositivos | **$34,99** | <img src="https://img.shields.io/badge/M%C3%81S%20ELEGIDO-6c5ce7?style=flat-square"/> menos de la mitad del mensual |
| Familia · 5 dispositivos | **$54,99** | mejor por dispositivo |
| De por vida · 2 dispositivos | **$89,99** | paga una vez, úsalo para siempre |

<div align="center"><a href="https://veuprivacidade.com.br"><img src="https://img.shields.io/badge/EMPIEZA%20TU%20HORA%20GRATIS-6c5ce7?style=for-the-badge&color=00b894"/></a></div>

### Empieza en 3 pasos

1. Instala el APK de la última release y actívalo en **LSPosed**.
2. Flashea `veu-zygisk-vX.Y.Z.zip` de la **misma versión** en tu gestor de root.
3. Reinicia, abre Véu, inicia sesión y elige las apps a proteger.

> **!** Instala siempre la app y el módulo Zygisk de la **misma versión** juntos.

### Requisitos

- Android **8.0+** (API 26+), arm64 recomendado
- Root (**Magisk**, **KernelSU** o **APatch**) con **LSPosed** (libxposed API 101+)
- El módulo **Véu Zygisk** de la misma versión (adjunto en cada release)
- Una licencia de Véu (inicia sesión dentro de la app)

### Canales

- **Release:** builds estables.
- **Pre-release:** betas. En LSPosed, activa las actualizaciones beta para recibirlas.

### Lo que Véu NO hace

Véu protege la privacidad. **No** falsifica Play Integrity, key attestation ni resultados de detección de root, y **no** oculta root, LSPosed ni Zygisk.

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,20,24&height=120&section=footer&text=veuprivacidade.com.br&fontColor=ffffff&fontSize=22&fontAlignY=75" width="100%" />
