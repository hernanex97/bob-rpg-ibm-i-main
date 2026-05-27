# Laboratorios de Modernización IBM i 101 - Primeros Pasos con Bob

Bifurcado de [EMEA IBM i with Bob](https://github.ibm.com/ClientEngineering/bob/tree/main/LABs/IBM-i-Application-Modernization-with-Bob). ¡Gracias al equipo de EMEA!

## Descripción General

Seis laboratorios prácticos para aprender la modernización de IBM i utilizando el asistente de IA IBM Bob. Cada laboratorio se enfoca en un caso de uso práctico que podés completar rápidamente.

La aplicación SAMCO es un sistema simple de gestión de pedidos. Tiene una interfaz de pantalla verde y código RPG de más de 20 años de antigüedad. ¡Es un buen ejemplo de un sistema que podría beneficiarse de la modernización en la plataforma IBM i!

![alt text](assets/green-screen-to-react.png)

---

## 🎯 Los Laboratorios

### Laboratorio 101-0: Descubrí la Aplicación SAMCO
**Tiempo**: 15 minutos | **Archivo**: [lab0-rpg-project-introduction.md](lab0-rpg-project-introduction.md)

**Qué Vas a Hacer:**
- Pedirle a Bob que explique el propósito y estructura de la aplicación SAMCO
- Comprender las reglas de negocio (IVA, pedidos, eliminaciones lógicas)
- Aprender el patrón panel-paso usado en programas interactivos
- Rastrear el flujo completo de creación de pedidos

**Caso de Uso**: Usar Bob como herramienta de descubrimiento para entender código legacy antes de modernizarlo

---

### Laboratorio 101-1: Conversión de RPG de Formato Fijo a Libre
**Tiempo**: 15 minutos | **Archivo**: [lab1-rpg-documentation-fixed-to-free.md](lab1-rpg-documentation-fixed-to-free.md)

**Qué Vas a Hacer:**
- Pedirle a Bob que explique código RPG legacy
- Convertir una subrutina de formato Fijo a formato Libre
- Reemplazar números mágicos con constantes nombradas

**Caso de Uso**: Convertir la lógica de carga de subfile (s01lod) a RPG moderno

---

### Laboratorio 101-2: Construir una Lista Simple de Artículos
**Tiempo**: 15 minutos | **Archivo**: [lab2-ui-modernization-react-carbon.md](lab2-ui-modernization-react-carbon.md)

**Qué Vas a Hacer:**
- Pedirle a Bob que te muestre el diseño de pantalla verde
- Crear datos de ejemplo con la ayuda de Bob
- Construir una tabla web moderna con búsqueda

**Caso de Uso**: Mostrar artículos en un navegador web usando Carbon Design System

---

### Laboratorio 101-3: Convertir RLA a SQL
**Tiempo**: 15 minutos | **Archivo**: [lab3-dds-to-sql-rla-refactoring.md](lab3-dds-to-sql-rla-refactoring.md)

**Qué Vas a Hacer:**
- Pedirle a Bob que explique una operación CHAIN
- Convertirla a SQL SELECT
- Usar JOIN para obtener datos relacionados en una sola consulta

**Caso de Uso**: Convertir la búsqueda de artículos de RLA a SQL con JOIN

---

### Laboratorio 101-4: IBM Bob con IBM i MCP
**Tiempo**: 15 minutos | **Carpeta**: [lab4/](./lab4/)

**IMPORTANTE**: Se requiere configuración del instructor para reservar y configurar IBM i TechZone

**Qué Vas a Hacer:**
- Cómo configurar Bob para desarrollo IBM i con MCP y modos
- Cómo usar modos de agente de IA específicos de IBM i
- Cómo consultar sistemas IBM i usando lenguaje natural
- Cómo aprovechar herramientas pre-construidas de IBM i

**Caso de Uso**: Personalizar Bob para desarrollo IBM i y aprovechar herramientas específicas de IBM i

---

### Laboratorio 101-5: Asistente Ansible para Gestión de PTF
**Tiempo**: 20 minutos | **Archivo**: [lab5-ansible-ptf-management.md](lab5-ansible-ptf-management.md)

Nota: funciona pero está en pruebas para optimización

**Qué Vas a Hacer:**
- Configurar Bob con experiencia en Ansible para IBM i
- Generar playbooks automatizados de verificación de actualización de PTF
- Crear informes de cumplimiento para administradores de sistemas
- Explorar escenarios de AIOps para entornos IBM i

**Caso de Uso**: Abordar la escasez de habilidades en DevOps de IBM i mediante automatización de sistemas asistida por IA y gestión de PTF




## 🚀 Inicio Rápido

### Requisitos Previos
- VS Code con este proyecto abierto
- Asistente de IA IBM Bob disponible
- Para el Laboratorio 2: Node.js instalado

### Comenzar Cualquier Laboratorio
1. Abrí el archivo markdown del laboratorio
2. Seguí los pasos en orden
3. Copiá los prompts y preguntale a Bob
4. Revisá las respuestas de Bob
5. Completá los criterios de éxito

---

## 💡 Cómo Usar Estos Laboratorios

### Trabajando con Bob

Cada laboratorio tiene **prompts específicos** para preguntarle a Bob. Por ejemplo:

```
@SAMCO/QRPGLESRC/ART200-Work_with_article.PGM.SQLRPGLE

Explicá qué hace la subrutina s01lod (líneas 102-118).
```

**Consejos:**
- ✅ Copiá el prompt exactamente como se muestra
- ✅ Incluí la referencia de archivo @ cuando se especifique
- ✅ Leé la respuesta de Bob cuidadosamente
- ✅ Hacé preguntas de seguimiento si algo no está claro

---

## 📚 Qué Vas a Aprender

### Habilidades del Laboratorio 1
- Comprender código RPG legacy
- Conversión de formato Fijo a Libre
- Usar procedimientos en lugar de subrutinas
- Constantes nombradas para mantenibilidad

### Habilidades del Laboratorio 2
- Visualizar diseños de pantalla verde
- Crear datos de ejemplo
- Construir interfaces web modernas
- Usar componentes de Carbon Design System

### Habilidades del Laboratorio 3
- Comprender operaciones RLA
- Convertir a SQL
- Usar JOINs para datos relacionados
- Beneficios de rendimiento de SQL

### Habilidades del Laboratorio 4
- Comenzar con MCP e IBM i
- Comprender modos de IBM i
- Usar herramientas en IBM i
- Usar Bob cli y shell para automatizar tareas de IBM i

### Habilidades del Laboratorio 5
- Configurar modos personalizados de Bob para dominios especializados
- Automatización Ansible para sistemas IBM i
- Gestión de PTF e informes de cumplimiento
- Estrategias de automatización AIOps y DevOps
- Abordar la escasez de habilidades con asistencia de IA

---

## 🎓 Ruta de Aprendizaje

**Orden Recomendado:**

```
Comenzá Acá
    ↓
Lab 101-0 (Descubrir SAMCO)
    ↓
Lab 101-1 (Fundamentos de RPG)
    ↓
Lab 101-3 (Conversión SQL)
    ↓
Lab 101-2 (Interfaz Web)
    ↓
Lab 101-4 (IBM i MCP)
    ↓
Lab 101-5 (Automatización Ansible)
    ↓
¡Listo! 🎉
```

**¡O comenzá con el Lab 2** si querés ver primero la interfaz web!

---

## ✅ Criterios de Éxito

### Lab 0
- [ ] Bob explicó el propósito y áreas funcionales de SAMCO
- [ ] Reglas de negocio comprendidas (IVA, eliminaciones lógicas, ciclo de vida del pedido)
- [ ] Patrón panel-paso explicado
- [ ] Flujo de creación de pedidos rastreado
- [ ] Diferencias entre RLA y SQL comprendidas

### Lab 1
- [ ] Bob explicó el código en formato Fijo
- [ ] Código convertido a formato Libre
- [ ] Número mágico reemplazado con constante

### Lab 2
- [ ] Diseño de pantalla verde visualizado
- [ ] Datos de ejemplo creados
- [ ] Lista de artículos se muestra en el navegador
- [ ] La búsqueda funciona

### Lab 3
- [ ] Operación CHAIN explicada
- [ ] Convertida a SQL SELECT
- [ ] JOIN agregado para datos relacionados
- [ ] Beneficios comprendidos

### Lab 4
- [ ] MCP configurado para IBM i
- [ ] Modo personalizado creado
- [ ] Herramientas de IBM i accedidas vía Bob
- [ ] Consultas en lenguaje natural ejecutadas

### Lab 5
- [ ] Modo Ansible para IBM i configurado
- [ ] Playbook de actualización de PTF generado
- [ ] Informe de cumplimiento creado
- [ ] Escenarios de automatización explorados

---

## 🔧 Solución de Problemas

### ¿Bob No Responde?
- Verificá tu conexión
- Intentá reformular la pregunta
- Asegurate de que las referencias de archivos sean correctas

### Lab 2 - ¿npm install falla?
```bash
cd article-management-web
rm -rf node_modules package-lock.json
npm install
```

### Lab 3 - ¿Errores de sintaxis SQL?
- Revisá el archivo ART400.SQLRPGLE para ejemplos funcionales
- Pedile a Bob que explique el error

---

## 📖 Archivos de Referencia

Estos archivos se usan en los laboratorios:

| Archivo | Usado En | Propósito |
|---------|----------|-----------|
| `SAMCO/QRPGLESRC/ART200-Work_with_article.PGM.SQLRPGLE` | Lab 1, 3 | Programa RPG legacy |
| `SAMCO/QDDSSRC/ART200D-Work_with_Article.DSPF` | Lab 2 | Definición de pantalla verde |
| `SAMCO/QRPGLESRC/ART400.SQLRPGLE` | Lab 3 | Ejemplo SQL moderno |
| `article-management-web/` | Lab 2 | Aplicación React |

---

## 🎯 Después de Completar los Laboratorios

### ¿Qué Sigue?

**Expandí Tus Habilidades:**
- Convertí más subrutinas en ART200
- Agregá edición/eliminación a la interfaz web
- Convertí más operaciones RLA a SQL

**Aplicalo a Tu Código:**
- Identificá patrones similares en tus aplicaciones
- Comenzá con cambios pequeños y de bajo riesgo
- Usá Bob para ayudar con las conversiones

**Aprendé Más:**
- Explorá el programa de servicio ART400 completo
- Estudiá la aplicación React completa
- Revisá el directorio modernization-plan/

---

## 💬 Obteniendo Ayuda

**Preguntale a Bob:**
- "Explicame este código"
- "¿Cómo convierto esto a formato Libre?"
- "¿Cuál es el equivalente SQL de esta operación RLA?"
- "Mostrame un ejemplo de..."

**Preguntas Comunes:**

**P: ¿Necesito un sistema IBM i?**
R: No para el Lab 2. Los Labs 1 y 3 funcionan solo con archivos de código.

**P: ¿Puedo saltear laboratorios?**
R: ¡Sí! Cada laboratorio es independiente.

**P: ¿Cuánto tiempo lleva realmente cada laboratorio?**
R: 15 minutos si seguís los prompts. ¡Tomate más tiempo si querés explorar!

---

## 📝 Formato del Laboratorio

Cada laboratorio sigue esta estructura simple:

1. **Descripción General** - Qué vas a construir
2. **Requisitos Previos** - Qué necesitás
3. **Caso de Uso** - El ejemplo práctico
4. **Pasos** - 4-5 pasos simples con prompts para Bob
5. **Criterios de Éxito** - Cómo saber que terminaste
6. **Conclusiones Clave** - Qué aprendiste
7. **Próximos Pasos** - A dónde ir desde acá

---

## 🌟 Consejos para el Éxito

1. **Seguí los Prompts**: Están diseñados para funcionar con Bob
2. **Leé las Respuestas de Bob**: No solo copies código, entendelo
3. **Un Paso a la Vez**: Completá cada paso antes de seguir
4. **Hacé Preguntas**: Bob está ahí para ayudar - ¡usalo!
5. **Divertite**: ¡La modernización no tiene que dar miedo!

---

## 📊 Desglose de Tiempo

| Lab | Config. | Pasos | Revisión | Total |
|-----|---------|-------|----------|-------|
| Lab 0 | 1 min | 11 min | 3 min | 15 min |
| Lab 1 | 2 min | 10 min | 3 min | 15 min |
| Lab 2 | 2 min | 10 min | 3 min | 15 min |
| Lab 3 | 2 min | 10 min | 3 min | 15 min |
| Lab 4 | 2 min | 10 min | 3 min | 15 min |
| Lab 5 | 3 min | 14 min | 3 min | 20 min |
| **Los 6** | | | | **95 min** |

---

## 🎉 ¡Felicitaciones!

Después de completar estos laboratorios, vas a saber cómo:
- ✅ Usar Bob para entender y modernizar código RPG
- ✅ Construir interfaces web modernas para aplicaciones IBM i
- ✅ Convertir operaciones RLA a SQL
- ✅ Aplicar estos patrones a tu propio código

**¡Seguí aprendiendo y modernizando!** 🚀

---

## 🏗️ Construyendo y Probando SAMCO en IBM i

¿Querés construir y probar la aplicación SAMCO de pantalla verde real en tu sistema IBM i? Seguí estos pasos.

Documentación preliminar: La construcción con vscode aún no está documentada. La gestión de dependencias se realiza mediante Tobi y no está 100% documentada todavía, pero la aplicación puede compilar y será funcional: algunos programas pueden no funcionar debido a dependencias faltantes.

### Requisitos Previos

- Sistema IBM i (7.3 o superior recomendado)
- VS Code con extensión [Code for IBM i](https://marketplace.visualstudio.com/items?itemName=HalcyonTechLtd.code-for-ibmi)
- Acceso SSH a IBM i
- Perfil de usuario con autoridades apropiadas (*ALLOBJ o derechos de creación de objetos)
- Herramienta de construcción [Tobi](https://ibm.github.io/ibmi-tobi/#/) instalada: `/QOpenSys/pkgs/bin/makei`

### Construyendo la Aplicación

**1. Instalar Tobi en IBM i** (si no está ya instalado):
```bash
# SSH a tu sistema IBM i
yum install ibmi-tobi
```

**2. Opcional - Configurar Conexión de VS Code:**
- Instalá la extensión "Code for IBM i" en VS Code
- Presioná `F1` → "IBM i: New Connection"
- Ingresá tu hostname de IBM i, nombre de usuario y contraseña
- Conectate a tu sistema

**3. Crear Biblioteca Destino:**

```bash
# Crear biblioteca destino
CRTLIB LIB(SAMCO) TEXT('SAMCO Application')
```
o
```bash
# En IBM i PASE (shell)
system "CRTLIB LIB(SAMCO) TEXT('SAMCO Application')"
```
**4. Clonar y Abrir Proyecto:**
```bash
# En terminal de VS Code / shell en IBM i
cd /home/TUUSUARIO
git clone https://github.com/bmarolleau/IBM-i-Application-Modernization-with-Bob
cd IBM-i-Application-Modernization-with-Bob/SAMCO
```

**5. Construir la aplicación**
```bash
# SSH a IBM i
cd /home/TUUSUARIO/IBM-i-Application-Modernization-with-Bob/SAMCO
export lib1=SAMCO
system "addlible SAMCO"
/QOpenSys/pkgs/bin/makei build
```

El proceso de construcción compila todos los tipos de fuente: RPG, COBOL, CL, DDS, SQL, etc.

**5. Poblar tablas Db2**

Usá [SAMCO/POPULATE_SAMCO_TABLES.sql](./SAMCO/POPULATE_SAMCO_TABLES.sql) para poblar las tablas con datos de ejemplo. Podés ejecutar esto desde IBM i Navigator o desde IBM i Access Client Solutions.

### Probando la Aplicación de Pantalla Verde

**1. Iniciar una Sesión 5250:**
- Usá tu emulador 5250 preferido (ACS, TN5250, etc.)
- Iniciá sesión en tu sistema IBM i

**2. Configurar Lista de Bibliotecas:**
```
ADDLIBLE LIB(SAMCO)
```

**3. Ejecutar Programas Clave:**

| Programa | Descripción | Comando |
|----------|-------------|---------|
| `SAMMNU` | Menú Principal SAMCO | `GO SAMCO/SAMMNU` |
| `ART200` | Trabajar con Artículos | `CALL SAMCO/ART200` |
| `ORD200` | Trabajar con Pedidos | `CALL SAMCO/ORD200` |
| `CUS200` | Trabajar con Clientes | `CALL SAMCO/CUS200` |

**4. Navegar la Interfaz:**
- Usá las teclas de función (F3=Salir, F5=Actualizar, F6=Agregar, etc.)
- Probá operaciones CRUD (Crear, Leer, Actualizar, Eliminar)
- Explorá las pantallas de subfile

### Referencia Rápida

```bash
# Construir proyecto completo
/QOpenSys/pkgs/bin/makei build

# Construir componente específico
/QOpenSys/pkgs/bin/makei c -f QRPGLESRC/ART200.PGM.SQLRPGLE

# Limpiar artefactos de construcción
/QOpenSys/pkgs/bin/makei clean
```

**Próximos Pasos:** Una vez que la aplicación de pantalla verde esté funcionando, ¡probá los laboratorios de modernización para ver cómo Bob puede ayudar a transformarla en una aplicación web moderna!

---

## 📚 Recursos Adicionales

- **Documentación de IBM Bob**: Preguntale a Bob "¿Cómo te uso efectivamente?"
- **Carbon Design System**: https://carbondesignsystem.com/
- **RPG Cafe**: https://www.rpgpgm.com/

---

*¡Estos laboratorios están diseñados para principiantes. No se requiere experiencia previa en modernización!*
