<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Acabados Especiales — Gestión Integral</title>
  <base target="_top">
  <style>
    :root {
      --accent-color: #610808;
      --accent-dark: #4d0606;
      --accent-active: #8a0813;
      --accent-soft: rgba(97, 8, 8, 0.1);
      --bg-app: #E8F4F8;
      --bg-main: #FAFBFC;
      --bg-card: #ffffff;
      --bg-header: #ffffff;
      --bg-subtle: #F0F8FC;
      --text-main: #1f2937;
      --text-muted: #6b7280;
      --border-soft: #E5F2F7;
      --border-input: #dbe7ed;
    }

    body.dark-theme {
      --bg-app: #121214;
      --bg-main: #18181b;
      --bg-card: #222227;
      --bg-header: #1e1e23;
      --bg-subtle: #2a2a30;
      --text-main: #f3f4f6;
      --text-muted: #9ca3af;
      --border-soft: #32323a;
      --border-input: #3f3f48;
    }

    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      background: var(--bg-app);
      color: var(--text-main);
      height: 100vh;
      overflow: hidden;
      transition: background 0.25s ease, color 0.25s ease;
    }

    .app-container {
      display: flex;
      height: 100vh;
      width: 100%;
    }

    .sidebar {
      width: 255px;
      background: var(--accent-color);
      color: white;
      flex-shrink: 0;
      overflow-y: auto;
      box-shadow: 2px 0 10px rgba(0,0,0,0.12);
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      z-index: 30;
    }

    .sidebar-header {
      padding: 18px 20px;
      background: var(--accent-dark);
      border-bottom: 1px solid rgba(255,255,255,0.12);
    }

    .sidebar-header h1 {
      font-size: 1.05rem;
      font-weight: 700;
      text-align: center;
      letter-spacing: 0.5px;
    }

    .sidebar-subtitle {
      font-size: 0.72rem;
      text-align: center;
      opacity: 0.85;
      margin-top: 4px;
    }

    .nav-menu {
      list-style: none;
      padding: 14px 0;
    }

    .nav-item {
      margin: 4px 12px;
    }

    .nav-link {
      display: flex;
      align-items: center;
      padding: 10px 14px;
      color: rgba(255,255,255,0.85);
      text-decoration: none;
      border-radius: 8px;
      transition: all 0.25s ease;
      cursor: pointer;
      font-size: 0.88rem;
    }

    .nav-link:hover {
      background: rgba(255,255,255,0.15);
      color: white;
      transform: translateX(4px);
    }

    .nav-link.active {
      background: var(--accent-active);
      color: white;
      font-weight: 600;
      box-shadow: 0 2px 6px rgba(0,0,0,0.2);
    }

    .nav-icon {
      margin-right: 10px;
      font-size: 1.05rem;
      width: 20px;
      text-align: center;
    }

    .sidebar-user-box {
      margin: 12px;
      padding: 12px;
      border-radius: 10px;
      background: rgba(0, 0, 0, 0.22);
      border: 1px solid rgba(255, 255, 255, 0.14);
      font-size: 0.78rem;
    }

    .main-content {
      flex: 1;
      overflow-y: auto;
      background: var(--bg-main);
      min-width: 0;
    }

    .content-header {
      background: var(--bg-header);
      padding: 18px 28px;
      border-bottom: 1px solid var(--border-soft);
      box-shadow: 0 2px 4px rgba(0,0,0,0.04);
    }

    .content-header h2 {
      color: var(--accent-color);
      font-size: 1.4rem;
      font-weight: 700;
    }

    .content-body {
      padding: 24px 28px;
    }

    body.compact-density .content-body {
      padding: 16px 20px;
    }

    .tab-content {
      display: none;
      animation: fadeIn 0.25s ease;
    }

    .tab-content.active {
      display: block;
    }

    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(8px); }
      to { opacity: 1; transform: translateY(0); }
    }

    .card {
      background: var(--bg-card);
      border-radius: 12px;
      box-shadow: 0 4px 6px rgba(0,0,0,0.05);
      margin-bottom: 22px;
      overflow: hidden;
      border: 1px solid var(--border-soft);
    }

    body.compact-density .card {
      margin-bottom: 14px;
    }

    .card-header {
      padding: 14px 20px;
      background: var(--bg-subtle);
      border-bottom: 1px solid var(--border-soft);
      font-weight: 600;
      color: var(--accent-color);
    }

    .card-body {
      padding: 22px;
    }

    body.compact-density .card-body {
      padding: 14px 16px;
    }

    .form-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 18px;
      margin-bottom: 18px;
    }

    .form-group {
      display: flex;
      flex-direction: column;
      position: relative;
    }

    .form-group.full-width {
      grid-column: 1 / -1;
    }

    .form-group label {
      margin-bottom: 6px;
      font-weight: 600;
      color: var(--accent-color);
      font-size: 0.85rem;
    }

    .category-title {
      grid-column: 1 / -1;
      font-size: 1.05rem;
      font-weight: bold;
      color: var(--accent-color);
      margin-top: 8px;
      border-bottom: 2px solid var(--accent-color);
      padding-bottom: 5px;
    }

    input, select, textarea {
      padding: 10px 12px;
      border: 2px solid var(--border-input);
      border-radius: 8px;
      font-size: 0.88rem;
      transition: all 0.2s ease;
      background: var(--bg-card);
      color: var(--text-main);
      font-family: inherit;
    }

    body.compact-density input,
    body.compact-density select,
    body.compact-density textarea {
      padding: 7px 10px;
    }

    input:focus, select:focus, textarea:focus {
      outline: none;
      border-color: var(--accent-color);
      box-shadow: 0 0 0 3px var(--accent-soft);
    }

    .btn {
      padding: 9px 15px;
      border: none;
      border-radius: 8px;
      font-size: 0.84rem;
      font-weight: 600;
      cursor: pointer;
      transition: all 0.2s ease;
      text-decoration: none;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 6px;
    }

    .btn:hover {
      transform: translateY(-1px);
      box-shadow: 0 4px 10px rgba(0,0,0,0.14);
    }

    .btn-primary { background: var(--accent-color); color: white; }
    .btn-secondary { background: #6c757d; color: white; }
    .btn-success { background: #28a745; color: white; }
    .btn-warning { background: #ffc107; color: #111827; }
    .btn-danger { background: #dc3545; color: white; }

    .actions {
      display: flex;
      gap: 10px;
      flex-wrap: wrap;
      margin-bottom: 16px;
    }

    .filter-bar {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
      gap: 14px;
      align-items: end;
      margin-bottom: 18px;
      background: var(--bg-subtle);
      padding: 14px;
      border-radius: 8px;
      border: 1px solid var(--border-soft);
    }

    .db-table {
      width: 100%;
      border-collapse: collapse;
      margin-top: 10px;
    }

    .db-table th, .db-table td {
      border: 1px solid var(--border-input);
      padding: 9px 10px;
      text-align: left;
      font-size: 0.83rem;
    }

    body.compact-density .db-table th,
    body.compact-density .db-table td {
      padding: 6px 8px;
    }

    .db-table th {
      background: var(--accent-color);
      color: white;
      white-space: nowrap;
    }

    /* Estilos de contratos e impresión */
    .contrato-container {
      background: white;
      padding: 25px;
      border-radius: 4px;
      border: 2px solid #000;
      color: #000;
      font-family: Arial, sans-serif;
      margin-bottom: 30px;
      max-width: 850px;
      margin-left: auto;
      margin-right: auto;
    }

    .corporate-header {
      border: 2px solid #610808;
      margin-bottom: 5px;
    }

    .corporate-top {
      background: #610808;
      color: white;
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 10px 15px;
    }

    .corporate-logo-area {
      display: flex;
      align-items: center;
      gap: 15px;
    }

    .corporate-logo-box {
      border: 2px solid white;
      padding: 5px 10px;
      font-weight: bold;
      font-size: 1.5rem;
      letter-spacing: 2px;
    }

    .corporate-title-text h1 {
      font-size: 1.4rem;
      letter-spacing: 1px;
      line-height: 1.2;
    }

    .corporate-footer-bar {
      background: white;
      color: #610808;
      text-align: center;
      font-size: 0.75rem;
      font-weight: bold;
      padding: 4px;
      border-top: 1px solid #610808;
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding-left: 10px;
      padding-right: 10px;
    }

    .doc-header {
      border: 2px solid #000;
      text-align: center;
      padding: 6px;
      font-weight: bold;
      background: #fdfdfd;
      margin: 10px 0;
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding-left: 15px;
      padding-right: 15px;
    }

    .doc-header h3 {
      font-size: 1.1rem;
      letter-spacing: 1px;
      color: #610808;
    }

    .doc-row {
      display: flex;
      border-bottom: 1px solid #000;
      padding: 5px 4px;
      font-size: 0.9rem;
      align-items: center;
    }

    .doc-row .label {
      font-weight: bold;
      min-width: 230px;
      text-transform: uppercase;
      font-size: 0.8rem;
    }

    .doc-row .value {
      flex: 1;
      padding-left: 10px;
      color: #111;
    }

    .abonos-box {
      border: 1px solid #000;
      margin: 5px 0;
      padding: 2px 10px;
    }

    .especificaciones-tabla {
      width: 100%;
      border-collapse: collapse;
      margin-top: 10px;
      border: 2px solid #000;
    }

    .especificaciones-tabla td {
      border: 1px solid #000;
      padding: 4px 8px;
      font-size: 0.8rem;
    }

    .especificaciones-tabla td b {
      color: #610808;
    }

    .condiciones-texto {
      font-size: 0.68rem;
      line-height: 1.3;
      font-family: 'Times New Roman', Times, serif;
      margin-top: 10px;
      text-align: justify;
    }

    .contrato-firmas {
      display: flex;
      justify-content: space-between;
      margin-top: 35px;
      padding: 0 40px;
    }

    .firma-box {
      width: 40%;
      border-top: 1px solid #000;
      text-align: center;
      padding-top: 4px;
      font-weight: bold;
      font-size: 0.8rem;
    }

    /* Estilos complementarios para módulos operativos y multiusuario */
    .auth-tabs {
      display: flex;
      gap: 8px;
      margin-bottom: 18px;
      border-bottom: 2px solid var(--border-soft);
      padding-bottom: 10px;
    }

    .auth-tab-btn {
      padding: 9px 18px;
      border-radius: 8px;
      border: 1px solid var(--border-input);
      background: var(--bg-subtle);
      color: var(--text-main);
      font-weight: 600;
      font-size: 0.86rem;
      cursor: pointer;
    }

    .auth-tab-btn.active {
      background: var(--accent-color);
      color: #fff;
      border-color: var(--accent-color);
    }

    .quick-users-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(210px, 1fr));
      gap: 12px;
      margin-top: 12px;
    }

    .quick-user-card {
      padding: 12px 14px;
      border-radius: 10px;
      border: 1px solid var(--border-input);
      background: var(--bg-subtle);
      display: flex;
      flex-direction: column;
      gap: 6px;
      transition: all 0.2s ease;
    }

    .quick-user-card.active-user {
      border: 2px solid var(--accent-color);
      box-shadow: 0 3px 10px var(--accent-soft);
    }

    .password-wrapper {
      position: relative;
      display: flex;
      align-items: center;
    }

    .password-wrapper input {
      width: 100%;
      padding-right: 42px;
    }

    .toggle-pass-btn {
      position: absolute;
      right: 8px;
      background: transparent;
      border: none;
      cursor: pointer;
      font-size: 0.9rem;
      padding: 4px 6px;
      color: var(--text-muted);
    }

    .dashboard-panels-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(340px, 1fr));
      gap: 20px;
      margin-top: 22px;
    }

    .progress-track {
      width: 100%;
      height: 10px;
      background: var(--bg-subtle);
      border-radius: 999px;
      overflow: hidden;
      border: 1px solid var(--border-input);
      margin-top: 6px;
    }

    .progress-fill {
      height: 100%;
      background: var(--accent-color);
      transition: width 0.3s ease;
    }

    .activity-item {
      padding: 10px 12px;
      border-bottom: 1px solid var(--border-soft);
      font-size: 0.83rem;
      display: flex;
      flex-direction: column;
      gap: 3px;
    }

    .activity-item:last-child {
      border-bottom: none;
    }

    .status-pill {
      display: inline-block;
      padding: 2px 8px;
      border-radius: 999px;
      font-size: 0.72rem;
      font-weight: 700;
    }

    .subnav-pills {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      margin-bottom: 18px;
    }

    .subnav-pill {
      padding: 8px 14px;
      border-radius: 8px;
      border: 1px solid var(--border-input);
      background: var(--bg-subtle);
      color: var(--text-main);
      font-size: 0.84rem;
      font-weight: 600;
      cursor: pointer;
    }

    .subnav-pill.active {
      background: var(--accent-color);
      color: #fff;
      border-color: var(--accent-color);
    }

    .mobile-menu-btn {
      display: none;
      background: var(--accent-color);
      color: #fff;
      border: none;
      border-radius: 8px;
      padding: 8px 12px;
      font-size: 1rem;
      cursor: pointer;
    }

    .toast-banner {
      position: fixed;
      bottom: 20px;
      right: 20px;
      background: #1f2937;
      color: #fff;
      padding: 12px 18px;
      border-radius: 8px;
      border-left: 5px solid var(--accent-color);
      box-shadow: 0 8px 20px rgba(0,0,0,0.22);
      font-size: 0.85rem;
      z-index: 9999;
      display: none;
      max-width: 360px;
    }

    @media (max-width: 820px) {
      .mobile-menu-btn {
        display: inline-flex;
      }
      .sidebar {
        position: fixed;
        left: -265px;
        top: 0;
        height: 100vh;
        transition: left 0.25s ease;
      }
      .sidebar.open {
        left: 0;
      }
      .content-body {
        padding: 16px;
      }
    }

    @media print {
      body * { visibility: hidden; }
      .print-active, .print-active * { visibility: visible; }

      #areaRecibo {
        page-break-after: always;
        break-after: page;
      }

      .print-active {
        position: absolute; left: 0; top: 0; width: 100%; border: none; box-shadow: none; background: white; margin: 0; display: block !important;
      }
      .no-print { display: none !important; }
    }
  </style>
