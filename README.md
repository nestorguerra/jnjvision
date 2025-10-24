# 👁️ Oftalmo Pro - Guía de Catarata

Aplicación web profesional para oftalmólogos especializada en la evaluación y manejo de cataratas en pacientes adultos, basada en la Guía de Práctica Clínica de Catarata 2013.

## 🚀 Demo

[Ver Demo en Vivo](https://tu-usuario.github.io/oftalmo-app/)

## 📱 Características

### 1. Calculadora de Indicación Quirúrgica
- Evaluación de agudeza visual mejor/peor ojo
- Análisis de síntomas visuales (5 criterios)
- Factores adicionales (4 criterios)
- Recomendación automática según criterios GPC

### 2. Checklist Preoperatorio Completo
- 20 ítems organizados por categorías:
  - Evaluación médica general (4 ítems)
  - Evaluación oftalmológica (5 ítems)
  - Biometría y cálculo LIO (4 ítems)
  - Preparación quirúrgica (4 ítems)
  - Profilaxis antibiótica (3 ítems)
- Barra de progreso visual
- Función de reinicio

### 3. Calculadora Biométrica LIO
- Soporte para 3 fórmulas principales:
  - **SRK/T**: Uso general (22-26mm)
  - **Hoffer Q**: Ojos cortos (<22mm)
  - **Holladay I**: Uso general
- Parámetros personalizables:
  - Longitud axial
  - Queratometría media
  - Constante A del LIO
  - Refracción deseada
- Recomendaciones según longitud axial
- Advertencias para casos especiales

### 4. Guía de Complicaciones Postoperatorias
- 7 complicaciones principales con información expandible:
  1. **Endoftalmitis** (Urgente)
  2. **Edema Macular Cistoide** (Media)
  3. **Desprendimiento de Retina** (Alta)
  4. **Opacificación Capsular Posterior** (Baja)
  5. **Hipertensión Ocular** (Media)
  6. **Luxación de LIO** (Alta)
  7. **Edema Corneal Persistente** (Media)
- Clasificación por gravedad
- Síntomas, tratamiento y pronóstico detallados

## 🎨 Diseño UX/UI

- ✅ Optimizado para iPhone y dispositivos móviles
- ✅ Diseño profesional médico (esquema azul/blanco)
- ✅ Navegación tipo tab bar estilo iOS
- ✅ Safe areas para notch y barra inferior
- ✅ Animaciones suaves y feedback táctil
- ✅ Sin zoom no deseado en campos de entrada
- ✅ Totalmente responsive
- ✅ Puede añadirse a pantalla de inicio como PWA

## 🛠️ Tecnologías

- HTML5
- CSS3 (Variables CSS, Flexbox, Grid)
- JavaScript Vanilla (ES6+)
- Sin dependencias externas

## 📦 Instalación

### Opción 1: Usar directamente desde GitHub Pages

1. Fork este repositorio
2. Ve a Settings > Pages
3. Selecciona la rama `main` y carpeta `/ (root)`
4. Guarda y espera unos minutos
5. Accede a `https://tu-usuario.github.io/oftalmo-app/`

### Opción 2: Clonar y usar localmente

```bash
git clone https://github.com/tu-usuario/oftalmo-app.git
cd oftalmo-app
```

Abre `index.html` en tu navegador o usa un servidor local:

```bash
# Con Python 3
python -m http.server 8000

# Con Node.js (http-server)
npx http-server
```

### Opción 3: Desplegar en otros servicios

- **Netlify**: Arrastra la carpeta al panel de Netlify
- **Vercel**: `vercel --prod`
- **Firebase Hosting**: `firebase deploy`

## 📱 Instalación en iPhone

1. Abre la app en Safari
2. Toca el botón "Compartir" (cuadrado con flecha)
3. Selecciona "Añadir a pantalla de inicio"
4. Confirma el nombre y añade
5. Usa como app nativa desde tu pantalla de inicio

## 📖 Uso

### Navegación
- Usa la barra inferior para cambiar entre herramientas
- Cada sección tiene su propio icono identificativo
- El header muestra el título de la sección actual

### Calculadora de Indicación
1. Introduce AV mejor y peor ojo (formato decimal: 0.5)
2. Marca los síntomas visuales presentes
3. Marca factores adicionales relevantes
4. Pulsa "Evaluar Indicación"
5. Revisa la recomendación basada en criterios GPC

### Checklist Preoperatorio
1. Revisa cada categoría sistemáticamente
2. Marca cada ítem completado
3. La barra de progreso se actualiza automáticamente
4. Reinicia cuando inicies nuevo paciente

### Calculadora Biométrica
1. Introduce longitud axial (mm)
2. Introduce queratometría media (D)
3. Ajusta constante A si es necesaria
4. Selecciona refracción deseada
5. Elige fórmula de cálculo
6. Pulsa "Calcular Potencia LIO"
7. Revisa resultado y recomendaciones

### Guía de Complicaciones
1. Toca cada tarjeta para expandir información
2. Revisa síntomas, tratamiento y pronóstico
3. La clasificación por colores indica gravedad:
   - 🔴 Rojo: Urgente/Alta
   - 🟠 Naranja: Media
   - 🔵 Azul: Baja

## 🔬 Base Científica

Esta aplicación está basada en:
- **Guía de Práctica Clínica de Catarata en el Paciente Adulto 2013**
  - Autora: Dra. Mª Carmen Blanco Rivera
  - Disponible en: www.guiasalud.es
  - Niveles de evidencia y grados de recomendación SIGN
- Literatura oftalmológica actualizada
- Protocolos quirúrgicos estandarizados

## ⚠️ Disclaimer

Esta aplicación es una **herramienta de apoyo clínico** y no sustituye el juicio clínico profesional. Siempre debe realizarse una evaluación completa del paciente y considerar las circunstancias individuales antes de tomar decisiones terapéuticas.

## 📄 Licencia

MIT License - Ver archivo [LICENSE](LICENSE) para más detalles.

## 👨‍💻 Autor

**Néstor Guerra**
- Ingeniero de Telecomunicación
- Consultor en Innovación y Tecnología
- Especializado en Inteligencia Artificial aplicada al sector salud

## 🤝 Contribuciones

Las contribuciones son bienvenidas. Por favor:

1. Fork el proyecto
2. Crea una rama para tu feature (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

## 📮 Contacto

Para preguntas, sugerencias o colaboraciones:
- GitHub: [@tu-usuario](https://github.com/tu-usuario)
- Email: tu-email@ejemplo.com

## 🗺️ Roadmap

### Próximas funcionalidades
- [ ] Modo oscuro
- [ ] Exportar resultados a PDF
- [ ] Historial de pacientes (localStorage)
- [ ] Calculadoras adicionales (tóricos, multifocales)
- [ ] Integración con sistemas HIS/EMR
- [ ] Soporte multiidioma
- [ ] Versión para Android
- [ ] Calculadora de IOL premium
- [ ] Registro de complicaciones

## 🙏 Agradecimientos

- Dra. Mª Carmen Blanco Rivera por la Guía de Práctica Clínica
- Comunidad oftalmológica por feedback y validación
- Bausch + Lomb por el patrocinio de la guía original

---

⭐️ Si te resulta útil esta aplicación, considera darle una estrella al repositorio!
