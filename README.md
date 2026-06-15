<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>LA RUELLE — Suivi de Commandes & Stock</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }
    
    body {
      font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Arial, sans-serif;
      background: linear-gradient(135deg, #1a1a2e 0%, #16213e 50%, #0f3460 100%);
      color: #333;
      min-height: 100vh;
    }

    /* Header */
    .header {
      background: rgba(15, 52, 96, 0.95);
      border-bottom: 1px solid #2d5a8c;
      padding: 20px;
      position: sticky;
      top: 0;
      z-index: 40;
      box-shadow: 0 2px 10px rgba(0,0,0,0.3);
    }

    .header-content {
      max-width: 1200px;
      margin: 0 auto;
    }

    .header h1 {
      color: white;
      font-size: 28px;
      margin-bottom: 5px;
    }

    .header p {
      color: #b0c4de;
      font-size: 12px;
    }

    .tabs {
      display: flex;
      gap: 10px;
      margin-top: 15px;
      flex-wrap: wrap;
    }

    .tab-btn {
      padding: 10px 16px;
      border: none;
      border-radius: 8px;
      cursor: pointer;
      font-weight: 600;
      font-size: 14px;
      background: #2d5a8c;
      color: #b0c4de;
      transition: all 0.3s;
    }

    .tab-btn.active {
      background: #2d6be4;
      color: white;
      box-shadow: 0 0 15px rgba(45, 107, 228, 0.5);
    }

    .tab-btn:hover {
      background: #3a6fa8;
    }

    /* Main Container */
    .container {
      max-width: 1200px;
      margin: 30px auto;
      padding: 0 20px;
    }

    /* Tabs Content */
    .tab-content {
      display: none;
    }

    .tab-content.active {
      display: block;
    }

    /* KPI Cards */
    .kpi-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 20px;
      margin-bottom: 30px;
    }

    .kpi-card {
      background: linear-gradient(135deg, #2d6be4 0%, #1e3a5f 100%);
      color: white;
      padding: 25px;
      border-radius: 12px;
      box-shadow: 0 8px 20px rgba(0,0,0,0.3);
      transition: transform 0.3s, box-shadow 0.3s;
    }

    .kpi-card:hover {
      transform: translateY(-5px);
      box-shadow: 0 12px 30px rgba(45, 107, 228, 0.4);
    }

    .kpi-card.green {
      background: linear-gradient(135deg, #27ae60 0%, #1a5f3f 100%);
    }

    .kpi-card.orange {
      background: linear-gradient(135deg, #e67e22 0%, #8b4d1f 100%);
    }

    .kpi-card.red {
      background: linear-gradient(135deg, #e74c3c 0%, #8b2e1f 100%);
    }

    .kpi-card.purple {
      background: linear-gradient(135deg, #8e44ad 0%, #4a235a 100%);
    }

    .kpi-label {
      font-size: 12px;
      opacity: 0.9;
      margin-bottom: 10px;
      font-weight: 600;
    }

    .kpi-value {
      font-size: 32px;
      font-weight: bold;
    }

    /* Tables */
    table {
      width: 100%;
      background: white;
      border-collapse: collapse;
      border-radius: 12px;
      overflow: hidden;
      box-shadow: 0 8px 20px rgba(0,0,0,0.2);
      margin-bottom: 30px;
    }

    thead {
      background: #2d5a8c;
      color: white;
    }

    th {
      padding: 15px;
      text-align: left;
      font-weight: 600;
      font-size: 13px;
      border-right: 1px solid #1e3a5f;
    }

    td {
      padding: 12px 15px;
      border-bottom: 1px solid #e0e0e0;
      font-size: 13px;
    }

    tr:nth-child(even) {
      background: #f8f9fa;
    }

    tr:hover {
      background: #e8f0f8;
    }

    /* Buttons */
    .btn {
      padding: 10px 16px;
      border: none;
      border-radius: 8px;
      cursor: pointer;
      font-weight: 600;
      font-size: 13px;
      transition: all 0.3s;
    }

    .btn-primary {
      background: #2d6be4;
      color: white;
    }

    .btn-primary:hover {
      background: #1e3a5f;
    }

    .btn-small {
      padding: 6px 10px;
      font-size: 12px;
    }

    .btn-danger {
      background: #e74c3c;
      color: white;
    }

    .btn-danger:hover {
      background: #c0392b;
    }

    /* Form */
    .form-group {
      margin-bottom: 15px;
    }

    label {
      display: block;
      margin-bottom: 5px;
      font-weight: 600;
      font-size: 13px;
      color: #333;
    }

    input, select {
      width: 100%;
      padding: 10px;
      border: 1px solid #ddd;
      border-radius: 6px;
      font-size: 13px;
      font-family: inherit;
    }

    input:focus, select:focus {
      outline: none;
      border-color: #2d6be4;
      box-shadow: 0 0 5px rgba(45, 107, 228, 0.3);
    }

    /* Modal */
    .modal {
      display: none;
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      background: rgba(0,0,0,0.6);
      z-index: 100;
      align-items: center;
      justify-content: center;
    }

    .modal.active {
      display: flex;
    }

    .modal-content {
      background: white;
      padding: 30px;
      border-radius: 12px;
      max-width: 600px;
      width: 90%;
      max-height: 90vh;
      overflow-y: auto;
      box-shadow: 0 20px 60px rgba(0,0,0,0.4);
    }

    .modal-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 20px;
      border-bottom: 2px solid #e0e0e0;
      padding-bottom: 15px;
    }

    .modal-header h2 {
      color: #1a1a2e;
      font-size: 20px;
    }

    .close-btn {
      background: none;
      border: none;
      font-size: 24px;
      cursor: pointer;
      color: #999;
    }

    .close-btn:hover {
      color: #333;
    }

    /* Status Badges */
    .badge {
      padding: 4px 10px;
      border-radius: 20px;
      font-size: 11px;
      font-weight: bold;
      text-align: center;
      display: inline-block;
    }

    .badge-livré {
      background: #d4edda;
      color: #155724;
    }

    .badge-cours {
      background: #fff3cd;
      color: #856404;
    }

    .badge-attente {
      background: #ffe8cc;
      color: #7b3f00;
    }

    .badge-annulé {
      background: #f8d7da;
      color: #721c24;
    }

    .badge-ok {
      background: #d4edda;
      color: #155724;
    }

    .badge-alert {
      background: #f8d7da;
      color: #721c24;
    }

    /* Search */
    .search-box {
      margin-bottom: 20px;
    }

    .search-box input {
      max-width: 400px;
      background: rgba(255,255,255,0.1);
      color: white;
      border: 1px solid rgba(255,255,255,0.2);
    }

    .search-box input::placeholder {
      color: rgba(255,255,255,0.5);
    }

    /* Action Buttons */
    .btn-group {
      display: flex;
      gap: 8px;
      justify-content: center;
    }

    /* Toolbar */
    .toolbar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 20px;
      flex-wrap: wrap;
      gap: 15px;
    }

    .toolbar h2 {
      color: white;
      font-size: 22px;
      flex: 1;
    }

    /* Form Grid */
    .form-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 15px;
    }

    /* Modal Footer */
    .modal-footer {
      display: flex;
      gap: 10px;
      justify-content: flex-end;
      margin-top: 25px;
      padding-top: 15px;
      border-top: 1px solid #e0e0e0;
    }

    /* Bar Chart */
    .bar-chart {
      display: flex;
      align-items: center;
      gap: 10px;
      margin-bottom: 15px;
    }

    .bar-label {
      min-width: 50px;
      font-weight: bold;
      color: #333;
    }

    .bar-container {
      flex: 1;
      background: #e0e0e0;
      border-radius: 5px;
      height: 30px;
      overflow: hidden;
    }

    .bar-fill {
      background: linear-gradient(90deg, #2d6be4, #1e3a5f);
      height: 100%;
      display: flex;
      align-items: center;
      justify-content: flex-end;
      padding-right: 10px;
      color: white;
      font-weight: bold;
      font-size: 12px;
    }
  </style>
</head>
<body>
  <!-- Header -->
  <div class="header">
    <div class="header-content">
      <h1>📦 LA RUELLE</h1>
      <p>Suivi intelligent des commandes et du stock</p>
      
      <div class="tabs">
        <button class="tab-btn active" onclick="switchTab(event, 'dashboard')">📊 Tableau de bord</button>
        <button class="tab-btn" onclick="switchTab(event, 'orders')">📦 Commandes</button>
        <button class="tab-btn" onclick="switchTab(event, 'stock')">📋 Stock</button>
      </div>
    </div>
  </div>

  <!-- Main Container -->
  <div class="container">
    <!-- Dashboard Tab -->
    <div id="dashboard" class="tab-content active">
      <div class="kpi-grid" id="kpiGrid"></div>
      
      <div style="display: grid; grid-template-columns: 1fr 1fr; gap: 30px; margin-bottom: 30px;">
        <div style="background: white; padding: 25px; border-radius: 12px; box-shadow: 0 8px 20px rgba(0,0,0,0.2);">
          <h2 style="margin-bottom: 20px; color: #1a1a2e;">📅 Meilleurs jours</h2>
          <div id="dayChart"></div>
        </div>
        
        <div style="background: white; padding: 25px; border-radius: 12px; box-shadow: 0 8px 20px rgba(0,0,0,0.2);">
          <h2 style="margin-bottom: 20px; color: #1a1a2e;">⏰ Heures de pointe</h2>
          <div id="hourChart"></div>
        </div>
      </div>
    </div>

    <!-- Orders Tab -->
    <div id="orders" class="tab-content">
      <div class="toolbar">
        <h2>Commandes du mois</h2>
        <button class="btn btn-primary" onclick="openOrderForm()">➕ Nouvelle commande</button>
      </div>

      <div class="search-box">
        <input type="text" id="searchClient" placeholder="Chercher par client..." onkeyup="filterOrders()">
      </div>

      <table id="ordersTable">
        <thead>
          <tr>
            <th>N°</th>
            <th>Date</th>
            <th>Client</th>
            <th>Produit</th>
            <th style="text-align: center;">Qté</th>
            <th style="text-align: right;">Total</th>
            <th style="text-align: center;">Statut</th>
            <th style="text-align: right;">Reste</th>
            <th style="text-align: center;">Action</th>
          </tr>
        </thead>
        <tbody id="ordersList"></tbody>
      </table>
    </div>

    <!-- Stock Tab -->
    <div id="stock" class="tab-content">
      <!-- Ajout du bouton d'ajout de stock -->
      <div class="toolbar">
        <h2>Gestion du stock</h2>
        <button class="btn btn-primary" onclick="openStockForm()">➕ Nouveau produit</button>
      </div>

      <table id="stockTable">
        <thead>
          <tr>
            <th>Ref</th>
            <th>Produit</th>
            <th>Catégorie</th>
            <th style="text-align: right;">Prix Unitaire</th>
            <th style="text-align: center;">Initial</th>
            <th style="text-align: center;">Vendu</th>
            <th style="text-align: center;">Actuel</th>
            <th style="text-align: center;">Mini</th>
            <th style="text-align: center;">Alerte</th>
            <th style="text-align: center;">Action</th>
          </tr>
        </thead>
        <tbody id="stockList"></tbody>
      </table>
    </div>
  </div>

  <!-- Modal Commandes -->
  <div id="orderModal" class="modal">
    <div class="modal-content">
      <div class="modal-header">
        <h2 id="modalTitle">✨ Nouvelle commande</h2>
        <button class="close-btn" onclick="closeOrderForm()">✕</button>
      </div>

      <form id="orderForm" onsubmit="saveOrder(event)">
        <div class="form-grid">
          <div class="form-group">
            <label>Date</label>
            <input type="date" id="formDate" required>
          </div>

          <div class="form-group">
            <label>Heure</label>
            <input type="time" id="formTime" required>
          </div>

          <div class="form-group" style="grid-column: 1 / -1;">
            <label>Client</label>
            <input type="text" id="formClient" placeholder="Nom du client" required>
          </div>

          <div class="form-group" style="grid-column: 1 / -1;">
            <label>Produit</label>
            <select id="formProduct" onchange="handleProductChange()" required>
              <option value="">Sélectionner un produit...</option>
            </select>
          </div>

          <div class="form-group">
            <label>Qté</label>
            <input type="number" id="formQty" value="1" min="1" required>
          </div>

          <div class="form-group">
            <label>Prix FCFA</label>
            <input type="number" id="formPrice" value="0" min="0" required>
          </div>

          <div class="form-group">
            <label>Montant payé FCFA</label>
            <input type="number" id="formPaid" value="0" min="0">
          </div>

          <div class="form-group">
            <label>Statut</label>
            <select id="formStatus" required>
              <option>En attente</option>
              <option>En cours</option>
              <option>Livré</option>
              <option>Annulé</option>
            </select>
          </div>

          <div class="form-group" style="grid-column: 1 / -1;">
            <label>Mode paiement</label>
            <select id="formMode">
              <option value="">--</option>
              <option>Espèces</option>
              <option>Orange Money</option>
              <option>Mobile Money</option>
              <option>Wave</option>
              <option>Virement</option>
            </select>
          </div>
        </div>

        <div class="modal-footer">
          <button type="button" class="btn" onclick="closeOrderForm()" style="background: #e0e0e0; color: #333;">Annuler</button>
          <button type="submit" class="btn btn-primary">✓ Enregistrer</button>
        </div>
      </form>
    </div>
  </div>

  <!-- Modal Stock (Nouveau) -->
  <div id="stockModal" class="modal">
    <div class="modal-content">
      <div class="modal-header">
        <h2 id="stockModalTitle">✨ Nouveau produit</h2>
        <button class="close-btn" onclick="closeStockForm()">✕</button>
      </div>

      <form id="stockForm" onsubmit="saveStock(event)">
        <div class="form-grid">
          <div class="form-group" style="grid-column: 1 / -1;">
            <label>Nom du produit</label>
            <input type="text" id="formStockProduct" placeholder="ex: Écouteurs Pro" required>
          </div>

          <div class="form-group">
            <label>Catégorie</label>
            <input type="text" id="formStockCategory" placeholder="ex: Audio" required>
          </div>

          <div class="form-group">
            <label>Prix de vente par défaut (FCFA)</label>
            <input type="number" id="formStockPrice" value="0" min="0" required>
          </div>

          <div class="form-group">
            <label>Stock Initial</label>
            <input type="number" id="formStockInitial" value="10" min="0" required>
          </div>

          <div class="form-group">
            <label>Stock Alerte Minimum</label>
            <input type="number" id="formStockMin" value="3" min="0" required>
          </div>
        </div>

        <div class="modal-footer">
          <button type="button" class="btn" onclick="closeStockForm()" style="background: #e0e0e0; color: #333;">Annuler</button>
          <button type="submit" class="btn btn-primary">✓ Enregistrer</button>
        </div>
      </form>
    </div>
  </div>

  <script>
    // Data
    let orders = [];
    let stock = [];
    let editingId = null;
    let editingStockRef = null; // Nouvelle référence pour modification stock

    const defaultOrders = [
      { id: 'CMD-001', date: '2026-06-13', time: '08:30', client: 'Konan Koffi', product: 'Pochette téléphone', qty: 3, price: 2500, status: 'Livré', paid: 7500, mode: 'Orange Money' },
      { id: 'CMD-002', date: '2026-06-13', time: '09:15', client: 'Aya Bamba', product: 'Coque iPhone 14', qty: 1, price: 8000, status: 'En cours', paid: 5000, mode: 'Mobile Money' },
      { id: 'CMD-003', date: '2026-06-13', time: '10:00', client: 'Djiby Traoré', product: 'Chargeur rapide', qty: 2, price: 3500, status: 'En attente', paid: 0, mode: '' },
      { id: 'CMD-004', date: '2026-06-13', time: '11:45', client: 'Marie Kouassi', product: 'Écouteurs Bluetooth', qty: 1, price: 12000, status: 'Livré', paid: 12000, mode: 'Espèces' },
      { id: 'CMD-005', date: '2026-06-13', time: '14:20', client: 'Seydou Fall', product: 'Powerbank 20000mAh', qty: 1, price: 9500, status: 'Annulé', paid: 0, mode: '' },
      { id: 'CMD-006', date: '2026-06-13', time: '15:00', client: 'Binta Diallo', product: 'Film protection', qty: 4, price: 1500, status: 'Livré', paid: 6000, mode: 'Wave' },
    ];

    const defaultStock = [
      { ref: 'REF-001', product: 'Pochette téléphone', category: 'Accessoires', initial: 50, minStock: 10, price: 2500 },
      { ref: 'REF-002', product: 'Coque iPhone 14', category: 'Coques', initial: 30, minStock: 5, price: 8000 },
      { ref: 'REF-003', product: 'Chargeur rapide', category: 'Chargeurs', initial: 40, minStock: 10, price: 3500 },
      { ref: 'REF-004', product: 'Écouteurs Bluetooth', category: 'Audio', initial: 20, minStock: 5, price: 12000 },
      { ref: 'REF-005', product: 'Powerbank 20000mAh', category: 'Chargeurs', initial: 15, minStock: 3, price: 9500 },
      { ref: 'REF-006', product: 'Film protection', category: 'Accessoires', initial: 100, minStock: 20, price: 1500 },
    ];

    // Init
    function init() {
      const saved = localStorage.getItem('laRuelle');
      if (saved) {
        try {
          const data = JSON.parse(saved);
          orders = data.orders || defaultOrders;
          stock = data.stock || defaultStock;
        } catch {
          orders = defaultOrders;
          stock = defaultStock;
        }
      } else {
        orders = defaultOrders;
        stock = defaultStock;
      }

      document.getElementById('formDate').valueAsDate = new Date();
      updateAll();
    }

    function save() {
      localStorage.setItem('laRuelle', JSON.stringify({ orders, stock }));
    }

    function updateAll() {
      updateKPIs();
      updateOrdersTable();
      updateStockTable();
      updateProductSelect();
    }

    function getTotal(qty, price) {
      return qty * price;
    }

    function getSoldQty(productName) {
      return orders
        .filter(o => o.product === productName && o.status !== 'Annulé')
        .reduce((sum, o) => sum + o.qty, 0);
    }

    function getCurrentStock(productName) {
      const s = stock.find(st => st.product === productName);
      return s ? s.initial - getSoldQty(productName) : 0;
    }

    function updateKPIs() {
      const monthOrders = orders.filter(o => {
        const d = new Date(o.date);
        const now = new Date();
        return d.getMonth() === now.getMonth() && d.getFullYear() === now.getFullYear();
      });

      const kpis = [
        { label: '💰 CA du mois', value: monthOrders.reduce((s, o) => s + getTotal(o.qty, o.price), 0), format: 'K', color: '' },
        { label: '✅ Livrées', value: monthOrders.filter(o => o.status === 'Livré').length, format: '', color: 'green' },
        { label: '⏳ Pending', value: monthOrders.filter(o => ['En attente', 'En cours'].includes(o.status)).length, format: '', color: 'orange' },
        { label: '💵 Encaissé', value: monthOrders.reduce((s, o) => s + (o.status === 'Livré' ? o.paid : 0), 0), format: 'K', color: '' },
        { label: '🔴 À encaisser', value: monthOrders.reduce((s, o) => o.status !== 'Annulé' ? s + (getTotal(o.qty, o.price) - o.paid) : s, 0), format: 'K', color: 'red' },
        { label: '⚠️ Stock bas', value: stock.filter(s => getCurrentStock(s.product) <= s.minStock).length, format: '', color: 'purple' },
      ];

      const grid = document.getElementById('kpiGrid');
      grid.innerHTML = kpis.map(kpi => `
        <div class="kpi-card ${kpi.color}">
          <div class="kpi-label">${kpi.label}</div>
          <div class="kpi-value">${kpi.value >= 1000 ? (kpi.value / 1000).toFixed(0) + kpi.format : kpi.value}</div>
        </div>
      `).join('');

      updateCharts(monthOrders);
    }

    function updateCharts(monthOrders) {
      const dayNames = ['Lun', 'Mar', 'Mer', 'Jeu', 'Ven', 'Sam', 'Dim'];
      const daysSales = Array(7).fill(0);
      monthOrders.forEach(o => {
        if (o.status !== 'Annulé') {
          const d = new Date(o.date);
          const dow = (d.getDay() + 6) % 7;
          daysSales[dow] += getTotal(o.qty, o.price);
        }
      });

      const maxDay = Math.max(...daysSales, 1);
      const dayChart = document.getElementById('dayChart');
      dayChart.innerHTML = dayNames.map((day, i) => `
        <div class="bar-chart">
          <div class="bar-label">${day}</div>
          <div class="bar-container">
            <div class="bar-fill" style="width: ${(daysSales[i] / maxDay) * 100}%">
              ${daysSales[i] > 0 ? (daysSales[i] / 1000).toFixed(0) + 'K' : ''}
            </div>
          </div>
        </div>
      `).join('');

      const hourBands = ['08-10', '10-12', '12-14', '14-16', '16-18', '18-20'];
      const hourSales = Array(6).fill(0);
      monthOrders.forEach(o => {
        if (o.status !== 'Annulé') {
          const hour = parseInt(o.time.split(':')[0]);
          const idx = Math.floor((hour - 8) / 2);
          if (idx >= 0 && idx < 6) hourSales[idx] += getTotal(o.qty, o.price);
        }
      });

      const maxHour = Math.max(...hourSales, 1);
      const hourChart = document.getElementById('hourChart');
      hourChart.innerHTML = hourBands.map((band, i) => `
        <div class="bar-chart">
          <div class="bar-label">${band}h</div>
          <div class="bar-container">
            <div class="bar-fill" style="width: ${(hourSales[i] / maxHour) * 100}%">
              ${hourSales[i] > 0 ? (hourSales[i] / 1000).toFixed(0) + 'K' : ''}
            </div>
          </div>
        </div>
      `).join('');
    }

    function updateOrdersTable() {
      const search = document.getElementById('searchClient').value.toLowerCase();
      const filtered = orders.filter(o => !search || o.client.toLowerCase().includes(search));
      
      const tbody = document.getElementById('ordersList');
      tbody.innerHTML = filtered.map(o => {
        const total = getTotal(o.qty, o.price);
        const remaining = total - o.paid;
        const badgeClass = {
          'Livré': 'badge-livré',
          'En cours': 'badge-cours',
          'En attente': 'badge-attente',
          'Annulé': 'badge-annulé',
        }[o.status] || '';

        return `
          <tr>
            <td><strong>${o.id}</strong></td>
            <td>${o.date}</td>
            <td>${o.client}</td>
            <td>${o.product}</td>
            <td style="text-align: center;">${o.qty}</td>
            <td style="text-align: right;">${total.toLocaleString('fr-FR')}F</td>
            <td style="text-align: center;"><span class="badge ${badgeClass}">${o.status}</span></td>
            <td style="text-align: right; font-weight: bold; color: ${remaining > 0 ? '#e74c3c' : '#27ae60'};">${remaining}F</td>
            <td style="text-align: center;">
              <div class="btn-group">
                <button class="btn btn-primary btn-small" onclick="editOrder('${o.id}')">✎</button>
                <button class="btn btn-danger btn-small" onclick="deleteOrder('${o.id}')">🗑</button>
              </div>
            </td>
          </tr>
        `;
      }).join('');
    }

    function updateStockTable() {
      const tbody = document.getElementById('stockList');
      tbody.innerHTML = stock.map(s => {
        const sold = getSoldQty(s.product);
        const current = getCurrentStock(s.product);
        const isLow = current <= s.minStock;

        return `
          <tr>
            <td><strong>${s.ref}</strong></td>
            <td>${s.product}</td>
            <td>${s.category}</td>
            <td style="text-align: right;">${(s.price || 0).toLocaleString('fr-FR')} F</td>
            <td style="text-align: center;">${s.initial}</td>
            <td style="text-align: center; color: #e67e22; font-weight: bold;">${sold}</td>
            <td style="text-align: center; font-weight: bold; color: ${isLow ? '#e74c3c' : '#27ae60'};">${current}</td>
            <td style="text-align: center;">${s.minStock}</td>
            <td style="text-align: center;"><span class="badge ${isLow ? 'badge-alert' : 'badge-ok'}">${isLow ? '⚠️ RÉAPPRO' : '✅ OK'}</span></td>
            <!-- Ajout des actions de modification/suppression de stock -->
            <td style="text-align: center;">
              <div class="btn-group">
                <button class="btn btn-primary btn-small" onclick="editStock('${s.ref}')">✎</button>
                <button class="btn btn-danger btn-small" onclick="deleteStock('${s.ref}')">🗑</button>
              </div>
            </td>
          </tr>
        `;
      }).join('');
    }

    function updateProductSelect() {
      const select = document.getElementById('formProduct');
      select.innerHTML = '<option value="">Sélectionner un produit...</option>' + 
        stock.map(s => `<option value="${s.product}">${s.product}</option>`).join('');
    }

    function handleProductChange() {
      const selectedProduct = document.getElementById('formProduct').value;
      const item = stock.find(s => s.product === selectedProduct);
      if (item && item.price) {
        document.getElementById('formPrice').value = item.price;
      }
    }

    function switchTab(e, tabName) {
      document.querySelectorAll('.tab-content').forEach(t => t.classList.remove('active'));
      document.getElementById(tabName).classList.add('active');
      document.querySelectorAll('.tab-btn').forEach(b => b.classList.remove('active'));
      e.currentTarget.classList.add('active');
    }

    // --- FONCTIONS COMMANDES ---
    function openOrderForm() {
      editingId = null;
      document.getElementById('modalTitle').textContent = '✨ Nouvelle commande';
      document.getElementById('orderForm').reset();
      document.getElementById('formDate').valueAsDate = new Date();
      document.getElementById('orderModal').classList.add('active');
    }

    function editOrder(id) {
      const order = orders.find(o => o.id === id);
      if (!order) return;
      editingId = id;
      document.getElementById('modalTitle').textContent = '✏️ Modifier commande';
      document.getElementById('formDate').value = order.date;
      document.getElementById('formTime').value = order.time;
      document.getElementById('formClient').value = order.client;
      document.getElementById('formProduct').value = order.product;
      document.getElementById('formQty').value = order.qty;
      document.getElementById('formPrice').value = order.price;
      document.getElementById('formPaid').value = order.paid;
      document.getElementById('formStatus').value = order.status;
      document.getElementById('formMode').value = order.mode;
      document.getElementById('orderModal').classList.add('active');
    }

    function closeOrderForm() {
      document.getElementById('orderModal').classList.remove('active');
      editingId = null;
    }

    function saveOrder(e) {
      e.preventDefault();
      const newOrder = {
        date: document.getElementById('formDate').value,
        time: document.getElementById('formTime').value,
        client: document.getElementById('formClient').value,
        product: document.getElementById('formProduct').value,
        qty: parseInt(document.getElementById('formQty').value),
        price: parseInt(document.getElementById('formPrice').value),
        paid: parseInt(document.getElementById('formPaid').value) || 0,
        status: document.getElementById('formStatus').value,
        mode: document.getElementById('formMode').value,
      };

      if (editingId) {
        const idx = orders.findIndex(o => o.id === editingId);
        if (idx >= 0) {
          orders[idx] = { ...orders[idx], ...newOrder };
        }
      } else {
        const numericIds = orders
          .map(o => parseInt(o.id.replace('CMD-', '')))
          .filter(id => !isNaN(id));
        const maxId = numericIds.length > 0 ? Math.max(...numericIds) : 0;
        const newId = `CMD-${String(maxId + 1).padStart(3, '0')}`;
        
        orders.push({ id: newId, ...newOrder });
      }

      save();
      updateAll();
      closeOrderForm();
    }

    function deleteOrder(id) {
      if (confirm('Supprimer cette commande ?')) {
        orders = orders.filter(o => o.id !== id);
        save();
        updateAll();
      }
    }

    function filterOrders() {
      updateOrdersTable();
    }

    // --- FONCTIONS STOCK (NOUVEAU) ---
    function openStockForm() {
      editingStockRef = null;
      document.getElementById('stockModalTitle').textContent = '✨ Nouveau produit';
      document.getElementById('stockForm').reset();
      document.getElementById('stockModal').classList.add('active');
    }

    function editStock(ref) {
      const item = stock.find(s => s.ref === ref);
      if (!item) return;
      editingStockRef = ref;
      document.getElementById('stockModalTitle').textContent = '✏️ Modifier le stock';
      document.getElementById('formStockProduct').value = item.product;
      document.getElementById('formStockCategory').value = item.category;
      document.getElementById('formStockPrice').value = item.price || 0;
      document.getElementById('formStockInitial').value = item.initial;
      document.getElementById('formStockMin').value = item.minStock;
      document.getElementById('stockModal').classList.add('active');
    }

    function closeStockForm() {
      document.getElementById('stockModal').classList.remove('active');
      editingStockRef = null;
    }

    function saveStock(e) {
      e.preventDefault();
      const newProduct = document.getElementById('formStockProduct').value.trim();
      
      const newStockData = {
        product: newProduct,
        category: document.getElementById('formStockCategory').value.trim(),
        price: parseInt(document.getElementById('formStockPrice').value) || 0,
        initial: parseInt(document.getElementById('formStockInitial').value) || 0,
        minStock: parseInt(document.getElementById('formStockMin').value) || 0
      };

      if (editingStockRef) {
        const idx = stock.findIndex(s => s.ref === editingStockRef);
        if (idx >= 0) {
          // Si le nom du produit change, on met à jour l'historique de ses commandes pour éviter la perte d'intégrité
          const oldProduct = stock[idx].product;
          if (oldProduct !== newProduct) {
            orders.forEach(o => {
              if (o.product === oldProduct) o.product = newProduct;
            });
          }
          stock[idx] = { ...stock[idx], ...newStockData };
        }
      } else {
        // Génération propre de l'ID Référence
        const numericRefs = stock
          .map(s => parseInt(s.ref.replace('REF-', '')))
          .filter(ref => !isNaN(ref));
        const maxRef = numericRefs.length > 0 ? Math.max(...numericRefs) : 0;
        const newRef = `REF-${String(maxRef + 1).padStart(3, '0')}`;
        
        stock.push({ ref: newRef, ...newStockData });
      }

      save();
      updateAll();
      closeStockForm();
    }

    function deleteStock(ref) {
      const item = stock.find(s => s.ref === ref);
      if (!item) return;

      // Alerte de sécurité : Empêche la casse du tableau de bord si le produit est vendu
      const sold = getSoldQty(item.product);
      if (sold > 0) {
        alert(`Impossible de supprimer "${item.product}". Ce produit est lié à ${sold} commande(s) active(s). Veuillez d'abord annuler ou supprimer ces commandes.`);
        return;
      }

      if (confirm(`Supprimer définitivement le produit "${item.product}" du catalogue ?`)) {
        stock = stock.filter(s => s.ref !== ref);
        save();
        updateAll();
      }
    }

    // Start
    init();
  </script>
</body>
</html>
