# Socks Manager Android · OpenClash Mod (`v1.5.2`)

Cliente Android nativo estilo **OpenClash Mod (`v0.47.110-Android`)** basado en **Xray-core (`libxray.so`)**, túneles **SSH SOCKS5 (`-D` vía `JSch`)**, interfaz VPN del sistema (**`tun0` con `hev-socks5-tunnel` + `MapDNS`**) y servidor controlador compatible con Clash/Mihomo API en `127.0.0.1:9090` para paneles **Yacd**, **Metacubexd** y **Zashboard**.

Incluye de fábrica un servidor **`Ejemplo VLESS (Editar con tu nodo)`** precargado en `127.0.0.1:1080` y botones de inserción rápida (**Ejemplo VLESS URI** y **Ejemplo VLESS JSON**) para que puedas probar y personalizar tu conexión en segundos.

---

## Tabla de contenidos

1. [Arquitectura y puertos locales](#arquitectura-y-puertos-locales)
2. [Características principales](#características-principales)
3. [Instalación en Android](#instalación-en-android)
4. [Cómo usar el VLESS de ejemplo (URI y JSON)](#cómo-usar-el-vless-de-ejemplo-uri-y-json)
5. [Guía paso a paso de uso diario](#guía-paso-a-paso-de-uso-diario)
6. [Modos `VPN ON` vs `Local` (Proxy y Hotspot LAN)](#modos-vpn-on-vs-local-proxy-y-hotspot-lan)
7. [Control Panel oficial (`Yacd`, `Metacubexd`, `Zashboard`)](#control-panel-oficial-yacd-metacubexd-zashboard)
8. [Perfiles REYRE, grupos, suscripciones y backups](#perfiles-reyre-grupos-suscripciones-y-backups)
9. [Plugin Settings y Overwrite Settings](#plugin-settings-y-overwrite-settings)
10. [Solución de problemas comunes](#solución-de-problemas-comunes)
11. [Compilación desde el código fuente](#compilación-desde-el-código-fuente)
12. [Licencia](#licencia)

---

## Arquitectura y puertos locales

| Componente | Puerto / Interfaz | Función |
| --- | --- | --- |
| **Interfaz Web (WebView)** | `127.0.0.1:18080` | Panel principal (`LocalWebServer`) embebido en la app |
| **Router Xray (`socks-in`)** | `<Listen IP>:1070` | Gateway central que aplica reglas, sniffing, `Failover` y `DualNet` |
| **Router Xray (`http-in`)** | `<Listen IP>:7890` | Proxy HTTP Mix para navegadores, PC en LAN o apps individuales |
| **Clash API Bridge** | `<Listen IP>:9090` | API HTTP + WebSocket para Yacd, Metacubexd y Zashboard |
| **Xray gRPC Stats API** | `127.0.0.1:10085` | Estadísticas en tiempo real (`statsquery`) por inbound/outbound |
| **Túneles individuales** | `127.0.0.1:1080+` | Cada servidor VLESS/Trojan/VMess/SSH escucha en un puerto local distinto (`1080`, `1081`, ...) |
| **Android VPN TUN** | `tun0` (`100.64.0.0/10`) | Captura el tráfico IPv4/DNS del teléfono vía `hev-socks5-tunnel` + `MapDNS` hacia `:1070` |

Flujo de tráfico en modo **`VPN ON`**:

`Apps Android` → `tun0 (OpenClashVpnService + MapDNS)` → `Router Xray (:1070)` → `Reglas / Failover / DualNet` → `Túnel local (:1080+)` → `Servidor remoto (VLESS / Trojan / VMess / SSH)`

---

## Características principales

- **Configuración inicial lista para empezar:**
  - Interruptor **VPN ON** activo por defecto al abrir la app.
  - **Proxy Mode: `rule`** y perfil **`reyre-s` (5 reglas)** precargados (`🚫 Reject`, `💬 Sosmed`, `💰 Ewallet`, `🎬 Streaming`, `🎮 Games`) junto con grupos **`🔄 Failover`** y **`🔀 DualNet`**.
  - **Ejemplo VLESS** precargado en la lista de servidores (detenido por defecto) + plantillas de 1 toque para URI y JSON.
- **Multiprotocolo:**
  - **Xray (`libxray.so`)**: `VLESS` (TCP, WebSocket, gRPC, TLS, XTLS Vision / Reality), `Trojan` y `VMess` — soporta enlaces URI con emojis/espacios/corchetes en `#Nombre` y configuraciones JSON completas o solo `outbound`.
  - **SSH (`-D` Dynamic SOCKS5 via `JSch`)**: puertos OpenSSH (`22`), Dropbear (`442`) y reconexión automática (*watchdog*).
- **Control Panel integrado (`127.0.0.1:9090`):**
  - **Yacd**, **Metacubexd** y **Zashboard** oficiales sin instalar nada externo.
  - Pruebas de latencia HTTP en ms (`⚡`), cambio en vivo de nodos/reglas y pestaña `#/connections` con reinicio limpio por sesión al abrir o recargar.
- **Gestión avanzada:**
  - **Plugin Settings (9 pestañas)** y **Overwrite Settings (4 pestañas)**.
  - Importación/exportación de perfiles Clash `.yaml`, suscripciones por URL y respaldo completo `.json` en `Descargas`.

---

## Instalación en Android

1. Descarga **`Socks-Manager-Android-v1.5.2.apk`** desde la pestaña **Releases** de este repositorio (`https://github.com/bywarmx/socks-manager-android/releases`).
2. En tu dispositivo Android (`Android 8.0+ / API 26+`), abre el APK y habilita **Instalar aplicaciones de orígenes desconocidos** si el sistema lo solicita.
3. Al iniciar **OpenClash Mod** por primera vez:
   - Acepta la solicitud del sistema **Solicitud de conexión VPN** (necesaria para activar `tun0`).
   - Acepta el permiso de **Notificaciones** (en Android 13+) para mantener el servicio en primer plano estable (`VPN Activa · Modo RULE (reyre-s)`).
4. *(Recomendado)* En **Ajustes de Android → Aplicaciones → OpenClash Mod → Batería**, selecciona **Sin restricciones** para evitar que el sistema suspenda el túnel en segundo plano.

---

## Cómo usar el VLESS de ejemplo (URI y JSON)

Al abrir por primera vez la pestaña **Servidores**, encontrarás precargado el servidor **`Ejemplo VLESS (Editar con tu nodo)`** asignado al puerto local `127.0.0.1:1080` y ya enlazado a **`🔄 Failover`**, **`🔀 DualNet`**, **`🌐 Global`** y **`reyre-s`**.

### Opción A — Editar directamente el `Ejemplo VLESS` precargado

1. Ve a la pestaña **Servidores**.
2. En la tarjeta **`Ejemplo VLESS (Editar con tu nodo)`**, toca **Editar**.
3. En el campo **Enlace URI o Config JSON**, borra el enlace de ejemplo y pega tu propio enlace `vless://...` o JSON de Xray.
4. Opcionalmente cambia el **Nombre descriptivo** (si lo dejas vacío, se toma automáticamente del `#Nombre` del enlace).
5. Toca **Guardar Túnel** y luego **Iniciar** en la tarjeta.

### Opción B — Crear un servidor nuevo con las plantillas integradas

1. Toca **`+ Nuevo Server`** (arriba a la derecha).
2. En la pestaña **VLESS · Trojan · VMess**, debajo de la caja de texto tienes tres botones de ayuda:
   - **`Ejemplo VLESS URI`**: inserta una URI `vless://` lista para editar.
   - **`Ejemplo VLESS JSON`**: inserta un JSON completo de Xray VLESS listo para editar.
   - **`Formatear JSON`**: ordena e indenta cualquier JSON pegado.
3. La app asigna automáticamente el siguiente puerto libre (`1081`, `1082`, ...) y al guardar agrega el nuevo servidor directamente a **`🔄 Failover`** y **`🔀 DualNet`**.

### Plantilla 1 — VLESS URI de ejemplo (WebSocket + TLS)

```text
vless://00000000-0000-0000-0000-000000000000@vpn.ejemplo.com:443?encryption=none&security=tls&sni=vpn.ejemplo.com&fp=chrome&type=ws&host=cdn.ejemplo.com&path=%2Fws#Ejemplo-VLESS
```

Campos principales que debes sustituir con los de tu proveedor/servidor:
- `00000000-...`: tu **UUID** de cliente VLESS.
- `vpn.ejemplo.com:443`: IP/dominio y puerto del servidor remoto.
- `sni=...` y `host=...`: dominio SNI TLS y cabecera `Host` del WebSocket/CDN.
- `path=%2Fws`: ruta del WebSocket (`/` o `/ws`, soporta también `?ed=2048`).
- `#Ejemplo-VLESS`: etiqueta visible del nodo (el parser tolera espacios, corchetes `[]`, `|` y emojis).

> **Variante Reality (`XTLS Vision`):** también puedes pegar enlaces con `security=reality&pbk=<clave_publica>&sid=<short_id>&fp=chrome&flow=xtls-rprx-vision`.

### Plantilla 2 — VLESS en formato Xray JSON

```json
{
  "remarks": "Mi-VLESS-JSON",
  "outbounds": [
    {
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "example.com",
            "port": 443,
            "users": [
              {
                "id": "00000000-0000-0000-0000-000000000000",
                "encryption": "none",
                "flow": "xtls-rprx-vision"
              }
            ]
          }
        ]
      },
      "streamSettings": {
        "network": "tcp",
        "security": "tls",
        "tlsSettings": {
          "serverName": "example.com",
          "fingerprint": "firefox",
          "alpn": ["h2", "http/1.1"],
          "allowInsecure": true
        }
      }
    }
  ]
}
```

> Puedes pegar **todo** el objeto anterior o únicamente el bloque `{ "protocol": "vless", ... }` del `outbound`.

---

## Guía paso a paso de uso diario

1. **Inicia tu servidor:** en **Servidores**, pulsa **Iniciar** en tu nodo VLESS o SSH. Verás que pasa a estado verde (**`Corriendo`**) y su puerto (`127.0.0.1:1080`) queda escuchando.
2. **Enciende el Router OpenClash:** en **Overviews → Running Status**, activa el interruptor principal si no está encendido (inicia `Xray Router` en `127.0.0.1:1070`).
3. **Verifica el estado VPN:** confirma que **Android VPN (TUN)** muestre **`VPN ON`** y aparezca el ícono de llave/VPN en la barra superior de Android.
4. **Comprueba salida real a Internet:** en la tarjeta inferior de **Overviews**:
   - Pulsa **Consultar IP** en **My IP (Gateway)** para ver la IP pública y país por donde estás saliendo.
   - Pulsa **`⚡ Test Sitios`** en **Website Check** para medir latencia real hacia Google, YouTube, GitHub y Cloudflare.
   - Si quieres probar un nodo individual antes de enrutar todo, en **Servidores** toca **Test** en su tarjeta.

---

## Modos `VPN ON` vs `Local` (Proxy y Hotspot LAN)

En **Overviews → Android VPN (TUN)** puedes alternar en cualquier momento entre:

| Modo | Comportamiento en el teléfono | Cuándo usarlo |
| --- | --- | --- |
| **`VPN ON`** *(por defecto)* | Crea la interfaz `tun0` (`OpenClashVpnService`) y redirige automáticamente **todas** las apps del teléfono por Xray (`127.0.0.1:1070`) | Uso normal en todo el teléfono sin configurar nada por app |
| **`Local`** *(Solo Proxy Local)* | Apaga `tun0` (el teléfono navega directo por Wi-Fi/datos sin VPN), pero **mantiene activos los servidores y el Router Xray** en `:1070` (SOCKS5) y `:7890` (HTTP) | Cuando solo quieres proxificar una app concreta o compartir el túnel por **Hotspot / Wi-Fi LAN** hacia una PC u otro teléfono |

### Compartir conexión por Hotspot / Wi-Fi LAN (Modo `Local`)

1. Abre **Plugin Settings → Traffic Control** (o **Dashboard Settings**).
2. Cambia **Listen IP** de `127.0.0.1` a **`0.0.0.0`** y toca **Commit & Apply Settings**.
3. Cambia **Android VPN (TUN)** a **`Local`** si no quieres capturar todo el tráfico del teléfono.
4. Conecta tu PC u otro dispositivo al Hotspot / misma red Wi-Fi del teléfono y configura su proxy apuntando a `<IP_del_teléfono>:7890` (HTTP) o `:1070` (SOCKS5).

---

## Control Panel oficial (`Yacd`, `Metacubexd`, `Zashboard`)

En **Overviews → Control Panel** abre cualquiera de los tres paneles conectados automáticamente a `127.0.0.1:9090`:

- **Proxies:** cambia en caliente el servidor activo de **`🌐 Global`**, **`🔄 Failover`**, **`🔀 DualNet`** o de cualquier categoría/regla (`💬 Sosmed`, `🎬 Streaming`, `🎮 Games`, etc.) y mide latencias con **`⚡`**.
- **Rules:** inspecciona las reglas cargadas y su orden de evaluación (`Match` al final).
- **Connections (`#/connections`):** monitorea las conexiones aceptadas desde la apertura/recarga del panel y las estadísticas totales de subida/bajada y memoria de Xray.
- **Logs:** flujo en vivo por WebSocket (`/logs`) con eventos de Xray Router.
- Para salir del panel Dashboard y regresar a **Overviews**, presiona el botón **Atrás** de Android.

---

## Perfiles REYRE, grupos, suscripciones y backups

- **Perfiles integrados (`Config File` en Overviews):**
  - **`reyre-s.yaml`** *(por defecto)*: perfil compacto de **5 reglas** (`🚫 Reject`, `💬 Sosmed`, `💰 Ewallet`, `🎬 Streaming`, `🎮 Games`).
  - **`reyre-k.yaml`**: perfil extendido de **14 reglas** por plataforma (`Facebook`, `Instagram`, `Netflix`, `Spotify`, `Telegram`, `TikTok`, `Vidio`, `WhatsApp`, `YouTube`, etc.).
- **Grupos de servidores:**
  - **`🔄 Failover`**: usa el primer nodo sano y cambia automáticamente al siguiente (o `DIRECT`) si falla.
  - **`🔀 DualNet`**: balanceo `load_balance` entre múltiples nodos activos.
- **Modos de operación (`Proxy Mode`):**
  - **`Rule`**: evalúa primero `Overwrite Rules`, luego las reglas REYRE/perfil activo y lo restante pasa por `Global Target`.
  - **`Global`**: todo el tráfico sale por `Global Target`.
  - **`Direct`**: todo el tráfico sale directo sin túneles.
- **Suscripciones y Respaldos:**
  - **Config Subscribe**: descarga e importa suscripciones Clash `.yaml` desde URL.
  - **Config Manage**: importa archivos `.yaml` locales, edita el YAML activo o exporta/restaura un **Backup `.json`** completo hacia tu carpeta `Descargas`.

---

## Plugin Settings y Overwrite Settings

### Plugin Settings (9 pestañas)
1. **Operation Mode:** selecciona modo (`rule` / `global` / `direct`), motor y comportamiento inicial.
2. **Traffic Control:** IP de escucha (`127.0.0.1` o `0.0.0.0`), puertos (`SOCKS 1070`, `HTTP 7890`), `Sniffer`, `Disable QUIC` (evita fuga UDP en Chrome/YouTube), `UDP Proxy`, `Bypass LAN`, `Common Ports Only`.
3. **DNS & Fake-IP:** servidor DNS (`1.1.1.1`), rango `MapDNS / Fake-IP` (`100.64.0.0/10`) y dominios bypass.
4. **Black & White (WAN Bypass):** IPs CIDR y puertos que deben ir directo sin pasar por proxy.
5. **Dashboard Settings:** puerto de controlador (`9090`), `dashboard_secret` opcional y acceso remoto.
6. **IPv6:** habilitar/deshabilitar enrutamiento IPv6.
7. **GeoIP / GeoSite:** actualización de bases de reglas geográficas.
8. **Auto Update / Startup:** arranque automático VPN (`auto_vpn`) y parámetros de ciclo.
9. **Debug Report:** diagnóstico rápido de logs, configuración Xray generada y estado de procesos.

### Overwrite Settings (4 pestañas)
Permite fijar ajustes que sobrescriben cualquier perfil importado:
1. **Mix/SOCKS Ports & Auth:** usuario/contraseña para SOCKS5/HTTP local y puertos personalizados.
2. **Custom Hosts:** mapeo estático estilo `/etc/hosts` dentro del DNS de Xray.
3. **URLTest & Fake-IP Filter:** intervalo/URL de comprobación (`https://www.gstatic.com/generate_204`) y excepciones de Fake-IP.
4. **Overwrite Rules:** reglas Clash con prioridad máxima evaluadas **antes** que el perfil activo (ej. `DOMAIN-SUFFIX,chatgpt.com,tun-...`).

---

## Solución de problemas comunes

- **El servidor VLESS inicia pero no navega en el teléfono:**
  1. Comprueba en **Servidores → Test** si ese nodo individual pasa conectividad. Si falla, revisa `UUID`, `SNI`, `Host` y `path` en tu enlace `vless://`.
  2. Verifica en **Overviews** que **Running Status** esté encendido y **Android VPN (TUN)** muestre **`VPN ON`**.
  3. En conexiones detrás de CDN/Cloudflare, confirma si tu servidor requiere `allowInsecure: true` o `fingerprint: chrome`.
- **No aparece tráfico en Yacd `#/connections` al instante:**
  - La pestaña `#/connections` inicia un conteo limpio por sesión cuando la abres o recargas (`F5`). Abre una web o haz **⚡ Test Sitios** después de abrir Yacd para ver las nuevas conexiones.
- **Error de puerto ocupado (`127.0.0.1:1080 ya está asignado`):**
  - El nodo **`Ejemplo VLESS`** ocupa `:1080` inicialmente. Puedes **Editarlo** directamente o crear uno nuevo en `:1081` (el modal elige el siguiente puerto libre automáticamente).
- **Android cierra la VPN después de unos minutos:**
  - Desactiva la optimización de batería para **OpenClash Mod** y mantén habilitadas las notificaciones de la app.

---

## Compilación desde el código fuente

Requisitos: **JDK 17+**, **Android SDK (Compile SDK 34 / Build Tools / Platform Tools)** y **Gradle**.

```bash
git clone https://github.com/bywarmx/socks-manager-android.git
cd socks-manager-android
# Si usas un SDK personalizado, configura sdk.dir=/ruta/a/Android/Sdk en local.properties
gradle testDebugUnitTest assembleDebug
```

El APK compilado queda generado en:
- `app/build/outputs/apk/debug/app-debug.apk`

---

## Licencia

Distribuido bajo licencia **MIT**. Consulta el archivo [LICENSE](LICENSE) para más detalles.
