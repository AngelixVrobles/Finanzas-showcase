# VAULT — Financial Command Center

> Aplicación de **escritorio para macOS** que reúne el patrimonio completo de un cliente —inversiones en EE.UU. y en República Dominicana, certificados, bonos, cuentas bancarias, deudas, inmuebles, fincas y flujo de caja— **cifrado en su propia máquina y sin servidor**.

![Tauri](https://img.shields.io/badge/Tauri%202-24C8DB?logo=tauri&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?logo=rust&logoColor=white)
![React](https://img.shields.io/badge/React%2019-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![SQLCipher](https://img.shields.io/badge/SQLCipher-cifrado-003B57?logo=sqlite&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind%20v4-06B6D4?logo=tailwindcss&logoColor=white)
![macOS](https://img.shields.io/badge/macOS-universal-000000?logo=apple&logoColor=white)
![Pruebas](https://img.shields.io/badge/pruebas-287%20en%20Rust-2EAD33)
![Estado](https://img.shields.io/badge/estado-en%20producción-success)

![Portada](screenshots/hero.png)

**Estado:** en producción para un cliente · **Código:** privado (ver [Sobre el código fuente](#sobre-el-código-fuente))

---

## El problema

El patrimonio del cliente vivía repartido: una corredora en EE.UU., otra en República Dominicana, cuentas en cuatro bancos dominicanos, certificados financieros, bonos, inmuebles con sus títulos escaneados y fincas en operación. Cada fuente habla en su propio formato —un PDF, una foto, un portal web— y responder algo tan simple como *"¿cuánto tengo hoy y cómo voy frente al S&P 500?"* significaba consolidar a mano.

Además, es de la información más sensible que existe. No podía vivir en un servidor de terceros ni en una hoja de cálculo sin protección. De ahí salieron los requisitos: **un solo lugar, que funcione sin internet y que siga cifrado aunque alguien se lleve el disco**.

## Cómo está armado

```mermaid
flowchart LR
    subgraph UI["Interfaz · React 19"]
        Pages["15 pantallas: Dashboard, Portafolio,<br/>Certificados, Deudas, Inmuebles, Fincas…"]
        OCR["OCR local<br/>tesseract.js · pdf.js"]
    end

    subgraph Core["Núcleo · Rust + Tauri 2"]
        Cmd["102 comandos tipados"]
        Parsers["Lectores de documentos<br/>4 bancos de RD + órdenes de Parval"]
        Sched["Planificador tokio<br/>cada 5 min"]
        Alerts["Motor de alertas"]
        Crypto["AES-256-GCM · HKDF · Argon2id"]
    end

    subgraph Disk["Disco del cliente"]
        DB[("vault.db<br/>SQLCipher")]
        Att[("Adjuntos<br/>AES-256-GCM")]
        VLT[("Respaldo .vlt<br/>frase de paso")]
    end

    KC[["Llavero de macOS<br/>clave maestra"]]
    Finnhub(("Finnhub<br/>cotizaciones EE.UU."))
    Notif["Notificación nativa"]

    Pages --> Cmd
    OCR --> Parsers --> Cmd
    Cmd --> DB
    Cmd --> Att
    Sched --> Finnhub
    Sched --> DB
    Sched --> Alerts --> Notif
    KC --> Crypto
    Crypto --> DB
    Crypto --> Att
    Crypto --> VLT
```

La interfaz es React dentro del webview del sistema. Todo lo que toca datos, criptografía o red vive en Rust, detrás de **102 comandos de Tauri tipados**: la interfaz nunca abre la base de datos ni maneja la clave maestra.

## Decisiones técnicas

Escritas como decisiones, con su coste cuando lo tienen.

### Una clave maestra, guardada en el Llavero del sistema

Cada instalación genera una sola vez una clave maestra de 32 bytes con el generador aleatorio del sistema y la guarda en el **Llavero de macOS**. El sistema operativo resuelve lo difícil: la protege con la cuenta del usuario, solo deja leerla a esta app y la sincroniza con el Llavero de iCloud.

La base de datos se abre con esa clave. Para el resto se derivan **subclaves por uso** con HKDF-SHA256 —la de los adjuntos, por ejemplo—, de modo que cambiar el algoritmo de un dominio se resuelve versionando su derivación sin tocar los demás.

*Coste:* el almacén de la clave es propio de macOS. Llevar la app a Windows o Linux exige implementar su equivalente; el código deja ese punto preparado, pero sin implementar.

### AES-256-GCM y no ChaCha20-Poly1305

El cliente trabaja en un Mac con Apple Silicon, donde AES tiene aceleración por hardware. Cada bloque cifrado lleva su nonce de 12 bytes y su etiqueta de autenticación de 16: si alguien altera un solo byte, la app lo detecta en vez de leer basura.

### La base de datos, cifrada con SQLCipher y migrada sin riesgo

Las instalaciones nuevas crean la base ya cifrada. Las que venían de una versión sin cifrar se migran solas: la app reconoce el formato leyendo la cabecera, sin intentar abrirla; respalda la base original, exporta una copia cifrada y solo al final la reemplaza con un cambio de nombre atómico. Si algo falla a mitad, la base original sigue intacta, y el respaldo temporal se borra solo después de un periodo de gracia.

### Los adjuntos, también cifrados

Cifrar solo la base dejaba una asimetría: los títulos de propiedad y los avalúos escaneados seguían en claro en el disco. Para un cliente con un patrimonio alto, ese título en un disco de respaldo extraviado es justo lo que más expone. Hoy cada adjunto se cifra con su subclave, y los que ya existían se migraron una sola vez.

### El peor caso: perder el Mac y el Llavero a la vez

Si el cliente pierde el equipo **y** el Llavero de iCloud no logra restaurar la clave —un bloqueo de la cuenta de Apple, una migración fallida—, los datos cifrados quedarían inútiles. Para ese caso existe un **respaldo portátil `.vlt`**, cifrado con una frase de paso que el cliente memoriza y que se restaura en cualquier Mac nuevo sin depender del Llavero original.

La frase se convierte en clave con **Argon2id, usando 256 MB de memoria por intento**, cerca de un segundo: imperceptible para quien la sabe y carísimo para quien intente adivinarla. Los parámetros están atados a la versión del formato, así que endurecerlos en el futuro no rompe los respaldos viejos.

*Coste:* la frase no se puede recuperar. Es el precio de que nadie más pueda abrir el respaldo.

### Datos de mercado dentro del plan gratuito

Las cotizaciones de EE.UU. vienen de Finnhub. Su plan gratuito da 60 consultas por minuto y precios con 15 minutos de retraso: suficiente para un inversionista, no para quien opera en el día, y eso encaja con el cliente. Una tarea en segundo plano (tokio) recorre las posiciones cada 5 minutos, guarda el historial y pasa cada precio por el **motor de alertas**, que avisa con una notificación nativa cuando se cruza un umbral. Si falta la clave de Finnhub, si el intervalo está apagado o si una consulta falla, la vuelta sigue sin romperse y el error queda registrado por símbolo.

El plan gratuito no incluye índices como `^GSPC`, así que el patrimonio se compara contra **SPY**, el ETF que sigue al S&P 500 con un error menor al 0,05 %.

### Leer documentos dominicanos sin mandarlos a ningún servicio

Los estados de cuenta llegan en PDF o como foto. El texto se extrae dentro de la app con tesseract.js o pdf.js, y Rust lo interpreta con un lector por banco —**Banreservas, BHD León, Banco Popular y Asociación Duarte**— que reconoce de qué banco es cada documento. Las órdenes de transacción de **Parval** siguen un formato tan estable que su lector deja lleno cerca del 95 % del formulario. En todos los casos el usuario revisa y confirma antes de guardar.

*Coste:* cada lector depende del formato de su banco; si el banco lo cambia, hay que ajustarlo. Por eso cada uno tiene sus propias pruebas.

### Un esquema que crece sin romper instalaciones

30 tablas y una cadena de migraciones versionada en `schema_version`: cada cambio de esquema es una migración nueva e idempotente, así que actualizar la app nunca exige tocar la base a mano.

## Calidad y entrega

- **287 pruebas en Rust** —96 de ellas sobre la criptografía— y 15 archivos de pruebas del frontend.
- **CI en cada cambio:** `cargo clippy` sin advertencias permitidas, las pruebas de Rust y las del frontend.
- **Releases desde GitHub Actions:** un `.dmg` universal (Apple Silicon e Intel) y **actualizaciones automáticas firmadas**: la app solo instala una versión nueva si su firma es válida.

## Límites conocidos

- La clave maestra depende del Llavero de macOS; otros sistemas necesitarían su propio almacén.
- Precios de EE.UU. con 15 minutos de retraso y el S&P 500 seguido a través de SPY: los límites del plan gratuito de Finnhub.
- Cada lector de banco está atado al formato actual de su estado de cuenta.
- Si se pierden a la vez el Mac, el Llavero de iCloud y la frase del respaldo, los datos no se pueden recuperar. Es deliberado.

## Funcionalidades

- **Dashboard** patrimonial consolidado y comparado contra el S&P 500.
- **Portafolio** con detalle por posición, en EE.UU. y en RD.
- **Certificados, bonos y deudas**.
- **Cuentas bancarias** con los movimientos importados de sus estados de cuenta.
- **Bienes raíces** con sus documentos cifrados, y **fincas** con sus operaciones.
- **Flujo de caja** e **inventario**.
- **Alertas de precio** con notificaciones nativas.
- **Multimoneda** (RD$ y US$) y exportación a Excel.

## Capturas

> _Capturas reales de la aplicación con **datos de demostración** y una marca genérica; no son cifras del cliente._

| Dashboard patrimonial | Portafolio de inversiones |
|:---:|:---:|
| ![Dashboard](screenshots/dashboard.png) | ![Portafolio](screenshots/portafolio.png) |

| Fincas / operaciones agrícolas | Bienes raíces |
|:---:|:---:|
| ![Fincas](screenshots/fincas.png) | ![Inmuebles](screenshots/inmuebles.png) |

## Mi rol

Único desarrollador: arquitectura, núcleo en Rust, criptografía, interfaz en React, lectores de documentos, integración con Finnhub y la cadena de releases. 316 commits desde abril de 2026.

---

### Sobre el código fuente

El código es **privado**: es software de un cliente con información financiera sensible. Disponible para revisión en una entrevista o con acceso de solo lectura bajo solicitud.

### Contacto

**Angelix Vásquez R.** · [GitHub](https://github.com/AngelixVrobles)
