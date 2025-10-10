# 📦 Release – Sprint 1

El incremento al producto entregado en el **Sprint 1** consistió en el desarrollo y puesta en funcionamiento de la **estructura base del sitio web LigaDevPro**. Se completaron las siguientes vistas principales con diseño visual coherente, estructura HTML válida y estilos CSS personalizados:

- Página principal (*Landing Page / Home*)
- Formulario de Registro
- Página de Inicio de Sesión
- Sección “Quiénes Somos”
- Página **Panel** con estadísticas simuladas
- Apartado de **Gestión de Datos** (CRUD simulado para equipos)

Además, se aplicó la paleta de colores definida por el equipo, se incorporó la fuente tipográfica **Inter**, y se implementaron los componentes comunes de navegación y pie de página.

Este incremento permite navegar por el sitio y visualizar su diseño general con contenido estático representativo.

---

# 📦 Release – Sprint 2

El incremento correspondiente al **Sprint 2** estuvo enfocado en lograr la **adaptabilidad responsive del sitio completo**. Se aplicaron modificaciones en los archivos HTML y CSS para asegurar que el contenido se visualice correctamente en distintos dispositivos (PC, tabletas, móviles).

Los cambios incluyeron:

- Aplicación de *media queries* para distintos **breakpoints**
- Uso de **grillas** y **contenedores flexibles** (Bootstrap + personalización)
- Ajustes en **márgenes**, **paddings** y **tamaños de fuente** adaptables
- Verificación y prueba del sitio en resoluciones móviles y de escritorio

Como resultado, el sitio **LigaDevPro** ahora ofrece una experiencia de usuario uniforme y funcional desde cualquier dispositivo, sin pérdida de estructura ni legibilidad. Esto representa un avance significativo en términos de **calidad del producto entregado**.

---

# 📦 Release – Sprint 3
El incremento correspondiente al Sprint 3 se centró en la componentización del sitio en Angular, migrando cada sección a su respectivo componente para lograr una estructura más dinámica, modular y mantenible.

Los cambios incluyeron:

- Migración de las secciones About, Dashboard, Home, Navbar, Login y Register a componentes individuales en Angular.

- Configuración de rutas para garantizar la navegación fluida entre los distintos componentes.

- Ajustes de estilo y mejoras en la interactividad de la interfaz.

- Pruebas de usabilidad y navegación en diferentes entornos (PC y dispositivos móviles).

- Como resultado, el sistema ahora cuenta con una base sólida en Angular, lo que facilita la escalabilidad y asegura una experiencia de usuario más dinámica, atractiva y ordenada.

- Validaciones en las secciones de login y register.

---

# 📦 Release – Sprint 4
El incremento correspondiente al Sprint 4 se centró en la creación de una **API de prueba** y la implementación de servicios en Angular para consumirla mediante peticiones **GET**, logrando la comunicación entre el frontend y la capa de datos.

Los cambios incluyeron:

- Desarrollo de una API de prueba para gestionar datos de forma estructurada.  
- Creación de servicios en Angular con `HttpClient` para realizar peticiones GET.  
- Integración del servicio en un componente del frontend para mostrar datos dinámicos.

Como resultado, el sistema ahora obtiene información dinámica desde una API, lo que mejora la **interactividad**, aporta **modularidad** al proyecto y sienta las bases para futuras integraciones con APIs reales.

---

# 📦 Release – Sprint 5

El incremento correspondiente al **Sprint 5** se centró en la **implementación del backend con Django** y la **integración con el frontend Angular**, consolidando la arquitectura del sistema y estableciendo la comunicación completa entre ambas capas.

Los principales avances fueron:

- Configuración del entorno de desarrollo con Django.  
- Creación de los modelos de datos iniciales y sus migraciones.  
- Implementación de vistas, rutas y serializers para la gestión de entidades del sistema.  
- Integración del backend con el frontend mediante peticiones **GET** y **POST**.  
- Verificación del correcto flujo de datos entre Angular y la API de Django.

Como resultado, el sistema ahora cuenta con una base sólida para el backend, una API funcional y estructurada, y la conexión directa con el frontend, lo que permite expandir el proyecto con nuevas funcionalidades y persistencia real de datos.

---

# 🔄 Retrospective – Sprint 1

Durante la retrospectiva del **Sprint 1**, el equipo reflexionó sobre el trabajo realizado en la construcción de la base del sitio web **LigaDevPro**. A continuación, se resumen los principales puntos discutidos:

## ✅ Qué salió bien
- Se cumplió con el objetivo principal de desarrollar las vistas iniciales del sistema.
- La comunicación y organización del equipo fue fluida.
- El diseño y la estructura HTML/CSS lograron representar la identidad visual del proyecto.

## ⚠️ Qué podría mejorarse
- Algunos miembros del equipo encontraron dificultades para estandarizar los estilos entre secciones.
- Faltó una revisión conjunta del código antes del merge final a la rama `main`.