</head>
<body onload="initializeApp()">
  <div id="toastBanner" class="toast-banner"></div>

  <div class="app-container">
    <nav class="sidebar no-print" id="sidebarNav">
      <div>
        <div class="sidebar-header">
          <h1>ACABADOS ESPECIALES</h1>
          <div class="sidebar-subtitle">CLOSETS | COCINAS INTEGRALES</div>
        </div>
        <ul class="nav-menu">
          <li class="nav-item"><a class="nav-link active" onclick="showTab('dashboard', event)"><span class="nav-icon">📊</span> Dashboard</a></li>
          <li class="nav-item"><a class="nav-link" onclick="showTab('contrato', event)"><span class="nav-icon">📄</span> Contrato / Recibo</a></li>
          <li class="nav-item"><a class="nav-link" onclick="showTab('Tiempos de Entrega', event)"><span class="nav-icon">📋</span> Tiempos de Entrega</a></li>
          <li class="nav-item"><a class="nav-link" onclick="showTab('Fabrica', event)"><span class="nav-icon">🏭</span> Fabrica</a></li>
          <li class="nav-item"><a class="nav-link" onclick="showTab('gastos', event)"><span class="nav-icon">💸</span> Registro de Gastos</a></li>
          <li class="nav-item"><a class="nav-link" onclick="showTab('inventario', event)"><span class="nav-icon">📦</span> Inventario</a></li>
          <li class="nav-item"><a class="nav-link" onclick="showTab('Costos', event)"><span class="nav-icon">📈</span> Costos</a></li>
          <li class="nav-item"><a class="nav-link" onclick="showTab('Usuario', event)"><span class="nav-icon">🔍</span> Usuario</a></li>
          <li class="nav-item"><a class="nav-link" onclick="showTab('configuracion', event)"><span class="nav-icon">⚙️</span> Configuración</a></li>
        </ul>
      </div>

      <div class="sidebar-user-box" id="sidebarUserBox">
        <div style="font-weight: 700; margin-bottom: 2px;" id="sidebarActiveUserName">Sin sesión</div>
        <div style="opacity: 0.85; font-size: 0.72rem;" id="sidebarActiveUserRole">Rol: Invitado</div>
        <button type="button" class="btn" onclick="showTab('Usuario')" style="margin-top: 8px; width: 100%; padding: 6px 8px; font-size: 0.75rem; background: rgba(255,255,255,0.18); color: #fff;">
          Cambiar / Gestionar Usuario
        </button>
      </div>
    </nav>

    <div class="main-content">
      <!-- =============================================================== -->
      <!-- 1. DASHBOARD / PANEL PRINCIPAL                                  -->
      <!-- =============================================================== -->
      <div id="dashboard" class="tab-content active">
        <div class="content-header" style="display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 12px;">
          <div style="display: flex; align-items: center; gap: 10px;">
            <button type="button" class="mobile-menu-btn" onclick="toggleMobileSidebar()">☰</button>
            <h2>Dashboard General</h2>
          </div>
          <div style="display: flex; align-items: center; gap: 10px; flex-wrap: wrap;">
            <label for="filtroMesDashboard" style="font-size: 0.9rem; font-weight: bold;">Filtrar por Mes:</label>
            <input type="month" id="filtroMesDashboard" onchange="actualizarDashboard()" style="padding: 6px 10px; border-radius: 6px; font-size: 0.88rem;">
            <button type="button" onclick="limpiarFiltroMesDashboard()" style="background-color: #6c757d; color: white; border: none; padding: 7px 12px; border-radius: 6px; cursor: pointer; font-size: 0.84rem;">
              Todos los meses
            </button>
          </div>
        </div>

        <div class="content-body">
          <!-- KPIs Principales solicitados en tiempo real -->
          <div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(210px, 1fr)); gap: 16px; margin-bottom: 18px;">
            <div class="stat-card" style="background: var(--bg-card); border-left: 5px solid var(--accent-color); padding: 16px; border-radius: 8px; box-shadow: 0 2px 6px rgba(0,0,0,0.07);">
              <div style="font-size: 0.78rem; color: var(--text-muted); font-weight: 700; text-transform: uppercase;">Contratos Activos</div>
              <div id="kpiContratosActivos" style="font-size: 1.6rem; font-weight: 800; color: var(--accent-color); margin-top: 4px;">0</div>
              <small id="subContratosActivos" style="color: var(--text-muted); font-size: 0.75rem;">Vigentes / En fabricación</small>
            </div>

            <div class="stat-card" style="background: var(--bg-card); border-left: 5px solid #28a745; padding: 16px; border-radius: 8px; box-shadow: 0 2px 6px rgba(0,0,0,0.07);">
              <div style="font-size: 0.78rem; color: var(--text-muted); font-weight: 700; text-transform: uppercase;">Monto Contratado</div>
              <div id="kpiMontoContratado" style="font-size: 1.6rem; font-weight: 800; color: #28a745; margin-top: 4px;">$0.00</div>
              <small style="color: var(--text-muted); font-size: 0.75rem;">Valor total de contratos</small>
            </div>

            <div class="stat-card" style="background: var(--bg-card); border-left: 5px solid #dc3545; padding: 16px; border-radius: 8px; box-shadow: 0 2px 6px rgba(0,0,0,0.07);">
              <div style="font-size: 0.78rem; color: var(--text-muted); font-weight: 700; text-transform: uppercase;">Gastos Registrados</div>
              <div id="kpiGastosRegistrados" style="font-size: 1.6rem; font-weight: 800; color: #dc3545; margin-top: 4px;">$0.00</div>
              <small id="subGastosRegistrados" style="color: var(--text-muted); font-size: 0.75rem;">Obra + Despacho</small>
            </div>

            <div class="stat-card" style="background: var(--bg-card); border-left: 5px solid #2E86AB; padding: 16px; border-radius: 8px; box-shadow: 0 2px 6px rgba(0,0,0,0.07);">
              <div style="font-size: 0.78rem; color: var(--text-muted); font-weight: 700; text-transform: uppercase;">Balance Disponible</div>
              <div id="kpiBalanceDisponible" style="font-size: 1.6rem; font-weight: 800; color: #2E86AB; margin-top: 4px;">$0.00</div>
              <small style="color: var(--text-muted); font-size: 0.75rem;">Monto contratado - Gastos</small>
            </div>
          </div>

          <!-- KPIs existentes del usuario -->
          <div class="stats-grid" id="statsGrid" style="display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 16px;">
            <div class="stat-card" style="background: var(--bg-card); border-left: 5px solid #6c1d2f; padding: 18px; border-radius: 6px; box-shadow: 0 2px 6px rgba(0,0,0,0.08);">
              <div class="stat-label" style="font-size: 0.82rem; color: var(--text-muted); font-weight: bold; text-transform: uppercase;">Ventas Capturadas</div>
              <div class="stat-value" id="dashVentasCapturadas" style="font-size: 1.65rem; font-weight: bold; color: #6c1d2f; margin-top: 6px;">$0.00</div>
              <small id="subVentasCapturadas" style="color: var(--text-muted); font-size: 0.78rem;">Suma total de contratos</small>
            </div>

            <div class="stat-card" style="background: var(--bg-card); border-left: 5px solid #28a745; padding: 18px; border-radius: 6px; box-shadow: 0 2px 6px rgba(0,0,0,0.08);">
              <div class="stat-label" style="font-size: 0.82rem; color: var(--text-muted); font-weight: bold; text-transform: uppercase;">Ventas Mensuales</div>
              <div class="stat-value" id="dashVentasMensuales" style="font-size: 1.65rem; font-weight: bold; color: #28a745; margin-top: 6px;">$0.00</div>
              <small id="subVentasMensuales" style="color: var(--text-muted); font-size: 0.78rem;">Precio de venta del mes</small>
            </div>

            <div class="stat-card" style="background: var(--bg-card); border-left: 5px solid #2E86AB; padding: 18px; border-radius: 6px; box-shadow: 0 2px 6px rgba(0,0,0,0.08);">
              <div class="stat-label" style="font-size: 0.82rem; color: var(--text-muted); font-weight: bold; text-transform: uppercase;">Anticipo</div>
              <div class="stat-value" id="dashAnticipoTotal" style="font-size: 1.65rem; font-weight: bold; color: #2E86AB; margin-top: 6px;">$0.00</div>
              <small style="color: var(--text-muted); font-size: 0.78rem;">Suma de anticipos de contratos</small>
            </div>

            <div class="stat-card" style="background: var(--bg-card); border-left: 5px solid #dc3545; padding: 18px; border-radius: 6px; box-shadow: 0 2px 6px rgba(0,0,0,0.08);">
              <div class="stat-label" style="font-size: 0.82rem; color: var(--text-muted); font-weight: bold; text-transform: uppercase;">Total de Gasto</div>
              <div class="stat-value" id="dashTotalGasto" style="font-size: 1.65rem; font-weight: bold; color: #dc3545; margin-top: 6px;">$0.00</div>
              <small style="color: var(--text-muted); font-size: 0.78rem;">Suma de montos en Gastos</small>
            </div>

            <div class="stat-card" style="background: var(--bg-card); border-left: 5px solid #fd7e14; padding: 18px; border-radius: 6px; box-shadow: 0 2px 6px rgba(0,0,0,0.08);">
              <div class="stat-label" style="font-size: 0.82rem; color: var(--text-muted); font-weight: bold; text-transform: uppercase;">Costos</div>
              <div class="stat-value" id="dashTotalCostos" style="font-size: 1.65rem; font-weight: bold; color: #fd7e14; margin-top: 6px;">$0.00</div>
              <small style="color: var(--text-muted); font-size: 0.78rem;">Suma de Costo Total en Costos</small>
            </div>

            <div class="stat-card" style="background: var(--bg-card); border-left: 5px solid #495057; padding: 18px; border-radius: 6px; box-shadow: 0 2px 6px rgba(0,0,0,0.08);">
              <div class="stat-label" style="font-size: 0.82rem; color: var(--text-muted); font-weight: bold; text-transform: uppercase;">Contratos</div>
              <div class="stat-value" id="dashTotalContratos" style="font-size: 1.65rem; font-weight: bold; color: #495057; margin-top: 6px;">0</div>
              <small id="subTotalContratos" style="color: var(--text-muted); font-size: 0.78rem;">Contratos generados</small>
            </div>

            <div class="stat-card" style="background: var(--bg-card); border-left: 5px solid #ffc107; padding: 18px; border-radius: 6px; box-shadow: 0 2px 6px rgba(0,0,0,0.08);">
              <div class="stat-label" style="font-size: 0.82rem; color: var(--text-muted); font-weight: bold; text-transform: uppercase;">Saldo por Cobrar</div>
              <div class="stat-value" id="dashSaldoPorCobrar" style="font-size: 1.65rem; font-weight: bold; color: #d39e00; margin-top: 6px;">$0.00</div>
              <small style="color: var(--text-muted); font-size: 0.78rem;">Suma de Restante en Tiempos de Entrega</small>
            </div>

            <div class="stat-card" style="background: var(--bg-card); border-left: 5px solid #198754; padding: 18px; border-radius: 6px; box-shadow: 0 2px 6px rgba(0,0,0,0.08);">
              <div class="stat-label" style="font-size: 0.82rem; color: var(--text-muted); font-weight: bold; text-transform: uppercase;">Utilidad</div>
              <div class="stat-value" id="dashUtilidadTotal" style="font-size: 1.65rem; font-weight: bold; color: #198754; margin-top: 6px;">$0.00</div>
              <small style="color: var(--text-muted); font-size: 0.78rem;">Suma de Utilidades en Costos</small>
            </div>
          </div>

          <!-- Barras de Ejecución Presupuestal por Contrato + Bitácora de Actividad -->
          <div class="dashboard-panels-grid">
            <div class="card" style="margin-bottom: 0;">
              <div class="card-header">Barras de Ejecución Presupuestal por Contrato</div>
              <div class="card-body" id="dashboardEjecucionContratos">
                <!-- Se renderiza dinámicamente -->
              </div>
            </div>

            <div class="card" style="margin-bottom: 0;">
              <div class="card-header">Bitácora de Actividad Reciente (Por Usuario)</div>
              <div class="card-body" id="dashboardBitacoraReciente" style="max-height: 360px; overflow-y: auto; padding: 10px 18px;">
                <!-- Se renderiza dinámicamente -->
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- =============================================================== -->
      <!-- 2. CONTRATO / RECIBO                                            -->
      <!-- =============================================================== -->
      <div id="contrato" class="tab-content">
        <div class="content-header no-print" style="display: flex; justify-content: space-between; align-items: center; gap: 12px;">
          <div style="display: flex; align-items: center; gap: 10px;">
            <button type="button" class="mobile-menu-btn" onclick="toggleMobileSidebar()">☰</button>
            <h2>Generación de Recibo, Contrato y Orden de Trabajo</h2>
          </div>
          <span id="badgeProximoFolioCTR" style="background: var(--accent-soft); color: var(--accent-color); padding: 6px 12px; border-radius: 8px; font-weight: 700; font-size: 0.82rem;">
            Próximo folio consecutivo: CTR-2026-004
          </span>
        </div>

        <div class="content-body">
          <div class="card no-print">
            <div class="card-header">Ingresar Datos del Proyecto y Especificaciones</div>
            <div class="card-body">
              <form id="formContratoDatos" oninput="actualizarVistaPrevia()">
                <input type="hidden" id="editIndex" value="-1">
                <div class="form-grid">
                  <div class="category-title">Datos Generales del Cliente y Pagos</div>
                  <div class="form-group">
                    <label for="iIdContrato">Folio / ID de Contrato (Consecutivo Automático)</label>
                    <div style="display: flex; gap: 8px;">
                      <input id="iIdContrato" type="text" placeholder="CTR-2026-004" style="flex: 1;">
                      <button type="button" class="btn btn-secondary" onclick="asignarFolioConsecutivoAutomatico()" title="Generar folio consecutivo CTR-2026-XXX">↻ Folio</button>
                    </div>
                  </div>
                  <div class="form-group">
                    <label for="iEstatusContrato">Estatus del Contrato</label>
                    <select id="iEstatusContrato">
                      <option value="Activo" selected>Activo</option>
                      <option value="En fabricación">En fabricación</option>
                      <option value="Instalado">Instalado</option>
                      <option value="Cerrado">Cerrado</option>
                    </select>
                  </div>
                  <div class="form-group">
                    <label for="iCliente">RECIBI DE (Cliente)</label>
                    <input id="iCliente" type="text" placeholder="Nombre completo">
                  </div>
                  <div class="form-group">
                    <label for="iAnticipo">LA CANTIDAD DE (Anticipo $)</label>
                    <input id="iAnticipo" type="number" step="0.01" placeholder="0.00">
                  </div>
                  <div class="form-group">
                    <label for="iConcepto">Fabricacion (Producto)</label>
                    <input id="iConcepto" type="text" placeholder="Nombre del producto">
                  </div>
                  <div class="form-group">
                    <label for="iPiezas">Número de Piezas (Pz)</label>
                    <input type="number" id="iPiezas" placeholder="Ej. 1, 2, 3...">
                  </div>
                  <div class="form-group">
                    <label for="iValorTotal">CON UN VALOR TOTAL DE ($)</label>
                    <input id="iValorTotal" type="number" step="0.01" placeholder="0.00">
                  </div>
                  <div class="form-group">
                    <label for="iAbono1">ABONO 1 ($)</label>
                    <input id="iAbono1" type="text" placeholder="Monto / Fecha">
                  </div>
                  <div class="form-group">
                    <label for="iAbono2">ABONO 2 ($)</label>
                    <input id="iAbono2" type="text" placeholder="Monto / Fecha">
                  </div>
                  <div class="form-group">
                    <label for="iAbono3">ABONO 3 ($)</label>
                    <input id="iAbono3" type="text" placeholder="Monto / Fecha">
                  </div>
                  <div class="form-group">
                    <label for="iFechaInstalacion">FECHA DE INSTALACION</label>
                    <input id="iFechaInstalacion" type="date">
                  </div>
                  <div class="form-group">
                    <label for="iTelefonos">TELÉFONOS</label>
                    <input id="iTelefonos" type="text" placeholder="Números de contacto">
                  </div>
                  <div class="form-group">
                    <label for="iDomicilio">DOMICILIO PARA INSTALAR</label>
                    <input id="iDomicilio" type="text" placeholder="Dirección completa">
                  </div>
                  <div class="form-group full-width">
                    <label for="iReferencia">REFERENCIA</label>
                    <input id="iReferencia" type="text" placeholder="Referencias de ubicación">
                  </div>
                  <div class="form-group full-width">
                    <label for="iObservaciones">OBSERVACIONES Y EQUIPOS INCLUIDOS</label>
                    <textarea id="iObservaciones" rows="3" placeholder="Detalles de equipos, electrodomésticos, etc."></textarea>
                  </div>

                  <div class="category-title">Especificaciones Técnicas</div>
                  <div class="form-group"><label for="iColorCuerpos">COLOR DE CUERPOS</label><input id="iColorCuerpos" type="text"></div>
                  <div class="form-group"><label for="iColorPuertas">COLOR DE PUERTAS</label><input id="iColorPuertas" type="text"></div>
                  <div class="form-group"><label for="iMaterialPuertas">MATERIAL DE PUERTAS</label><input id="iMaterialPuertas" type="text"></div>
                  <div class="form-group"><label for="iPtasCristal">PTAS CON ESPEJO O CRISTAL</label><input id="iPtasCristal" type="text" placeholder="Sí/No y Color"></div>
                  <div class="form-group"><label for="iPosicionBeta">POSICION DE LA BETA</label><input id="iPosicionBeta" type="text"></div>
                  <div class="form-group"><label for="iJaladeras">JALADERAS / POSICION</label><input id="iJaladeras" type="text" placeholder="Tipo y posición"></div>
                  <div class="form-group"><label for="iCorredera">TIPO DE CORREDERA / MARCA</label><input id="iCorredera" type="text"></div>
                  <div class="form-group"><label for="iVistas">VISTAS DE MUEBLES</label><input id="iVistas" type="text"></div>
                  <div class="form-group"><label for="iBisagra">TIPO DE BISAGRA / MARCA</label><input id="iBisagra" type="text"></div>
                  <div class="form-group"><label for="iAlacenasCargador">ALACENAS CON CARGADOR</label><input id="iAlacenasCargador" type="text"></div>
                  <div class="form-group"><label for="iMaterialCubierta">MATERIAL DE CUBIERTA</label><input id="iMaterialCubierta" type="text"></div>
                  <div class="form-group"><label for="iNarizCubierta">NARIZ DE CUBIERTA</label><input id="iNarizCubierta" type="text"></div>
                  <div class="form-group"><label for="iColorCubierta">COLOR DE CUBIERTA</label><input id="iColorCubierta" type="text"></div>
                  <div class="form-group"><label for="iMedidaDefinitiva">TOMAR MEDIDAS DEFINITVA</label><input id="iMedidaDefinitiva" type="text"></div>
                  <div class="form-group"><label for="iZoclo">ZOCLO DE MADERA</label><input id="iZoclo" type="text" value="EL CLIENTE DEBE FORRAR ESE ZOCLO CON AZULEJO"></div>
                  <div class="form-group"><label for="iVarios">VARIOS</label><input id="iVarios" type="text"></div>
                </div>
              </form>

              <div class="actions" style="margin-top: 20px;">
                <button type="button" class="btn btn-success" onclick="guardarContrato()">💾 Guardar / Registrar Contrato</button>
                <button type="button" class="btn btn-warning" onclick="limpiarFormularioContrato()">🧹 Limpiar Formulario</button>
                <button type="button" class="btn btn-primary" onclick="imprimirSeccion('grupoRecibo')">🖨 Imprimir Recibo / Contrato (2 Páginas)</button>
                <button type="button" class="btn btn-success" onclick="imprimirSeccion('areaOrdenTrabajo')">🖨️ Imprimir Orden de Trabajo</button>
              </div>
            </div>
          </div>

          <!-- VISTA PREVIA: RECIBO GENERAL Y CONDICIONES (PÁGINA 1 Y 2) -->
          <div id="grupoRecibo">
            <div class="card">
              <div class="card-header no-print">Vista Previa: Recibo General (Página 1/2)</div>
              <div class="card-body" style="background: #e5e5e5;">
                <div id="areaRecibo" class="contrato-container">
                  <div class="corporate-header">
                    <div class="corporate-top">
                      <div class="corporate-logo-area">
                        <div class="corporate-logo-box">AE</div>
                        <div class="corporate-title-text">
                          <h1>ACABADOS ESPECIALES</h1>
                        </div>
                      </div>
                      <div style="font-size: 0.8rem; font-weight: bold; text-align: right;">
                        CLOSETS | COCINAS INTEGRALES
                      </div>
                    </div>
                    <div class="corporate-footer-bar">
                      <span>16 DE SEPTIEMBRE No. 4706-A LAS PALMAS PUEBLA, PUE</span>
                      <span>TELS. 5 71 73 53 // 2221131786 // 1 99 17 19</span>
                      <span style="border-left: 1px solid #610808; padding-left: 5px;">HOJA 1/2</span>
                    </div>
                  </div>

                  <div class="doc-header">
                    <h3>RECIBO GENERAL</h3>
                    <span style="font-size: 0.9rem; font-weight: bold; background: #610808; color: #fff; padding: 2px 8px; border-radius: 4px;">ID: <span id="vIdDisplay">---</span></span>
                  </div>
                  <div style="text-align: right; font-size: 0.8rem; margin-bottom: 6px; font-weight: bold;">
                    FECHA: <span id="vFechaHoy">---</span>
                  </div>

                  <div class="doc-row"><div class="label">RECIBI DE</div><div class="value" id="vCliente">---</div></div>
                  <div class="doc-row"><div class="label">LA CANTIDAD DE</div><div class="value">$<span id="vAnticipo">0.00</span></div></div>
                  <div class="doc-row"><div class="label">POR CONCEPTO DE ANTICIPO PARA FABRICAR Y COLOCAR</div><div class="value" id="vConcepto">PARA FABRICAR Y COLOCAR</div></div>
                  <div class="doc-row"><div class="label">CON UN VALOR TOTAL DE</div><div class="value">$<span id="vValorTotal">0.00</span></div></div>

                  <div class="abonos-box">
                    <div class="doc-row" style="border:none; padding:2px;"><div class="label" style="min-width:100px;">ABONO</div><div class="value" id="vAbono1">---</div></div>
                    <div class="doc-row" style="border:none; padding:2px;"><div class="label" style="min-width:100px;">ABONO</div><div class="value" id="vAbono2">---</div></div>
                    <div class="doc-row" style="border:none; padding:2px;"><div class="label" style="min-width:100px;">ABONO</div><div class="value" id="vAbono3">---</div></div>
                  </div>

                  <div class="doc-row"><div class="label">FECHA DE INSTALACION</div><div class="value" id="vFechaInstalacion">---</div></div>
                  <div class="doc-row"><div class="label">TELEFONOS</div><div class="value" id="vTelefonos">---</div></div>
                  <div class="doc-row"><div class="label">DOMICILIO PARA INSTALAR</div><div class="value" id="vDomicilio">---</div></div>
                  <div class="doc-row"><div class="label">REFERENCIA</div><div class="value" id="vReferencia">---</div></div>

                  <h4 style="margin: 8px 0 2px 0; font-size: 0.85rem; text-align: center; background: #610808; color: #fff; padding: 2px;">ESPECIFICACIONES</h4>
                  <table class="especificaciones-tabla">
                    <tr><td><b>COLOR DE CUERPOS:</b> <span id="vColorCuerpos">---</span></td><td><b>POSICION DE LA BETA:</b> <span id="vPosicionBeta">---</span></td></tr>
                    <tr><td><b>COLOR DE PUERTAS:</b> <span id="vColorPuertas">---</span></td><td><b>JALADERAS / POSICION:</b> <span id="vJaladeras">---</span></td></tr>
                    <tr><td><b>MATERIAL DE PUERTAS:</b> <span id="vMaterialPuertas">---</span></td><td><b>TIPO DE CORREDERA/MARCA:</b> <span id="vCorredera">---</span></td></tr>
                    <tr><td><b>PTAS CON ESPEJO O CRISTAL:</b> <span id="vPtasCristal">---</span></td><td><b>VISTAS DE MUEBLES:</b> <span id="vVistas">---</span></td></tr>
                    <tr><td><b>TIPO DE BISAGRA/MARCA:</b> <span id="vBisagra">---</span></td><td><b>ALACENAS CON CARGADOR:</b> <span id="vAlacenasCargador">---</span></td></tr>
                    <tr><td><b>MATERIAL DE CUBIERTA:</b> <span id="vMaterialCubierta">---</span></td><td><b>NARIZ DE CUBIERTA:</b> <span id="vNarizCubierta">---</span></td></tr>
                    <tr><td><b>COLOR DE CUBIERTA:</b> <span id="vColorCubierta">---</span></td><td><b>TOMAR MEDIDAS DEFINITVA:</b> <span id="vMedidaDefinitiva">---</span></td></tr>
                    <tr><td colspan="2"><b>ZOCLO DE MADERA:</b> <span id="vZoclo">---</span></td></tr>
                    <tr><td colspan="2"><b>VARIOS:</b> <span id="vVarios">---</span></td></tr>
                  </table>
                </div>
              </div>
            </div>

            <div class="card">
              <div class="card-header no-print">Vista Previa: Condiciones y Contrato (Página 2/2)</div>
              <div class="card-body" style="background: #e5e5e5;">
                <div id="areaReciboPag2" class="contrato-container">
                  <div class="corporate-header">
                    <div class="corporate-top">
                      <div class="corporate-logo-area">
                        <div class="corporate-logo-box">AE</div>
                        <div class="corporate-title-text">
                          <h1>ACABADOS ESPECIALES</h1>
                        </div>
                      </div>
                      <div style="font-size: 0.8rem; font-weight: bold; text-align: right;">
                        CLOSETS | COCINAS INTEGRALES
                      </div>
                    </div>
                    <div class="corporate-footer-bar">
                      <span>16 DE SEPTIEMBRE No. 4706-A LAS PALMAS PUEBLA, PUE</span>
                      <span>TELS. 5 71 73 53 // 2221131786 // 1 99 17 19</span>
                      <span style="border-left: 1px solid #610808; padding-left: 5px;">HOJA 2/2</span>
                    </div>
                  </div>

                  <div class="doc-header">
                    <h3>OBSERVACIONES Y EQUIPOS INCLUIDOS</h3>
                    <span style="font-size: 0.9rem; font-weight: bold; background: #610808; color: #fff; padding: 2px 8px; border-radius: 4px;">ID: <span id="vIdDisplay2">---</span></span>
                  </div>
                  <div style="min-height: 90px; border: 1px solid #000; padding: 5px; font-size: 0.8rem; margin-bottom: 10px;">
                    <span id="vObservaciones">---</span>
                  </div>

                  <div class="condiciones-texto">
                    <p style="text-align: center; font-weight: bold; font-size: 0.75rem; margin-bottom: 4px; color: #610808;">CONDICIONES DE COMPRA VENTA</p>
                    <p>*** 50% DE ANTICIPO , 40% EL DIA DE LA INSTALACION , 10% AL FINALIZAR EL TRABAJO</p>
                    <p>*** LA CANCELACION DE ESTE CONTRATO GENERA UNA PENALIZACION DE UN 30 % DEL TOTAL DEL MISMO</p>
                    <p>*** NO INCLUYE TRABAJOS DE PLOMERIA ELECTRICIDAD Y OBRA CIVIL</p>
                    <p>*** PODRA MODIFICAR SU FECHA DE INSTALACION SOLO EN BASE A NUESTRA AGENDA DE INSTALACIONES</p>
                    <p>*** EL AREA DE INSTALACION DEBERA ESTAR LIMPIA Y TERMINADA , SER DE LIBRE TRANSITO SIN TARJAS, ESTUFAS O EQUIPOS CONCETADOS Y CONTAR CON TODAS LAS SALIDAS DE AGUA GAS Y LUZ EN LUGAR CORRECTO MEDIANTE UNA GUIA MECANICA QUE PROPORCIONAREMOS</p>
                    <p>*** NO NOS HACEMOS RESPONSABLES POR TUBERIAS OCULTAS NO ESPECIFICADAS POR EL CLIENTE ( SI REPARAMOS )</p>
                    <p>*** EL TIEMPO PARA LA INSTALACION DE SU COCINA ES DE ________ DIAS HABILES</p>
                    <p>*** NUESTROS MUEBLES HERRAJES Y MANOFACTURAS TIENEN UN AÑO DE GARANTIA TOTAL.</p>
                    <p>*** LOS EQUIPOS O ELECTRODOMESTICOS QUE SUMINISTRAMOS TIENEN GARANTIA DIRECTA CON EL PROOVEDOR</p>
                    <p>*** LOS ELECTRODOMESTICOS DEBERAN SER PROPORCIONADOS POR EL CLIENTE 15 DIAS ANTES DE LA FECHA DE INSTALACION.</p>
                  </div>

                  <div class="contrato-firmas">
                    <div class="firma-box">ACEPTO CONDICIONES<br><span id="vFirmaCliente" style="font-weight: normal;">---</span></div>
                    <div class="firma-box">ACABADOS ESPECIALES<br><span style="font-weight: normal;">DEPARTAMENTO DE VENTAS</span></div>
                  </div>
                </div>
              </div>
            </div>
          </div>

          <!-- VISTA PREVIA: ORDEN DE TRABAJO -->
          <div class="card">
            <div class="card-header no-print">Vista Previa: Orden de Trabajo para Fábrica / Taller</div>
            <div class="card-body" style="background: #e5e5e5;">
              <div id="areaOrdenTrabajo" class="contrato-container">
                <div style="display: flex; justify-content: space-between; align-items: center; border: 2px solid #610808; padding: 8px; margin-bottom: 10px; background: #fff;">
                  <h3 style="font-size: 1.2rem; letter-spacing: 1px; color: #610808;">ORDEN DE TRABAJO</h3>
                  <div style="border: 2px solid #610808; color: #610808; padding: 2px 10px; font-weight: bold; font-size: 1rem;">ID: <span id="otIdDisplay">---</span></div>
                </div>

                <div class="doc-row"><div class="label">FECHA DE ENTREGA</div><div class="value" id="otFechaInstalacion">---</div></div>
                <div class="doc-row"><div class="label">FABRICAR</div><div class="value" id="otConcepto">---</div></div>
                <div class="doc-row"><div class="label">CLIENTE</div><div class="value" id="otCliente">---</div></div>
                <div class="doc-row"><div class="label">DOMICILIO PARA INSTALAR</div><div class="value" id="otDomicilio">---</div></div>
                <div class="doc-row"><div class="label">TELEFONOS</div><div class="value" id="otTelefonos">---</div></div>
                <div class="doc-row"><div class="label">REFERENCIA</div><div class="value" id="otReferencia">---</div></div>

                <h4 style="margin: 8px 0 2px 0; font-size: 0.85rem; text-align: center; background: #610808; color: #fff; padding: 2px;">ESPECIFICACIONES</h4>
                <table class="especificaciones-tabla">
                  <tr><td><b>COLOR DE CUERPOS:</b> <span id="otColorCuerpos">---</span></td><td><b>POSICION DE LA BETA:</b> <span id="otPosicionBeta">---</span></td></tr>
                  <tr><td><b>COLOR DE PUERTAS:</b> <span id="otColorPuertas">---</span></td><td><b>JALADERAS / POSICION:</b> <span id="otJaladeras">---</span></td></tr>
                  <tr><td><b>MATERIAL DE PUERTAS:</b> <span id="otMaterialPuertas">---</span></td><td><b>TIPO DE CORREDERA/MARCA:</b> <span id="otCorredera">---</span></td></tr>
                  <tr><td><b>PTAS CON ESPEJO O CRISTAL:</b> <span id="otPtasCristal">---</span></td><td><b>VISTAS DE MUEBLES:</b> <span id="otVistas">---</span></td></tr>
                  <tr><td><b>TIPO DE BISAGRA/MARCA:</b> <span id="otBisagra">---</span></td><td><b>ALACENAS CON CARGADOR:</b> <span id="otAlacenasCargador">---</span></td></tr>
                  <tr><td><b>MATERIAL DE CUBIERTA:</b> <span id="otMaterialCubierta">---</span></td><td><b>NARIZ DE CUBIERTA:</b> <span id="otNarizCubierta">---</span></td></tr>
                  <tr><td><b>COLOR DE CUBIERTA:</b> <span id="otColorCubierta">---</span></td><td><b>TOMAR MEDIDAS DEFINITVA:</b> <span id="otMedidaDefinitiva">---</span></td></tr>
                  <tr><td colspan="2"><b>ZOCLO DE MADERA:</b> <span id="otZoclo">---</span></td></tr>
                  <tr><td colspan="2"><b>VARIOS:</b> <span id="otVarios">---</span></td></tr>
                </table>

                <div style="margin-top: 15px; border: 1px solid #000; padding: 6px;">
                  <b style="font-size: 0.8rem; color: #610808;">OBSERVACIONES Y EQUIPOS INCLUIDOS</b>
                  <div style="min-height: 80px; margin-top: 5px; font-size: 0.8rem;" id="otObservaciones">---</div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- =============================================================== -->
      <!-- 3. TIEMPOS DE ENTREGA (DEDUPLICADO Y COMPLETO)                  -->
      <!-- =============================================================== -->
      <div id="Tiempos de Entrega" class="tab-content">
        <div class="content-header" style="display: flex; align-items: center; gap: 10px;">
          <button type="button" class="mobile-menu-btn" onclick="toggleMobileSidebar()">☰</button>
          <h2>Tiempos de Entrega (Base de Datos de Contratos)</h2>
        </div>
        <div class="content-body">
          <div class="card">
            <div class="card-header" style="display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 10px;">
              <span>Filtros de Búsqueda, Estatus y Gestión</span>
              <button type="button" class="btn btn-success" onclick="exportarTablaExcel()" style="background-color: #1d6f42; color: white;">
                📥 Exportar a Excel
              </button>
            </div>

            <div class="card-body">
              <div class="filter-bar">
                <div class="form-group" style="margin: 0;">
                  <label for="filtroId">Buscar Folio / ID / Producto</label>
                  <input type="text" id="filtroId" placeholder="Ej. CTR-2026-004 o AE-2026-001" oninput="filtrarTabla()">
                </div>
                <div class="form-group" style="margin: 0;">
                  <label for="filtroNombre">Filtrar por Cliente</label>
                  <input type="text" id="filtroNombre" placeholder="Nombre del cliente" oninput="filtrarTabla()">
                </div>
                <div class="form-group" style="margin: 0;">
                  <label for="filtroEstatusContrato">Estatus del Contrato</label>
                  <select id="filtroEstatusContrato" onchange="filtrarTabla()">
                    <option value="">Todos los estatus</option>
                    <option value="Activo">Activo</option>
                    <option value="En fabricación">En fabricación</option>
                    <option value="Instalado">Instalado</option>
                    <option value="Cerrado">Cerrado</option>
                  </select>
                </div>
                <div class="form-group" style="margin: 0;">
                  <label for="filtroFechaIni">Desde (Instalación)</label>
                  <input type="date" id="filtroFechaIni" onchange="filtrarTabla()">
                </div>
                <div class="form-group" style="margin: 0;">
                  <label for="filtroFechaFin">Hasta (Instalación)</label>
                  <input type="date" id="filtroFechaFin" onchange="filtrarTabla()">
                </div>
                <div style="display: flex; gap: 8px; flex-wrap: wrap;">
                  <button type="button" class="btn btn-secondary" onclick="guardarFiltroActual()">Guardar Filtro</button>
                  <button type="button" class="btn btn-primary" onclick="limpiarFiltros()">Limpiar Filtros</button>
                </div>
              </div>

              <div id="contenedorFiltrosGuardados" style="display: none; margin-bottom: 15px; padding: 10px; background: var(--bg-subtle); border-left: 4px solid var(--accent-color); border-radius: 4px;">
                <span style="font-size: 0.85rem; font-weight: bold; display: block; margin-bottom: 6px;">Filtros Guardados:</span>
                <div id="listaFiltrosGuardados" style="display: flex; flex-wrap: wrap; gap: 8px;"></div>
              </div>

              <div style="overflow-x: auto;">
                <table class="db-table" id="tablaContratosBD">
                  <thead>
                    <tr>
                      <th>Folio / ID Contrato</th>
                      <th>Cliente</th>
                      <th>Producto</th>
                      <th>Pz</th>
                      <th>Fecha Creación</th>
                      <th>Estatus / Cambio Rápido</th>
                      <th>Precio de Venta</th>
                      <th>Anticipo</th>
                      <th>Restante</th>
                      <th>Trazabilidad</th>
                      <th style="text-align: center;">Acciones</th>
                    </tr>
                  </thead>
                  <tbody id="tbodyContratos"></tbody>
                </table>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- =============================================================== -->
      <!-- 4. FÁBRICA                                                      -->
      <!-- =============================================================== -->
      <div id="Fabrica" class="tab-content">
        <div class="content-header" style="display: flex; align-items: center; gap: 10px;">
          <button type="button" class="mobile-menu-btn" onclick="toggleMobileSidebar()">☰</button>
          <h2>Control de Producción - Fabrica</h2>
        </div>
        <div class="content-body">
          <div class="card" style="margin-bottom: 20px;">
            <div class="card-header">Filtrar Reporte de Fábricas</div>
            <div class="card-body">
              <div style="display: flex; gap: 15px; flex-wrap: wrap; align-items: flex-end;">
                <div>
                  <label for="filtroFabricaMes" style="display: block; font-size: 0.85rem; margin-bottom: 5px; font-weight: 600;">Filtrar por Mes:</label>
                  <input type="month" id="filtroFabricaMes" onchange="filtrarTablaFabricas()">
                </div>
                <div>
                  <label for="filtroFabricaFecha" style="display: block; font-size: 0.85rem; margin-bottom: 5px; font-weight: 600;">Fecha Específica:</label>
                  <input type="date" id="filtroFabricaFecha" onchange="filtrarTablaFabricas()">
                </div>
                <div>
                  <button type="button" class="btn btn-secondary" onclick="limpiarFiltrosFabricas()">Limpiar Filtros</button>
                </div>
              </div>
            </div>
          </div>

          <div class="card">
            <div class="card-header">Resumen de Producción y Saldos por Contrato</div>
            <div class="card-body">
              <div style="overflow-x: auto;">
                <table class="db-table" id="tablaFabricasBD">
                  <thead>
                    <tr>
                      <th>ID Contrato</th>
                      <th>Cliente</th>
                      <th>Concepto / Producto</th>
                      <th>Fecha Contrato</th>
                      <th style="text-align: center;">Pz Totales</th>
                      <th style="text-align: center; color: #b7f5c6;">Pz Fabricadas</th>
                      <th style="text-align: center; color: #ffb3b8;">Pz Faltantes</th>
                      <th>Precio Venta</th>
                      <th>Anticipo</th>
                      <th>Saldo Restante</th>
                    </tr>
                  </thead>
                  <tbody></tbody>
                </table>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- =============================================================== -->
      <!-- 5. REGISTRO DE GASTOS (OBRA / CONTRATO O GENERAL DESPACHO)     -->
      <!-- =============================================================== -->
      <div id="gastos" class="tab-content">
        <div class="content-header" style="display: flex; align-items: center; gap: 10px;">
          <button type="button" class="mobile-menu-btn" onclick="toggleMobileSidebar()">☰</button>
          <h2>Control de Gastos de Obra y Despacho</h2>
        </div>
        <div class="content-body">
          <!-- Totalización Dinámica -->
          <div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 14px; margin-bottom: 18px;">
            <div class="stat-card" style="background: var(--bg-card); border-left: 5px solid var(--accent-color); padding: 14px; border-radius: 8px; box-shadow: 0 2px 5px rgba(0,0,0,0.06);">
              <div style="font-size: 0.76rem; color: var(--text-muted); font-weight: 700; text-transform: uppercase;">Total Filtrado</div>
              <div id="totalGastosVista" style="font-size: 1.45rem; font-weight: 800; color: var(--accent-color); margin-top: 4px;">$0.00</div>
            </div>
            <div class="stat-card" style="background: var(--bg-card); border-left: 5px solid #28a745; padding: 14px; border-radius: 8px; box-shadow: 0 2px 5px rgba(0,0,0,0.06);">
              <div style="font-size: 0.76rem; color: var(--text-muted); font-weight: 700; text-transform: uppercase;">Gastos Vinculados a Contrato</div>
              <div id="totalGastosContratoVista" style="font-size: 1.45rem; font-weight: 800; color: #28a745; margin-top: 4px;">$0.00</div>
            </div>
            <div class="stat-card" style="background: var(--bg-card); border-left: 5px solid #2E86AB; padding: 14px; border-radius: 8px; box-shadow: 0 2px 5px rgba(0,0,0,0.06);">
              <div style="font-size: 0.76rem; color: var(--text-muted); font-weight: 700; text-transform: uppercase;">Gasto General del Despacho</div>
              <div id="totalGastosGeneralVista" style="font-size: 1.45rem; font-weight: 800; color: #2E86AB; margin-top: 4px;">$0.00</div>
            </div>
          </div>

          <!-- Formulario de Registro / Edición -->
          <div class="card" style="margin-bottom: 20px;">
            <div class="card-header" id="tituloCardGasto" style="background-color: var(--accent-color); color: white;">Registrar Nuevo Gasto</div>
            <div class="card-body">
              <form id="formGasto" onsubmit="guardarGasto(event)">
                <input type="hidden" id="gastoEditIndex" value="">
                <div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(210px, 1fr)); gap: 15px; margin-bottom: 15px;">
                  <div class="form-group" style="margin: 0;">
                    <label for="fechaGasto">Fecha *</label>
                    <input id="fechaGasto" type="date" required>
                  </div>
                  <div class="form-group" style="margin: 0;">
                    <label for="tipoImputacionGasto">Imputación *</label>
                    <select id="tipoImputacionGasto" onchange="toggleSelectorContratoGasto()">
                      <option value="contrato">Vinculado a Contrato / Obra</option>
                      <option value="general">Gasto General del Despacho</option>
                    </select>
                  </div>
                  <div class="form-group" id="wrapperContratoGasto" style="margin: 0;">
                    <label for="contratoGasto">Contrato Asociado</label>
                    <select id="contratoGasto">
                      <option value="">-- Seleccione contrato --</option>
                    </select>
                  </div>
                  <div class="form-group" style="margin: 0;">
                    <label for="conceptoGasto">Categoría *</label>
                    <input id="conceptoGasto" type="text" placeholder="Ej. Herrajes, Flete, Oficina..." required>
                  </div>
                  <div class="form-group" style="margin: 0;">
                    <label for="DescripcionGasto">Concepto *</label>
                    <input id="DescripcionGasto" type="text" placeholder="Detalles del gasto..." required>
                  </div>
                  <div class="form-group" style="margin: 0;">
                    <label for="metodoPagoGasto">Método de Pago *</label>
                    <select id="metodoPagoGasto" required>
                      <option value="" disabled selected>Selecciona un método de pago</option>
                      <option value="Efectivo">Efectivo</option>
                      <option value="Tarjeta de Crédito">Tarjeta de Crédito</option>
                      <option value="Tarjeta de Débito">Tarjeta de Débito</option>
                      <option value="Transferencia Bancaria">Transferencia Bancaria</option>
                      <option value="Bizum / Pago Móvil">Bizum / Pago Móvil</option>
                      <option value="Otro">Otro</option>
                    </select>
                  </div>
                  <div class="form-group" style="margin: 0;">
                    <label for="montoGasto">Monto Total ($) *</label>
                    <input id="montoGasto" type="number" step="0.01" placeholder="0.00" required>
                  </div>
                </div>

                <div style="display: flex; gap: 10px; flex-wrap: wrap;">
                  <button type="submit" class="btn btn-success" id="btnGuardarGasto">Registrar Gasto</button>
                  <button type="button" class="btn btn-secondary" onclick="resetearFormGasto()" id="btnCancelarEdicion" style="display:none;">Cancelar Edición</button>
                </div>
              </form>
            </div>
          </div>

          <!-- Filtros por Proyecto/Contrato, Concepto y Fechas -->
          <div class="card" style="margin-bottom: 20px;">
            <div class="card-header">Filtrar Historial por Proyecto / Concepto y Fechas</div>
            <div class="card-body">
              <div style="display: flex; flex-wrap: wrap; gap: 14px; align-items: flex-end;">
                <div class="form-group" style="margin: 0; min-width: 190px;">
                  <label for="filtroProyectoGasto">Proyecto / Contrato</label>
                  <select id="filtroProyectoGasto" onchange="mostrarGastos()">
                    <option value="TODOS">Todos (Contratos y Despacho)</option>
                    <option value="GENERAL">Gasto General del Despacho</option>
                  </select>
                </div>
                <div class="form-group" style="margin: 0; min-width: 190px;">
                  <label for="filtroConceptoGasto">Concepto / Categoría</label>
                  <input id="filtroConceptoGasto" type="text" placeholder="Buscar concepto..." oninput="mostrarGastos()">
                </div>
                <div class="form-group" style="margin: 0;">
                  <label for="filtroInicio">Desde la fecha:</label>
                  <input id="filtroInicio" type="date" onchange="mostrarGastos()">
                </div>
                <div class="form-group" style="margin: 0;">
                  <label for="filtroFin">Hasta la fecha:</label>
                  <input id="filtroFin" type="date" onchange="mostrarGastos()">
                </div>
                <div class="form-group" style="margin: 0;">
                  <button type="button" class="btn btn-secondary" onclick="limpiarFiltrosGastos()">Limpiar Filtros</button>
                </div>
              </div>
            </div>
          </div>

          <!-- Tabla de Gastos -->
          <div class="card">
            <div class="card-header" style="display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 10px;">
              <span>Historial de Gastos Registrados</span>
              <button type="button" class="btn btn-success" onclick="exportarGastosExcel()" style="background-color: #1d6f42; color: white;">📥 Descargar en Excel</button>
            </div>
            <div class="card-body" style="padding: 0;">
              <div style="overflow-x: auto;">
                <table class="db-table" id="tablaGastos" style="margin-top: 0;">
                  <thead>
                    <tr>
                      <th>Fecha</th>
                      <th>Proyecto / Imputación</th>
                      <th>Categoría</th>
                      <th>Concepto</th>
                      <th>Método de Pago</th>
                      <th>Registró</th>
                      <th style="text-align: right;">Monto</th>
                      <th style="text-align: center;">Acciones</th>
                    </tr>
                  </thead>
                  <tbody></tbody>
                </table>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- =============================================================== -->
      <!-- 6. INVENTARIO Y ESTATUS DE PRODUCCIÓN                           -->
      <!-- =============================================================== -->
      <div id="inventario" class="tab-content">
        <div class="content-header" style="display: flex; align-items: center; gap: 10px;">
          <button type="button" class="mobile-menu-btn" onclick="toggleMobileSidebar()">☰</button>
          <h2>Inventario y Estatus de Producción</h2>
        </div>
        <div class="content-body">
          <div class="card" style="margin-bottom: 20px;">
            <div class="card-header">Registrar / Actualizar Avance de Producción</div>
            <div class="card-body">
              <form id="formInventario" onsubmit="guardarAvanceInventario(event)">
                <input type="hidden" id="invEditIndex" value="-1">
                <div class="form-grid">
                  <div class="form-group">
                    <label for="invSelectContrato">Seleccionar Contrato (ID - Cliente - Producto)</label>
                    <select id="invSelectContrato" required onchange="cargarDatosContratoSeleccionado()">
                      <option value="">-- Seleccione un contrato --</option>
                    </select>
                  </div>
                  <div class="form-group">
                    <label for="invPiezasFabricadas">Piezas Fabricadas (Acumuladas o a Registrar)</label>
                    <input type="number" id="invPiezasFabricadas" min="0" required placeholder="Ej. 2">
                  </div>
                  <div class="form-group">
                    <label for="invFechaFabricacion">Fecha de Fabricación (Inicio)</label>
                    <input type="date" id="invFechaFabricacion" required>
                  </div>
                  <div class="form-group">
                    <label for="invFechaFinalizacion">Fecha de Finalización (Entrega/Término)</label>
                    <input type="date" id="invFechaFinalizacion" required>
                  </div>
                  <div class="form-group">
                    <label for="invEstatus">Estatus del Producto</label>
                    <select id="invEstatus" required>
                      <option value="Pendiente">Pendiente</option>
                      <option value="En proceso">En proceso</option>
                      <option value="Finalizado">Finalizado</option>
                    </select>
                  </div>
                </div>
                <div style="margin-top: 10px; display: flex; gap: 10px; flex-wrap: wrap;">
                  <button type="submit" class="btn btn-success">💾 Guardar / Actualizar Avance</button>
                  <button type="button" class="btn btn-warning" onclick="resetFormularioInventario()">Cancelar / Limpiar</button>
                </div>
              </form>
            </div>
          </div>

          <div class="card">
            <div class="card-header">Seguimiento de Muebles en Proceso e Inventario</div>
            <div class="card-body">
              <div class="filter-bar">
                <div class="form-group" style="margin: 0;">
                  <label for="filtroInvId">Filtrar por ID</label>
                  <input type="text" id="filtroInvId" placeholder="Ej. CTR-2026-004 o AE-2026-001" oninput="filtrarInventario()">
                </div>
                <div class="form-group" style="margin: 0;">
                  <label for="filtroInvEstatus">Filtrar por Estatus</label>
                  <select id="filtroInvEstatus" onchange="filtrarInventario()">
                    <option value="">Todos</option>
                    <option value="Pendiente">Pendiente</option>
                    <option value="En proceso">En proceso</option>
                    <option value="Finalizado">Finalizado</option>
                  </select>
                </div>
                <div class="form-group" style="margin: 0;">
                  <label for="filtroInvFechaIni">Desde (Fabricación)</label>
                  <input type="date" id="filtroInvFechaIni" onchange="filtrarInventario()">
                </div>
                <div class="form-group" style="margin: 0;">
                  <label for="filtroInvFechaFin">Hasta (Fabricación)</label>
                  <input type="date" id="filtroInvFechaFin" onchange="filtrarInventario()">
                </div>
                <div style="margin: 0;">
                  <button type="button" class="btn btn-primary" onclick="limpiarFiltrosInventario()">Limpiar Filtros</button>
                </div>
              </div>

              <div style="overflow-x: auto;">
                <table class="db-table" id="tablaInventarioBD">
                  <thead>
                    <tr>
                      <th>ID Contrato</th>
                      <th>Cliente</th>
                      <th>Producto</th>
                      <th style="text-align: center;">Pz Totales</th>
                      <th style="text-align: center;">Pz Fabricadas</th>
                      <th>Fecha Fabricación</th>
                      <th>Fecha Finalización</th>
                      <th style="text-align: center;">Estatus</th>
                      <th style="text-align: center;">Acciones</th>
                    </tr>
                  </thead>
                  <tbody></tbody>
                </table>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- =============================================================== -->
      <!-- 7. COSTOS Y UTILIDADES POR CONTRATO                             -->
      <!-- =============================================================== -->
      <div id="Costos" class="tab-content">
        <div class="content-header" style="display: flex; align-items: center; gap: 10px;">
          <button type="button" class="mobile-menu-btn" onclick="toggleMobileSidebar()">☰</button>
          <h2>Costos y Utilidades por Contrato</h2>
        </div>
        <div class="content-body">
          <div class="card">
            <div class="card-header">Desglose de Costos Directos e Indirectos</div>
            <div class="card-body">
              <form id="formCostos" onsubmit="guardarCostos(event)">
                <input type="hidden" id="costosEditIndex" value="-1">

                <div class="form-grid">
                  <div class="form-group full-width">
                    <label for="costosSelectContrato">Seleccionar Contrato</label>
                    <select id="costosSelectContrato" required onchange="cargarDatosContratoCostos()">
                      <option value="">-- Seleccione un contrato --</option>
                    </select>
                  </div>
                </div>

                <div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(165px, 1fr)); gap: 12px; background: var(--bg-subtle); padding: 14px; border-radius: 8px; margin-bottom: 18px; border: 1px solid var(--border-soft); font-size: 0.84rem;">
                  <div><strong>Cliente:</strong> <span id="lblClienteCostos">-</span></div>
                  <div><strong>Producto:</strong> <span id="lblProductoCostos">-</span></div>
                  <div><strong>Precio Venta:</strong> <span id="lblPrecioCostos">$0.00</span></div>
                  <div><strong>Anticipo:</strong> <span id="lblAnticipoCostos">$0.00</span></div>
                  <div><strong>Restante:</strong> <span id="lblRestanteCostos">$0.00</span></div>
                </div>

                <div class="form-grid">
                  <div class="form-group">
                    <label for="costoPrecioVentaInput">Precio de Venta de Referencia ($)</label>
                    <input type="number" step="0.01" id="costoPrecioVentaInput" oninput="sincronizarPrecioYCalcular()">
                  </div>
                  <div class="form-group">
                    <label for="costoTableros">Tableros ($)</label>
                    <input type="number" step="0.01" id="costoTableros" value="0" oninput="calcularTotalesCostos()">
                  </div>
                  <div class="form-group">
                    <label for="costoHerrajes">Herrajes ($)</label>
                    <input type="number" step="0.01" id="costoHerrajes" value="0" oninput="calcularTotalesCostos()">
                  </div>
                  <div class="form-group">
                    <label for="costoMaquilaArmado">Maquila de Armado ($)</label>
                    <input type="number" step="0.01" id="costoMaquilaArmado" value="0" oninput="calcularTotalesCostos()">
                  </div>
                  <div class="form-group">
                    <label for="costoPiedras">Piedras ($)</label>
                    <input type="number" step="0.01" id="costoPiedras" value="0" oninput="calcularTotalesCostos()">
                  </div>
                  <div class="form-group">
                    <label for="costoMaquilaPiedra">Maquila de Piedra ($)</label>
                    <input type="number" step="0.01" id="costoMaquilaPiedra" value="0" oninput="calcularTotalesCostos()">
                  </div>
                  <div class="form-group">
                    <label for="costoChapeo">Chapeo ($)</label>
                    <input type="number" step="0.01" id="costoChapeo" value="0" oninput="calcularTotalesCostos()">
                  </div>
                  <div class="form-group">
                    <label for="costoCorte">Corte ($)</label>
                    <input type="number" step="0.01" id="costoCorte" value="0" oninput="calcularTotalesCostos()">
                  </div>
                  <div class="form-group">
                    <label for="costoManoObra">Mano de Obra ($)</label>
                    <input type="number" step="0.01" id="costoManoObra" value="0" oninput="calcularTotalesCostos()">
                  </div>
                  <div class="form-group">
                    <label for="costoGastosExtras">Gastos Extras ($)</label>
                    <input type="number" step="0.01" id="costoGastosExtras" value="0" oninput="calcularTotalesCostos()">
                  </div>
                  <div class="form-group full-width">
                    <label for="costoNotas">Notas de Costos</label>
                    <input type="text" id="costoNotas" placeholder="Observaciones sobre materiales o instalación...">
                  </div>
                </div>

                <div style="display: flex; gap: 24px; flex-wrap: wrap; align-items: center; padding: 14px; background: var(--bg-subtle); border-radius: 8px; margin-bottom: 16px;">
                  <div style="font-size: 1rem;"><strong>Costo Total:</strong> <span id="resCostoTotal" style="color: #dc3545; font-weight: 800;">$0.00</span></div>
                  <div style="font-size: 1rem;"><strong>Utilidad Estimada:</strong> <span id="resUtilidad" style="color: #28a745; font-weight: 800;">$0.00</span></div>
                </div>

                <div style="display: flex; gap: 10px; flex-wrap: wrap;">
                  <button type="submit" class="btn btn-success">💾 Guardar Costos del Contrato</button>
                  <button type="button" class="btn btn-secondary" onclick="resetFormularioCostos()">Limpiar</button>
                </div>
              </form>
            </div>
          </div>

          <div class="card">
            <div class="card-header">Historial de Costos y Utilidades por Contrato</div>
            <div class="card-body">
              <div style="overflow-x: auto;">
                <table class="db-table" id="tablaCostosBD">
                  <thead>
                    <tr>
                      <th>ID Contrato</th>
                      <th>Cliente</th>
                      <th>Producto</th>
                      <th>Precio Venta</th>
                      <th>Tableros</th>
                      <th>Herrajes</th>
                      <th>Maq. Armado</th>
                      <th>Piedras</th>
                      <th>Maq. Piedra</th>
                      <th>Chapeo</th>
                      <th>Corte</th>
                      <th>Mano Obra</th>
                      <th>Extras</th>
                      <th>Costo Total</th>
                      <th>Utilidad</th>
                      <th>Registró</th>
                      <th style="text-align: center;">Acciones</th>
                    </tr>
                  </thead>
                  <tbody id="tbodyCostos"></tbody>
                </table>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- =============================================================== -->
      <!-- 8. USUARIO (AUTENTICACIÓN MULTIUSUARIO + ACCESO RÁPIDO)         -->
      <!-- =============================================================== -->
      <div id="Usuario" class="tab-content">
        <div class="content-header" style="display: flex; align-items: center; gap: 10px;">
          <button type="button" class="mobile-menu-btn" onclick="toggleMobileSidebar()">☰</button>
          <h2>Autenticación Multiusuario y Control de Sesión</h2>
        </div>
        <div class="content-body">
          <!-- Sesión Activa -->
          <div class="card" style="margin-bottom: 20px;">
            <div class="card-header">Sesión Activa en el Despacho</div>
            <div class="card-body" style="display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 14px;">
              <div>
                <div style="font-size: 1rem; font-weight: 700;" id="usuarioActivoBannerNombre">---</div>
                <div style="font-size: 0.84rem; color: var(--text-muted);" id="usuarioActivoBannerDetalle">---</div>
              </div>
              <button type="button" class="btn btn-secondary" onclick="cerrarSesionUsuario()">Cerrar Sesión</button>
            </div>
          </div>

          <!-- Tarjetas de Acceso Rápido para Alternar entre Cuentas -->
          <div class="card" style="margin-bottom: 20px;">
            <div class="card-header">Acceso Rápido — Alternar entre Cuentas Creadas</div>
            <div class="card-body">
              <p style="font-size: 0.84rem; color: var(--text-muted);">Seleccione una cuenta registrada para cambiar inmediatamente de sesión y registrar movimientos con su trazabilidad.</p>
              <div class="quick-users-grid" id="tarjetasAccesoRapido"></div>
            </div>
          </div>

          <!-- Pestañas Iniciar Sesión / Crear Cuenta -->
          <div class="card">
            <div class="card-header">Acceso y Registro de Usuarios</div>
            <div class="card-body">
              <div class="auth-tabs">
                <button type="button" id="tabBtnIniciarSesion" class="auth-tab-btn active" onclick="cambiarPestanaAuth('login')">Iniciar sesión</button>
                <button type="button" id="tabBtnCrearCuenta" class="auth-tab-btn" onclick="cambiarPestanaAuth('register')">Crear cuenta</button>
              </div>

              <!-- Formulario Iniciar Sesión -->
              <form id="formIniciarSesion" onsubmit="iniciarSesionUsuario(event)">
                <div class="form-grid">
                  <div class="form-group">
                    <label for="loginUsername">Usuario único *</label>
                    <input type="text" id="loginUsername" required placeholder="Ej. direccion.ae">
                  </div>
                  <div class="form-group">
                    <label for="loginPassword">Contraseña *</label>
                    <div class="password-wrapper">
                      <input type="password" id="loginPassword" required placeholder="Ingrese su contraseña">
                      <button type="button" class="toggle-pass-btn" onclick="togglePasswordField('loginPassword', this)" title="Mostrar / Ocultar contraseña">👁️</button>
                    </div>
                  </div>
                </div>
                <div id="loginFeedback" style="color: #dc3545; font-size: 0.83rem; margin-bottom: 10px; font-weight: 600;"></div>
                <button type="submit" class="btn btn-primary">🔐 Iniciar sesión</button>
              </form>

              <!-- Formulario Crear Cuenta -->
              <form id="formCrearCuenta" onsubmit="crearCuentaUsuario(event)" style="display: none;">
                <div class="form-grid">
                  <div class="form-group">
                    <label for="regNombreCompleto">Nombre Completo *</label>
                    <input type="text" id="regNombreCompleto" required placeholder="Ej. Arq. Valeria Torres">
                  </div>
                  <div class="form-group">
                    <label for="regUsername">Nombre de Usuario Único *</label>
                    <input type="text" id="regUsername" required placeholder="Ej. v.torres" oninput="validarUsuarioUnicoEnVivo()">
                    <small id="regUsernameStatus" style="font-size: 0.75rem; margin-top: 4px;"></small>
                  </div>
                  <div class="form-group">
                    <label for="regRol">Rol dentro del Despacho *</label>
                    <select id="regRol" required>
                      <option value="Dirección General">Dirección General</option>
                      <option value="Administración">Administración</option>
                      <option value="Ventas / Contratos">Ventas / Contratos</option>
                      <option value="Producción / Fábrica">Producción / Fábrica</option>
                      <option value="Contabilidad">Contabilidad</option>
                    </select>
                  </div>
                  <div class="form-group">
                    <label for="regPassword">Contraseña *</label>
                    <div class="password-wrapper">
                      <input type="password" id="regPassword" required minlength="4" placeholder="Mínimo 4 caracteres">
                      <button type="button" class="toggle-pass-btn" onclick="togglePasswordField('regPassword', this)" title="Mostrar / Ocultar contraseña">👁️</button>
                    </div>
                  </div>
                </div>
                <div id="registerFeedback" style="color: #dc3545; font-size: 0.83rem; margin-bottom: 10px; font-weight: 600;"></div>
                <button type="submit" class="btn btn-success">✅ Crear cuenta e iniciar sesión</button>
              </form>
            </div>
          </div>
        </div>
      </div>

      <!-- =============================================================== -->
      <!-- 9. CONFIGURACIÓN                                              -->
      <!-- =============================================================== -->
      <div id="configuracion" class="tab-content">
        <div class="content-header" style="display: flex; align-items: center; gap: 10px;">
          <button type="button" class="mobile-menu-btn" onclick="toggleMobileSidebar()">☰</button>
          <h2>Configuración del Sistema y Preferencias</h2>
        </div>
        <div class="content-body">
          <div class="subnav-pills">
            <button type="button" id="subpill-perfil" class="subnav-pill active" onclick="cambiarSubseccionConfig('perfil')">Mi Perfil y Cuenta</button>
            <button type="button" id="subpill-apariencia" class="subnav-pill" onclick="cambiarSubseccionConfig('apariencia')">Apariencia y Despacho</button>
            <button type="button" id="subpill-usuarios" class="subnav-pill" onclick="cambiarSubseccionConfig('usuarios')">Usuarios Registrados</button>
            <button type="button" id="subpill-respaldos" class="subnav-pill" onclick="cambiarSubseccionConfig('respaldos')">Respaldos y Exportación</button>
          </div>

          <!-- Subsección A: Mi Perfil y Cuenta -->
          <div id="config-sec-perfil" class="card">
            <div class="card-header">Mi Perfil y Cuenta</div>
            <div class="card-body">
              <form id="formPerfilUsuario" onsubmit="guardarPerfilUsuario(event)">
                <div class="form-grid">
                  <div class="form-group">
                    <label for="perfilNombre">Nombre Completo *</label>
                    <input type="text" id="perfilNombre" required>
                  </div>
                  <div class="form-group">
                    <label for="perfilUsername">Usuario Único (Solo lectura)</label>
                    <input type="text" id="perfilUsername" readonly style="opacity: 0.75;">
                  </div>
                  <div class="form-group">
                    <label for="perfilRol">Rol dentro del Despacho</label>
                    <select id="perfilRol">
                      <option value="Dirección General">Dirección General</option>
                      <option value="Administración">Administración</option>
                      <option value="Ventas / Contratos">Ventas / Contratos</option>
                      <option value="Producción / Fábrica">Producción / Fábrica</option>
                      <option value="Contabilidad">Contabilidad</option>
                    </select>
                  </div>
                  <div class="form-group">
                    <label for="perfilPassword">Contraseña *</label>
                    <div class="password-wrapper">
                      <input type="password" id="perfilPassword" required minlength="4">
                      <button type="button" class="toggle-pass-btn" onclick="togglePasswordField('perfilPassword', this)">👁️</button>
                    </div>
                  </div>
                </div>
                <button type="submit" class="btn btn-primary">💾 Guardar Cambios de Perfil</button>
              </form>
            </div>
          </div>

          <!-- Subsección B: Apariencia y Despacho (Guardado por Usuario) -->
          <div id="config-sec-apariencia" class="card" style="display: none;">
            <div class="card-header">Apariencia y Despacho (Guardado por Usuario)</div>
            <div class="card-body">
              <p style="font-size: 0.84rem; color: var(--text-muted); margin-bottom: 16px;">
                Las preferencias de tema, densidad y color de acento (predeterminado <strong>#610808</strong>) se guardan en el perfil del usuario activo.
              </p>
              <div class="form-grid">
                <div class="form-group">
                  <label for="prefTema">Tema de Interfaz</label>
                  <select id="prefTema" onchange="aplicarYGuardarPreferenciasUsuario()">
                    <option value="light">Tema Claro</option>
                    <option value="dark">Tema Oscuro</option>
                  </select>
                </div>
                <div class="form-group">
                  <label for="prefDensidad">Densidad de Pantalla</label>
                  <select id="prefDensidad" onchange="aplicarYGuardarPreferenciasUsuario()">
                    <option value="comfortable">Cómoda</option>
                    <option value="compact">Compacta</option>
                  </select>
                </div>
                <div class="form-group">
                  <label for="prefAcento">Color de Acento del Despacho</label>
                  <div style="display: flex; align-items: center; gap: 10px;">
                    <input type="color" id="prefAcento" value="#610808" onchange="aplicarYGuardarPreferenciasUsuario()" style="width: 58px; height: 40px; padding: 2px; cursor: pointer;">
                    <span id="prefAcentoHex" style="font-weight: 700; font-size: 0.86rem;">#610808</span>
                  </div>
                </div>
              </div>
              <button type="button" class="btn btn-secondary" onclick="restablecerAcentoPredeterminado()">Restablecer Acento #610808</button>
            </div>
          </div>

          <!-- Subsección C: Usuarios Registrados -->
          <div id="config-sec-usuarios" class="card" style="display: none;">
            <div class="card-header">Usuarios Registrados en el Despacho</div>
            <div class="card-body">
              <div style="overflow-x: auto;">
                <table class="db-table" id="tablaUsuariosRegistrados">
                  <thead>
                    <tr>
                      <th>Nombre</th>
                      <th>Usuario</th>
                      <th>Rol</th>
                      <th>Preferencias</th>
                      <th style="text-align: center;">Acciones</th>
                    </tr>
                  </thead>
                  <tbody></tbody>
                </table>
              </div>
            </div>
          </div>

          <!-- Subsección D: Respaldos y Exportación (JSON y CSV con Vista Previa) -->
          <div id="config-sec-respaldos" class="card" style="display: none;">
            <div class="card-header">Respaldos y Exportación (JSON y CSV con Vista Previa Antes de Restaurar)</div>
            <div class="card-body">
              <div style="display: flex; flex-wrap: wrap; gap: 10px; margin-bottom: 18px;">
                <button type="button" class="btn btn-primary" onclick="exportarRespaldoJSON()">📦 Exportar Respaldo Completo (JSON)</button>
                <button type="button" class="btn btn-success" onclick="exportarTablaExcel()">📄 Exportar Contratos (CSV)</button>
                <button type="button" class="btn btn-success" onclick="exportarGastosExcel()">💸 Exportar Gastos (CSV)</button>
                <button type="button" class="btn btn-secondary" onclick="exportarCostosCSV()">📈 Exportar Costos (CSV)</button>
              </div>

              <div class="form-group" style="max-width: 520px; margin-bottom: 16px;">
                <label for="inputArchivoRestauracion">Seleccionar Archivo de Respaldo (.json o .csv) para Vista Previa</label>
                <input type="file" id="inputArchivoRestauracion" accept=".json,.csv,application/json,text/csv" onchange="prepararVistaPreviaRespaldo(event)">
              </div>

              <!-- Panel de Vista Previa Antes de Restaurar -->
              <div id="panelVistaPreviaRespaldo" style="display: none; padding: 16px; border-radius: 10px; border: 2px solid var(--accent-color); background: var(--bg-subtle);">
                <h4 style="color: var(--accent-color); margin-bottom: 8px;">Vista Previa Antes de Restaurar</h4>
                <div id="resumenVistaPreviaRespaldo" style="font-size: 0.85rem; margin-bottom: 10px;"></div>
                <div style="overflow-x: auto; max-height: 240px; background: var(--bg-card); padding: 10px; border-radius: 8px; border: 1px solid var(--border-input); margin-bottom: 14px;">
                  <pre id="detalleVistaPreviaRespaldo" style="font-size: 0.76rem; white-space: pre-wrap; word-break: break-word;"></pre>
                </div>
                <div style="display: flex; gap: 10px; flex-wrap: wrap;">
                  <button type="button" class="btn btn-success" onclick="confirmarRestauracionRespaldo()">✅ Confirmar y Restaurar Datos</button>
                  <button type="button" class="btn btn-secondary" onclick="cancelarVistaPreviaRespaldo()">Cancelar</button>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>

  <script>
    // =========================================================================
    // CONSTANTES Y CLAVES DE ALMACENAMIENTO LOCAL
    // =========================================================================
    const STORAGE_KEY_CONTRATOS = 'db_contratos_ae';
    const STORAGE_KEY_INVENTARIO = 'db_inventario_ae';
    const STORAGE_KEY_COSTOS = 'costos_contratos_ae';
    const STORAGE_KEY_GASTOS = 'db_gastos_ae';
    const STORAGE_KEY_USUARIOS = 'db_usuarios_ae';
    const STORAGE_KEY_SESION = 'db_sesion_ae';
    const STORAGE_KEY_BITACORA = 'db_bitacora_ae';
    const STORAGE_KEY_FILTROS = 'filtros_guardados_ae';

    const CAMPOS_COSTOS = [
      { key: 'tableros',      id: 'costoTableros',      label: 'Tableros' },
      { key: 'herrajes',      id: 'costoHerrajes',      label: 'Herrajes' },
      { key: 'maquilaArmado', id: 'costoMaquilaArmado', label: 'Maquila de Armado' },
      { key: 'piedras',       id: 'costoPiedras',       label: 'Piedras' },
      { key: 'maquilaPiedra', id: 'costoMaquilaPiedra', label: 'Maquila de Piedra' },
      { key: 'chapeo',        id: 'costoChapeo',        label: 'Chapeo' },
      { key: 'corte',         id: 'costoCorte',         label: 'Corte' },
      { key: 'manoObra',      id: 'costoManoObra',      label: 'Mano de Obra' },
      { key: 'gastosExtras',  id: 'costoGastosExtras',  label: 'Gastos Extras' }
    ];

    let respaldoPendiente = null;

    // =========================================================================
    // UTILIDADES GENERALES, NOTIFICACIONES Y FORMATO
    // =========================================================================
    function mostrarToast(mensaje) {
      const banner = document.getElementById('toastBanner');
      if (!banner) return;
      banner.textContent = mensaje;
      banner.style.display = 'block';
      clearTimeout(window.__toastTimer);
      window.__toastTimer = setTimeout(() => {
        banner.style.display = 'none';
      }, 3200);
    }

    function toggleMobileSidebar() {
      const nav = document.getElementById('sidebarNav');
      if (nav) nav.classList.toggle('open');
    }

    function limpiarNumero(valor) {
      if (typeof valor === 'number') return Number.isFinite(valor) ? valor : 0;
      if (!valor) return 0;
      const limpio = String(valor).replace(/[^0-9.-]+/g, '');
      const num = parseFloat(limpio);
      return Number.isFinite(num) ? num : 0;
    }

    function formatoMoneda(num) {
      const n = limpiarNumero(num);
      return `${n < 0 ? '-' : ''}$${Math.abs(n).toLocaleString('es-MX', { minimumFractionDigits: 2, maximumFractionDigits: 2 })}`;
    }

    function escaparHTMLCostos(str) {
      return String(str ?? '')
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;')
        .replace(/'/g, '&#39;');
    }

    function togglePasswordField(inputId, btnEl) {
      const input = document.getElementById(inputId);
      if (!input) return;
      if (input.type === 'password') {
        input.type = 'text';
        if (btnEl) btnEl.textContent = '🙈';
      } else {
        input.type = 'password';
        if (btnEl) btnEl.textContent = '👁️';
      }
    }

    // =========================================================================
    // AUTENTICACIÓN MULTIUSUARIO, PREFERENCIAS POR USUARIO Y BITÁCORA
    // =========================================================================
    function obtenerUsuariosBD() {
      return JSON.parse(localStorage.getItem(STORAGE_KEY_USUARIOS)) || [];
    }

    function guardarUsuariosBD(lista) {
      localStorage.setItem(STORAGE_KEY_USUARIOS, JSON.stringify(lista));
    }

    function obtenerUsuarioActivo() {
      const username = localStorage.getItem(STORAGE_KEY_SESION);
      const usuarios = obtenerUsuariosBD();
      if (username) {
        const encontrado = usuarios.find(u => u.username.toLowerCase() === username.toLowerCase());
        if (encontrado) return encontrado;
      }
      return usuarios[0] || {
        nombre: 'Dirección General',
        username: 'direccion.ae',
        password: '123',
        rol: 'Dirección General',
        preferences: { theme: 'light', density: 'comfortable', accent: '#610808' }
      };
    }

    function establecerUsuarioActivo(username) {
      localStorage.setItem(STORAGE_KEY_SESION, username);
      const usuario = obtenerUsuarioActivo();
      aplicarPreferenciasUsuario(usuario);
      actualizarBarraUsuario();
      renderizarTarjetasAccesoRapido();
      renderizarTablaUsuariosRegistrados();
      cargarFormularioPerfilUsuario();
    }

    function oscurecerHex(hex, factor = 0.78) {
      const limpio = (hex || '#610808').replace('#', '');
      if (limpio.length !== 6) return '#4d0606';
      const r = Math.max(0, Math.min(255, Math.round(parseInt(limpio.slice(0, 2), 16) * factor)));
      const g = Math.max(0, Math.min(255, Math.round(parseInt(limpio.slice(2, 4), 16) * factor)));
      const b = Math.max(0, Math.min(255, Math.round(parseInt(limpio.slice(4, 6), 16) * factor)));
      return `#${r.toString(16).padStart(2, '0')}${g.toString(16).padStart(2, '0')}${b.toString(16).padStart(2, '0')}`;
    }

    function aclararHex(hex, factor = 1.25) {
      const limpio = (hex || '#610808').replace('#', '');
      if (limpio.length !== 6) return '#8a0813';
      const r = Math.max(0, Math.min(255, Math.round(parseInt(limpio.slice(0, 2), 16) * factor)));
      const g = Math.max(0, Math.min(255, Math.round(parseInt(limpio.slice(2, 4), 16) * factor)));
      const b = Math.max(0, Math.min(255, Math.round(parseInt(limpio.slice(4, 6), 16) * factor)));
      return `#${r.toString(16).padStart(2, '0')}${g.toString(16).padStart(2, '0')}${b.toString(16).padStart(2, '0')}`;
    }

    function aplicarPreferenciasUsuario(usuario) {
      const prefs = usuario?.preferences || { theme: 'light', density: 'comfortable', accent: '#610808' };
      const accent = /^#[0-9a-fA-F]{6}$/.test(prefs.accent) ? prefs.accent : '#610808';

      document.body.classList.toggle('dark-theme', prefs.theme === 'dark');
      document.body.classList.toggle('compact-density', prefs.density === 'compact');
      document.documentElement.style.setProperty('--accent-color', accent);
      document.documentElement.style.setProperty('--accent-dark', oscurecerHex(accent, 0.78));
      document.documentElement.style.setProperty('--accent-active', aclararHex(accent, 1.3));

      const selTema = document.getElementById('prefTema');
      const selDens = document.getElementById('prefDensidad');
      const inpAcc = document.getElementById('prefAcento');
      const lblHex = document.getElementById('prefAcentoHex');
      if (selTema) selTema.value = prefs.theme || 'light';
      if (selDens) selDens.value = prefs.density || 'comfortable';
      if (inpAcc) inpAcc.value = accent;
      if (lblHex) lblHex.textContent = accent.toUpperCase();
    }

    function aplicarYGuardarPreferenciasUsuario() {
      const selTema = document.getElementById('prefTema');
      const selDens = document.getElementById('prefDensidad');
      const inpAcc = document.getElementById('prefAcento');
      const accent = inpAcc?.value || '#610808';

      const usuarios = obtenerUsuariosBD();
      const activo = obtenerUsuarioActivo();
      const idx = usuarios.findIndex(u => u.username === activo.username);

      const prefs = {
        theme: selTema?.value || 'light',
        density: selDens?.value || 'comfortable',
        accent
      };

      if (idx >= 0) {
        usuarios[idx].preferences = prefs;
        guardarUsuariosBD(usuarios);
        aplicarPreferenciasUsuario(usuarios[idx]);
      } else {
        aplicarPreferenciasUsuario({ preferences: prefs });
      }

      registrarBitacora(`Actualizó preferencias visuales (${prefs.theme}, ${prefs.density}, ${accent.toUpperCase()})`);
      mostrarToast('Preferencias guardadas para el usuario activo.');
    }

    function restablecerAcentoPredeterminado() {
      const inpAcc = document.getElementById('prefAcento');
      if (inpAcc) inpAcc.value = '#610808';
      aplicarYGuardarPreferenciasUsuario();
    }

    function actualizarBarraUsuario() {
      const u = obtenerUsuarioActivo();
      const sName = document.getElementById('sidebarActiveUserName');
      const sRole = document.getElementById('sidebarActiveUserRole');
      const bName = document.getElementById('usuarioActivoBannerNombre');
      const bDet = document.getElementById('usuarioActivoBannerDetalle');

      if (sName) sName.textContent = u.nombre;
      if (sRole) sRole.textContent = `${u.rol} (@${u.username})`;
      if (bName) bName.textContent = `${u.nombre} (@${u.username})`;
      if (bDet) bDet.textContent = `Rol: ${u.rol} · Sesión activa`;
    }

    function cambiarPestanaAuth(modo) {
      const esLogin = modo === 'login';
      document.getElementById('formIniciarSesion').style.display = esLogin ? 'block' : 'none';
      document.getElementById('formCrearCuenta').style.display = esLogin ? 'none' : 'block';
      document.getElementById('tabBtnIniciarSesion').classList.toggle('active', esLogin);
      document.getElementById('tabBtnCrearCuenta').classList.toggle('active', !esLogin);
      document.getElementById('loginFeedback').textContent = '';
      document.getElementById('registerFeedback').textContent = '';
    }

    function validarUsuarioUnicoEnVivo() {
      const inp = document.getElementById('regUsername');
      const status = document.getElementById('regUsernameStatus');
      if (!inp || !status) return false;
      const val = inp.value.trim().toLowerCase();
      if (!val) {
        status.textContent = '';
        return false;
      }
      const existe = obtenerUsuariosBD().some(u => u.username.toLowerCase() === val);
      if (existe) {
        status.textContent = '⚠️ Este nombre de usuario ya está registrado.';
        status.style.color = '#dc3545';
        return false;
      }
      status.textContent = '✓ Nombre de usuario disponible.';
      status.style.color = '#28a745';
      return true;
    }

    function iniciarSesionUsuario(event) {
      event.preventDefault();
      const username = document.getElementById('loginUsername').value.trim().toLowerCase();
      const password = document.getElementById('loginPassword').value;
      const feedback = document.getElementById('loginFeedback');

      const usuarios = obtenerUsuariosBD();
      const match = usuarios.find(u => u.username.toLowerCase() === username && u.password === password);
      if (!match) {
        feedback.textContent = 'Usuario o contraseña incorrectos.';
        return;
      }

      feedback.textContent = '';
      establecerUsuarioActivo(match.username);
      registrarBitacora('Inició sesión en el sistema');
      renderizarDashboardBitacora();
      mostrarToast(`Sesión iniciada como ${match.nombre}.`);
    }

    function crearCuentaUsuario(event) {
      event.preventDefault();
      const nombre = document.getElementById('regNombreCompleto').value.trim();
      const username = document.getElementById('regUsername').value.trim().toLowerCase();
      const rol = document.getElementById('regRol').value;
      const password = document.getElementById('regPassword').value;
      const feedback = document.getElementById('registerFeedback');

      if (!nombre || !username || password.length < 4) {
        feedback.textContent = 'Complete todos los campos (contraseña mínima de 4 caracteres).';
        return;
      }

      const usuarios = obtenerUsuariosBD();
      if (usuarios.some(u => u.username.toLowerCase() === username)) {
        feedback.textContent = `El usuario "${username}" ya existe. Elija otro nombre único.`;
        return;
      }

      const nuevoUsuario = {
        nombre,
        username,
        password,
        rol,
        preferences: { theme: 'light', density: 'comfortable', accent: '#610808' }
      };

      usuarios.push(nuevoUsuario);
      guardarUsuariosBD(usuarios);
      establecerUsuarioActivo(nuevoUsuario.username);
      registrarBitacora(`Creó la cuenta @${nuevoUsuario.username} con rol ${nuevoUsuario.rol}`);
      document.getElementById('formCrearCuenta').reset();
      document.getElementById('regUsernameStatus').textContent = '';
      feedback.textContent = '';
      renderizarDashboardBitacora();
      mostrarToast(`Cuenta creada para ${nuevoUsuario.nombre}.`);
    }

    function alternarCuentaRapida(username) {
      const usuarios = obtenerUsuariosBD();
      const destino = usuarios.find(u => u.username === username);
      if (!destino) return;
      establecerUsuarioActivo(destino.username);
      registrarBitacora(`Cambió de sesión activa hacia ${destino.nombre}`);
      renderizarDashboardBitacora();
      mostrarToast(`Cuenta activa: ${destino.nombre} (${destino.rol})`);
    }

    function cerrarSesionUsuario() {
      const actual = obtenerUsuarioActivo();
      registrarBitacora('Cerró sesión');
      localStorage.removeItem(STORAGE_KEY_SESION);
      cambiarPestanaAuth('login');
      document.getElementById('loginUsername').value = actual.username || '';
      document.getElementById('loginPassword').value = '';
      actualizarBarraUsuario();
      renderizarTarjetasAccesoRapido();
      mostrarToast('Sesión cerrada. Puede ingresar con otra cuenta.');
    }

    function renderizarTarjetasAccesoRapido() {
      const cont = document.getElementById('tarjetasAccesoRapido');
      if (!cont) return;
      const usuarios = obtenerUsuariosBD();
      const activo = obtenerUsuarioActivo();
      const sesionGuardada = localStorage.getItem(STORAGE_KEY_SESION);

      cont.innerHTML = usuarios.map(u => {
        const esActiva = Boolean(sesionGuardada) && u.username === activo.username;
        return `
          <div class="quick-user-card ${esActiva ? 'active-user' : ''}">
            <div style="font-weight: 700; font-size: 0.9rem;">${escaparHTMLCostos(u.nombre)}</div>
            <div style="font-size: 0.78rem; color: var(--text-muted);">@${escaparHTMLCostos(u.username)} · <strong>${escaparHTMLCostos(u.rol)}</strong></div>
            <button type="button" class="btn ${esActiva ? 'btn-success' : 'btn-primary'}" style="margin-top: 4px; padding: 6px 10px; font-size: 0.76rem;" onclick="alternarCuentaRapida('${escaparHTMLCostos(u.username)}')">
              ${esActiva ? '✓ Sesión Activa' : 'Cambiar a esta cuenta'}
            </button>
          </div>
        `;
      }).join('');
    }

    function cargarFormularioPerfilUsuario() {
      const u = obtenerUsuarioActivo();
      const n = document.getElementById('perfilNombre');
      const un = document.getElementById('perfilUsername');
      const r = document.getElementById('perfilRol');
      const p = document.getElementById('perfilPassword');
      if (n) n.value = u.nombre || '';
      if (un) un.value = u.username || '';
      if (r) r.value = u.rol || 'Dirección General';
      if (p) p.value = u.password || '';
    }

    function guardarPerfilUsuario(event) {
      event.preventDefault();
      const nombre = document.getElementById('perfilNombre').value.trim();
      const rol = document.getElementById('perfilRol').value;
      const password = document.getElementById('perfilPassword').value;
      if (!nombre || password.length < 4) {
        mostrarToast('Verifique nombre y contraseña (mínimo 4 caracteres).');
        return;
      }

      const usuarios = obtenerUsuariosBD();
      const activo = obtenerUsuarioActivo();
      const idx = usuarios.findIndex(u => u.username === activo.username);
      if (idx >= 0) {
        usuarios[idx].nombre = nombre;
        usuarios[idx].rol = rol;
        usuarios[idx].password = password;
        guardarUsuariosBD(usuarios);
        establecerUsuarioActivo(usuarios[idx].username);
        registrarBitacora(`Actualizó su perfil (Nombre: ${nombre}, Rol: ${rol})`);
        mostrarToast('Perfil actualizado correctamente.');
      }
    }

    function renderizarTablaUsuariosRegistrados() {
      const tbody = document.querySelector('#tablaUsuariosRegistrados tbody');
      if (!tbody) return;
      const usuarios = obtenerUsuariosBD();
      const activo = obtenerUsuarioActivo();

      tbody.innerHTML = usuarios.map(u => {
        const esActual = u.username === activo.username;
        const prefs = u.preferences || {};
        return `
          <tr>
            <td><strong>${escaparHTMLCostos(u.nombre)}</strong> ${esActual ? '<span class="status-pill" style="background: var(--accent-soft); color: var(--accent-color);">Actual</span>' : ''}</td>
            <td>@${escaparHTMLCostos(u.username)}</td>
            <td>${escaparHTMLCostos(u.rol)}</td>
            <td>${escaparHTMLCostos(prefs.theme || 'light')} · ${escaparHTMLCostos(prefs.density || 'comfortable')} · ${escaparHTMLCostos(prefs.accent || '#610808')}</td>
            <td style="text-align: center; white-space: nowrap;">
              <button type="button" class="btn btn-primary" style="padding: 4px 9px; font-size: 0.74rem;" onclick="alternarCuentaRapida('${escaparHTMLCostos(u.username)}')">Activar</button>
              ${usuarios.length > 1 && !esActual ? `<button type="button" class="btn btn-danger" style="padding: 4px 9px; font-size: 0.74rem;" onclick="eliminarUsuarioRegistrado('${escaparHTMLCostos(u.username)}')">Eliminar</button>` : ''}
            </td>
          </tr>
        `;
      }).join('');
    }

    function eliminarUsuarioRegistrado(username) {
      const usuarios = obtenerUsuariosBD();
      const filtrados = usuarios.filter(u => u.username !== username);
      if (filtrados.length === usuarios.length) return;
      guardarUsuariosBD(filtrados);
      registrarBitacora(`Eliminó la cuenta de usuario @${username}`);
      renderizarTablaUsuariosRegistrados();
      renderizarTarjetasAccesoRapido();
      mostrarToast(`Usuario @${username} eliminado.`);
    }

    function cambiarSubseccionConfig(sub) {
      const secciones = ['perfil', 'apariencia', 'usuarios', 'respaldos'];
      secciones.forEach(s => {
        const panel = document.getElementById(`config-sec-${s}`);
        const pill = document.getElementById(`subpill-${s}`);
        if (panel) panel.style.display = s === sub ? 'block' : 'none';
        if (pill) pill.classList.toggle('active', s === sub);
      });
      if (sub === 'perfil') cargarFormularioPerfilUsuario();
      if (sub === 'apariencia') aplicarPreferenciasUsuario(obtenerUsuarioActivo());
      if (sub === 'usuarios') renderizarTablaUsuariosRegistrados();
    }

    // =========================================================================
    // BITÁCORA DE ACTIVIDAD
    // =========================================================================
    function obtenerBitacoraBD() {
      return JSON.parse(localStorage.getItem(STORAGE_KEY_BITACORA)) || [];
    }

    function registrarBitacora(accion) {
      const usuario = obtenerUsuarioActivo();
      const bitacora = obtenerBitacoraBD();
      bitacora.unshift({
        id: 'ACT-' + Date.now() + '-' + Math.floor(Math.random() * 1000),
        fechaHora: new Date().toLocaleString('es-MX'),
        usuarioNombre: usuario.nombre,
        usuarioUsername: usuario.username,
        usuarioRol: usuario.rol,
        accion
      });
      localStorage.setItem(STORAGE_KEY_BITACORA, JSON.stringify(bitacora.slice(0, 120)));
    }

    function renderizarDashboardBitacora() {
      const cont = document.getElementById('dashboardBitacoraReciente');
      if (!cont) return;
      const bitacora = obtenerBitacoraBD();
      if (bitacora.length === 0) {
        cont.innerHTML = `<div style="text-align: center; color: var(--text-muted); padding: 20px;">Sin movimientos registrados aún.</div>`;
        return;
      }

      cont.innerHTML = bitacora.slice(0, 12).map(item => `
        <div class="activity-item">
          <div><strong>${escaparHTMLCostos(item.accion)}</strong></div>
          <div style="font-size: 0.75rem; color: var(--text-muted);">
            Registró: <strong>${escaparHTMLCostos(item.usuarioNombre)}</strong> (${escaparHTMLCostos(item.usuarioRol)}) · ${escaparHTMLCostos(item.fechaHora)}
          </div>
        </div>
      `).join('');
    }

    // =========================================================================
    // INICIALIZACIÓN Y NAVEGACIÓN DE PESTAÑAS
    // =========================================================================
    function initializeApp() {
      if (obtenerUsuariosBD().length === 0) {
        const usuariosSemilla = [
          {
            nombre: 'Arq. Roberto Mendoza',
            username: 'direccion.ae',
            password: '123',
            rol: 'Dirección General',
            preferences: { theme: 'light', density: 'comfortable', accent: '#610808' }
          },
          {
            nombre: 'Lic. Mariana Cruz',
            username: 'admin.ae',
            password: '123',
            rol: 'Administración',
            preferences: { theme: 'light', density: 'comfortable', accent: '#610808' }
          },
          {
            nombre: 'Ing. Carlos Herrera',
            username: 'fabrica.ae',
            password: '123',
            rol: 'Producción / Fábrica',
            preferences: { theme: 'light', density: 'compact', accent: '#610808' }
          }
        ];
        guardarUsuariosBD(usuariosSemilla);
        if (!localStorage.getItem(STORAGE_KEY_SESION)) {
          localStorage.setItem(STORAGE_KEY_SESION, usuariosSemilla[0].username);
        }
      }

      if (obtenerContratosBD().length === 0) {
        const demoData = [
          {
            iIdContrato: 'AE-2026-001',
            iEstatusContrato: 'Activo',
            iCliente: 'Juan Pérez',
            iConcepto: 'Cocina Integral Moderna',
            iFechaCreacion: '2026-10-15',
            iFechaInstalacion: '2026-11-25',
            iValorTotal: '25000.00',
            iAnticipo: '10000.00',
            iPiezas: '5',
            creadoPor: 'Arq. Roberto Mendoza (Dirección General)'
          },
          {
            iIdContrato: 'CTR-2026-002',
            iEstatusContrato: 'En fabricación',
            iCliente: 'Laura Sánchez',
            iConcepto: 'Vestidor y Closets Residenciales',
            iFechaCreacion: '2026-10-22',
            iFechaInstalacion: '2026-12-05',
            iValorTotal: '42000.00',
            iAnticipo: '21000.00',
            iPiezas: '6',
            creadoPor: 'Lic. Mariana Cruz (Administración)'
          },
          {
            iIdContrato: 'CTR-2026-003',
            iEstatusContrato: 'Activo',
            iCliente: 'Carlos Domínguez',
            iConcepto: 'Cocina con Isla de Cuarzo',
            iFechaCreacion: '2026-11-02',
            iFechaInstalacion: '2026-12-18',
            iValorTotal: '58000.00',
            iAnticipo: '29000.00',
            iPiezas: '8',
            creadoPor: 'Arq. Roberto Mendoza (Dirección General)'
          }
        ];
        localStorage.setItem(STORAGE_KEY_CONTRATOS, JSON.stringify(demoData));
      }

      if (obtenerInventarioBD().length === 0) {
        const demoInv = [
          {
            idContrato: 'AE-2026-001',
            cliente: 'Juan Pérez',
            producto: 'Cocina Integral Moderna',
            pzTotales: 5,
            pzFabricadas: 3,
            fechaFabricacion: '2026-10-20',
            fechaFinalizacion: '2026-11-25',
            estatus: 'En proceso'
          },
          {
            idContrato: 'CTR-2026-002',
            cliente: 'Laura Sánchez',
            producto: 'Vestidor y Closets Residenciales',
            pzTotales: 6,
            pzFabricadas: 2,
            fechaFabricacion: '2026-10-26',
            fechaFinalizacion: '2026-12-05',
            estatus: 'En proceso'
          }
        ];
        localStorage.setItem(STORAGE_KEY_INVENTARIO, JSON.stringify(demoInv));
      }

      if (obtenerGastosBD().length === 0) {
        const demoGastos = [
          {
            fecha: '2026-10-18',
            tipoImputacion: 'contrato',
            idContrato: 'AE-2026-001',
            categoria: 'Herrajes',
            concepto: 'Bisagras cierre lento y correderas ocultas',
            metodoPago: 'Transferencia Bancaria',
            monto: 4200,
            registradoPor: 'Lic. Mariana Cruz (Administración)'
          },
          {
            fecha: '2026-11-04',
            tipoImputacion: 'general',
            idContrato: '',
            categoria: 'Despacho / Taller',
            concepto: 'Energía eléctrica y consumibles de oficina',
            metodoPago: 'Tarjeta de Débito',
            monto: 2850,
            registradoPor: 'Arq. Roberto Mendoza (Dirección General)'
          }
        ];
        localStorage.setItem(STORAGE_KEY_GASTOS, JSON.stringify(demoGastos));
      }

      if (obtenerCostosGuardados().length === 0) {
        const demoCostos = [
          {
            idContrato: 'AE-2026-001',
            cliente: 'Juan Pérez',
            producto: 'Cocina Integral Moderna',
            precioVenta: 25000,
            tableros: 6500,
            herrajes: 3200,
            maquilaArmado: 2100,
            piedras: 0,
            maquilaPiedra: 0,
            chapeo: 1200,
            corte: 900,
            manoObra: 2500,
            gastosExtras: 600,
            costoTotal: 17000,
            utilidad: 8000,
            notas: 'Costo base registrado',
            registradoPor: 'Arq. Roberto Mendoza (Dirección General)'
          }
        ];
        guardarListaCostos(demoCostos);
      }

      if (obtenerBitacoraBD().length === 0) {
        registrarBitacora('Inicializó el sistema con datos de respaldo operativos');
      }

      const usuarioActivo = obtenerUsuarioActivo();
      aplicarPreferenciasUsuario(usuarioActivo);
      actualizarBarraUsuario();
      renderizarTarjetasAccesoRapido();
      renderizarTablaUsuariosRegistrados();
      cargarFormularioPerfilUsuario();

      // Asignar folio consecutivo inicial CTR-2026-004 en el formulario de Contrato
      const inputIdContrato = document.getElementById('iIdContrato');
      if (inputIdContrato && !inputIdContrato.value) {
        inputIdContrato.value = generarNuevoId();
      }
      actualizarEtiquetaProximoFolio();

      const fechaGastoEl = document.getElementById('fechaGasto');
      if (fechaGastoEl && !fechaGastoEl.value) {
        fechaGastoEl.value = new Date().toISOString().split('T')[0];
      }

      cargarTablaContratos();
      renderizarFiltrosGuardados();
      inicializarSelectContratos();
      cargarTablaInventario();
      cargarTablaFabrica();
      mostrarGastos();
      poblarSelectContratosCostos();
      mostrarTablaCostos();
      actualizarVistaPrevia();
      actualizarDashboard();
    }

    function showTab(tabId, event) {
      document.querySelectorAll('.tab-content').forEach(tab => tab.classList.remove('active'));
      document.querySelectorAll('.nav-link').forEach(link => link.classList.remove('active'));

      const targetTab = document.getElementById(tabId);
      if (targetTab) targetTab.classList.add('active');

      if (event && event.currentTarget) {
        event.currentTarget.classList.add('active');
      } else {
        document.querySelectorAll('.nav-link').forEach(link => {
          if (link.getAttribute('onclick')?.includes(`'${tabId}'`)) {
            link.classList.add('active');
          }
        });
      }

      const nav = document.getElementById('sidebarNav');
      if (nav) nav.classList.remove('open');

      const tabLower = tabId.toLowerCase();
      if (tabLower === 'dashboard') {
        actualizarDashboard();
      } else if (tabLower === 'contrato') {
        actualizarEtiquetaProximoFolio();
        const inputId = document.getElementById('iIdContrato');
        const editIdx = document.getElementById('editIndex')?.value;
        if (inputId && (!inputId.value || editIdx === '-1')) {
          inputId.value = generarNuevoId();
        }
        actualizarVistaPrevia();
      } else if (tabLower === 'tiempos de entrega') {
        cargarTablaContratos();
        renderizarFiltrosGuardados();
      } else if (tabLower === 'fabrica') {
        cargarTablaFabrica();
      } else if (tabLower === 'gastos') {
        poblarSelectoresProyectosGastos();
        mostrarGastos();
      } else if (tabLower === 'inventario') {
        inicializarSelectContratos();
        cargarTablaInventario();
      } else if (tabLower === 'costos') {
        actualizarSelectoresContratosCostos();
        renderizarTablaCostos();
      } else if (tabLower === 'usuario') {
        actualizarBarraUsuario();
        renderizarTarjetasAccesoRapido();
      } else if (tabLower === 'configuracion') {
        cargarFormularioPerfilUsuario();
        renderizarTablaUsuariosRegistrados();
      }
    }

    // =========================================================================
    // FOLIO CONSECUTIVO AUTOMÁTICO CTR-2026-004, ETC.
    // =========================================================================
    function generarNuevoId() {
      const contratos = obtenerContratosBD();
      const anio = new Date().getFullYear();
      let maxNum = 3; // Semilla inicial tiene 3 contratos -> el siguiente es 004

      contratos.forEach(c => {
        const rawId = String(c.iIdContrato || '').trim();
        const match = /(\d+)$/.exec(rawId);
        if (match) {
          const n = parseInt(match[1], 10);
          if (!Number.isNaN(n) && n > maxNum) {
            maxNum = n;
          }
        }
      });

      return `CTR-${anio}-${String(maxNum + 1).padStart(3, '0')}`;
    }

    function actualizarEtiquetaProximoFolio() {
      const badge = document.getElementById('badgeProximoFolioCTR');
      if (badge) {
        badge.textContent = `Próximo folio consecutivo: ${generarNuevoId()}`;
      }
    }

    function asignarFolioConsecutivoAutomatico() {
      const el = document.getElementById('iIdContrato');
      if (el) {
        el.value = generarNuevoId();
        actualizarVistaPrevia();
      }
    }

    function limpiarFormularioContrato() {
      const form = document.getElementById('formContratoDatos');
      if (form) form.reset();
      document.getElementById('editIndex').value = '-1';
      document.getElementById('iEstatusContrato').value = 'Activo';
      document.getElementById('iIdContrato').value = generarNuevoId();
      actualizarEtiquetaProximoFolio();
      actualizarVistaPrevia();
    }

    // =========================================================================
    // VISTA PREVIA DE RECIBO, CONDICIONES Y ORDEN DE TRABAJO
    // =========================================================================
    function actualizarVistaPrevia() {
      const val = (id) => document.getElementById(id) ? document.getElementById(id).value || '---' : '---';

      const idContrato = val('iIdContrato');
      const cliente = val('iCliente');
      const anticipo = val('iAnticipo');
      const concepto = val('iConcepto');
      const valorTotal = val('iValorTotal');
      const abono1 = val('iAbono1');
      const abono2 = val('iAbono2');
      const abono3 = val('iAbono3');
      const fechaInst = val('iFechaInstalacion');
      const telefonos = val('iTelefonos');
      const domicilio = val('iDomicilio');
      const referencia = val('iReferencia');
      const observaciones = val('iObservaciones');

      const cuerpos = val('iColorCuerpos');
      const ptaColor = val('iColorPuertas');
      const ptaMat = val('iMaterialPuertas');
      const ptasCristal = val('iPtasCristal');
      const beta = val('iPosicionBeta');
      const jaladeras = val('iJaladeras');
      const corredera = val('iCorredera');
      const vistas = val('iVistas');
      const bisagra = val('iBisagra');
      const alacenas = val('iAlacenasCargador');
      const matCub = val('iMaterialCubierta');
      const narizCub = val('iNarizCubierta');
      const colCub = val('iColorCubierta');
      const medidaDef = val('iMedidaDefinitiva');
      const zoclo = val('iZoclo');
      const varios = val('iVarios');

      ['vIdDisplay', 'vIdDisplay2', 'otIdDisplay'].forEach(id => {
        const el = document.getElementById(id);
        if (el) el.innerText = idContrato;
      });

      const elFechaHoy = document.getElementById('vFechaHoy');
      if (elFechaHoy) elFechaHoy.innerText = new Date().toLocaleDateString('es-MX');

      const asignarTexto = (id, txt) => {
        const el = document.getElementById(id);
        if (el) el.innerText = txt;
      };

      asignarTexto('vCliente', cliente);
      asignarTexto('vAnticipo', anticipo);
      asignarTexto('vConcepto', concepto);
      asignarTexto('vValorTotal', valorTotal);
      asignarTexto('vAbono1', abono1);
      asignarTexto('vAbono2', abono2);
      asignarTexto('vAbono3', abono3);
      asignarTexto('vFechaInstalacion', fechaInst);
      asignarTexto('vTelefonos', telefonos);
      asignarTexto('vDomicilio', domicilio);
      asignarTexto('vReferencia', referencia);
      asignarTexto('vFirmaCliente', cliente);

      asignarTexto('vColorCuerpos', cuerpos);
      asignarTexto('vColorPuertas', ptaColor);
      asignarTexto('vMaterialPuertas', ptaMat);
      asignarTexto('vPtasCristal', ptasCristal);
      asignarTexto('vPosicionBeta', beta);
      asignarTexto('vJaladeras', jaladeras);
      asignarTexto('vCorredera', corredera);
      asignarTexto('vVistas', vistas);
      asignarTexto('vBisagra', bisagra);
      asignarTexto('vAlacenasCargador', alacenas);
      asignarTexto('vMaterialCubierta', matCub);
      asignarTexto('vNarizCubierta', narizCub);
      asignarTexto('vColorCubierta', colCub);
      asignarTexto('vMedidaDefinitiva', medidaDef);
      asignarTexto('vZoclo', zoclo);
      asignarTexto('vVarios', varios);
      asignarTexto('vObservaciones', observaciones);

      asignarTexto('otFechaInstalacion', fechaInst);
      asignarTexto('otConcepto', concepto);
      asignarTexto('otCliente', cliente);
      asignarTexto('otDomicilio', domicilio);
      asignarTexto('otTelefonos', telefonos);
      asignarTexto('otReferencia', referencia);
      asignarTexto('otObservaciones', observaciones);
      asignarTexto('otColorCuerpos', cuerpos);
      asignarTexto('otColorPuertas', ptaColor);
      asignarTexto('otMaterialPuertas', ptaMat);
      asignarTexto('otPtasCristal', ptasCristal);
      asignarTexto('otPosicionBeta', beta);
      asignarTexto('otJaladeras', jaladeras);
      asignarTexto('otCorredera', corredera);
      asignarTexto('otVistas', vistas);
      asignarTexto('otBisagra', bisagra);
      asignarTexto('otAlacenasCargador', alacenas);
      asignarTexto('otMaterialCubierta', matCub);
      asignarTexto('otNarizCubierta', narizCub);
      asignarTexto('otColorCubierta', colCub);
      asignarTexto('otMedidaDefinitiva', medidaDef);
      asignarTexto('otZoclo', zoclo);
      asignarTexto('otVarios', varios);
    }

    function imprimirSeccion(idElemento) {
      document.querySelectorAll('.contrato-container').forEach(el => el.classList.remove('print-active'));
      if (idElemento === 'grupoRecibo') {
        const r1 = document.getElementById('areaRecibo');
        const r2 = document.getElementById('areaReciboPag2');
        if (r1) r1.classList.add('print-active');
        if (r2) r2.classList.add('print-active');
      } else {
        const el = document.getElementById(idElemento);
        if (el) el.classList.add('print-active');
      }
      window.print();
    }

    // =========================================================================
    // GESTIÓN DE CONTRATOS, ESTATUS RÁPIDO, FILTROS Y EXPORTACIÓN
    // =========================================================================
    function obtenerContratosBD() {
      return JSON.parse(localStorage.getItem(STORAGE_KEY_CONTRATOS)) || [];
    }

    function guardarContrato() {
      const editIndex = parseInt(document.getElementById('editIndex').value || '-1', 10);
      const usuario = obtenerUsuarioActivo();
      const etiquetaUsuario = `${usuario.nombre} (${usuario.rol})`;

      const idsInputs = [
        'iIdContrato', 'iEstatusContrato', 'iCliente', 'iAnticipo', 'iConcepto', 'iPiezas',
        'iValorTotal', 'iAbono1', 'iAbono2', 'iAbono3', 'iFechaInstalacion', 'iTelefonos',
        'iDomicilio', 'iReferencia', 'iObservaciones', 'iColorCuerpos', 'iColorPuertas',
        'iMaterialPuertas', 'iPtasCristal', 'iPosicionBeta', 'iJaladeras', 'iCorredera',
        'iVistas', 'iBisagra', 'iAlacenasCargador', 'iMaterialCubierta', 'iNarizCubierta',
        'iColorCubierta', 'iMedidaDefinitiva', 'iZoclo', 'iVarios'
      ];

      const contratoData = {};
      idsInputs.forEach(id => {
        const el = document.getElementById(id);
        contratoData[id] = el ? el.value : '';
      });

      if (!contratoData.iEstatusContrato) {
        contratoData.iEstatusContrato = 'Activo';
      }

      const contratos = obtenerContratosBD();

      if (!Number.isNaN(editIndex) && editIndex >= 0 && editIndex < contratos.length) {
        const anterior = contratos[editIndex];
        contratoData.iFechaCreacion = anterior.iFechaCreacion || new Date().toISOString().split('T')[0];
        contratoData.creadoPor = anterior.creadoPor || etiquetaUsuario;
        contratoData.actualizadoPor = etiquetaUsuario;
        contratos[editIndex] = contratoData;
        document.getElementById('editIndex').value = '-1';
        registrarBitacora(`Actualizó el contrato ${contratoData.iIdContrato}`);
        mostrarToast(`Contrato ${contratoData.iIdContrato} actualizado.`);
      } else {
        if (!contratoData.iIdContrato || !contratoData.iIdContrato.trim()) {
          contratoData.iIdContrato = generarNuevoId();
        }
        contratoData.iFechaCreacion = new Date().toISOString().split('T')[0];
        contratoData.creadoPor = etiquetaUsuario;
        contratoData.actualizadoPor = etiquetaUsuario;
        contratos.push(contratoData);

        const inventario = obtenerInventarioBD();
        if (!inventario.some(inv => inv.idContrato === contratoData.iIdContrato)) {
          inventario.push({
            idContrato: contratoData.iIdContrato,
            cliente: contratoData.iCliente || 'Sin cliente',
            producto: contratoData.iConcepto || 'Sin producto',
            pzTotales: parseInt(contratoData.iPiezas || 0, 10) || 0,
            pzFabricadas: 0,
            fechaFabricacion: contratoData.iFechaCreacion,
            fechaFinalizacion: contratoData.iFechaInstalacion || '',
            estatus: 'Pendiente'
          });
          localStorage.setItem(STORAGE_KEY_INVENTARIO, JSON.stringify(inventario));
        }

        registrarBitacora(`Registró el contrato ${contratoData.iIdContrato} (${contratoData.iCliente || 'Cliente'})`);
        mostrarToast(`Contrato ${contratoData.iIdContrato} guardado exitosamente.`);
      }

      localStorage.setItem(STORAGE_KEY_CONTRATOS, JSON.stringify(contratos));

      cargarTablaContratos();
      cargarTablaFabrica();
      cargarTablaInventario();
      inicializarSelectContratos();
      poblarSelectContratosCostos();
      poblarSelectoresProyectosGastos();
      actualizarEtiquetaProximoFolio();
      actualizarDashboard();

      document.getElementById('formContratoDatos').reset();
      document.getElementById('editIndex').value = '-1';
      document.getElementById('iEstatusContrato').value = 'Activo';
      document.getElementById('iIdContrato').value = generarNuevoId();
      actualizarVistaPrevia();
    }

    function cambiarEstatusRapidoContrato(index, nuevoEstatus) {
      const contratos = obtenerContratosBD();
      if (!contratos[index]) return;
      const usuario = obtenerUsuarioActivo();
      contratos[index].iEstatusContrato = nuevoEstatus;
      contratos[index].actualizadoPor = `${usuario.nombre} (${usuario.rol})`;
      localStorage.setItem(STORAGE_KEY_CONTRATOS, JSON.stringify(contratos));
      registrarBitacora(`Cambió estatus de ${contratos[index].iIdContrato} a "${nuevoEstatus}"`);
      filtrarTabla();
      actualizarDashboard();
      mostrarToast(`Estatus de ${contratos[index].iIdContrato}: ${nuevoEstatus}`);
    }

    function cargarTablaContratos(datos = null) {
      const todos = obtenerContratosBD();
      const contratos = datos || todos;
      const tbody = document.querySelector('#tablaContratosBD tbody');
      if (!tbody) return;
      tbody.innerHTML = '';

      if (contratos.length === 0) {
        tbody.innerHTML = `<tr><td colspan="11" style="text-align: center; color: var(--text-muted); padding: 14px;">No se encontraron registros.</td></tr>`;
        return;
      }

      const estatusOpciones = ['Activo', 'En fabricación', 'Instalado', 'Cerrado'];

      contratos.forEach(c => {
        const realIndex = todos.findIndex(item => item.iIdContrato === c.iIdContrato && item.iCliente === c.iCliente);
        const idxSafe = realIndex >= 0 ? realIndex : 0;

        const idContrato = c.iIdContrato || '---';
        const cliente = c.iCliente || 'Sin nombre';
        const producto = c.iConcepto || 'Sin concepto';
        const pz = c.iPiezas || c.ipz || c.iPz || '0';
        const fechaCreacion = c.iFechaCreacion || '---';
        const estatusActual = c.iEstatusContrato || 'Activo';
        const precioVenta = limpiarNumero(c.iValorTotal);
        const anticipo = limpiarNumero(c.iAnticipo);
        const restante = precioVenta - anticipo;
        const trazabilidad = c.creadoPor || 'Dirección General';

        const selectHtml = `
          <select onchange="cambiarEstatusRapidoContrato(${idxSafe}, this.value)" style="padding: 4px 8px; font-size: 0.78rem; border-radius: 6px;">
            ${estatusOpciones.map(op => `<option value="${op}" ${estatusActual === op ? 'selected' : ''}>${op}</option>`).join('')}
          </select>
        `;

        tbody.innerHTML += `
          <tr>
            <td><b>${escaparHTMLCostos(idContrato)}</b></td>
            <td><b>${escaparHTMLCostos(cliente)}</b></td>
            <td>${escaparHTMLCostos(producto)}</td>
            <td style="text-align: center;"><b>${escaparHTMLCostos(pz)}</b></td>
            <td>${escaparHTMLCostos(fechaCreacion)}</td>
            <td>${selectHtml}</td>
            <td>${formatoMoneda(precioVenta)}</td>
            <td>${formatoMoneda(anticipo)}</td>
            <td><b>${formatoMoneda(restante)}</b></td>
            <td style="font-size: 0.76rem; color: var(--text-muted);">${escaparHTMLCostos(trazabilidad)}</td>
            <td style="text-align: center; white-space: nowrap;">
              <button type="button" class="btn btn-warning" style="padding: 5px 10px; font-size: 0.75rem; margin-right: 4px;" onclick="editarContratoBD(${idxSafe})">Editar</button>
              <button type="button" class="btn btn-danger" style="padding: 5px 10px; font-size: 0.75rem;" onclick="eliminarContratoBD(${idxSafe})">Eliminar</button>
            </td>
          </tr>
        `;
      });
    }

    function filtrarTabla() {
      const filtroId = (document.getElementById('filtroId')?.value || '').toLowerCase();
      const filtroNombre = (document.getElementById('filtroNombre')?.value || '').toLowerCase();
      const filtroEstatus = document.getElementById('filtroEstatusContrato')?.value || '';
      const filtroFechaIni = document.getElementById('filtroFechaIni')?.value || '';
      const filtroFechaFin = document.getElementById('filtroFechaFin')?.value || '';

      const contratos = obtenerContratosBD();
      const filtrados = contratos.filter(c => {
        const matchId = !filtroId ||
          (c.iIdContrato || '').toLowerCase().includes(filtroId) ||
          (c.iConcepto || '').toLowerCase().includes(filtroId);
        const matchNombre = !filtroNombre || (c.iCliente || '').toLowerCase().includes(filtroNombre);
        const matchEstatus = !filtroEstatus || (c.iEstatusContrato || 'Activo') === filtroEstatus;

        let matchFecha = true;
        const fechaInst = c.iFechaInstalacion || c.iFechaCreacion || '';
        if (filtroFechaIni && fechaInst && fechaInst < filtroFechaIni) matchFecha = false;
        if (filtroFechaFin && fechaInst && fechaInst > filtroFechaFin) matchFecha = false;

        return matchId && matchNombre && matchEstatus && matchFecha;
      });

      cargarTablaContratos(filtrados);
    }

    function limpiarFiltros() {
      const ids = ['filtroId', 'filtroNombre', 'filtroEstatusContrato', 'filtroFechaIni', 'filtroFechaFin'];
      ids.forEach(id => {
        const el = document.getElementById(id);
        if (el) el.value = '';
      });
      cargarTablaContratos();
    }

    function guardarFiltroActual() {
      const nombreFiltro = prompt('Nombre para guardar este filtro (ej. Contratos Activos):');
      if (!nombreFiltro || !nombreFiltro.trim()) return;

      const filtros = JSON.parse(localStorage.getItem(STORAGE_KEY_FILTROS)) || [];
      filtros.push({
        nombre: nombreFiltro.trim(),
        id: document.getElementById('filtroId')?.value || '',
        cliente: document.getElementById('filtroNombre')?.value || '',
        estatus: document.getElementById('filtroEstatusContrato')?.value || '',
        fechaIni: document.getElementById('filtroFechaIni')?.value || '',
        fechaFin: document.getElementById('filtroFechaFin')?.value || ''
      });
      localStorage.setItem(STORAGE_KEY_FILTROS, JSON.stringify(filtros));
      renderizarFiltrosGuardados();
      mostrarToast('Filtro guardado.');
    }

    function renderizarFiltrosGuardados() {
      const cont = document.getElementById('contenedorFiltrosGuardados');
      const listaEl = document.getElementById('listaFiltrosGuardados');
      if (!cont || !listaEl) return;

      const filtros = JSON.parse(localStorage.getItem(STORAGE_KEY_FILTROS)) || [];
      if (filtros.length === 0) {
        cont.style.display = 'none';
        return;
      }

      cont.style.display = 'block';
      listaEl.innerHTML = filtros.map((f, idx) => `
        <span style="display: inline-flex; align-items: center; gap: 6px; background: var(--bg-card); border: 1px solid var(--border-input); padding: 4px 10px; border-radius: 6px; font-size: 0.78rem;">
          <a href="javascript:void(0)" onclick="aplicarFiltroGuardado(${idx})" style="color: var(--accent-color); font-weight: 700; text-decoration: none;">${escaparHTMLCostos(f.nombre)}</a>
          <a href="javascript:void(0)" onclick="eliminarFiltroGuardado(${idx})" style="color: #dc3545; text-decoration: none; font-weight: bold;">×</a>
        </span>
      `).join('');
    }

    function aplicarFiltroGuardado(idx) {
      const filtros = JSON.parse(localStorage.getItem(STORAGE_KEY_FILTROS)) || [];
      const f = filtros[idx];
      if (!f) return;
      document.getElementById('filtroId').value = f.id || '';
      document.getElementById('filtroNombre').value = f.cliente || '';
      document.getElementById('filtroEstatusContrato').value = f.estatus || '';
      document.getElementById('filtroFechaIni').value = f.fechaIni || '';
      document.getElementById('filtroFechaFin').value = f.fechaFin || '';
      filtrarTabla();
    }

    function eliminarFiltroGuardado(idx) {
      const filtros = JSON.parse(localStorage.getItem(STORAGE_KEY_FILTROS)) || [];
      filtros.splice(idx, 1);
      localStorage.setItem(STORAGE_KEY_FILTROS, JSON.stringify(filtros));
      renderizarFiltrosGuardados();
    }

    function exportarTablaExcel() {
      const tabla = document.getElementById('tablaContratosBD');
      if (!tabla) return;
      const filas = tabla.querySelectorAll('tr');
      const csv = [];

      filas.forEach((fila, rowIndex) => {
        if (fila.style.display === 'none') return;
        const celdas = fila.querySelectorAll('th, td');
        const filaDatos = [];
        for (let i = 0; i < celdas.length - 1; i++) {
          let texto = '';
          const sel = celdas[i].querySelector('select');
          if (rowIndex > 0 && sel) {
            texto = sel.value;
          } else {
            texto = celdas[i].innerText.replace(/(\r\n|\n|\r)/gm, ' ').trim();
          }
          texto = texto.replace(/"/g, '""');
          filaDatos.push(`"${texto}"`);
        }
        csv.push(filaDatos.join(','));
      });

      if (csv.length <= 1) {
        mostrarToast('No hay registros visibles para exportar.');
        return;
      }

      const csvContenido = '\uFEFF' + csv.join('\n');
      const blob = new Blob([csvContenido], { type: 'text/csv;charset=utf-8;' });
      const url = URL.createObjectURL(blob);
      const fechaHoy = new Date().toISOString().slice(0, 10);
      const enlace = document.createElement('a');
      enlace.href = url;
      enlace.download = `Tiempos_Entrega_${fechaHoy}.csv`;
      document.body.appendChild(enlace);
      enlace.click();
      document.body.removeChild(enlace);
      URL.revokeObjectURL(url);
      registrarBitacora('Exportó tabla de contratos a CSV');
    }

    function editarContratoBD(index) {
      const contratos = obtenerContratosBD();
      const c = contratos[index];
      if (!c) return;

      for (const key in c) {
        if (document.getElementById(key)) {
          document.getElementById(key).value = c[key];
        }
      }
      if (!c.iEstatusContrato && document.getElementById('iEstatusContrato')) {
        document.getElementById('iEstatusContrato').value = 'Activo';
      }

      document.getElementById('editIndex').value = index;
      actualizarVistaPrevia();
      showTab('contrato', { currentTarget: document.querySelector('.nav-menu .nav-item:nth-child(2) .nav-link') });
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    function eliminarContratoBD(index) {
      const contratos = obtenerContratosBD();
      const target = contratos[index];
      if (!target) return;
      contratos.splice(index, 1);
      localStorage.setItem(STORAGE_KEY_CONTRATOS, JSON.stringify(contratos));
      registrarBitacora(`Eliminó el contrato ${target.iIdContrato || ''}`);
      filtrarTabla();
      cargarTablaFabrica();
      actualizarDashboard();
      mostrarToast('Contrato eliminado.');
    }

    // =========================================================================
    // INVENTARIO, PRODUCCIÓN Y FÁBRICA
    // =========================================================================
    function obtenerInventarioBD() {
      return JSON.parse(localStorage.getItem(STORAGE_KEY_INVENTARIO)) || [];
    }

    function inicializarSelectContratos() {
      const select = document.getElementById('invSelectContrato');
      if (!select) return;
      const contratos = obtenerContratosBD();
      select.innerHTML = '<option value="">-- Seleccione un contrato --</option>';
      contratos.forEach(c => {
        const id = c.iIdContrato || 'S/N';
        const cliente = c.iCliente || 'Sin cliente';
        const producto = c.iConcepto || 'Sin producto';
        select.innerHTML += `<option value="${escaparHTMLCostos(id)}">${escaparHTMLCostos(id)} - ${escaparHTMLCostos(cliente)} (${escaparHTMLCostos(producto)})</option>`;
      });
    }

    function cargarDatosContratoSeleccionado() {
      const idSel = document.getElementById('invSelectContrato')?.value;
      if (!idSel) return;
      const inv = obtenerInventarioBD().find(i => i.idContrato === idSel);
      const ctr = obtenerContratosBD().find(c => c.iIdContrato === idSel);
      if (inv) {
        document.getElementById('invPiezasFabricadas').value = inv.pzFabricadas || 0;
        if (inv.fechaFabricacion) document.getElementById('invFechaFabricacion').value = inv.fechaFabricacion;
        if (inv.fechaFinalizacion) document.getElementById('invFechaFinalizacion').value = inv.fechaFinalizacion;
        if (inv.estatus) document.getElementById('invEstatus').value = inv.estatus;
      } else if (ctr && ctr.iFechaInstalacion) {
        document.getElementById('invFechaFinalizacion').value = ctr.iFechaInstalacion;
      }
    }

    function guardarAvanceInventario(event) {
      event.preventDefault();
      const editIdx = parseInt(document.getElementById('invEditIndex').value || '-1', 10);
      const idContrato = document.getElementById('invSelectContrato').value;
      const pzFab = parseInt(document.getElementById('invPiezasFabricadas').value || '0', 10);
      const fechaFab = document.getElementById('invFechaFabricacion').value;
      const fechaFin = document.getElementById('invFechaFinalizacion').value;
      const estatus = document.getElementById('invEstatus').value;

      const contratos = obtenerContratosBD();
      const ctr = contratos.find(c => c.iIdContrato === idContrato);
      const inventario = obtenerInventarioBD();

      const pzTotales = ctr
        ? (parseInt(ctr.iPiezas || 0, 10) || 0)
        : (inventario.find(i => i.idContrato === idContrato)?.pzTotales || pzFab);

      const registro = {
        idContrato,
        cliente: ctr ? (ctr.iCliente || 'Sin cliente') : (inventario[editIdx]?.cliente || 'Sin cliente'),
        producto: ctr ? (ctr.iConcepto || 'Sin producto') : (inventario[editIdx]?.producto || 'Sin producto'),
        pzTotales,
        pzFabricadas: pzFab,
        fechaFabricacion: fechaFab,
        fechaFinalizacion: fechaFin,
        estatus
      };

      const existingIdx = inventario.findIndex(i => i.idContrato === idContrato);
      if (editIdx >= 0 && editIdx < inventario.length) {
        inventario[editIdx] = registro;
      } else if (existingIdx >= 0) {
        inventario[existingIdx] = registro;
      } else {
        inventario.push(registro);
      }

      localStorage.setItem(STORAGE_KEY_INVENTARIO, JSON.stringify(inventario));
      registrarBitacora(`Actualizó avance de fábrica en ${idContrato}: ${pzFab}/${pzTotales} pz (${estatus})`);
      resetFormularioInventario();
      cargarTablaInventario();
      cargarTablaFabrica();
      mostrarToast('Avance de producción guardado.');
    }

    function resetFormularioInventario() {
      const form = document.getElementById('formInventario');
      if (form) form.reset();
      document.getElementById('invEditIndex').value = '-1';
    }

    function editarInventario(index) {
      const inventario = obtenerInventarioBD();
      const item = inventario[index];
      if (!item) return;
      document.getElementById('invEditIndex').value = index;
      document.getElementById('invSelectContrato').value = item.idContrato;
      document.getElementById('invPiezasFabricadas').value = item.pzFabricadas;
      document.getElementById('invFechaFabricacion').value = item.fechaFabricacion || '';
      document.getElementById('invFechaFinalizacion').value = item.fechaFinalizacion || '';
      document.getElementById('invEstatus').value = item.estatus || 'Pendiente';
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    function eliminarInventario(index) {
      const inventario = obtenerInventarioBD();
      const removed = inventario[index];
      if (!removed) return;
      inventario.splice(index, 1);
      localStorage.setItem(STORAGE_KEY_INVENTARIO, JSON.stringify(inventario));
      registrarBitacora(`Eliminó registro de inventario para ${removed.idContrato}`);
      cargarTablaInventario();
      cargarTablaFabrica();
      mostrarToast('Registro de inventario eliminado.');
    }

    function filtrarInventario() {
      const idQ = (document.getElementById('filtroInvId')?.value || '').toLowerCase();
      const estQ = document.getElementById('filtroInvEstatus')?.value || '';
      const fIni = document.getElementById('filtroInvFechaIni')?.value || '';
      const fFin = document.getElementById('filtroInvFechaFin')?.value || '';

      const filtrados = obtenerInventarioBD().filter(item => {
        const mId = !idQ || (item.idContrato || '').toLowerCase().includes(idQ) || (item.cliente || '').toLowerCase().includes(idQ);
        const mEst = !estQ || item.estatus === estQ;
        const fFab = item.fechaFabricacion || '';
        const mIni = !fIni || !fFab || fFab >= fIni;
        const mFin = !fFin || !fFab || fFab <= fFin;
        return mId && mEst && mIni && mFin;
      });
      cargarTablaInventario(filtrados);
    }

    function limpiarFiltrosInventario() {
      ['filtroInvId', 'filtroInvEstatus', 'filtroInvFechaIni', 'filtroInvFechaFin'].forEach(id => {
        const el = document.getElementById(id);
        if (el) el.value = '';
      });
      cargarTablaInventario();
    }

    function cargarTablaInventario(datos = null) {
      const inventario = datos || obtenerInventarioBD();
      const tbody = document.querySelector('#tablaInventarioBD tbody');
      if (!tbody) return;
      tbody.innerHTML = '';

      if (inventario.length === 0) {
        tbody.innerHTML = `<tr><td colspan="9" style="text-align: center; color: var(--text-muted); padding: 14px;">No hay registros de producción en el inventario.</td></tr>`;
        return;
      }

      inventario.forEach((item, index) => {
        let badgeColor = 'background: #ffc107; color: #111827;';
        if (item.estatus === 'En proceso') badgeColor = 'background: #17a2b8; color: #fff;';
        if (item.estatus === 'Finalizado') badgeColor = 'background: #28a745; color: #fff;';

        tbody.innerHTML += `
          <tr>
            <td><b>${escaparHTMLCostos(item.idContrato)}</b></td>
            <td>${escaparHTMLCostos(item.cliente)}</td>
            <td>${escaparHTMLCostos(item.producto)}</td>
            <td style="text-align: center;">${item.pzTotales}</td>
            <td style="text-align: center;"><b>${item.pzFabricadas}</b></td>
            <td>${escaparHTMLCostos(item.fechaFabricacion || '---')}</td>
            <td>${escaparHTMLCostos(item.fechaFinalizacion || '---')}</td>
            <td style="text-align: center;"><span class="status-pill" style="${badgeColor}">${escaparHTMLCostos(item.estatus)}</span></td>
            <td style="text-align: center; white-space: nowrap;">
              <button type="button" class="btn btn-warning" style="padding: 4px 8px; font-size: 0.72rem;" onclick="editarInventario(${index})">Editar</button>
              <button type="button" class="btn btn-danger" style="padding: 4px 8px; font-size: 0.72rem;" onclick="eliminarInventario(${index})">Eliminar</button>
            </td>
          </tr>
        `;
      });
    }

    function cargarTablaFabrica(datosFiltrados = null) {
      const contratos = datosFiltrados || obtenerContratosBD();
      const inventario = obtenerInventarioBD();
      const tbody = document.querySelector('#tablaFabricasBD tbody');
      if (!tbody) return;
      tbody.innerHTML = '';

      if (contratos.length === 0) {
        tbody.innerHTML = `<tr><td colspan="10" style="text-align: center; color: var(--text-muted); padding: 14px;">No hay contratos registrados para mostrar en Fábrica.</td></tr>`;
        return;
      }

      contratos.forEach(c => {
        const idContrato = c.iIdContrato || '';
        const cliente = c.iCliente || 'Sin cliente';
        const concepto = c.iConcepto || 'Sin concepto';
        const fechaContrato = c.iFechaCreacion || c.iFechaInstalacion || '---';
        const pzTotales = parseInt(c.iPiezas || c.ipz || c.iPz || 0, 10) || 0;

        const invMatch = inventario.find(i => i.idContrato === idContrato);
        const pzFabricadas = invMatch ? (parseInt(invMatch.pzFabricadas || 0, 10) || 0) : 0;
        const pzFaltantes = Math.max(0, pzTotales - pzFabricadas);

        const precioVenta = limpiarNumero(c.iValorTotal);
        const anticipo = limpiarNumero(c.iAnticipo);
        const saldoRestante = precioVenta - anticipo;

        tbody.innerHTML += `
          <tr>
            <td><b>${escaparHTMLCostos(idContrato)}</b></td>
            <td>${escaparHTMLCostos(cliente)}</td>
            <td>${escaparHTMLCostos(concepto)}</td>
            <td>${escaparHTMLCostos(fechaContrato)}</td>
            <td style="text-align: center;"><b>${pzTotales}</b></td>
            <td style="text-align: center; color: #28a745; font-weight: bold;">${pzFabricadas}</td>
            <td style="text-align: center; color: #dc3545; font-weight: bold;">${pzFaltantes}</td>
            <td>${formatoMoneda(precioVenta)}</td>
            <td>${formatoMoneda(anticipo)}</td>
            <td style="font-weight: bold; color: ${saldoRestante > 0 ? '#dc3545' : '#28a745'};">${formatoMoneda(saldoRestante)}</td>
          </tr>
        `;
      });
    }

    function filtrarTablaFabricas() {
      const mes = document.getElementById('filtroFabricaMes')?.value || '';
      const fechaExacta = document.getElementById('filtroFabricaFecha')?.value || '';
      const filtrados = obtenerContratosBD().filter(c => {
        const f = c.iFechaCreacion || c.iFechaInstalacion || '';
        const mMes = !mes || f.startsWith(mes);
        const mFecha = !fechaExacta || f === fechaExacta;
        return mMes && mFecha;
      });
      cargarTablaFabrica(filtrados);
    }

    function limpiarFiltrosFabricas() {
      const m = document.getElementById('filtroFabricaMes');
      const f = document.getElementById('filtroFabricaFecha');
      if (m) m.value = '';
      if (f) f.value = '';
      cargarTablaFabrica();
    }

    // =========================================================================
    // MÓDULO DE GASTOS DE OBRA Y DESPACHO
    // =========================================================================
    function obtenerGastosBD() {
      return JSON.parse(localStorage.getItem(STORAGE_KEY_GASTOS)) || [];
    }

    function toggleSelectorContratoGasto() {
      const tipo = document.getElementById('tipoImputacionGasto')?.value || 'contrato';
      const wrap = document.getElementById('wrapperContratoGasto');
      if (wrap) wrap.style.display = tipo === 'contrato' ? 'flex' : 'none';
    }

    function poblarSelectoresProyectosGastos() {
      const contratos = obtenerContratosBD();
      const selForm = document.getElementById('contratoGasto');
      const selFiltro = document.getElementById('filtroProyectoGasto');

      if (selForm) {
        const prev = selForm.value;
        selForm.innerHTML = '<option value="">-- Seleccione contrato --</option>';
        contratos.forEach(c => {
          const id = c.iIdContrato || '';
          selForm.innerHTML += `<option value="${escaparHTMLCostos(id)}">${escaparHTMLCostos(id)} - ${escaparHTMLCostos(c.iCliente || '')} (${escaparHTMLCostos(c.iConcepto || '')})</option>`;
        });
        if (prev) selForm.value = prev;
      }

      if (selFiltro) {
        const prevF = selFiltro.value;
        selFiltro.innerHTML = `
          <option value="TODOS">Todos (Contratos y Despacho)</option>
          <option value="GENERAL">Gasto General del Despacho</option>
        `;
        contratos.forEach(c => {
          const id = c.iIdContrato || '';
          selFiltro.innerHTML += `<option value="${escaparHTMLCostos(id)}">${escaparHTMLCostos(id)} - ${escaparHTMLCostos(c.iCliente || '')}</option>`;
        });
        if (prevF) selFiltro.value = prevF;
      }
    }

    function guardarGasto(event) {
      event.preventDefault();
      const editIdxRaw = document.getElementById('gastoEditIndex').value;
      const editIdx = editIdxRaw !== '' ? parseInt(editIdxRaw, 10) : -1;
      const usuario = obtenerUsuarioActivo();
      const etiquetaUsuario = `${usuario.nombre} (${usuario.rol})`;

      const fecha = document.getElementById('fechaGasto').value;
      const tipoImputacion = document.getElementById('tipoImputacionGasto').value;
      const idContrato = tipoImputacion === 'contrato' ? (document.getElementById('contratoGasto').value || '') : '';
      const categoria = document.getElementById('conceptoGasto').value.trim();
      const concepto = document.getElementById('DescripcionGasto').value.trim();
      const metodoPago = document.getElementById('metodoPagoGasto').value;
      const monto = limpiarNumero(document.getElementById('montoGasto').value);

      if (tipoImputacion === 'contrato' && !idContrato) {
        mostrarToast('Seleccione un contrato o cambie a Gasto General del Despacho.');
        return;
      }

      const gastos = obtenerGastosBD();
      const registro = {
        fecha,
        tipoImputacion,
        idContrato,
        categoria,
        concepto,
        metodoPago,
        monto,
        registradoPor: etiquetaUsuario
      };

      if (editIdx >= 0 && editIdx < gastos.length) {
        gastos[editIdx] = registro;
        registrarBitacora(`Editó gasto de ${formatoMoneda(monto)} (${concepto})`);
        mostrarToast('Gasto actualizado.');
      } else {
        gastos.push(registro);
        const destinoTxt = tipoImputacion === 'contrato' ? `contrato ${idContrato}` : 'gasto general del despacho';
        registrarBitacora(`Registró gasto en ${destinoTxt} por ${formatoMoneda(monto)} (${concepto})`);
        mostrarToast('Gasto registrado.');
      }

      localStorage.setItem(STORAGE_KEY_GASTOS, JSON.stringify(gastos));
      resetearFormGasto();
      mostrarGastos();
      actualizarDashboard();
    }

    function editarGasto(index) {
      const gastos = obtenerGastosBD();
      const g = gastos[index];
      if (!g) return;
      document.getElementById('gastoEditIndex').value = index;
      document.getElementById('fechaGasto').value = g.fecha || '';
      document.getElementById('tipoImputacionGasto').value = g.tipoImputacion || (g.idContrato ? 'contrato' : 'general');
      toggleSelectorContratoGasto();
      if (document.getElementById('contratoGasto')) {
        document.getElementById('contratoGasto').value = g.idContrato || '';
      }
      document.getElementById('conceptoGasto').value = g.categoria || '';
      document.getElementById('DescripcionGasto').value = g.concepto || '';
      document.getElementById('metodoPagoGasto').value = g.metodoPago || '';
      document.getElementById('montoGasto').value = g.monto || 0;
      document.getElementById('tituloCardGasto').textContent = 'Editar Gasto Registrado';
      document.getElementById('btnGuardarGasto').textContent = 'Guardar Cambios';
      document.getElementById('btnCancelarEdicion').style.display = 'inline-flex';
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    function eliminarGasto(index) {
      const gastos = obtenerGastosBD();
      const removed = gastos[index];
      if (!removed) return;
      gastos.splice(index, 1);
      localStorage.setItem(STORAGE_KEY_GASTOS, JSON.stringify(gastos));
      registrarBitacora(`Eliminó gasto de ${formatoMoneda(removed.monto)} (${removed.concepto})`);
      mostrarGastos();
      actualizarDashboard();
      mostrarToast('Gasto eliminado.');
    }

    function resetearFormGasto() {
      const form = document.getElementById('formGasto');
      if (form) form.reset();
      document.getElementById('gastoEditIndex').value = '';
      document.getElementById('fechaGasto').value = new Date().toISOString().split('T')[0];
      document.getElementById('tipoImputacionGasto').value = 'contrato';
      toggleSelectorContratoGasto();
      document.getElementById('tituloCardGasto').textContent = 'Registrar Nuevo Gasto';
      document.getElementById('btnGuardarGasto').textContent = 'Registrar Gasto';
      document.getElementById('btnCancelarEdicion').style.display = 'none';
    }

    function mostrarGastos() {
      poblarSelectoresProyectosGastos();
      toggleSelectorContratoGasto();

      const filtroProy = document.getElementById('filtroProyectoGasto')?.value || 'TODOS';
      const filtroConc = (document.getElementById('filtroConceptoGasto')?.value || '').toLowerCase();
      const fIni = document.getElementById('filtroInicio')?.value || '';
      const fFin = document.getElementById('filtroFin')?.value || '';

      const todos = obtenerGastosBD();
      const filtrados = todos.filter(g => {
        const esGeneral = g.tipoImputacion === 'general' || !g.idContrato;
        let matchProy = true;
        if (filtroProy === 'GENERAL') {
          matchProy = esGeneral;
        } else if (filtroProy !== 'TODOS') {
          matchProy = !esGeneral && g.idContrato === filtroProy;
        }

        const matchConc = !filtroConc ||
          (g.concepto || '').toLowerCase().includes(filtroConc) ||
          (g.categoria || '').toLowerCase().includes(filtroConc);

        const fecha = g.fecha || '';
        const matchIni = !fIni || !fecha || fecha >= fIni;
        const matchFin = !fFin || !fecha || fecha <= fFin;

        return matchProy && matchConc && matchIni && matchFin;
      });

      const totalFiltrado = filtrados.reduce((acc, g) => acc + limpiarNumero(g.monto), 0);
      const totalContrato = filtrados
        .filter(g => g.tipoImputacion !== 'general' && g.idContrato)
        .reduce((acc, g) => acc + limpiarNumero(g.monto), 0);
      const totalGeneral = filtrados
        .filter(g => g.tipoImputacion === 'general' || !g.idContrato)
        .reduce((acc, g) => acc + limpiarNumero(g.monto), 0);

      const elTotal = document.getElementById('totalGastosVista');
      const elCtr = document.getElementById('totalGastosContratoVista');
      const elGen = document.getElementById('totalGastosGeneralVista');
      if (elTotal) elTotal.textContent = formatoMoneda(totalFiltrado);
      if (elCtr) elCtr.textContent = formatoMoneda(totalContrato);
      if (elGen) elGen.textContent = formatoMoneda(totalGeneral);

      const tbody = document.querySelector('#tablaGastos tbody');
      if (!tbody) return;
      tbody.innerHTML = '';

      if (filtrados.length === 0) {
        tbody.innerHTML = `<tr><td colspan="8" style="text-align: center; color: var(--text-muted); padding: 14px;">No hay gastos registrados con los filtros seleccionados.</td></tr>`;
        return;
      }

      filtrados.forEach(g => {
        const realIdx = todos.findIndex(item => item === g);
        const idxSafe = realIdx >= 0 ? realIdx : 0;
        const esGeneral = g.tipoImputacion === 'general' || !g.idContrato;
        const etiquetaImputacion = esGeneral
          ? `<span class="status-pill" style="background: rgba(46,134,171,0.15); color: #2E86AB;">Gasto General Despacho</span>`
          : `<span class="status-pill" style="background: var(--accent-soft); color: var(--accent-color);">Contrato: ${escaparHTMLCostos(g.idContrato)}</span>`;

        tbody.innerHTML += `
          <tr>
            <td>${escaparHTMLCostos(g.fecha || '---')}</td>
            <td>${etiquetaImputacion}</td>
            <td>${escaparHTMLCostos(g.categoria || '---')}</td>
            <td><b>${escaparHTMLCostos(g.concepto || '---')}</b></td>
            <td>${escaparHTMLCostos(g.metodoPago || '---')}</td>
            <td style="font-size: 0.76rem; color: var(--text-muted);">${escaparHTMLCostos(g.registradoPor || 'Dirección General')}</td>
            <td style="text-align: right; font-weight: 700;">${formatoMoneda(g.monto)}</td>
            <td style="text-align: center; white-space: nowrap;">
              <button type="button" class="btn btn-warning" style="padding: 4px 8px; font-size: 0.72rem;" onclick="editarGasto(${idxSafe})">Editar</button>
              <button type="button" class="btn btn-danger" style="padding: 4px 8px; font-size: 0.72rem;" onclick="eliminarGasto(${idxSafe})">Eliminar</button>
            </td>
          </tr>
        `;
      });
    }

    function limpiarFiltrosGastos() {
      ['filtroProyectoGasto', 'filtroConceptoGasto', 'filtroInicio', 'filtroFin'].forEach(id => {
        const el = document.getElementById(id);
        if (el) {
          el.value = id === 'filtroProyectoGasto' ? 'TODOS' : '';
        }
      });
      mostrarGastos();
    }

    function exportarGastosExcel() {
      const gastos = obtenerGastosBD();
      if (gastos.length === 0) {
        mostrarToast('No hay gastos para exportar.');
        return;
      }
      const headers = ['Fecha', 'Imputacion', 'ID Contrato', 'Categoria', 'Concepto', 'Metodo de Pago', 'Monto', 'Registro'];
      const filas = gastos.map(g => [
        `"${String(g.fecha || '').replace(/"/g, '""')}"`,
        `"${g.tipoImputacion === 'general' || !g.idContrato ? 'Gasto General Despacho' : 'Contrato'}"`,
        `"${String(g.idContrato || '').replace(/"/g, '""')}"`,
        `"${String(g.categoria || '').replace(/"/g, '""')}"`,
        `"${String(g.concepto || '').replace(/"/g, '""')}"`,
        `"${String(g.metodoPago || '').replace(/"/g, '""')}"`,
        limpiarNumero(g.monto).toFixed(2),
        `"${String(g.registradoPor || '').replace(/"/g, '""')}"`
      ].join(','));

      const csv = '\uFEFF' + [headers.join(','), ...filas].join('\n');
      const blob = new Blob([csv], { type: 'text/csv;charset=utf-8;' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = `Gastos_Obra_Despacho_${new Date().toISOString().slice(0, 10)}.csv`;
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      URL.revokeObjectURL(url);
      registrarBitacora('Exportó registro de gastos a CSV');
    }

    // =========================================================================
    // MÓDULO DE COSTOS Y UTILIDADES POR CONTRATO
    // =========================================================================
    function obtenerListaContratosCostos() {
      return obtenerContratosBD();
    }

    function extraerIdContrato(c, idx) {
      return String(c.iIdContrato ?? c.idContrato ?? c.id ?? c.folio ?? `CNT-${idx + 1}`);
    }

    function extraerClienteContrato(c) {
      return String(c.iCliente ?? c.cliente ?? '-');
    }

    function extraerProductoContrato(c) {
      return String(c.iConcepto ?? c.producto ?? '-');
    }

    function extraerPrecioVentaContrato(c) {
      return limpiarNumero(c.iValorTotal ?? c.valorTotal ?? c.precioVenta ?? 0);
    }

    function extraerAnticipoContrato(c) {
      return limpiarNumero(c.iAnticipo ?? c.anticipo ?? 0);
    }

    function obtenerCostosGuardados() {
      return JSON.parse(localStorage.getItem(STORAGE_KEY_COSTOS)) || [];
    }

    function guardarListaCostos(lista) {
      localStorage.setItem(STORAGE_KEY_COSTOS, JSON.stringify(lista));
    }

    function actualizarSelectoresContratosCostos() {
      poblarSelectContratosCostos();
    }

    function poblarSelectContratosCostos(valorSeleccionado = '') {
      const select = document.getElementById('costosSelectContrato');
      if (!select) return;

      const valorActual = valorSeleccionado || select.value;
      const contratos = obtenerListaContratosCostos();
      select.innerHTML = '<option value="">-- Seleccione un contrato --</option>';

      contratos.forEach((c, idx) => {
        const idContrato = extraerIdContrato(c, idx);
        const cliente = extraerClienteContrato(c);
        const producto = extraerProductoContrato(c);
        const precioVenta = extraerPrecioVentaContrato(c);
        const anticipo = extraerAnticipoContrato(c);

        const option = document.createElement('option');
        option.value = idContrato;
        option.textContent = `${idContrato} - ${cliente} (${producto}) - ${formatoMoneda(precioVenta)}`;
        option.dataset.cliente = cliente;
        option.dataset.producto = producto;
        option.dataset.precio = String(precioVenta);
        option.dataset.anticipo = String(anticipo);
        select.appendChild(option);
      });

      if (valorActual) {
        select.value = valorActual;
        if (select.value) cargarDatosContratoCostos();
      }
    }

    function cargarDatosContratoCostos() {
      const select = document.getElementById('costosSelectContrato');
      if (!select) return;

      const option = select.options[select.selectedIndex];
      const contratos = obtenerListaContratosCostos();
      const contratoEncontrado = contratos.find((c, idx) => extraerIdContrato(c, idx) === String(select.value));

      const cliente = contratoEncontrado ? extraerClienteContrato(contratoEncontrado) : (option?.dataset.cliente || '-');
      const producto = contratoEncontrado ? extraerProductoContrato(contratoEncontrado) : (option?.dataset.producto || '-');
      const precioVenta = contratoEncontrado ? extraerPrecioVentaContrato(contratoEncontrado) : limpiarNumero(option?.dataset.precio || 0);
      const anticipo = contratoEncontrado ? extraerAnticipoContrato(contratoEncontrado) : limpiarNumero(option?.dataset.anticipo || 0);
      const restante = Math.max(0, precioVenta - anticipo);

      document.getElementById('lblClienteCostos').textContent = cliente;
      document.getElementById('lblProductoCostos').textContent = producto;
      document.getElementById('lblPrecioCostos').textContent = formatoMoneda(precioVenta);
      document.getElementById('lblAnticipoCostos').textContent = formatoMoneda(anticipo);
      document.getElementById('lblRestanteCostos').textContent = formatoMoneda(restante);

      const inputPrecio = document.getElementById('costoPrecioVentaInput');
      if (inputPrecio) inputPrecio.value = precioVenta.toFixed(2);

      calcularTotalesCostos();
    }

    function sincronizarPrecioYCalcular() {
      const inputPrecio = document.getElementById('costoPrecioVentaInput');
      const precio = limpiarNumero(inputPrecio?.value);
      document.getElementById('lblPrecioCostos').textContent = formatoMoneda(precio);
      calcularTotalesCostos();
    }

    function leerDesgloseFormulario() {
      const desglose = {};
      let costoTotal = 0;
      CAMPOS_COSTOS.forEach(campo => {
        const val = limpiarNumero(document.getElementById(campo.id)?.value);
        desglose[campo.key] = val;
        costoTotal += val;
      });
      return { desglose, costoTotal };
    }

    function calcularTotalesCostos() {
      const { costoTotal } = leerDesgloseFormulario();
      const precioVenta = limpiarNumero(document.getElementById('costoPrecioVentaInput')?.value);
      const utilidad = precioVenta - costoTotal;

      document.getElementById('lblPrecioCostos').textContent = formatoMoneda(precioVenta);
      document.getElementById('resCostoTotal').textContent = formatoMoneda(costoTotal);

      const elUtilidad = document.getElementById('resUtilidad');
      if (elUtilidad) {
        elUtilidad.textContent = formatoMoneda(utilidad);
        elUtilidad.style.color = utilidad >= 0 ? '#28a745' : '#dc3545';
      }
    }

    function guardarCostos(event) {
      event.preventDefault();
      const editIndex = parseInt(document.getElementById('costosEditIndex')?.value ?? '-1', 10);
      const idContrato = document.getElementById('costosSelectContrato')?.value.trim();
      if (!idContrato) {
        mostrarToast('Por favor seleccione un contrato.');
        return;
      }

      const usuario = obtenerUsuarioActivo();
      const cliente = document.getElementById('lblClienteCostos')?.textContent || '-';
      const producto = document.getElementById('lblProductoCostos')?.textContent || '-';
      const precioVenta = limpiarNumero(document.getElementById('costoPrecioVentaInput')?.value);
      const { desglose, costoTotal } = leerDesgloseFormulario();
      const utilidad = precioVenta - costoTotal;
      const notas = document.getElementById('costoNotas')?.value.trim() || '';

      const registro = {
        idContrato,
        cliente,
        producto,
        precioVenta,
        ...desglose,
        costoTotal,
        utilidad,
        notas,
        registradoPor: `${usuario.nombre} (${usuario.rol})`
      };

      const lista = obtenerCostosGuardados();
      if (editIndex >= 0 && editIndex < lista.length) {
        lista[editIndex] = registro;
        registrarBitacora(`Actualizó costos de ${idContrato} (Total: ${formatoMoneda(costoTotal)})`);
        mostrarToast('Costos actualizados.');
      } else {
        lista.push(registro);
        registrarBitacora(`Registró costos en ${idContrato} (Total: ${formatoMoneda(costoTotal)}, Utilidad: ${formatoMoneda(utilidad)})`);
        mostrarToast('Costos guardados.');
      }

      guardarListaCostos(lista);
      resetFormularioCostos();
      mostrarTablaCostos();
      actualizarDashboard();
    }

    function resetFormularioCostos() {
      const form = document.getElementById('formCostos');
      if (form) form.reset();
      document.getElementById('costosEditIndex').value = '-1';
      CAMPOS_COSTOS.forEach(c => {
        const el = document.getElementById(c.id);
        if (el) el.value = '0';
      });
      document.getElementById('lblClienteCostos').textContent = '-';
      document.getElementById('lblProductoCostos').textContent = '-';
      document.getElementById('lblPrecioCostos').textContent = '$0.00';
      document.getElementById('lblAnticipoCostos').textContent = '$0.00';
      document.getElementById('lblRestanteCostos').textContent = '$0.00';
      calcularTotalesCostos();
    }

    function editarCostos(index) {
      const lista = obtenerCostosGuardados();
      const item = lista[index];
      if (!item) return;

      document.getElementById('costosEditIndex').value = index;
      poblarSelectContratosCostos(item.idContrato);
      document.getElementById('costoPrecioVentaInput').value = limpiarNumero(item.precioVenta).toFixed(2);
      CAMPOS_COSTOS.forEach(c => {
        const el = document.getElementById(c.id);
        if (el) el.value = limpiarNumero(item[c.key]);
      });
      document.getElementById('costoNotas').value = item.notas || '';
      calcularTotalesCostos();
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    function eliminarCostos(index) {
      const lista = obtenerCostosGuardados();
      const removed = lista[index];
      if (!removed) return;
      lista.splice(index, 1);
      guardarListaCostos(lista);
      registrarBitacora(`Eliminó registro de costos de ${removed.idContrato}`);
      mostrarTablaCostos();
      actualizarDashboard();
      mostrarToast('Registro de costos eliminado.');
    }

    function renderizarTablaCostos() {
      mostrarTablaCostos();
    }

    function mostrarTablaCostos() {
      const tbody = document.getElementById('tbodyCostos');
      if (!tbody) return;

      const lista = obtenerCostosGuardados();
      tbody.innerHTML = '';

      if (lista.length === 0) {
        tbody.innerHTML = `
          <tr>
            <td colspan="17" style="text-align: center; color: var(--text-muted); padding: 15px;">
              No hay costos registrados por contrato todavía.
            </td>
          </tr>
        `;
        return;
      }

      lista.forEach((item, index) => {
        const precioVenta = limpiarNumero(item.precioVenta);
        const rubros = CAMPOS_COSTOS.map(c => limpiarNumero(item[c.key]));
        const costoTotal = rubros.reduce((acc, val) => acc + val, 0);
        const utilidad = precioVenta - costoTotal;
        const colorUtilidad = utilidad >= 0 ? '#28a745' : '#dc3545';

        const celdasRubros = rubros
          .map(val => `<td style="text-align: right; white-space: nowrap;">${formatoMoneda(val)}</td>`)
          .join('');

        const tr = document.createElement('tr');
        tr.innerHTML = `
          <td style="white-space: nowrap;"><strong>${escaparHTMLCostos(item.idContrato)}</strong></td>
          <td style="white-space: nowrap;">${escaparHTMLCostos(item.cliente || '-')}</td>
          <td style="white-space: nowrap;">${escaparHTMLCostos(item.producto || '-')}</td>
          <td style="text-align: right; white-space: nowrap;">${formatoMoneda(precioVenta)}</td>
          ${celdasRubros}
          <td style="text-align: right; color: #dc3545; font-weight: bold; white-space: nowrap;">${formatoMoneda(costoTotal)}</td>
          <td style="text-align: right; color: ${colorUtilidad}; font-weight: bold; white-space: nowrap;">${formatoMoneda(utilidad)}</td>
          <td style="font-size: 0.75rem; color: var(--text-muted); white-space: nowrap;">${escaparHTMLCostos(item.registradoPor || 'Dirección General')}</td>
          <td style="text-align: center; white-space: nowrap;">
            <button type="button" class="btn btn-warning" style="padding: 4px 8px; font-size: 0.72rem;" onclick="editarCostos(${index})">Editar</button>
            <button type="button" class="btn btn-danger" style="padding: 4px 8px; font-size: 0.72rem;" onclick="eliminarCostos(${index})">Eliminar</button>
          </td>
        `;
        tbody.appendChild(tr);
      });
    }

    function exportarCostosCSV() {
      const lista = obtenerCostosGuardados();
      if (lista.length === 0) {
        mostrarToast('No hay costos para exportar.');
        return;
      }
      const headers = ['ID Contrato', 'Cliente', 'Producto', 'Precio Venta', ...CAMPOS_COSTOS.map(c => c.label), 'Costo Total', 'Utilidad', 'Registro'];
      const filas = lista.map(item => {
        const precioVenta = limpiarNumero(item.precioVenta);
        const rubros = CAMPOS_COSTOS.map(c => limpiarNumero(item[c.key]));
        const costoTotal = rubros.reduce((a, b) => a + b, 0);
        const utilidad = precioVenta - costoTotal;
        return [
          `"${String(item.idContrato || '').replace(/"/g, '""')}"`,
          `"${String(item.cliente || '').replace(/"/g, '""')}"`,
          `"${String(item.producto || '').replace(/"/g, '""')}"`,
          precioVenta.toFixed(2),
          ...rubros.map(r => r.toFixed(2)),
          costoTotal.toFixed(2),
          utilidad.toFixed(2),
          `"${String(item.registradoPor || '').replace(/"/g, '""')}"`
        ].join(',');
      });
      const csv = '\uFEFF' + [headers.join(','), ...filas].join('\n');
      const blob = new Blob([csv], { type: 'text/csv;charset=utf-8;' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = `Costos_Contratos_${new Date().toISOString().slice(0, 10)}.csv`;
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      URL.revokeObjectURL(url);
      registrarBitacora('Exportó costos por contrato a CSV');
    }

    // =========================================================================
    // DASHBOARD: KPIs EN TIEMPO REAL, BARRAS POR CONTRATO Y BITÁCORA
    // =========================================================================
    function limpiarFiltroMesDashboard() {
      const el = document.getElementById('filtroMesDashboard');
      if (el) el.value = '';
      actualizarDashboard();
    }

    function actualizarDashboard() {
      const mesFiltro = document.getElementById('filtroMesDashboard')?.value || '';
      const contratosTodos = obtenerContratosBD();
      const gastosTodos = obtenerGastosBD();
      const costosTodos = obtenerCostosGuardados();

      const contratosMes = mesFiltro
        ? contratosTodos.filter(c => (c.iFechaCreacion || c.iFechaInstalacion || '').startsWith(mesFiltro))
        : contratosTodos;

      const gastosMes = mesFiltro
        ? gastosTodos.filter(g => (g.fecha || '').startsWith(mesFiltro))
        : gastosTodos;

      const activos = contratosTodos.filter(c => (c.iEstatusContrato || 'Activo') !== 'Cerrado');
      const montoContratadoTotal = contratosTodos.reduce((s, c) => s + limpiarNumero(c.iValorTotal), 0);
      const ventasMensuales = contratosMes.reduce((s, c) => s + limpiarNumero(c.iValorTotal), 0);
      const anticipoTotal = contratosTodos.reduce((s, c) => s + limpiarNumero(c.iAnticipo), 0);
      const saldoPorCobrar = contratosTodos.reduce((s, c) => s + Math.max(0, limpiarNumero(c.iValorTotal) - limpiarNumero(c.iAnticipo)), 0);

      const totalGastoGlobal = gastosTodos.reduce((s, g) => s + limpiarNumero(g.monto), 0);
      const totalGastoVista = gastosMes.reduce((s, g) => s + limpiarNumero(g.monto), 0);
      const balanceDisponible = montoContratadoTotal - totalGastoGlobal;

      const totalCostos = costosTodos.reduce((s, item) => s + limpiarNumero(item.costoTotal), 0);
      const utilidadTotal = costosTodos.reduce((s, item) => {
        const pv = limpiarNumero(item.precioVenta);
        const ct = limpiarNumero(item.costoTotal);
        return s + (pv - ct);
      }, 0);

      // KPIs superiores en tiempo real
      document.getElementById('kpiContratosActivos').textContent = String(activos.length);
      document.getElementById('subContratosActivos').textContent = `De ${contratosTodos.length} contratos totales`;
      document.getElementById('kpiMontoContratado').textContent = formatoMoneda(montoContratadoTotal);
      document.getElementById('kpiGastosRegistrados').textContent = formatoMoneda(totalGastoVista);
      document.getElementById('subGastosRegistrados').textContent = mesFiltro ? `Filtrado (${mesFiltro}) · Global: ${formatoMoneda(totalGastoGlobal)}` : 'Obra + Despacho acumulado';
      document.getElementById('kpiBalanceDisponible').textContent = formatoMoneda(balanceDisponible);

      // KPIs existentes del usuario
      document.getElementById('dashVentasCapturadas').textContent = formatoMoneda(montoContratadoTotal);
      document.getElementById('dashVentasMensuales').textContent = formatoMoneda(ventasMensuales);
      document.getElementById('subVentasMensuales').textContent = mesFiltro ? `Ventas en ${mesFiltro}` : 'Precio de venta acumulado';
      document.getElementById('dashAnticipoTotal').textContent = formatoMoneda(anticipoTotal);
      document.getElementById('dashTotalGasto').textContent = formatoMoneda(totalGastoVista);
      document.getElementById('dashTotalCostos').textContent = formatoMoneda(totalCostos);
      document.getElementById('dashTotalContratos').textContent = String(contratosTodos.length);
      document.getElementById('dashSaldoPorCobrar').textContent = formatoMoneda(saldoPorCobrar);
      document.getElementById('dashUtilidadTotal').textContent = formatoMoneda(utilidadTotal);

      renderizarBarrasEjecucionContratos(contratosTodos, gastosTodos, costosTodos);
      renderizarDashboardBitacora();
    }

    function renderizarBarrasEjecucionContratos(contratos, gastos, costos) {
      const cont = document.getElementById('dashboardEjecucionContratos');
      if (!cont) return;

      if (!contratos || contratos.length === 0) {
        cont.innerHTML = `<div style="text-align: center; color: var(--text-muted); padding: 18px;">No hay contratos para mostrar ejecución presupuestal.</div>`;
        return;
      }

      cont.innerHTML = contratos.map(c => {
        const id = c.iIdContrato || '';
        const monto = limpiarNumero(c.iValorTotal);
        const gastosCtr = gastos
          .filter(g => g.tipoImputacion !== 'general' && g.idContrato === id)
          .reduce((s, g) => s + limpiarNumero(g.monto), 0);
        const costosCtr = costos
          .filter(k => k.idContrato === id)
          .reduce((s, k) => s + limpiarNumero(k.costoTotal), 0);

        const ejercido = Math.max(gastosCtr, costosCtr);
        const pct = monto > 0 ? Math.min(100, (ejercido / monto) * 100) : 0;
        const pctReal = monto > 0 ? ((ejercido / monto) * 100).toFixed(1) : '0.0';

        return `
          <div style="margin-bottom: 14px; padding-bottom: 10px; border-bottom: 1px solid var(--border-soft);">
            <div style="display: flex; justify-content: space-between; align-items: center; gap: 8px; font-size: 0.83rem;">
              <div>
                <strong>${escaparHTMLCostos(id)}</strong> · ${escaparHTMLCostos(c.iCliente || 'Cliente')}
                <span class="status-pill" style="background: var(--accent-soft); color: var(--accent-color); margin-left: 6px;">${escaparHTMLCostos(c.iEstatusContrato || 'Activo')}</span>
              </div>
              <div style="font-weight: 700; white-space: nowrap;">${pctReal}% (${formatoMoneda(ejercido)} / ${formatoMoneda(monto)})</div>
            </div>
            <div class="progress-track">
              <div class="progress-fill" style="width: ${pct.toFixed(1)}%;"></div>
            </div>
          </div>
        `;
      }).join('');
    }

    // =========================================================================
    // RESPALDOS Y RESTAURACIÓN CON VISTA PREVIA (JSON Y CSV)
    // =========================================================================
    function exportarRespaldoJSON() {
      const payload = {
        sistema: 'ACABADOS ESPECIALES',
        exportadoEn: new Date().toISOString(),
        exportadoPor: obtenerUsuarioActivo().nombre,
        contratos: obtenerContratosBD(),
        inventario: obtenerInventarioBD(),
        gastos: obtenerGastosBD(),
        costos: obtenerCostosGuardados(),
        usuarios: obtenerUsuariosBD(),
        bitacora: obtenerBitacoraBD()
      };
      const blob = new Blob([JSON.stringify(payload, null, 2)], { type: 'application/json' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = `Respaldo_Acabados_Especiales_${new Date().toISOString().slice(0, 10)}.json`;
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      URL.revokeObjectURL(url);
      registrarBitacora('Exportó respaldo completo en JSON');
      mostrarToast('Respaldo JSON descargado.');
    }

    function parsearCSVLineas(texto) {
      const lineas = texto.split(/\r?\n/).filter(l => l.trim().length > 0);
      if (lineas.length < 2) return [];
      const separar = (linea) => {
        const out = [];
        let cur = '';
        let quotes = false;
        for (let i = 0; i < linea.length; i++) {
          const ch = linea[i];
          if (ch === '"') {
            if (quotes && linea[i + 1] === '"') {
              cur += '"';
              i++;
            } else {
              quotes = !quotes;
            }
          } else if (ch === ',' && !quotes) {
            out.push(cur);
            cur = '';
          } else {
            cur += ch;
          }
        }
        out.push(cur);
        return out;
      };
      const headers = separar(lineas[0]).map(h => h.trim().toLowerCase());
      return lineas.slice(1).map(l => {
        const cols = separar(l);
        const obj = {};
        headers.forEach((h, i) => { obj[h] = cols[i] ?? ''; });
        return obj;
      });
    }

    function prepararVistaPreviaRespaldo(event) {
      const file = event.target.files?.[0];
      if (!file) return;

      const reader = new FileReader();
      reader.onload = (e) => {
        const contenido = String(e.target.result || '');
        const panel = document.getElementById('panelVistaPreviaRespaldo');
        const resumenEl = document.getElementById('resumenVistaPreviaRespaldo');
        const detalleEl = document.getElementById('detalleVistaPreviaRespaldo');

        try {
          if (file.name.toLowerCase().endsWith('.json') || contenido.trim().startsWith('{')) {
            const parsed = JSON.parse(contenido);
            const cList = Array.isArray(parsed.contratos) ? parsed.contratos : [];
            const iList = Array.isArray(parsed.inventario) ? parsed.inventario : [];
            const gList = Array.isArray(parsed.gastos) ? parsed.gastos : [];
            const kList = Array.isArray(parsed.costos) ? parsed.costos : [];
            const uList = Array.isArray(parsed.usuarios) ? parsed.usuarios : [];

            respaldoPendiente = {
              tipo: 'json',
              datos: {
                contratos: cList,
                inventario: iList,
                gastos: gList,
                costos: kList,
                usuarios: uList.length > 0 ? uList : obtenerUsuariosBD()
              }
            };

            resumenEl.innerHTML = `
              <strong>Archivo:</strong> ${escaparHTMLCostos(file.name)} (JSON)<br>
              <strong>Registros detectados:</strong> ${cList.length} contratos · ${iList.length} inventario · ${gList.length} gastos · ${kList.length} costos · ${uList.length} usuarios.
            `;
            detalleEl.textContent = JSON.stringify({
              contratos_muestra: cList.slice(0, 2),
              gastos_muestra: gList.slice(0, 2),
              costos_muestra: kList.slice(0, 2)
            }, null, 2);
          } else {
            const filas = parsearCSVLineas(contenido);
            if (filas.length === 0) {
              mostrarToast('El archivo CSV no contiene registros válidos.');
              return;
            }
            const esGastos = 'concepto' in filas[0] && ('monto' in filas[0] || 'metodo de pago' in filas[0]);
            const esCostos = 'costo total' in filas[0] || 'tableros' in filas[0];

            respaldoPendiente = {
              tipo: esGastos ? 'csv_gastos' : (esCostos ? 'csv_costos' : 'csv_contratos'),
              filas
            };

            resumenEl.innerHTML = `
              <strong>Archivo:</strong> ${escaparHTMLCostos(file.name)} (CSV · ${respaldoPendiente.tipo})<br>
              <strong>Filas detectadas:</strong> ${filas.length} registros listos para importar.
            `;
            detalleEl.textContent = JSON.stringify(filas.slice(0, 4), null, 2);
          }

          panel.style.display = 'block';
        } catch (err) {
          respaldoPendiente = null;
          panel.style.display = 'none';
          mostrarToast('Error al leer el archivo: formato JSON o CSV inválido.');
        }
      };
      reader.readAsText(file, 'UTF-8');
    }

    function confirmarRestauracionRespaldo() {
      if (!respaldoPendiente) return;

      if (respaldoPendiente.tipo === 'json') {
        const d = respaldoPendiente.datos;
        localStorage.setItem(STORAGE_KEY_CONTRATOS, JSON.stringify(d.contratos));
        localStorage.setItem(STORAGE_KEY_INVENTARIO, JSON.stringify(d.inventario));
        localStorage.setItem(STORAGE_KEY_GASTOS, JSON.stringify(d.gastos));
        localStorage.setItem(STORAGE_KEY_COSTOS, JSON.stringify(d.costos));
        localStorage.setItem(STORAGE_KEY_USUARIOS, JSON.stringify(d.usuarios));
        registrarBitacora('Restauró respaldo completo desde archivo JSON');
      } else if (respaldoPendiente.tipo === 'csv_gastos') {
        const actuales = obtenerGastosBD();
        const importados = respaldoPendiente.filas.map(r => ({
          fecha: r.fecha || new Date().toISOString().slice(0, 10),
          tipoImputacion: r['id contrato'] ? 'contrato' : 'general',
          idContrato: r['id contrato'] || '',
          categoria: r.categoria || 'Importado',
          concepto: r.concepto || 'Gasto CSV',
          metodoPago: r['metodo de pago'] || 'Efectivo',
          monto: limpiarNumero(r.monto),
          registradoPor: r.registro || obtenerUsuarioActivo().nombre
        }));
        localStorage.setItem(STORAGE_KEY_GASTOS, JSON.stringify([...actuales, ...importados]));
        registrarBitacora(`Importó ${importados.length} gastos desde CSV`);
      } else if (respaldoPendiente.tipo === 'csv_costos') {
        const actuales = obtenerCostosGuardados();
        const importados = respaldoPendiente.filas.map(r => ({
          idContrato: r['id contrato'] || 'CTR-IMP',
          cliente: r.cliente || '-',
          producto: r.producto || '-',
          precioVenta: limpiarNumero(r['precio venta']),
          tableros: limpiarNumero(r.tableros),
          herrajes: limpiarNumero(r.herrajes),
          maquilaArmado: limpiarNumero(r['maq. armado'] || r['maquila de armado']),
          piedras: limpiarNumero(r.piedras),
          maquilaPiedra: limpiarNumero(r['maq. piedra'] || r['maquila de piedra']),
          chapeo: limpiarNumero(r.chapeo),
          corte: limpiarNumero(r.corte),
          manoObra: limpiarNumero(r['mano obra'] || r['mano de obra']),
          gastosExtras: limpiarNumero(r.extras || r['gastos extras']),
          costoTotal: limpiarNumero(r['costo total']),
          utilidad: limpiarNumero(r.utilidad),
          notas: 'Importado desde CSV',
          registradoPor: obtenerUsuarioActivo().nombre
        }));
        guardarListaCostos([...actuales, ...importados]);
        registrarBitacora(`Importó ${importados.length} registros de costos desde CSV`);
      } else {
        const actuales = obtenerContratosBD();
        const importados = respaldoPendiente.filas.map((r, i) => ({
          iIdContrato: r['folio / id contrato'] || r['id contrato'] || `CTR-IMP-${i + 1}`,
          iCliente: r.cliente || 'Cliente CSV',
          iConcepto: r.producto || 'Mobiliario CSV',
          iPiezas: r.pz || '1',
          iFechaCreacion: r['fecha creacion'] || r['fecha de creacion'] || new Date().toISOString().slice(0, 10),
          iEstatusContrato: r['estatus / cambio rápido'] || r.estatus || 'Activo',
          iValorTotal: String(limpiarNumero(r['precio de venta'] || r['precio venta'])),
          iAnticipo: String(limpiarNumero(r.anticipo)),
          creadoPor: r.trazabilidad || obtenerUsuarioActivo().nombre
        }));
        localStorage.setItem(STORAGE_KEY_CONTRATOS, JSON.stringify([...actuales, ...importados]));
        registrarBitacora(`Importó ${importados.length} contratos desde CSV`);
      }

      cancelarVistaPreviaRespaldo();
      initializeApp();
      mostrarToast('Datos restaurados correctamente.');
    }

    function cancelarVistaPreviaRespaldo() {
      respaldoPendiente = null;
      const inp = document.getElementById('inputArchivoRestauracion');
      if (inp) inp.value = '';
      const panel = document.getElementById('panelVistaPreviaRespaldo');
      if (panel) panel.style.display = 'none';
    }
  </script>
</body>
</html>

