# Soporte de ArchLatam

**Español** · [English](README.en.md) · [Português (BR)](README.pt-BR.md)

Aquí se reportan los problemas de **Core Linux** (la ISO basada en Arch de la comunidad ArchLatam) y se explican las reglas para convivir y pedir ayuda en el proyecto.

## Dónde pedir ayuda

| Necesito… | Voy a… |
| --- | --- |
| Instalar, grabar el USB, probar en una máquina virtual | [La wiki](https://archlatam.github.io/wiki/) |
| Reportar un bug de la ISO, del instalador o de la app de bienvenida | [Abrir un issue](https://github.com/archlatam/support/issues/new/choose) |
| Hacer una pregunta general o hablar con la comunidad | [Discord](https://discord.gg/4r8AmxSB2B) |
| Descargar la ISO | [archlatam.github.io](https://archlatam.github.io/) |

## Antes de abrir un issue

1. Busca en la [wiki](https://archlatam.github.io/wiki/) y en los [issues existentes](https://github.com/archlatam/support/issues?q=is%3Aissue): puede que ya esté resuelto.
2. Verifica que descargaste bien la ISO (`sha256sum -c Core-AAAA.MM.DD-x86_64.iso.sha256` debe mostrar `OK`).
3. Usa la última versión publicada de Core.

## Cómo reportar un problema

Un buen reporte se resuelve más rápido. Incluye:

- **Versión de la ISO** (por ejemplo `Core-2026.11.27`).
- **Si es sesión Live o un sistema ya instalado**, y qué gestor de arranque (GRUB o Limine) y escritorio (KDE Plasma o GNOME) usas.
- **Qué intentaste hacer y qué error viste.** Pega el error como texto; una captura ayuda, pero no la reemplaza.
- **Tu hardware** si el problema parece de drivers (GPU, Wi‑Fi), por ejemplo la salida de `lspci -nn`.
- **Versión del sistema y del kernel**:

```bash
cat /etc/os-release && uname -r
```

Si falla el instalador, ejecuta `calamares` desde una terminal y copia el error.

> **Seguridad.** Si encuentras una vulnerabilidad, no la publiques en un issue abierto: avisa a la moderación por mensaje privado en [Discord](https://discord.gg/4r8AmxSB2B).

## Política de la comunidad

ArchLatam reúne gente de muchos países, niveles y gustos. Estas reglas valen para los issues, el Discord y cualquier espacio del proyecto.

### Respeto ante todo

Se trata a todas las personas con respeto. No se admiten insultos, acoso, discriminación, amenazas ni spam.

### Idiomas

Puedes escribir en **español, inglés o portugués**. Si no entiendes un mensaje, pide que lo expliquen; no lo uses para burlarte ni para callar a nadie.

### Pedir y dar ayuda

- Nadie nació sabiendo: las preguntas de principiantes son bienvenidas.
- Quien responde lo hace voluntariamente. Agradece y cuenta si te funcionó.
- No exijas respuestas ni repitas el mismo mensaje en varios canales.
- Una pregunta, un tema: abre un issue por problema.

### Contenido

- No publiques contraseñas, claves, tokens ni datos personales (tuyos ni ajenos). Revisa los registros antes de pegarlos.
- No se permite publicidad, venta ni contenido ilegal. Tampoco enlaces a software pirata.
- Respeta las licencias de los proyectos de software libre que usamos.

### Moderación

El equipo puede editar o borrar mensajes, cerrar issues, advertir y, si hace falta, expulsar a quien incumpla estas reglas, siempre que sea posible explicando el motivo.

Para reportar una conducta, escribe por mensaje privado a la moderación en [Discord](https://discord.gg/4r8AmxSB2B).

## Contribuir

Las correcciones a la wiki y al sitio son bienvenidas: cada página de la [wiki](https://archlatam.github.io/wiki/) tiene un enlace para editarla en GitHub.
