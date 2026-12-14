# Ruta Domi con mapas de Google: cómo ponerla en línea

Necesitas dos cosas: una **clave de Google Maps** y un **sitio web gratis en GitHub Pages** donde vive la app. Calcula unos 30 minutos.

## 1. Clave de Google Maps

1. Entra a https://console.cloud.google.com y crea un proyecto llamado `ruta-domi`.
2. **Facturación:** Google pide una tarjeta aunque no cobre. Si eres menor de edad, pídele ayuda a un adulto. Cada mes vienen 10.000 cargas de mapa y 10.000 direcciones ubicadas gratis, y un prototipo no se acerca a eso.
3. En **APIs y servicios > Biblioteca**, activa estas dos:
   - Maps JavaScript API
   - Geocoding API
4. En **APIs y servicios > Credenciales > Crear credenciales > Clave de API** copia la clave (empieza por `AIza`).
5. **Protege la clave.** Este paso es obligatorio, porque la clave queda visible en la página:
   - Restricción de aplicación: **Sitios web**, y agrega `https://TU-USUARIO.github.io/*`
   - Restricción de API: solo las dos APIs del paso 3.
6. **Ponle techo al gasto:**
   - En **APIs y servicios > Geocoding API > Cuotas**, limita las solicitudes por día a 300.
   - Haz lo mismo con Maps JavaScript API.
   - En **Facturación > Presupuestos y alertas**, crea un presupuesto de 1 dólar con alerta a tu correo.

## 2. Publicar la app en GitHub Pages

1. Crea una cuenta en https://github.com si no la tienes.
2. Crea un repositorio nuevo **público** llamado `ruta-domi`.
3. Elige **Add file > Upload files** y sube el `index.html` de esta carpeta.
4. Ve a **Settings > Pages > Build and deployment**: Source = *Deploy from a branch*, Branch = `main`, carpeta `/ (root)`. Luego **Save**.
5. En 1 o 2 minutos la app queda en `https://TU-USUARIO.github.io/ruta-domi/`

Otra opción: conecta tu GitHub a Claude en https://claude.ai/connect-github y yo creo el repositorio y subo los cambios.

## 3. Primer uso

1. Abre el link en el celular.
2. Al final de la página, en **Clave de Google Maps**, pega la clave y toca **Guardar y cargar mapa**.
3. Toca **Cargar ejemplo** y mira cómo se ubican los pedidos.
4. Si un pin queda mal ubicado, arrástralo al sitio correcto. La app lo recuerda.

## Qué hace y qué no

- Ubica cada dirección con Google y guarda el resultado, así no gasta cupo dos veces en la misma dirección.
- Ordena las paradas con un algoritmo propio sobre distancias reales en línea recta, multiplicadas por 1,35 para aproximar el recorrido por calles. No usa todavía el tiempo real de tráfico.
- La navegación por calles la hace Google Maps o Waze con las coordenadas exactas de cada pin.
- Los pedidos se guardan solo en el celular donde se anotan.
