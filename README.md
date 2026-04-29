// Configuración mejorada del modelo de Teachable Machine con manejo de errores y optimizaciones

const CONFIG = {
    WEBCAM_WIDTH: 224,
    WEBCAM_HEIGHT: 224,
    FLIP_WEBCAM: true,
    MODEL_URL: "{{URL}}", // Reemplazar con tu URL
    UPDATE_INTERVAL: 100, // ms entre predicciones
};

let model, webcam, labelContainer, maxPredictions;
let isInitialized = false;
let predictionTimeout;

/**
 * Inicializa el modelo y la cámara web
 */
async function init() {
    const startBtn = document.querySelector('button[onclick="init()"]');
    
    try {
        startBtn.disabled = true;
        startBtn.textContent = "Cargando...";

        // URLs del modelo
        const modelURL = CONFIG.MODEL_URL + "model.json";
        const metadataURL = CONFIG.MODEL_URL + "metadata.json";

        // Cargar modelo y metadatos
        console.log("Cargando modelo desde:", modelURL);
        model = await tmImage.load(modelURL, metadataURL);
        maxPredictions = model.getTotalClasses();

        // Configurar webcam
        console.log("Inicializando webcam...");
        webcam = new tmImage.Webcam(
            CONFIG.WEBCAM_WIDTH,
            CONFIG.WEBCAM_HEIGHT,
            CONFIG.FLIP_WEBCAM
        );
        
        await webcam.setup();
        await webcam.play();

        // Agregar elementos al DOM
        setupDOM();

        // Iniciar loop de predicción
        isInitialized = true;
        startBtn.textContent = "Detener";
        startBtn.onclick = stop;
        
        requestAnimationFrame(loop);
        console.log("✓ Modelo inicializado correctamente");

    } catch (error) {
        console.error("Error al inicializar:", error);
        alert("Error al cargar el modelo. Verifica la URL y tu conexión a internet.");
        startBtn.disabled = false;
        startBtn.textContent = "Intentar de nuevo";
    }
}

/**
 * Configura los elementos del DOM
 */
function setupDOM() {
    const webcamContainer = document.getElementById("webcam-container");
    
    // Limpiar contenedor anterior
    webcamContainer.innerHTML = "";
    
    // Agregar canvas de webcam
    webcamContainer.appendChild(webcam.canvas);
    webcamContainer.style.textAlign = "center";
    webcamContainer.style.marginTop = "20px";

    // Agregar contenedor de etiquetas
    labelContainer = document.getElementById("label-container");
    labelContainer.innerHTML = "";
    labelContainer.style.marginTop = "20px";
    labelContainer.style.fontSize = "16px";

    for (let i = 0; i < maxPredictions; i++) {
        const label = document.createElement("div");
        label.style.padding = "10px";
        label.style.margin = "5px 0";
        label.style.backgroundColor = "#f0f0f0";
        label.style.borderRadius = "5px";
        label.style.fontFamily = "monospace";
        labelContainer.appendChild(label);
    }
}

/**
 * Loop principal - actualiza webcam y realiza predicciones
 */
async function loop() {
    if (!isInitialized) return;

    webcam.update();
    await predict();

    requestAnimationFrame(loop);
}

/**
 * Realiza predicciones usando el modelo
 */
async function predict() {
    if (!model || !webcam) return;

    try {
        const prediction = await model.predict(webcam.canvas);
        
        // Ordenar predicciones por probabilidad
        const sortedPredictions = prediction
            .map((p, index) => ({ ...p, index }))
            .sort((a, b) => b.probability - a.probability);

        // Mostrar resultados
        for (let i = 0; i < maxPredictions; i++) {
            const pred = sortedPredictions[i];
            const probability = (pred.probability * 100).toFixed(1);
            const barWidth = pred.probability * 100;
            
            const label = labelContainer.childNodes[i];
            label.innerHTML = `
                <div style="display: flex; justify-content: space-between; margin-bottom: 5px;">
                    <span><strong>${pred.className}</strong></span>
                    <span>${probability}%</span>
                </div>
                <div style="width: 100%; height: 20px; background: #ddd; border-radius: 3px; overflow: hidden;">
                    <div style="width: ${barWidth}%; height: 100%; background: #4CAF50; transition: width 0.3s;"></div>
                </div>
            `;
        }
    } catch (error) {
        console.error("Error en predicción:", error);
    }
}

/**
 * Detiene el modelo
 */
function stop() {
    isInitialized = false;
    if (webcam) {
        webcam.pause();
    }
    
    const startBtn = document.querySelector('button[onclick="init()"]');
    startBtn.textContent = "Iniciar";
    startBtn.onclick = init;
    startBtn.disabled = false;
    
    console.log("Modelo detenido");
}

// Limpiar recursos al cerrar la página
window.addEventListener("beforeunload", () => {
    if (webcam) {
        webcam.pause();
    }
});<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Teachable Machine - Clasificador de Imágenes</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 20px;
        }

        .container {
            background: white;
            border-radius: 15px;
            box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
            padding: 40px;
            max-width: 600px;
            width: 100%;
        }

        h1 {
            text-align: center;
            color: #333;
            margin-bottom: 30px;
            font-size: 28px;
        }

        button {
            width: 100%;
            padding: 15px;
            font-size: 16px;
            font-weight: bold;
            border: none;
            border-radius: 8px;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            cursor: pointer;
            transition: transform 0.2s, box-shadow 0.2s;
            margin-bottom: 20px;
        }

        button:hover:not(:disabled) {
            transform: translateY(-2px);
            box-shadow: 0 10px 20px rgba(0, 0, 0, 0.2);
        }

        button:disabled {
            opacity: 0.6;
            cursor: not-allowed;
        }

        #webcam-container {
            text-align: center;
            margin: 20px 0;
        }

        #webcam-container canvas {
            max-width: 100%;
            border-radius: 10px;
            border: 3px solid #667eea;
        }

        #label-container {
            margin-top: 20px;
        }

        .label-item {
            padding: 15px;
            margin: 10px 0;
            background: #f8f9fa;
            border-radius: 8px;
            border-left: 4px solid #667eea;
        }

        @media (max-width: 600px) {
            .container {
                padding: 20px;
            }

            h1 {
                font-size: 22px;
            }

            button {
                padding: 12px;
                font-size: 14px;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>🤖 Clasificador de Imágenes</h1>
        <button type="button" onclick="init()">Iniciar Cámara</button>
        <div id="webcam-container"></div>
        <div id="label-container"></div>
    </div>

    <!-- TensorFlow.js -->
    <script src="https://cdn.jsdelivr.net/npm/@tensorflow/tfjs@latest/dist/tf.min.js"></script>
    
    <!-- Teachable Machine -->
    <script src="https://cdn.jsdelivr.net/npm/@teachablemachine/image@latest/dist/teachablemachine-image.min.js"></script>
    
    <!-- Tu script mejorado -->
    <script src="teachable-machine-improved.js"></script>
</body>
</html>

