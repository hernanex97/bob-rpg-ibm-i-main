# Laboratorio 101-0: Descubrí la Aplicación SAMCO con Bob

## Descripción General

Antes de escribir una sola línea de código, necesitás entender **qué** estás trabajando. En este laboratorio, vas a usar IBM Bob para explorar la aplicación SAMCO — su propósito, sus reglas de negocio y cómo todo encaja.

No vas a escribir ningún código. En cambio, le vas a hacer a Bob una serie de preguntas sobre los archivos del proyecto, y Bob te va a explicar todo en lenguaje simple.

**Qué Vas a Aprender**: El objetivo, la lógica de negocio y el flujo de extremo a extremo de la aplicación RPG SAMCO

---

## Caso de Uso: Entender una Aplicación Legacy Antes de Modernizarla

Un error común al modernizar sistemas legacy es comenzar a codificar antes de entender completamente qué hace el sistema. Este laboratorio te enseña a usar Bob como una **herramienta de descubrimiento** — una forma de construir rápidamente un modelo mental de una base de código desconocida.

---

## Paso 0: Poné a Bob en modo `ask`
Para este laboratorio, Bob solo necesita leer y explicar la aplicación, no hacer ningún cambio.

## Paso 1: Preguntale a Bob Sobre el Objetivo General del Proyecto

**Prompt para Bob:**
```
@SAMCO/QPNLSRC/SAMMNU-Main_menu_application_SAMPLE.MENUSRC
@SAMCO/QDDSSRC/ARTICLE-Article_File.PF
@SAMCO/QDDSSRC/CUSTOMER.PF
@SAMCO/QDDSSRC/ORDER.PF

Mirá estos archivos y explicá:
1. ¿Qué tipo de aplicación es SAMCO?
2. ¿Cuáles son las áreas funcionales principales (grupos de menú)?
3. ¿Quiénes son los usuarios principales de esta aplicación?
4. ¿Cuál es el producto final que esta aplicación gestiona de extremo a extremo?

Mantené la explicación simple — soy nuevo en esta base de código.
```

**Qué Buscar:**
- Bob identifica a SAMCO como un sistema de gestión de pedidos
- Bob lista los tres grupos de menú: Archivos maestros, Informes, Utilidades
- Bob explica el dominio de negocio: artículos, clientes, proveedores, pedidos
- Bob describe la interfaz de pantalla verde y la plataforma IBM i

---

## Paso 2: Pedile a Bob que Explique la Lógica de Negocio

### 2a — Reglas de Artículos e IVA

**Prompt para Bob:**
```
@SAMCO/QDDSSRC/ARTICLE-Article_File.PF
@SAMCO/QDDSSRC/FAMILLY.PF
@SAMCO/functionsVAT/vatdef.pf
@SAMCO/functionsVAT/vat300.rpgle

Explicá las reglas de negocio para artículos:
1. ¿Qué campos tiene un artículo y qué significa cada uno?
2. ¿Cómo se agrupan los artículos en familias?
3. ¿Cómo se calcula el IVA en un artículo? Mostrame la fórmula.
4. ¿Qué hace el campo ARDEL y por qué se usa en lugar de eliminar el registro?

Usá diagramas mermaid donde sea útil.
```

**Qué Buscar:**
- Bob explica los campos del artículo (ID, descripción, precio de venta, precio de almacén, stock, código IVA)
- Bob explica la cadena familia → código IVA → tasa de IVA
- Bob muestra la fórmula del IVA: `IVA = (neto × tasa) / 100`
- Bob explica el patrón de eliminación lógica (`ARDEL = 'X'`)

---

### 2b — Reglas de Pedidos

**Prompt para Bob:**
```
@SAMCO/QDDSSRC/ORDER.PF
@SAMCO/QDDSSRC/DETORD.PF
@SAMCO/QRPGLESRC/ORD100.PGM.RPGLE

Explicá las reglas de negocio para pedidos:
1. ¿Cuál es la diferencia entre un encabezado de pedido y una línea de pedido?
2. ¿Cómo se calcula el total de una línea de pedido (con y sin IVA)?
3. ¿Cuáles son los tres estados del ciclo de vida de un pedido (creado, entregado, cerrado)?
4. ¿Cómo se genera un nuevo número de pedido y por qué se usa bloqueo?

Usá diagramas mermaid donde sea útil.
```

