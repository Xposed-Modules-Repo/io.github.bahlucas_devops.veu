<div align="center">

# 🕵️ Véu

**Per-app privacy for rooted Android — LSPosed + Zygisk**

[![Release](https://img.shields.io/github/v/release/Xposed-Modules-Repo/io.github.bahlucas_devops.veu?label=release&color=6c5ce7)](https://github.com/Xposed-Modules-Repo/io.github.bahlucas_devops.veu/releases/latest)
[![Android](https://img.shields.io/badge/Android-8.0%2B-3ddc84?logo=android&logoColor=white)](#-requirements)
[![LSPosed](https://img.shields.io/badge/LSPosed-API%20101%2B-00b894)](https://github.com/LSPosed/LSPosed)
[![Site](https://img.shields.io/badge/site-veuprivacidade.com.br-0984e3)](https://veuprivacidade.com.br)

**🎁 Try free for 1 hour — no card. · Teste grátis por 1 hora — sem cartão. · Prueba gratis por 1 hora — sin tarjeta.**

🇺🇸 [English](#-english) · 🇧🇷 [Português](#-português) · 🇪🇸 [Español](#-español)

</div>

---

## 🇺🇸 English

> **Véu** gives every app you choose its own stable device identity, so apps can't link you across installs or with each other. What an app sees stays the same whether it asks from Java, native code or a shell command.

### ✨ What it does

| Feature | Description |
|---|---|
| **Per-app identifiers** | Android ID, Advertising ID, App Set ID, IMEI/MEID, serial, Bluetooth & Wi-Fi addresses, baseband — own values per app, kept until you reset them |
| **Device profile** | Pick a real model; brand, model, build and fingerprint follow (Android version stays real so apps keep working) |
| **Per-app region** | Time zone and language per app |
| **📷 Photos without location** | *(new in 1.0.10)* strips embedded location from photos the app receives |
| **📡 Hide your network** | *(new in 1.0.10)* option so the app can't see your router or local network |
| **Hide debugging** | USB debugging, developer options and debug flags look off |
| **Full consistency (Zygisk)** | Same values in native code, `getprop`, `settings` and file reads — not just Java |
| **🧪 Self-test** | See exactly what each protected app reads, from inside the app |
| **🤖 AI help** | *(new in 1.0.10)* built-in assistance to set up protection |

### 💎 Plans

Start with **1 free hour**, no card. Then:

| Plan | Price (USD) | |
|---|---|---|
| Monthly | **$5.99** | entry point |
| Quarterly | **$13.99** | |
| **Yearly** (2 devices) | **$34.99** | 🏆 **Most chosen** — less than half the monthly rate |
| Family (5 devices) | **$54.99** | best per device |
| Lifetime (2 devices) | **$89.99** | pay once, use forever |

👉 **Try free for 1 hour:** https://veuprivacidade.com.br

### 🚀 Get started in 3 steps

1. Install the APK from the latest release and enable it in **LSPosed**.
2. Flash `veu-zygisk-vX.Y.Z.zip` of the **same version** in your root manager.
3. Reboot, open Véu, sign in and choose the apps to protect.

> ⚠️ Always install the app and the Zygisk module of the **same version** together.

### 📋 Requirements

- Android **8.0+** (API 26+), arm64 recommended
- Root (**Magisk**, **KernelSU** or **APatch**) with **LSPosed** (libxposed API 101+)
- The **Véu Zygisk** module of the same version (attached to every release)
- A Véu license (sign in inside the app)

### 📡 Channels

- **Release:** stable builds.
- **Pre-release:** betas. In LSPosed, turn on beta updates to receive them.

### 🚫 What Véu does NOT do

Véu protects privacy. It does **not** fake Play Integrity, key attestation or root-detection results, and it does **not** hide root, LSPosed or Zygisk.

---

## 🇧🇷 Português

> O **Véu** dá a cada app que você escolhe uma identidade de aparelho própria e estável, para que nenhum app ligue você entre instalações ou com outros apps. O que o app vê é o mesmo pelo Java, pelo código nativo e pelo shell.

### ✨ O que faz

| Recurso | Descrição |
|---|---|
| **IDs por app** | Android ID, ID de publicidade, App Set ID, IMEI/MEID, serial, endereços Bluetooth e Wi-Fi, baseband — valores próprios por app, mantidos até você resetar |
| **Perfil de aparelho** | Escolha um modelo real; brand, model, build e fingerprint acompanham (versão do Android fica real p/ não quebrar apps) |
| **Região por app** | Fuso horário e idioma por aplicativo |
| **📷 Fotos sem localização** | *(novo 1.0.10)* o app não recebe a localização embutida nas suas fotos |
| **📡 Esconder sua rede** | *(novo 1.0.10)* opção para o app não enxergar seu roteador nem sua rede local |
| **Ocultar depuração** | USB debugging, opções de desenvolvedor e flags de debug aparecem desligadas |
| **Coerência total (Zygisk)** | Mesmos valores no nativo, no `getprop`, no `settings` e na leitura de arquivos — não só no Java |
| **🧪 Autoteste** | Veja dentro do app exatamente o que cada app protegido enxerga |
| **🤖 Ajuda com IA** | *(novo 1.0.10)* assistência integrada para configurar a proteção |

### 💎 Planos

Comece com **1 hora grátis**, sem cartão. Depois:

| Plano | Preço (USD) | |
|---|---|---|
| Mensal | **$5,99** | porta de entrada |
| Trimestral | **$13,99** | |
| **Anual** (2 aparelhos) | **$34,99** | 🏆 **Mais escolhido** — menos da metade do mensal |
| Família (5 aparelhos) | **$54,99** | melhor por aparelho |
| Vitalícia (2 aparelhos) | **$89,99** | pague uma vez, use pra sempre |

👉 **Testar grátis por 1 hora:** https://veuprivacidade.com.br

### 🚀 Comece em 3 passos

1. Instale o APK da última release e ative no **LSPosed**.
2. Flashe o `veu-zygisk-vX.Y.Z.zip` da **mesma versão** no seu root manager.
3. Reinicie, abra o Véu, entre e escolha os apps a proteger.

> ⚠️ Sempre instale o app e o módulo Zygisk da **mesma versão** juntos.

### 📋 Requisitos

- Android **8.0+** (API 26+), arm64 recomendado
- Root (**Magisk**, **KernelSU** ou **APatch**) com **LSPosed** (libxposed API 101+)
- Módulo **Véu Zygisk** da mesma versão (vai anexado em toda release)
- Licença do Véu (entre dentro do app)

### 📡 Canais

- **Release:** builds estáveis.
- **Pre-release:** betas. No LSPosed, ligue beta updates para recebê-los.

### 🚫 O que o Véu NÃO faz

O Véu protege privacidade. Ele **não** falsifica Play Integrity, key attestation ou resultados de detecção de root, e **não** esconde root, LSPosed ou Zygisk.

---

## 🇪🇸 Español

> **Véu** le da a cada app que elijas su propia identidad de dispositivo, estable, para que las apps no puedan vincularte entre instalaciones ni entre sí. Lo que ve una app es lo mismo desde Java, desde código nativo o desde la shell.

### ✨ Qué hace

| Función | Descripción |
|---|---|
| **IDs por app** | Android ID, ID de publicidad, App Set ID, IMEI/MEID, serial, direcciones Bluetooth y Wi-Fi, baseband — valores propios por app, hasta que los reinicies |
| **Perfil de dispositivo** | Elige un modelo real; brand, model, build y fingerprint lo siguen (la versión de Android se mantiene real para no romper apps) |
| **Región por app** | Zona horaria e idioma por aplicación |
| **📷 Fotos sin ubicación** | *(nuevo 1.0.10)* quita la ubicación incrustada de las fotos que recibe la app |
| **📡 Ocultar tu red** | *(nuevo 1.0.10)* opción para que la app no vea tu router ni tu red local |
| **Ocultar depuración** | Depuración USB, opciones de desarrollador y flags de debug aparecen apagadas |
| **Coherencia total (Zygisk)** | Mismos valores en código nativo, `getprop`, `settings` y lectura de archivos — no solo en Java |
| **🧪 Autotest** | Mira dentro de la app exactamente qué ve cada app protegida |
| **🤖 Ayuda con IA** | *(nuevo 1.0.10)* asistencia integrada para configurar la protección |

### 💎 Planes

Empieza con **1 hora gratis**, sin tarjeta. Luego:

| Plan | Precio (USD) | |
|---|---|---|
| Mensual | **$5,99** | puerta de entrada |
| Trimestral | **$13,99** | |
| **Anual** (2 dispositivos) | **$34,99** | 🏆 **Más elegido** — menos de la mitad del mensual |
| Familia (5 dispositivos) | **$54,99** | mejor por dispositivo |
| De por vida (2 dispositivos) | **$89,99** | paga una vez, úsalo para siempre |

👉 **Probar gratis por 1 hora:** https://veuprivacidade.com.br

### 🚀 Empieza en 3 pasos

1. Instala el APK de la última release y actívalo en **LSPosed**.
2. Flashea `veu-zygisk-vX.Y.Z.zip` de la **misma versión** en tu gestor de root.
3. Reinicia, abre Véu, inicia sesión y elige las apps a proteger.

> ⚠️ Instala siempre la app y el módulo Zygisk de la **misma versión** juntos.

### 📋 Requisitos

- Android **8.0+** (API 26+), arm64 recomendado
- Root (**Magisk**, **KernelSU** o **APatch**) con **LSPosed** (libxposed API 101+)
- El módulo **Véu Zygisk** de la misma versión (adjunto en cada release)
- Una licencia de Véu (inicia sesión dentro de la app)

### 📡 Canales

- **Release:** builds estables.
- **Pre-release:** betas. En LSPosed, activa las actualizaciones beta para recibirlas.

### 🚫 Lo que Véu NO hace

Véu protege la privacidad. **No** falsifica Play Integrity, key attestation ni resultados de detección de root, y **no** oculta root, LSPosed ni Zygisk.

---

<div align="center">

**🕵️ Véu** · https://veuprivacidade.com.br

</div>
