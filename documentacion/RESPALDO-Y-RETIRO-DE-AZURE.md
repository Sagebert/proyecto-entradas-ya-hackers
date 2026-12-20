# Respaldo verificado y retiro de EntradasYa de Azure

**Estado confirmado el 20/12/2026: infraestructura de EntradasYa eliminada; cero recursos del proyecto en el inventario final.** Este informe es público y no contiene datos de aplicación, claves, identificadores de facturación ni archivos del respaldo.

## Resultado

Se retiraron el clúster AKS, el registro ACR, las identidades administradas del proyecto, el nodo y sus recursos administrados, los discos, las IP públicas y el balanceador. Los grupos dedicados quedaron ausentes. Los recursos ajenos al proyecto se conservaron.

La comprobación final se realizó a las **06:35 UTC del 20/12/2026**. Los registros públicos del despliegue del 18/12/2026 siguen siendo evidencias históricas; no describen infraestructura disponible actualmente. Azure puede reflejar con retraso consumos incurridos antes del retiro.

El código y el repositorio GitHub se conservan. `AZURE_DEPLOY_ENABLED=false`, `ENABLE_TENABLE=false` y `ENABLE_CYBERLENS=false` permanecen configurados. No había pipelines activos al completar el retiro. Publicar documentación no recrea recursos Azure; los controles de código e imágenes siguen definidos en el repositorio.

## Respaldo privado comprobado antes de eliminar recursos

| Contenido | Validación |
| --- | --- |
| Siete dumps: seis bases de negocio y postgres administrativa | Restauración real en bases temporales y comparación de conteos de tablas |
| Una portada y cuatro PDF presentes | Lectura de ZIP y comparación SHA-256 por archivo |
| Diez imágenes desplegadas | Copia OCI, comprobación de digests y correspondencia con los workloads |
| Código, documentos e historia Git local | Copia y bundle Git verificado |
| Secrets efectivos, configuración y certificados | Exportación privada para recuperación autorizada |
| Mailpit | Bandeja vacía; almacenamiento efímero sin archivo histórico persistente |

Después de guardar el comprobante del retiro se volvió a comprobar el conjunto: **298 archivos, aproximadamente 363 MB**. El propietario conserva el respaldo en su PC, fuera de Git y con permisos locales restringidos. Esta publicacion documental no incluye el contenido del respaldo, rutas personales, valores de credenciales ni manifiestos privados de integridad.

El respaldo contiene instrucciones, un comprobador local de hashes y los informes privados de verificación y retiro. Para recuperar datos reales, solicitar al propietario acceso autorizado a esa copia; los ejemplos del repositorio no sustituyen esos archivos.

## Cómo continuar

- Para reproducir localmente o recuperar datos, seguir la [guía integral para otra IA](GUIA-INTEGRAL-REPRODUCCION-PARA-OTRA-IA.md), especialmente su sección 22, y el archivo privado LEEME-RESTAURACION.md.
- Los dumps requieren una instalación compatible de PostgreSQL 16, roles y secretos coherentes, bases vacías y restauración binaria. Los archivos de portadas y PDF deben recuperarse junto con sus permisos.
- Para volver a cloud, crear una instalación nueva solo después de autorizar gastos y revisar cuotas, permisos, identidad OIDC, persistencia y TLS. `session.ps1 start` no recrea el AKS anterior.
- No publicar respaldos, filas SQL, archivos de usuarios, claves, JWT, kubeconfig ni valores de Secrets. Usar placeholders y resultados agregados en la documentación pública.

Referencias históricas: [informe del despliegue](../docs/informe-despliegue-azure.md), [evidencia de aquel despliegue](../docs/evidencias-despliegue-azure.json) y [pipeline aprobado](https://github.com/masterkof2021/proyecto-entradas-ya-hackers/actions/runs/50275157815).
