<html><body>
<!--StartFragment--><h1 data-start="250" data-end="309">🕒 Time Manager – Documentation Fonctionnelle &amp; Technique</h1>
<h2 data-start="311" data-end="331">📌 Vue d’ensemble</h2>
<p data-start="333" data-end="512"><strong data-start="333" data-end="349">Time Manager</strong> est une application web interne de <strong data-start="385" data-end="440">gestion du pointage et du suivi du temps de travail</strong>, intégrée à <strong data-start="453" data-end="473">Active Directory</strong> pour l’authentification et les droits.</p>
<ul data-start="514" data-end="742">
<li data-start="514" data-end="558">
<p data-start="516" data-end="558">Authentification <strong data-start="533" data-end="558">100 % AD (LDAP/LDAPS)</strong></p>
</li>
<li data-start="559" data-end="599">
<p data-start="561" data-end="599">Application <strong data-start="573" data-end="599">stateless côté backend</strong></p>
</li>
<li data-start="600" data-end="663">
<p data-start="602" data-end="663">Données fonctionnelles stockées <strong data-start="634" data-end="663">localement (localStorage)</strong></p>
</li>
<li data-start="664" data-end="742">
<p data-start="666" data-end="742">Stack légère, pensée pour un <strong data-start="695" data-end="742">déploiement rapide en environnement interne</strong></p>
</li>
</ul>
<hr data-start="744" data-end="747">
<h2 data-start="749" data-end="774">🧭 Navigation &amp; Routes</h2>
<h3 data-start="776" data-end="798"><code data-start="780" data-end="783">/</code> – Landing Page</h3>
<ul data-start="799" data-end="876">
<li data-start="799" data-end="818">
<p data-start="801" data-end="818">Message d’accueil</p>
</li>
<li data-start="819" data-end="846">
<p data-start="821" data-end="846">Bouton <strong data-start="828" data-end="846">“Se connecter”</strong></p>
</li>
<li data-start="847" data-end="876">
<p data-start="849" data-end="876">Redirection vers <code data-start="866" data-end="876">/sign-in</code></p>
</li>
</ul>
<hr data-start="878" data-end="881">
<h3 data-start="883" data-end="909"><code data-start="887" data-end="897">/sign-in</code> – Connexion</h3>
<ul data-start="910" data-end="1122">
<li data-start="910" data-end="946">
<p data-start="912" data-end="946">Formulaire <strong data-start="923" data-end="946">username / password</strong></p>
</li>
<li data-start="947" data-end="983">
<p data-start="949" data-end="983">Appel API : <code data-start="961" data-end="983">POST /api/auth/login</code></p>
</li>
<li data-start="984" data-end="1047">
<p data-start="986" data-end="1000">Récupération :</p>
<ul data-start="1003" data-end="1047">
<li data-start="1003" data-end="1008">
<p data-start="1005" data-end="1008">JWT</p>
</li>
<li data-start="1011" data-end="1018">
<p data-start="1013" data-end="1018">rôles</p>
</li>
<li data-start="1021" data-end="1030">
<p data-start="1023" data-end="1030">équipes</p>
</li>
<li data-start="1033" data-end="1047">
<p data-start="1035" data-end="1047">utilisateurs</p>
</li>
</ul>
</li>
<li data-start="1048" data-end="1078">
<p data-start="1050" data-end="1078">Stockage dans <code data-start="1064" data-end="1078">localStorage</code></p>
</li>
<li data-start="1079" data-end="1122">
<p data-start="1081" data-end="1122">Redirection automatique vers <code data-start="1110" data-end="1122">/dashboard</code></p>
</li>
</ul>
<hr data-start="1124" data-end="1127">
<h3 data-start="1129" data-end="1163"><code data-start="1133" data-end="1145">/dashboard</code> – Tableau de bord</h3>
<ul data-start="1164" data-end="1638">
<li data-start="1164" data-end="1199">
<p data-start="1166" data-end="1199">Informations utilisateur &amp; équipe</p>
</li>
<li data-start="1200" data-end="1289">
<p data-start="1202" data-end="1224"><strong data-start="1202" data-end="1224">Filtres de période</strong></p>
<ul data-start="1227" data-end="1289">
<li data-start="1227" data-end="1236">
<p data-start="1229" data-end="1236">Semaine</p>
</li>
<li data-start="1239" data-end="1245">
<p data-start="1241" data-end="1245">Mois</p>
</li>
<li data-start="1248" data-end="1255">
<p data-start="1250" data-end="1255">Année</p>
</li>
<li data-start="1258" data-end="1289">
<p data-start="1260" data-end="1289">Période personnalisée (dates)</p>
</li>
</ul>
</li>
<li data-start="1290" data-end="1401">
<p data-start="1292" data-end="1314"><strong data-start="1292" data-end="1314">Indicateurs (KPIs)</strong></p>
<ul data-start="1317" data-end="1401">
<li data-start="1317" data-end="1333">
<p data-start="1319" data-end="1333">Taux de retard</p>
</li>
<li data-start="1336" data-end="1380">
<p data-start="1338" data-end="1380">Temps travaillé moyen (global / personnel)</p>
</li>
<li data-start="1383" data-end="1401">
<p data-start="1385" data-end="1401">Taux d’assiduité</p>
</li>
</ul>
</li>
<li data-start="1402" data-end="1512">
<p data-start="1404" data-end="1415"><strong data-start="1404" data-end="1415">Actions</strong></p>
<ul data-start="1418" data-end="1512">
<li data-start="1418" data-end="1430">
<p data-start="1420" data-end="1430">Export CSV</p>
</li>
<li data-start="1433" data-end="1460">
<p data-start="1435" data-end="1460">Reset des données (admin)</p>
</li>
<li data-start="1463" data-end="1496">
<p data-start="1465" data-end="1496">Génération de pointages (admin)</p>
</li>
<li data-start="1499" data-end="1512">
<p data-start="1501" data-end="1512">Déconnexion</p>
</li>
</ul>
</li>
<li data-start="1513" data-end="1587">
<p data-start="1515" data-end="1538"><strong data-start="1515" data-end="1538">Accès conditionnels</strong></p>
<ul data-start="1541" data-end="1587">
<li data-start="1541" data-end="1562">
<p data-start="1543" data-end="1562">Gestion des équipes</p>
</li>
<li data-start="1565" data-end="1587">
<p data-start="1567" data-end="1587">Gestion des employés</p>
</li>
</ul>
</li>
<li data-start="1588" data-end="1638">
<p data-start="1590" data-end="1638">Bouton <strong data-start="1597" data-end="1609">Pointage</strong> (modal clock-in / clock-out)</p>
</li>
</ul>
<hr data-start="1640" data-end="1643">
<h3 data-start="1645" data-end="1672"><code data-start="1649" data-end="1659">/profile</code> – Mon profil</h3>
<ul data-start="1673" data-end="1773">
<li data-start="1673" data-end="1678">
<p data-start="1675" data-end="1678">Nom</p>
</li>
<li data-start="1679" data-end="1687">
<p data-start="1681" data-end="1687">Équipe</p>
</li>
<li data-start="1688" data-end="1773">
<p data-start="1690" data-end="1710">Message informatif :</p>
<blockquote data-start="1713" data-end="1773">
<p data-start="1715" data-end="1773">Le mot de passe se modifie côté Windows / Active Directory</p>
</blockquote>
</li>
</ul>
<hr data-start="1775" data-end="1778">
<h3 data-start="1780" data-end="1827"><code data-start="1784" data-end="1804">/dashboard/members</code> – Gestion des employés</h3>
<p data-start="1828" data-end="1861">🔐 <strong data-start="1831" data-end="1861">Manager / Admin uniquement</strong></p>
<ul data-start="1863" data-end="2067">
<li data-start="1863" data-end="1943">
<p data-start="1865" data-end="1883">Liste des employés</p>
<ul data-start="1886" data-end="1943">
<li data-start="1886" data-end="1916">
<p data-start="1888" data-end="1916">Filtrée par équipe (manager)</p>
</li>
<li data-start="1919" data-end="1943">
<p data-start="1921" data-end="1943">Toutes équipes (admin)</p>
</li>
</ul>
</li>
<li data-start="1944" data-end="2028">
<p data-start="1946" data-end="1967">Édition par employé :</p>
<ul data-start="1970" data-end="2028">
<li data-start="1970" data-end="2007">
<p data-start="1972" data-end="2007">Type de contrat (CDI / CDD / Stage)</p>
</li>
<li data-start="2010" data-end="2028">
<p data-start="2012" data-end="2028">Horaires AM / PM</p>
</li>
</ul>
</li>
<li data-start="2029" data-end="2067">
<p data-start="2031" data-end="2067">Bouton <strong data-start="2038" data-end="2051">Appliquer</strong> pour sauvegarde</p>
</li>
</ul>
<hr data-start="2069" data-end="2072">
<h3 data-start="2074" data-end="2118"><code data-start="2078" data-end="2096">/dashboard/teams</code> – Gestion des équipes</h3>
<p data-start="2119" data-end="2152">🔐 <strong data-start="2122" data-end="2152">Manager / Admin uniquement</strong></p>
<ul data-start="2154" data-end="2299">
<li data-start="2154" data-end="2230">
<p data-start="2156" data-end="2173">Liste des équipes</p>
<ul data-start="2176" data-end="2230">
<li data-start="2176" data-end="2192">
<p data-start="2178" data-end="2192">Toutes (admin)</p>
</li>
<li data-start="2195" data-end="2230">
<p data-start="2197" data-end="2230">Personnalisées + liées au manager</p>
</li>
</ul>
</li>
<li data-start="2231" data-end="2299">
<p data-start="2233" data-end="2253">Actions via modals :</p>
<ul data-start="2256" data-end="2299">
<li data-start="2256" data-end="2266">
<p data-start="2258" data-end="2266">Création</p>
</li>
<li data-start="2269" data-end="2283">
<p data-start="2271" data-end="2283">Modification</p>
</li>
<li data-start="2286" data-end="2299">
<p data-start="2288" data-end="2299">Suppression</p>
</li>
</ul>
</li>
</ul>
<hr data-start="2301" data-end="2304">
<h3 data-start="2306" data-end="2359"><code data-start="2310" data-end="2339">/dashboard/teams/createteam</code> – Création d’équipe</h3>
<ul data-start="2360" data-end="2482">
<li data-start="2360" data-end="2377">
<p data-start="2362" data-end="2377">Nom de l’équipe</p>
</li>
<li data-start="2378" data-end="2387">
<p data-start="2380" data-end="2387">Manager</p>
</li>
<li data-start="2388" data-end="2397">
<p data-start="2390" data-end="2397">Membres</p>
</li>
<li data-start="2398" data-end="2439">
<p data-start="2400" data-end="2439">Création d’une <strong data-start="2415" data-end="2439">équipe personnalisée</strong></p>
</li>
<li data-start="2440" data-end="2482">
<p data-start="2442" data-end="2482">Mise à jour automatique des utilisateurs</p>
</li>
</ul>
<hr data-start="2484" data-end="2487">
<h3 data-start="2489" data-end="2518"><code data-start="2493" data-end="2504">/clock-in</code> – Route alias</h3>
<ul data-start="2519" data-end="2607">
<li data-start="2519" data-end="2546">
<p data-start="2521" data-end="2546">Non connecté → <code data-start="2536" data-end="2546">/sign-in</code></p>
</li>
<li data-start="2547" data-end="2572">
<p data-start="2549" data-end="2572">Connecté → <code data-start="2560" data-end="2572">/dashboard</code></p>
</li>
<li data-start="2573" data-end="2607">
<p data-start="2575" data-end="2607">Gère le comportement de pointage</p>
</li>
</ul>
<hr data-start="2609" data-end="2612">
<h2 data-start="2614" data-end="2638">⏱️ Règles de pointage</h2>
<h3 data-start="2640" data-end="2652">Clock-in</h3>
<ul data-start="2653" data-end="2811">
<li data-start="2653" data-end="2736">
<p data-start="2655" data-end="2665">Autorisé :</p>
<ul data-start="2668" data-end="2736">
<li data-start="2668" data-end="2685">
<p data-start="2670" data-end="2685">après <strong data-start="2676" data-end="2685">08:00</strong></p>
</li>
<li data-start="2688" data-end="2736">
<p data-start="2690" data-end="2736">avant la fin de journée (par défaut <strong data-start="2726" data-end="2735">17:00</strong>)</p>
</li>
</ul>
</li>
<li data-start="2737" data-end="2811">
<p data-start="2739" data-end="2748">Respect :</p>
<ul data-start="2751" data-end="2811">
<li data-start="2751" data-end="2769">
<p data-start="2753" data-end="2769">horaires AM / PM</p>
</li>
<li data-start="2772" data-end="2811">
<p data-start="2774" data-end="2811">minutes de tolérance (<em data-start="2796" data-end="2810">grace period</em>)</p>
</li>
</ul>
</li>
</ul>
<h3 data-start="2813" data-end="2826">Clock-out</h3>
<ul data-start="2827" data-end="2957">
<li data-start="2827" data-end="2902">
<p data-start="2829" data-end="2856">Bloqué après l’heure de fin</p>
<ul data-start="2859" data-end="2902">
<li data-start="2859" data-end="2902">
<p data-start="2861" data-end="2902">Message : <em data-start="2871" data-end="2902">“Pointage fermé après 17h00.”</em></p>
</li>
</ul>
</li>
<li data-start="2903" data-end="2957">
<p data-start="2905" data-end="2957"><strong data-start="2905" data-end="2923">Auto clock-out</strong> si dépassement de l’horaire prévu</p>
</li>
</ul>
<h3 data-start="2959" data-end="2971">Stockage</h3>
<ul data-start="2972" data-end="3007">
<li data-start="2972" data-end="3007">
<p data-start="2974" data-end="3007">Données enregistrées localement :</p>
</li>
</ul>
<pre class="overflow-visible! px-0!" data-start="3008" data-end="3050"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-text"><span><span>localStorage → tm_time_entries
</span></span></code></div></div></pre>
<hr data-start="3052" data-end="3055">
<h2 data-start="3057" data-end="3078">🧱 Stack Technique</h2>
<h3 data-start="3080" data-end="3092">Frontend</h3>
<ul data-start="3093" data-end="3218">
<li data-start="3093" data-end="3111">
<p data-start="3095" data-end="3111"><strong data-start="3095" data-end="3111">React + Vite</strong></p>
</li>
<li data-start="3112" data-end="3164">
<p data-start="3114" data-end="3126">SPA simple :</p>
<ul data-start="3129" data-end="3164">
<li data-start="3129" data-end="3141">
<p data-start="3131" data-end="3141">état local</p>
</li>
<li data-start="3144" data-end="3164">
<p data-start="3146" data-end="3164">rendu conditionnel</p>
</li>
</ul>
</li>
<li data-start="3165" data-end="3190">
<p data-start="3167" data-end="3190">Démarrage rapide en dev</p>
</li>
<li data-start="3191" data-end="3218">
<p data-start="3193" data-end="3218">Build léger en production</p>
</li>
</ul>
<hr data-start="3220" data-end="3223">
<h3 data-start="3225" data-end="3236">Backend</h3>
<ul data-start="3237" data-end="3380">
<li data-start="3237" data-end="3260">
<p data-start="3239" data-end="3260"><strong data-start="3239" data-end="3260">Node.js + Express</strong></p>
</li>
<li data-start="3261" data-end="3278">
<p data-start="3263" data-end="3278">API minimaliste</p>
</li>
<li data-start="3279" data-end="3320">
<p data-start="3281" data-end="3320">Authentification via <strong data-start="3302" data-end="3320">ldapjs (LDAPS)</strong></p>
</li>
<li data-start="3321" data-end="3347">
<p data-start="3323" data-end="3347">JWT via <strong data-start="3331" data-end="3347">jsonwebtoken</strong></p>
</li>
<li data-start="3348" data-end="3380">
<p data-start="3350" data-end="3360">Sécurité :</p>
<ul data-start="3363" data-end="3380">
<li data-start="3363" data-end="3371">
<p data-start="3365" data-end="3371">helmet</p>
</li>
<li data-start="3374" data-end="3380">
<p data-start="3376" data-end="3380">cors</p>
</li>
</ul>
</li>
</ul>
<hr data-start="3382" data-end="3385">
<h3 data-start="3387" data-end="3405">Infrastructure</h3>
<ul data-start="3406" data-end="3530">
<li data-start="3406" data-end="3460">
<p data-start="3408" data-end="3426"><strong data-start="3408" data-end="3426">Docker Compose</strong></p>
<ul data-start="3429" data-end="3460">
<li data-start="3429" data-end="3460">
<p data-start="3431" data-end="3460">Stack isolée et reproductible</p>
</li>
</ul>
</li>
<li data-start="3461" data-end="3530">
<p data-start="3463" data-end="3472"><strong data-start="3463" data-end="3472">Nginx</strong></p>
<ul data-start="3475" data-end="3530">
<li data-start="3475" data-end="3490">
<p data-start="3477" data-end="3490">Reverse-proxy</p>
</li>
<li data-start="3493" data-end="3509">
<p data-start="3495" data-end="3509"><code data-start="3495" data-end="3498">/</code> → frontend</p>
</li>
<li data-start="3512" data-end="3530">
<p data-start="3514" data-end="3530"><code data-start="3514" data-end="3520">/api</code> → backend</p>
</li>
</ul>
</li>
</ul>
<hr data-start="3532" data-end="3535">
<h3 data-start="3537" data-end="3548">MariaDB</h3>
<ul data-start="3549" data-end="3640">
<li data-start="3549" data-end="3573">
<p data-start="3551" data-end="3573">Présente dans la stack</p>
</li>
<li data-start="3574" data-end="3607">
<p data-start="3576" data-end="3607">❌ <strong data-start="3578" data-end="3607">Non utilisée actuellement</strong></p>
</li>
<li data-start="3608" data-end="3640">
<p data-start="3610" data-end="3640">Aucune requête DB dans le code</p>
</li>
</ul>
<hr data-start="3642" data-end="3645">
<h3 data-start="3647" data-end="3658">Mailpit</h3>
<ul data-start="3659" data-end="3721">
<li data-start="3659" data-end="3681">
<p data-start="3661" data-end="3681">Serveur SMTP de test</p>
</li>
<li data-start="3682" data-end="3721">
<p data-start="3684" data-end="3721">❌ <strong data-start="3686" data-end="3721">Non utilisé dans le code actuel</strong></p>
</li>
</ul>
<hr data-start="3723" data-end="3726">
<h2 data-start="3728" data-end="3759">🔐 Authentification &amp; Droits</h2>
<h3 data-start="3761" data-end="3782">Source d’autorité</h3>
<p data-start="3783" data-end="3823">👉 <strong data-start="3786" data-end="3823">Active Directory (Windows Server)</strong></p>
<ul data-start="3825" data-end="3901">
<li data-start="3825" data-end="3863">
<p data-start="3827" data-end="3863">Aucun mot de passe stocké localement</p>
</li>
<li data-start="3864" data-end="3901">
<p data-start="3866" data-end="3901">Aucun droit géré dans l’application</p>
</li>
</ul>
<hr data-start="3903" data-end="3906">
<h3 data-start="3908" data-end="3921">Processus</h3>
<ol data-start="3922" data-end="4022">
<li data-start="3922" data-end="3958">
<p data-start="3925" data-end="3958">Authentification via LDAP / LDAPS</p>
</li>
<li data-start="3959" data-end="3989">
<p data-start="3962" data-end="3989">Récupération des groupes AD</p>
</li>
<li data-start="3990" data-end="4022">
<p data-start="3993" data-end="4022">Mapping des rôles applicatifs</p>
</li>
</ol>
<hr data-start="4024" data-end="4027">
<h3 data-start="4029" data-end="4052">Groupes AD utilisés</h3>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Groupe AD | Rôle applicatif
-- | --
GG_TM_Admins | ROLE_ADMIN
GG_TM_Managers | ROLE_MANAGER
GG_TM_Employees | ROLE_EMPLOYEE

