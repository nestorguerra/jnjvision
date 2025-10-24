# Contribuir a Oftalmo Pro

¡Gracias por tu interés en contribuir a Oftalmo Pro! Este documento proporciona pautas para hacer contribuciones al proyecto.

## 🤝 Cómo Contribuir

### Reportar Bugs

Si encuentras un bug, por favor abre un issue incluyendo:
- Descripción clara del problema
- Pasos para reproducirlo
- Comportamiento esperado vs actual
- Capturas de pantalla si es aplicable
- Dispositivo y navegador usado

### Sugerir Mejoras

Para sugerir nuevas funcionalidades:
- Abre un issue describiendo la funcionalidad
- Explica por qué sería útil
- Proporciona ejemplos de uso si es posible

### Pull Requests

1. **Fork el repositorio**
2. **Crea una rama** desde `main`:
   ```bash
   git checkout -b feature/nombre-descriptivo
   ```
3. **Haz tus cambios** siguiendo las guías de estilo
4. **Prueba tus cambios** en diferentes dispositivos
5. **Commit** con mensajes descriptivos:
   ```bash
   git commit -m "feat: añadir calculadora de lentes tóricas"
   ```
6. **Push** a tu fork:
   ```bash
   git push origin feature/nombre-descriptivo
   ```
7. **Abre un Pull Request** con descripción detallada

## 📝 Guías de Estilo

### HTML
- Usa indentación de 4 espacios
- Mantén las etiquetas semánticas
- Añade comentarios para secciones importantes

### CSS
- Usa variables CSS para colores y tamaños
- Mantén la nomenclatura consistente
- Agrupa propiedades relacionadas
- Mobile-first approach

### JavaScript
- Usa ES6+ features
- Funciones descriptivas y comentadas
- Maneja errores apropiadamente
- No uses dependencias externas sin discutir primero

## 🔬 Validación Clínica

Para cambios relacionados con:
- Fórmulas médicas
- Criterios clínicos
- Recomendaciones terapéuticas

**Debes incluir**:
- Referencias bibliográficas
- Nivel de evidencia
- Validación por profesional sanitario

## 🧪 Testing

Antes de enviar un PR, verifica:
- [ ] La app funciona en iPhone Safari
- [ ] La app funciona en Android Chrome
- [ ] Los cálculos son precisos
- [ ] No hay errores en consola
- [ ] El diseño es responsive
- [ ] Las animaciones son suaves

## 💡 Ideas para Contribuir

### Funcionalidades
- Modo oscuro
- Exportar resultados a PDF
- Historial de cálculos
- Calculadoras adicionales (tóricas, multifocales)
- Soporte multiidioma
- Offline mode (PWA completo)

### Mejoras
- Optimización de rendimiento
- Accesibilidad (ARIA labels)
- SEO
- Documentación
- Tests unitarios

### Contenido
- Traducciones
- Casos clínicos de ejemplo
- Videos tutoriales
- Guías de uso

## 📋 Convenciones de Commits

Usamos commits semánticos:

- `feat:` Nueva funcionalidad
- `fix:` Corrección de bug
- `docs:` Cambios en documentación
- `style:` Formato, sin cambios de código
- `refactor:` Refactorización de código
- `test:` Añadir o modificar tests
- `chore:` Mantenimiento general

Ejemplo:
```
feat: añadir calculadora de lentes tóricas

- Implementa fórmulas para astigmatismo
- Añade interfaz de usuario
- Incluye validación de datos
```

## ⚖️ Código de Conducta

### Nuestros Valores
- Respeto mutuo
- Colaboración constructiva
- Enfoque en el paciente
- Rigor científico

### Comportamiento Esperado
- Ser respetuoso con todos
- Aceptar críticas constructivas
- Enfocarse en lo mejor para el proyecto
- Mostrar empatía

### Comportamiento Inaceptable
- Lenguaje ofensivo
- Ataques personales
- Spam o trolling
- Compartir información falsa

## 📞 Contacto

Para preguntas sobre contribuciones:
- Abre un issue
- Contacta al mantenedor

## 🙏 Agradecimientos

Todo contribuidor será añadido a la sección de agradecimientos en el README.

---

¡Gracias por ayudar a mejorar Oftalmo Pro! 🎉
