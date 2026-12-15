# Metanoia Launcher

Metanoia Launcher is a free, non-commercial Windows launcher that a small group of friends uses to
install and play its Minecraft: Java Edition modpacks. It is in development. The launcher's source
code is in a private repository; this public one holds the configuration file it reads.

**How it uses a Microsoft account**

- Players sign in with their own account on Microsoft's sign-in page.
- The launcher uses the Minecraft API to read the player's profile, start the game and change their
  skin.
- The session is stored on the player's PC, in Windows Credential Manager. It is not sent to us.

**Offline mode**

Current development builds include an offline mode that does not check game ownership. Before the
first public release, offline play will require the player to have first linked a Microsoft account
that owns Minecraft: Java Edition. This change is planned and not implemented yet.

**Not an official Minecraft product. Not approved by or associated with Mojang or Microsoft.**

---

## Manifiesto del launcher (documentación en español)

El launcher lee `launcher-manifest.json` al abrirse y antes de jugar. Los cambios pueden tardar
unos 5 minutos en llegar a los jugadores.

**Este repositorio es público: no pongas contraseñas ni datos privados.** Quien pueda editarlo
decide qué mods se instalan en el PC de los jugadores, así que protege la cuenta con verificación
en dos pasos.

### Campos

| Campo | Qué hace |
|---|---|
| `min_launcher_version` | Los launchers más antiguos no pueden jugar hasta actualizarse |
| `server` | `direccion` o `direccion:puerto`. Con `null` se muestra "Servidor próximamente" |
| `auto_join` | `true` entra directo al servidor; `false` abre el menú del juego |
| `modpack` | `null` usa el modpack incluido en el launcher |
| `event` | `null` si no hay evento |

Un evento se escribe así. Las fechas son opcionales y llevan zona horaria:

```json
"event": {
  "enabled": true,
  "title": "Evento Hardcore",
  "hardcore": true,
  "starts_at": "2027-01-15T18:00:00-05:00",
  "ends_at": "2027-01-18T23:59:00-05:00",
  "server": "evento.ejemplo.com",
  "modpack": { "url": "...", "sha256": "..." }
}
```

### Publicar un modpack nuevo

1. Sube el archivo a `modpacks/` con la versión en el nombre, por ejemplo `dragons-1.1.0.mrpack`.
   No reemplaces uno ya publicado: usa siempre un nombre nuevo.
2. Saca su huella en Windows: `certutil -hashfile dragons-1.1.0.mrpack SHA256`
3. Pon la dirección y la huella en el manifiesto:

```json
"modpack": {
  "url": "https://raw.githubusercontent.com/sukbe-19/metanoia-manifest/main/modpacks/dragons-1.1.0.mrpack",
  "sha256": "la huella del paso 2"
}
```

Antes de publicar un `.mrpack`, revisa que la licencia permita compartir los mods que lleve dentro
de `overrides/`. Los que solo están enlazados a Modrinth no tienen ese problema.
