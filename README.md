<!doctype html>
<html lang="pt-BR">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Once Human — Servidor PvP</title>
  <!-- Tailwind CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <style>
    /* Small extra styles */
    .neon { text-shadow: 0 0 8px rgba(255,0,75,0.12), 0 0 24px rgba(255,0,75,0.06); }
    .glass { background: linear-gradient(135deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01)); backdrop-filter: blur(6px); }
  </style>
</head>
<body class="bg-[#071018] text-gray-200 antialiased">
  <!-- HEADER / HERO -->
  <header class="max-w-6xl mx-auto px-6 py-8">
    <nav class="flex items-center justify-between">
      <div class="flex items-center gap-4">
        <div class="w-12 h-12 bg-gradient-to-br from-pink-600 to-red-600 rounded-lg flex items-center justify-center shadow-2xl">
          <span class="font-black text-lg">OH</span>
        </div>
        <div>
          <h1 class="text-2xl font-extrabold neon">Once Human — PvP</h1>
          <p class="text-sm text-gray-400">Servidor PvP — Ação, Honra, Sobrevivência</p>
        </div>
      </div>
      <div class="flex items-center gap-4">
        <a href="#discord" class="px-4 py-2 bg-[#ff2d6f] rounded-lg font-semibold hover:opacity-90">Entrar no Discord</a>
        <a href="#regras" class="text-sm text-gray-400 hover:text-white">Regras</a>
      </div>
    </nav>

    <section class="mt-8 grid grid-cols-1 lg:grid-cols-3 gap-6">
      <div class="lg:col-span-2 glass p-6 rounded-2xl shadow-xl">
        <div class="relative overflow-hidden rounded-xl">
          <img src="https://images.unsplash.com/photo-1505678261036-a3fcc5e884ee?q=80&w=1600&auto=format&fit=crop&ixlib=rb-4.0.3&s=abc" alt="banner" class="w-full h-52 object-cover brightness-75" />
          <div class="absolute inset-0 p-6 flex flex-col justify-end">
            <h2 class="text-3xl font-bold neon">Once Human — BR PvP</h2>
            <p class="text-sm text-gray-300 mt-1">IP: <span id="server-ip" class="font-mono">play.oncehuman.br</span> • Modo: PvP • Slots: Ilimitado</p>
            <div class="mt-3 flex gap-3">
              <button id="connect-btn" class="px-4 py-2 rounded-lg bg-[#0ea5a4] font-semibold">Como conectar</button>
              <button id="stats-toggle" class="px-4 py-2 rounded-lg border border-gray-700">Ver status</button>
            </div>
          </div>
        </div>

        <div class="mt-6 grid grid-cols-1 md:grid-cols-2 gap-4">
          <div class="p-4 rounded-lg bg-[#071826]">
            <h3 class="text-lg font-semibold">Sobre o servidor</h3>
            <p class="text-sm text-gray-300 mt-2">Once Human é um servidor PvP focado em combates justos, eventos semanais e comunidade ativa. Suba no ranking, forme facções e conquiste o topo.</p>
          </div>
          <div class="p-4 rounded-lg bg-[#071826]">
            <h3 class="text-lg font-semibold">Próximo evento</h3>
            <p class="text-sm text-gray-300 mt-2">Duelo Ranqueado — Toda sexta às 20:00 (BRT). Recompensas e troféus.</p>
          </div>
        </div>

      </div>

      <!-- SIDEBAR: STATUS / RANKING QUICK -->
      <aside class="glass p-4 rounded-2xl shadow-xl">
        <h3 class="text-lg font-bold">Status do servidor</h3>
        <div class="mt-3">
          <p class="text-sm text-gray-300">Jogadores Online: <span id="players-online">—</span></p>
          <p class="text-sm text-gray-300 mt-1">Ping médio: <span id="server-ping">—</span> ms</p>
          <a href="#ranking" class="mt-4 inline-block px-3 py-2 bg-[#223344] rounded-md text-sm">Ver ranking completo</a>
        </div>

        <div class="mt-6">
          <h4 class="text-sm font-semibold text-gray-300">Top 3 PvP (live)</h4>
          <ol id="top-3" class="mt-2 list-decimal ml-5 text-sm text-gray-300">
            <li>—</li>
            <li>—</li>
            <li>—</li>
          </ol>
        </div>
      </aside>

    </section>
  </header>

  <!-- MAIN CONTENT -->
  <main class="max-w-6xl mx-auto px-6 pb-24">

    <!-- REGRAS -->
    <section id="regras" class="mt-10 glass p-6 rounded-2xl shadow-xl">
      <h2 class="text-2xl font-bold neon">⚔️ Regras do servidor</h2>
      <ul class="mt-4 list-disc ml-5 text-gray-300 space-y-2">
        <li>Respeito entre jogadores — abuso verbal e racismo resultam em ban permanente.</li>
        <li>Sem uso de cheats, macros ou exploits. Detectado = ban.</li>
        <li>Proibido griefing em áreas públicas e bases neutras.</li>
        <li>Não divulgar IPs ou dados pessoais de outros jogadores.</li>
        <li>As decisões da equipe são finais. Em caso de dúvida, fale com um admin.</li>
      </ul>
    </section>

    <!-- EQUIPE -->
    <section id="equipe" class="mt-8 grid grid-cols-1 md:grid-cols-3 gap-6">
      <div class="glass p-6 rounded-2xl shadow-xl md:col-span-1">
        <h3 class="text-xl font-bold">👥 Equipe / Admins</h3>
        <p class="text-sm text-gray-300 mt-2">Nossa equipe mantém o servidor estável e justo. Contate no Discord para denúncias.</p>
      </div>

      <div class="glass p-6 rounded-2xl shadow-xl md:col-span-2">
        <div class="grid grid-cols-1 sm:grid-cols-3 gap-4">
          <!-- Example admin cards -->
          <div class="p-4 rounded-lg bg-[#071826] text-center">
            <div class="w-16 h-16 bg-gray-700 rounded-full mx-auto"></div>
            <h4 class="mt-2 font-semibold">AdminOne</h4>
            <p class="text-xs text-gray-400">Head Admin</p>
          </div>
          <div class="p-4 rounded-lg bg-[#071826] text-center">
            <div class="w-16 h-16 bg-gray-700 rounded-full mx-auto"></div>
            <h4 class="mt-2 font-semibold">Mod_Joao</h4>
            <p class="text-xs text-gray-400">Moderador</p>
          </div>
          <div class="p-4 rounded-lg bg-[#071826] text-center">
            <div class="w-16 h-16 bg-gray-700 rounded-full mx-auto"></div>
            <h4 class="mt-2 font-semibold">EventoBR</h4>
            <p class="text-xs text-gray-400">Organizador</p>
          </div>
        </div>
      </div>
    </section>

    <!-- RANKING -->
    <section id="ranking" class="mt-8 glass p-6 rounded-2xl shadow-xl">
      <h2 class="text-2xl font-bold neon">🏆 Ranking PvP</h2>
      <p class="text-sm text-gray-400 mt-2">Atualizado automaticamente se o servidor oferecer API. Caso contrário, atualize manualmente.</p>

      <div class="mt-4 overflow-x-auto">
        <table class="min-w-full text-sm text-left">
          <thead>
            <tr class="text-gray-400 border-b border-gray-800">
              <th class="py-3 px-3">Posição</th>
              <th class="py-3 px-3">Jogador</th>
              <th class="py-3 px-3">Vitórias</th>
              <th class="py-3 px-3">Derrotas</th>
              <th class="py-3 px-3">K/D</th>
            </tr>
          </thead>
          <tbody id="ranking-table" class="text-gray-200">
            <!-- Placeholder rows -->
            <tr class="border-b border-gray-800"><td class="py-2 px-3">1</td><td class="py-2 px-3">PlayerOne</td><td class="py-2 px-3">220</td><td class="py-2 px-3">34</td><td class="py-2 px-3">6.47</td></tr>
            <tr class="border-b border-gray-800"><td class="py-2 px-3">2</td><td class="py-2 px-3">SharpShooter</td><td class="py-2 px-3">195</td><td class="py-2 px-3">50</td><td class="py-2 px-3">3.90</td></tr>
            <tr class="border-b border-gray-800"><td class="py-2 px-3">3</td><td class="py-2 px-3">NinjaBR</td><td class="py-2 px-3">170</td><td class="py-2 px-3">45</td><td class="py-2 px-3">3.77</td></tr>
          </tbody>
        </table>
      </div>
    </section>

    <!-- DISCORD / COMUNIDADE -->
    <section id="discord" class="mt-8 glass p-6 rounded-2xl shadow-xl">
      <h2 class="text-2xl font-bold neon">💬 Comunidade</h2>
      <p class="text-sm text-gray-300 mt-2">Junte-se ao nosso Discord para suporte, eventos e equipe. Link abaixo:</p>
      <div class="mt-4 flex gap-3 items-center">
        <a href="https://discord.gg/seu-link-aqui" target="_blank" class="px-4 py-2 bg-[#5865F2] rounded-lg font-semibold">Entrar no Discord</a>
        <button id="copy-discord" class="px-3 py-2 border rounded-md">Copiar link</button>
      </div>
    </section>

  </main>

  <footer class="max-w-6xl mx-auto px-6 pb-10 text-center text-sm text-gray-500">
    © Once Human — Servidor PvP • Desenvolvido com ❤️
  </footer>

  <!-- SCRIPTS: small interactivity + example of dynamic fetch endpoints -->
  <script>
    // --- CONFIG (edite conforme seu servidor) ---
    const CONFIG = {
      serverIP: 'play.oncehuman.br',
      apiStatus: '/api/status',    // substituir pela sua api real: ex '/api/server/status'
      apiRanking: '/api/ranking'   // substituir pela sua api real
    };

    // Populate IP
    document.getElementById('server-ip').textContent = CONFIG.serverIP;

    // Copy discord
    document.getElementById('copy-discord').addEventListener('click', () => {
      navigator.clipboard.writeText('https://discord.gg/seu-link-aqui').then(() => {
        alert('Link do Discord copiado!');
      });
    });

    // Example: toggle stats section (fetch status from API if available)
    document.getElementById('stats-toggle').addEventListener('click', async () => {
      await fetchServerStatus();
      window.scrollTo({ top: 0, behavior: 'smooth' });
    });

    // Try fetching server status from CONFIG.apiStatus. If the endpoint is not available, fallback to randomized demo values.
    async function fetchServerStatus() {
      const playersEl = document.getElementById('players-online');
      const pingEl = document.getElementById('server-ping');
      const top3El = document.getElementById('top-3');

      try {
        const res = await fetch(CONFIG.apiStatus);
        if (!res.ok) throw new Error('no api');
        const data = await res.json();
        playersEl.textContent = data.online ?? '—';
        pingEl.textContent = data.ping ?? '—';
        // assume data.top is array of top player names
        top3El.innerHTML = (data.top || ['—','—','—']).slice(0,3).map(p => `<li>${p}</li>`).join('');
      } catch (err) {
        // fallback demo
        playersEl.textContent = Math.floor(Math.random()*120 + 10);
        pingEl.textContent = Math.floor(Math.random()*60 + 30);
        top3El.innerHTML = '<li>PlayerOne</li><li>SharpShooter</li><li>NinjaBR</li>';
      }
    }

    // Ranking fetch: tries to replace placeholder table if API exists
    async function fetchRanking() {
      const tbody = document.getElementById('ranking-table');
      try {
        const res = await fetch(CONFIG.apiRanking);
        if (!res.ok) throw new Error('no rank api');
        const list = await res.json(); // expect array of {position, name, wins, losses, kd}
        tbody.innerHTML = list.map(p => `\n          <tr class="border-b border-gray-800">\n            <td class="py-2 px-3">${p.position}</td>\n            <td class="py-2 px-3">${p.name}</td>\n            <td class="py-2 px-3">${p.wins}</td>\n            <td class="py-2 px-3">${p.losses}</td>\n            <td class="py-2 px-3">${p.kd}</td>\n          </tr>`).join('');
      } catch (err) {
        // keep demo rows
      }
    }

    // Initial fetch attempts
    fetchServerStatus();
    fetchRanking();

    // Connect button tutorial
    document.getElementById('connect-btn').addEventListener('click', () => {
      alert('Tutorial de conexão:\n1) Abra o launcher do Once Human.\n2) Vá em "Conectar por IP" e cole: ' + CONFIG.serverIP + '\n3) Divirta-se!');
    });

  </script>
</body>
</html>