</div></div>
<hr data-start="4222" data-end="4225">
<h3 data-start="4227" data-end="4234">JWT</h3>
<ul data-start="4235" data-end="4296">
<li data-start="4235" data-end="4256">
<p data-start="4237" data-end="4256">Généré côté backend</p>
</li>
<li data-start="4257" data-end="4275">
<p data-start="4259" data-end="4275">TTL configurable</p>
</li>
<li data-start="4276" data-end="4296">
<p data-start="4278" data-end="4296">Stocké côté client</p>
</li>
</ul>
<hr data-start="4298" data-end="4301">
<h2 data-start="4303" data-end="4336">⚙️ Fonctionnalités disponibles</h2>
<h3 data-start="4338" data-end="4360">✔ Authentification</h3>
<ul data-start="4361" data-end="4409">
<li data-start="4361" data-end="4373">
<p data-start="4363" data-end="4373">Login LDAP</p>
</li>
<li data-start="4374" data-end="4394">
<p data-start="4376" data-end="4394">Rôles automatiques</p>
</li>
<li data-start="4395" data-end="4409">
<p data-start="4397" data-end="4409">JWT sécurisé</p>
</li>
</ul>
<hr data-start="4411" data-end="4414">
<h3 data-start="4416" data-end="4430">✔ Pointage</h3>
<ul data-start="4431" data-end="4500">
<li data-start="4431" data-end="4453">
<p data-start="4433" data-end="4453">Clock-in / Clock-out</p>
</li>
<li data-start="4454" data-end="4471">
<p data-start="4456" data-end="4471">Règles horaires</p>
</li>
<li data-start="4472" data-end="4483">
<p data-start="4474" data-end="4483">Tolérance</p>
</li>
<li data-start="4484" data-end="4500">
<p data-start="4486" data-end="4500">Auto clock-out</p>
</li>
</ul>
<hr data-start="4502" data-end="4505">
<h3 data-start="4507" data-end="4525">✔ Statistiques</h3>
<ul data-start="4526" data-end="4626">
<li data-start="4526" data-end="4558">
<p data-start="4528" data-end="4558">Heures travaillées par période</p>
</li>
<li data-start="4559" data-end="4575">
<p data-start="4561" data-end="4575">Taux de retard</p>
</li>
<li data-start="4576" data-end="4594">
<p data-start="4578" data-end="4594">Taux d’assiduité</p>
</li>
<li data-start="4595" data-end="4626">
<p data-start="4597" data-end="4626">Temps moyen par collaborateur</p>
</li>
</ul>
<hr data-start="4628" data-end="4631">
<h3 data-start="4633" data-end="4662">✔ Export &amp; administration</h3>
<ul data-start="4663" data-end="4751">
<li data-start="4663" data-end="4675">
<p data-start="4665" data-end="4675">Export CSV</p>
</li>
<li data-start="4676" data-end="4711">
<p data-start="4678" data-end="4711">Reset des données locales (admin)</p>
</li>
<li data-start="4712" data-end="4751">
<p data-start="4714" data-end="4751">Génération de données de test (admin)</p>
</li>
</ul>
<hr data-start="4753" data-end="4756">
<h3 data-start="4758" data-end="4784">✔ Gestion des employés</h3>
<ul data-start="4785" data-end="4837">
<li data-start="4785" data-end="4795">
<p data-start="4787" data-end="4795">Contrats</p>
</li>
<li data-start="4796" data-end="4820">
<p data-start="4798" data-end="4820">Horaires personnalisés</p>
</li>
<li data-start="4821" data-end="4837">
<p data-start="4823" data-end="4837">Vue par équipe</p>
</li>
</ul>
<hr data-start="4839" data-end="4842">
<h3 data-start="4844" data-end="4869">✔ Gestion des équipes</h3>
<ul data-start="4870" data-end="4954">
<li data-start="4870" data-end="4894">
<p data-start="4872" data-end="4894">Équipes personnalisées</p>
</li>
<li data-start="4895" data-end="4916">
<p data-start="4897" data-end="4916">Gestion des membres</p>
</li>
<li data-start="4917" data-end="4954">
<p data-start="4919" data-end="4954">Droits différenciés manager / admin</p>
</li>
</ul>
<hr data-start="4956" data-end="4959">
<h2 data-start="4961" data-end="4984">⚠️ Points importants</h2>
<ul data-start="4986" data-end="5194">
<li data-start="4986" data-end="5025">
<p data-start="4988" data-end="5025">❗ <strong data-start="4990" data-end="5025">Aucune base de données utilisée</strong></p>
</li>
<li data-start="5026" data-end="5091">
<p data-start="5028" data-end="5091">❗ <strong data-start="5030" data-end="5091">Toutes les données métier sont stockées en <code data-start="5075" data-end="5089">localStorage</code></strong></p>
</li>
<li data-start="5092" data-end="5137">
<p data-start="5094" data-end="5137">❗ <strong data-start="5096" data-end="5137">Le backend ne fournit aucune API CRUD</strong></p>
</li>
<li data-start="5138" data-end="5194">
<p data-start="5140" data-end="5194">MariaDB &amp; Mailpit sont présents mais <strong data-start="5177" data-end="5194">non exploités</strong></p>
</li>
</ul>
<hr data-start="5196" data-end="5199">
<h2 data-start="5201" data-end="5227">📎 Évolutions possibles</h2>
<ul data-start="5229" data-end="5370">
<li data-start="5229" data-end="5269">
<p data-start="5231" data-end="5269">Passage du stockage local vers MariaDB</p>
</li>
<li data-start="5270" data-end="5305">
<p data-start="5272" data-end="5305">API CRUD pour pointages / équipes</p>
</li>
<li data-start="5306" data-end="5334">
<p data-start="5308" data-end="5334">Historisation multi-postes</p>
</li>
<li data-start="5335" data-end="5357">
<p data-start="5337" data-end="5357">Audit &amp; logs serveur</p>
</li>
<li data-start="5358" data-end="5370">
<p data-start="5360" data-end="5370">Export PDF</p></li></ul><!--EndFragment-->
</body>
</html>