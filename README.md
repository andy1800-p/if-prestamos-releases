# Releases de Impulso Financiero para Android

La APK consulta `latest.json` para saber si hay una versión más nueva. El manifiesto se publica en la rama `main` y cada APK se adjunta a un GitHub Release de este repositorio.

El manifiesto preparado en este archivo apunta a `1.2.1+2`; publícalo en la rama `main` después de confirmar que el release y el APK están disponibles en GitHub.

## Publicar una actualización

1. Aumenta `version` en `pubspec.yaml`; el número después de `+` debe ser mayor que el anterior.
2. Actualiza `_releaseNotesVersion` y agrega la versión y sus notas al inicio del historial en `lib/main.dart`.
3. Crea `RELEASE_NOTES_<versión>.md` con las notas de esta APK.
4. Genera la APK release firmada con la misma llave de publicación.
5. Crea el GitHub Release y adjunta el APK.
6. Calcula SHA-256 del archivo publicado: `Get-FileHash .\app-release.apk -Algorithm SHA256`.
7. Actualiza `latest.json` con la versión, el build, la URL exacta del APK, su SHA-256 y las notas de versión.
8. Publica `latest.json` en `main` después de que el APK esté disponible.

La APK solo ofrece la actualización cuando `buildNumber` supera al instalado. Verifica que cada release mantenga el mismo `applicationId` y la misma firma para que Android permita actualizar la instalación existente.

No adelantes `latest.json`: la APK y su URL deben existir antes de publicar el manifiesto, para que los teléfonos no reciban un enlace incompleto.
