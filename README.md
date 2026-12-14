# Grafica

<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Análisis Demográfico y Laboral - Datos Anonimizados</title>
    <!-- Librerías Chart.js para gráficos animados y PapaParse para leer el CSV -->
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/PapaParse/5.4.1/papaparse.min.js"></script>
    <style>
        :root {
            --bg-color: #f4f7f6;
            --card-bg: #ffffff;
            --text-main: #2c3e50;
            --text-muted: #6c7a89;
            --accent: #3498db;
        }
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
        }
        body {
            background-color: var(--bg-color);
            color: var(--text-main);
            padding: 2rem;
        }
        header {
            text-align: center;
            margin-bottom: 2rem;
        }
        header h1 {
            font-size: 2rem;
            margin-bottom: 0.5rem;
        }
        header p {
            color: var(--text-muted);
        }
        .kpi-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 1.5rem;
            max-width: 1200px;
            margin: 0 auto 2rem auto;
        }
        .kpi-card {
            background: var(--card-bg);
            padding: 1.5rem;
            border-radius: 12px;
            box-shadow: 0 4px 12px rgba(0,0,0,0.05);
            text-align: center;
            transition: transform 0.2s ease;
        }
        .kpi-card:hover {
            transform: translateY(-4px);
        }
        .kpi-value {
            font-size: 2.2rem;
            font-weight: 700;
            color: var(--accent);
        }
        .kpi-label {
            font-size: 0.9rem;
            color: var(--text-muted);
            margin-top: 0.3rem;
            text-transform: uppercase;
            letter-spacing: 0.5px;
        }
        .charts-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(480px, 1fr));
            gap: 2rem;
            max-width: 1200px;
            margin: 0 auto;
        }
        .chart-card {
            background: var(--card-bg);
            padding: 1.5rem;
            border-radius: 12px;
            box-shadow: 0 4px 12px rgba(0,0,0,0.05);
        }
        .chart-card h2 {
            font-size: 1.15rem;
            margin-bottom: 1rem;
            color: var(--text-main);
            border-bottom: 1px solid #eee;
            padding-bottom: 0.5rem;
        }
        .chart-container {
            position: relative;
            height: 300px;
            width: 100%;
        }
        @media (max-width: 600px) {
            .charts-grid {
                grid-template-columns: 1fr;
            }
            body {
                padding: 1rem;
            }
        }
    </style>
