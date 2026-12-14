---
theme: default
title: Un réacteur EPR en Colombie
colorSchema: light
transition: fade-out
---

# Un réacteur EPR en Colombie

### Centrale nucléaire de San Onofre
Golfe de Morrosquillo, province de Sucre


<div class="flex gap-6">
    <img src="/epr.png" class="w-60 mx-auto rounded"/>
    <img src="/photo-san-onofre.png" class="w-60 mx-auto rounded"/>
    <img src="/maps.png" class="w-60 mx-auto rounded"/>
</div>
---

# Périmètre



<div class="grid grid-cols-2 gap-10 mt-8">
<div>
<h3>Mix actuel de la Colombie</h3>
<p>69 % hydraulique, 24 % fossile (gaz et charbon), 7 % solaire</p>

```mermaid {scale: 0.7}
%%{init: {'theme': 'base', 'themeVariables': {'pie1': '#fcd116', 'pie2': '#003893', 'pie3': '#ce1126'}}}%%
pie
    title Production d'électricité (%)
    "Hydraulique" : 68.7
    "Fossile" : 24.1
    "Solaire" : 7.2
```

</div>
<div>
<h3>Pourquoi ?</h3>
<ul>
    <li>Un seul EPR couvrirait environ <b>16 %</b> de la consommation 2026</li>
    <li>La Colombie dispose de reserves inutilisées d'uranium</li>
    <li>Le pays vient de signer un accord avec les États-Unis sur l'exploration du nucléaire civil</li>
</ul>
<div class="mt-4">
<div class="h-10 w-full rounded bg-gray-400/25 overflow-hidden">
<div class="h-full bg-blue-900" style="width: 16%;"></div>
</div>
<div class="flex justify-between text-sm mt-2">
<b class="text-blue-900">1 EPR : ~ 15 TWh/an</b>
<span class="op-70">Total : ~ 93 TWh/an</span>
</div>
</div>

<h3 class="mt-2 mb-2">Matériaux</h3>
<div class="grid grid-cols-2 gap-4 w-full">
  <div class="flex items-center justify-center gap-3 rounded-xl bg-red-500/10 border-1 border-red-600 px-4 py-2">
    <Zoom src="/millau.jpg" alt="Viaduc de Millau" />
    <div class="leading-tight">
      <div><span class="text-2xl font-bold text-red-600">~1 Mt</span> de béton</div>
      <div class="text-sm op-70">≈ 5 viaducs de Millau</div>
    </div>
  </div>
  <div class="flex items-center justify-center gap-3 rounded-xl bg-red-500/10 border-1 border-red-600 px-4 py-2">
    <Zoom src="/eiffel.jpg" alt="Tour Eiffel" />
    <div class="leading-tight">
      <div><span class="text-2xl font-bold text-red-600">~100 kt</span> d'acier</div>
      <div class="text-sm op-70">≈ 14 tours Eiffel</div>
    </div>
  </div>
</div>
</div>
</div>

---

# Planning

<div class="flex flex-col justify-evenly h-full">
<div class="flex gap-1 mt-8 text-white text-center text-sm items-end">
<div class="bar p-3 bg-blue-900 h-20" style="flex:1; animation-delay:0s">3 ans</div>
<div class="bar p-3 bg-blue-800 h-25" style="flex:1; animation-delay:0.3s">4 ans</div>
<div class="bar p-3 bg-blue-700 h-50" style="flex:1; animation-delay:0.6s">8 ans</div>
<div class="bar p-3 bg-blue-600 h-20" style="flex:1; animation-delay:0.9s">1,5 an</div>
<div class="bar p-3 bg-red-700 h-10" style="flex:1; animation-delay:1.2s">6 mois</div>
</div>

<div class="grid grid-cols-5">
<div class="box"><h3>Initialisation</h3>2027 à 2029</div>
<div class="box"><h3>Conception</h3>2030 à 2033</div>
<div class="box"><h3>Réalisation</h3>2034 à 2041</div>
<div class="box"><h3>Test</h3>2042 à mi-2043</div>
<div class="box"><h3>Clôture</h3>mi-2043 à fin 2043</div>
</div>
</div>

<style>
.bar {
  animation: grow 0.6s ease-out both;
}
@keyframes grow {
  from { clip-path: inset(100% 0 0 0); }
  to   { clip-path: inset(0 0 0 0); }
}
</style>

---

# Ressources

