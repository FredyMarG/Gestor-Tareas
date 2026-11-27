# 🚀 Gestor de Tareas Full-Stack en Node.js Nativo (HTTP + SQL + NDJSON)

> **Autor:** Fredy Leonardo Martinez Galeano — *Full-Stack Software Developer & Certified Scrum Master*  
> **Portafolio en Vivo:** [https://portafoliofredy.netlify.app/](https://portafoliofredy.netlify.app/) • **GitHub:** [@FredyMarG](https://github.com/FredyMarG)

---

## 📋 Descripción General

Aplicación Full-Stack construida con el servidor HTTP nativo de Node.js (`node:http`), API REST CRUD (`/api/tareas`), bitácora de auditoría de eventos (`/api/eventos`), bus de eventos con `EventEmitter`, protección contra Path Traversal y pruebas unitarias.

---

## 🛠️ Stack Tecnológico

- **Node.js (node:http)**
- **REST API Nativa**
- **SQL & JSON**
- **NDJSON Audit**
- **EventEmitter**
- **node:test**

---

## 🗄️ Persistencia en Base de Datos Real + Sincronización Híbrida

Este proyecto cuenta con arquitectura de persistencia dual:
1. **Base de Datos Relacional SQL / NoSQL (`gestor_tareas, gestor_eventos`)**: Incluye su esquema SQL en `database/` y conexión directa mediante endpoints REST (`/api/*`).
2. **Respaldo Híbrido en Navegador (`localStorage` / `IndexedDB`)**: Garantiza funcionamiento continuo e instantáneo tanto conectado al servidor de base de datos como en entornos estáticos.

---

## ⚡ Instalación y Ejecución Local

```bash
# 1. Clonar el repositorio
git clone https://github.com/FredyMarG/03-Gestor-Tareas-NodeJS-Nativo.git
cd 03-Gestor-Tareas-NodeJS-Nativo

# 2. Iniciar la aplicación y la Base de Datos
npm start
```

### 🧪 Verificación / Tests
```bash
npm test
```

---

## 📬 Contacto Profesional

- **Nombre:** Fredy Leonardo Martinez Galeano
- **Correo:** [fredymartinezquinto@hotmail.com](mailto:fredymartinezquinto@hotmail.com)
- **WhatsApp / Teléfono:** [+57 315 238 8315](https://wa.me/573152388315)
- **LinkedIn:** [fredy-leonardo-martinez-galeano](https://www.linkedin.com/in/fredy-leonardo-martinez-galeano-84b5511a0)
