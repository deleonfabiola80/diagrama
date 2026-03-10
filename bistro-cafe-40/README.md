# ☕ Bistro Café — Ecosistema Tecnología 4.0

Diagrama de alto nivel del ecosistema **Industria 4.0** aplicado a un **Bistro Café**.

> **Laboratorio 2** · Fuente: Roland Berger

---

## 📋 Descripción

Este proyecto visualiza de forma interactiva cómo un Bistro Café puede adoptar las tecnologías de la **Industria 4.0**, organizadas en 4 capas:

| Capa | Descripción |
|------|-------------|
| **① Conectividad y Datos** | Ciberseguridad, Cloud Computing, IoT, Big Data, Redes Sociales |
| **② Núcleo Operativo** | Sensores Inteligentes, Control Avanzado, E-Commerce, Consumidor Digital |
| **③ Producción y Logística** | Impresión 3D, Nanotecnología, Sistemas Ciberfísicos, Logística, Vehículos Autónomos |
| **④ Infraestructura** | Ciudades Inteligentes, Redes Eléctricas Inteligentes |

---

## 🚀 Ver en GitLab Pages

Una vez desplegado, el diagrama estará disponible en:

```
https://<tu-usuario>.gitlab.io/bistro-cafe-40/
```

---

## 🗂️ Estructura del proyecto

```
bistro-cafe-40/
├── index.html         # Diagrama principal (HTML + CSS + JS en un solo archivo)
├── .gitlab-ci.yml     # Pipeline para despliegue en GitLab Pages
└── README.md          # Este archivo
```

---

## ⚙️ Despliegue

El proyecto usa **GitLab Pages** con un pipeline CI/CD automático.

Cada vez que hagas `push` a la rama `main`, GitLab desplegará automáticamente el diagrama.

### Pasos para subir a GitLab:

```bash
# 1. Inicia el repositorio local
git init
git add .
git commit -m "feat: ecosistema Bistro Café 4.0"

# 2. Conecta con tu proyecto GitLab
git remote add origin https://gitlab.com/<tu-usuario>/bistro-cafe-40.git

# 3. Sube el código
git push -u origin main
```

Luego ve a **Settings → Pages** en tu proyecto GitLab para ver la URL pública.

---

## 🛠️ Tecnologías

- **HTML5** + **CSS3** (variables, flexbox, animaciones)
- **SVG** (flechas y conexiones dinámicas)
- **JavaScript** vanilla (posicionamiento de flechas con `getBoundingClientRect`)
- **Google Fonts** — Sora

---

## 👨‍💻 Laboratorio 2 · Industria 4.0 · 2026
