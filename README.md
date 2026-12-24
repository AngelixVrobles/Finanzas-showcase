<picture><source media="(max-width: 999px)" srcset="screenshots/portada-movil.svg"><img src="screenshots/portada.svg" width="100%" alt="VAULT. Una app de macOS que responde cuánto tiene hoy un cliente entre acciones, certificados, inmuebles y fincas. Cifrada y sin servidor. Hecho con Tauri, React, Rust, TypeScript, SQLCipher y Tailwind. En la imagen, la app pasa del panel al portafolio y termina en las fincas, con la producción de arroz, cacao y coco y los precios del mercado."></picture>

Un patrimonio suele estar repartido: acciones en EE.UU. y en República Dominicana, certificados, cuentas en cuatro bancos, deudas, terrenos, casas y fincas. VAULT lo junta en la computadora de su dueño y funciona sin internet.

Está en producción para un cliente y su [código es privado](#mi-parte-y-el-código). Lo que se ve aquí es la app real con datos inventados.

## Un recorrido por la app

### Cuánto tiene hoy, sin sumar a mano

El panel lo suma todo en pesos o en dólares, le resta las deudas y compara el rendimiento con el del S&P 500.

<picture><source media="(max-width: 999px)" srcset="screenshots/escena-patrimonio-movil.svg"><img src="screenshots/escena-patrimonio.svg" width="100%" alt="El patrimonio neto de la demo, US$12,896,089, con lo invertido en EE.UU., en República Dominicana, en renta fija y en efectivo. Debajo, el rendimiento de tres meses contra el S&amp;P 500 y el reparto entre terrenos, propiedades, fincas y acciones."></picture>

### El estado de cuenta entra solo

Se arrastra el PDF del banco, o una foto. La app lo lee sin mandarlo a ningún servicio, reconoce de qué banco es y deja los movimientos listos para revisar. Importar dos veces el mismo documento no duplica nada.

<picture><source media="(max-width: 999px)" srcset="screenshots/escena-importar-movil.svg"><img src="screenshots/escena-importar.svg" width="100%" alt="A la izquierda, un estado de cuenta en PDF con doce movimientos. A la derecha, la ventana de la app que ya los leyó: fecha, tipo y monto de cada uno, listos para confirmar."></picture>

### Lo que no cotiza en bolsa también cuenta

Cada solar, casa, local y finca tiene su ficha: lo que costó, lo que vale hoy, la renta, la próxima cosecha y sus documentos escaneados.

<picture><source media="(max-width: 999px)" srcset="screenshots/escena-bienes-movil.svg"><img src="screenshots/escena-bienes.svg" width="100%" alt="Fichas de un solar frente al mar, un local alquilado, una villa y la producción de las fincas de arroz, cacao y coco, cada una con su valor o su cosecha."></picture>

### Qué dinero entra en los próximos doce meses

Los cupones, los dividendos, las rentas y los vencimientos caen en el mismo calendario, así que se ve con tiempo qué mes viene flojo.

<picture><source media="(max-width: 999px)" srcset="screenshots/escena-entradas-movil.svg"><img src="screenshots/escena-entradas.svg" width="100%" alt="Gráfico de barras con lo que entra cada mes durante el próximo año, separado en cupones, dividendos, rentas y vencimientos."></picture>

### En claro y en oscuro

Cada pantalla existe en los dos temas y en las dos monedas. También avisa con una notificación de macOS cuando un precio cruza el límite que se le puso, y exporta todo a Excel.

<picture><source media="(max-width: 999px)" srcset="screenshots/escena-temas-movil.svg"><img src="screenshots/escena-temas.svg" width="100%" alt="La pantalla del portafolio partida por la mitad: a la izquierda con el tema claro, marfil y dorado, y a la derecha con el oscuro."></picture>

## Cómo protege los datos

Un patrimonio completo no podía vivir en el servidor de un tercero ni en una hoja de cálculo. La app está pensada para que los datos sigan cifrados aunque alguien se lleve el disco.

<picture><source media="(max-width: 999px)" srcset="screenshots/escena-cifrado-movil.svg"><img src="screenshots/escena-cifrado.svg" width="100%" alt="Todo ocurre dentro del Mac del cliente. La interfaz en React le pide las cosas al núcleo en Rust, que toma la clave maestra del Llavero de macOS y con ella abre la base de datos y los adjuntos, ambos cifrados. El respaldo portátil va cifrado con una frase de paso. De fuera solo llegan los precios de Finnhub y la tasa de cambio."></picture>

La interfaz habla con el núcleo a través de 102 comandos tipados. El núcleo toma la clave del Llavero, deriva de ella una subclave para los adjuntos y nunca la entrega.

## Decisiones técnicas

<details>
<summary><b>La clave maestra vive en el Llavero de macOS</b></summary>
<br>

Cada instalación genera una sola vez una clave de 32 bytes con el generador aleatorio del sistema. macOS la protege con la cuenta del usuario, solo deja leerla a esta app y la sincroniza con el Llavero de iCloud. Para el resto de usos se derivan subclaves con HKDF-SHA256, así que cambiar un algoritmo no obliga a tocar los demás.

El coste es que ese almacén es propio de Apple: llevar la app a Windows o Linux exige escribir su equivalente.
</details>

<details>
<summary><b>AES-256-GCM en lugar de ChaCha20-Poly1305</b></summary>
<br>

El cliente trabaja en un Mac con Apple Silicon, que acelera AES por hardware. Cada bloque lleva su nonce de 12 bytes y su etiqueta de 16: si alguien altera un solo byte, la app lo detecta en vez de leer basura.
</details>

<details>
<summary><b>Pasar a una base cifrada sin arriesgar los datos</b></summary>
<br>

Las instalaciones que venían de una versión sin cifrar se migran solas. La app reconoce el formato por la cabecera del archivo, respalda la base original, exporta una copia cifrada y solo al final la reemplaza con un cambio de nombre atómico. Si algo falla a mitad de camino, la original sigue intacta.
</details>

<details>
<summary><b>Los títulos escaneados también van cifrados</b></summary>
<br>

Cifrar solo la base dejaba en claro los títulos de propiedad y los avalúos, que es justo lo que más expone en un disco extraviado. Cada adjunto se cifra con su propia subclave, y los que ya existían se migraron una sola vez.
</details>

<details>
<summary><b>Un respaldo para el peor día: perder el Mac y el Llavero a la vez</b></summary>
<br>

El respaldo `.vlt` se abre en cualquier Mac con una frase de paso. Argon2id la convierte en clave usando 256 MB de memoria por intento, cerca de un segundo: nada para quien la sabe y carísimo para quien quiera adivinarla.

El coste es que esa frase no se puede recuperar. Es el precio de que nadie más pueda abrirlo.
</details>

<details>
<summary><b>Precios de mercado con el plan gratuito de Finnhub</b></summary>
<br>

Son 60 consultas por minuto con 15 minutos de retraso, suficiente para quien invierte y no opera en el día. Una tarea en segundo plano recorre las posiciones cada 5 minutos, guarda el historial y pasa cada precio por el motor de alertas. Como ese plan no incluye índices, el patrimonio se compara contra SPY, el ETF que sigue al S&P 500.
</details>

<details>
<summary><b>Un lector por banco, escrito a la medida</b></summary>
<br>

El texto se saca dentro de la app con pdf.js o tesseract.js, y Rust lo interpreta con un lector para Banreservas, otro para BHD, otro para Popular y otro para Asociación Duarte. Las órdenes de Parval siguen un formato tan estable que su lector deja lleno cerca del 95 % del formulario.

El coste es que cada lector depende del formato de su banco. Por eso cada uno tiene sus propias pruebas.
</details>

## Calidad y límites

- 287 pruebas en Rust, 96 de ellas sobre la criptografía, y 15 archivos de pruebas en la interfaz. Todas corren en cada cambio, junto con `cargo clippy` sin advertencias.
- El instalador sirve para Apple Silicon e Intel, y las actualizaciones automáticas solo se aplican si su firma es válida.
- Los precios de EE.UU. llegan con 15 minutos de retraso.
- Si se pierden a la vez el Mac, el Llavero de iCloud y la frase del respaldo, los datos no se recuperan. Es deliberado.

## Mi parte y el código

Soy su único desarrollador: el núcleo en Rust, la criptografía, la interfaz en React, los lectores de documentos y la cadena de publicación. El código es privado porque es de un cliente y trata información financiera; lo puedo mostrar en una entrevista o dar acceso de solo lectura.

[Angelix Vásquez R.](https://github.com/AngelixVrobles), desarrollador full-stack en República Dominicana.
