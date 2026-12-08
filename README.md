# 🚗 AutoLog — Asistente Inteligente de Mantenimiento Vehicular

**AutoLog** es una aplicación web (*Single-Page Application*) diseñada para ayudar a cualquier conductor —especialmente a personas sin conocimientos avanzados de mecánica— a llevar el control preventivo de su automóvil de forma clara, visual y sin necesidad de crear cuentas ni instalar programas.

🌐 **Aplicación en línea:** [https://autologweb.netlify.app/](https://autologweb.netlify.app/)

---

## ✨ Funcionalidades principales

- **Selección de vehículo con ficha precargada:** Catálogo con modelos populares en México y Latinoamérica (Nissan, Chevrolet, Volkswagen, Toyota, Honda, Kia, Hyundai, Mazda, SEAT) más una opción **Personalizado** para cualquier otro automóvil. Precarga automáticamente viscosidad de aceite, intervalo de cambio, capacidad de cárter, presión de llantas (PSI), batería, tipo de motor y combustible.
- **Tablero unificado + Calculadora de Aceite:**
  - Semáforo de salud del aceite (`Al día`, `Próximo cambio`, `Urgente`) con barra de porcentaje de desgaste consumido.
  - Barra deslizante interactiva (*¿Cuántos kilómetros manejas al día aproximadamente?*) que estima la **fecha exacta** del próximo cambio de aceite.
  - Botón **📅 Recordatorio** sincronizado en tiempo real con la fecha calculada para agendar el servicio directamente en **Google Calendar**.
- **Control de Combustible y Rendimiento:** Registro de cargas de gasolina (litros, precio/litro, odómetro y estación) con cálculo automático de rendimiento (`km/L`), costo por kilómetro (`$/km`) y gasto acumulado.
- **Bitácora de Mantenimiento:** Historial de servicios (aceite y filtro, frenos, filtros, llantas, batería, A/C, bujías, anticongelante) con seguimiento del último servicio por categoría.
- **Ficha Técnica y Guía Preventiva:** Especificaciones de fábrica del vehículo y tabla de intervalos preventivos por kilometraje y tiempo.
- **🔍 Datos Curiosos | Aprende al Volante:** Carrusel continuo con consejos verificados (PROFECO, SAE, Brembo, Michelin, NGK, EPA, NHTSA, ASE, entre otros) y modal de lectura detallada.
- **Modo Claro y Modo Oscuro + Diseño Responsivo:** Interfaz adaptada tanto para computadora como para teléfono celular, con botones de acción rápida optimizados para pantalla táctil.
- **Persistencia local y respaldo:** Todos los datos se almacenan en `localStorage` del navegador sin requerir servidores ni contraseñas, e incluye exportación e importación en formato `.json`.

---

## 🛠️ Tecnologías utilizadas

- **HTML5** semántico (estructura de aplicación de una sola página en `index.html`).
- **CSS3** moderno con variables CSS (`:root` y `[data-theme="dark"]`), CSS Grid, Flexbox, animaciones (`@keyframes`) y diseño responsivo (*Mobile-First*).
- **JavaScript (ES6+)** puro (*Vanilla JS*) sin dependencias externas ni *frameworks*, encargado del estado, cálculos, renderizado dinámico y persistencia en `localStorage`.
- **Gráficos vectoriales SVG** integrados para las siluetas de carrocería (sedán, hatchback, SUV, pickup y genérico).
- **Google Fonts** (`Plus Jakarta Sans` y `JetBrains Mono`).
- **Netlify** para alojamiento estático gratuito.

---

## 🚀 Cómo ejecutar el proyecto localmente

Este proyecto no requiere Node.js, bases de datos ni compilación. Puedes ejecutarlo en menos de 1 minuto siguiendo cualquiera de estas dos opciones:

### Opción 1: Abrir directamente en el navegador (más rápida)
1. Descarga o clona este repositorio:
   ```bash
   git clone <URL_DEL_REPOSITORIO>
   ```
2. Entra a la carpeta del proyecto.
3. Haz doble clic sobre el archivo **`index.html`** para abrirlo en Google Chrome, Microsoft Edge, Firefox o Safari.

### Opción 2: Con servidor local (opcional)
Si deseas servirlo mediante HTTP local:
```bash
# Con Python 3
python -m http.server 8080

# O con Node.js
npx serve .
```
Después abre `http://localhost:8080` en tu navegador.

### Cómo probar el prototipo
1. En la pantalla inicial, selecciona **Marca**, **Modelo**, **Año** e ingresa el **Odómetro actual** (por ejemplo: *Chevrolet Onix 2023, 45,000 km*).
2. Presiona **Comenzar a usar AutoLog**.
3. En la pestaña **Inicio**, desliza la barra de kilómetros diarios para ver cambiar la fecha estimada y prueba el botón **📅 Recordatorio**.
4. Prueba las acciones rápidas **⛽ Cargar Gasolina** y **🔧 Registrar Servicio**, así como el cambio de tema **🌙 / ☀️** en la esquina superior derecha.

---

## 📂 Estructura del repositorio

```text
├── index.html      # Código fuente completo de la aplicación (HTML + CSS + JS)
├── autolog.html    # Copia sincronizada de respaldo
├── README.md       # Documentación del proyecto
└── .gitignore      # Exclusión de archivos temporales del sistema
```

---

## 🔒 Seguridad y privacidad

- El repositorio **no contiene contraseñas, llaves de API (`API keys`), tokens ni datos personales reales**.
- Toda la información ingresada por el usuario (kilometraje, cargas de gasolina, servicios) se guarda únicamente de forma local en su propio navegador mediante `localStorage`.

---

## 🤖 Declaración de uso de Inteligencia Artificial

Durante el desarrollo de este proyecto se utilizaron herramientas de Inteligencia Artificial como apoyo técnico y de diseño, manteniendo supervisión y validación humana en cada iteración:

- **Antigravity (Google Deepmind / modelos Gemini):** Utilizada para:
  - Asistencia en la refactorización del código en `index.html` (estructura modular en JavaScript, diseño responsivo móvil/escritorio, modo claro/oscuro).
  - Generación de las siluetas SVG de los vehículos y optimización de la interfaz visual.
  - Sincronización del cálculo de kilómetros diarios con los enlaces dinámicos de Google Calendar.
  - Apoyo en la redacción de la documentación técnica (`README.md` y estructura del reporte final).

---

## 📄 Licencia

Proyecto académico desarrollado con fines educativos.
