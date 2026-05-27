# Laboratorio 101-2: Construir una Lista Simple de Artículos con React & Carbon

## Descripción General
Usá IBM Bob para crear una interfaz web moderna para mostrar artículos desde cero en 20 minutos. No se necesita conexión a IBM i - vamos a usar datos de ejemplo.

**Qué Vas a Construir**: Una aplicación React independiente con lista de artículos y funcionalidad de búsqueda

---

## Requisitos Previos
- Node.js instalado (v18+)
- Comprensión básica de desarrollo web

---

## Caso de Uso: Mostrar Lista de Artículos

Vamos a crear una aplicación React completa desde cero que muestre artículos en una tabla con funcionalidad de búsqueda, similar a la pantalla verde pero moderna y responsiva.

---

## Paso 0: Crear un Nuevo Proyecto React

**Prompt para Bob:**
```
Creá un nuevo proyecto React + TypeScript usando Vite con Carbon Design System.

Requisitos:
- Nombre del proyecto: article-list-app
- Usá Vite para desarrollo rápido
- Incluí TypeScript
- Instalá Carbon Design System (@carbon/react)
- Instalá estilos de Carbon
- Configurá estructura básica del proyecto

Creá el proyecto en el directorio actual.
```

**Salida Esperada:**
Bob crea un nuevo proyecto React con:
- Configuración de Vite
- Configuración de TypeScript
- Carbon Design System instalado
- Estructura de carpetas básica (src/, public/, etc.)

**Alternativa Manual (si es necesario):**
```bash
npm create vite@latest article-list-app -- --template react-ts
cd article-list-app
npm install
npm install @carbon/react @carbon/styles
```

---

## Paso 1: Pedile a Bob que Muestre el Diseño de Pantalla Verde

**Prompt para Bob:**
```
@SAMCO/QDDSSRC/ART200D-Work_with_Article.DSPF

Mostrame cómo se ve la pantalla de lista de artículos (SFL01).
Dibujala como arte ASCII mostrando:
- El encabezado "Work with Articles"
- Encabezados de columna (Opt, Id, Description, Fam, Del)
- 3 filas de ejemplo de datos
- Mantenelo simple
```

**Qué Buscar:**
- Bob te muestra un diseño de pantalla de 24x80 caracteres
- Ves la estructura de columnas
- Entendés qué datos se muestran

---

## Paso 2: Pedile a Bob que Cree Datos de Ejemplo

**Prompt para Bob:**
```
Creá un archivo TypeScript con 10 artículos de ejemplo basados en la estructura ART400.

Cada artículo debe tener:
- id (6 caracteres como "ART001")
- description (50 caracteres)
- familyCode (3 caracteres como "ELE")
- familyDescription (como "Electronics")
- salePrice (número)
- stock (número)

Guardalo como: article-list-app/src/data/sampleArticles.ts
```

**Salida Esperada:**
Bob crea un archivo con datos de ejemplo que podés usar para desarrollo.

---

## Paso 3: Pedile a Bob que Cree el Componente de Lista de Artículos

**Prompt para Bob:**
```
Creá un componente React que muestre artículos en un DataTable de Carbon.

Requisitos:
- Usá el componente DataTable de Carbon Design System
- Mostrá columnas: ID, Description, Family, Price, Stock
- Agregá un cuadro de búsqueda en la parte superior
- Usá los datos de ejemplo de sampleArticles.ts
- Mantenelo simple - solo mostrar, sin editar/eliminar todavía

Guardalo como: article-list-app/src/components/SimpleArticleList.tsx
```

**Salida Esperada:**
Bob crea un componente con:
- DataTable de Carbon
- Funcionalidad de búsqueda
- Datos de ejemplo mostrados

---

## Paso 4: Pedile a Bob que Configure la Aplicación Principal

**Prompt para Bob:**
```
Actualizá article-list-app/src/App.tsx para mostrar el componente SimpleArticleList.

Requisitos:
- Importá estilos de Carbon (@carbon/styles/css/styles.css)
- Importá el componente SimpleArticleList
- Mostralo en la aplicación principal con Carbon Theme
- Agregá un título "Article Management"
- Usá el tema blanco de Carbon
```