## 📝 Registro de la ceremonia
- **Fecha:** 18 de mayo de 2025  
- **Asistentes:** Agustin Emanuel Ceballos - Ignacio Matías Cantoni - Miguel Ivan Scaccia - Walter Rodrigo Rojas - Pablo Emanuel Peralta - Juan Manuel Machado 
- **Plan de acción:** Aplicar revisiones por pares en futuras tareas antes de integrar cambios a la rama principal.

---

# 🔄 Retrospective – Sprint 2

En la retrospectiva del **Sprint 2**, se evaluó el trabajo enfocado en lograr la adaptabilidad responsive del sitio web. Se destacan los siguientes puntos:

## ✅ Qué salió bien
- Se logró que todas las vistas del sitio funcionen correctamente en dispositivos móviles, tabletas y computadoras.
- Se aplicaron correctamente media queries y estructuras flexibles con Bootstrap.
- Las pruebas realizadas en distintos dispositivos validaron la funcionalidad responsive.

## ⚠️ Qué podría mejorarse
- Algunas clases de CSS se volvieron repetitivas al ajustar el responsive.
- Faltó planificación al comienzo del sprint para dividir tareas más equitativamente.

## 📝 Registro de la ceremonia
- **Fecha:** 8 de junio de 2025  
- **Asistentes:** Agustin Emanuel Ceballos - Ignacio Matías Cantoni - Miguel Ivan Scaccia - Walter Rodrigo Rojas - Pablo Emanuel Peralta - Juan Manuel Machado 
- **Plan de acción:** Consolidar clases reutilizables para estilos responsive y planificar más detalladamente la distribución de tareas al iniciar el Sprint 3.

---

# 🔄 Retrospective – Sprint 3

Durante la retrospectiva del Sprint 3, el equipo reflexionó sobre el trabajo realizado en la migración a componentes de Angular.

## ✅ Qué salió bien

- Se cumplió con el objetivo de migrar todas las secciones planificadas a componentes.
- La organización del trabajo permitió avanzar de manera ordenada en cada módulo.
- La comunicación entre los integrantes se mantuvo constante, resolviendo dudas técnicas rápidamente.
- El uso de ramas específicas para cada componente evitó conflictos al momento de integrar cambios.

## ⚠️ Qué podría mejorarse

- Algunos integrantes encontraron dificultades iniciales con la configuración de rutas en Angular.
- Faltó mayor documentación en los commits sobre cambios específicos realizados.
- Hubo pequeños retrasos en la migración de Login y Register por problemas de dependencias.

## 📝 Registro de la ceremonia

Fecha: 28 de junio de 2025

Asistentes: Agustín Emanuel Ceballos – Ignacio Matías Cantoni – Miguel Iván Scaccia – Walter Rodrigo Rojas – Pablo Emanuel Peralta – Juan Manuel Machado

Plan de acción:

- Realizar una revisión conjunta de la configuración de rutas antes de cerrar el próximo Sprint.

- Fortalecer las pruebas de integración para detectar conflictos de dependencias con antelación.

---

# 🔄 Retrospective – Sprint 4
Durante la retrospectiva del **Sprint 4**, el equipo reflexionó sobre el trabajo realizado en la integración de la API y el consumo de servicios en Angular. A continuación, se resumen los principales puntos discutidos:

## ✅ Qué salió bien
- Se logró implementar la API de prueba y conectarla exitosamente con el frontend.  
- La modularidad del código mejoró, facilitando escalabilidad y mantenibilidad.  
- Buena comunicación del equipo para resolver impedimentos rápidamente.  

## ⚠️ Qué podría mejorarse
- Documentar con detalle los endpoints y el flujo de datos. 

## 📝 Registro de la ceremonia
- **Fecha:** 15 de septiembre de 2025  
- **Asistentes:** Agustín Emanuel Ceballos - Ignacio Matías Cantoni - Miguel Iván Scaccia - Walter Rodrigo Rojas - Pablo Emanuel Peralta - Juan Manuel Machado  
- **Plan de acción:** Mejorar la documentación técnica y mejoras futuras mediante el uso de APIs externas.

---

# 🔄 Retrospective – Sprint 5

Durante la retrospectiva del **Sprint 5**, el equipo analizó los avances logrados con la integración del backend Django y la conexión con Angular. Se destacaron mejoras significativas en la organización del código y en la coordinación de tareas técnicas.

## ✅ Qué salió bien
- Se logró con éxito la configuración e integración del backend con el frontend.  
- La comunicación entre los integrantes fue fluida y constante.  
- Se cumplieron los objetivos planificados dentro del tiempo estipulado.  
- Se mejoró la comprensión general del trabajo con frameworks (**Django + Angular**).  

## ⚠️ Qué podría mejorarse
- En algunos casos se presentaron dificultades para resolver conflictos entre dependencias del entorno.    
- Se propone destinar más tiempo a pruebas de integración entre módulos.  

## 📝 Registro de la ceremonia
- **Fecha:** 15 de octubre de 2025  
- **Asistentes:** Agustin Emanuel Ceballos - Ignacio Matías Cantoni - Miguel Ivan Scaccia - Walter Rodrigo Rojas - Pablo Emanuel Peralta - Juan Manuel Machado  
- **Plan de acción:** Mejorar la gestión de dependencias y continuar optimizando la comunicación entre los equipos frontend y backend.  