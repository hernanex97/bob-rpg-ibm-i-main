# Laboratorio 101-1: Conversión de RPG de Formato Fijo a Libre con Bob

## Descripción General
Aprendé cómo usar IBM Bob para analizar código RPG legacy y convertirlo de formato Fijo a formato Libre moderno en solo 15 minutos.

**Qué Vas a Construir**: Convertir una subrutina RPG de formato Fijo a formato Libre

---

## Caso de Uso: Convertir Lógica de Carga de Subfile

Vamos a convertir la subrutina `s01lod` (Cargar Subfile) de formato Fijo a formato Libre.

---

## Paso 1: Pedile a Bob que Explique el Código

**Prompt para Bob:**
```
@SAMCO/QRPGLESRC/ART200-Work_with_article.PGM.SQLRPGLE

Explicá qué hace la subrutina s01lod (líneas 102-118).
Enfocate en:
1. Qué datos lee
2. Cómo carga el subfile
3. Qué hace el bucle
Mantenelo simple y conciso.
```

**Qué Buscar:**
- Bob explica que lee del archivo ARTICLE2
- Carga 14 registros en un subfile
- Usa un contador y %EOF para controlar el bucle

---

## Paso 2: Pedile a Bob que Convierta a Formato Libre

**Prompt para Bob:**
```
Convertí la subrutina s01lod (líneas 102-118) de formato Fijo a formato Libre.

Requisitos:
- Usá Dcl-Proc en lugar de BEGSR/ENDSR
- Mantené la misma lógica
- Agregá comentarios explicando cada sección
- Usá sintaxis moderna de RPG IV

Mostrame el código convertido.
```

**Salida Esperada:**
```rpgle
// Procedimiento de Carga de Subfile
Dcl-Proc LoadSubfile;
  
  // Restaurar posición de la última lectura
  RestorePosition();
  
  // Inicializar subfile
  RRb01 = RRn01 + 1;
  opt01 = 0;
  count = 0;
  
  // Leer y cargar hasta 14 registros
  Read ARTICLE2;
  DoW Not %Eof(ARTICLE2) And count < 14;
    RRN01 += 1;
    count += 1;
    Write SFL01;
    Read ARTICLE2;
  EndDo;
  
  // Establecer indicador de fin de archivo
  sflend = %Eof(ARTICLE1);
  step01 = dsp;
  
  // Guardar posición actual
  SavePosition();
  
End-Proc;
```

---

## Paso 3: Preguntale a Bob Sobre Mejoras (4 minutos)

**Prompt para Bob:**
```
¿Qué mejoras se pueden hacer a este código convertido?
Sugerí 2-3 mejoras simples para mejor legibilidad o mantenibilidad.
```

**Sugerencias Esperadas:**
1. Extraer el número mágico 14 a una constante
2. Usar nombres de variables más descriptivos
3. Agregar manejo de errores

Si Bob no te muestra automáticamente una nueva implementación con las actualizaciones, podés pedírselo directamente.

---

## ✅ Criterios de Éxito

Completaste exitosamente este laboratorio cuando:
- [ ] Bob explicó el código original en formato Fijo
- [ ] Código convertido a formato Libre con Dcl-Proc
- [ ] Número mágico reemplazado con constante nombrada
- [ ] Entendés las diferencias entre antes/después

---

## Conclusiones Clave

1. **Bob Puede Explicar**: Usá Bob para entender código legacy rápidamente
2. **El Formato Libre es Más Claro**: La sintaxis moderna es más legible
3. **Constantes Nombradas**: Reemplazá números mágicos para mantenibilidad
4. **Cambios Incrementales**: Convertí una subrutina a la vez

---

## Pasos Extra

- Intentá convertir otra subrutina (s01chk o s01act)
- Pedile a Bob que convierta un panel completo (pnl02)

## Próximos Pasos
- Seguí con el [Lab 2](./lab2-ui-modernization-react-carbon.md) para modernización de interfaz