# Véu

**Per-app privacy for rooted Android (LSPosed + Zygisk).**
**Privacidade por app para Android com root (LSPosed + Zygisk).**

Véu gives every app you choose its own, stable device identity, so apps cannot link you across installs or with each other. What an app sees stays the same whether it asks from Java, from native code or from a shell command.

## What it does

- **Identifiers per app:** Android ID, Advertising ID, App Set ID, IMEI/MEID, serial, Bluetooth and Wi-Fi addresses, baseband. Each app gets its own values, kept until you reset them.
- **Device profile:** pick a real device model; brand, model, build and fingerprint follow it (the Android version stays real so apps keep working).
- **Region:** time zone and language per app.
- **Hide debugging:** USB debugging, developer options and debug build flags look off to the app.
- **Full consistency (Zygisk):** the same values reach native libraries, `getprop`, `settings` and file reads, not only Java.
- **Self-test:** checks inside the app show what each protected app really sees.

## Requirements

- Android 8.0 or newer (API 26+), arm64 recommended.
- Root (Magisk, KernelSU or APatch) with **LSPosed** (libxposed API 101+).
- The **Véu Zygisk** module of the same version, for full consistency. It is attached to every release.
- A Véu license (sign in inside the app).

## Install

1. Install the APK from the latest release and enable it in LSPosed.
2. Flash the `veu-zygisk-vX.Y.Z.zip` of the same release in your root manager.
3. Reboot, open Véu, sign in and choose the apps to protect.

Always install the app and the Zygisk module of the **same version** together.

## Channels

- **Release:** stable builds.
- **Pre-release:** beta builds. In LSPosed, turn on beta updates to receive them.

## What Véu does not do

Véu protects privacy. It does not fake Play Integrity, key attestation or root detection results, and it does not hide root, LSPosed or Zygisk.

---

## Português

O Véu dá a cada app escolhido uma identidade de aparelho própria e estável, para que os apps não consigam ligar você entre instalações nem entre si. O que o app vê é o mesmo pelo Java, pelo código nativo e pelo shell.

- **IDs por app:** Android ID, ID de publicidade, App Set ID, IMEI/MEID, serial, endereços Bluetooth e Wi-Fi, baseband.
- **Perfil de aparelho**, **fuso e idioma por app**, **ocultar depuração**.
- **Coerência total (Zygisk):** os mesmos valores no nativo, no `getprop`, no `settings` e na leitura de arquivos.

**Requisitos:** Android 8+, root com LSPosed, o módulo Zygisk do Véu da mesma versão e uma licença do Véu.
**Instalação:** instale o APK e ative no LSPosed, instale o zip do Zygisk da mesma versão, reinicie e entre no app.
