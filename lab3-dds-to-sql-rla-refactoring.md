# Laboratorio 101-3: Convertir Una Operación RLA a SQL con Bob

## Descripción General
Aprendé cómo usar IBM Bob para convertir una única operación de Acceso a Nivel de Registro (RLA) a SQL moderno en 15 minutos.

**Qué Vas a Construir**: Convertir una operación CHAIN a SQL SELECT

---

## Caso de Uso: Convertir Búsqueda de Artículo de RLA a SQL

Vamos a convertir la operación de búsqueda de artículo (CHAIN) usada al editar un artículo para usar SQL en su lugar.

---

## Paso 1: Pedile a Bob que Explique la Operación RLA

**Prompt para Bob:**
```
@SAMCO/QRPGLESRC/ART200-Work_with_article.PGM.SQLRPGLE

Mirá la línea 249: chain arid article1;

Explicá en términos simples:
1. ¿Qué hace CHAIN?
2. ¿Qué datos recupera?
3. ¿Qué pasa si no se encuentra el registro?
```

**Qué Buscar:**
- Bob explica que CHAIN lee un registro por clave
- Recupera datos del artículo en el formato de registro FARTI
- Si no se encuentra, %FOUND() es falso

---

## Paso 2: Pedile a Bob que Muestre el Equivalente SQL

**Prompt para Bob:**
```
Convertí esta operación RLA a SQL:

chain arid article1;

Requisitos:
- Usá sentencia SQL SELECT
- Obtené los mismos campos
- Manejá el caso "no encontrado"
- Mantenelo simple
- Mostrame el código SQL
```

**Salida Esperada:**
```rpgle
// Forma antigua RLA:
chain arid article1;

// Nueva forma SQL:
Exec SQL
  SELECT ARID, ARDESC, ARSALEPR, ARWHSPR, ARTIFA,
         ARSTOCK, ARMINQTY, ARVATCD
  INTO :article.arid, :article.ardesc, :article.arsalepr,
       :article.arwhspr, :article.artifa, :article.arstock,
       :article.arminqty, :article.arvatcd
  FROM ARTICLE
  WHERE ARID = :arid;

If SQLCODE = 0;
  // Registro encontrado
Else;
  // Registro no encontrado
EndIf;
```

---

## Paso 3: Pedile a Bob que Agregue Datos Relacionados

**Prompt para Bob:**
```
Mejorá el SQL para también obtener la descripción de familia en una consulta.

El código original hace esto por separado:
- Línea 249: chain arid article1;
- Línea 250: famdesc = getArtFamDesc(artifa);

Mostrame cómo obtener tanto datos de artículo como de familia en una sentencia SQL usando JOIN.
```

**Salida Esperada:**
```rpgle
Exec SQL
  SELECT A.ARID, A.ARDESC, A.ARSALEPR, A.ARWHSPR,
         A.ARTIFA, A.ARSTOCK, A.ARMINQTY, A.ARVATCD,
         F.FADESC
  INTO :article.arid, :article.ardesc, :article.arsalepr,
       :article.arwhspr, :article.artifa, :article.arstock,
       :article.arminqty, :article.arvatcd,
       :familyDesc
  FROM ARTICLE A
  LEFT JOIN FAMILLY F ON A.ARTIFA = F.FAID
  WHERE A.ARID = :arid;
```

---

## Paso 4: Preguntale a Bob Sobre los Beneficios

**Prompt para Bob:**
```
¿Cuáles son los beneficios de usar SQL en lugar de RLA para esta operación?
Listá 2-3 beneficios simples.
```

**Beneficios Esperados:**
1. **Un Viaje a la Base de Datos**: JOIN obtiene datos relacionados en una consulta
2. **Más Flexible**: Fácil agregar más campos o condiciones
3. **Mejor Rendimiento**: El optimizador SQL puede elegir la mejor ruta de acceso

---

## ✅ Criterios de Éxito

Completaste exitosamente este laboratorio cuando:
- [ ] Entendés qué hace CHAIN
- [ ] Ves el equivalente SQL
- [ ] Entendés cómo JOIN mejora el código
- [ ] Sabés por qué SQL es mejor que RLA

---

## Comparación Antes y Después

### Antes (RLA - 2 operaciones):
```rpgle
// Operación 1: Obtener artículo
chain arid article1;

// Operación 2: Obtener descripción de familia
famdesc = getArtFamDesc(artifa);
```

### Después (SQL - 1 operación):
```rpgle
// Obtener ambos en una consulta
Exec SQL
  SELECT A.*, F.FADESC
  INTO :article, :familyDesc
  FROM ARTICLE A
  LEFT JOIN FAMILLY F ON A.ARTIFA = F.FAID
  WHERE A.ARID = :arid;
```

**Resultado**: ¡Menos operaciones de base de datos, código más limpio!

---

## Conclusiones Clave

1. **SQL es Más Poderoso**: Puede obtener datos relacionados en una consulta
2. **Bob Puede Convertir**: Pedile a Bob que convierta RLA a SQL
3. **Los JOINs son Útiles**: Combinan datos de múltiples tablas
4. **Comenzá Pequeño**: Convertí una operación a la vez

---

## Ejemplo del Mundo Real

Este patrón se usa en `SAMCO/QRPGLESRC/ART400.SQLRPGLE` (líneas 79-97):

```rpgle
Exec SQL
  DECLARE C1 CURSOR FOR
  SELECT
    A.ARID, A.ARDESC, A.ARTIFA,
    COALESCE(F.FADESC, ''),
    A.ARVATCD,
    COALESCE(V.VATRATE, 0),
    A.ARSALEPR, A.ARWHSPR, A.ARSTOCK, A.ARMINQTY, A.ARDEL
  FROM ARTICLE A
  LEFT JOIN FAMILLY F ON A.ARTIFA = F.FAID
  LEFT JOIN VATDEF V ON A.ARVATCD = V.VATCODE
  WHERE A.ARDEL = ' '
  ORDER BY A.ARID;
```

**¡Esto obtiene datos de artículo + familia + IVA en UNA consulta!**

---

## Pasos Extra

**Intentá Convertir Más Operaciones:**
- Pedile a Bob que convierta el bucle READ (s01lod)
- Pedile a Bob que convierta la operación UPDATE
- Pedile a Bob que convierta la operación WRITE

**Aprendé Más:**
- Mirá ART400.SQLRPGLE para un ejemplo SQL completo
- Pedile a Bob que explique cursores SQL
- Pedile a Bob consejos de rendimiento SQL

## Próximos Pasos
- Seguí con el [Lab 4](./lab4-ibmi-mcp-mode.md) para conectividad IBM i y servidor MCP.