**Qué Buscar:**
- Bob distingue el encabezado `ORDER` (cliente, fechas) de las líneas `DETORD` (artículo, cantidad, precio)
- Bob muestra la fórmula del total de línea: `ODTOT = ODQTY × ODPRICE`, luego `ODTOTVAT = ODTOT + IVA`
- Bob explica los tres campos de fecha: `ORDATE`, `ORDATDEL`, `ORDATCLO`
- Bob explica el patrón `in *lock / out` en el área de datos `LASTORDNO`

---

### 2c — Reglas de Clientes y Proveedores

**Prompt para Bob:**
```
@SAMCO/QDDSSRC/CUSTOMER.PF
@SAMCO/QDDSSRC/PROVIDER.PF
@SAMCO/common/SAMREF.PF

Explicá:
1. ¿Qué información se almacena para un cliente?
2. ¿Qué es el campo CULIMCRE y cómo podría usarse?
3. ¿En qué se parecen los clientes y proveedores en estructura?
4. ¿Qué definiciones de campos compartidos vienen de SAMREF?
```

**Qué Buscar:**
- Bob lista los campos del cliente: nombre, teléfono, número de IVA, dirección, límite de crédito, fecha del último pedido
- Bob explica `CULIMCRE` como un límite de crédito y `CUCREDIT` como el saldo actual
- Bob nota que clientes y proveedores comparten la misma estructura de dirección y contacto
- Bob explica que `SAMREF` es un archivo de referencia que define tipos de campos compartidos (como `UNITPRICE`, `QUANTITY`, `VATCODE`)

---

## Paso 3: Pedile a Bob que Recorra el Sistema de Extremo a Extremo

### 3a — El Patrón Panel-Paso

**Prompt para Bob:**
```
@SAMCO/QRPGLESRC/ART200-Work_with_article.PGM.SQLRPGLE

Mirá el bloque principal select/when y los nombres de subrutinas (pnl01, s01prp, s01lod, s01dsp, s01key, s01chk, s01act).

Explicá:
1. ¿Cuál es el propósito de cada paso (prp, lod, dsp, key, chk, act)?
2. ¿En qué orden se ejecutan estos pasos durante una interacción normal del usuario?
3. ¿Qué pasa cuando el usuario escribe un código de opción inválido?
4. ¿Por qué se usa este patrón en lugar de un programa lineal simple?

Usá diagramas mermaid donde sea útil.
```

**Qué Buscar:**
- Bob explica el ciclo de seis pasos: preparar → cargar → mostrar → tecla → verificar → actuar
- Bob rastrea el flujo normal: `prp` limpia el subfile, `lod` lo llena, `dsp` lo muestra, `key` lee las teclas de función, `chk` valida la entrada, `act` realiza la acción
- Bob explica que `chk` establece indicadores de error y vuelve a `dsp` en entrada inválida
- Bob nota que este patrón se reutiliza en cada programa interactivo en SAMCO

---

### 3b — Creando un Pedido de Extremo a Extremo

**Prompt para Bob:**
```
@SAMCO/QCLSRC/ORD100C2.PGM.CLLE
@SAMCO/QRPGLESRC/ORD100.PGM.RPGLE

Guiame a través del flujo completo de crear un nuevo pedido de cliente:
1. ¿Qué hace el programa CL ORD100C2 antes de llamar a ORD100?
2. ¿Cómo selecciona el usuario un cliente?
3. ¿Cómo agrega el usuario líneas de artículos al pedido?
4. ¿Qué pasa cuando el usuario confirma el pedido (qué datos se escriben y dónde)?
5. ¿Qué se imprime al final?

Mostrame las líneas clave de código para cada paso. Usá diagramas mermaid donde sea útil.
```