</head>
<body>

    <header>
        <h1>Panel de Análisis de Usuarios</h1>
        <p>Visualización dinámica desde <code>/datos/datos_anonimizados.csv</code></p>
    </header>

    <!-- Tarjetas de resumen (KPIs) -->
    <section class="kpi-grid">
        <div class="kpi-card">
            <div class="kpi-value" id="kpi-total">-</div>
            <div class="kpi-label">Total Usuarios</div>
        </div>
        <div class="kpi-card">
            <div class="kpi-value" id="kpi-edad">-</div>
            <div class="kpi-label">Edad Media (años)</div>
        </div>
        <div class="kpi-card">
            <div class="kpi-value" id="kpi-mayores">-</div>
            <div class="kpi-label">Mayores de Edad</div>
        </div>
        <div class="kpi-card">
            <div class="kpi-value" id="kpi-menores">-</div>
            <div class="kpi-label">Menores de Edad</div>
        </div>
    </section>

    <!-- Contenedor de Gráficos -->
    <main class="charts-grid">
        <div class="chart-card">
            <h2>1. Número de usuarios por población</h2>
            <div class="chart-container">
                <canvas id="chartPoblacion"></canvas>
            </div>
        </div>

        <div class="chart-card">
            <h2>2. Mayores y menores de edad por población</h2>
            <div class="chart-container">
                <canvas id="chartMayoresPoblacion"></canvas>
            </div>
        </div>

        <div class="chart-card">
            <h2>3. Proporción de mayores y menores en el total</h2>
            <div class="chart-container">
                <canvas id="chartProporcionEdad"></canvas>
            </div>
        </div>

        <div class="chart-card">
            <h2>4. Distribución de usuarios por tramos de edad</h2>
            <div class="chart-container">
                <canvas id="chartTramos"></canvas>
            </div>
        </div>

        <div class="chart-card" style="grid-column: 1 / -1;">
            <h2>5. Situación laboral general</h2>
            <div class="chart-container">
                <canvas id="chartLaboral"></canvas>
            </div>
        </div>
    </main>

    <script>
        // Cargar y procesar el archivo CSV desde la carpeta /datos
        Papa.parse('datos/datos_anonimizados.csv', {
            download: true,
            header: true,
            skipEmptyLines: true,
            complete: function(results) {
                procesarYRenderizar(results.data);
            },
            error: function(err) {
                alert("Error al cargar el CSV. Asegúrate de abrir la web usando un servidor local (ej. Live Server en VS Code) o desde GitHub Pages.");
                console.error(err);
            }
        });

        function procesarYRenderizar(datos) {
            const totalUsuarios = datos.length;
            let sumaEdades = 0;
            let mayoresTotal = 0;
            let menoresTotal = 0;

            const poblaciones = {};
            const tramos = { '0-17': 0, '18-29': 0, '30-44': 0, '45-64': 0, '65+': 0 };
            const situacionLaboral = { 'Activo/a': 0, 'Desempleado/a': 0, 'Estudiante': 0, 'Jubilado/a': 0 };

            datos.forEach(fila => {
                const edad = parseInt(fila['edad'], 10);
                const pob = fila['Poblacion'].trim();
                const tramo = fila['tramo de edad'].trim();
                const lab = fila['Situacion laboral'].trim().toLowerCase();

                sumaEdades += edad;
                const esMayor = edad >= 18;
                if (esMayor) mayoresTotal++; else menoresTotal++;

                // Agrupar por población
                if (!poblaciones[pob]) {
                    poblaciones[pob] = { total: 0, mayores: 0, menores: 0 };
                }
                poblaciones[pob].total++;
                if (esMayor) poblaciones[pob].mayores++;
                else poblaciones[pob].menores++;

                // Agrupar por tramo
                if (tramos[tramo] !== undefined) {
                    tramos[tramo]++;
                }

                // Normalizar y agrupar situación laboral
                if (lab.startsWith('activ')) situacionLaboral['Activo/a']++;
                else if (lab.startsWith('desemplead')) situacionLaboral['Desempleado/a']++;
                else if (lab.startsWith('estudiant')) situacionLaboral['Estudiante']++;
                else if (lab.startsWith('jubilad')) situacionLaboral['Jubilado/a']++;
            });

            // Actualizar KPIs
            document.getElementById('kpi-total').textContent = totalUsuarios;
            document.getElementById('kpi-edad').textContent = (sumaEdades / totalUsuarios).toFixed(1);
            document.getElementById('kpi-mayores').textContent = `${mayoresTotal} (${((mayoresTotal/totalUsuarios)*100).toFixed(1)}%)`;
            document.getElementById('kpi-menores').textContent = `${menoresTotal} (${((menoresTotal/totalUsuarios)*100).toFixed(1)}%)`;

            const labelsPob = Object.keys(poblaciones);
            const animacionConfig = { duration: 1400, easing: 'easeOutQuart' };

            // Gráfico 1: Usuarios por población
            new Chart(document.getElementById('chartPoblacion'), {
                type: 'bar',
                data: {
                    labels: labelsPob,
                    datasets: [{
                        label: 'Total de usuarios',
                        data: labelsPob.map(p => poblaciones[p].total),
                        backgroundColor: '#8e6cef',
                        borderRadius: 6
                    }]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    animation: animacionConfig,
                    scales: { y: { beginAtZero: true, ticks: { stepSize: 1 } } }
                }
            });

            // Gráfico 2: Mayores y menores por población (Barras apiladas)
            new Chart(document.getElementById('chartMayoresPoblacion'), {
                type: 'bar',
                data: {
                    labels: labelsPob,
                    datasets: [
                        {
                            label: 'Mayores de edad',
                            data: labelsPob.map(p => poblaciones[p].mayores),
                            backgroundColor: '#6ea8fe',
                            borderRadius: 4
                        },
                        {
                            label: 'Menores de edad',
                            data: labelsPob.map(p => poblaciones[p].menores),
                            backgroundColor: '#ffe082',
                            borderRadius: 4
                        }
                    ]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    animation: animacionConfig,
                    scales: {
                        x: { stacked: true },
                        y: { stacked: true, beginAtZero: true, ticks: { stepSize: 1 } }
                    }
                }
            });

            // Gráfico 3: Proporción mayores vs menores (Circular)
            new Chart(document.getElementById('chartProporcionEdad'), {
                type: 'doughnut',
                data: {
                    labels: ['Mayores de edad', 'Menores de edad'],
                    datasets: [{
                        data: [mayoresTotal, menoresTotal],
                        backgroundColor: ['#3b7ddd', '#dc3545'],
                        hoverOffset: 8
                    }]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    animation: animacionConfig
                }
            });

            // Gráfico 4: Tramos de edad
            new Chart(document.getElementById('chartTramos'), {
                type: 'bar',
                data: {
                    labels: Object.keys(tramos),
                    datasets: [{
                        label: 'Usuarios',
                        data: Object.values(tramos),
                        backgroundColor: '#6ab04c',
                        borderRadius: 6
                    }]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    animation: animacionConfig,
                    scales: { y: { beginAtZero: true, ticks: { stepSize: 1 } } }
                }
            });

            // Gráfico 5: Situación laboral
            new Chart(document.getElementById('chartLaboral'), {
                type: 'bar',
                data: {
                    labels: Object.keys(situacionLaboral),
                    datasets: [{
                        label: 'Número de personas',
                        data: Object.values(situacionLaboral),
                        backgroundColor: ['#2ecc71', '#e74c3c', '#3498db', '#f39c12'],
                        borderRadius: 6
                    }]
                },
                options: {
                    indexAxis: 'y',
                    responsive: true,
                    maintainAspectRatio: false,
                    animation: animacionConfig,
                    scales: { x: { beginAtZero: true, ticks: { stepSize: 1 } } }
                }
            });
        }
    </script>
</body>
</html>
