# Tableau-de-bord-LaRuelle-<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>LaRuelle Dashboard</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
</head>
<body class="min-h-screen bg-gradient-to-br from-gray-900 via-blue-900 to-gray-900 text-gray-100 font-sans">

    <header class="sticky top-0 z-40 border-b border-gray-700 bg-gray-900/95 backdrop-blur-sm shadow-lg">
        <div class="max-w-7xl mx-auto px-4 py-4">
            <div class="flex items-center justify-between mb-4">
                <div>
                    <h1 class="text-3xl font-bold text-white tracking-wide"><i class="fa-solid fa-store mr-2 text-blue-500"></i> LA RUELLE</h1>
                    <p class="text-sm text-gray-400 mt-1" id="current-date">Suivi complet - Génération dynamique</p>
                </div>
            </div>
            <div class="flex gap-2 flex-wrap">
                <button onclick="switchTab('dashboard')" id="tab-dashboard" class="px-5 py-2.5 rounded-lg font-medium transition-all bg-blue-600 text-white shadow-lg shadow-blue-600/50">
                    <i class="fa-solid fa-chart-pie mr-2"></i> Tableau de bord
                </button>
                <button onclick="switchTab('orders')" id="tab-orders" class="px-5 py-2.5 rounded-lg font-medium transition-all bg-gray-800 text-gray-300 hover:bg-gray-700">
                    <i class="fa-solid fa-box mr-2"></i> Commandes
                </button>
                <button onclick="switchTab('stock')" id="tab-stock" class="px-5 py-2.5 rounded-lg font-medium transition-all bg-gray-800 text-gray-300 hover:bg-gray-700">
                    <i class="fa-solid fa-cubes mr-2"></i> Stock
                </button>
            </div>
        </div>
    </header>

    <main class="max-w-7xl mx-auto px-4 py-8">
        
        <div id="view-dashboard" class="space-y-6 block">
            <div class="grid grid-cols-1 md:grid-cols-4 gap-4">
                <div class="bg-gradient-to-br from-blue-500 to-blue-700 p-6 rounded-xl text-white shadow-lg transform hover:scale-105 transition">
                    <div class="text-sm font-medium opacity-90"><i class="fa-solid fa-wallet mr-2"></i> CA du mois</div>
                    <div class="text-4xl font-bold mt-2" id="kpi-ca">0F</div>
                </div>
                <div class="bg-gradient-to-br from-green-500 to-green-700 p-6 rounded-xl text-white shadow-lg transform hover:scale-105 transition">
                    <div class="text-sm font-medium opacity-90"><i class="fa-solid fa-check-circle mr-2"></i> Livrées</div>
                    <div class="text-4xl font-bold mt-2" id="kpi-delivered">0</div>
                </div>
                <div class="bg-gradient-to-br from-yellow-500 to-yellow-700 p-6 rounded-xl text-white shadow-lg transform hover:scale-105 transition">
                    <div class="text-sm font-medium opacity-90"><i class="fa-solid fa-clock mr-2"></i> En attente</div>
                    <div class="text-4xl font-bold mt-2" id="kpi-pending">0</div>
                </div>
                <div class="bg-gradient-to-br from-purple-500 to-purple-700 p-6 rounded-xl text-white shadow-lg transform hover:scale-105 transition">
                    <div class="text-sm font-medium opacity-90"><i class="fa-solid fa-triangle-exclamation mr-2"></i> Stock bas</div>
                    <div class="text-4xl font-bold mt-2" id="kpi-lowstock">0</div>
                </div>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-2 gap-6 mt-8">
                <div class="bg-white rounded-xl p-6 shadow-xl text-gray-800">
                    <h2 class="text-lg font-bold mb-4"><i class="fa-solid fa-calendar-day text-blue-500 mr-2"></i> Ventes par jour</h2>
                    <canvas id="daysChart" height="200"></canvas>
                </div>
                <div class="bg-white rounded-xl p-6 shadow-xl text-gray-800">
                    <h2 class="text-lg font-bold mb-4"><i class="fa-solid fa-fire text-orange-500 mr-2"></i> Heures de pointe</h2>
                    <canvas id="hoursChart" height="200"></canvas>
                </div>
            </div>
        </div>

        <div id="view-orders" class="space-y-4 hidden">
            <div class="flex flex-col md:flex-row justify-between items-start gap-4 mb-6">
                <div class="flex-1 w-full relative">
                    <i class="fa-solid fa-search absolute left-4 top-3 text-gray-400"></i>
                    <input type="text" placeholder="Chercher par client..." class="w-full pl-12 pr-4 py-3 rounded-xl bg-gray-800 border border-gray-700 text-white focus:outline-none focus:ring-2 focus:ring-blue-500 transition">
                </div>
                <button class="w-full md:w-auto px-6 py-3 bg-blue-600 hover:bg-blue-700 text-white rounded-xl shadow-lg flex items-center justify-center font-bold transition">
                    <i class="fa-solid fa-plus mr-2"></i> Nouvelle Commande
                </button>
            </div>
            
            <div class="bg-white rounded-xl shadow-xl overflow-hidden">
                <div class="p-8 text-center text-gray-500">
                    <i class="fa-solid fa-clipboard-list text-4xl mb-3 text-gray-300"></i>
                    <p>Le tableau des commandes serait généré ici via JavaScript.</p>
                </div>
            </div>
        </div>

        <div id="view-stock" class="space-y-4 hidden">
             <h2 class="text-2xl font-bold text-white mb-4"><i class="fa-solid fa-boxes-stacked mr-2"></i> Gestion du stock</h2>
             <div class="bg-white rounded-xl shadow-xl overflow-hidden">
                <div class="p-8 text-center text-gray-500">
                    <i class="fa-solid fa-dolly text-4xl mb-3 text-gray-300"></i>
                    <p>Le tableau d'inventaire dynamique serait généré ici via JavaScript.</p>
                </div>
            </div>
        </div>

    </main>

    <script>
        // Set Date
        document.getElementById('current-date').innerText = `Suivi complet - ${new Date().toLocaleDateString('fr-FR')}`;

        // Tab Switching Logic (Imperative approach vs React's Declarative)
        function switchTab(tabId) {
            // Hide all views
            ['dashboard', 'orders', 'stock'].forEach(id => {
                document.getElementById(`view-${id}`).classList.add('hidden');
                document.getElementById(`tab-${id}`).className = 'px-5 py-2.5 rounded-lg font-medium transition-all bg-gray-800 text-gray-300 hover:bg-gray-700';
            });
            // Show active
            document.getElementById(`view-${tabId}`).classList.remove('hidden');
            document.getElementById(`tab-${tabId}`).className = 'px-5 py-2.5 rounded-lg font-medium transition-all bg-blue-600 text-white shadow-lg shadow-blue-600/50';
        }

        // Dummy Data Simulation for Charts (Demonstrating "Richer" UI)
        const initCharts = () => {
            const ctxDays = document.getElementById('daysChart').getContext('2d');
            new Chart(ctxDays, {
                type: 'bar',
                data: {
                    labels: ['Lun', 'Mar', 'Mer', 'Jeu', 'Ven', 'Sam', 'Dim'],
                    datasets: [{
                        label: 'Ventes (FCFA)',
                        data: [12000, 19000, 8000, 25000, 22000, 30000, 15000],
                        backgroundColor: 'rgba(59, 130, 246, 0.8)',
                        borderRadius: 6
                    }]
                },
                options: { responsive: true, plugins: { legend: { display: false } } }
            });

            const ctxHours = document.getElementById('hoursChart').getContext('2d');
            new Chart(ctxHours, {
                type: 'line',
                data: {
                    labels: ['08-10', '10-12', '12-14', '14-16', '16-18', '18-20'],
                    datasets: [{
                        label: 'Activité',
                        data: [5, 12, 8, 15, 20, 7],
                        borderColor: 'rgba(249, 115, 22, 1)',
                        backgroundColor: 'rgba(249, 115, 22, 0.2)',
                        borderWidth: 3,
                        fill: true,
                        tension: 0.4
                    }]
                },
                options: { responsive: true, plugins: { legend: { display: false } } }
            });
        };

        // Initialize richer elements
        window.onload = initCharts;
    </script>
</body>
</html>
