<div align="center">

# 🕵️ Véu

### Per-app privacy for rooted Android · Privacidade por app para Android com root
**LSPosed + Zygisk**

[![Release](https://img.shields.io/github/v/release/Xposed-Modules-Repo/io.github.bahlucas_devops.veu?label=release&color=6c5ce7)](https://github.com/Xposed-Modules-Repo/io.github.bahlucas_devops.veu/releases/latest)
[![Android](https://img.shields.io/badge/Android-8.0%2B-3ddc84?logo=android&logoColor=white)](#requisitos--requirements)
[![LSPosed](https://img.shields.io/badge/LSPosed-API%20101%2B-00b894)](https://github.com/LSPosed/LSPosed)
[![Site](https://img.shields.io/badge/site-veuprivacidade.com.br-0984e3)](https://veuprivacidade.com.br)

**🎁 Teste grátis por 1 hora — sem cartão. Experimente no seu próprio aparelho.**

</div>

---

> **Véu** dá a cada app que você escolhe uma identidade de aparelho própria e estável, para que nenhum app ligue você entre instalações ou com outros apps. O que o app vê é o mesmo pelo Java, pelo código nativo e pelo shell.
>
> *Véu gives every app you choose its own stable device identity, so apps can't link you across installs or with each other — and what an app sees stays identical whether it asks from Java, native code or a shell command.*

## ✨ O que faz · What it does

| 🔐 Recurso | Descrição |
|---|---|
| **IDs por app** | Android ID, Advertising ID, App Set ID, IMEI/MEID, serial, Bluetooth, Wi-Fi, baseband — valores próprios por app, mantidos até você resetar |
| **Perfil de aparelho** | Escolha um modelo real; brand, model, build e fingerprint acompanham (versão do Android fica real p/ não quebrar apps) |
| **Região por app** | Fuso horário e idioma por aplicativo |
| **📷 Fotos sem localização** | *(novo 1.0.10)* o app não recebe a localização embutida nas suas fotos |
| **📡 Esconder sua rede** | *(novo 1.0.10)* opção para o app não enxergar seu roteador nem sua rede local |
| **Ocultar depuração** | USB debugging, opções de desenvolvedor e flags de debug aparecem desligadas |
| **Coerência total (Zygisk)** | Mesmos valores no nativo, no `getprop`, no `settings` e na leitura de arquivos — não só no Java |
| **🧪 Autoteste** | Veja dentro do app exatamente o que cada app protegido enxerga |
| **🤖 Ajuda com IA** | *(novo 1.0.10)* assistência integrada para configurar a proteção |

## 💎 Planos · Plans

> Comece com **1 hora grátis**, sem cartão. Gostou? Escolha seu plano:

| Plano | Preço (USD) | |
|---|---|---|
| Mensal | **$5,99** | porta de entrada |
| Trimestral | **$13,99** | |
| **Anual** (2 aparelhos) | **$34,99** | 🏆 **Mais escolhido** — sai por menos da metade do mensal |
| Família (5 aparelhos) | **$54,99** | melhor por aparelho |
| Vitalícia (2 aparelhos) | **$89,99** | pague uma vez, use pra sempre |

👉 **Testar grátis por 1 hora:** https://veuprivacidade.com.br

## 🚀 Comece em 3 passos · Get started in 3 steps

1. **Instale** o APK da última release e ative no **LSPosed**.
2. **Flashe** o `veu-zygisk-vX.Y.Z.zip` da **mesma versão** no seu root manager.
3. **Reinicie**, abra o Véu, entre e escolha os apps a proteger.

> ⚠️ Sempre instale o app e o módulo Zygisk **da mesma versão** juntos.

## 📋 Requisitos · Requirements

- Android **8.0+** (API 26+), arm64 recomendado
- Root (**Magisk**, **KernelSU** ou **APatch**) com **LSPosed** (libxposed API 101+)
- Módulo **Véu Zygisk** da mesma versão (vai anexado em toda release)
- Licença do Véu (entre dentro do app)

## 📡 Canais · Channels

- **Release:** builds estáveis.
- **Pre-release:** betas. No LSPosed, ligue beta updates para recebê-los.

## 🚫 O que o Véu NÃO faz · What Véu does NOT do

O Véu protege privacidade. Ele **não** falsifica Play Integrity, key attestation ou resultados de detecção de root, e **não** esconde root, LSPosed ou Zygisk.

---

<div align="center">

**🕵️ Véu** · https://veuprivacidade.com.br

</div>
