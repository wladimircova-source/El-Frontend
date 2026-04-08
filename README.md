<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>VISCO - Monitoreo Ferroviario RFID</title>
    <style>
        body { font-family: Arial, sans-serif; background: #f4f4f4; padding: 20px; }
        .container { background: white; padding: 20px; border-radius: 8px; box-shadow: 0 2px 10px rgba(0,0,0,0.1); }
        h1 { color: #d32f2f; border-bottom: 2px solid #d32f2f; padding-bottom: 10px; }
        table { width: 100%; border-collapse: collapse; margin-top: 20px; }
        th, td { border: 1px solid #ddd; padding: 12px; text-align: left; }
        th { background-color: #f8f8f8; }
        .status-badge { background: #4caf50; color: white; padding: 5px 10px; border-radius: 4px; font-size: 0.8em; }
    </style>
</head>
<body>
    <div class="container">
        <h1>Sistema de Rastreo de Vagones - VISCO</h1>
        <p>Estado del Punto de Lectura: <span class="status-badge">ACTIVO</span></p>
        
        <table id="tablaVagones">
            <thead>
                <tr>
                    <th>Hora</th>
                    <th>ID Vagón</th>
                    <th>Tag EPC</th>
                    <th>Antena</th>
                    <th>Estado</th>
                </tr>
            </thead>
            <tbody id="cuerpoTabla">
                </tbody>
        </table>
    </div>

    <script>
        async function actualizarDatos() {
            try {
                const response = await fetch('/api/vagones');
                const datos = await response.json();
                const tabla = document.getElementById('cuerpoTabla');
                tabla.innerHTML = '';

                datos.forEach(reg => {
                    tabla.innerHTML += `
                        <tr>
                            <td>${reg.hora}</td>
                            <td><strong>${reg.vagon_nro}</strong></td>
                            <td>${reg.tag_id}</td>
                            <td>Antena ${reg.antena}</td>
                            <td><span style="color:green">Detectado</span></td>
                        </tr>
                    `;
                });
            } catch (error) {
                console.error("Error al obtener datos:", error);
            }
        }

        // Actualizar cada 3 segundos
        setInterval(actualizarDatos, 3000);
        actualizarDatos();
    </script>
</body>
</html>
