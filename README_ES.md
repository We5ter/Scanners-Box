[English](./README.md) | [简体中文](./README_CN.md) | Español

<p align="center">
<img src="./logo.png" width="300px">
 </p>

<p align="center">
  <img src="./badges/version.svg" alt="version">
  <img src="./badges/license.svg" alt="license">
 <img src="./badges/scanners-count.svg" alt="scanners">
 <a href="https://we5ter.github.io/ai-tools/"><img src="./badges/daily-ai-picks.svg" alt="Daily AI Tool Picks"></a>
 </p>

## Introducción

- **EN** The Ultimate Open-Source Security Arsenal for Hackers, Enterprises, and AI Agents
- **中文** 面向极客、企业与 AI 智能体的全域开源网络安全工具矩阵
- **ES** El arsenal definitivo de seguridad de código abierto para hackers, empresas y agentes de IA

> [!TIP]
> **📅 ¿Cansado de buscar por todas partes herramientas de agentes IA? → [Scanners-Box Daily AI Tool Picks](https://we5ter.github.io/ai-tools/)**

## Patrocinadores

| Patrocinador | Presentación |
|:---:|---|

> [!NOTE]
> **¿Quieres ser el próximo patrocinador?** Abre un [issue en GitHub](https://github.com/We5ter/Scanners-Box/issues) o escribe a [wester0x01@qq.com](mailto:wester0x01@qq.com). Las aportaciones individuales también son bienvenidas.

<p align="center">
  <a href="https://www.paypal.com/paypalme/zhiyangzeng" target="_blank"><img src="badges/blue.svg" width="200" alt="Donar con PayPal"></a>
  <br><br>
  <img src="badges/wechat-donate.jpg" width="200" alt="Código de recompensas de WeChat">
</p>

## Tabla de contenidos

> [!IMPORTANT]
> **🤖 Seguridad para la IA & IA para la seguridad**
>
> - [Frameworks de Red Teaming de IA y Agentes](#frameworks-de-red-teaming-de-ia-y-agentes)
> - [Escáneres de vulnerabilidades impulsados por LLM](#escáneres-de-vulnerabilidades-impulsados-por-llm)
> - [Auditoría de seguridad para AI Agents y aplicaciones](#auditoría-de-seguridad-para-ai-agents-y-aplicaciones)
> - [Descubrimiento de superficie de ataque de infraestructura de IA](#descubrimiento-de-superficie-de-ataque-de-infraestructura-de-ia)
> - [Controles de ejecución para AI Agents](#controles-de-ejecución-para-ai-agents)
> - [Auditoría de seguridad para habilidades de agentes](#auditoría-de-seguridad-para-habilidades-de-agentes)
> - [Agent Skills para descubrimiento y remediación de vulnerabilidades](#agent-skills-para-descubrimiento-y-remediación-de-vulnerabilidades)
> - [Kits de seguridad para flujos de trabajo de agentes](#kits-de-seguridad-para-flujos-de-trabajo-de-agentes)
> - [Benchmarks y evaluación de seguridad para IA](#benchmarks-y-evaluación-de-seguridad-para-ia)
> - [Estándares de verificación de seguridad para IA](#estándares-de-verificación-de-seguridad-para-ia)

- [Escáneres de contratos inteligentes](#escáneres-de-contratos-inteligentes)
- [Equipo Rojo vs Equipo Azul](#equipo-rojo-vs-equipo-azul)
- [Análisis de paquetes de aplicaciones móviles](#análisis-de-paquetes-de-aplicaciones-móviles)
- [Análisis de binarios ejecutables](#análisis-de-binarios-ejecutables)
- [Cumplimiento de privacidad](#cumplimiento-de-privacidad)
- [Enumeración de subdominios / Detección de takeover](#enumeración-de-subdominios--detección-de-takeover)
- [Vulnerabilidades de inyección SQL en bases de datos / Pruebas de ataque por fuerza bruta](#vulnerabilidades-de-inyección-sql-en-bases-de-datos--pruebas-de-ataque-por-fuerza-bruta)
- [Enumeración de nombres de usuario/contraseñas débiles para Web](#enumeración-de-nombres-de-usuariocontraseñas-débiles-para-web)
- [Auditoría automática de hardware IoT](#auditoría-automática-de-hardware-iot)
- [Detección de múltiples tipos de Cross-Site Scripting (XSS)](#detección-de-múltiples-tipos-de-cross-site-scripting-xss)
- [Escaneo de filtración de información confidencial empresarial](#escaneo-de-filtración-de-información-confidencial-empresarial)
- [Detección de scripts maliciosos](#detección-de-scripts-maliciosos)
- [Diagnóstico de vulnerabilidades de middleware](#diagnóstico-de-vulnerabilidades-de-middleware)
- [Escáneres de categorías de vulnerabilidades especiales para Web](#escáneres-de-categorías-de-vulnerabilidades-especiales-para-web)
- [Análisis de código dinámico/estático](#análisis-de-código-dinámicoestático)
- [Escáneres de diseño modular / Marcos de detección de vulnerabilidades](#escáneres-de-diseño-modular--marcos-de-detección-de-vulnerabilidades)
- [Detección de Amenazas Persistentes Avanzadas (APT)](#detección-de-amenazas-persistentes-avanzadas-apt)

### Frameworks de Red Teaming de IA y Agentes

*Agentes autónomos maduros, además de frameworks base para construir los tuyos.*

- https://github.com/confident-ai/deepteam - **Framework de red teaming de código abierto para sistemas LLM — "pruebas de penetración, pero para LLM": más de 50 vulnerabilidades listas para usar con puntuación local LLM-as-a-Judge, simula jailbreaks, inyección de prompts y explotación multi-turno en agentes de IA, pipelines RAG y chatbots, además de guardrails para producción**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/confident-ai/deepteam?style=for-the-badge)  ![GitHub stars](https://img.shields.io/github/stars/confident-ai/deepteam.svg?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/confident-ai/deepteam?style=for-the-badge)

- https://github.com/vxcontrol/pentagi - **Sistema de pentesting multiagente totalmente autónomo en Go — ejecuta campañas completas dentro de un sandbox Docker aislado con más de 20 herramientas profesionales (nmap, metasploit, sqlmap), memoria a largo plazo, grafo de conocimiento Neo4j opcional y consola web con supervisión humana**

> ![](https://img.shields.io/badge/MainLanguage-Go-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/vxcontrol/pentagi?style=for-the-badge)  ![GitHub stars](https://img.shields.io/github/stars/vxcontrol/pentagi.svg?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/vxcontrol/pentagi?style=for-the-badge)

- https://github.com/oritera/Cairn - **Motor de búsqueda de espacio de estados validado en pentesting autónomo — sin roles ni flujos predefinidos, búsqueda puramente orientada a objetivos**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/oritera/Cairn?style=for-the-badge)  ![GitHub stars](https://img.shields.io/github/stars/oritera/Cairn.svg?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/oritera/Cairn?style=for-the-badge)

- https://github.com/KeygraphHQ/shannon - **Pentester autónomo de caja blanca con IA para apps web y APIs — analiza código fuente, identifica vectores de ataque y ejecuta exploits reales pre-producción**

> ![](https://img.shields.io/badge/MainLanguage-TypeScript-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/KeygraphHQ/shannon?style=for-the-badge)  ![GitHub stars](https://img.shields.io/github/stars/KeygraphHQ/shannon.svg?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/KeygraphHQ/shannon?style=for-the-badge)

- https://github.com/SickHackPark/SickHackShark - **Plataforma multiagente con IA para automatización de CTF — cubre reconocimiento, escaneo, explotación y captura de flags de extremo a extremo**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/SickHackPark/SickHackShark?style=for-the-badge)  ![GitHub stars](https://img.shields.io/github/stars/SickHackPark/SickHackShark.svg?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/SickHackPark/SickHackShark?style=for-the-badge)

- https://github.com/SanMuzZzZz/LuaN1aoAgent - **LuaN1ao (鸾鸟) — Un Agente de Pentesting Autónomo de nueva generación impulsado por LLMs, que integra colaboración P-E-R con Razonamiento de Grafos Causales para simular el pensamiento de expertos en seguridad**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/SanMuzZzZz/LuaN1aoAgent?style=for-the-badge)  ![GitHub stars](https://img.shields.io/github/stars/SanMuzZzZz/LuaN1aoAgent.svg?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/SanMuzZzZz/LuaN1aoAgent?style=for-the-badge)

- https://github.com/Ed1s0nZ/CyberStrikeAI - **Plataforma de pruebas de seguridad nativa de IA en Go, que integra más de 100 herramientas, orquestación inteligente, pruebas basadas en roles, sistema de habilidades, gestión completa del ciclo de vida y un framework C2 ligero integrado para operaciones autorizadas**

> ![](https://img.shields.io/badge/MainLanguage-Go-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/Ed1s0nZ/CyberStrikeAI?style=for-the-badge)  ![GitHub stars](https://img.shields.io/github/stars/Ed1s0nZ/CyberStrikeAI.svg?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/Ed1s0nZ/CyberStrikeAI?style=for-the-badge)

- https://github.com/ASCIT31/Dark-Moon - **Motor de pentesting autónomo con IA que realiza seguridad ofensiva continua en web, cloud, AD y Kubernetes. Utiliza razonamiento agéntico, ejecución real de exploits y análisis de rutas de ataque para entregar vulnerabilidades con pruebas verificables.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/ASCIT31/Dark-Moon?style=for-the-badge)  ![GitHub stars](https://img.shields.io/github/stars/ASCIT31/Dark-Moon.svg?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/ASCIT31/Dark-Moon?style=for-the-badge)

- https://github.com/utkusen/promptmap - **Escáner automatizado de inyección de prompts para aplicaciones LLM — arquitectura dual-LLM (modelo objetivo + controlador) que prueba 50+ reglas de ataque cubriendo jailbreaking, sesgo y robo de prompts mediante evaluación white-box o black-box**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/utkusen/promptmap?style=for-the-badge)  ![GitHub stars](https://img.shields.io/github/stars/utkusen/promptmap.svg?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/utkusen/promptmap?style=for-the-badge)

- https://github.com/Vasco0x4/AIDA - **Agente de pentesting autónomo que convierte cualquier CLI de LLM con tool-calling (Claude Code / Codex / Kimi / Qwen) en un tester de seguridad: 21 herramientas MCP sobre un contenedor Docker de pentesting, espacio de trabajo compartido entre host y contenedor, marcadores de credenciales, tres modos de aprobación por comando, puntuación CVSS 4.0 y una rejilla de verificación ASVS 5.0; el autor reporta cuatro CVE publicados obtenidos con Claude + AIDA**

> ![](https://img.shields.io/badge/MainLanguage-JavaScript-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/Vasco0x4/AIDA?style=for-the-badge)  ![GitHub stars](https://img.shields.io/github/stars/Vasco0x4/AIDA.svg?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/Vasco0x4/AIDA?style=for-the-badge)


### Escáneres de vulnerabilidades impulsados por LLM
*Escáneres donde el LLM hace la caza — más allá de la coincidencia de firmas.*


- https://github.com/weareaisle/nano-analyzer - **Un escáner minimalista de vulnerabilidades zero-day impulsado por LLM, desarrollado por AISLE**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/weareaisle/nano-analyzer?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/weareaisle/nano-analyzer.svg?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/weareaisle/nano-analyzer?style=for-the-badge)

- https://github.com/vercel-labs/deepsec - **Un escáner de vulnerabilidades impulsado por agentes para revisión bajo demanda de todo el código en repositorios grandes existentes, descubriendo problemas difíciles de encontrar que han estado ocultos en las aplicaciones durante mucho tiempo**

> ![](https://img.shields.io/badge/MainLanguage-Node.js-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/vercel-labs/deepsec?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/vercel-labs/deepsec.svg?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/vercel-labs/deepsec?style=for-the-badge)

- https://github.com/vigolium/vigolium - **Escáner de vulnerabilidades de alta fidelidad que fusiona IA agéntica con velocidad nativa, modularidad y precisión**

> ![](https://img.shields.io/badge/MainLanguage-Go-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/vigolium/vigolium?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/vigolium/vigolium.svg?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/vigolium/vigolium?style=for-the-badge)


### Auditoría de seguridad para AI Agents y aplicaciones
*Escáneres de seguridad dirigidos a los propios sistemas de IA: LLMs, agentes y sus aplicaciones.*


- https://github.com/leondz/garak - **Un escáner de vulnerabilidades para LLM (Grandes Modelos de Lenguaje) que detecta múltiples debilidades como alucinaciones, fugas de datos, inyección de prompts, desinformación, generación de contenido tóxico y jailbreaks.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/leondz/garak?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/leondz/garak.svg?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/leondz/garak?style=for-the-badge)

- https://github.com/protectai/rebuff - **Una herramienta diseñada para proteger las aplicaciones de IA contra ataques de inyección de prompts (PI).**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/protectai/rebuff?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/protectai/rebuff.svg?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/protectai/rebuff?style=for-the-badge)

- https://github.com/mnns/LLMFuzzer - **Un framework de fuzzing para Grandes Modelos de Lenguaje (LLM).**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/mnns/LLMFuzzer?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/mnns/LLMFuzzer.svg?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/mnns/LLMFuzzer?style=for-the-badge)

- https://github.com/affaan-m/agentshield - **Auditor de seguridad para configuraciones de AI agents — escanea instalaciones de Claude Code en busca de secretos codificados, configuraciones incorrectas de permisos, inyección en hooks, riesgos en servidores MCP y vectores de inyección de prompts; 268 reglas en 15 módulos, puntuación 0-100, con auto-reparación, control en CI y mapeo de cumplimiento (SOC 2 / PCI DSS / ISO 27001)**

> ![](https://img.shields.io/badge/MainLanguage-TypeScript-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/affaan-m/agentshield?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/affaan-m/agentshield.svg?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/affaan-m/agentshield?style=for-the-badge)

### Descubrimiento de superficie de ataque de infraestructura de IA
*Descubriendo y puntuando el riesgo de la infraestructura de IA expuesta a internet — servidores de modelos, endpoints MCP y servicios de inferencia.*

- https://github.com/BishopFox/aimap - **Descubre servicios de IA expuestos — identifica servidores MCP, endpoints de Ollama y otra infraestructura de IA mediante fingerprinting con Shodan + Nuclei, ejecuta pruebas de seguridad sobre WebSocket y genera puntuaciones de riesgo**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/BishopFox/aimap?style=for-the-badge)  ![GitHub stars](https://img.shields.io/github/stars/BishopFox/aimap.svg?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/BishopFox/aimap?style=for-the-badge)

- https://github.com/Tencent/AI-Infra-Guard - **A.I.G (AI-Infra-Guard) es una plataforma integrada que incluye escaneo de vulnerabilidades de infraestructura de IA, detección de riesgos en servidores MCP y evaluación de seguridad de LLM.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/Tencent/AI-Infra-Guard?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/Tencent/AI-Infra-Guard.svg?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/Tencent/AI-Infra-Guard?style=for-the-badge)

- https://github.com/cisco-ai-defense/mcp-scanner - **Escáner de seguridad para servidores MCP (Model Context Protocol) — combina reglas YARA, análisis basado en LLM y detecciones de Cisco AI Defense para identificar herramientas MCP maliciosas, envenenamiento de herramientas, inyección de prompts y otras amenazas del ecosistema MCP**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/cisco-ai-defense/mcp-scanner?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/cisco-ai-defense/mcp-scanner.svg?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/cisco-ai-defense/mcp-scanner?style=for-the-badge)

### Controles de ejecución para AI Agents
*Sandboxes, motores de políticas y puertas de aprobación que limitan lo que los agentes pueden hacer.*


- https://github.com/NVIDIA/OpenShell - **Entorno de ejecución seguro y privado para agentes de IA autónomos — políticas YAML declarativas que aplican límites en sistema de archivos, red, procesos y credenciales, bloquean la exfiltración de datos y la salida no autorizada, e inyectan credenciales solo en endpoints admitidos por política; ejecuta Claude Code, Codex, OpenCode y Copilot CLI en contenedores aislados sobre Docker, Podman, MicroVM o Kubernetes**

> ![](https://img.shields.io/badge/MainLanguage-Rust-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/NVIDIA/OpenShell?style=for-the-badge)  ![GitHub stars](https://img.shields.io/github/stars/NVIDIA/OpenShell.svg?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/NVIDIA/OpenShell?style=for-the-badge)

- https://github.com/microsoft/agent-governance-toolkit - **Kit de gobernanza de Microsoft para agentes de IA autónomos — motor de políticas que autoriza herramientas y acciones, identidad zero-trust con credenciales limitadas de corta duración, sandboxing de ejecución a nivel de sistema operativo e ingeniería de fiabilidad (circuit breakers, límites de presupuesto, registros de auditoría); incluye paquetes de políticas de referencia mapeados a las 10 categorías de OWASP Agentic Top 10**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/microsoft/agent-governance-toolkit?style=for-the-badge)  ![GitHub stars](https://img.shields.io/github/stars/microsoft/agent-governance-toolkit.svg?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/microsoft/agent-governance-toolkit?style=for-the-badge)

- https://github.com/agentkitai/agentgate - **Motor de flujo de aprobación para AI agents — define políticas para aprobar automáticamente acciones seguras, denegar las peligrosas y redirigir el resto a un humano vía dashboard, Slack, Discord o email**

> ![](https://img.shields.io/badge/MainLanguage-TypeScript-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/agentkitai/agentgate?style=for-the-badge)  ![GitHub stars](https://img.shields.io/github/stars/agentkitai/agentgate.svg?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/agentkitai/agentgate?style=for-the-badge)

- https://github.com/kubernetes-sigs/agent-sandbox - **Sandbox nativo de Kubernetes para cargas de trabajo de AI agents — el CRD Sandbox gestiona pods aislados, stateful y singleton con identidad estable y almacenamiento persistente, soporta runtimes seguros gVisor/Kata, hibernación profunda y reanudación automática, además de extensiones SandboxTemplate/SandboxClaim/SandboxWarmPool y SDKs de Go/Python**

> ![](https://img.shields.io/badge/MainLanguage-Go-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/kubernetes-sigs/agent-sandbox?style=for-the-badge)  ![GitHub stars](https://img.shields.io/github/stars/kubernetes-sigs/agent-sandbox.svg?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/kubernetes-sigs/agent-sandbox?style=for-the-badge)

### Auditoría de seguridad para habilidades de agentes
*Analiza paquetes de habilidades de agentes en busca de patrones maliciosos antes de instalarlos.*


- https://github.com/NVIDIA/SkillSpector - **Escáner de seguridad para habilidades de agentes de IA — detecta vulnerabilidades, patrones maliciosos y riesgos de seguridad antes de instalar habilidades (Claude Code, Codex CLI, Gemini CLI, etc.)**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/NVIDIA/SkillSpector?style=for-the-badge)  ![GitHub stars](https://img.shields.io/github/stars/NVIDIA/SkillSpector.svg?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/NVIDIA/SkillSpector?style=for-the-badge)

- https://github.com/cisco-ai-defense/skill-scanner - **Escáner de seguridad para habilidades de agentes de IA (mejor esfuerzo) — detecta inyección de prompts, exfiltración de datos y patrones de código malicioso combinando detección por patrones (YAML+YARA), LLM como juez y análisis de flujo de datos. Compatible con OpenAI Codex Skills, Cursor Agent Skills y comandos de Claude Code.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/cisco-ai-defense/skill-scanner?style=for-the-badge)  ![GitHub stars](https://img.shields.io/github/stars/cisco-ai-defense/skill-scanner.svg?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/cisco-ai-defense/skill-scanner?style=for-the-badge)

### Agent Skills para descubrimiento y remediación de vulnerabilidades
*Paquetes de habilidades que enseñan a los agentes de programación a encontrar y corregir vulnerabilidades de extremo a extremo.*


- https://github.com/anthropics/defending-code-reference-harness - **Conjunto de habilidades para modelado de amenazas, escaneo, clasificación y parcheo, con un framework de escaneo autónomo personalizable para la gestión completa del ciclo de vida de vulnerabilidades**

> ![](https://img.shields.io/badge/MainLanguage-Markdown-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/anthropics/defending-code-reference-harness?style=for-the-badge)  ![GitHub stars](https://img.shields.io/github/stars/anthropics/defending-code-reference-harness.svg?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/anthropics/defending-code-reference-harness?style=for-the-badge)

- https://github.com/cloudflare/security-audit-skill - **Una habilidad de agente de codificación para auditorías de seguridad multifase — reconocimiento, caza, validación adversarial, informes, salida estructurada y verificación independiente — con hallazgos legibles por máquinas**

> ![](https://img.shields.io/badge/MainLanguage-Markdown-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/cloudflare/security-audit-skill?style=for-the-badge)  ![GitHub stars](https://img.shields.io/github/stars/cloudflare/security-audit-skill.svg?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/cloudflare/security-audit-skill?style=for-the-badge)

- https://github.com/google/mantis - **Toolkit modular y agnóstico de stack de Google para agentes de programación de IA — 19 habilidades bajo demanda que cubren modelado de amenazas, investigación, revisión, reproducción, parcheo y reporte, un harness de referencia ADK que ejecuta el método como pipeline y acumula hallazgos en una base de conocimiento, más una GitHub Action que escanea pull requests (la documentación advierte que aún no está verificada de extremo a extremo); degrada a análisis solo estático cuando no hay sandbox disponible**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/google/mantis?style=for-the-badge)  ![GitHub stars](https://img.shields.io/github/stars/google/mantis.svg?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/google/mantis?style=for-the-badge)

- https://github.com/s7safe/android-h1 - **Base de conocimiento de caza de bugs de seguridad móvil para agentes de IA — construida a partir de informes públicos de HackerOne, con cada caso dividido en técnica de búsqueda, detalle técnico y patrón de código vulnerable; cubre fallos de lógica de negocio en Android (bypass de 2FA, escalada de privilegios), componentes expuestos, almacenamiento y API, además de bugs de URL scheme, Deep Link CSRF, WebView y protección de datos en iOS; solo Markdown, sin scripts ni herramientas; el autor advierte que parte de los casos fueron reconstruidos por IA a partir de títulos, blogs y fuentes multilingües, no del informe original**

> ![](https://img.shields.io/badge/MainLanguage-Markdown-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/s7safe/android-h1?style=for-the-badge)  ![GitHub stars](https://img.shields.io/github/stars/s7safe/android-h1.svg?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/s7safe/android-h1?style=for-the-badge)

### Kits de seguridad para flujos de trabajo de agentes
*Herramientas unificadas que equipan a los agentes para el trabajo de seguridad profesional.*


- https://github.com/h5i-dev/h5i - **Espacio de trabajo de seguridad web nativo para agentes — entrega a los agentes de IA un kit unificado (automatización de navegador, captura / modificación / repetición de tráfico HTTP, rastreo de reconocimiento) para hacer red-teaming de aplicaciones web dentro de un sandbox configurable, reproduce flujos de ataque confirmados en CI/CD como pruebas de regresión de seguridad y verifica formalmente la lógica de aplicaciones Rust contra Lean 4**

> ![](https://img.shields.io/badge/MainLanguage-Rust-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/h5i-dev/h5i?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/h5i-dev/h5i.svg?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/h5i-dev/h5i?style=for-the-badge)

### Benchmarks y evaluación de seguridad para IA
*Benchmarks y clasificaciones que cuantifican la seguridad de los sistemas de IA y del código generado por IA.*

- https://github.com/Tencent/AICGSecEval - **A.S.E — benchmark a nivel de repositorio para la seguridad del código generado por IA, del equipo Wukong de Tencent: tareas basadas en proyectos reales de GitHub y parches CVE, extracción de contexto a nivel de proyecto para simular el desarrollo real asistido por IA, y puntuación híbrida estática + dinámica (reglas SAST más casos de prueba y PoCs de vulnerabilidades) sobre 29 tipos CWE en C/C++, Java, Python, PHP y JavaScript; evalúa tanto LLMs puros como herramientas de programación agéntica (p. ej. Claude Code) con clasificación pública**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/Tencent/AICGSecEval?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/Tencent/AICGSecEval.svg?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/Tencent/AICGSecEval?style=for-the-badge)

- https://github.com/1Password/SCAM - **SCAM (Security Comprehension Awareness Measure) — benchmark de seguridad de agentes de código abierto de 1Password que introduce a los agentes de IA en 30 tareas laborales simuladas de varios turnos y 9 categorías de amenazas, con correo electrónico, bóveda de credenciales y herramientas web en sandbox; puntúa la detección proactiva de amenazas y el comportamiento seguro mediante checkpoints ponderados, e incluye una skill de concienciación sobre seguridad en texto plano, una clasificación pública y resultados sin procesar**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/1Password/SCAM?style=for-the-badge)  ![GitHub stars](https://img.shields.io/github/stars/1Password/SCAM.svg?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/1Password/SCAM?style=for-the-badge)

### Estándares de verificación de seguridad para IA
*Estándares verificables y listas de verificación que definen una seguridad de IA comprobable.*


- https://github.com/OWASP/AISVS - **El Estándar de Verificación de Seguridad en Inteligencia Artificial de OWASP — 213 requisitos verificables ("Verify that...") en 12 familias de control y 44 secciones, con niveles L1/L2/L3, que cubren datos de entrenamiento, cadena de suministro de modelos, memoria RAG, seguridad de agentes y MCP; diseñado para verificarse en paralelo con ASVS al mismo nivel**

> ![](https://img.shields.io/badge/MainLanguage-Markdown-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/OWASP/AISVS?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/OWASP/AISVS.svg?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/OWASP/AISVS?style=for-the-badge)

### Escáneres de contratos inteligentes

- https://github.com/ConsenSys/mythril - **Herramienta de análisis de seguridad para bytecode EVM. Permite analizar contratos inteligentes de Ethereum, Hedera y más.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/ConsenSys/mythril?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/ConsenSys/mythril.svg?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/ConsenSys/mythril?style=for-the-badge)

- https://github.com/enzymefinance/oyente - **Herramienta de análisis de contratos inteligentes.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/enzymefinance/oyente?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/enzymefinance/oyente.svg?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/enzymefinance/oyente?style=for-the-badge)

- https://github.com/eth-sri/securify2 - **El escáner de seguridad oficial para contratos inteligentes de Ethereum, respaldado por la Fundación Ethereum.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/eth-sri/securify2?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/eth-sri/securify2.svg?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/eth-sri/securify2?style=for-the-badge)

- https://github.com/smartdec/smartcheck - **Herramienta de análisis estático para detectar vulnerabilidades y bugs en programas Solidity.**

> ![](https://img.shields.io/badge/MainLanguage-Java--or--Node-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/smartdec/smartcheck?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/smartdec/smartcheck.svg?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/smartdec/smartcheck?style=for-the-badge)

- https://github.com/ivicanikolicsg/MAIAN - **Herramienta para la detección automática de vulnerabilidades de rastreo en contratos inteligentes de Ethereum.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/ivicanikolicsg/MAIAN?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/ivicanikolicsg/MAIAN.svg?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/ivicanikolicsg/MAIAN?style=for-the-badge)

### Equipo Rojo vs Equipo Azul

#### Análisis de Cadena de Suministro de Software (SCA)

- https://github.com/murphysecurity/murphysec - **Herramienta de código abierto para el análisis de seguridad de cadenas de suministro de software.**

> ![](https://img.shields.io/badge/MainLanguage-Go-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/murphysecurity/murphysec?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/murphysecurity/murphysec.svg?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/murphysecurity/murphysec?style=for-the-badge)

#### Contenedores y Clústeres

- https://github.com/cdk-team/CDK - **Herramienta para ayudar con la recopilación de información y explotación dentro de contenedores y clústeres.**

> ![](https://img.shields.io/badge/MainLanguage-Go-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/cdk-team/CDK?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/cdk-team/CDK.svg?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/cdk-team/CDK?style=for-the-badge)

- https://github.com/cr0hn/dockerscan - **Herramienta para análisis de seguridad y hacking de contenedores Docker.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/cr0hn/dockerscan?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/cr0hn/dockerscan?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/cr0hn/dockerscan?style=for-the-badge)

- https://github.com/armosec/kubescape - **La primera herramienta para verificar si un entorno Kubernetes se implementa de manera segura, basándose en las guías de endurecimiento de Kubernetes definidas por NSA y CISA.**

> ![](https://img.shields.io/badge/MainLanguage-Go-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/armosec/kubescape?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/armosec/kubescape?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/armosec/kubescape?style=for-the-badge)

- https://github.com/chaitin/veinmind-tools - **Escáner de seguridad que detecta puertas traseras, archivos maliciosos, contraseñas débiles e información sensible dentro de contenedores.**

> ![](https://img.shields.io/badge/MainLanguage-Go/Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/chaitin/veinmind-tools?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/chaitin/veinmind-tools?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/chaitin/veinmind-tools?style=for-the-badge)

- https://github.com/deepfence/ThreatMapper - **Escanea vulnerabilidades y secretos filtrados en entornos de producción, identificando rutas de ataque que permiten acceso remoto.**

> ![](https://img.shields.io/badge/MainLanguage-Go-blue?style=for-the-badge) ![GitHub last commit](https://img.shields.io/github/last-commit/deepfence/ThreatMapper?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/deepfence/ThreatMapper?style=for-the-badge) ![GitHub](https://img.shields.io/github/license/deepfence/ThreatMapper?style=for-the-badge)

- https://github.com/deepfence/SecretScanner - **Escanea sistemas de archivos de contenedores y hosts en busca de claves no protegidas, tokens de API y contraseñas.**

> ![](https://img.shields.io/badge/MainLanguage-Go-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/deepfence/SecretScanner?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/deepfence/SecretScanner?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/deepfence/SecretScanner?style=for-the-badge)

- https://github.com/cyberark/KubiScan - **Herramienta para escanear permisos peligrosos en clústeres de Kubernetes.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/cyberark/KubiScan?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/cyberark/KubiScan?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/cyberark/KubiScan?style=for-the-badge)

- https://github.com/kvesta/vesta - **Kit de herramientas para el análisis y detección estática de vulnerabilidades y configuraciones de clústeres Docker/Kubernetes.**

> ![](https://img.shields.io/badge/MainLanguage-Go-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/kvesta/vesta?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/kvesta/vesta?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/kvesta/vesta?style=for-the-badge)

- https://github.com/anchore/grype - **Escáner de vulnerabilidades para imágenes de contenedor y sistemas de archivos.**

> ![](https://img.shields.io/badge/MainLanguage-Go-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/anchore/grype?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/anchore/grype?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/anchore/grype?style=for-the-badge)

#### Detección de Huellas Digitales de Servicios

- https://github.com/EdgeSecurityTeam/EHole - **Herramienta de detección de huellas digitales del sistema central para Equipos Rojos.**

> ![](https://img.shields.io/badge/MainLanguage-Go-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/EdgeSecurityTeam/EHole?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/EdgeSecurityTeam/EHole.svg?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/EdgeSecurityTeam/EHole?style=for-the-badge)

- https://github.com/opabravo/mass-bruter - **Herramienta de fuerza bruta masiva para protocolos de red y credenciales predeterminadas.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/opabravo/mass-bruter?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/opabravo/mass-bruter.svg?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/opabravo/mass-bruter?style=for-the-badge)

#### Ataque Man-in-the-Middle

- https://github.com/niloofarkheirkhah/nili - **Herramienta para escaneo de red, ataques de intermediario, ingeniería inversa de protocolos y fuzzing.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/niloofarkheirkhah/nili?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/niloofarkheirkhah/nili.svg?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/niloofarkheirkhah/nili?style=for-the-badge)

#### Frameworks

- https://github.com/m4n3dw0lf/PytheM - **Framework multiusos para pruebas de penetración de redes.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/m4n3dw0lf/PytheM?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/m4n3dw0lf/PytheM?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/m4n3dw0lf/PytheM?style=for-the-badge)

- https://github.com/FunnyWolf/Viper  - **Herramienta gráfica y modular de pruebas de penetración de redes internas.**

> ![](https://img.shields.io/badge/MainLanguage-Ruby-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/FunnyWolf/Viper?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/FunnyWolf/Viper?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/FunnyWolf/Viper?style=for-the-badge)

- https://github.com/P1-Team/AlliN  - **Herramienta utilizada principalmente para recopilación de activos y movimiento lateral en redes internas.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/P1-Team/AlliN?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/P1-Team/AlliN?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/P1-Team/AlliN?style=for-the-badge)

- https://github.com/k8gege/LadonGo  - **Framework de pruebas de penetración de redes internas para Windows, Linux y Mac.**

> ![](https://img.shields.io/badge/MainLanguage-Go-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/k8gege/LadonGo?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/k8gege/LadonGo?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/k8gege/LadonGo?style=for-the-badge)

- https://github.com/shmilylty/netspy  - **Herramienta para escanear rápidamente segmentos de red accesibles dentro de la red interna.**

> ![](https://img.shields.io/badge/MainLanguage-Go-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/shmilylty/netspy?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/shmilylty/netspy?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/shmilylty/netspy?style=for-the-badge)

- https://github.com/byt3bl33d3r/CrackMapExec  - **Herramienta multifuncional para pruebas de penetración en entornos Windows/Active Directory (navaja suiza).**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/byt3bl33d3r/CrackMapExec?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/byt3bl33d3r/CrackMapExec?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/byt3bl33d3r/CrackMapExec?style=for-the-badge)

- https://github.com/u21h2/nacs  - **Escáner de pruebas de penetración de redes internas basado en eventos.**

> ![](https://img.shields.io/badge/MainLanguage-Go-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/u21h2/nacs?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/u21h2/nacs?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/u21h2/nacs?style=for-the-badge)

- https://github.com/h4wkst3r/SCMKit  - **Kit de herramientas para atacar plataformas de gestión de código fuente como GitHub Enterprise, GitLab Enterprise, Bitbucket Server, etc.**

> ![](https://img.shields.io/badge/MainLanguage-CSharp-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/h4wkst3r/SCMKit?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/h4wkst3r/SCMKit?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/h4wkst3r/SCMKit?style=for-the-badge)

- https://github.com/lijiejie/MisConfig_HTTP_Proxy_Scanner  - **Ayuda a escanear servidores proxy inverso y proxy directo mal configurados.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/lijiejie/MisConfig_HTTP_Proxy_Scanner?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/lijiejie/MisConfig_HTTP_Proxy_Scanner?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/lijiejie/MisConfig_HTTP_Proxy_Scanner?style=for-the-badge)

- https://github.com/chainreactors/gogo  - **Motor automatizado de alta controlabilidad y extensibilidad para Equipos Rojos.**

> ![](https://img.shields.io/badge/MainLanguage-Go-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/chainreactors/gogo?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/chainreactors/gogo?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/chainreactors/gogo?style=for-the-badge)

- https://github.com/freelabz/secator  - **La navaja suiza universal para pentesters.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/freelabz/secator?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/freelabz/secator?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/freelabz/secator?style=for-the-badge)

#### Pruebas de Penetración Inalámbrica

- https://github.com/savio-code/fern-wifi-cracker - **Herramienta de auditoría inalámbrica para probar y detectar vulnerabilidades en tu propia red.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/savio-code/fern-wifi-cracker?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/savio-code/fern-wifi-cracker?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/savio-code/fern-wifi-cracker?style=for-the-badge)

- https://github.com/P0cL4bs/WiFi-Pumpkin - **Framework para ataques de punto de acceso Wi-Fi falso (Rogue AP).**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/P0cL4bs/WiFi-Pumpkin?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/P0cL4bs/WiFi-Pumpkin?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/P0cL4bs/WiFi-Pumpkin?style=for-the-badge)

- https://github.com/MisterBianco/BoopSuite - **Conjunto de herramientas Python para auditoría y pruebas de seguridad inalámbricas.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/MisterBianco/BoopSuite?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/MisterBianco/BoopSuite?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/MisterBianco/BoopSuite?style=for-the-badge)

- https://github.com/besimaltnok/PiFinger - **Herramienta que detecta rastros de WiFi Pineapple y calcula la puntuación de seguridad de redes inalámbricas.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/besimaltnok/PiFinger?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/besimaltnok/PiFinger?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/besimaltnok/PiFinger?style=for-the-badge)

- https://github.com/derv82/wifite2 - **Reescritura completa de Wifite (herramienta de ataques inalámbricos automáticos).**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/derv82/wifite2?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/derv82/wifite2?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/derv82/wifite2?style=for-the-badge)

- https://github.com/D3Ext/WEF - **Framework de explotación Wi-Fi compatible con ataques de 2.4GHz y 5GHz.**

> ![](https://img.shields.io/badge/MainLanguage-Bash-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/D3Ext/WEF?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/D3Ext/WEF?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/D3Ext/WEF?style=for-the-badge)

- https://github.com/pinecone-wifi/pinecone - **Framework de Equipo Rojo para WLAN.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/pinecone-wifi/pinecone?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/pinecone-wifi/pinecone?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/pinecone-wifi/pinecone?style=for-the-badge)


### Análisis de Paquetes de Aplicaciones Móviles

- https://github.com/dwisiswant0/apkleaks - **Herramienta para escanear archivos APK en busca de URI, endpoints, secrets, etc.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/dwisiswant0/apkleaks?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/dwisiswant0/apkleaks?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/dwisiswant0/apkleaks?style=for-the-badge)

- https://github.com/kelvinBen/AppInfoScanner - **Recopila información de archivos APK, compatible con reglas personalizadas del usuario.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/kelvinBen/AppInfoScanner?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/kelvinBen/AppInfoScanner?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/kelvinBen/AppInfoScanner?style=for-the-badge)

- https://github.com/maaaaz/androwarn - **Herramienta de análisis de código para análisis estático de aplicaciones Android maliciosas.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/maaaaz/androwarn?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/maaaaz/androwarn?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/maaaaz/androwarn?style=for-the-badge)

- https://github.com/quark-engine/quark-engine - **Sistema de análisis y puntuación de malware Android.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/quark-engine/quark-engine?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/quark-engine/quark-engine?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/quark-engine/quark-engine?style=for-the-badge)

- https://github.com/droidefense/engine - **Framework avanzado de análisis de malware Android.**

> ![](https://img.shields.io/badge/MainLanguage-Java-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/droidefense/engine?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/droidefense/engine?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/droidefense/engine?style=for-the-badge)

- https://github.com/abhi-r3v0/Adhrit - **Suite de seguridad Android que realiza reconocimiento y análisis estático de bytecode basado en el benchmark Ghera.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/abhi-r3v0/Adhrit?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/abhi-r3v0/Adhrit?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/abhi-r3v0/Adhrit?style=for-the-badge) <img alt="BlacHatUSA-arsenal-2022" src="./badges/BlackHatUSA--arsenal-2022-blue.svg">

- https://github.com/pascal-lab/Tai-e - **Framework de análisis estático Java para Android, fácil de aprender y usar.**

> ![](https://img.shields.io/badge/MainLanguage-Java-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/pascal-lab/Tai-e?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/pascal-lab/Tai-e?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/pascal-lab/Tai-e?style=for-the-badge)

- https://github.com/Cyber-Buddy/APKHunt - **Herramienta de análisis estático de aplicaciones Android basada en el framework OWASP MASVS.**

> ![](https://img.shields.io/badge/MainLanguage-Go-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/Cyber-Buddy/APKHunt?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/Cyber-Buddy/APKHunt?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/Cyber-Buddy/APKHunt?style=for-the-badge)

- https://github.com/cryptax/droidlysis - **Herramienta de pre-análisis que automatiza las tareas repetitivas al iniciar la ingeniería inversa de aplicaciones Android.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/cryptax/droidlysis?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/cryptax/droidlysis?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/cryptax/droidlysis?style=for-the-badge)

### Análisis de Binarios Ejecutables

- https://github.com/m4rco-/dorothy2 - **Framework de análisis de malware/botnet escrito en Ruby.**

> ![](https://img.shields.io/badge/MainLanguage-Ruby-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/m4rco-/dorothy2?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/m4rco-/dorothy2?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/m4rco-/dorothy2?style=for-the-badge)

- https://github.com/Tencent/HaboMalHunter  - **Herramienta para análisis automático de malware y evaluación de seguridad en entornos Linux.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/Tencent/HaboMalHunter?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/Tencent/HaboMalHunter?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/Tencent/HaboMalHunter?style=for-the-badge)

- https://github.com/KeenSecurityLab/BinAbsInspector  - **Herramienta de análisis estático para ingeniería inversa automática y escaneo de vulnerabilidades binarias.**

> ![](https://img.shields.io/badge/MainLanguage-Java-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/KeenSecurityLab/BinAbsInspector?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/KeenSecurityLab/BinAbsInspector?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/KeenSecurityLab/BinAbsInspector?style=for-the-badge)

- https://github.com/fkie-cad/cwe_checker  - **Herramienta de análisis estático para detectar clases comunes de bugs como desbordamientos de búfer en binarios.**

> ![](https://img.shields.io/badge/MainLanguage-Rust-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/fkie-cad/cwe_checker?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/fkie-cad/cwe_checker?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/fkie-cad/cwe_checker?style=for-the-badge)

- https://github.com/airbus-seclab/bincat  - **Herramienta de análisis estático binario que funciona con IDA, realizando análisis de valores y taint analysis.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/airbus-seclab/bincat?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/airbus-seclab/bincat?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/airbus-seclab/bincat?style=for-the-badge)

### Cumplimiento de Privacidad

- https://github.com/riskscanner/riskscanner - **Plataforma de escaneo de cumplimiento de privacidad multinube que utiliza el DSL de Cloud Custodian para definir reglas de escaneo.**

> ![](https://img.shields.io/badge/MainLanguage-Java-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/riskscanner/riskscanner?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/riskscanner/riskscanner?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/riskscanner/riskscanner?style=for-the-badge)

- https://github.com/momosecurity/bombus - **Plataforma de auditoría de seguridad y cumplimiento de privacidad para empresas.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/momosecurity/bombus?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/momosecurity/bombus?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/momosecurity/bombus?style=for-the-badge)

### Enumeración de Subdominios / Detección de Takeover

- https://github.com/lijiejie/subDomainsBrute - **Herramienta clásica de enumeración de subdominios por lijiejie.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/lijiejie/subDomainsBrute?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/lijiejie/subDomainsBrute?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/lijiejie/subDomainsBrute?style=for-the-badge)

- https://github.com/ring04h/wydomain - **Herramienta rápida y de alta precisión de enumeración de subdominios por ringzero.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/ring04h/wydomain?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/ring04h/wydomain?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/ring04h/wydomain?style=for-the-badge)

- https://github.com/le4f/dnsmaper - **Herramienta de enumeración de subdominios con función de mapeo de registros.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/le4f/dnsmaper?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/le4f/dnsmaper?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/le4f/dnsmaper?style=for-the-badge)

- https://github.com/TheRook/subbrute - **Spider de metaconsultas DNS compatible con API para enumerar registros DNS y subdominios.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/TheRook/subbrute?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/TheRook/subbrute?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/TheRook/subbrute?style=for-the-badge)

- https://github.com/We5ter/GSDF - **Herramienta que utiliza los registros de transparencia de certificados de Google para la enumeración de subdominios.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/We5ter/GSDF?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/We5ter/GSDF?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/We5ter/GSDF?style=for-the-badge)

- https://github.com/mandatoryprogrammer/cloudflare_enum  - **Script de enumeración de subdominios utilizando CloudFlare.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/mandatoryprogrammer/cloudflare_enum?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/mandatoryprogrammer/cloudflare_enum?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/mandatoryprogrammer/cloudflare_enum?style=for-the-badge)

- https://github.com/guelfoweb/knock - **Herramienta de escaneo de subdominios usando Knock.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/guelfoweb/knock?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/guelfoweb/knock?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/guelfoweb/knock?style=for-the-badge)

- https://github.com/exp-db/PythonPool/tree/master/Tools/DomainSeeker - **Herramienta de enumeración de subdominios en Python que integra múltiples métodos.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/exp-db/PythonPool?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/exp-db/PythonPool?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/exp-db/PythonPool?style=for-the-badge)

- https://github.com/code-scan/BroDomain - **Herramienta para explorar dominios hermanos.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/code-scan/BroDomain?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/code-scan/BroDomain?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/code-scan/BroDomain?style=for-the-badge)

- https://github.com/chuhades/dnsbrute - **Herramienta de fuerza bruta de subdominios de alta velocidad.**

> ![](https://img.shields.io/badge/MainLanguage-Go-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/chuhades/dnsbrute?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/chuhades/dnsbrute?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/chuhades/dnsbrute?style=for-the-badge)

- https://github.com/yanxiu0614/subdomain3 - **Herramienta simple y rápida de fuerza bruta de subdominios.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/yanxiu0614/subdomain3?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/yanxiu0614/subdomain3?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/yanxiu0614/subdomain3?style=for-the-badge)


- https://github.com/michenriksen/aquatone - **Herramienta potente para enumeración, visualización y detección de takeover de subdominios.**

> ![](https://img.shields.io/badge/MainLanguage-Go-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/michenriksen/aquatone?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/michenriksen/aquatone?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/michenriksen/aquatone?style=for-the-badge)

- https://github.com/evilsocket/dnssearch - **Herramienta de enumeración de subdominios.**

> ![](https://img.shields.io/badge/MainLanguage-Go-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/evilsocket/dnssearch?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/evilsocket/dnssearch?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/evilsocket/dnssearch?style=for-the-badge)

- https://github.com/reconned/domained - **Herramienta de recopilación de subdominios para bug bounty.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/reconned/domained?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/reconned/domained?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/reconned/domained?style=for-the-badge)

- https://github.com/bit4woo/Teemo - **Herramienta para recopilar nombres de dominio y direcciones de correo electrónico.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/bit4woo/Teemo?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/bit4woo/Teemo?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/bit4woo/Teemo?style=for-the-badge)

- https://github.com/laramies/theHarvester - **Herramienta para recopilar direcciones de correo electrónico y subdominios desde motores de búsqueda e información pública.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/laramies/theHarvester?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/laramies/theHarvester?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/laramies/theHarvester?style=for-the-badge)

- https://github.com/nmalcolm/Inventus - **Herramienta de recopilación de subdominios mediante crawling.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/nmalcolm/Inventus?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/nmalcolm/Inventus?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/nmalcolm/Inventus?style=for-the-badge)

- https://github.com/aboul3la/Sublist3r - **Herramienta rápida de enumeración de subdominios para pentesters.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/aboul3la/Sublist3r?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/aboul3la/Sublist3r?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/aboul3la/Sublist3r?style=for-the-badge)

- https://github.com/jonluca/Anubis - **Herramienta de enumeración de subdominios y recopilación de información.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/jonluca/Anubis?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/jonluca/Anubis?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/jonluca/Anubis?style=for-the-badge)

- https://github.com/n4xh4ck5/N4xD0rk - **Herramienta para enumerar subdominios relacionados con el dominio principal.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/n4xh4ck5/N4xD0rk?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/n4xh4ck5/N4xD0rk?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/n4xh4ck5/N4xD0rk?style=for-the-badge)

- https://github.com/infosec-au/altdns - **Herramienta de descubrimiento de subdominios mediante permutación y variación de cadenas.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/infosec-au/altdns?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/infosec-au/altdns?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/infosec-au/altdns?style=for-the-badge)

- https://github.com/FeeiCN/ESD - **Herramienta de enumeración de subdominios que usa AsyncIO y diccionario sin duplicados.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/FeeiCN/ESD?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/FeeiCN/ESD?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/FeeiCN/ESD?style=for-the-badge)

- https://github.com/UnaPibaGeek/ctfr - **Herramienta que utiliza los registros de transparencia de certificados para recopilar subdominios de sitios HTTPS.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/UnaPibaGeek/ctfr?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/UnaPibaGeek/ctfr?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/UnaPibaGeek/ctfr?style=for-the-badge)

- https://github.com/giovanifss/Dumb - **Herramienta flexible y rápida de fuerza bruta de subdominios.**

> ![](https://img.shields.io/badge/MainLanguage-Haskell-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/giovanifss/Dumb?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/giovanifss/Dumb?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/giovanifss/Dumb?style=for-the-badge)

- https://github.com/OWASP/Amass - **Herramienta integral para descubrimiento de activos y mapeo de superficie de ataque.**

> ![](https://img.shields.io/badge/MainLanguage-Go-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/OWASP/Amass?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/OWASP/Amass?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/OWASP/Amass?style=for-the-badge)

- https://github.com/Ice3man543/subfinder - **Potente herramienta de enumeración de subdominios con estructura modular, desarrollada como sucesora del proyecto Sublist3r.**

> ![](https://img.shields.io/badge/MainLanguage-Go-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/Ice3man543/subfinder?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/Ice3man543/subfinder?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/Ice3man543/subfinder?style=for-the-badge)

- https://github.com/Ice3man543/SubOver - **Herramienta potente para la detección de takeover de subdominios.**

> ![](https://img.shields.io/badge/MainLanguage-Go-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/Ice3man543/SubOver?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/Ice3man543/SubOver?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/Ice3man543/SubOver?style=for-the-badge)

- https://github.com/janniskirschner/horn3t - **Herramienta de visualización de enumeración de subdominios con capturas de pantalla.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/janniskirschner/horn3t?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/janniskirschner/horn3t?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/janniskirschner/horn3t?style=for-the-badge)

- https://github.com/yunxu1/dnsub - **Escáner de subdominios de alto paralelismo y multiplataforma escrito en Go.**

> ![](https://img.shields.io/badge/MainLanguage-Go-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/yunxu1/dnsub?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/yunxu1/dnsub?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/yunxu1/dnsub?style=for-the-badge)

- https://github.com/shmilylty/OneForAll - **El escáner de subdominios definitivo que integra múltiples escáneres de subdominios.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/shmilylty/OneForAll?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/shmilylty/OneForAll?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/shmilylty/OneForAll?style=for-the-badge)

- https://github.com/knownsec/ksubdomain - **Herramienta de fuerza bruta de subdominios sin estado y multiplataforma, capaz de 300,000 paquetes/segundo en Mac/Windows y 1.6 millones de paquetes/segundo en Linux.**

> ![](https://img.shields.io/badge/MainLanguage-Go-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/knownsec/ksubdomain?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/knownsec/ksubdomain?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/knownsec/ksubdomain?style=for-the-badge)

- https://github.com/gwen001/github-subdomains - **Herramienta para buscar subdominios en GitHub.**

> ![](https://img.shields.io/badge/MainLanguage-Go-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/gwen001/github-subdomains?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/gwen001/github-subdomains?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/gwen001/github-subdomains?style=for-the-badge)

- https://github.com/bit4woo/domain_hunter_pro - **Herramienta de caza de dominios con gestión de objetivos, recopilación automática de información e integración con Burp.**

> ![](https://img.shields.io/badge/MainLanguage-Java-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/bit4woo/domain_hunter_pro?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/bit4woo/domain_hunter_pro?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/bit4woo/domain_hunter_pro?style=for-the-badge)

- https://github.com/m4ll0k/takeover - **Escáner de vulnerabilidades de takeover de subdominios.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/m4ll0k/takeover?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/m4ll0k/takeover?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/m4ll0k/takeover?style=for-the-badge)

- https://github.com/v4d1/Dome - **Herramienta que combina escaneo activo/pasivo para recopilar subdominios y detectar puertos abiertos.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/v4d1/Dome?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/v4d1/Dome?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/v4d1/Dome?style=for-the-badge)

- https://github.com/cramppet/regulator - **Herramienta de enumeración de subdominios automatizada mediante aprendizaje de expresiones regulares para descubrimiento de DNS.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/cramppet/regulator?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/cramppet/regulator?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/cramppet/regulator?style=for-the-badge)

- https://github.com/hadriansecurity/subwiz - **Herramienta ligera de descubrimiento de subdominios con entrenamiento propio utilizando modelo GPT.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/hadriansecurity/subwiz?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/hadriansecurity/subwiz?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/hadriansecurity/subwiz?style=for-the-badge)

### Vulnerabilidades de Inyección SQL en Bases de Datos / Pruebas de Ataque por Fuerza Bruta

- https://github.com/0xbug/SQLiScanner - **Escáner de vulnerabilidades de inyección SQL que utiliza SQLMap y Charles.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/0xbug/SQLiScanner?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/0xbug/SQLiScanner?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/0xbug/SQLiScanner?style=for-the-badge)

- https://github.com/stamparm/DSSS - **Escáner de vulnerabilidades SQLi escrito en 99 líneas.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/stamparm/DSSS?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/stamparm/DSSS?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/stamparm/DSSS?style=for-the-badge)

- https://github.com/youngyangyang04/NoSQLAttack  - **Escáner de vulnerabilidades SQLi para MongoDB.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/youngyangyang04/NoSQLAttack?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/youngyangyang04/NoSQLAttack?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/youngyangyang04/NoSQLAttack?style=for-the-badge)

- https://github.com/Neohapsis/bbqsql - **Escáner de vulnerabilidades de inyección SQL ciega.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/Neohapsis/bbqsql?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/Neohapsis/bbqsql?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/Neohapsis/bbqsql?style=for-the-badge)

- https://github.com/NetSPI/PowerUpSQL - **Escáner de vulnerabilidades SQLi que utiliza scripts de PowerShell.**

> ![](https://img.shields.io/badge/MainLanguage-PowerShell-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/NetSPI/PowerUpSQL?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/NetSPI/PowerUpSQL?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/NetSPI/PowerUpSQL?style=for-the-badge)

- https://github.com/WhitewidowScanner/whitewidow - **Otro escáner de vulnerabilidades SQL.**

> ![](https://img.shields.io/badge/MainLanguage-Ruby-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/WhitewidowScanner/whitewidow?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/WhitewidowScanner/whitewidow?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/WhitewidowScanner/whitewidow?style=for-the-badge)

- https://github.com/stampery/mongoaudit - **Herramienta potente para auditoría y pruebas de penetración de MongoDB.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/stampery/mongoaudit?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/stampery/mongoaudit?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/stampery/mongoaudit?style=for-the-badge)

- https://github.com/torque59/Nosql-Exploitation-Framework - **Framework Python para escaneo y explotación de NoSQL.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/torque59/Nosql-Exploitation-Framework?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/torque59/Nosql-Exploitation-Framework?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/torque59/Nosql-Exploitation-Framework?style=for-the-badge)

- https://github.com/missDronio/blindy - **Script simple para fuerza bruta automática de inyección SQL ciega en MySQL.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/missDronio/blindy?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/missDronio/blindy?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/missDronio/blindy?style=for-the-badge)

- https://github.com/fengxuangit/Fox-scan - **Herramienta de pruebas de vulnerabilidades basada en SQLMAP, compatible con modos activo y pasivo.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/fengxuangit/Fox-scan?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/fengxuangit/Fox-scan?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/fengxuangit/Fox-scan?style=for-the-badge)

- https://github.com/JohnTroony/Blisqy - **Herramienta para explotar inyección SQL ciega basada en tiempo en cabeceras HTTP (para MySQL/MariaDB).**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/JohnTroony/Blisqy?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/JohnTroony/Blisqy?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/JohnTroony/Blisqy?style=for-the-badge)

- https://github.com/ron190/jsql-injection - **Aplicación ligera para obtener información de bases de datos desde servidores remotos.**

> ![](https://img.shields.io/badge/MainLanguage-Java-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/ron190/jsql-injection?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/ron190/jsql-injection?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/ron190/jsql-injection?style=for-the-badge)

- https://github.com/Hadesy2k/sqliv - **Escáner masivo de vulnerabilidades de inyección SQL.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/Hadesy2k/sqliv?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/Hadesy2k/sqliv?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/Hadesy2k/sqliv?style=for-the-badge)

- https://github.com/s0md3v/sqlmate - **Herramienta frontal que complementa a SQLmap.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/s0md3v/sqlmate?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/s0md3v/sqlmate?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/s0md3v/sqlmate?style=for-the-badge)

- https://github.com/m8r0wn/enumdb  - **Herramienta de apoyo para fuerza bruta y post-explotación de MySQL y MSSQL.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/m8r0wn/enumdb?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/m8r0wn/enumdb?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/m8r0wn/enumdb?style=for-the-badge)

- https://github.com/tariqhawis/injectbot  - **Herramienta web fácil de usar para escaneo y explotación de inyección SQL.**

> ![](https://img.shields.io/badge/MainLanguage-PHP-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/tariqhawis/injectbot?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/tariqhawis/injectbot?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/tariqhawis/injectbot?style=for-the-badge)

### Enumeración de Nombres de Usuario/Contraseñas Débiles para Web

- https://github.com/lijiejie/htpwdScan  - **Herramienta de escaneo de contraseñas débiles HTTP escrita en Python.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/lijiejie/htpwdScan?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/lijiejie/htpwdScan?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/lijiejie/htpwdScan?style=for-the-badge)

- https://github.com/netxfly/crack_ssh - **Herramienta de fuerza bruta para contraseñas débiles de SSH, Redis, MongoDB, etc.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/netxfly/crack_ssh?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/netxfly/crack_ssh?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/netxfly/crack_ssh?style=for-the-badge)

- https://github.com/shengqi158/weak_password_detect - **Herramienta de detección de contraseñas débiles HTTP multihilo.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/shengqi158/weak_password_detect?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/shengqi158/weak_password_detect?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/shengqi158/weak_password_detect?style=for-the-badge)

- https://github.com/s0md3v/Blazy - **Herramienta moderna de fuerza bruta de inicio de sesión que también puede detectar CSRF, Clickjacking, Cloudflare y WAF.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/s0md3v/Blazy?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/s0md3v/Blazy?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/s0md3v/Blazy?style=for-the-badge)

- https://github.com/MooseDojo/myBFF - **Framework de fuerza bruta para aplicaciones web compatible con Citrix Gateway, CiscoVPN, etc.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/MooseDojo/myBFF?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/MooseDojo/myBFF?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/MooseDojo/myBFF?style=for-the-badge)

- https://github.com/TideSec/web_pwd_common_crack - **Script universal de descifrado de contraseñas débiles capaz de detección por lotes de paneles de administración.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/TideSec/web_pwd_common_crack?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/TideSec/web_pwd_common_crack?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/TideSec/web_pwd_common_crack?style=for-the-badge)

### Auditoría Automática de Hardware IoT

- https://github.com/rapid7/IoTSeeker - **Herramienta para escanear dispositivos IoT con contraseñas débiles predeterminadas.**

> ![](https://img.shields.io/badge/MainLanguage-Perl-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/rapid7/IoTSeeker?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/rapid7/IoTSeeker?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/rapid7/IoTSeeker?style=for-the-badge)

- https://github.com/shodan-labs/iotdb - **Herramienta para escanear dispositivos IoT utilizando nmap.**

> ![](https://img.shields.io/badge/MainLanguage-XML-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/shodan-labs/iotdb?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/shodan-labs/iotdb?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/shodan-labs/iotdb?style=for-the-badge)

- https://github.com/googleinurl/RouterHunterBR - **Herramienta de verificación de vulnerabilidades para dispositivos y routers conectados a Internet.**

> ![](https://img.shields.io/badge/MainLanguage-PHP-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/googleinurl/RouterHunterBR?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/googleinurl/RouterHunterBR?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/googleinurl/RouterHunterBR?style=for-the-badge)

- https://github.com/scu-igroup/telnet-scanner - **Escáner de enumeración de contraseñas para servicios Telnet.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/scu-igroup/telnet-scanner?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/scu-igroup/telnet-scanner?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/scu-igroup/telnet-scanner?style=for-the-badge)

- https://github.com/viraintel/OWASP-Nettacker - **Escáner automatizado de vulnerabilidades de red útil para recopilación de información de dispositivos IoT y pruebas de penetración.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/viraintel/OWASP-Nettacker?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/viraintel/OWASP-Nettacker?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/viraintel/OWASP-Nettacker?style=for-the-badge)

- https://github.com/threat9/routersploit - **Framework de explotación para dispositivos embebidos como routers.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/threat9/routersploit?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/threat9/routersploit?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/threat9/routersploit?style=for-the-badge)

- https://github.com/w3h/icsmaster/tree/master/nse - **Conjunto herramientas de enumeración para Sistemas de Control Industrial (ICS).**

> ![](https://img.shields.io/badge/MainLanguage-NSE-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/w3h/icsmaster?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/w3h/icsmaster?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/w3h/icsmaster?style=for-the-badge)

- https://github.com/firmianay/firmeye - **Plugin para IDA que ayuda en la búsqueda de vulnerabilidades mediante el rastreo de parámetros de funciones sensibles.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/firmianay/firmeye?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/firmianay/firmeye?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/firmianay/firmeye?style=for-the-badge)

- https://github.com/bahaabdelwahed/st - **Herramienta de seguridad avanzada que examina y detecta amenazas ocultas en protocolos complejos utilizados por dispositivos IoT.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/bahaabdelwahed/st?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/bahaabdelwahed/st?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/bahaabdelwahed/st?style=for-the-badge)

- https://github.com/vulmon/Vulmap - **Herramienta de escaneo de vulnerabilidades locales para Windows/Linux.**

> ![](https://img.shields.io/badge/MainLanguage-PowerShell-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/vulmon/Vulmap?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/vulmon/Vulmap?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/vulmon/Vulmap?style=for-the-badge)

- https://github.com/0x4D31/salt-scanner - **Escáner de vulnerabilidades Linux basado en Salt Open y vulners audit API, con soporte para notificaciones Slack e integración JIRA.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/0x4D31/salt-scanner?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/0x4D31/salt-scanner?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/0x4D31/salt-scanner?style=for-the-badge)

### Detección de Múltiples Tipos de Cross-Site Scripting (XSS)

- https://github.com/0x584A/fuzzXssPHP - **Escáner simple de XSS reflejado compatible con GET/POST.**

> ![](https://img.shields.io/badge/MainLanguage-PHP-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/0x584A/fuzzXssPHP?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/0x584A/fuzzXssPHP?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/0x584A/fuzzXssPHP?style=for-the-badge)

- https://github.com/chuhades/xss_scan - **Escáner de XSS reflejado.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/chuhades/xss_scan?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/chuhades/xss_scan?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/chuhades/xss_scan?style=for-the-badge)

- https://github.com/BlackHole1/autoFindXssAndCsrf - **Plugin de navegador que verifica automáticamente vulnerabilidades XSS y CSRF en páginas.**

> ![](https://img.shields.io/badge/MainLanguage-JavaScript-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/BlackHole1/autoFindXssAndCsrf?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/BlackHole1/autoFindXssAndCsrf?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/BlackHole1/autoFindXssAndCsrf?style=for-the-badge)

- https://github.com/shogunlab/shuriken - **Herramienta CLI de XSS que prueba múltiples payloads XSS.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/shogunlab/shuriken?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/shogunlab/shuriken?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/shogunlab/shuriken?style=for-the-badge)

- https://github.com/s0md3v/XSStrike - **Herramienta capaz de fuzzing y fuerza bruta de parámetros XSS, detección y evasión de WAF.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/s0md3v/XSStrike?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/s0md3v/XSStrike?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/s0md3v/XSStrike?style=for-the-badge)

- https://github.com/stamparm/DSXS - **Escáner de vulnerabilidades de Cross-Site Scripting (XSS) compatible con parámetros GET/POST (menos de 100 líneas).**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/stamparm/DSXS?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/stamparm/DSXS?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/stamparm/DSXS?style=for-the-badge)

- https://github.com/fcavallarin/domdig - **Escáner de XSS basado en DOM para Single Page Applications.**

> ![](https://img.shields.io/badge/MainLanguage-Node.js-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/fcavallarin/domdig?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/fcavallarin/domdig?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/fcavallarin/domdig?style=for-the-badge)

- https://github.com/lwzSoviet/NoXss - **Escáner rápido de XSS reflejado y basado en DOM que utiliza PhantomJS.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/lwzSoviet/NoXss?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/lwzSoviet/NoXss?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/lwzSoviet/NoXss?style=for-the-badge)

- https://github.com/pwn0sec/PwnXSS - **Potente escáner de XSS escrito en Python 3.7.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/pwn0sec/PwnXSS?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/pwn0sec/PwnXSS?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/pwn0sec/PwnXSS?style=for-the-badge)

- https://github.com/hahwul/dalfox - **Herramienta escrita en Go capaz de análisis de parámetros y escaneo de XSS.**

> ![](https://img.shields.io/badge/MainLanguage-Go-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/hahwul/dalfox?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/hahwul/dalfox?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/hahwul/dalfox?style=for-the-badge)

---

### Escaneo de Filtración de Información Confidencial Empresarial

- https://github.com/x0day/Multisearch-v2 - **Herramienta de recopilación de activos empresariales utilizando motores de búsqueda.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/x0day/Multisearch-v2?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/x0day/Multisearch-v2?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/x0day/Multisearch-v2?style=for-the-badge)

- https://github.com/Ekultek/Zeus-Scanner - **Herramienta de búsqueda avanzada con Dork de IP/URL, compatible con sqlmap y nmap.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/Ekultek/Zeus-Scanner?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/Ekultek/Zeus-Scanner?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/Ekultek/Zeus-Scanner?style=for-the-badge)

- https://github.com/metac0rtex/GitHarvester - **Herramienta para recopilar información desde GitHub.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/metac0rtex/GitHarvester?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/metac0rtex/GitHarvester?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/metac0rtex/GitHarvester?style=for-the-badge)

- https://github.com/repoog/GitPrey - **Herramienta para buscar archivos confidenciales y contenidos en GitHub.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/repoog/GitPrey?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/repoog/GitPrey?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/repoog/GitPrey?style=for-the-badge)

- https://github.com/0xbug/Hawkeye - **Herramienta de escaneo de filtraciones en GitHub empresarial.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/0xbug/Hawkeye?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/0xbug/Hawkeye?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/0xbug/Hawkeye?style=for-the-badge)

- https://github.com/UnkL4b/GitMiner - **Herramienta de automatización de búsquedas en GitHub y asistencia de búsqueda avanzada.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/UnkL4b/GitMiner?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/UnkL4b/GitMiner?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/UnkL4b/GitMiner?style=for-the-badge)

- https://github.com/dxa4481/truffleHog - **Herramienta para detectar cadenas de alta entropía (información secreta, etc.) en repositorios Git.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/dxa4481/truffleHog?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/dxa4481/truffleHog?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/dxa4481/truffleHog?style=for-the-badge)

- https://github.com/1N3/Goohak - **Herramienta que ejecuta automáticamente consultas de hacking con Google contra un dominio objetivo.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/1N3/Goohak?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/1N3/Goohak?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/1N3/Goohak?style=for-the-badge)

- https://github.com/UKHomeOffice/repo-security-scanner - **Herramienta CLI para detectar claves privadas y contraseñas comprometidas accidentalmente.**

> ![](https://img.shields.io/badge/MainLanguage-Go-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/UKHomeOffice/repo-security-scanner?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/UKHomeOffice/repo-security-scanner?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/UKHomeOffice/repo-security-scanner?style=for-the-badge)

- https://github.com/FeeiCN/GSIL - **Herramienta de escaneo de filtración de información confidencial en GitHub.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/FeeiCN/GSIL?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/FeeiCN/GSIL?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/FeeiCN/GSIL?style=for-the-badge)

- https://github.com/MiSecurity/x-patrol - **Herramienta de patrulla de filtraciones en GitHub.**

> ![](https://img.shields.io/badge/MainLanguage-Go-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/MiSecurity/x-patrol?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/MiSecurity/x-patrol?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/MiSecurity/x-patrol?style=for-the-badge)

- https://github.com/anshumanbh/git-all-secrets - **Herramienta que utiliza múltiples herramientas OSS para detectar todos los secretos Git.**

> ![](https://img.shields.io/badge/MainLanguage-Go-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/anshumanbh/git-all-secrets?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/anshumanbh/git-all-secrets?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/anshumanbh/git-all-secrets?style=for-the-badge)

- https://github.com/VKSRC/Github-Monitor - **Herramienta de monitoreo de filtración de información confidencial en GitHub por VIPKid SRC.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/FeeiCN/GSIL?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/FeeiCN/GSIL?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/FeeiCN/GSIL?style=for-the-badge)

- https://github.com/eth0izzle/shhgit - **Herramienta de monitoreo para detectar secretos y archivos confidenciales en todo GitHub, compatible con Docker y Web.**

> ![](https://img.shields.io/badge/MainLanguage-Go-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/eth0izzle/shhgit?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/eth0izzle/shhgit?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/eth0izzle/shhgit?style=for-the-badge)

- https://github.com/SAP/credential-digger - **Herramienta que filtra y detecta credenciales codificadas en GitHub usando modelos de aprendizaje automático.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/SAP/credential-digger?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/SAP/credential-digger?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/SAP/credential-digger?style=for-the-badge)

- https://github.com/sdushantha/dora - **Herramienta que detecta claves API públicas usando expresiones regulares y proporciona métodos de explotación para algunas claves.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/sdushantha/dora?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/sdushantha/dora?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/sdushantha/dora?style=for-the-badge)

### Detección de Scripts Maliciosos

- https://github.com/he1m4n6a/findWebshell  - **Herramienta simple de detección de webshells.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/he1m4n6a/findWebshell?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/he1m4n6a/findWebshell?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/he1m4n6a/findWebshell?style=for-the-badge)

- https://github.com/nbs-system/php-malware-finder - **Herramienta para detectar archivos PHP potencialmente peligrosos.**

> ![](https://img.shields.io/badge/MainLanguage-PHP-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/nbs-system/php-malware-finder?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/nbs-system/php-malware-finder?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/nbs-system/php-malware-finder?style=for-the-badge)

- https://github.com/emposha/PHP-Shell-Detector - **Herramienta para ayudar a descubrir e identificar shells PHP/Perl/Asp/Aspx.**

> ![](https://img.shields.io/badge/MainLanguage-PHP-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/emposha/PHP-Shell-Detector?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/emposha/PHP-Shell-Detector?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/emposha/PHP-Shell-Detector?style=for-the-badge)

- https://github.com/erevus-cn/scan_webshell - **Herramienta simple de detección de webshells.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/erevus-cn/scan_webshell?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/erevus-cn/scan_webshell?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/erevus-cn/scan_webshell?style=for-the-badge)

- https://github.com/emposha/Shell-Detector - **Aplicación para descubrir e identificar shells PHP/Perl/Asp/Aspx.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/emposha/Shell-Detector?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/emposha/Shell-Detector?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/emposha/Shell-Detector?style=for-the-badge)

### Diagnóstico de Vulnerabilidades de Middleware

- https://github.com/ring04h/wyportmap - **Herramienta de escaneo de puertos objetivo + reconocimiento de huellas digitales de servicios del sistema.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/ring04h/wyportmap?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/ring04h/wyportmap?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/ring04h/wyportmap?style=for-the-badge)

- https://github.com/ring04h/weakfilescan - **Herramienta de detección de filtración de información confidencial dinámica y multihilo.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/ring04h/weakfilescan?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/ring04h/weakfilescan?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/ring04h/weakfilescan?style=for-the-badge)

- https://github.com/EnableSecurity/wafw00f - **Herramienta de identificación y huella digital de Firewall de Aplicaciones Web (WAF).**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/EnableSecurity/wafw00f?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/EnableSecurity/wafw00f?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/EnableSecurity/wafw00f?style=for-the-badge)

- https://github.com/rbsec/sslscan - **Herramienta para descubrir cifrados disponibles en servicios SSL/TLS.**

> ![](https://img.shields.io/badge/MainLanguage-C-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/rbsec/sslscan?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/rbsec/sslscan?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/rbsec/sslscan?style=for-the-badge)

- https://github.com/TideSec/TideFinger - **Herramienta de identificación de huellas digitales Web con diversas bases de datos y métodos de detección.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/TideSec/TideFinger?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/TideSec/TideFinger?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/TideSec/TideFinger?style=for-the-badge)

- https://github.com/TideSec/FuzzScanner - **Plataforma de recopilación de información Web multifuncional y fácil de desplegar.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/TideSec/FuzzScanner?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/TideSec/FuzzScanner?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/TideSec/FuzzScanner?style=for-the-badge)

- https://github.com/urbanadventurer/whatweb - **Herramienta de recopilación de huellas digitales tecnológicas de sitios web.**

> ![](https://img.shields.io/badge/MainLanguage-Ruby-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/urbanadventurer/whatweb?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/urbanadventurer/whatweb?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/urbanadventurer/whatweb?style=for-the-badge)

- https://github.com/tanjiti/FingerPrint - **Herramienta de recopilación de huellas digitales de sitios web (escrita en Perl).**

> ![](https://img.shields.io/badge/MainLanguage-Perl-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/tanjiti/FingerPrint?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/tanjiti/FingerPrint?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/tanjiti/FingerPrint?style=for-the-badge)

- https://github.com/nanshihui/Scan-T - **Araña Python multifuncional con búsqueda de huellas digitales de red, entre otras funciones.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/nanshihui/Scan-T?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/nanshihui/Scan-T?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/nanshihui/Scan-T?style=for-the-badge)

- https://github.com/OffensivePython/Nscan - **Escáner rápido de toda Internet.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/OffensivePython/Nscan?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/OffensivePython/Nscan?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/OffensivePython/Nscan?style=for-the-badge)

- https://github.com/ywolf/F-NAScan - **Script de recopilación de activos de red.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/ywolf/F-NAScan?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/ywolf/F-NAScan?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/ywolf/F-NAScan?style=for-the-badge)

- https://github.com/maurosoria/dirsearch - **Escáner de rutas web.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/maurosoria/dirsearch?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/maurosoria/dirsearch?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/maurosoria/dirsearch?style=for-the-badge)

- https://github.com/x0day/bannerscan - **Herramienta para escanear banners y rutas en rangos de segmento C.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/x0day/bannerscan?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/x0day/bannerscan?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/x0day/bannerscan?style=for-the-badge)

- https://github.com/RASSec/RASscan - **Escáner de servicios de puertos para redes internas.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/RASSec/RASscan?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/RASSec/RASscan?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/RASSec/RASscan?style=for-the-badge)

- https://github.com/3xp10it/bypass_waf - **Herramienta automática de fuzzing para evasión de WAF.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/3xp10it/bypass_waf?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/3xp10it/bypass_waf?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/3xp10it/bypass_waf?style=for-the-badge)

- https://github.com/3xp10it/xcdn - **Herramienta para encontrar la dirección IP real detrás de un CDN.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/3xp10it/xcdn?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/3xp10it/xcdn?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/3xp10it/xcdn?style=for-the-badge)

- https://github.com/Xyntax/BingC - **Herramienta multihilo y compatible con API que utiliza el motor de búsqueda Bing para consultas de lado C.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/Xyntax/BingC?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/Xyntax/BingC?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/Xyntax/BingC?style=for-the-badge)

- https://github.com/Xyntax/DirBrute - **Herramienta de enumeración de directorios web multihilo.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/Xyntax/DirBrute?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/Xyntax/DirBrute?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/Xyntax/DirBrute?style=for-the-badge)

- https://github.com/zer0h/httpscan - **Herramienta para rastrear rangos IP/CIDR y detectar servicios HTTP.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/zer0h/httpscan?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/zer0h/httpscan?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/zer0h/httpscan?style=for-the-badge)

- https://github.com/lietdai/doom  - **Herramienta distribuida de escaneo de vulnerabilidades de puertos IP basada en thorn.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/lietdai/doom?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/lietdai/doom?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/lietdai/doom?style=for-the-badge)

- https://github.com/chichou/grab.js  - **Herramienta de captura de banners TCP que obtiene banners de más protocolos que zgrab.**

> ![](https://img.shields.io/badge/MainLanguage-Node.js-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/chichou/grab.js?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/chichou/grab.js?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/chichou/grab.js?style=for-the-badge)

- https://github.com/Nitr4x/whichCDN - **Detecta si un sitio web específico está protegido por CDN.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/Nitr4x/whichCDN?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/Nitr4x/whichCDN?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/Nitr4x/whichCDN?style=for-the-badge)

- https://github.com/secfree/bcrpscan - **Escáner de rutas web basado en resultados de rastreador.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/secfree/bcrpscan?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/secfree/bcrpscan?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/secfree/bcrpscan?style=for-the-badge)

- https://github.com/mozilla/ssh_scan - **Prototipo de escáner de configuración y políticas SSH.**

> ![](https://img.shields.io/badge/MainLanguage-Ruby-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/mozilla/ssh_scan?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/mozilla/ssh_scan?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/mozilla/ssh_scan?style=for-the-badge)

- https://github.com/18F/domain-scan - **Escanea dominios en busca de configuración HTTPS y otros datos diversos.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/18F/domain-scan?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/18F/domain-scan?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/18F/domain-scan?style=for-the-badge)

- https://github.com/ggusoft/inforfinder - **Herramienta de recopilación de información y huella digital para cualquier dominio apuntando a un servidor.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/ggusoft/inforfinder?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/ggusoft/inforfinder?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/ggusoft/inforfinder?style=for-the-badge)

- https://github.com/boy-hack/gwhatweb - **Herramienta de huella digital de CMS.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/boy-hack/gwhatweb?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/boy-hack/gwhatweb?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/boy-hack/gwhatweb?style=for-the-badge)

- https://github.com/Mosuan/FileScan - **Escáner de archivos confidenciales.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/Mosuan/FileScan?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/Mosuan/FileScan?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/Mosuan/FileScan?style=for-the-badge)

- https://github.com/Xyntax/FileSensor - **Herramienta de detección dinámica de archivos basada en rastreador.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/Xyntax/FileSensor?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/Xyntax/FileSensor?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/Xyntax/FileSensor?style=for-the-badge)

- https://github.com/deibit/cansina - **Herramienta de exploración de contenido web.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/deibit/cansina?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/deibit/cansina?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/deibit/cansina?style=for-the-badge)

- https://github.com/mozilla/cipherscan - **Forma sencilla de verificar los cifrados SSL que soporta un objetivo.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/mozilla/cipherscan?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/mozilla/cipherscan?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/mozilla/cipherscan?style=for-the-badge)

- https://github.com/xmendez/wfuzz - **Escáner de marcos de aplicación web y contenido web.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/xmendez/wfuzz?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/xmendez/wfuzz?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/xmendez/wfuzz?style=for-the-badge)

- https://github.com/s0md3v/Breacher - **Buscador avanzado de paneles de administración multihilo (escrito en Python).**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/s0md3v/Breacher?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/s0md3v/Breacher?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/s0md3v/Breacher?style=for-the-badge)

- https://github.com/ztgrace/changeme - **Escáner de credenciales predeterminadas.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/ztgrace/changeme?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/ztgrace/changeme?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/ztgrace/changeme?style=for-the-badge)

- https://github.com/medbenali/CyberScan - **Herramienta de pruebas de penetración de código abierto: análisis de paquetes, decodificación, escaneo de puertos, ping, geolocalización de IP.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/medbenali/CyberScan?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/medbenali/CyberScan?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/medbenali/CyberScan?style=for-the-badge)

- https://github.com/m0nad/HellRaiser - **Escanea con nmap y asocia CPE descubiertos con cve-search para enumerar vulnerabilidades.**

> ![](https://img.shields.io/badge/MainLanguage-Ruby-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/m0nad/HellRaiser?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/m0nad/HellRaiser?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/m0nad/HellRaiser?style=for-the-badge)

- https://github.com/scipag/vulscan - **Escaneo avanzado de vulnerabilidades mediante Nmap NSE.**

> ![](https://img.shields.io/badge/MainLanguage-NSE-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/scipag/vulscan?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/scipag/vulscan?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/scipag/vulscan?style=for-the-badge)

- https://github.com/jekyc/wig - **Herramienta de recopilación de información de aplicaciones web.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/jekyc/wig?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/jekyc/wig?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/jekyc/wig?style=for-the-badge)

- https://github.com/eldraco/domain_analyzer - **Analiza la seguridad del dominio y descubre tanta información como sea posible.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/eldraco/domain_analyzer?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/eldraco/domain_analyzer?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/eldraco/domain_analyzer?style=for-the-badge)

- https://github.com/cloudtracer/paskto - **Escáner pasivo de directorios y rastreador web basado en la base de datos de Nikto.**

> ![](https://img.shields.io/badge/MainLanguage-Node.js-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/cloudtracer/paskto?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/cloudtracer/paskto?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/cloudtracer/paskto?style=for-the-badge)

- https://github.com/zerokeeper/WebEye - **Herramienta de huella digital de servicios web y WAF.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/zerokeeper/WebEye?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/zerokeeper/WebEye?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/zerokeeper/WebEye?style=for-the-badge)

- https://github.com/m3liot/shcheck - **Herramienta que simplemente verifica las cabeceras de seguridad del sitio web objetivo.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/m3liot/shcheck?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/m3liot/shcheck?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/m3liot/shcheck?style=for-the-badge)

- https://github.com/aipengjie/sensitivefilescan - **Escáner rápido y excelente de archivos confidenciales.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/aipengjie/sensitivefilescan?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/aipengjie/sensitivefilescan?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/aipengjie/sensitivefilescan?style=for-the-badge)

- https://github.com/fnk0c/cangibrina - **Buscador de dashboards (paneles de administración) rápido y potente.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/aipengjie/sensitivefilescan?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/fnk0c/cangibrina?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/fnk0c/cangibrina?style=for-the-badge)

- https://github.com/n4xh4ck5/CMSsc4n - **Herramienta para identificar si un dominio es CMS como WordPress, Moodle, Joomla, etc.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/n4xh4ck5/CMSsc4n?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/n4xh4ck5/CMSsc4n?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/n4xh4ck5/CMSsc4n?style=for-the-badge)

- https://github.com/Ekultek/WhatWaf - **Herramienta para detección y evasión de firewalls de aplicación web y sistemas de protección.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/Ekultek/WhatWaf?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/Ekultek/WhatWaf?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/Ekultek/WhatWaf?style=for-the-badge)

- https://github.com/dzonerzy/goWAPT - **Herramienta de pruebas de penetración y fuzzing de aplicaciones web escrita en Go.**

> ![](https://img.shields.io/badge/MainLanguage-Go-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/dzonerzy/goWAPT?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/dzonerzy/goWAPT?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/dzonerzy/goWAPT?style=for-the-badge)

- https://github.com/blackye/webdirdig - **Escáner de archivos confidenciales.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/blackye/webdirdig?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/blackye/webdirdig?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/blackye/webdirdig?style=for-the-badge)

- https://github.com/boy-hack/w8fuckcdn - **Herramienta que escanea toda la red para obtener la dirección IP real de un sitio web.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/boy-hack/w8fuckcdn?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/boy-hack/w8fuckcdn?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/boy-hack/w8fuckcdn?style=for-the-badge)

- https://github.com/boy-hack/w11scan - **Plataforma distribuida de identificación de huellas digitales web.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/boy-hack/w11scan?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/boy-hack/w11scan?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/boy-hack/w11scan?style=for-the-badge)

- https://github.com/Nekmo/dirhunt - **Herramienta para descubrir directorios web sin fuerza bruta.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/Nekmo/dirhunt?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/Nekmo/dirhunt?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/Nekmo/dirhunt?style=for-the-badge)

- https://github.com/H4ckForJob/dirmap - **Escáner avanzado de directorios web más potente que DirBuster, Dirsearch, cansina y Yu Jian.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/H4ckForJob/dirmap?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/H4ckForJob/dirmap?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/H4ckForJob/dirmap?style=for-the-badge)

- https://github.com/s0md3v/Photon - **Rastreador muy rápido: extrae URLs, correos electrónicos, archivos, cuentas web y mucho más.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/s0md3v/Photon?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/s0md3v/Photon?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/s0md3v/Photon?style=for-the-badge)

- https://github.com/1N3/BlackWidow - **Recopilación OSINT y fuzzing de vulnerabilidades OWASP en sitios web objetivo.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/1N3/BlackWidow?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/1N3/BlackWidow?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/1N3/BlackWidow?style=for-the-badge)

- https://github.com/saeeddhqan/Maryam - **Framework modular de OSINT y huella digital web basado en Recon-ng.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/saeeddhqan/Maryam?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/saeeddhqan/Maryam?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/saeeddhqan/Maryam?style=for-the-badge)

- https://github.com/lcatro/network_backdoor_scanner - **Escáner de red interna tipo meterpreter.**

> ![](https://img.shields.io/badge/MainLanguage-C++-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/lcatro/network_backdoor_scanner?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/lcatro/network_backdoor_scanner?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/lcatro/network_backdoor_scanner?style=for-the-badge)

- https://github.com/Tib3rius/AutoRecon - **Herramienta de reconocimiento de red multihilo para enumeración automática de servicios.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/Tib3rius/AutoRecon?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/Tib3rius/AutoRecon?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/Tib3rius/AutoRecon?style=for-the-badge)

- https://github.com/sowish/LNScan  - **Escáner de red local basado en BBScan via lijiejie.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/sowish/LNScan?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/sowish/LNScan?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/sowish/LNScan?style=for-the-badge)

- https://github.com/shadow1ng/fscan  - **Herramienta de escaneo integrada para intranets: realiza escaneo automático y completo.**

> ![](https://img.shields.io/badge/MainLanguage-Go-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/shadow1ng/fscan?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/shadow1ng/fscan?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/shadow1ng/fscan?style=for-the-badge)

- https://github.com/b1gcat/DarkEye  - **Escaneo de puertos y detección de hosts vivos.**

> ![](https://img.shields.io/badge/MainLanguage-Go-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/b1gcat/DarkEye?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/b1gcat/DarkEye?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/b1gcat/DarkEye?style=for-the-badge)

- https://github.com/v-byte-cpu/sx  - **Escáner de red 30 veces más rápido que nmap.**

> ![](https://img.shields.io/badge/MainLanguage-Go-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/v-byte-cpu/sx?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/v-byte-cpu/sx?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/v-byte-cpu/sx?style=for-the-badge)

- https://github.com/nullt3r/jfscan  - **Escaneo de puertos ultrarrápido y descubrimiento de servicios con Masscan y Nmap.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/nullt3r/jfscan?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/nullt3r/jfscan?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/nullt3r/jfscan?style=for-the-badge)

- https://github.com/lcvvvv/kscan  - **Escaneo de puertos, detección de protocolos (más de 1200), huellas digitales (más de 10,000), fuerza bruta.**

> ![](https://img.shields.io/badge/MainLanguage-Go-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/lcvvvv/kscan?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/lcvvvv/kscan?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/lcvvvv/kscan?style=for-the-badge)

- https://github.com/OJ/gobuster - **Herramienta de fuerza bruta para directorios/archivos, DNS y VHost escrita en Go.**

> ![](https://img.shields.io/badge/MainLanguage-Go-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/OJ/gobuster?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/OJ/gobuster?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/OJ/gobuster?style=for-the-badge)

### Escáneres de Categorías de Vulnerabilidades Especiales para Web

- https://github.com/1N3/XSSTracer  - **Pequeño script Python para verificar Cross-Site Tracing, Clickjacking, etc.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/1N3/XSSTracer?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/1N3/XSSTracer?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/1N3/XSSTracer?style=for-the-badge)

- https://github.com/0xHJK/dumpall - **Exploit de filtración de información de `.git`, `.svn`, `.DS_Store`.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/0xHJK/dumpall?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/0xHJK/dumpall?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/0xHJK/dumpall?style=for-the-badge)

- https://github.com/shengqi158/svnhack - **Exploit de filtración de información de la carpeta `.svn`.**

> ![](https://img.shields.io/badge/MainLanguage-NSE-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/shengqi158/svnhack?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/shengqi158/svnhack?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/shengqi158/svnhack?style=for-the-badge)

- https://github.com/lijiejie/GitHack - **Exploit de filtración de información de la carpeta `.git`.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/lijiejie/GitHack?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/lijiejie/GitHack?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/lijiejie/GitHack?style=for-the-badge)

- https://github.com/blackye/Jenkins - **Detección de vulnerabilidades de Jenkins y enumeración mediante fuerza bruta de usuarios.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/blackye/Jenkins?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/blackye/Jenkins?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/blackye/Jenkins?style=for-the-badge)

- https://github.com/code-scan/dzscan - **Escáner para Discuz.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/code-scan/dzscan?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/code-scan/dzscan?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/code-scan/dzscan?style=for-the-badge)

- https://github.com/chuhades/CMS-Exploit-Framework  -**Framework de exploits CMS.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/chuhades/CMS-Exploit-Framework?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/chuhades/CMS-Exploit-Framework?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/chuhades/CMS-Exploit-Framework?style=for-the-badge)

- https://github.com/lijiejie/IIS_shortname_Scanner - **Escáner de nombres cortos IIS.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/lijiejie/IIS_shortname_Scanner?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/lijiejie/IIS_shortname_Scanner?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/lijiejie/IIS_shortname_Scanner?style=for-the-badge)

- https://github.com/riusksk/FlashScanner - **Escáner XSS Flash.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/riusksk/FlashScanner?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/riusksk/FlashScanner?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/riusksk/FlashScanner?style=for-the-badge)

- https://github.com/epinna/tplmap - **Herramienta automática de detección y explotación de inyección de plantillas del lado del servidor.**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/epinna/tplmap?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/epinna/tplmap?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/epinna/tplmap?style=for-the-badge)

- https://github.com/rastating/wordpress-exploit-framework - **Framework Ruby para desarrollo de módulos que ayuda en las pruebas de penetración de sitios y sistemas WordPress.**

> ![](https://img.shields.io/badge/MainLanguage-Ruby-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/rastating/wordpress-exploit-framework?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/rastating/wordpress-exploit-framework?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/rastating/wordpress-exploit-framework?style=for-the-badge)

- https://github.com/ilmila/J2EEScan - **Plugin para Burp Suite que mejora la cobertura de pruebas de penetración de aplicaciones J2EE**

> ![](https://img.shields.io/badge/MainLanguage-Java-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/ilmila/J2EEScan?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/ilmila/J2EEScan?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/ilmila/J2EEScan?style=for-the-badge)

- https://github.com/riusksk/StrutScan - **Escáner de vulnerabilidades Struts2 basado en Perl**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/riusksk/StrutScan?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/riusksk/StrutScan?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/riusksk/StrutScan?style=for-the-badge)

- https://github.com/D35m0nd142/LFISuite - **Exploit y escáner LFI completamente automático. Compatible con reverse shell**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/D35m0nd142/LFISuite?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/D35m0nd142/LFISuite?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/D35m0nd142/LFISuite?style=for-the-badge)

- https://github.com/tijme/angularjs-csti-scanner - **Herramienta automática de detección de inyección de plantillas del lado del cliente para AngularJS**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/tijme/angularjs-csti-scanner?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/tijme/angularjs-csti-scanner?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/tijme/angularjs-csti-scanner?style=for-the-badge)

- https://github.com/irsdl/IIS-ShortName-Scanner - **Escáner de vulnerabilidades de filtración de información de nombres cortos 8.3 de IIS**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/irsdl/IIS-ShortName-Scanner?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/irsdl/IIS-ShortName-Scanner?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/irsdl/IIS-ShortName-Scanner?style=for-the-badge)

- https://github.com/swisskyrepo/Wordpresscan - **Reimplementación de WPScan en Python con ideas adoptadas de WPSeku**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/swisskyrepo/Wordpresscan?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/swisskyrepo/Wordpresscan?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/swisskyrepo/Wordpresscan?style=for-the-badge)

- https://github.com/CHYbeta/cmsPoc - **Framework de exploits para CMS**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/CHYbeta/cmsPoc?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/CHYbeta/cmsPoc?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/CHYbeta/cmsPoc?style=for-the-badge)

- https://github.com/3gstudent/Smbtouch-Scanner - **Escanea automáticamente la red interna y detecta vulnerabilidades**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/3gstudent/Smbtouch-Scanner?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/3gstudent/Smbtouch-Scanner?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/3gstudent/Smbtouch-Scanner?style=for-the-badge)

- https://github.com/OsandaMalith/LFiFreak - **Herramienta única de exploit LFI automático compatible con bind/reverse shell**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/OsandaMalith/LFiFreak?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/OsandaMalith/LFiFreak?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/OsandaMalith/LFiFreak?style=for-the-badge)

- https://github.com/mak-/parameth - **Herramienta para descubrir parámetros GET/POST mediante fuerza bruta**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/mak-/parameth?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/mak-/parameth?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/mak-/parameth?style=for-the-badge)

- https://github.com/Lucifer1993/struts-scan - **Escáner compatible con todas las vulnerabilidades de Struts2**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/Lucifer1993/struts-scan?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/Lucifer1993/struts-scan?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/Lucifer1993/struts-scan?style=for-the-badge)

- https://github.com/hahwul/a2sv - **Escaneo automático de vulnerabilidades SSL incluyendo Heartbleed, entre otras**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/hahwul/a2sv?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/hahwul/a2sv?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/hahwul/a2sv?style=for-the-badge)

- https://github.com/NickstaDB/BaRMIe - **Herramienta de enumeración y ataque de Java RMI**

> ![](https://img.shields.io/badge/MainLanguage-Java-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/NickstaDB/BaRMIe?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/NickstaDB/BaRMIe?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/NickstaDB/BaRMIe?style=for-the-badge)

- https://github.com/RetireJS/grunt-retire - **Escáner que detecta el uso de bibliotecas JavaScript con vulnerabilidades conocidas**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/RetireJS/grunt-retire?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/RetireJS/grunt-retire?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/RetireJS/grunt-retire?style=for-the-badge)

- https://github.com/kotobukki/BDA - **Herramienta de detección de vulnerabilidades para Hadoop y Spark**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/kotobukki/BDA?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/kotobukki/BDA?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/kotobukki/BDA?style=for-the-badge)

- https://github.com/jagracey/Regex-DoS - **Escáner de RegEx DoS para paquetes Node.js**

> ![](https://img.shields.io/badge/MainLanguage-Node.js-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/jagracey/Regex-DoS?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/jagracey/Regex-DoS?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/jagracey/Regex-DoS?style=for-the-badge)

- https://github.com/milesrichardson/docker-onion-nmap - **Escaneo de servicios ocultos .onion con nmap usando Tor, proxychains y dnsmasq**

> ![](https://img.shields.io/badge/MainLanguage-Bash-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/milesrichardson/docker-onion-nmap?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/milesrichardson/docker-onion-nmap?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/milesrichardson/docker-onion-nmap?style=for-the-badge)

- https://github.com/Moham3dRiahi/XAttacker - **Framework de exploits para CMS web**

> ![](https://img.shields.io/badge/MainLanguage-Perl-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/Moham3dRiahi/XAttacker?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/Moham3dRiahi/XAttacker?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/Moham3dRiahi/XAttacker?style=for-the-badge)

- https://github.com/lijiejie/BBScan - **Escáner de vulnerabilidades web por lotes compacto**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/lijiejie/BBScan?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/lijiejie/BBScan?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/lijiejie/BBScan?style=for-the-badge)

- https://github.com/almandin/fuxploider - **Escáner y herramienta de exploits para vulnerabilidades de subida de archivos**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/almandin/fuxploider?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/almandin/fuxploider?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/almandin/fuxploider?style=for-the-badge)

- https://github.com/Jamalc0m/wphunter - **Escáner de vulnerabilidades de WordPress**

> ![](https://img.shields.io/badge/MainLanguage-PHP-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/Jamalc0m/wphunter?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/Jamalc0m/wphunter?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/Jamalc0m/wphunter?style=for-the-badge)

- https://github.com/retirejs/retire.js - **Escáner que detecta el uso de bibliotecas JavaScript con vulnerabilidades conocidas**

> ![](https://img.shields.io/badge/MainLanguage-Node.js-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/retirejs/retire.js?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/retirejs/retire.js?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/retirejs/retire.js?style=for-the-badge)

- https://github.com/3xp10it/xupload - **Herramienta de prueba automática para determinar si la función de subida puede cargar webshells**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/3xp10it/xupload?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/3xp10it/xupload?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/3xp10it/xupload?style=for-the-badge)

- https://github.com/rezasp/vbscan - **OWASP VBScan es un escáner de vulnerabilidades de caja negra para vBulletin**

> ![](https://img.shields.io/badge/MainLanguage-Perl-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/rezasp/vbscan?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/rezasp/vbscan?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/rezasp/vbscan?style=for-the-badge)

- https://github.com/MrSqar-Ye/BadMod - **Detecta CMS de sitios web y permite exploits automáticos**

> ![](https://img.shields.io/badge/MainLanguage-PHP-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/MrSqar-Ye/BadMod?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/MrSqar-Ye/BadMod?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/MrSqar-Ye/BadMod?style=for-the-badge)

- https://github.com/Tuhinshubhra/CMSeeK - **Suite de detección y explotación de CMS**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/Tuhinshubhra/CMSeeK?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/Tuhinshubhra/CMSeeK?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/Tuhinshubhra/CMSeeK?style=for-the-badge)

- https://github.com/cloudsploit/scans - **Verificación de seguridad de AWS**

> ![](https://img.shields.io/badge/MainLanguage-Node.js-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/cloudsploit/scans?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/cloudsploit/scans?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/cloudsploit/scans?style=for-the-badge)

- https://github.com/radenvodka/SVScanner - **Escáner masivo de exploits y vulnerabilidades para WordPress, Magento, Joomla, entre otros**

> ![](https://img.shields.io/badge/MainLanguage-Perl-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/radenvodka/SVScanner?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/radenvodka/SVScanner?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/radenvodka/SVScanner?style=for-the-badge)

- https://github.com/rezasp/joomscan - **Proyecto OWASP Joomla Vulnerability Scanner**

> ![](https://img.shields.io/badge/MainLanguage-Perl-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/rezasp/joomscan?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/rezasp/joomscan?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/rezasp/joomscan?style=for-the-badge)

- https://github.com/6IX7ine/djangohunter - **Herramienta para identificar filtración de información confidencial en aplicaciones Django mal configuradas**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/6IX7ine/djangohunter?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/6IX7ine/djangohunter?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/6IX7ine/djangohunter?style=for-the-badge)

- https://github.com/seungsoo-lee/DELTA - **Framework de evaluación de seguridad para SDN**

> ![](https://img.shields.io/badge/MainLanguage-Java-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/seungsoo-lee/DELTA?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/seungsoo-lee/DELTA?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/seungsoo-lee/DELTA?style=for-the-badge)

- https://github.com/anouarbensaad/vulnx - **Bot/Shell inteligente que ayuda en la detección automática de inyecciones y vulnerabilidades de sistemas CMS**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/anouarbensaad/vulnx?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/anouarbensaad/vulnx?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/anouarbensaad/vulnx?style=for-the-badge)

- https://github.com/MrEmpy/Mantra - **Herramienta para cazar filtraciones de claves API en archivos y páginas JS**

> ![](https://img.shields.io/badge/MainLanguage-Go-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/MrEmpy/Mantra?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/MrEmpy/Mantra?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/MrEmpy/Mantra?style=for-the-badge)

### Análisis de Código Dinámico/Estático

- https://github.com/wufeifei/cobra - **Sistema de análisis de código estático que automatiza la detección de vulnerabilidades y problemas de seguridad**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/wufeifei/cobra?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/wufeifei/cobra?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/wufeifei/cobra?style=for-the-badge)

- https://github.com/OneSourceCat/phpvulhunter - **Herramienta para escanear automáticamente vulnerabilidades en PHP mediante análisis estático**

> ![](https://img.shields.io/badge/MainLanguage-PHP-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/OneSourceCat/phpvulhunter?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/OneSourceCat/phpvulhunter?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/OneSourceCat/phpvulhunter?style=for-the-badge)

- https://github.com/Qihoo360/phptrace - **Herramienta de traza y resolución de problemas para scripts PHP**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/Qihoo360/phptrace?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/Qihoo360/phptrace?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/Qihoo360/phptrace?style=for-the-badge)

- https://github.com/ajinabraham/NodeJsScan - **Escáner de código de seguridad estático para aplicaciones Node.js**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/ajinabraham/NodeJsScan?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/ajinabraham/NodeJsScan?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/ajinabraham/NodeJsScan?style=for-the-badge)

- https://github.com/shengqi158/pyvulhunter  - **Escáner de código de seguridad estático para aplicaciones Python**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/shengqi158/pyvulhunter?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/shengqi158/pyvulhunter?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/shengqi158/pyvulhunter?style=for-the-badge)

- https://github.com/python-security/pyt - **Herramienta de análisis estático para detectar vulnerabilidades de seguridad en aplicaciones web Python**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/python-security/pyt?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/python-security/pyt?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/python-security/pyt?style=for-the-badge)

- https://github.com/emanuil/php-reaper - **Herramienta PHP para escanear inyecciones SQL en código ADOdb**

> ![](https://img.shields.io/badge/MainLanguage-PHP-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/emanuil/php-reaper?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/emanuil/php-reaper?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/emanuil/php-reaper?style=for-the-badge)

- https://github.com/lowjoel/phortress - **Analizador de código estático PHP para detectar vulnerabilidades potenciales**

> ![](https://img.shields.io/badge/MainLanguage-PHP-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/lowjoel/phortress?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/lowjoel/phortress?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/lowjoel/phortress?style=for-the-badge)

- https://github.com/zsdlove/Hades - **Sistema de auditoría de código estático Java**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/zsdlove/Hades?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/zsdlove/Hades?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/zsdlove/Hades?style=for-the-badge)

- https://github.com/LoRexxar/Kunlun-M - **Sistema de auditoría de código estático para PHP/JavaScript/extensiones de Chrome**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/LoRexxar/Kunlun-M?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/LoRexxar/Kunlun-M?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/LoRexxar/Kunlun-M?style=for-the-badge)

- https://github.com/PyCQA/bandit - **Herramienta diseñada para encontrar problemas de seguridad comunes en código Python**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/PyCQA/bandit?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/PyCQA/bandit?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/PyCQA/bandit?style=for-the-badge)

- https://github.com/praetorian-inc/gokart - **Herramienta de análisis estático para proteger código Go**

> ![](https://img.shields.io/badge/MainLanguage-Go-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/praetorian-inc/gokart?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/praetorian-inc/gokart?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/praetorian-inc/gokart?style=for-the-badge)

- https://github.com/wh1t3p1g/tabby - **Herramienta de análisis estático para Java**

> ![](https://img.shields.io/badge/MainLanguage-Java-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/wh1t3p1g/tabby?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/wh1t3p1g/tabby?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/wh1t3p1g/tabby?style=for-the-badge)

- https://github.com/CoolerVoid/codecat - **Herramienta que utiliza expresiones regulares para identificar y rastrear sinks de entrada de usuario y bugs de seguridad en Java, C++, Go, Python, JavaScript, Swift, entre otros**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/CoolerVoid/codecat?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/CoolerVoid/codecat?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/CoolerVoid/codecat?style=for-the-badge)

- https://github.com/qax-os/goreporter - **Herramienta Golang que realiza análisis estático, pruebas unitarias, revisión de código y genera informes de calidad de código**

> ![](https://img.shields.io/badge/MainLanguage-Go-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/qax-os/goreporter?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/qax-os/goreporter?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/qax-os/goreporter?style=for-the-badge)

- https://github.com/hudangwei/codemillx - **Herramienta tipo CodeQL para programas Go**

> ![](https://img.shields.io/badge/MainLanguage-Go-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/hudangwei/codemillx?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/hudangwei/codemillx?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/hudangwei/codemillx?style=for-the-badge)

- https://github.com/securego/gosec - **Herramienta que escanea el AST de Go para inspeccionar problemas de seguridad en el código fuente**

> ![](https://img.shields.io/badge/MainLanguage-Go-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/securego/gosec?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/securego/gosec?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/securego/gosec?style=for-the-badge)

### Escáneres de Diseño Modular / Marcos de Detección de Vulnerabilidades

- https://github.com/infobyte/faraday - **Plataforma colaborativa de pruebas de penetración y gestión de vulnerabilidades**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/infobyte/faraday?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/infobyte/faraday?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/infobyte/faraday?style=for-the-badge)

- https://github.com/az0ne/AZScanner - **Escáner automatizado todo en uno**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/az0ne/AZScanner?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/az0ne/AZScanner?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/az0ne/AZScanner?style=for-the-badge)

- https://github.com/blackye/lalascan - **Framework distribuido de escaneo de vulnerabilidades web**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/blackye/lalascan?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/blackye/lalascan?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/blackye/lalascan?style=for-the-badge)

- https://github.com/blackye/BkScanner - **Escáner de vulnerabilidades web con plugin distribuido**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/blackye/BkScanner?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/blackye/BkScanner?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/blackye/BkScanner?style=for-the-badge)

- https://github.com/ysrc/GourdScanV2 - **Sistema de escaneo pasivo de vulnerabilidades**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/ysrc/GourdScanV2?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/ysrc/GourdScanV2?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/ysrc/GourdScanV2?style=for-the-badge)

- https://github.com/netxfly/passive_scan - **Implementación de escáner de vulnerabilidades web basado en proxy HTTP**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/netxfly/passive_scan?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/netxfly/passive_scan?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/netxfly/passive_scan?style=for-the-badge)

- https://github.com/1N3/Sn1per - **Escáner de reconocimiento de pruebas de penetración automatizado**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/1N3/Sn1per?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/1N3/Sn1per?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/1N3/Sn1per?style=for-the-badge)

- https://github.com/RASSec/pentestEr_Fully-automatic-scanner - **Pruebas de penetración completamente automatizadas y orientadas**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/RASSec/pentestEr_Fully-automatic-scanner?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/RASSec/pentestEr_Fully-automatic-scanner?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/RASSec/pentestEr_Fully-automatic-scanner?style=for-the-badge)

- https://github.com/Xyntax/POC-T - **Framework de procesamiento paralelo de plugins para pruebas de penetración**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/Xyntax/POC-T?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/Xyntax/POC-T?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/Xyntax/POC-T?style=for-the-badge)

- https://github.com/v3n0m-Scanner/V3n0M-Scanner - **Escáner para vulnerabilidades como SQLi/XSS/LFI/RFI, escrito en Python 3.5**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/v3n0m-Scanner/V3n0M-Scanner?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/v3n0m-Scanner/V3n0M-Scanner?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/v3n0m-Scanner/V3n0M-Scanner?style=for-the-badge)

- https://github.com/Skycrab/leakScan - **Herramienta de escaneo de vulnerabilidades múltiples con interfaz web**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/Skycrab/leakScan?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/Skycrab/leakScan?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/Skycrab/leakScan?style=for-the-badge)

- https://github.com/zhangzhenfeng/AnyScan - **Framework automatizado de pruebas de penetración**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/zhangzhenfeng/AnyScan?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/zhangzhenfeng/AnyScan?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/zhangzhenfeng/AnyScan?style=for-the-badge)

- https://github.com/Tuhinshubhra/RED_HAWK - **Herramienta todo en uno codificada en PHP para recopilación de información, escaneo de vulnerabilidades SQL y crawling**

> ![](https://img.shields.io/badge/MainLanguage-PHP-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/Tuhinshubhra/RED_HAWK?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/Tuhinshubhra/RED_HAWK?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/Tuhinshubhra/RED_HAWK?style=for-the-badge)

- https://github.com/swisskyrepo/DamnWebScanner - **Escáner de vulnerabilidades web como extensión para Chrome y Opera**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/swisskyrepo/DamnWebScanner?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/swisskyrepo/DamnWebScanner?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/swisskyrepo/DamnWebScanner?style=for-the-badge)

- https://github.com/anilbaranyelken/tulpar - **Escáner de vulnerabilidades web escrito en Python que soporta múltiples tipos de escaneo**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/anilbaranyelken/tulpar?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/anilbaranyelken/tulpar?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/anilbaranyelken/tulpar?style=for-the-badge)

- https://github.com/Yukinoshita47/Yuki-Chan-The-Auto-Pentest - **Herramienta automatizada de pruebas de penetración que audita todos los métodos estándar de pruebas de seguridad**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/Yukinoshita47/Yuki-Chan-The-Auto-Pentest?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/Yukinoshita47/Yuki-Chan-The-Auto-Pentest?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/Yukinoshita47/Yuki-Chan-The-Auto-Pentest?style=for-the-badge)

- https://github.com/0xsauby/yasuo - **Script Ruby para buscar aplicaciones web de terceros vulnerables y explotables en la red**

> ![](https://img.shields.io/badge/MainLanguage-Ruby-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/0xsauby/yasuo?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/0xsauby/yasuo?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/0xsauby/yasuo?style=for-the-badge)

- https://github.com/hatRiot/clusterd - **Kit de herramientas de ataque a servidores de aplicaciones**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/hatRiot/clusterd?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/hatRiot/clusterd?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/hatRiot/clusterd?style=for-the-badge)

- https://github.com/erevus-cn/pocscan - **Framework distribuido de código abierto para escaneo de vulnerabilidades web**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/erevus-cn/pocscan?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/erevus-cn/pocscan?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/erevus-cn/pocscan?style=for-the-badge)

- https://github.com/TophantTechnology/osprey - **Framework distribuido de escaneo de vulnerabilidades web**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/TophantTechnology/osprey?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/TophantTechnology/osprey?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/TophantTechnology/osprey?style=for-the-badge)

- https://github.com/yangbh/Hammer - **Framework de escáner de vulnerabilidades web**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/yangbh/Hammer?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/yangbh/Hammer?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/yangbh/Hammer?style=for-the-badge)

- https://github.com/Lucifer1993/AngelSword - **Framework de escáner de vulnerabilidades web basado en Python 3**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/Lucifer1993/AngelSword?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/Lucifer1993/AngelSword?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/Lucifer1993/AngelSword?style=for-the-badge)

- https://github.com/zaproxy/zaproxy - **Una de las herramientas de seguridad gratuitas más populares del mundo, mantenida activamente por cientos de voluntarios internacionales**

> ![](https://img.shields.io/badge/MainLanguage-Java-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/zaproxy/zaproxy?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/zaproxy/zaproxy?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/zaproxy/zaproxy?style=for-the-badge)

- https://github.com/s0md3v/Striker - **Escáner de recopilación de información ofensiva y vulnerabilidades**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/s0md3v/Striker?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/s0md3v/Striker?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/s0md3v/Striker?style=for-the-badge)

- https://github.com/dermotblair/webvulscan - **Herramienta escrita en PHP para probar vulnerabilidades de seguridad en aplicaciones web remotas o locales**

> ![](https://img.shields.io/badge/MainLanguage-PHP-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/dermotblair/webvulscan?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/dermotblair/webvulscan?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/dermotblair/webvulscan?style=for-the-badge)
> 
- https://github.com/alienwithin/OWASP-mth3l3m3nt-framework - **Herramienta de apoyo a pruebas de penetración y framework de exploits**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/alienwithin/OWASP-mth3l3m3nt-framework?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/alienwithin/OWASP-mth3l3m3nt-framework?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/alienwithin/OWASP-mth3l3m3nt-framework?style=for-the-badge)

- https://github.com/toyakula/luna - **Escáner de seguridad web de código abierto basado en un framework de escaneo pasivo con código reducido**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/toyakula/luna?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/toyakula/luna?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/toyakula/luna?style=for-the-badge)

- https://github.com/Manisso/fsociety - **Framework de pruebas de penetración que incluye recopilación de información, pruebas inalámbricas, hacking web, entre otros**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/Manisso/fsociety?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/Manisso/fsociety?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/Manisso/fsociety?style=for-the-badge)

- https://github.com/boy-hack/w9scan - **Framework de escáner de vulnerabilidades web con más de 1200 plugins**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/boy-hack/w9scan?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/boy-hack/w9scan?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/boy-hack/w9scan?style=for-the-badge)

- https://github.com/YalcinYolalan/WSSAT - **Herramienta de evaluación de seguridad de servicios web, proporciona una aplicación .exe simple para usar en Windows OS**

> ![](https://img.shields.io/badge/MainLanguage-CSharp-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/YalcinYolalan/WSSAT?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/YalcinYolalan/WSSAT?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/YalcinYolalan/WSSAT?style=for-the-badge)

- https://github.com/AmyangXYZ/AssassinGo - **Framework de pruebas de penetración extensible y con soporte de procesamiento paralelo escrito en Go**

> ![](https://img.shields.io/badge/MainLanguage-Go-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/AmyangXYZ/AssassinGo?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/AmyangXYZ/AssassinGo?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/AmyangXYZ/AssassinGo?style=for-the-badge)

- https://github.com/joker25000/Optiva-Framework - **Escáner de aplicaciones web**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/joker25000/Optiva-Framework?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/joker25000/Optiva-Framework?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/joker25000/Optiva-Framework?style=for-the-badge)

- https://github.com/theInfectedDrake/TIDoS-Framework - **Framework ofensivo de pruebas de penetración de aplicaciones web**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/theInfectedDrake/TIDoS-Framework?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/theInfectedDrake/TIDoS-Framework?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/theInfectedDrake/TIDoS-Framework?style=for-the-badge)

- https://github.com/TideSec/WDScanner - **Escáner de vulnerabilidades con todas las funciones para seguridad empresarial**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/TideSec/WDScanner?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/TideSec/WDScanner?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/TideSec/WDScanner?style=for-the-badge)

- https://github.com/j3ssie/Osmedeus - **Herramienta de seguridad ofensiva completamente automatizada para reconocimiento y escaneo de vulnerabilidades**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/j3ssie/Osmedeus?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/j3ssie/Osmedeus?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/j3ssie/Osmedeus?style=for-the-badge)

- https://github.com/jeffzh3ng/Fuxi-Scanner - **Escáner de vulnerabilidades de seguridad de red de código abierto con funciones de descubrimiento y gestión de activos**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/jeffzh3ng/Fuxi-Scanner?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/jeffzh3ng/Fuxi-Scanner?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/jeffzh3ng/Fuxi-Scanner?style=for-the-badge)

- https://github.com/knownsec/Pocsuite - **Framework de código abierto de pruebas de vulnerabilidades remotas**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/knownsec/Pocsuite?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/knownsec/Pocsuite?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/knownsec/Pocsuite?style=for-the-badge)

- https://github.com/opensec-cn/kunpeng - **Framework PoC de código abierto escrito en Golang que proporciona llamadas en varios lenguajes en forma de bibliotecas de enlaces dinámicos**

> ![](https://img.shields.io/badge/MainLanguage-Go-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/opensec-cn/kunpeng?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/opensec-cn/kunpeng?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/opensec-cn/kunpeng?style=for-the-badge)

- https://github.com/jaeles-project/jaeles - **Herramienta tipo navaja suiza para pruebas automatizadas de aplicaciones web**

> ![](https://img.shields.io/badge/MainLanguage-Go-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/jaeles-project/jaeles?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/jaeles-project/jaeles?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/jaeles-project/jaeles?style=for-the-badge)

- https://github.com/TideSec/Mars - **Una generación completamente nueva de WDScanner**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/TideSec/Mars?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/TideSec/Mars?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/TideSec/Mars?style=for-the-badge)

- https://github.com/knassar702/scant3r - **Otro escáner de seguridad web**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/knassar702/scant3r?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/knassar702/scant3r?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/knassar702/scant3r?style=for-the-badge)

- https://github.com/google/tsunami-security-scanner - **Escáner de seguridad de red general por Google con un sistema de plugins extensible diseñado para detectar vulnerabilidades de alta gravedad con alta confiabilidad**

> ![](https://img.shields.io/badge/MainLanguage-Java-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/google/tsunami-security-scanner?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/google/tsunami-security-scanner?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/google/tsunami-security-scanner?style=for-the-badge)

- https://github.com/er10yi/MagiCude - **Escáner basado en microservicios Spring Boot. Soporta escaneo de puertos (vulnerabilidades) distribuido, gestión de seguridad de activos, monitoreo y notificación de amenazas en tiempo real, ciclo de vida de vulnerabilidades, Wiki de vulnerabilidades, notificaciones por correo electrónico, entre otros**

> ![](https://img.shields.io/badge/MainLanguage-Java-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/er10yi/MagiCude?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/er10yi/MagiCude?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/er10yi/MagiCude?style=for-the-badge)

- https://github.com/projectdiscovery/nuclei - **Herramienta rápida basada en plantillas que ofrece una gran escalabilidad para el escaneo de vulnerabilidades dirigido y configurable**

> ![](https://img.shields.io/badge/MainLanguage-Go-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/projectdiscovery/nuclei?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/projectdiscovery/nuclei?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/projectdiscovery/nuclei?style=for-the-badge)

- https://github.com/ysrc/xunfeng - **Sistema de respuesta rápida y escaneo de vulnerabilidades para intranets**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/ysrc/xunfeng?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/ysrc/xunfeng?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/ysrc/xunfeng?style=for-the-badge)

- https://github.com/TophantTechnology/ARL - **Sistema ágil de reconocimiento de activos**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/TophantTechnology/ARL?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/TophantTechnology/ARL?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/TophantTechnology/ARL?style=for-the-badge)

- https://github.com/smallcham/sec-admin - **Sistema con fuerte controlabilidad que soporta despliegue distribuido multi-nodo, utilizado por empresas para escanear y verificar la seguridad de los recursos del servidor**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/smallcham/sec-admin?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/smallcham/sec-admin?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/smallcham/sec-admin?style=for-the-badge)

- https://github.com/olacabs/jackhammer - **Herramienta integrada de evaluación/gestión de vulnerabilidades de seguridad para resolver todos los problemas del equipo de seguridad**

> ![](https://img.shields.io/badge/MainLanguage-Java-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/olacabs/jackhammer?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/olacabs/jackhammer?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/olacabs/jackhammer?style=for-the-badge)

- https://github.com/bigblackhat/oFx - **Framework de verificación de vulnerabilidades para vulnerabilidades 1day, análisis de activos empresariales y escáner rápido**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/bigblackhat/oFx?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/bigblackhat/oFx?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/bigblackhat/oFx?style=for-the-badge)

- https://github.com/JiuZero/z0scan - **Herramienta de seguridad para detección de vulnerabilidades web (versión GUI: https://github.com/JiuZero/Ling)**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/JiuZero/z0scan?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/JiuZero/z0scan?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/JiuZero/z0scan?style=for-the-badge)

- https://github.com/xiabai2008/ruoyi-scan - **Escáner de vulnerabilidades específico para RuoYi (若依): arquitectura de plugins, veredicto de tres estados, evasión de WAF, cadenas de explotación, generación de POC con IA, compatible con nuclei**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/xiabai2008/ruoyi-scan?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/xiabai2008/ruoyi-scan?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/xiabai2008/ruoyi-scan?style=for-the-badge)

### Detección de Amenazas Persistentes Avanzadas (APT)

- https://github.com/Neo23x0/Loki - **Escáner simple de IOC y respuesta a incidentes**

> ![](https://img.shields.io/badge/MainLanguage-Python-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/Neo23x0/Loki?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/Neo23x0/Loki?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/Neo23x0/Loki?style=for-the-badge)

- https://github.com/Neo23x0/Fenrir - **Escáner simple de IOC y respuesta a incidentes**

> ![](https://img.shields.io/badge/MainLanguage-BashShell-blue?style=for-the-badge)  ![GitHub last commit](https://img.shields.io/github/last-commit/Neo23x0/Fenrir?style=for-the-badge) ![GitHub stars](https://img.shields.io/github/stars/Neo23x0/Fenrir?style=for-the-badge)  ![GitHub](https://img.shields.io/github/license/Neo23x0/Fenrir?style=for-the-badge)

## Razón para crear esta colección

Esta colección ha sido compilada para que los profesionales de seguridad e investigadores empresariales puedan consultar y utilizar escáneres de seguridad de código abierto. El objetivo es combinar los diferentes escáneres para ayudar en la defensa de seguridad y el diagnóstico de vulnerabilidades empresariales.

## Convención de Commits

Este proyecto sigue la especificación [Conventional Commits](https://www.conventionalcommits.org/):

| Tipo | Descripción |
|:-----|:------------|
| `feat(scanner): xxx` | Añadir un nuevo escáner |
| `fix(scanner): xxx` | Actualizar información del escáner |
| `remove(scanner): xxx` | Eliminar un escáner |
| `feat(category): xxx` | Añadir una nueva categoría |
| `remove(category): xxx` | Eliminar una categoría |
| `docs(credits): xxx` | Actualizar agradecimientos |
| `chore: xxx` | Otros cambios |

## Autores

**Wester**(Twitter <a href="http://twitter.com/wester0x01">@Zhiyang Zeng</a>) &nbsp; **Martin**(Twitter <a href="https://twitter.com/yuyangchow">@Martin Chow</a>)

## Aviso legal

Los escáners presentados en este proyecto se proporcionan únicamente con fines de investigación y aprendizaje. Asegúrese de cumplir con las leyes y regulaciones de su país o región al usarlos. Los ciudadanos chinos deben cumplir especialmente con las leyes nacionales.

## Cómo participar

Las contribuciones a este proyecto son muy bienvenidas. Si tienes sugerencias de escáneres o mejoras, por favor infórmalo mediante Issues o Pull Requests.

## Licencia

El contenido de este repositorio se publica bajo los términos de [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/deed.en).

## Derechos de autor

Nos complace que este repositorio sea ampliamente compartido en la comunidad de seguridad informática. Al republicar, por favor cite la fuente (https://github.com/We5ter/Scanners-Box).

## Agradecimientos

Agradecemos a los siguientes investigadores de seguridad:

- **@0c0c0f**     
- **@藏形匿影**
- **@Mottoin团队**
- **@BlackHole**
- **@CodeColorist**
- **@3xp10it**
- **@re4lity**
- **@s0md3v**
- **@boy-hack**
- **@marsII**
- **@tom0li**
- **@hksanduo**
- **@alexlauerman**
- **@MedivhMT**
- **@TideSec**
- **@0xHJK**
- **@j3ssie**
- **@Luci-d**
- **@cnlnn**
- **@yunxu1**
- **@saeeddhqan**
- **@Sofiane Lounici**
- **Owen Garrett@deepfence**

## Estrellas

<p align="center">
  <a href="https://github.com/We5ter/Scanners-Box/stargazers">
    <img src="https://img.shields.io/github/stars/We5ter/Scanners-Box?style=for-the-badge&logo=github&color=%23a78bfa&label=⭐%20Star" alt="GitHub Stars">
  </a>
  <br/><br/>
  <img src="https://star-history.dera.page/svg?repos=We5ter/Scanners-Box&type=Date&theme=dark" alt="Star History Chart">
</p>



&copy;<a href="https://github.com/monsterzer0" target="_blank">Monster  Zero Team</a> 2027-2026
