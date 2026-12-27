# MisFinanZas
aplicación para controlar los gastos de personales y lograr una optimización de estos mismos y así lograr tener ahorro y saber cuantos gastos generamos al mes 
<!DOCTYPE html>
<html lang="es" class="light">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>MiFinanza — Control de Gastos y Metas de Ahorro</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          colors: {
            brand: { 500: '#10b981', 600: '#059669' }
          }
        }
      }
    };
  </script>
</head>
<body class="bg-slate-50 text-slate-900 dark:bg-slate-950 dark:text-slate-100 min-h-screen transition-colors">

  <!-- Barra superior -->
  <header class="bg-white dark:bg-slate-900 border-b border-slate-200 dark:border-slate-800 sticky top-0 z-20">
    <div class="max-w-6xl mx-auto px-4 py-3 flex flex-wrap items-center justify-between gap-3">
      <div class="flex items-center gap-2">
        <div class="w-9 h-9 rounded-xl bg-emerald-500 text-white flex items-center justify-center font-bold text-lg">M</div>
        <div>
          <h1 class="font-bold text-lg leading-tight">MiFinanza</h1>
          <p class="text-xs text-slate-500 dark:text-slate-400">Control de gastos y metas de ahorro</p>
        </div>
      </div>

      <div class="flex items-center gap-2">
        <button id="exportCsvBtn" class="text-xs sm:text-sm px-3 py-1.5 rounded-lg border border-slate-300 dark:border-slate-700 hover:bg-slate-100 dark:hover:bg-slate-800 transition">
          Exportar CSV
        </button>
        <button id="themeToggle" class="text-xs sm:text-sm px-3 py-1.5 rounded-lg bg-slate-100 dark:bg-slate-800 hover:bg-slate-200 dark:hover:bg-slate-700 transition">
          Modo oscuro
        </button>
      </div>
    </div>

    <!-- Navegación por pestañas -->
    <nav class="max-w-6xl mx-auto px-4 flex gap-1 sm:gap-2 overflow-x-auto">
      <button data-tab="resumen" class="tab-btn px-4 py-2.5 text-sm font-medium border-b-2 border-emerald-500 text-emerald-600 dark:text-emerald-400 whitespace-nowrap">
        Resumen y Gastos
      </button>
      <button data-tab="metas" class="tab-btn px-4 py-2.5 text-sm font-medium border-b-2 border-transparent text-slate-600 dark:text-slate-400 hover:text-slate-900 dark:hover:text-white whitespace-nowrap">
        Metas de Ahorro
      </button>
      <button data-tab="tips" class="tab-btn px-4 py-2.5 text-sm font-medium border-b-2 border-transparent text-slate-600 dark:text-slate-400 hover:text-slate-900 dark:hover:text-white whitespace-nowrap">
        Tips y Optimización
      </button>
    </nav>
  </header>

  <main class="max-w-6xl mx-auto px-4 py-6 space-y-6">

    <!-- PESTAÑA 1: RESUMEN Y GASTOS -->
    <section id="tab-resumen" class="tab-content space-y-6">
      <!-- Tarjetas KPI -->
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
        <div class="bg-white dark:bg-slate-900 p-4 rounded-2xl border border-slate-200 dark:border-slate-800 shadow-sm">
          <p class="text-xs text-slate-500 dark:text-slate-400">Balance disponible</p>
          <p id="kpiBalance" class="text-2xl font-bold mt-1 text-emerald-600 dark:text-emerald-400">$0</p>
        </div>
        <div class="bg-white dark:bg-slate-900 p-4 rounded-2xl border border-slate-200 dark:border-slate-800 shadow-sm">
          <p class="text-xs text-slate-500 dark:text-slate-400">Ingresos totales</p>
          <p id="kpiIngresos" class="text-2xl font-bold mt-1 text-sky-600 dark:text-sky-400">$0</p>
        </div>
        <div class="bg-white dark:bg-slate-900 p-4 rounded-2xl border border-slate-200 dark:border-slate-800 shadow-sm">
          <p class="text-xs text-slate-500 dark:text-slate-400">Gastos totales</p>
          <p id="kpiGastos" class="text-2xl font-bold mt-1 text-rose-600 dark:text-rose-400">$0</p>
        </div>
        <div class="bg-white dark:bg-slate-900 p-4 rounded-2xl border border-slate-200 dark:border-slate-800 shadow-sm">
          <div class="flex items-center justify-between">
            <p class="text-xs text-slate-500 dark:text-slate-400">Presupuesto mensual</p>
            <button id="editBudgetBtn" class="text-xs text-emerald-600 hover:underline">Editar</button>
          </div>
          <p id="kpiPresupuesto" class="text-2xl font-bold mt-1">$0</p>
          <div class="w-full bg-slate-200 dark:bg-slate-800 h-2 rounded-full mt-2 overflow-hidden">
            <div id="budgetBar" class="h-full bg-emerald-500 transition-all" style="width: 0%"></div>
          </div>
          <p id="budgetAlert" class="text-xs mt-1 text-slate-500 dark:text-slate-400"></p>
        </div>
      </div>

      <!-- Formulario + Gráficos -->
      <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
        <!-- Formulario -->
        <div class="bg-white dark:bg-slate-900 p-5 rounded-2xl border border-slate-200 dark:border-slate-800 shadow-sm">
          <h2 id="formTitle" class="font-semibold text-base mb-4">Registrar movimiento</h2>
          <form id="txForm" class="space-y-3">
            <input type="hidden" id="txId" />
            <div>
              <label class="block text-xs text-slate-500 mb-1">Tipo</label>
              <select id="txTipo" class="w-full px-3 py-2 rounded-lg border border-slate-300 dark:border-slate-700 bg-white dark:bg-slate-800 text-sm">
                <option value="gasto">Gasto</option>
                <option value="ingreso">Ingreso</option>
              </select>
            </div>
            <div>
              <label class="block text-xs text-slate-500 mb-1">Descripción</label>
              <input id="txDesc" type="text" required placeholder="Ej: Supermercado, Mesada, Sueldo..." class="w-full px-3 py-2 rounded-lg border border-slate-300 dark:border-slate-700 bg-white dark:bg-slate-800 text-sm" />
            </div>
            <div class="grid grid-cols-2 gap-3">
              <div>
                <label class="block text-xs text-slate-500 mb-1">Monto ($)</label>
                <input id="txMonto" type="number" min="1" step="any" required placeholder="15000" class="w-full px-3 py-2 rounded-lg border border-slate-300 dark:border-slate-700 bg-white dark:bg-slate-800 text-sm" />
              </div>
              <div>
                <label class="block text-xs text-slate-500 mb-1">Fecha</label>
                <input id="txFecha" type="date" required class="w-full px-3 py-2 rounded-lg border border-slate-300 dark:border-slate-700 bg-white dark:bg-slate-800 text-sm" />
              </div>
            </div>
            <div>
              <label class="block text-xs text-slate-500 mb-1">Categoría</label>
              <select id="txCat" class="w-full px-3 py-2 rounded-lg border border-slate-300 dark:border-slate-700 bg-white dark:bg-slate-800 text-sm">
                <option value="Alimentación">Alimentación</option>
                <option value="Transporte">Transporte</option>
                <option value="Estudios">Estudios</option>
                <option value="Ocio">Ocio</option>
                <option value="Suscripciones">Suscripciones</option>
                <option value="Vivienda">Vivienda / Servicios</option>
                <option value="Salud">Salud</option>
                <option value="Ingresos">Ingresos / Sueldo</option>
                <option value="Otros">Otros</option>
              </select>
            </div>
            <div class="flex gap-2 pt-1">
              <button type="submit" class="flex-1 bg-emerald-600 hover:bg-emerald-700 text-white font-medium py-2 rounded-lg text-sm transition">
                Guardar
              </button>
              <button type="button" id="cancelEditBtn" class="hidden px-3 py-2 rounded-lg border border-slate-300 dark:border-slate-700 text-sm">
                Cancelar
              </button>
            </div>
          </form>
        </div>

        <!-- Gráficos -->
        <div class="lg:col-span-2 grid grid-cols-1 md:grid-cols-2 gap-6">
          <div class="bg-white dark:bg-slate-900 p-5 rounded-2xl border border-slate-200 dark:border-slate-800 shadow-sm flex flex-col">
            <h3 class="font-semibold text-sm mb-3">Gastos por categoría</h3>
            <div class="relative h-56 flex-1">
              <canvas id="catChart"></canvas>
            </div>
          </div>
          <div class="bg-white dark:bg-slate-900 p-5 rounded-2xl border border-slate-200 dark:border-slate-800 shadow-sm flex flex-col">
            <h3 class="font-semibold text-sm mb-3">Ingresos vs Gastos</h3>
            <div class="relative h-56 flex-1">
              <canvas id="ioChart"></canvas>
            </div>
          </div>
        </div>
      </div>

      <!-- Historial con filtros -->
      <div class="bg-white dark:bg-slate-900 p-5 rounded-2xl border border-slate-200 dark:border-slate-800 shadow-sm">
        <div class="flex flex-wrap items-center justify-between gap-3 mb-4">
          <h2 class="font-semibold text-base">Historial de movimientos</h2>
          <div class="flex flex-wrap gap-2">
            <input id="searchInput" type="text" placeholder="Buscar..." class="px-3 py-1.5 rounded-lg border border-slate-300 dark:border-slate-700 bg-white dark:bg-slate-800 text-sm" />
            <select id="filterTipo" class="px-3 py-1.5 rounded-lg border border-slate-300 dark:border-slate-700 bg-white dark:bg-slate-800 text-sm">
              <option value="todos">Todos</option>
              <option value="ingreso">Ingresos</option>
              <option value="gasto">Gastos</option>
            </select>
            <select id="filterCat" class="px-3 py-1.5 rounded-lg border border-slate-300 dark:border-slate-700 bg-white dark:bg-slate-800 text-sm">
              <option value="todas">Todas las categorías</option>
            </select>
          </div>
        </div>

        <div class="overflow-x-auto">
          <table class="w-full text-sm text-left">
            <thead class="text-xs uppercase text-slate-500 border-b border-slate-200 dark:border-slate-800">
              <tr>
                <th class="py-2 pr-3">Fecha</th>
                <th class="py-2 pr-3">Descripción</th>
                <th class="py-2 pr-3">Categoría</th>
                <th class="py-2 pr-3 text-right">Monto</th>
                <th class="py-2 text-right">Acciones</th>
              </tr>
            </thead>
            <tbody id="txTableBody" class="divide-y divide-slate-100 dark:divide-slate-800"></tbody>
          </table>
        </div>
      </div>
    </section>

    <!-- PESTAÑA 2: METAS DE AHORRO -->
    <section id="tab-metas" class="tab-content hidden space-y-6">
      <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
        <!-- Crear meta -->
        <div class="bg-white dark:bg-slate-900 p-5 rounded-2xl border border-slate-200 dark:border-slate-800 shadow-sm">
          <h2 id="goalFormTitle" class="font-semibold text-base mb-4">Nueva meta de ahorro</h2>
          <form id="goalForm" class="space-y-3">
            <input type="hidden" id="goalId" />
            <div>
              <label class="block text-xs text-slate-500 mb-1">Nombre de la meta</label>
              <input id="goalNombre" type="text" required placeholder="Ej: Matrícula universitaria, Viaje..." class="w-full px-3 py-2 rounded-lg border border-slate-300 dark:border-slate-700 bg-white dark:bg-slate-800 text-sm" />
            </div>
            <div>
              <label class="block text-xs text-slate-500 mb-1">Propósito</label>
              <select id="goalProposito" class="w-full px-3 py-2 rounded-lg border border-slate-300 dark:border-slate-700 bg-white dark:bg-slate-800 text-sm">
                <option value="Estudios a futuro">Estudios a futuro</option>
                <option value="Meta personal">Meta personal</option>
                <option value="Fondo de emergencia">Fondo de emergencia</option>
                <option value="Tecnología / Herramientas">Tecnología / Herramientas</option>
                <option value="Viaje">Viaje</option>
              </select>
            </div>
            <div class="grid grid-cols-2 gap-3">
              <div>
                <label class="block text-xs text-slate-500 mb-1">Objetivo ($)</label>
                <input id="goalObjetivo" type="number" min="1" required placeholder="500000" class="w-full px-3 py-2 rounded-lg border border-slate-300 dark:border-slate-700 bg-white dark:bg-slate-800 text-sm" />
              </div>
              <div>
                <label class="block text-xs text-slate-500 mb-1">Ahorro actual ($)</label>
                <input id="goalActual" type="number" min="0" value="0" class="w-full px-3 py-2 rounded-lg border border-slate-300 dark:border-slate-700 bg-white dark:bg-slate-800 text-sm" />
              </div>
            </div>
            <button type="submit" class="w-full bg-emerald-600 hover:bg-emerald-700 text-white font-medium py-2 rounded-lg text-sm transition">
              Guardar meta
            </button>
          </form>
        </div>

        <!-- Gráficos de metas -->
        <div class="lg:col-span-2 grid grid-cols-1 md:grid-cols-2 gap-6">
          <div class="bg-white dark:bg-slate-900 p-5 rounded-2xl border border-slate-200 dark:border-slate-800 shadow-sm flex flex-col">
            <h3 class="font-semibold text-sm mb-3">Progreso por meta ($)</h3>
            <div class="relative h-56 flex-1">
              <canvas id="goalsProgressChart"></canvas>
            </div>
          </div>
          <div class="bg-white dark:bg-slate-900 p-5 rounded-2xl border border-slate-200 dark:border-slate-800 shadow-sm flex flex-col">
            <h3 class="font-semibold text-sm mb-3">Distribución por propósito</h3>
            <div class="relative h-56 flex-1">
              <canvas id="goalsPurposeChart"></canvas>
            </div>
          </div>
        </div>
      </div>

      <!-- Lista de metas -->
      <div id="goalsList" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4"></div>
    </section>

    <!-- PESTAÑA 3: TIPS Y OPTIMIZACIÓN -->
    <section id="tab-tips" class="tab-content hidden space-y-6">
      <div class="bg-gradient-to-r from-emerald-600 to-teal-600 text-white p-6 rounded-2xl shadow-sm">
        <h2 class="text-xl font-bold">Optimiza tus gastos según tus metas</h2>
        <p id="tipsSummary" class="text-emerald-50 text-sm mt-1"></p>
      </div>
      <div id="tipsContainer" class="grid grid-cols-1 md:grid-cols-2 gap-4"></div>
    </section>

  </main>

  <script>
    const fmt = (n) => '$' + Math.round(n).toLocaleString('es-CL');

    const defaultTx = [
      { id: 1, tipo: 'ingreso', desc: 'Ingreso mensual / Mesada', monto: 450000, fecha: '2026-12-01', cat: 'Ingresos' },
      { id: 2, tipo: 'gasto', desc: 'Supermercado semanal', monto: 65000, fecha: '2026-12-04', cat: 'Alimentación' },
      { id: 3, tipo: 'gasto', desc: 'Transporte y pasajes', monto: 28000, fecha: '2026-12-06', cat: 'Transporte' },
      { id: 4, tipo: 'gasto', desc: 'Salida con amigos', monto: 32000, fecha: '2026-12-10', cat: 'Ocio' },
      { id: 5, tipo: 'gasto', desc: 'Streaming y apps', monto: 12000, fecha: '2026-12-12', cat: 'Suscripciones' },
      { id: 6, tipo: 'gasto', desc: 'Materiales de estudio', monto: 18000, fecha: '2026-12-15', cat: 'Estudios' }
    ];

    const defaultGoals = [
      { id: 1, nombre: 'Estudios a futuro', proposito: 'Estudios a futuro', objetivo: 800000, actual: 220000 },
      { id: 2, nombre: 'Meta personal', proposito: 'Meta personal', objetivo: 300000, actual: 95000 },
      { id: 3, nombre: 'Fondo de emergencia', proposito: 'Fondo de emergencia', objetivo: 500000, actual: 180000 }
    ];

    let state = {
      txs: JSON.parse(localStorage.getItem('mf_txs')) || defaultTx,
      goals: JSON.parse(localStorage.getItem('mf_goals')) || defaultGoals,
      budget: Number(localStorage.getItem('mf_budget')) || 300000,
      theme: localStorage.getItem('mf_theme') || 'light'
    };

    let charts = {};

    function save() {
      localStorage.setItem('mf_txs', JSON.stringify(state.txs));
      localStorage.setItem('mf_goals', JSON.stringify(state.goals));
      localStorage.setItem('mf_budget', String(state.budget));
      localStorage.setItem('mf_theme', state.theme);
    }

    // Tema
    function applyTheme() {
      document.documentElement.classList.toggle('dark', state.theme === 'dark');
      document.getElementById('themeToggle').textContent = state.theme === 'dark' ? 'Modo claro' : 'Modo oscuro';
    }
    document.getElementById('themeToggle').addEventListener('click', () => {
      state.theme = state.theme === 'dark' ? 'light' : 'dark';
      save(); applyTheme(); renderAll();
    });

    // Pestañas
    document.querySelectorAll('.tab-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        document.querySelectorAll('.tab-btn').forEach(b => {
          b.classList.remove('border-emerald-500', 'text-emerald-600', 'dark:text-emerald-400');
          b.classList.add('border-transparent', 'text-slate-600', 'dark:text-slate-400');
        });
        btn.classList.add('border-emerald-500', 'text-emerald-600', 'dark:text-emerald-400');
        btn.classList.remove('border-transparent', 'text-slate-600', 'dark:text-slate-400');

        document.querySelectorAll('.tab-content').forEach(sec => sec.classList.add('hidden'));
        document.getElementById('tab-' + btn.dataset.tab).classList.remove('hidden');
        renderAll();
      });
    });

    // Fecha por defecto
    document.getElementById('txFecha').valueAsDate = new Date();

    // Guardar movimiento
    document.getElementById('txForm').addEventListener('submit', (e) => {
      e.preventDefault();
      const id = document.getElementById('txId').value;
      const item = {
        id: id ? Number(id) : Date.now(),
        tipo: document.getElementById('txTipo').value,
        desc: document.getElementById('txDesc').value.trim(),
        monto: Number(document.getElementById('txMonto').value),
        fecha: document.getElementById('txFecha').value,
        cat: document.getElementById('txCat').value
      };
      if (id) {
        state.txs = state.txs.map(t => t.id === item.id ? item : t);
      } else {
        state.txs.unshift(item);
      }
      resetTxForm();
      save(); renderAll();
    });

    function resetTxForm() {
      document.getElementById('txForm').reset();
      document.getElementById('txId').value = '';
      document.getElementById('txFecha').valueAsDate = new Date();
      document.getElementById('formTitle').textContent = 'Registrar movimiento';
      document.getElementById('cancelEditBtn').classList.add('hidden');
    }
    document.getElementById('cancelEditBtn').addEventListener('click', resetTxForm);

    window.editTx = (id) => {
      const t = state.txs.find(x => x.id === id);
      if (!t) return;
      document.getElementById('txId').value = t.id;
      document.getElementById('txTipo').value = t.tipo;
      document.getElementById('txDesc').value = t.desc;
      document.getElementById('txMonto').value = t.monto;
      document.getElementById('txFecha').value = t.fecha;
      document.getElementById('txCat').value = t.cat;
      document.getElementById('formTitle').textContent = 'Editar movimiento';
      document.getElementById('cancelEditBtn').classList.remove('hidden');
    };

    window.deleteTx = (id) => {
      state.txs = state.txs.filter(x => x.id !== id);
      save(); renderAll();
    };

    // Presupuesto
    document.getElementById('editBudgetBtn').addEventListener('click', () => {
      const val = prompt('Ingresa tu presupuesto mensual ($):', state.budget);
      if (val !== null && !isNaN(Number(val)) && Number(val) > 0) {
        state.budget = Number(val);
        save(); renderAll();
      }
    });

    // Filtros
    ['searchInput', 'filterTipo', 'filterCat'].forEach(id => {
      document.getElementById(id).addEventListener('input', renderTable);
    });

    // Exportar CSV
    document.getElementById('exportCsvBtn').addEventListener('click', () => {
      const rows = [['Fecha', 'Tipo', 'Descripción', 'Categoría', 'Monto']];
      state.txs.forEach(t => rows.push([t.fecha, t.tipo, `"${t.desc}"`, t.cat, t.monto]));
      const blob = new Blob([rows.map(r => r.join(',')).join('\n')], { type: 'text/csv;charset=utf-8;' });
      const a = document.createElement('a');
      a.href = URL.createObjectURL(blob);
      a.download = 'mis_gastos.csv';
      a.click();
    });

    // Metas
    document.getElementById('goalForm').addEventListener('submit', (e) => {
      e.preventDefault();
      const id = document.getElementById('goalId').value;
      const g = {
        id: id ? Number(id) : Date.now(),
        nombre: document.getElementById('goalNombre').value.trim(),
        proposito: document.getElementById('goalProposito').value,
        objetivo: Number(document.getElementById('goalObjetivo').value),
        actual: Number(document.getElementById('goalActual').value) || 0
      };
      if (id) {
        state.goals = state.goals.map(x => x.id === g.id ? g : x);
      } else {
        state.goals.push(g);
      }
      document.getElementById('goalForm').reset();
      document.getElementById('goalId').value = '';
      save(); renderAll();
    });

    window.addSaving = (id) => {
      const val = prompt('¿Cuánto deseas abonar a esta meta ($)?', '10000');
      if (val !== null && !isNaN(Number(val)) && Number(val) > 0) {
        state.goals = state.goals.map(g => g.id === id ? { ...g, actual: g.actual + Number(val) } : g);
        save(); renderAll();
      }
    };

    window.deleteGoal = (id) => {
      state.goals = state.goals.filter(g => g.id !== id);
      save(); renderAll();
    };

    function renderKPIs() {
      const ingresos = state.txs.filter(t => t.tipo === 'ingreso').reduce((s, t) => s + t.monto, 0);
      const gastos = state.txs.filter(t => t.tipo === 'gasto').reduce((s, t) => s + t.monto, 0);
      const balance = ingresos - gastos;

      document.getElementById('kpiIngresos').textContent = fmt(ingresos);
      document.getElementById('kpiGastos').textContent = fmt(gastos);
      document.getElementById('kpiBalance').textContent = fmt(balance);
      document.getElementById('kpiPresupuesto').textContent = fmt(state.budget);

      const pct = Math.min(100, Math.round((gastos / state.budget) * 100));
      const bar = document.getElementById('budgetBar');
      bar.style.width = pct + '%';
      bar.className = 'h-full transition-all ' + (pct >= 100 ? 'bg-rose-500' : pct >= 80 ? 'bg-amber-500' : 'bg-emerald-500');
      document.getElementById('budgetAlert').textContent = pct >= 100
        ? `Excediste tu presupuesto (${pct}%)`
        : `${pct}% del presupuesto utilizado`;
    }

    function renderTable() {
      const q = document.getElementById('searchInput').value.toLowerCase();
      const ft = document.getElementById('filterTipo').value;
      const fc = document.getElementById('filterCat').value;

      const cats = [...new Set(state.txs.map(t => t.cat))];
      const catSel = document.getElementById('filterCat');
      const prevCat = catSel.value;
      catSel.innerHTML = '<option value="todas">Todas las categorías</option>' +
        cats.map(c => `<option value="${c}">${c}</option>`).join('');
      if (cats.includes(prevCat)) catSel.value = prevCat;

      const filtered = state.txs.filter(t =>
        (ft === 'todos' || t.tipo === ft) &&
        (fc === 'todas' || t.cat === fc) &&
        (t.desc.toLowerCase().includes(q) || t.cat.toLowerCase().includes(q))
      );

      document.getElementById('txTableBody').innerHTML = filtered.length ? filtered.map(t => `
        <tr class="hover:bg-slate-50 dark:hover:bg-slate-800/50">
          <td class="py-2.5 pr-3 text-slate-500">${t.fecha}</td>
          <td class="py-2.5 pr-3 font-medium">${t.desc}</td>
          <td class="py-2.5 pr-3"><span class="px-2 py-0.5 rounded-full text-xs bg-slate-100 dark:bg-slate-800">${t.cat}</span></td>
          <td class="py-2.5 pr-3 text-right font-semibold ${t.tipo === 'ingreso' ? 'text-emerald-600' : 'text-rose-600'}">
            ${t.tipo === 'ingreso' ? '+' : '-'}${fmt(t.monto)}
          </td>
          <td class="py-2.5 text-right whitespace-nowrap">
            <button onclick="editTx(${t.id})" class="text-xs text-sky-600 hover:underline mr-2">Editar</button>
            <button onclick="deleteTx(${t.id})" class="text-xs text-rose-600 hover:underline">Eliminar</button>
          </td>
        </tr>
      `).join('') : `<tr><td colspan="5" class="py-6 text-center text-slate-400">No hay movimientos que coincidan.</td></tr>`;
    }

    function renderGoals() {
      document.getElementById('goalsList').innerHTML = state.goals.map(g => {
        const pct = Math.min(100, Math.round((g.actual / g.objetivo) * 100));
        return `
          <div class="bg-white dark:bg-slate-900 p-5 rounded-2xl border border-slate-200 dark:border-slate-800 shadow-sm space-y-3">
            <div class="flex justify-between items-start gap-2">
              <div>
                <span class="text-xs px-2 py-0.5 rounded-full bg-emerald-100 text-emerald-700 dark:bg-emerald-900/40 dark:text-emerald-300">${g.proposito}</span>
                <h3 class="font-semibold text-base mt-1">${g.nombre}</h3>
              </div>
              <button onclick="deleteGoal(${g.id})" class="text-xs text-rose-500 hover:underline">Eliminar</button>
            </div>
            <div>
              <div class="flex justify-between text-xs text-slate-500 mb-1">
                <span>${fmt(g.actual)} ahorrado</span>
                <span>Meta: ${fmt(g.objetivo)} (${pct}%)</span>
              </div>
              <div class="w-full bg-slate-200 dark:bg-slate-800 h-2.5 rounded-full overflow-hidden">
                <div class="bg-emerald-500 h-full transition-all" style="width:${pct}%"></div>
              </div>
            </div>
            <button onclick="addSaving(${g.id})" class="w-full py-1.5 rounded-lg bg-slate-100 dark:bg-slate-800 hover:bg-emerald-500 hover:text-white text-sm font-medium transition">
              + Abonar a esta meta
            </button>
          </div>
        `;
      }).join('');
    }

    function renderTips() {
      const ingresos = state.txs.filter(t => t.tipo === 'ingreso').reduce((s, t) => s + t.monto, 0);
      const gastos = state.txs.filter(t => t.tipo === 'gasto').reduce((s, t) => s + t.monto, 0);
      const balance = Math.max(0, ingresos - gastos);

      const byCat = {};
      state.txs.filter(t => t.tipo === 'gasto').forEach(t => byCat[t.cat] = (byCat[t.cat] || 0) + t.monto);
      const topCat = Object.entries(byCat).sort((a, b) => b[1] - a[1])[0];

      document.getElementById('tipsSummary').textContent = topCat
        ? `Tu mayor gasto actual es "${topCat[0]}" (${fmt(topCat[1])}). Tienes ${fmt(balance)} disponible para impulsar tus metas.`
        : 'Agrega algunos gastos e ingresos para generar recomendaciones personalizadas.';

      const tips = [];
      if (topCat) {
        const ahorro15 = topCat[1] * 0.15;
        tips.push({
          titulo: `Reduce un 15% en ${topCat[0]}`,
          desc: `Si ajustas ${fmt(ahorro15)} al mes en ${topCat[0]}, podrías sumar ${fmt(ahorro15 * 12)} al año directamente a tus metas de ahorro.`
        });
      }
      if (balance > 0 && state.goals.length > 0) {
        const target = state.goals[0];
        const falta = Math.max(0, target.objetivo - target.actual);
        const sugerido = Math.round(balance * 0.5);
        tips.push({
          titulo: `Impulsa "${target.nombre}" (${target.proposito})`,
          desc: `Destinando el 50% de tu saldo disponible (${fmt(sugerido)}) hoy, te quedarían ${fmt(Math.max(0, falta - sugerido))} para cumplirla.`
        });
      }
      if (byCat['Suscripciones']) {
        tips.push({
          titulo: 'Revisa tus suscripciones activas',
          desc: `Gastas ${fmt(byCat['Suscripciones'])} en suscripciones. Cancelar las que no usas cada semana es la forma más rápida de liberar dinero.`
        });
      }
      tips.push({
        titulo: 'Regla 50 / 30 / 20',
        desc: 'Intenta destinar 50% a necesidades, 30% a gustos personales y 20% fijo a tus metas (como estudios a futuro o fondo de emergencia).'
      });

      document.getElementById('tipsContainer').innerHTML = tips.map(t => `
        <div class="bg-white dark:bg-slate-900 p-5 rounded-2xl border border-slate-200 dark:border-slate-800 shadow-sm">
          <h3 class="font-semibold text-emerald-600 dark:text-emerald-400 mb-1">${t.titulo}</h3>
          <p class="text-sm text-slate-600 dark:text-slate-300">${t.desc}</p>
        </div>
      `).join('');
    }

    function renderCharts() {
      const textColor = state.theme === 'dark' ? '#cbd5e1' : '#334155';
      Object.values(charts).forEach(c => c.destroy());

      // Gastos por categoría
      const byCat = {};
      state.txs.filter(t => t.tipo === 'gasto').forEach(t => byCat[t.cat] = (byCat[t.cat] || 0) + t.monto);
      charts.cat = new Chart(document.getElementById('catChart'), {
        type: 'doughnut',
        data: {
          labels: Object.keys(byCat),
          datasets: [{
            data: Object.values(byCat),
            backgroundColor: ['#10b981', '#0ea5e9', '#f59e0b', '#f43f5e', '#8b5cf6', '#14b8a6', '#64748b']
          }]
        },
        options: { responsive: true, maintainAspectRatio: false, plugins: { legend: { position: 'bottom', labels: { color: textColor } } } }
      });

      // Ingresos vs Gastos
      const ing = state.txs.filter(t => t.tipo === 'ingreso').reduce((s, t) => s + t.monto, 0);
      const gas = state.txs.filter(t => t.tipo === 'gasto').reduce((s, t) => s + t.monto, 0);
      charts.io = new Chart(document.getElementById('ioChart'), {
        type: 'bar',
        data: {
          labels: ['Ingresos', 'Gastos'],
          datasets: [{ data: [ing, gas], backgroundColor: ['#10b981', '#f43f5e'], borderRadius: 8 }]
        },
        options: {
          responsive: true, maintainAspectRatio: false,
          plugins: { legend: { display: false } },
          scales: { y: { ticks: { color: textColor } }, x: { ticks: { color: textColor } } }
        }
      });

      // Progreso de metas
      charts.gp = new Chart(document.getElementById('goalsProgressChart'), {
        type: 'bar',
        data: {
          labels: state.goals.map(g => g.nombre),
          datasets: [
            { label: 'Ahorrado', data: state.goals.map(g => g.actual), backgroundColor: '#10b981', borderRadius: 6 },
            { label: 'Objetivo', data: state.goals.map(g => g.objetivo), backgroundColor: '#cbd5e1', borderRadius: 6 }
          ]
        },
        options: {
          responsive: true, maintainAspectRatio: false,
          plugins: { legend: { labels: { color: textColor } } },
          scales: { y: { ticks: { color: textColor } }, x: { ticks: { color: textColor } } }
        }
      });

      // Distribución por propósito
      const byProp = {};
      state.goals.forEach(g => byProp[g.proposito] = (byProp[g.proposito] || 0) + g.actual);
      charts.gpp = new Chart(document.getElementById('goalsPurposeChart'), {
        type: 'pie',
        data: {
          labels: Object.keys(byProp),
          datasets: [{ data: Object.values(byProp), backgroundColor: ['#0ea5e9', '#10b981', '#f59e0b', '#8b5cf6', '#f43f5e'] }]
        },
        options: { responsive: true, maintainAspectRatio: false, plugins: { legend: { position: 'bottom', labels: { color: textColor } } } }
      });
    }

    function renderAll() {
      renderKPIs();
      renderTable();
      renderGoals();
      renderTips();
      renderCharts();
    }

    applyTheme();
    renderAll();
  </script>
</body>
</html>
