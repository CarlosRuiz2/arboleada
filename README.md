# Arboleda

Sitio estático listo para desplegar en Vercel.

## Publicación en GitHub

1. Crea un repositorio nuevo en GitHub.
2. En tu carpeta local ejecuta:
   ```bash
git remote add origin https://github.com/<tu-usuario>/<tu-repo>.git
   git branch -M main
   git push -u origin main
```

## Despliegue en Vercel

1. Entra en https://vercel.com y crea un proyecto nuevo.
2. Conecta tu repositorio de GitHub.
3. Vercel detectará un sitio estático y desplegará automáticamente `index.html`.