**Qué Buscar:**
- Bob explica que `ORD100C2` sobrescribe `DETORD` con un archivo de trabajo temporal para que los datos parciales nunca se confirmen
- Bob muestra `SltCustomer(0)` para selección de cliente y `SltArticle(' ')` para selección de artículo
- Bob rastrea el cálculo de línea: `odprice = GetArtRefSalPrice(odarid)`, luego `odtot = odqty × odprice`, luego `ClcVAT`
- Bob muestra la secuencia de confirmación: bloquear `LASTORDNO`, incrementar, escribir encabezado `ORDER`, copiar líneas del archivo temporal a `DETORD`, llamar a `ORD500` para imprimir

---

### 3c — Acceso a Datos RLA vs. SQL

**Prompt para Bob:**
```
@SAMCO/QRPGLESRC/ORD100.PGM.RPGLE
@SAMCO/QRPGLESRC/ORD200.PGM.SQLRPGLE
@SAMCO/QRPGLESRC/ART400.SQLRPGLE

Compará los dos estilos de acceso a datos usados en SAMCO:
1. Mostrame un ejemplo de Acceso a Nivel de Registro (RLA) de ORD100
2. Mostrame el equivalente de cursor SQL de ORD200
3. ¿Qué hace ART400 diferente — cómo usa SQL para servir una API REST?
4. ¿Cuáles son las ventajas prácticas de SQL sobre RLA para leer listas de datos?
```

**Qué Buscar:**
- Bob muestra el patrón `setll / read / dow not %eof` RLA de `ORD100`
- Bob muestra el patrón `DECLARE CURSOR / OPEN / FETCH / CLOSE` SQL de `ORD200`
- Bob explica que `ART400` usa un JOIN entre `ARTICLE`, `FAMILLY` y `VATDEF` en una consulta, y devuelve una respuesta estructurada que IWS convierte a JSON
- Bob lista ventajas de SQL: menos viajes a la base de datos, soporte de JOIN, optimizador SQL, más fácil de leer

---

## Paso 4: Pedile a Bob que Resuma Lo Que Aprendiste

**Prompt para Bob:**
```
Basándote en todo lo que discutimos sobre SAMCO, dame:
1. Un resumen de un párrafo de lo que hace la aplicación
2. Una lista de las 5 reglas de negocio más importantes que no debo romper al modernizarla
3. Los 3 desafíos técnicos más grandes que enfrentaré al modernizar esta base de código
```

**Resumen Esperado:**
- Bob resume SAMCO como un sistema de gestión de pedidos de pantalla verde para artículos, clientes y pedidos
- Bob lista reglas críticas: eliminaciones lógicas, cálculo de IVA, bloqueo de número de pedido, ciclo de vida del pedido, fórmula de total de línea
- Bob identifica los tres desafíos: RPG en formato Fijo (Lab 101-1), acceso a datos RLA (Lab 101-3), interfaz de pantalla verde (Lab 101-2)

---

## ✅ Criterios de Éxito

Completaste exitosamente este laboratorio cuando:
- [ ] Bob explicó el propósito y áreas funcionales de SAMCO
- [ ] Entendés el patrón de eliminación lógica y por qué se usa
- [ ] Podés describir la fórmula de cálculo del IVA
- [ ] Entendés los seis pasos de la máquina de estados panel-paso
- [ ] Podés rastrear el flujo completo de crear un pedido de cliente
- [ ] Entendés la diferencia entre acceso a datos RLA y SQL

---

## Conclusiones Clave

1. **Bob es una herramienta de descubrimiento**: Usalo para entender código desconocido antes de tocarlo
2. **Las reglas de negocio deben preservarse**: La modernización cambia la tecnología, no el comportamiento
3. **Coexisten dos estilos de acceso a datos**: RLA y SQL están ambos presentes — los laboratorios te mostrarán cómo migrar de uno al otro

---

## Próximos Pasos

Ahora estás listo para comenzar los laboratorios de modernización:

- **[Lab 1](lab1-rpg-documentation-fixed-to-free.md)** — Convertir RPG de formato Fijo a formato Libre usando Bob
