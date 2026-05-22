# 🐾 Reconocimiento de Imágenes con IA

Aplicación web que clasifica imágenes de animales usando el modelo preentrenado **MobileNet**, construida con **ml5.js** y **p5.js**.

---

## 🖼️ ¿Qué hace?

Permite seleccionar una imagen de un animal desde un menú desplegable y muestra automáticamente la descripción detectada por la IA junto con su porcentaje de confianza, todo renderizado sobre el canvas.

---

## 🐶 Imágenes incluidas

El proyecto incluye **5 imágenes de animales** listas para clasificar:

| Imagen       | Animal   |
|--------------|----------|
| perro.jpg    | 🐶 Perro |
| lobo.jpg     | 🐺 Lobo  |
| leon.jpg     | 🦁 León  |
| gato.jpg     | 🐱 Gato  |
| zorro.jpg    | 🦊 Zorro |

---

## 🛠️ Tecnologías usadas

- **[ml5.js](https://ml5js.org/)** `v1` — Clasificación de imágenes con MobileNet
- **[p5.js](https://p5js.org/)** `v1.11.13` — Renderizado de imágenes en canvas
- **HTML / CSS / JavaScript** — Sin frameworks adicionales

> 🧠 El modelo **MobileNet** es una red neuronal preentrenada con millones de imágenes. No requiere entrenamiento propio — se descarga automáticamente desde internet al cargar la página.

---

## 📁 Estructura del proyecto

```
reconocimiento-imagenes/
├── index.html
├── css/
│   └── style.css
└── images/
    ├── perro.jpg
    ├── lobo.jpg
    ├── leon.jpg
    ├── gato.jpg
    └── zorro.jpg
```

---

## 🚀 Cómo usar

1. Clona o descarga el repositorio:
   ```bash
   git clone https://github.com/tu-usuario/reconocimiento-imagenes.git
   ```

2. Abre el proyecto con un servidor local (necesario para cargar las imágenes y el modelo correctamente):

   **Opción A — VS Code:**
   Instala la extensión **Live Server** y haz clic en *"Open with Live Server"*. La URL local que genera (ej. `http://127.0.0.1:5500`) es la que usarás.

   **Opción B — Python:**
   ```bash
   python -m http.server 8000
   ```
   Tu URL local será algo como `http://127.0.0.1:8000`.

   > 💡 **¿No sabes cuál es tu IP?** Abre el **CMD** y ejecuta:
   > ```
   > ipconfig
   > ```
   > Busca la línea **Dirección IPv4** (algo como `192.168.1.X`) y arma tu URL así:
   > ```
   > http://192.168.1.X:5500
   > ```

3. Abre tu URL local en Chrome.

4. Selecciona un animal del menú desplegable y observa cómo la IA lo clasifica al instante.

> ⚠️ **Nota:** No abras el `index.html` con doble clic (`file://`). El modelo MobileNet se carga desde internet y las imágenes necesitan un servidor para funcionar correctamente.

---

## 🧠 ¿Cómo funciona?

1. Al cargar la página, ml5.js descarga el modelo **MobileNet** automáticamente.
2. p5.js carga la imagen seleccionada y la dibuja en el canvas (400×400).
3. El clasificador analiza la imagen y devuelve una lista de predicciones con etiqueta y confianza.
4. Se muestra el resultado más probable superpuesto sobre la imagen.
5. Al cambiar la selección del menú, se carga la nueva imagen y se vuelve a clasificar automáticamente.

---

## 👨‍💻 Autor

**Sandro Pachas Romani**  
Estudiante de Ingeniería de Software con IA

---

## 📄 Licencia

Este proyecto es de uso educativo y libre distribución.