<div class="grid grid-cols-3">
<div class="box">
<h3>Humaines</h3>
<div class="big">~ 12 000</div> personnes sur l’ensemble du projet
<ul class="mt-3"><li>6 500 travailleurs en réalisation</li><li>Ingénieurs nucléaires</li><li>Ingénieurs environnementaux</li></ul>
</div>
<div class="box"><h3>Institutionnelles</h3><ul><li>Instances légales de la ville, du département et de l’État</li><li>Mémorandum de coopération nucléaire civile avec les États-Unis (8 septembre 2026)</li></ul></div>
<div class="box"><h3>Combustible</h3><ul><li>Uranium importé par bateau (États-Unis, Brésil, etc.)</li><li>Gisements colombiens non exploités à ce jour</li><li>À terme : mines locales (Berlín, en exploration)</li></ul></div>
</div>

---

# Budget

<div class="grid" style="grid-template-columns: repeat(3, 1fr)">
  <div class="box">
    <h3>Îlot nucléaire</h3>
    <div class="big"><CountUp :to="6600" /> M€</div>
    <div class="bar hbar my-2" style="width: 44%"></div>
    <ul>
      <li>Chaudière nucléaire</li>
      <li>Génie civil nucléaire</li>
      <li>Sûreté et auxiliaires</li>
      <li>Contrôle-commande</li>
    </ul>
  </div>
  <div class="box">
    <h3>Conventionnel et site</h3>
    <div class="big"><CountUp :to="4350" /> M€</div>
    <div class="bar hbar my-2" style="width: 29%"></div>
    <ul>
      <li>Turbine et alternateur</li>
      <li>Source froide et annexes</li>
      <li>Préparation du site</li>
      <li>Raccordement au réseau</li>
    </ul>
  </div>
  <div class="box">
    <h3>Projet et aléas</h3>
    <div class="big"><CountUp :to="4050" /> M€</div>
    <div class="bar hbar my-2" style="width: 27%"></div>
    <ul>
      <li>Ingénierie et management</li>
      <li>Maître d'ouvrage</li>
      <li>Premier cœur</li>
      <li>Provisions pour aléas</li>
    </ul>
  </div>
</div>

<h1 class="text-center mt-20 !text-red-600">Budget total : <CountUp :to="15000" /> M€</h1>

<style>
.hbar { animation: grow-x 1.2s ease-out both; }
@keyframes grow-x {
  from { clip-path: inset(0 100% 0 0); }
  to   { clip-path: inset(0 0 0 0); }
}
</style>

---

# Risques

<div class="grid grid-cols-4">
<div v-click class="box" style="display:grid; grid-row:span 4; grid-template-rows:subgrid; row-gap:0"><h3>Techniques</h3><ul><li>Retards et malfaçons</li><li>Réseau inadapté à 1 600 MW</li></ul><b class="text-red-600">Réponse</b><ul><li>Contrôles qualité indépendants</li><li>Renforcement du réseau</li></ul></div>
<div v-click class="box" style="display:grid; grid-row:span 4; grid-template-rows:subgrid; row-gap:0"><h3>Climat et site</h3><ul><li>Montée des eaux, tempêtes</li><li>Séisme, eau de refroidissement chaude</li></ul><b class="text-red-600">Réponse</b><ul><li>Études de site</li><li>Marges de conception</li></ul></div>
<div v-click class="box" style="display:grid; grid-row:span 4; grid-template-rows:subgrid; row-gap:0"><h3>Opérationnels</h3><ul><li>Manque de personnel qualifié</li><li>Rupture d’approvisionnement</li></ul><b class="text-red-600">Réponse</b><ul><li>Formation dès l’initialisation</li><li>Stocks et fournisseurs multiples</li></ul></div>
<div v-click class="box" style="display:grid; grid-row:span 4; grid-template-rows:subgrid; row-gap:0"><h3>Politiques et financiers</h3><ul><li>Alternance politique, opposition locale</li><li>Dépassement du budget</li></ul><b class="text-red-600">Réponse</b><ul><li>Concertation</li><li>Provisions et jalons de décision</li></ul></div>
</div>

---

# Change Management

<div class="grid grid-cols-2" style="gap:3rem">
<div v-click class="box"><h3>Communication</h3><ul>
<li>Concertation avec les habitants de San Onofre, les pêcheurs et les communautés locales</li>
<li>Réunions publiques et centre d’information sur site</li>
<li>Transparence sur la sûreté, les déchets et l’environnement</li>
<li>Presse, télévision et réseaux sociaux</li>
<li>Visites du chantier</li>
</ul></div>
<div v-click class="box"><h3>Formation</h3><ul>
<li>Filières nucléaires avec les universités colombiennes</li>
<li>Stages auprès d’exploitants étrangers</li>
<li>Montée en compétences de l’autorité de sûreté</li>
<li>Simulateur pour les opérateurs avant le chargement</li>
<li>Exercices d’urgence avec les secours locaux</li>
</ul></div>
</div>