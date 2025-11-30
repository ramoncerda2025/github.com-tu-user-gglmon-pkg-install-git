# github.com-tu-user-gglmon-pkg-install-git
# 1. Crea el proyecto mkdir ggmon-project &amp;&amp; cd ggmon-project git init echo "# GGLMon: Tu Monitor DevOps del Rancho" > README.md

# 2. Crea index.html (la página principal – cópialo y pégalo)
cat > index.html << 'EOF'
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>GGLMon - Monitor DevOps Open Source 🇲🇽</title>
    <style>
        body { font-family: Arial, sans-serif; background: #f4f4f4; color: #333; margin: 0; padding: 20px; }
        header { background: #3b5998; color: white; text-align: center; padding: 20px; }
        section { margin: 20px 0; padding: 20px; background: white; border-radius: 8px; }
        footer { text-align: center; padding: 10px; background: #333; color: white; }
        button { padding: 10px 20px; background: #4267b2; color: white; border: none; border-radius: 5px; cursor: pointer; }
    </style>
</head>
<body>
    <header>
        <h1>🎯 GGLMon: Backups Ceph en K8s desde el Rancho</h1>
        <p>Monitorea tu setup DevOps con Termux y ZTE Blade. Open source puro.</p>
    </header>
    
    <section id="features">
        <h2>¿Qué hace?</h2>
        <ul>
            <li>Alertas en tiempo real para backups fallidos.</li>
            <li>Dashboard simple para Kubernetes.</li>
            <li>Integración con cripto-wallets (próximo).</li>
        </ul>
        <button onclick="alert('¡Demo activado!')">Probar Demo</button>
    </section>
    
    <section id="repo">
        <h2>Repo en GitHub</h2>
        <p>Clona y contribuye: <a href="https://github.com/tu-user/gglmon">github.com/tu-user/gglmon</a></p>
    </section>
    
    <section id="contact">
        <h2>Contacto</h2>
        <form>
            <input type="email" placeholder="Tu correo" style="width:100%; padding:10px; margin:5px 0;"><br>
            <textarea placeholder="Mensaje" style="width:100%; padding:10px; margin:5px 0;"></textarea><br>
            <button type="submit">Enviar</button>
        </form>
    </section>
    
    <footer>
        <p>&copy; 2025 RAMÓN CERDA QUIROZ | Del rancho a cripto-billonario 🚀</p>
    </footer>
    
    <script>
        // JS básico para interacciones
        console.log("GGLMon cargado – ¡Éxitos, apa!");
    </script>
</body>
</html>
EOF

# 3. Agrega CSS extra si quieres (opcional)
echo "<link rel='stylesheet' href='styles.css'>" >> index.html  # Crea styles.css si lo expandes

# 4. Sube a GitHub (crea repo en github.com primero, llámalo ggmon)
git remote add origin https://github.com/tu-username/gglmon.git
git add .
git commit -m "Lanzamiento inicial: Landing page GGLMon"
git push -u origin main

# 5. Hostea gratis en GitHub Pages
echo "Ve a GitHub > Settings > Pages > Source: Deploy from branch 'main' > Save. Tu sitio: https://tu-username.github.io/gglmon”
