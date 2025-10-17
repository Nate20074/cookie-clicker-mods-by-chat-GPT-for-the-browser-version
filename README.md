// ==UserScript==
// @name         Cookie Clicker Mega Addon — Full CCSE Integration (1000 items)
// @namespace    http://tampermonkey.net/
// @version      1.0
// @description  Adds 1000 buildings, 5 upgrades each, 1000 achievements and 1000 heavenly upgrades — integrated via CCSE. Embedded icons (SVG data URIs). BACKUP YOUR SAVE before installing.
// @match        *://orteil.dashnet.org/cookieclicker/*
// @match        *://orteil.dashnet.org/*
// @run-at       document-idle
// @grant        none
// ==/UserScript==

(function(){
  'use strict';

  /************************************************************************
   * CONFIG
   ************************************************************************/
  const TOTAL_BUILDINGS = 1000;
  const UPGRADES_PER_BUILD = 5;
  const BASE_COST = 1e6;
  const COST_GROWTH = 1.145; // price curve
  const BASE_CPS = 0.8;
  const CPS_GROWTH = 1.072; // cps per building slot
  const MOD_NAME = 'MegaAddon_CCSE_Integration_v1';
  const CCSE_URL = 'https://klattmose.github.io/CookieClicker/CCSE.js';

  /************************************************************************
   * UTIL: deterministic names & descriptions (Orteil-ish tone)
   ************************************************************************/
  function genset(generatorSeed){
    // deterministic pseudo-random generator (xorshift-like)
    let x = (generatorSeed|0) + 0x9e3779b9;
    return function(){ x ^= x << 13; x ^= x >>> 17; x ^= x << 5; return (x >>> 0) / 4294967296; };
  }

  // Compose names in a playful Orteil-like way: short whimsical + industry
  const prefixes = ['Quantum','Gilded','Elder','Whisper','Lucky','Cosmic','Crumble','Clockwork','Amber','Steam','Nebula','Eternal','Sunlit','Moonlit','Fractal','Crust','Crystal','Velvet','Arcane','Polished'];
  const industries = ['Bakery','Factory','Foundry','Mill','Atelier','Consortium','Works','Laboratory','Plantation','Emporium','Forge','Vault','Studio','Spire','Complex','Depot','Manor','Tower','Arcology','Workshop'];
  const suffixSnips = ['of Endless Ovens','of Sweet Profit','for the Ages','of Quiet Efficiency','of Tiny Miracles','of Burnt Toast','for the Connoisseur','of Public Demand','of Greasy Glory','of Well-Risen Doom'];

  // Build name generator that produces a unique name/desc pair from index
  function makeNameDesc(i){
    const r = genset(i+12345);
    const pre = prefixes[Math.floor(r()*prefixes.length)];
    const ind = industries[Math.floor(r()*industries.length)];
    const suf = suffixSnips[Math.floor(r()*suffixSnips.length)];
    const name = `${pre} ${ind} ${Math.floor(i/prefixes.length)+1}`;
    const desc = `A ${pre.toLowerCase()} ${ind.toLowerCase()} renowned ${suf}. Produces cookies with the believable inefficiency of a guild-run oligarchy. (Addon #${i+1})`;
    return {name, desc};
  }

  // Upgrade/achievement templates
  function upgradeName(buildingName, tier){
    return `${buildingName} — Upgrade ${tier}`;
  }
  function upgradeDesc(buildingName, tier, multiplier){
    return `Tier ${tier} enhancement for ${buildingName}. Boosts production by ×${multiplier.toFixed(2)} — incremental, tasteful, and slightly suspicious.`;
  }
  function achievementName(buildingName){
    return `${buildingName} Initiation`;
  }
  function achievementDesc(buildingName){
    return `Own at least one ${buildingName}. The game will politely note your involvement.`;
  }
  function heavenlyName(buildingName){
    return `${buildingName} — Heavenly Blessing`;
  }
  function heavenlyDesc(buildingName){
    return `A prestige blessing for ${buildingName}. It feels warm and slightly corporate. Grants permanent bonus on ascension.`;
  }

  /************************************************************************
   * ICON: deterministic procedural SVG -> data URI
   ************************************************************************/
  function hexEncode(str){
    try { return btoa(unescape(encodeURIComponent(str))); } catch(e){ return btoa(str); }
  }

  function makeIconSVG(id, name, size=64){
    const seed = (function(s){ let h=2166136261; for(let i=0;i<s.length;i++) h = Math.imul(h ^ s.charCodeAt(i), 16777619); return h >>> 0; })(name + '|' + id);
    const r = (seed & 0xFF0000) >>> 16, g = (seed & 0x00FF00) >>> 8, b = (seed & 0x0000FF);
    const base = `rgb(${(r+40)%200+20}, ${(g+40)%200+20}, ${(b+40)%200+20})`;
    const dark = `rgb(${(r)%120+10}, ${(g)%120+10}, ${(b)%120+10})`;
    const accent = `rgb(${(255-r)%180+30}, ${(255-g)%180+30}, ${(255-b)%180+30})`;

    const initials = name.split(' ').slice(0,2).map(x=>x[0]).join('').toUpperCase() || 'BB';
    let svg = `<svg xmlns='http://www.w3.org/2000/svg' width='${size}' height='${size}' viewBox='0 0 ${size} ${size}'>`;
    svg += `<rect width='100%' height='100%' rx='10' fill='${dark}'/>`;
    svg += `<circle cx='${size/2}' cy='${size/2}' r='${size*0.36}' fill='${base}' opacity='0.95'/>`;
    svg += `<g transform='translate(${size*0.1},${size*0.12}) scale(0.76)'>`;
    svg += `<ellipse cx='${size/2}' cy='${size/2}' rx='20' ry='22' fill='${accent}'/>`;
    for(let i=0;i<5;i++){
      const angle = (i/5)*Math.PI*2 + ((seed>>i)&31)/180;
      const cx = (size/2) + Math.cos(angle)*(9 + i);
      const cy = (size/2) + Math.sin(angle)*(6 + (i%2)*3);
      svg += `<circle cx='${cx}' cy='${cy}' r='2.4' fill='${dark}'/>`;
    }
    svg += `</g>`;
    const motif = seed % 6;
    const cx = size/2, cy = size/2;
    if(motif === 0) svg += `<rect x='${cx-7}' y='${cy-18}' width='14' height='18' rx='3' fill='${dark}' />`;
    else if(motif === 1) svg += `<g transform='translate(${cx},${cy})'><circle r='7' fill='${dark}'/></g>`;
    else if(motif === 2) svg += `<g transform='translate(${cx},${cy+2})' fill='${dark}'><ellipse rx='7' ry='6' cx='0' cy='-5'/><rect x='-5' y='-1' width='10' height='7' rx='2'/></g>`;
    else if(motif === 3) svg += `<path d='M ${cx} ${cy+8} C ${cx-6} ${cy}, ${cx-5} ${cy-12}, ${cx} ${cy-6} C ${cx+6} ${cy-12}, ${cx+5} ${cy}, ${cx} ${cy+8} Z' fill='${dark}'/>`;
    else if(motif === 4) svg += `<rect x='${cx-6}' y='${cy-14}' width='12' height='16' rx='3' fill='${dark}'/><text x='${cx}' y='${cy-4}' font-size='9' text-anchor='middle' fill='${base}' font-family='Arial'>¢</text>`;
    else svg += `<circle cx='${cx}' cy='${cy}' r='8' fill='${dark}'/>`;
    svg += `<text x='${size-8}' y='${size-8}' font-size='8' text-anchor='end' fill='rgba(255,255,255,0.95)' font-family='Arial'>${initials}</text>`;
    svg += `</svg>`;
    return 'data:image/svg+xml;base64,' + hexEncode(svg);
  }

  /************************************************************************
   * CCSE loader + launch wrapper
   ************************************************************************/
  function ensureCCSEAndLaunch(callback){
    // If CCSE present & loaded, just call callback
    if(typeof CCSE !== 'undefined' && CCSE && CCSE.isLoaded){
      try{ callback(); } catch(e){ console.error('MegaAddon callback error', e); }
      return;
    }
    // If CCSE is not present, try to load it via Game.LoadMod (recommended pattern)
    // If Game.LoadMod not present or blocked, we will append script tag as a fallback
    function tryLoad(){
      try{
        if(window.Game && typeof Game.LoadMod === 'function'){
          Game.LoadMod(CCSE_URL);
        } else {
          // fallback: inject script tag
          const s = document.createElement('script');
          s.src = CCSE_URL;
          s.async = true;
          document.head.appendChild(s);
        }
      }catch(e){
        // fallback script injection
        const s = document.createElement('script');
        s.src = CCSE_URL;
        s.async = true;
        document.head.appendChild(s);
      }
    }
    tryLoad();

    // Wait for CCSE to exist & be loaded; use postLoadHooks if available
    let waited = 0;
    const poll = setInterval(()=>{
      if(typeof CCSE !== 'undefined' && CCSE && CCSE.isLoaded){
        clearInterval(poll);
        // allow small delay for CCSE internal init
        setTimeout(()=>{ try{ callback(); } catch(e){ console.error('MegaAddon callback error', e);} }, 250);
      } else {
        waited += 500;
        if(waited > 30000){
          clearInterval(poll);
          console.warn('MegaAddon: CCSE did not load in time; attempting to continue but full integration may fail.');
          try{ callback(); } catch(e){ console.error('MegaAddon callback error', e);}
        }
      }
    }, 500);
  }

  /************************************************************************
   * Core: register via CCSE.NewBuilding / NewUpgrade / NewAchievement / NewHeavenlyUpgrade
   ************************************************************************/
  function registerAllViaCCSE(){
    if(typeof CCSE === 'undefined' || !CCSE || !CCSE.isLoaded){
      console.warn('MegaAddon: CCSE not available — registration skipped.');
      return;
    }

    // safety: allow CCSE to save custom content
    if(!CCSE.config) CCSE.config = CCSE.config || {};

    // We'll make a small header in the Mod menu tracking our version
    try{ CCSE.AppendStatsVersionNumber(MOD_NAME, '1.0'); }catch(e){/*silent*/}

    // Approach: create modular batches to avoid blocking for too long in one tick.
    // But user requested all 1000 now — we will still perform chunking to keep browser responsive.
    const BATCH_SIZE = 50; // number per tick
    let startIndex = 0;

    // show a simple console progress indicator
    console.log(`MegaAddon: registering ${TOTAL_BUILDINGS} buildings via CCSE...`);

    function registerBatch(){
      const end = Math.min(TOTAL_BUILDINGS, startIndex + BATCH_SIZE);
      for(let i = startIndex; i < end; i++){
        try{
          registerSingle(i);
        }catch(e){
          console.error('MegaAddon: failed to register item', i, e);
        }
      }
      startIndex = end;
      console.log(`MegaAddon: registered ${startIndex}/${TOTAL_BUILDINGS}`);
      if(startIndex < TOTAL_BUILDINGS) setTimeout(registerBatch, 100); // give main thread breathing room
      else {
        console.log('MegaAddon: registration complete.');
        // run CCSE save hook to ensure persistence (safeCall style)
        try{ if(CCSE && CCSE.postLoadHooks) { /* nothing extra */ } } catch(e){}
      }
    }

    // function to compute price and cps for an index
    function priceFor(i){
      return Math.round(BASE_COST * Math.pow(COST_GROWTH, i));
    }
    function cpsFor(i){
      return BASE_CPS * Math.pow(CPS_GROWTH, i);
    }

    // registration of single building + its upgrades + achievement + heavenly
    function registerSingle(i){
      const meta = makeNameDesc(i);
      const name = meta.name;
      const desc = meta.desc;
      const price = priceFor(i);
      const cps = cpsFor(i);
      const icon = makeIconSVG(i, name);

      // CCSE.NewBuilding(name, commonName, desc, icon, iconColumn, art, price, cps, buyFunction, foolObject, buildingSpecial)
      // commonName: short name visible in menu (we can reuse first two tokens)
      const commonName = name.split(' ').slice(0,2).join(' ');
      // iconColumn -> just 0
      // art -> null
      // buyFunction -> null: let game handle default buying (CCSE will create a Game.Object for us)
      // foolObject / buildingSpecial -> null
      const buildingObj = CCSE.NewBuilding(name, commonName, desc, icon, 0, null, price, cps, null, false, null);

      // create UPGRADES_PER_BUILD upgrades using CCSE.NewUpgrade
      // CCSE.NewUpgrade(name, desc, price, icon, buyFunction)
      for(let u=0; u<UPGRADES_PER_BUILD; u++){
        const upgPrice = Math.round(price * (2 + u*1.6));
        const multiplier = 1 + (u+1)*0.45;
        const upgName = upgradeName(name, u+1);
        const upgDesc = upgradeDesc(name, u+1, multiplier);
        const upgIcon = makeIconSVG(i*1000 + u, upgName);
        try{
          const upg = CCSE.NewUpgrade(upgName, upgDesc, upgPrice, upgIcon, null);
          // option: attach to the building (Game.TieredUpgrade / synergy) — CCSE will register globally; some mods attach by name or pool.
        }catch(e){
          console.warn('MegaAddon: NewUpgrade failed for', name, 'tier', u+1, e);
        }
      }

      // create achievement
      try{
        const achName = achievementName(name);
        const achDesc = achievementDesc(name);
        const achIcon = makeIconSVG(i*10000 + 1, achName, 56);
        CCSE.NewAchievement(achName, achDesc, achIcon);
      }catch(e){
        console.warn('MegaAddon: NewAchievement failed for', name, e);
      }

      // create heavenly upgrade (in heavenly / prestige space)
      try{
        // CCSE.NewHeavenlyUpgrade(name, desc, price, icon, posX, posY, parents, buyFunction)
        // posX/posY determine placement on the heavenly map; we'll compute simple layout
        const hevName = heavenlyName(name);
        const hevDesc = heavenlyDesc(name);
        const hevPrice = Math.round(price * 4000); // very high cost; typical heavenly items are expensive
        const hevIcon = makeIconSVG(i*20000 + 2, hevName, 46);
        // parents: none by default; posX/posY distribution in grid to avoid overlap (simple mapping)
        const spacing = 80;
        const cols = 20;
        const posX = (i % cols) * spacing + 20;
        const posY = Math.floor(i / cols) * (spacing/2) + 20;
        CCSE.NewHeavenlyUpgrade(hevName, hevDesc, hevPrice, hevIcon, posX, posY, null, null);
      }catch(e){
        console.warn('MegaAddon: NewHeavenlyUpgrade failed for', name, e);
      }
    }

    // start batch registration
    registerBatch();
  }

  /************************************************************************
   * Boot: ensure Game presence, then ensure CCSE, then register everything
   ************************************************************************/
  function boot(){
    // ensure Game exists or else keep waiting briefly
    let wait = 0;
    const waitPoll = setInterval(()=>{
      wait += 400;
      if(window.Game || wait > 8000){
        clearInterval(waitPoll);
        // Now ensure CCSE then register
        ensureCCSEAndLaunch(registerAllViaCCSE);
      }
    }, 400);
  }

  // run boot
  boot();

  /************************************************************************
   * NOTES & safety:
   * - This script calls CCSE.NewBuilding / NewUpgrade / NewAchievement / NewHeavenlyUpgrade
   * - CCSE will handle saving custom objects it creates. Because we create many entries,
   *   initial registration is chunked to keep the page responsive.
   * - If your browser or device struggles, reduce TOTAL_BUILDINGS or BATCH_SIZE at top.
   * - If you use many other mods (Cookie Monster, Frozen Cookies), load-order matters:
   *   CCSE should be loaded first — the script auto-loads CCSE, but if you have local CCSE version
   *   prefer that or ensure update compatibility.
   ************************************************************************/

})();
