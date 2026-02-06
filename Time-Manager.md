<!doctype html>
<html lang="fr">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>TimeManager — Wiki</title>
  <style>
    :root{
      --bg:#0b0f19;
      --panel:#0f172a;
      --panel2:#111c36;
      --text:#e5e7eb;
      --muted:#a3a3a3;
      --border:#223155;
      --accent:#60a5fa;
      --ok:#34d399;
      --warn:#fbbf24;
      --danger:#fb7185;
      --code:#0b1223;
      --shadow: 0 10px 30px rgba(0,0,0,.35);
      --radius: 14px;
      --mono: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace;
      --sans: ui-sans-serif, system-ui, -apple-system, Segoe UI, Roboto, Helvetica, Arial, "Apple Color Emoji","Segoe UI Emoji";
    }
    *{ box-sizing:border-box; }
    body{
      margin:0;
      font-family:var(--sans);
      background: radial-gradient(1200px 800px at 20% -10%, rgba(96,165,250,.22), transparent 60%),
                  radial-gradient(900px 700px at 120% 20%, rgba(52,211,153,.12), transparent 60%),
                  var(--bg);
      color:var(--text);
      line-height:1.55;
    }
    a{ color:var(--accent); text-decoration:none; }
    a:hover{ text-decoration:underline; }
    code, pre{ font-family:var(--mono); }
    .wrap{
      max-width:1200px;
      margin:0 auto;
      padding:28px 18px 60px;
    }
    header{
      display:flex;
      gap:14px;
      align-items:flex-start;
      justify-content:space-between;
      padding:18px 18px 16px;
      border:1px solid var(--border);
      background: linear-gradient(180deg, rgba(17,28,54,.95), rgba(15,23,42,.9));
      border-radius: var(--radius);
      box-shadow: var(--shadow);
    }
    .title{
      display:flex;
      flex-direction:column;
      gap:6px;
    }
    .title h1{
      margin:0;
      font-size:22px;
      letter-spacing:.2px;
    }
    .subtitle{
      margin:0;
      color:var(--muted);
      font-size:14px;
      max-width:72ch;
    }
    .badges{
      display:flex;
      flex-wrap:wrap;
      gap:8px;
      justify-content:flex-end;
      align-items:center;
    }
    .badge{
      border:1px solid var(--border);
      background: rgba(11,18,35,.65);
      padding:6px 10px;
      border-radius:999px;
      font-size:12px;
      color:var(--text);
      white-space:nowrap;
    }
    .badge strong{ font-weight:600; }
    .layout{
      display:grid;
      grid-template-columns: 310px 1fr;
      gap:18px;
      margin-top:18px;
    }
    @media (max-width: 980px){
      .layout{ grid-template-columns: 1fr; }
    }
    .sidebar{
      position:sticky;
      top:16px;
      height:fit-content;
      border:1px solid var(--border);
      border-radius: var(--radius);
      background: rgba(15,23,42,.88);
      box-shadow: var(--shadow);
      overflow:hidden;
    }
    .sidebar .top{
      padding:14px 14px 10px;
      border-bottom:1px solid var(--border);
      background: rgba(17,28,54,.65);
    }
    .search{
      display:flex;
      gap:8px;
      align-items:center;
    }
    .search input{
      width:100%;
      padding:10px 12px;
      border-radius: 12px;
      border:1px solid var(--border);
      background: rgba(11,18,35,.7);
      color:var(--text);
      outline:none;
    }
    .search input::placeholder{ color:#7b88a8; }
    .nav{
      padding:10px;
      display:flex;
      flex-direction:column;
      gap:8px;
    }
    .nav button{
      width:100%;
      text-align:left;
      border:1px solid transparent;
      background: transparent;
      color:var(--text);
      padding:10px 12px;
      border-radius: 12px;
      cursor:pointer;
      font-size:14px;
      display:flex;
      justify-content:space-between;
      align-items:center;
      gap:10px;
    }
    .nav button:hover{
      background: rgba(96,165,250,.08);
      border-color: rgba(96,165,250,.18);
    }
    .nav button[aria-selected="true"]{
      background: rgba(96,165,250,.14);
      border-color: rgba(96,165,250,.25);
      box-shadow: inset 0 0 0 1px rgba(96,165,250,.06);
    }
    .nav .k{
      color:var(--muted);
      font-size:12px;
      border:1px solid var(--border);
      border-radius:8px;
      padding:2px 7px;
      background: rgba(11,18,35,.55);
      font-family: var(--mono);
    }

    main{
      border:1px solid var(--border);
      border-radius: var(--radius);
      background: rgba(15,23,42,.88);
      box-shadow: var(--shadow);
      overflow:hidden;
    }
    .page{
      display:none;
      padding:22px 22px 26px;
      border-top:1px solid rgba(34,49,85,.45);
    }
    .page.active{ display:block; }
    .page h2{
      margin:0 0 8px;
      font-size:20px;
    }
    .page p{ margin: 8px 0 12px; color: #d8dee9; }
    .muted{ color: var(--muted); }
    .hr{
      height:1px; background: rgba(34,49,85,.6); margin:18px 0;
    }

    .callout{
      border:1px solid rgba(96,165,250,.28);
      background: rgba(96,165,250,.10);
      padding:12px 12px;
      border-radius: 14px;
      margin: 12px 0 14px;
    }
    .callout strong{ color:#dbeafe; }
    .callout.ok{ border-color: rgba(52,211,153,.28); background: rgba(52,211,153,.10); }
    .callout.ok strong{ color:#d1fae5; }
    .callout.warn{ border-color: rgba(251,191,36,.35); background: rgba(251,191,36,.10); }
    .callout.warn strong{ color:#fff7ed; }

    .grid{
      display:grid;
      grid-template-columns: 1fr 1fr;
      gap:12px;
      margin-top:10px;
    }
    @media (max-width: 860px){ .grid{ grid-template-columns:1fr; } }
    .card{
      border:1px solid rgba(34,49,85,.7);
      background: rgba(11,18,35,.55);
      border-radius: 14px;
      padding:14px 14px;
    }
    .card h3{
      margin:0 0 6px;
      font-size:15px;
      letter-spacing:.2px;
    }
    .card ul{ margin:10px 0 0 18px; color:#d8dee9; }
    .card li{ margin:6px 0; }
    .table{
      width:100%;
      border-collapse:separate;
      border-spacing:0;
      overflow:hidden;
      border-radius: 14px;
      border:1px solid rgba(34,49,85,.7);
      background: rgba(11,18,35,.55);
      margin: 12px 0 14px;
    }
    .table th, .table td{
      padding:10px 12px;
      border-bottom:1px solid rgba(34,49,85,.55);
      vertical-align:top;
      text-align:left;
      font-size:14px;
    }
    .table th{
      background: rgba(17,28,54,.65);
      color:#eaf2ff;
      font-weight:600;
    }
    .table tr:last-child td{ border-bottom:none; }

    .pill{
      display:inline-block;
      padding:2px 8px;
      border-radius:999px;
      font-size:12px;
      border:1px solid rgba(34,49,85,.75);
      background: rgba(11,18,35,.65);
      color:#dbeafe;
      margin-right:6px;
      white-space:nowrap;
    }
    .pill.ok{ color:#d1fae5; border-color: rgba(52,211,153,.35); background: rgba(52,211,153,.10); }
    .pill.warn{ color:#fff7ed; border-color: rgba(251,191,36,.40); background: rgba(251,191,36,.10); }

    pre{
      background: var(--code);
      border:1px solid rgba(34,49,85,.7);
      border-radius: 14px;
      padding:12px 12px;
      overflow:auto;
      margin: 10px 0 14px;
    }
    .mini{
      font-size:12px;
      color:var(--muted);
      margin-top:6px;
    }
    .footer{
      margin-top:18px;
      padding:14px 18px;
      border-top:1px solid rgba(34,49,85,.5);
      background: rgba(17,28,54,.45);
      display:flex;
      gap:10px;
      justify-content:space-between;
      flex-wrap:wrap;
      color:var(--muted);
      font-size:12px;
    }
    .kbd{
      font-family: var(--mono);
      border:1px solid rgba(34,49,85,.9);
      background: rgba(11,18,35,.7);
      padding:2px 6px;
      border-radius: 8px;
      color:#cbd5e1;
    }
  </style>
</head>

<body>
  <div class="wrap">
    <header>
      <div class="title">
        <h1>TimeManager — Wiki</h1>
        <p class="subtitle">
          Pointage, gestion des équipes et des collaborateurs, avec authentification
          <strong>Active Directory (LDAPS)</strong> et logique métier <strong>côté backend</strong> (RBAC + audit + DB).
        </p>
      </div>
      <div class="badges" aria-label="badges">
        <span class="badge"><strong>Frontend</strong> React + Vite</span>
        <span class="badge"><strong>Backend</strong> Node.js + Express</span>
        <span class="badge"><strong>DB</strong> MariaDB + Prisma</span>
        <span class="badge"><strong>Reverse Proxy</strong> Nginx</span>
        <span class="badge"><strong>Auth</strong> AD / LDAPS</span>
      </div>
    </header>

    <div class="layout">
      <aside class="sidebar" aria-label="navigation">
        <div class="top">
          <div class="search">
            <input id="search" type="search" placeholder="Rechercher… (ex: /clocks, provisioning, RBAC)" aria-label="rechercher" />
          </div>
          <div class="mini">Astuce : <span class="kbd">Ctrl</span> + <span class="kbd">K</span> pour focus la recherche</div>
        </div>

        <nav class="nav" id="nav">
          <button data-page="fonctionnel" aria-selected="true">
            Fonctionnel <span class="k">F</span>
          </button>
          <button data-page="technique" aria-selected="false">
            Technique <span class="k">T</span>
          </button>
          <button data-page="api" aria-selected="false">
            API <span class="k">A</span>
          </button>
          <button data-page="db" aria-selected="false">
            Modèle DB <span class="k">D</span>
          </button>
          <button data-page="deploy" aria-selected="false">
            Déploiement <span class="k">P</span>
          </button>
          <button data-page="flows" aria-selected="false">
            Flux <span class="k">X</span>
          </button>
        </nav>
      </aside>

      <main>
        <!-- PAGE: FONCTIONNEL -->
        <section class="page active" id="page-fonctionnel" data-title="Fonctionnel">
          <h2>Documentation fonctionnelle</h2>
          <p class="muted">
            Périmètre produit, rôles, règles de provisioning/synchronisation, pointage, équipes, employés et routes UI.
          </p>

          <div class="callout ok">
            <strong>Objectif</strong><br />
            TimeManager permet le pointage, la gestion des équipes et des collaborateurs, avec authentification AD et gestion métier côté backend.
          </div>

          <h3>Rôles</h3>
          <table class="table">
            <thead>
              <tr>
                <th style="width:180px">Rôle</th>
                <th>Périmètre</th>
                <th>Droits clés</th>
              </tr>
            </thead>
            <tbody>
              <tr>
                <td><span class="pill ok">ADMIN</span></td>
                <td>Global</td>
                <td>Accès complet, création d’équipes, provisioning d’utilisateurs, suppression.</td>
              </tr>
              <tr>
                <td><span class="pill">MANAGER</span></td>
                <td>Périmètre / équipe</td>
                <td>Gestion des employés de son périmètre, gestion des équipes associées.</td>
              </tr>
              <tr>
                <td><span class="pill">EMPLOYEE</span></td>
                <td>Personnel</td>
                <td>Pointage et consultation personnelles.</td>
              </tr>
            </tbody>
          </table>

          <h3>Authentification</h3>
          <div class="grid">
            <div class="card">
              <h3>Principe</h3>
              <ul>
                <li>Authentification via <strong>Active Directory (LDAPS)</strong></li>
                <li>Rôles mappés aux <strong>groupes AD</strong></li>
                <li>JWT délivré par le backend pour consommer l’API</li>
              </ul>
            </div>
            <div class="card">
              <h3>Règles d’accès</h3>
              <ul>
                <li>Un utilisateur AD ne peut pas se connecter tant qu’il n’est pas <strong>provisionné</strong></li>
                <li>Exception : les <strong>admins</strong> peuvent se connecter même si non provisionnés</li>
              </ul>
            </div>
          </div>

          <div class="hr"></div>

          <h3>Provisioning utilisateur</h3>
          <div class="card">
            <ul>
              <li>Un admin/manager crée un <strong>profil applicatif</strong> via “Créer un utilisateur”.</li>
              <li>Sélection dans la liste des <strong>comptes AD synchronisés</strong>.</li>
              <li>Saisie du <strong>contrat</strong> et des <strong>horaires</strong>.</li>
              <li>Option : ajout à une équipe.</li>
              <li>Après provisioning, l’utilisateur peut se connecter (<code>isProvisioned=true</code>).</li>
            </ul>
          </div>

          <h3>Synchronisation AD</h3>
          <div class="grid">
            <div class="card">
              <h3>Automatique</h3>
              <ul>
                <li>Synchronisation toutes les <strong>2 minutes</strong></li>
              </ul>
            </div>
            <div class="card">
              <h3>Manuelle</h3>
              <ul>
                <li>Endpoint admin dédié (sync à la demande)</li>
              </ul>
            </div>
          </div>
          <div class="callout warn">
            <strong>Règles de cohérence</strong><br />
            Les comptes supprimés AD sont désactivés localement. Les comptes supprimés localement restent visibles dans “Créer un utilisateur” pour restauration.
          </div>

          <h3>Pointage</h3>
          <div class="card">
            <ul>
              <li>Clock-in / Clock-out via UI.</li>
              <li>Règles horaires appliquées côté backend.</li>
              <li>Auto clock-out si dépassement.</li>
              <li>Calcul du retard et de l’assiduité.</li>
            </ul>
          </div>

          <h3>Équipes</h3>
          <div class="card">
            <ul>
              <li>Admin crée une équipe en choisissant un <strong>manager unique</strong>.</li>
              <li>Sélection d’employés via liste déroulante multi-sélection.</li>
              <li>Manager peut gérer ses équipes.</li>
            </ul>
          </div>

          <h3>Gestion employés</h3>
          <div class="card">
            <ul>
              <li>Liste des employés provisionnés.</li>
              <li>Les managers ne voient pas les comptes manager/admin.</li>
              <li>Détail employé avec modification des horaires et contrat.</li>
              <li>Suppression en soft-delete (reste en DB).</li>
            </ul>
          </div>

          <h3>UI / Pages</h3>
          <table class="table">
            <thead>
              <tr>
                <th style="width:320px">Route</th>
                <th>Description</th>
              </tr>
            </thead>
            <tbody>
              <tr><td><code>/</code></td><td>Landing</td></tr>
              <tr><td><code>/sign-in</code></td><td>Login AD</td></tr>
              <tr><td><code>/dashboard</code></td><td>KPIs + actions</td></tr>
              <tr><td><code>/profile</code></td><td>Profil</td></tr>
              <tr><td><code>/dashboard/members</code></td><td>Liste employés</td></tr>
              <tr><td><code>/dashboard/members/:id</code></td><td>Détail employé</td></tr>
              <tr><td><code>/dashboard/members/create</code></td><td>Provisioning</td></tr>
              <tr><td><code>/dashboard/teams</code></td><td>Liste équipes</td></tr>
              <tr><td><code>/dashboard/teams/createteam</code></td><td>Création équipe</td></tr>
            </tbody>
          </table>

          <div class="footer">
            <div>Page : <strong>Fonctionnel</strong></div>
            <div>Navigation : utilisez le menu à gauche</div>
          </div>
        </section>

        <!-- PAGE: TECHNIQUE -->
        <section class="page" id="page-technique" data-title="Technique">
          <h2>Documentation technique</h2>
          <p class="muted">Stack, responsabilités, schéma logique et conventions d’implémentation.</p>

          <h3>Stack</h3>
          <table class="table">
            <thead>
              <tr>
                <th>Composant</th>
                <th>Technologie</th>
                <th>Rôle</th>
              </tr>
            </thead>
            <tbody>
              <tr><td>Frontend</td><td>React + Vite</td><td>SPA / UI</td></tr>
              <tr><td>Backend</td><td>Node.js + Express</td><td>API REST + logique métier</td></tr>
              <tr><td>DB</td><td>MariaDB</td><td>Persistance (source de vérité)</td></tr>
              <tr><td>ORM</td><td>Prisma</td><td>Schéma / migrations</td></tr>
              <tr><td>Reverse proxy</td><td>Nginx</td><td>Routage <code>/</code> et <code>/api</code></td></tr>
              <tr><td>SMTP test</td><td>Mailpit</td><td>Tests (optionnel)</td></tr>
            </tbody>
          </table>

          <h3>Architecture</h3>
          <div class="grid">
            <div class="card">
              <h3>AD</h3>
              <ul>
                <li>Identité et authentification (LDAPS)</li>
                <li>Groupes AD → rôles applicatifs</li>
              </ul>
            </div>
            <div class="card">
              <h3>Backend</h3>
              <ul>
                <li>Vérité métier + DB</li>
                <li>RBAC (contrôle d’accès)</li>
                <li>Audit (actions sensibles)</li>
              </ul>
            </div>
          </div>
          <div class="card" style="margin-top:12px;">
            <h3>Frontend</h3>
            <ul>
              <li>UI uniquement</li>
              <li>Pas de logique métier critique côté client</li>
              <li>Consommation de l’API via JWT</li>
            </ul>
          </div>

          <h3>Schéma logique</h3>
          <pre><code>[Frontend] -- JWT --> [Backend API] --> [MariaDB]
                     |
                     +--> [Active Directory (LDAPS)]  (login + sync)</code></pre>

          <div class="callout ok">
            <strong>Convention</strong><br/>
            Toute règle métier (horaires, clock-in/out, KPI, droits) est appliquée côté backend. Le frontend ne fait que piloter et afficher.
          </div>

          <div class="footer">
            <div>Page : <strong>Technique</strong></div>
            <div>Astuce : recherche en haut à gauche</div>
          </div>
        </section>

        <!-- PAGE: API -->
        <section class="page" id="page-api" data-title="API">
          <h2>API</h2>
          <p class="muted">Liste des endpoints et regroupements fonctionnels.</p>

          <h3>Auth</h3>
          <table class="table">
            <thead><tr><th style="width:240px">Méthode</th><th>Endpoint</th><th>But</th></tr></thead>
            <tbody>
              <tr><td><span class="pill">POST</span></td><td><code>/auth/login</code></td><td>Login AD (LDAPS) + JWT</td></tr>
              <tr><td><span class="pill">POST</span></td><td><code>/auth/refresh</code></td><td>Renouvellement token</td></tr>
              <tr><td><span class="pill">POST</span></td><td><code>/auth/logout</code></td><td>Déconnexion</td></tr>
              <tr><td><span class="pill">GET</span></td><td><code>/auth/me</code></td><td>Infos utilisateur courant</td></tr>
            </tbody>
          </table>

          <h3>Users</h3>
          <table class="table">
            <thead><tr><th style="width:240px">Méthode</th><th>Endpoint</th><th>But</th></tr></thead>
            <tbody>
              <tr><td><span class="pill">GET</span></td><td><code>/users</code></td><td>Liste utilisateurs (RBAC)</td></tr>
              <tr><td><span class="pill">GET</span></td><td><code>/users/:id</code></td><td>Détail utilisateur</td></tr>
              <tr><td><span class="pill">PUT</span></td><td><code>/users/:id</code></td><td>Modifier contrat / horaires / équipe</td></tr>
              <tr><td><span class="pill warn">DELETE</span></td><td><code>/users/:id</code></td><td>Soft delete</td></tr>
              <tr><td><span class="pill">POST</span></td><td><code>/users/:id/provision</code></td><td>Provisioning (activation applicative)</td></tr>
            </tbody>
          </table>

          <h3>Teams</h3>
          <table class="table">
            <thead><tr><th style="width:240px">Méthode</th><th>Endpoint</th><th>But</th></tr></thead>
            <tbody>
              <tr><td><span class="pill">GET</span></td><td><code>/teams</code></td><td>Liste équipes (RBAC)</td></tr>
              <tr><td><span class="pill">POST</span></td><td><code>/teams</code></td><td>Créer équipe</td></tr>
              <tr><td><span class="pill">PUT</span></td><td><code>/teams/:id</code></td><td>Modifier équipe / membres</td></tr>
              <tr><td><span class="pill warn">DELETE</span></td><td><code>/teams/:id</code></td><td>Supprimer équipe</td></tr>
            </tbody>
          </table>

          <h3>Clocks</h3>
          <table class="table">
            <thead><tr><th style="width:240px">Méthode</th><th>Endpoint</th><th>But</th></tr></thead>
            <tbody>
              <tr><td><span class="pill">POST</span></td><td><code>/clocks</code></td><td>Clock-in / Clock-out (règles backend)</td></tr>
              <tr><td><span class="pill">GET</span></td><td><code>/clocks</code></td><td>Liste clocks (RBAC)</td></tr>
              <tr><td><span class="pill">GET</span></td><td><code>/users/:id/clocks</code></td><td>Clocks d’un utilisateur</td></tr>
            </tbody>
          </table>

          <h3>Reports</h3>
          <table class="table">
            <thead><tr><th style="width:240px">Méthode</th><th>Endpoint</th><th>But</th></tr></thead>
            <tbody>
              <tr><td><span class="pill">GET</span></td><td><code>/reports</code></td><td>KPIs / reporting (période, équipe, user)</td></tr>
            </tbody>
          </table>

          <h3>Admin</h3>
          <table class="table">
            <thead><tr><th style="width:240px">Méthode</th><th>Endpoint</th><th>But</th></tr></thead>
            <tbody>
              <tr><td><span class="pill">POST</span></td><td><code>/admin/sync-ad</code></td><td>Synchronisation AD manuelle</td></tr>
              <tr><td><span class="pill warn">POST</span></td><td><code>/admin/reset</code></td><td>Reset données (si prévu)</td></tr>
              <tr><td><span class="pill">POST</span></td><td><code>/admin/seed</code></td><td>Seed/données de test</td></tr>
            </tbody>
          </table>

          <div class="footer">
            <div>Page : <strong>API</strong></div>
            <div>Fichier de référence : <code>index.js</code></div>
          </div>
        </section>

        <!-- PAGE: DB -->
        <section class="page" id="page-db" data-title="Modèle DB">
          <h2>Modèle de données (Prisma)</h2>
          <p class="muted">Entités et champs principaux. Référence : <code>prisma/schema.prisma</code></p>

          <h3>Entités</h3>
          <div class="grid">
            <div class="card">
              <h3>User</h3>
              <ul>
                <li><strong>Identité :</strong> username, displayName, roles</li>
                <li><strong>RH :</strong> contractType</li>
                <li><strong>Horaires :</strong> scheduleAmStart/End, schedulePmStart/End</li>
                <li><strong>Statuts :</strong> isActive, isDeleted, isProvisioned</li>
              </ul>
            </div>
            <div class="card">
              <h3>Team / TeamMember</h3>
              <ul>
                <li>Team : name, managerId</li>
                <li>TeamMember : teamId + userId</li>
              </ul>
            </div>
          </div>
          <div class="grid" style="margin-top:12px;">
            <div class="card">
              <h3>Clock</h3>
              <ul>
                <li>userId</li>
                <li>clockInAt, clockOutAt</li>
                <li>lateMinutes, workedMinutes</li>
                <li>source (manual/auto)</li>
              </ul>
            </div>
            <div class="card">
              <h3>AuditLog</h3>
              <ul>
                <li>actorUserId</li>
                <li>action (ex: PROVISION_USER, UPDATE_TEAM)</li>
                <li>targetType, targetId, meta JSON</li>
                <li>createdAt</li>
              </ul>
            </div>
          </div>

          <div class="callout ok">
            <strong>Principe</strong><br/>
            AD = identité & rôles. DB = vérité métier (provisioning, horaires, équipes, clocks, audit).
          </div>

          <div class="footer">
            <div>Page : <strong>Modèle DB</strong></div>
            <div>Référence : <code>prisma/schema.prisma</code></div>
          </div>
        </section>

        <!-- PAGE: DEPLOY -->
        <section class="page" id="page-deploy" data-title="Déploiement">
          <h2>Configuration & Déploiement</h2>
          <p class="muted">Fichiers, variables, compose et migrations.</p>

          <h3>Fichiers</h3>
          <div class="card">
            <ul>
              <li><code>compose.yml</code></li>
              <li><code>.env</code></li>
            </ul>
          </div>

          <h3>Variables clés</h3>
          <table class="table">
            <thead><tr><th style="width:240px">Catégorie</th><th>Variables</th><th>Notes</th></tr></thead>
            <tbody>
              <tr>
                <td><span class="pill">LDAP</span></td>
                <td><code>LDAP_*</code></td>
                <td>Bind, Base DN, filtres, URL LDAPS</td>
              </tr>
              <tr>
                <td><span class="pill">JWT</span></td>
                <td><code>JWT_SECRET</code>, <code>JWT_TTL_MINUTES</code></td>
                <td>Secret fort + TTL cohérent</td>
              </tr>
              <tr>
                <td><span class="pill">Sync AD</span></td>
                <td><code>AD_SYNC_ENABLED</code>, <code>AD_SYNC_INTERVAL_MINUTES</code></td>
                <td>Auto-sync + fréquence</td>
              </tr>
              <tr>
                <td><span class="pill">DB</span></td>
                <td>Variables MariaDB</td>
                <td>Host, user, pass, db</td>
              </tr>
            </tbody>
          </table>

          <h3>Migrations</h3>
          <p>Exemple de commande :</p>
          <pre><code>docker compose exec backend npx prisma db push --schema /app/prisma/schema.prisma</code></pre>

          <div class="callout warn">
            <strong>Bonne pratique</strong><br/>
            En production, privilégier <code>prisma migrate deploy</code> avec des migrations versionnées plutôt que <code>db push</code>.
          </div>

          <div class="footer">
            <div>Page : <strong>Déploiement</strong></div>
            <div>Compose + .env</div>
          </div>
        </section>

        <!-- PAGE: FLOWS -->
        <section class="page" id="page-flows" data-title="Flux">
          <h2>Flux principaux</h2>
          <p class="muted">Scénarios de bout en bout (login, provisioning, sync AD).</p>

          <h3>Login</h3>
          <div class="card">
            <ol style="margin:10px 0 0 18px; color:#d8dee9;">
              <li>L’utilisateur saisit ses identifiants AD</li>
              <li>Backend : bind LDAPS + récupération des groupes</li>
              <li>Mapping rôles</li>
              <li>Vérifie <code>isProvisioned</code> (sauf ADMIN)</li>
              <li>Renvoie JWT + infos user</li>
            </ol>
          </div>

          <h3>Provisioning</h3>
          <div class="card">
            <ol style="margin:10px 0 0 18px; color:#d8dee9;">
              <li>Admin/Manager sélectionne un utilisateur AD synchronisé</li>
              <li>Saisit contrat + horaires + équipe</li>
              <li>Backend : <code>POST /users/:id/provision</code></li>
              <li><code>isProvisioned = true</code></li>
            </ol>
          </div>

          <h3>Sync AD</h3>
          <div class="card">
            <ol style="margin:10px 0 0 18px; color:#d8dee9;">
              <li>Backend utilise un compte de service LDAP</li>
              <li>Lecture des comptes cibles (OU / filtre)</li>
              <li>Upsert / refresh en DB</li>
              <li>Désactivation locale des absents (ou supprimés AD)</li>
            </ol>
          </div>

          <div class="footer">
            <div>Page : <strong>Flux</strong></div>
            <div>Scénarios end-to-end</div>
          </div>
        </section>
      </main>
    </div>
  </div>

  <script>
    (function(){
      const nav = document.getElementById('nav');
      const buttons = Array.from(nav.querySelectorAll('button[data-page]'));
      const pages = {
        fonctionnel: document.getElementById('page-fonctionnel'),
        technique: document.getElementById('page-technique'),
        api: document.getElementById('page-api'),
        db: document.getElementById('page-db'),
        deploy: document.getElementById('page-deploy'),
        flows: document.getElementById('page-flows'),
      };

      function setPage(key){
        Object.entries(pages).forEach(([k, el])=>{
          el.classList.toggle('active', k === key);
        });
        buttons.forEach(btn=>{
          const selected = btn.dataset.page === key;
          btn.setAttribute('aria-selected', selected ? 'true' : 'false');
        });
        history.replaceState(null, "", "#"+key);
      }

      buttons.forEach(btn=>{
        btn.addEventListener('click', ()=> setPage(btn.dataset.page));
      });

      // Hash routing
      const initial = (location.hash || "").replace("#","").trim();
      if(initial && pages[initial]) setPage(initial);

      // Search
      const input = document.getElementById('search');
      const allText = Object.entries(pages).map(([k, el])=>({k, el, text: el.innerText.toLowerCase()}));

      input.addEventListener('input', ()=>{
        const q = input.value.trim().toLowerCase();
        if(!q){
          // reset: keep current selection
          return;
        }
        // pick best match page
        let best = null;
        for(const item of allText){
          const idx = item.text.indexOf(q);
          if(idx !== -1){
            if(!best || idx < best.idx){
              best = { key: item.k, idx };
            }
          }
        }
        if(best) setPage(best.key);
      });

      // Ctrl+K focus search
      window.addEventListener('keydown', (e)=>{
        if((e.ctrlKey || e.metaKey) && e.key.toLowerCase() === 'k'){
          e.preventDefault();
          input.focus();
        }
      });
    })();
  </script>
</body>
</html>