**Salida Esperada:**
Bob actualiza App.tsx para mostrar tu nuevo componente.

---

## Paso 5: Ejecutar y Probar

**Ejecutar la aplicación:**
```bash
cd article-list-app
npm run dev
```

**Probarla:**
1. Abrí el navegador en http://localhost:5173 (o la URL mostrada en la terminal)
2. Mirá la lista de artículos mostrada
3. Probá el cuadro de búsqueda
4. Verificá que los datos se muestren correctamente
5. Probá el diseño responsivo redimensionando el navegador

---

## ✅ Criterios de Éxito

Completaste exitosamente este laboratorio cuando:
- [ ] Nuevo proyecto React creado desde cero
- [ ] Podés ver el diseño de pantalla verde (Paso 2)
- [ ] Archivo de datos de ejemplo creado
- [ ] Lista de artículos se muestra en el navegador
- [ ] Funcionalidad de búsqueda funciona
- [ ] Tabla muestra todas las columnas correctamente
- [ ] Aplicación se ejecuta independientemente

---

## Qué Construiste

```
┌─────────────────────────────────────────┐
│     Article Management (Web Moderna)    │
├─────────────────────────────────────────┤
│ Buscar: [____________]                  │
├─────────────────────────────────────────┤
│ ID     │ Descripción      │ Familia│... │
├────────┼──────────────────┼────────┼────┤
│ ART001 │ Laptop Computer  │ ELE    │... │
│ ART002 │ Office Chair     │ FUR    │... │
│ ART003 │ Printer          │ ELE    │... │
└─────────────────────────────────────────┘
```

**vs. Pantalla Verde:**
```
┌────────────────────────────────────────┐
│ Work with Articles          12/15/2025 │
│ Opt  Id     Description         Fam    │
│ [_]  000001 Laptop Computer     ELE    │
│ [_]  000002 Office Chair        FUR    │
│ [_]  000003 Printer             ELE    │
└────────────────────────────────────────┘
```

---

## Conclusiones Clave

1. **Desarrollo Independiente**: Creaste una aplicación React completa desde cero
2. **Bob Ayuda a Visualizar**: Pedile a Bob que te muestre la pantalla legacy
3. **Primero Datos de Ejemplo**: Comenzá con datos simulados, conectá a API real después
4. **Componentes Carbon**: Componentes de interfaz pre-construidos y profesionales
5. **Desarrollo Incremental**: Comenzá simple, agregá características después

---

## Estructura del Proyecto

Después de completarlo, tu proyecto debería verse así:
```
article-list-app/
├── src/
│   ├── components/
│   │   └── SimpleArticleList.tsx
│   ├── data/
│   │   └── sampleArticles.ts
│   ├── App.tsx
│   └── main.tsx
├── package.json
└── vite.config.ts
```

---

## Pasos Extra

**Agregar Más Características (Opcional):**
- Pedile a Bob que agregue un botón "Crear Artículo"
- Pedile a Bob que agregue acciones de fila (Editar, Eliminar)
- Pedile a Bob que agregue paginación
- Pedile a Bob que agregue ordenamiento y filtrado

**Conectar a Datos Reales:**
- Creá un backend de API REST (ver Lab 101-3)
- Pedile a Bob que conecte el componente a la API real
- Reemplazá datos de ejemplo con llamadas a API

**Desplegá Tu Aplicación:**
- Pedile a Bob que te ayude a construir para producción (`npm run build`)
- Desplegá en Vercel, Netlify o tu hosting preferido

**Probalo Vos Mismo:**
- Modificá los datos de ejemplo
- Cambiá las columnas mostradas
- Agregá estilos personalizados
- Implementá alternancia de modo oscuro

## Próximos Pasos
- Seguí con el [Lab 3](./lab3-dds-to-sql-rla-refactoring.md) para refactorización de RLA a SQL.