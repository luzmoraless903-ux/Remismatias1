<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Remis Matías Morales | Tu viaje seguro</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://unpkg.com/@phosphor-icons/web"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        brand: { 500: '#14b8a6', 600: '#0d9488' }
                    }
                }
            }
        }
    </script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap');
        body { font-family: 'Inter', sans-serif; background-color: #f8fafc; }
        @media (prefers-color-scheme: dark) {
            body { background-color: #121212; color: #f8fafc; }
            .dark-card { background-color: #1e1e1e; border-color: #333; }
        }
        .loader { border: 2px solid #f3f3f3; border-top: 2px solid #14b8a6; border-radius: 50%; width: 16px; height: 16px; animation: spin 1s linear infinite; display: inline-block; }
        @keyframes spin { 0% { transform: rotate(0deg); } 100% { transform: rotate(360deg); } }
    </style>
</head>
<body class="min-h-screen flex flex-col antialiased">

    <!-- Encabezado -->
    <header class="w-full p-4 flex items-center justify-between bg-white dark:bg-[#1e1e1e] shadow-sm sticky top-0 z-50">
        <div class="flex items-center gap-3">
            <div class="w-10 h-10 bg-brand-500 rounded-full flex items-center justify-center text-white">
                <i class="ph-fill ph-car-profile text-2xl"></i>
            </div>
            <div>
                <h1 class="font-bold text-lg leading-tight">Matías Morales</h1>
                <p class="text-xs text-brand-600 uppercase font-bold">Remis & Traslados</p>
            </div>
        </div>
        <span class="bg-brand-50 text-brand-600 text-[10px] font-bold px-2 py-1 rounded-full border border-brand-100 dark:bg-brand-900/30 dark:text-brand-400">
            <i class="ph-fill ph-shield-check"></i> Seguro
        </span>
    </header>

    <main class="flex-grow p-4 max-w-md mx-auto w-full">
        <div class="text-center mt-4 mb-6">
            <h2 class="text-3xl font-bold dark:text-white mb-2">¿Dónde quieres ir hoy?</h2>
            <p class="text-slate-500 text-sm">Viaja cómodo y rápido en San Juan.</p>
        </div>

        <!-- Tarjeta de Reserva -->
        <div class="bg-white dark:bg-[#1e1e1e] rounded-3xl shadow-lg dark:border dark:border-[#333] p-5 relative">
            
            <!-- Origen -->
            <div class="mb-5 relative">
                <input type="text" id="origin-input" placeholder="Lugar de recogida..." 
                    class="w-full bg-slate-50 dark:bg-[#2a2a2a] dark:text-white border border-slate-200 dark:border-[#444] rounded-xl py-3 px-4 text-sm focus:outline-none focus:ring-2 focus:ring-brand-500">
                <ul id="origin-suggestions" class="absolute w-full mt-1 bg-white dark:bg-[#2a2a2a] border rounded-xl shadow-xl z-50 hidden max-h-40 overflow-y-auto"></ul>
            </div>

            <!-- Destino -->
            <div class="mb-6 relative">
                <input type="text" id="destination-input" placeholder="¿A dónde vas?" 
                    class="w-full bg-slate-50 dark:bg-[#2a2a2a] dark:text-white border border-slate-200 dark:border-[#444] rounded-xl py-3 px-4 text-sm focus:outline-none focus:ring-2 focus:ring-brand-500">
                <ul id="destination-suggestions" class="absolute w-full mt-1 bg-white dark:bg-[#2a2a2a] border rounded-xl shadow-xl z-50 hidden max-h-40 overflow-y-auto"></ul>
            </div>

            <!-- Resultado -->
            <div id="estimate-result" class="hidden border-t pt-5">
                <div class="flex justify-between items-end mb-4">
                    <div>
                        <p class="text-xs text-slate-500 uppercase">Precio Estimado</p>
                        <p class="text-4xl font-black text-brand-600">$<span id="price-display">0</span></p>
                    </div>
                    <div class="text-right">
                        <p class="text-xs text-slate-500 uppercase">Distancia</p>
                        <p class="text-lg font-bold"><span id="distance-display">0</span> km</p>
                    </div>
                </div>

                <button id="whatsapp-btn" class="w-full bg-[#25D366] hover:bg-[#1ebe57] text-white font-bold py-4 rounded-xl flex items-center justify-center gap-2 shadow-lg">
                    <i class="ph-fill ph-whatsapp-logo text-2xl"></i>
                    <span>Pedir Viaje por WhatsApp</span>
                </button>
            </div>
            
            <div id="initial-state" class="text-center py-4 text-slate-400 text-sm">
                Ingresa origen y destino para calcular.
            </div>
        </div>
    </main>

    <footer class="py-6 text-center text-xs text-slate-400">
        <p>&copy; 2026 Remis Matías Morales. San Juan, Argentina.</p>
    </footer>

    <script>
        const PRICE_PER_KM = 1000;
        const WHATSAPP_NUMBER = "5492645027010";
        let originData = null, destinationData = null;

        async function searchLocation(query, isOrigin) {
            if (query.length < 3) return;
            const url = `https://nominatim.openstreetmap.org/search?format=json&q=${encodeURIComponent(query + ", San Juan, Argentina")}&limit=5`;
            const response = await fetch(url);
            const data = await response.json();
            renderSuggestions(data, isOrigin);
        }

        function renderSuggestions(results, isOrigin) {
            const list = isOrigin ? document.getElementById('origin-suggestions') : document.getElementById('destination-suggestions');
            list.innerHTML = '';
            list.classList.remove('hidden');
            results.forEach(place => {
                const li = document.createElement('li');
                li.className = "px-4 py-2 hover:bg-slate-100 dark:hover:bg-gray-700 cursor-pointer text-sm dark:text-white";
                li.textContent = place.display_name.split(',').slice(0, 2).join(',');
                li.onclick = () => {
                    const input = isOrigin ? document.getElementById('origin-input') : document.getElementById('destination-input');
                    input.value = li.textContent;
                    if(isOrigin) originData = place; else destinationData = place;
                    list.classList.add('hidden');
                    calculate();
                };
                list.appendChild(li);
            });
        }

        function calculate() {
            if (originData && destinationData) {
                const dist = Math.sqrt(Math.pow(originData.lat - destinationData.lat, 2) + Math.pow(originData.lon - destinationData.lon, 2)) * 111 * 1.3;
                const finalDist = Math.max(1, dist);
                document.getElementById('distance-display').textContent = finalDist.toFixed(1);
                document.getElementById('price-display').textContent = Math.round(finalDist * PRICE_PER_KM).toLocaleString('es-AR');
                document.getElementById('initial-state').classList.add('hidden');
                document.getElementById('estimate-result').classList.remove('hidden');
            }
        }

        document.getElementById('whatsapp-btn').onclick = () => {
            const msg = `¡Hola Matías! Necesito un viaje.\n*Origen:* ${document.getElementById('origin-input').value}\n*Destino:* ${document.getElementById('destination-input').value}\n*Precio estimado:* $${document.getElementById('price-display').textContent}`;
            window.open(`https://wa.me/${WHATSAPP_NUMBER}?text=${encodeURIComponent(msg)}`, '_blank');
        };

        document.getElementById('origin-input').oninput = (e) => searchLocation(e.target.value, true);
        document.getElementById('destination-input').oninput = (e) => searchLocation(e.target.value, false);
    </script>
</body>
</html>
