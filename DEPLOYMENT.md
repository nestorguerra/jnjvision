# 🚀 Guía Rápida de Deployment

## Subir a GitHub

### Opción 1: Interfaz Web de GitHub

1. **Crear nuevo repositorio en GitHub**
   - Ve a https://github.com/new
   - Nombre: `oftalmo-app` (o el que prefieras)
   - Descripción: "Aplicación web profesional para oftalmólogos"
   - Público o Privado (tu elección)
   - NO inicializar con README, .gitignore o license (ya los tenemos)
   - Crear repositorio

2. **Subir archivos**
   - En tu nuevo repositorio, ve a "Add file" > "Upload files"
   - Arrastra todos los archivos del ZIP
   - Commit message: "Initial commit - Oftalmo Pro v1.0.0"
   - Commit changes

3. **Activar GitHub Pages**
   - Ve a Settings > Pages
   - Source: Deploy from a branch
   - Branch: main, carpeta: / (root)
   - Save
   - Espera 2-3 minutos

4. **Acceder a tu app**
   - URL: `https://tu-usuario.github.io/oftalmo-app/`

### Opción 2: Línea de Comandos

```bash
# Extraer el ZIP en tu carpeta local
cd oftalmo-app

# Inicializar Git
git init

# Añadir todos los archivos
git add .

# Primer commit
git commit -m "Initial commit - Oftalmo Pro v1.0.0"

# Crear repositorio en GitHub y copiar la URL

# Añadir remote
git remote add origin https://github.com/tu-usuario/oftalmo-app.git

# Subir a GitHub
git branch -M main
git push -u origin main
```

Luego activa GitHub Pages desde Settings > Pages.

## Actualizar la App

```bash
# Hacer cambios en los archivos
# ...

# Añadir cambios
git add .

# Commit
git commit -m "feat: descripción del cambio"

# Subir
git push
```

GitHub Pages se actualizará automáticamente en 1-2 minutos.

## Otros Servicios de Deployment

### Netlify
1. Arrastra la carpeta `oftalmo-app` a https://app.netlify.com/drop
2. ¡Listo! URL automática

### Vercel
```bash
npm i -g vercel
cd oftalmo-app
vercel
```

### Firebase Hosting
```bash
npm i -g firebase-tools
firebase login
firebase init hosting
firebase deploy
```

## Personalización

### Actualizar URLs
Buscar y reemplazar en todos los archivos:
- `tu-usuario` → tu usuario de GitHub
- `oftalmo-app` → nombre de tu repositorio (si es diferente)

Archivos a actualizar:
- README.md (líneas 7, 32, 50)
- robots.txt (línea 4)
- sitemap.xml (línea 4)

### Actualizar Información de Contacto
En README.md:
- Línea 134: tu email
- Línea 133: tu usuario de GitHub

## Probar Localmente

### Con Python
```bash
cd oftalmo-app
python -m http.server 8000
# Abrir http://localhost:8000
```

### Con Node.js
```bash
npx http-server oftalmo-app -p 8000
# Abrir http://localhost:8000
```

### Con VS Code
- Instalar extensión "Live Server"
- Click derecho en index.html > "Open with Live Server"

## Verificación Post-Deployment

✅ Checklist:
- [ ] La app carga correctamente
- [ ] Todas las herramientas funcionan
- [ ] Diseño responsive en móvil
- [ ] No hay errores en consola (F12)
- [ ] Links del README funcionan
- [ ] Manifest.json accesible
- [ ] Robots.txt accesible
- [ ] Puede añadirse a pantalla de inicio

## Soporte

Si tienes problemas:
1. Revisa la consola del navegador (F12)
2. Verifica que todos los archivos se subieron
3. Espera 2-3 minutos para que GitHub Pages actualice
4. Limpia caché del navegador (Ctrl+F5)

---

¡Listo para despegar! 🚀
