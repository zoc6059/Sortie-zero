SORTIE-0 / 3D ARCADE COMBAT
源码文本包（多世界存档）

本版更新：
- 左上角新增“建立及查看存档”按钮
- HTML 存档弹窗：顶部“＋ 新世界”，下面列出全部存档世界
- 新世界像“一切的起点”一样开新档并回到选国家，但原世界保留
- 每个世界独立保存：国家/初始机、研发点、解锁、债务、成就、灵敏度、键位
- 可切换世界；当前世界标记；显示国家/初始机/研发点/已解锁/成就/最后保存时间
- 自动保存当前世界（关键数据变更、打开存档界面、切世界/新世界、离开页面）
- “一切的起点”改为只重置当前世界，其他存档世界保留
- 修改前已备份到桌面 SORTIE-0备份/2026-12-15_2004-before-worlds

最终运行版：
  C:\Users\Administrator\Documents\deepseek-harness\default-workspace\aircombat\SORTIE-0.html
E 盘：
  E:\SORTIE-0\SORTIE-0.html
桌面快捷方式：
  C:\Users\Administrator\Desktop\SORTIE-0.lnk

============================================================
第 1 部分：index.dev.html
============================================================
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>SORTIE-0 · 3D ARCADE COMBAT</title>
<link rel="icon" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 16 16' shape-rendering='crispEdges'%3E%3Crect width='16' height='16' fill='%23050b0d'/%3E%3Crect x='2' y='7' width='9' height='4' fill='%235ccfea'/%3E%3Crect x='5' y='5' width='6' height='2' fill='%235ccfea'/%3E%3Crect x='11' y='8' width='3' height='3' fill='%235ccfea'/%3E%3Crect x='4' y='11' width='2' height='2' fill='%232d7f9c'/%3E%3Crect x='7' y='6' width='1' height='1' fill='%23e9ffff'/%3E%3C/svg%3E">
<style>
  :root{
    --bg0:#030707;
    --bg1:#071010;
    --panel:#071211;
    --line:#27433d;
    --line-soft:#162a26;
    --ink:#d9f4e9;
    --muted:#769189;
    --faint:#455f59;
    --mint:#93f0c1;
    --acid:#d7ff7a;
    --amber:#ffc96a;
    --red:#ff665c;
    --cyan:#69d8e8;
    --mono:"Cascadia Mono","SFMono-Regular",Consolas,"Liberation Mono",monospace;
    --sans:"Microsoft YaHei UI","Microsoft YaHei","PingFang SC","Noto Sans SC",sans-serif;
  }
  *{box-sizing:border-box}
  html,body{min-height:100%}
  body{
    margin:0;
    min-height:100vh;
    display:flex;
    align-items:center;
    justify-content:center;
    padding:16px;
    color:var(--ink);
    background:
      radial-gradient(ellipse at 50% -10%,rgba(50,105,93,.28),transparent 54%),
      radial-gradient(ellipse at 8% 100%,rgba(37,78,83,.15),transparent 45%),
      repeating-linear-gradient(90deg,transparent 0 79px,rgba(120,190,170,.018) 79px 80px),
      linear-gradient(180deg,#071011 0%,#030707 58%,#020404 100%);
    font-family:var(--sans);
    overflow-x:hidden;
  }
  body::before{
    content:"";
    position:fixed;
    inset:0;
    pointer-events:none;
    background:repeating-linear-gradient(0deg,rgba(255,255,255,.012) 0 1px,transparent 1px 3px);
    opacity:.5;
    z-index:4;
  }
  .shell{
    width:min(1160px,96vw,calc((100dvh - 128px) * 16 / 9));
    display:flex;
    flex-direction:column;
    gap:9px;
    position:relative;
    z-index:1;
  }
  .topbar{
    display:flex;
    align-items:flex-end;
    justify-content:space-between;
    gap:20px;
    padding:0 2px;
    user-select:none;
  }
  .brand{
    display:flex;
    align-items:center;
    gap:10px;
    min-width:0;
  }
  .whale{
    width:30px;
    height:20px;
    flex:none;
    image-rendering:pixelated;
    filter:drop-shadow(0 0 7px rgba(90,220,210,.25));
  }
  .brand-copy{min-width:0}
  .brand-line{
    display:flex;
    align-items:baseline;
    gap:9px;
    white-space:nowrap;
  }
  .brand-line strong{
    font-family:var(--mono);
    font-size:13px;
    font-weight:700;
    letter-spacing:.08em;
    color:var(--ink);
  }
  .brand-line span{
    font-family:var(--mono);
    font-size:8px;
    letter-spacing:.15em;
    color:var(--mint);
    opacity:.8;
  }
  .brand-sub{
    margin-top:2px;
    font-family:var(--mono);
    font-size:8px;
    letter-spacing:.13em;
    color:var(--faint);
    white-space:nowrap;
    overflow:hidden;
    text-overflow:ellipsis;
  }
  .tagline{
    text-align:right;
    font-size:10px;
    line-height:1.6;
    color:var(--muted);
    letter-spacing:.02em;
    white-space:nowrap;
  }
  .tagline b{color:var(--amber);font-weight:500}
  .stage{
    position:relative;
    padding:5px;
    background:#020606;
    border:1px solid #2b4740;
    box-shadow:
      0 0 0 1px #081310,
      0 18px 55px rgba(0,0,0,.58),
      0 0 42px rgba(56,132,116,.08),
      inset 0 0 18px rgba(0,0,0,.85);
  }
  .stage::before,
  .stage::after{
    content:"";
    position:absolute;
    width:11px;
    height:11px;
    pointer-events:none;
    z-index:3;
  }
  .stage::before{
    left:-1px;top:-1px;
    border-left:2px solid var(--mint);
    border-top:2px solid var(--mint);
    opacity:.55;
  }
  .stage::after{
    right:-1px;bottom:-1px;
    border-right:2px solid var(--mint);
    border-bottom:2px solid var(--mint);
    opacity:.55;
  }
  .screen{
    position:relative;
    width:100%;
    aspect-ratio:16/9;
    overflow:hidden;
    background:#05100f;
  }
  .screen::after{
    content:"";
    position:absolute;
    inset:0;
    z-index:2;
    pointer-events:none;
    background:
      linear-gradient(90deg,rgba(0,0,0,.20),transparent 7%,transparent 93%,rgba(0,0,0,.20)),
      repeating-linear-gradient(0deg,rgba(0,0,0,.085) 0 1px,transparent 1px 5px);
    mix-blend-mode:multiply;
    opacity:.72;
  }
  canvas{
    display:block;
    width:100%;
    height:100%;
    image-rendering:pixelated;
    image-rendering:crisp-edges;
    background:#061110;
    outline:none;
    user-select:none;
    touch-action:none;
  }
  .hintbar{
    display:flex;
    flex-wrap:wrap;
    align-items:center;
    gap:6px 14px;
    padding:1px 2px 0;
    color:var(--muted);
    font-size:9px;
    letter-spacing:.02em;
    user-select:none;
  }
  .hint{
    display:flex;
    align-items:center;
    gap:5px;
    white-space:nowrap;
  }
  .hint + .hint::before{
    content:"·";
    color:var(--faint);
    margin-right:7px;
  }
  kbd{
    display:inline-flex;
    align-items:center;
    justify-content:center;
    min-width:17px;
    height:17px;
    padding:0 4px;
    border:1px solid #34534b;
    border-bottom-color:#1d332d;
    border-radius:2px;
    background:linear-gradient(#12231f,#0a1512);
    color:#ccece0;
    font-family:var(--mono);
    font-size:8px;
    line-height:1;
    box-shadow:inset 0 1px rgba(255,255,255,.04),0 1px 0 #020606;
  }
  .hintbar .spacer{flex:1}
  .sig{
    font-family:var(--mono);
    font-size:8px;
    letter-spacing:.12em;
    color:var(--faint);
    white-space:nowrap;
  }
  .sig b{color:#779b90;font-weight:400}
  @media (max-width:720px){
    body{padding:10px;justify-content:flex-start;align-items:center}
    .shell{width:100%;gap:7px}
    .tagline{display:none}
    .brand-line strong{font-size:11px}
    .brand-line span{font-size:7px}
    .brand-sub{font-size:7px}
    .whale{width:25px;height:17px}
    .hintbar{font-size:8px;gap:5px 9px}
    .hint + .hint::before{display:none}
    .sig{display:none}
    kbd{height:15px;min-width:15px;font-size:7px}
  }
  @media (max-height:600px){
    .brand-sub,.tagline{display:none}
    .shell{width:min(1040px,96vw,calc((100dvh - 96px) * 16 / 9))}
    .topbar{height:22px}
    .hintbar{font-size:8px}
  }
</style>
<style>
  /* ================================================================
     Soft daylight interface, 2026 revision
     ================================================================ */
  :root{
    --page:#f3efe8;
    --paper:#fffdf9;
    --ink:#2d3a49;
    --ink-soft:#515f6d;
    --muted:#7b8792;
    --faint:#9aa5ad;
    --line:rgba(62,81,97,.12);
    --line-bright:rgba(255,255,255,.86);
    --blue:#78a9ce;
    --blue-soft:#e8f1f7;
    --coral:#e89484;
    --coral-soft:#fbeae5;
    --aqua:#72b9b2;
    --aqua-soft:#e7f4f2;
    --sand:#d9b276;
    --sand-soft:#f8efe1;
    --shadow:0 26px 65px rgba(75,91,106,.16);
    --shadow-soft:0 10px 28px rgba(75,91,106,.10);
    --mono:"Cascadia Mono","SFMono-Regular",Consolas,"Liberation Mono",monospace;
    --sans:"Segoe UI Variable","Segoe UI","Microsoft YaHei UI","Microsoft YaHei","PingFang SC","Noto Sans SC",sans-serif;
    --display:"Segoe UI Variable Display","Segoe UI","Microsoft YaHei UI","Microsoft YaHei","PingFang SC",sans-serif;
  }
  html,body{min-height:100%}
  body{
    margin:0;
    min-height:100vh;
    padding:22px;
    display:flex;
    align-items:center;
    justify-content:center;
    color:var(--ink);
    background-color:#f2eee7;
    background-image:
      radial-gradient(ellipse 62% 58% at 8% -12%, rgba(208,232,241,.95) 0%, rgba(208,232,241,0) 68%),
      radial-gradient(ellipse 52% 44% at 100% 4%, rgba(249,226,215,.9) 0%, rgba(249,226,215,0) 68%),
      radial-gradient(ellipse 62% 56% at 54% 112%, rgba(222,240,232,.8) 0%, rgba(222,240,232,0) 60%),
      linear-gradient(180deg,#f7f4ee 0%,#f1ede5 100%);
    font-family:var(--sans);
    overflow-x:hidden;
    -webkit-font-smoothing:antialiased;
  }
  body::before{display:none}
  .shell{
    width:min(1240px,96vw);
    width:min(1240px,96vw,calc((100dvh - 150px) * 16 / 9));
    display:flex;
    flex-direction:column;
    gap:12px;
    position:relative;
    z-index:1;
  }
  .topbar{
    display:flex;
    align-items:center;
    justify-content:space-between;
    gap:20px;
    padding:0 3px;
    min-height:36px;
    user-select:none;
  }
  .brand{gap:12px; align-items:center}
  .whale{
    box-sizing:content-box;
    width:30px;
    height:19px;
    padding:6px;
    background:linear-gradient(145deg,#e7f2f5,#f4fafc);
    border:1px solid rgba(117,163,181,.22);
    border-radius:12px;
    filter:drop-shadow(0 3px 8px rgba(88,141,159,.17));
  }
  .brand-line{gap:9px}
  .brand-line strong{
    font-family:var(--sans);
    font-size:17px;
    font-weight:650;
    letter-spacing:-.015em;
    color:#2e3c4b;
  }
  .brand-line span{
    font-family:var(--mono);
    font-size:9px;
    letter-spacing:.13em;
    color:#8a99a4;
    opacity:1;
  }
  .brand-sub{
    margin-top:3px;
    font-family:var(--mono);
    font-size:8px;
    letter-spacing:.09em;
    color:#a0abb3;
  }
  .tagline{display:none}
  .header-actions{display:flex;align-items:center;gap:8px;flex:none}
  .status-pill{
    display:inline-flex;
    align-items:center;
    gap:7px;
    height:32px;
    padding:0 12px;
    border:1px solid rgba(255,255,255,.8);
    border-radius:999px;
    background:rgba(255,255,255,.47);
    color:#74818c;
    font-size:10px;
    letter-spacing:.03em;
    box-shadow:0 3px 10px rgba(72,90,103,.05);
  }
  .status-pill i{
    width:6px;
    height:6px;
    border-radius:50%;
    background:#7dbfae;
    box-shadow:0 0 0 3px rgba(125,191,174,.14);
  }
  .sound-toggle{
    display:inline-flex;
    align-items:center;
    gap:6px;
    height:32px;
    padding:0 12px;
    border:1px solid rgba(255,255,255,.82);
    border-radius:999px;
    background:rgba(255,255,255,.55);
    color:#64717c;
    font-family:var(--sans);
    font-size:10px;
    cursor:pointer;
    box-shadow:0 3px 10px rgba(72,90,103,.05);
    transition:background .2s ease, color .2s ease, transform .2s ease;
  }
  .sound-toggle:hover{background:#fffdf9;color:#3e4d5c;transform:translateY(-1px)}
  .sound-toggle.is-muted{color:#9b8376;background:rgba(252,244,236,.68)}
  .sound-toggle svg{width:14px;height:14px;stroke:currentColor;fill:none;stroke-width:1.6}
  .stage{
    position:relative;
    padding:7px;
    border:1px solid rgba(255,255,255,.9);
    border-radius:27px;
    background:rgba(255,255,255,.46);
    box-shadow:var(--shadow),0 2px 4px rgba(76,92,106,.05);
  }
  .stage::before,.stage::after{display:none}
  .screen{
    position:relative;
    width:100%;
    aspect-ratio:16/9;
    overflow:hidden;
    border-radius:21px;
    background:#dbe7e7;
    box-shadow:inset 0 0 0 1px rgba(53,73,88,.08);
    isolation:isolate;
  }
  .screen::after{display:none}
  canvas{
    display:block;
    width:100%;
    height:100%;
    image-rendering:pixelated;
    image-rendering:crisp-edges;
    background:#dfe9e7;
    outline:none;
    user-select:none;
    touch-action:none;
  }
  .hintbar{
    gap:6px 7px;
    padding:1px 3px 0;
    color:#7b8791;
    font-size:10px;
    min-height:28px;
  }
  .hint{
    display:inline-flex;
    align-items:center;
    gap:5px;
    padding:4px 8px;
    border:1px solid rgba(255,255,255,.74);
    border-radius:999px;
    background:rgba(255,255,255,.40);
    white-space:nowrap;
  }
  .hint + .hint::before{display:none}
  kbd{
    min-width:19px;
    height:18px;
    padding:0 4px;
    border:1px solid rgba(75,95,110,.18);
    border-bottom-color:rgba(75,95,110,.25);
    border-radius:5px;
    background:#fffdfa;
    color:#566472;
    font-family:var(--mono);
    font-size:9px;
    box-shadow:0 1px 2px rgba(70,88,102,.08);
  }
  .hintbar .sig{color:#a3adb4;font-size:8px}
  .hintbar .sig b{color:#87939c}
  .is-hidden{display:none !important}

  /* ---------------- overlay root ---------------- */
  .ui-layer{
    position:absolute;
    inset:0;
    z-index:8;
    pointer-events:none;
    font-family:var(--sans);
    color:var(--ink);
  }
  .ui-layer button{font-family:var(--sans)}

  /* ---------------- mission select ---------------- */
  .screen-menu{
    position:absolute;
    inset:0;
    z-index:20;
    pointer-events:auto;
    overflow-y:auto;
    overflow-x:hidden;
    scrollbar-width:none;
    -ms-overflow-style:none;
    color:var(--ink);
    background:
      radial-gradient(circle at 96% 104%, rgba(205,235,231,.58) 0%, rgba(205,235,231,0) 28%),
      radial-gradient(ellipse 58% 72% at 4% 0%, #dceef5 0%, rgba(220,238,245,0) 68%),
      radial-gradient(ellipse 48% 62% at 100% 0%, #fae8df 0%, rgba(250,232,223,0) 64%),
      linear-gradient(145deg,#fbfaf6 0%,#faf6ef 44%,#eef5f2 100%);
  }
  .screen-menu::-webkit-scrollbar{width:0;height:0}
  .noscript-note{
    position:relative;
    z-index:70;
    margin:0 auto;
    width:100%;
    padding:10px 14px;
    border:1px solid rgba(185,123,103,.2);
    border-radius:10px;
    background:#fff8f2;
    color:#956b5d;
    font-size:11px;
    line-height:1.6;
    text-align:center;
  }
  .menu-art{
    position:absolute;
    top:8%;
    right:3.5%;
    width:min(45%,520px);
    height:auto;
    pointer-events:none;
    color:#92adb4;
    opacity:.38;
  }
  .menu-art .flight-path{
    fill:none;
    stroke:currentColor;
    stroke-width:1.2;
    stroke-linecap:round;
    stroke-dasharray:2 8;
    opacity:.55;
  }
  .menu-art circle{fill:currentColor;opacity:.55}
  .menu-art .ghost-jet{
    fill:currentColor;
    stroke:currentColor;
    stroke-width:.6;
    stroke-linejoin:round;
    opacity:.52;
  }
  .screen-menu::before{
    content:"";
    position:absolute;
    inset:0;
    pointer-events:none;
    opacity:.55;
    background-image:radial-gradient(rgba(65,85,101,.12) 1px,transparent 1px);
    background-size:16px 16px;
    -webkit-mask-image:linear-gradient(to bottom,rgba(0,0,0,.48),transparent 72%);
    mask-image:linear-gradient(to bottom,rgba(0,0,0,.48),transparent 72%);
  }
  .menu-content{
    position:relative;
    z-index:2;
    width:min(1080px,100%);
    min-height:100%;
    margin:0 auto;
    padding:clamp(22px,3.6vh,34px) clamp(22px,3.8vw,42px) 18px;
    display:flex;
    flex-direction:column;
    justify-content:center;
  }
  .menu-head{
    display:flex;
    align-items:flex-end;
    justify-content:space-between;
    gap:24px;
  }
  .menu-eyebrow{
    display:flex;
    align-items:center;
    gap:8px;
    font-family:var(--mono);
    font-size:9.5px;
    font-weight:600;
    letter-spacing:.15em;
    color:#84939e;
    text-transform:uppercase;
  }
  .menu-eyebrow::before{
    content:"";
    width:22px;
    height:1px;
    background:#b6c3ca;
  }
  .menu-title{
    margin:9px 0 6px;
    font-family:var(--display);
    font-size:clamp(29px,3.4vw,42px);
    line-height:1.08;
    letter-spacing:-.04em;
    font-weight:650;
    color:#273545;
  }
  .menu-title em{
    font-style:normal;
    color:#7f9ba9;
    font-weight:400;
  }
  .menu-sub{
    margin:0;
    max-width:620px;
    color:#6f7d88;
    font-size:clamp(11.5px,.95vw,13px);
    line-height:1.7;
  }
  .menu-stamp{
    flex:none;
    padding-bottom:5px;
    text-align:right;
    color:#8e9aa2;
    font-family:var(--mono);
    font-size:9px;
    line-height:1.8;
    letter-spacing:.07em;
  }
  .menu-stamp b{color:#71818d;font-weight:600}
  .hangar-cta{display:flex;align-items:center;gap:14px;width:100%;margin-top:clamp(13px,2.2vh,20px);
    padding:12px 17px 12px 13px;text-align:left;border:1px solid rgba(139,153,144,.22);border-radius:16px;
    background:linear-gradient(110deg,rgba(252,248,239,.9),rgba(237,243,235,.74));color:#4a5f59;
    box-shadow:0 7px 22px rgba(88,106,99,.07),inset 0 0 0 1px rgba(128,151,139,.05);cursor:pointer;
    transition:transform .18s ease,box-shadow .18s ease,background .18s ease}
  .hangar-cta:hover{transform:translateY(-2px);background:linear-gradient(110deg,#fdfaf4,#eef4ec);
    box-shadow:0 12px 28px rgba(75,98,91,.11)}
  .hangar-cta-mark{width:48px;height:48px;flex:none;display:grid;place-items:center;border-radius:13px;
    background:#819b8e;color:#f7fbf7;box-shadow:0 5px 13px rgba(76,104,91,.16)}
  .hangar-cta-mark svg{width:29px;height:29px;fill:none;stroke:currentColor;stroke-width:1.35;stroke-linecap:round;stroke-linejoin:round}
  .hangar-cta-copy{display:flex;flex-direction:column;gap:1px;min-width:0;flex:1}
  .hangar-cta-copy small{font:600 8px var(--mono);letter-spacing:.13em;color:#8a9c94}
  .hangar-cta-copy strong{font:650 20px var(--display);color:#405751;line-height:1.15}
  .hangar-cta-copy span{font-size:9px;color:#83958f;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
  .hangar-cta-go{flex:none;font:600 9px var(--mono);color:#708c81;white-space:nowrap}
  .hangar-cta-go b{font-size:15px;margin-left:4px}
  @media (max-width:800px){
    .hangar-cta{padding:9px 10px;gap:9px}
    .hangar-cta-mark{width:38px;height:38px}
    .hangar-cta-copy strong{font-size:16px}
    .hangar-cta-copy span,.hangar-cta-go{display:none}
  }
  .mode-grid{
    display:grid;
    grid-template-columns:repeat(4,minmax(0,1fr));
    gap:11px;
    margin-top:clamp(13px,2.2vh,21px);
  }
  .mode-card{
    --card-color:var(--blue);
    --card-soft:var(--blue-soft);
    position:relative;
    display:flex;
    flex-direction:column;
    align-items:stretch;
    min-height:clamp(188px,24vh,220px);
    padding:15px 16px 13px;
    border:1px solid rgba(255,255,255,.92);
    border-radius:19px;
    background:rgba(255,255,255,.60);
    box-shadow:0 13px 30px rgba(72,89,104,.08),inset 0 1px rgba(255,255,255,.9);
    color:var(--ink);
    text-align:left;
    cursor:pointer;
    overflow:hidden;
    transition:transform .22s ease,box-shadow .22s ease,border-color .22s ease,background .22s ease;
  }
  .mode-card::after{
    content:"";
    position:absolute;
    right:-44px;
    bottom:-52px;
    width:138px;
    height:138px;
    border-radius:50%;
    background:radial-gradient(circle,var(--card-soft) 0%,rgba(255,255,255,0) 70%);
    opacity:.95;
    pointer-events:none;
  }
  .mode-card:hover{
    transform:translateY(-3px);
    border-color:rgba(255,255,255,1);
    background:rgba(255,255,255,.78);
    box-shadow:0 20px 38px rgba(72,89,104,.13),inset 0 1px rgba(255,255,255,.9);
  }
  .mode-card:focus-visible{
    outline:2px solid var(--card-color);
    outline-offset:3px;
  }
  .mode-card.mode-ground{--card-color:#bd8b5e;--card-soft:var(--sand-soft)}
  .mode-card.mode-sea{--card-color:#58a9b2;--card-soft:var(--aqua-soft)}
  .mode-card.mode-bvr{--card-color:#6a8fb5;--card-soft:#e6eff7}
  .card-top{display:flex;align-items:center;justify-content:space-between;gap:10px}
  .card-index{
    font-family:var(--mono);
    font-size:9px;
    letter-spacing:.1em;
    color:#9da8b0;
  }
  .card-kicker{
    font-family:var(--mono);
    font-size:8px;
    font-weight:600;
    letter-spacing:.09em;
    color:var(--card-color);
    text-transform:uppercase;
  }
  .card-icon{
    width:44px;
    height:44px;
    margin-top:12px;
    display:grid;
    place-items:center;
    border-radius:13px;
    background:var(--card-soft);
    color:var(--card-color);
  }
  .card-icon svg{width:25px;height:25px;display:block;stroke:currentColor;fill:none;stroke-width:1.55;stroke-linecap:round;stroke-linejoin:round}
  .card-title{
    margin-top:10px;
    font-family:var(--sans);
    font-size:clamp(16px,1.55vw,19px);
    line-height:1.2;
    font-weight:650;
    letter-spacing:-.015em;
    color:#2b3a49;
  }
  .card-title span{
    margin-left:6px;
    font-family:var(--mono);
    font-size:8px;
    font-weight:400;
    letter-spacing:.05em;
    color:#96a1a9;
  }
  .card-desc{
    margin:6px 0 0;
    max-width:275px;
    color:#6c7a85;
    font-size:clamp(10.5px,.9vw,12px);
    line-height:1.65;
  }
  .card-foot{
    position:relative;
    z-index:1;
    display:flex;
    align-items:center;
    justify-content:space-between;
    gap:8px;
    margin-top:auto;
    padding-top:10px;
    border-top:1px solid rgba(63,82,97,.08);
    color:#909ca5;
    font-size:9.5px;
  }
  .card-go{
    display:flex;
    align-items:center;
    gap:5px;
    color:var(--card-color);
    font-size:10px;
    font-weight:600;
  }
  .card-go svg{width:12px;height:12px;stroke:currentColor;fill:none;stroke-width:1.7;transition:transform .2s ease}
  .mode-card:hover .card-go svg{transform:translateX(3px)}
  .side-row{
    display:flex;
    align-items:stretch;
    gap:10px;
    margin-top:12px;
  }
  .mini-card{
    display:flex;
    align-items:center;
    gap:9px;
    flex:1;
    min-height:56px;
    padding:9px 13px;
    border:1px solid rgba(255,255,255,.8);
    border-radius:14px;
    background:rgba(255,255,255,.46);
    color:#51606d;
    text-align:left;
    cursor:pointer;
    box-shadow:0 4px 14px rgba(72,89,104,.045);
    transition:background .2s ease,transform .2s ease,border-color .2s ease;
  }
  .mini-card:hover{background:rgba(255,255,255,.74);transform:translateY(-1px);border-color:rgba(255,255,255,.95)}
  .mini-card:focus-visible{outline:2px solid #a7bcc7;outline-offset:2px}
  .mini-icon{
    display:grid;
    place-items:center;
    width:34px;
    height:34px;
    flex:none;
    border-radius:10px;
    background:rgba(231,242,244,.9);
    color:#83a4b2;
  }
  .mini-icon svg{width:19px;height:19px;stroke:currentColor;fill:none;stroke-width:1.5;stroke-linecap:round;stroke-linejoin:round}
  .mini-copy{display:flex;flex-direction:column;gap:2px;min-width:0}
  .mini-copy strong{font-size:12px;font-weight:600;color:#556471}
  .mini-copy span{font-size:10px;color:#8f9ca5;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
  .mini-key{
    margin-left:auto;
    flex:none;
    display:grid;
    place-items:center;
    width:21px;
    height:21px;
    border-radius:6px;
    border:1px solid rgba(79,99,114,.12);
    background:rgba(255,255,255,.66);
    color:#96a2aa;
    font-family:var(--mono);
    font-size:9px;
  }
  .menu-note{
    align-self:center;
    margin-left:auto;
    color:#8e9ba4;
    font-size:9.5px;
    line-height:1.6;
    text-align:right;
  }
  .menu-note kbd{
    height:18px;
    min-width:18px;
    padding:0 4px;
    border-radius:5px;
    border-color:rgba(80,99,113,.12);
    background:#fffdf9;
    color:#7f8a93;
    box-shadow:none;
  }
  .menu-footer{
    display:flex;
    align-items:center;
    justify-content:space-between;
    gap:16px;
    flex-wrap:wrap;
    margin-top:13px;
    color:#8d99a2;
    font-size:9.5px;
  }
  .menu-footer .left-hint{display:flex;align-items:center;gap:7px;flex-wrap:wrap}
  .menu-footer .sep{width:3px;height:3px;border-radius:50%;background:#c5ced3}
  .menu-footer kbd{
    display:inline-grid;
    place-items:center;
    min-width:17px;
    height:17px;
    padding:0 4px;
    border:1px solid rgba(79,99,114,.12);
    border-radius:5px;
    background:rgba(255,255,255,.62);
    color:#7e8b94;
    font-family:var(--mono);
    font-size:8px;
    box-shadow:none;
  }
  .menu-version{font-family:var(--mono);font-size:8.5px;letter-spacing:.08em;color:#a2acb3}

  /* ---------------- in-flight HUD ---------------- */
  .game-hud{
    position:absolute;
    inset:0;
    z-index:10;
    pointer-events:none;
    color:var(--ink);
  }
  .hud-alt-center{
    position:absolute;
    z-index:12;
    left:50%;
    top:18px;
    transform:translateX(-50%);
    display:flex;
    align-items:baseline;
    gap:5px;
    padding:3px 9px;
    border-radius:999px;
    border:1px solid rgba(255,255,255,.8);
    background:rgba(18,29,28,.42);
    color:rgba(244,246,227,.9);
    font-family:var(--mono);
    font-size:7px;
    letter-spacing:.08em;
    box-shadow:0 2px 10px rgba(0,0,0,.18);
    pointer-events:none;
  }
  .hud-alt-center b{font-size:12px;color:#fff8dc;letter-spacing:.03em;font-weight:700}
  .hud-alt-center i{font-style:normal;font-size:7px;opacity:.7}
  .hud-mobile-status{display:none}
  .glass{
    background:rgba(255,252,247,.87);
    border:1px solid rgba(255,255,255,.95);
    box-shadow:var(--shadow-soft),inset 0 1px rgba(255,255,255,.92);
    -webkit-backdrop-filter:blur(16px) saturate(1.08);
    backdrop-filter:blur(16px) saturate(1.08);
  }
  .hud-mission{
    position:absolute;
    top:13px;
    left:13px;
    width:min(320px,34%);
    padding:12px 15px 11px;
    border-radius:17px;
  }
  .hud-mode-line{
    display:flex;
    align-items:center;
    gap:7px;
    font-family:var(--mono);
    font-size:9px;
    letter-spacing:.08em;
    color:#84919a;
    text-transform:uppercase;
  }
  .hud-mode-dot{width:6px;height:6px;border-radius:50%;background:#7fbfae;box-shadow:0 0 0 3px rgba(127,191,174,.14)}
  .hud-mode-code{
    margin-left:auto;
    padding:2px 6px;
    border-radius:5px;
    background:rgba(120,160,180,.10);
    color:#718b9a;
    font-size:8.5px;
  }
  .hud-objective{
    margin:6px 0 0;
    font-family:var(--sans);
    font-size:clamp(14px,1.35vw,16px);
    line-height:1.35;
    font-weight:650;
    letter-spacing:-.01em;
    color:#303f4e;
  }
  .hud-mission-meta{
    display:flex;
    align-items:center;
    gap:11px;
    margin-top:7px;
    color:#7e8b95;
    font-family:var(--mono);
    font-size:9px;
    letter-spacing:.03em;
  }
  .hud-mission-meta span{display:inline-flex;align-items:center;gap:4px}
  .hud-mission-meta span + span::before{content:"";width:3px;height:3px;border-radius:50%;background:#c0c9ce;margin-right:2px}
  .hud-progress{
    height:4px;
    margin-top:8px;
    border-radius:999px;
    background:rgba(83,105,118,.10);
    overflow:hidden;
  }
  .hud-progress i{
    display:block;
    width:0%;
    height:100%;
    border-radius:inherit;
    background:linear-gradient(90deg,#8fc4b5,#78aeaa);
    transition:width .3s ease;
  }
  .hud-radar{
    position:absolute;
    top:13px;
    right:13px;
    width:152px;
    padding:8px 8px 6px;
    border-radius:19px;
  }
  #radarCanvas{
    display:block;
    width:100%;
    height:auto;
    aspect-ratio:1;
    border-radius:12px;
    background:rgba(238,247,246,.72);
  }
  .radar-meta{
    display:flex;
    align-items:center;
    justify-content:space-between;
    padding:6px 3px 0;
    color:#89969e;
    font-family:var(--mono);
    font-size:8px;
    letter-spacing:.07em;
  }
  .hud-alert{
    position:absolute;
    top:17%;
    left:50%;
    transform:translate(-50%,-8px);
    display:flex;
    align-items:center;
    gap:14px;
    max-width:min(760px,calc(100% - 340px));
    min-width:380px;
    padding:14px 24px;
    border:2px solid rgba(235,183,157,.7);
    border-radius:18px;
    background:rgba(255,248,243,.97);
    color:#8d4634;
    font-size:15px;
    line-height:1.25;
    box-shadow:0 16px 44px rgba(62,52,40,.24),0 0 0 5px rgba(255,246,230,.16);
    opacity:0;
    visibility:hidden;
    transition:opacity .18s ease,transform .18s ease,visibility .18s;
    box-shadow:0 8px 20px rgba(122,83,63,.10);
    -webkit-backdrop-filter:blur(12px);
    backdrop-filter:blur(12px);
  }
  .hud-alert.show{opacity:1;visibility:visible;transform:translate(-50%,0)}
  .hud-alert.danger{border-color:rgba(234,120,108,.85);color:#9a3d3d;background:rgba(255,246,243,.98);animation:alertPulse 1.05s ease-in-out infinite}
  .alert-dot{width:12px;height:12px;flex:none;border-radius:50%;background:#e2a57f;box-shadow:0 0 0 6px rgba(226,165,127,.16)}
  .hud-alert.danger .alert-dot{background:#e5857e;box-shadow:0 0 0 7px rgba(229,133,126,.18)}
  .alert-copy{display:flex;flex-direction:column;align-items:flex-start;gap:4px;min-width:0}
  .alert-copy b{font-weight:700;font-size:21px;line-height:1.08;white-space:nowrap;letter-spacing:.01em}
  .alert-copy span{font-size:13px;line-height:1.35;color:currentColor;opacity:.86;white-space:normal}
  .hud-toast{
    position:absolute;
    top:7.5%;
    left:50%;
    transform:translate(-50%,-5px);
    display:flex;
    align-items:center;
    gap:12px;
    max-width:min(82%,780px);
    padding:13px 20px;
    border:1px solid rgba(255,255,255,.22);
    border-left:4px solid #dfbb89;
    border-radius:14px;
    background:rgba(27,41,48,.94);
    color:#fffdf8;
    box-shadow:0 14px 38px rgba(0,0,0,.3);
    opacity:0;
    visibility:hidden;
    transition:opacity .18s ease,transform .18s ease,visibility .18s;
    -webkit-backdrop-filter:blur(8px);
    backdrop-filter:blur(8px);
  }
  .hud-toast.show{opacity:1;visibility:visible;transform:translate(-50%,0)}
  .hud-toast strong{font-size:18px;font-weight:700;white-space:nowrap;color:#fff7df}
  .hud-toast span{font-size:13px;line-height:1.35;color:rgba(255,253,248,.82);white-space:normal}
  .hud-toast .toast-mark{width:8px;height:8px;flex:none;border-radius:50%;background:#dfbb89}
  @keyframes alertPulse{
    0%,100%{transform:translate(-50%,0) scale(1)}
    50%{transform:translate(-50%,0) scale(1.025)}
  }
  .hud-lock{
    position:absolute;
    right:13px;
    top:162px;
    transform:translateY(5px);
    display:flex;
    align-items:center;
    gap:9px;
    padding:8px 12px;
    border-radius:999px;
    border:1px solid rgba(233,198,145,.46);
    background:rgba(255,252,246,.9);
    color:#8a7661;
    opacity:0;
    visibility:hidden;
    transition:opacity .18s ease,transform .18s ease,visibility .18s;
    box-shadow:0 7px 18px rgba(92,74,51,.09);
    -webkit-backdrop-filter:blur(12px);
    backdrop-filter:blur(12px);
  }
  .hud-lock.show{opacity:1;visibility:visible;transform:translateY(0)}
  .lock-dot{
    width:15px;height:15px;flex:none;border-radius:50%;
    border:1.5px solid #d0a86c;position:relative;
  }
  .lock-dot::after{content:"";position:absolute;inset:4px;border-radius:50%;background:#d0a86c}
  .lock-copy{display:flex;align-items:baseline;gap:7px;white-space:nowrap}
  .lock-copy strong{font-size:10px;font-weight:650;color:#a57a47;letter-spacing:.02em}
  .lock-copy em{font-style:normal;font-size:9.5px;color:#978a7a;font-family:var(--mono);letter-spacing:.01em}
  .lock-key{
    display:flex;align-items:center;gap:3px;
    border-left:1px solid rgba(128,103,73,.14);
    padding-left:8px;
    font-family:var(--mono);font-size:9px;color:#9d866b;
  }
  .lock-key b{font-weight:600;color:#916d46}
  .hud-bottom{
    position:absolute;
    left:13px;
    right:13px;
    bottom:13px;
    display:grid;
    grid-template-columns:1.06fr 1.2fr 1.16fr;
    gap:9px;
    align-items:stretch;
  }
  .hud-instruments,.hud-energy,.hud-weapons{
    min-width:0;
    min-height:96px;
    padding:11px 14px;
    border-radius:17px;
  }
  .metrics{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:8px}
  .metric{min-width:0;border-right:1px solid rgba(69,87,101,.08);padding-right:7px}
  .metric:last-child{border-right:0;padding-right:0}
  .metric-label{
    display:block;
    color:#7f8c96;
    font-size:9px;
    letter-spacing:.04em;
    line-height:1.2;
    white-space:nowrap;
  }
  .metric-value{
    display:inline-block;
    margin-top:4px;
    color:#303f4e;
    font-family:var(--mono);
    font-size:clamp(20px,1.9vw,25px);
    line-height:1;
    font-weight:600;
    letter-spacing:-.04em;
    font-variant-numeric:tabular-nums;
  }
  .metric-unit{
    margin-left:3px;
    color:#95a1aa;
    font-family:var(--mono);
    font-size:8.5px;
    letter-spacing:.02em;
  }
  .metric .mini-bar{
    height:3px;
    margin-top:6px;
    border-radius:999px;
    background:rgba(83,105,118,.09);
    overflow:hidden;
  }
  .metric .mini-bar i{
    display:block;height:100%;width:50%;border-radius:inherit;background:#e2a685;
    transition:width .2s ease,background-color .2s ease;
  }
  .substats{
    display:flex;
    align-items:center;
    gap:11px;
    flex-wrap:wrap;
    margin-top:8px;
    padding-top:7px;
    border-top:1px solid rgba(69,87,101,.08);
    color:#7d8a94;
    font-size:9px;
    line-height:1.2;
  }
  .substats span{display:inline-flex;align-items:center;gap:3px;white-space:nowrap}
  .substats b{font-weight:600;color:#596a77;font-family:var(--mono);font-size:9px}
  .panel-head{
    display:flex;
    align-items:center;
    justify-content:space-between;
    gap:8px;
    color:#7d8a94;
    font-size:9.5px;
    line-height:1.2;
  }
  .panel-head b{
    color:#5c7d77;
    font-family:var(--mono);
    font-size:9px;
    font-weight:600;
    letter-spacing:.02em;
  }
  .bar-row{
    display:flex;
    align-items:center;
    gap:8px;
    margin-top:8px;
    color:#7d8a94;
    font-size:9px;
    line-height:1;
  }
  .bar-row > span{flex:none;width:46px}
  .bar-row .bar{flex:1;height:6px;border-radius:999px;background:rgba(76,96,109,.09);overflow:hidden}
  .bar-row .bar i{display:block;height:100%;width:0%;border-radius:inherit;transition:width .2s ease}
  .bar-row b{flex:none;width:29px;text-align:right;color:#65737e;font-family:var(--mono);font-size:9px;font-weight:500}
  .fill-aqua{background:linear-gradient(90deg,#92c7be,#72b9b2)}
  .fill-sand{background:linear-gradient(90deg,#e6c995,#d9b276)}
  .fill-coral{background:linear-gradient(90deg,#eab3a4,#df927f)}
  .fill-amber{background:linear-gradient(90deg,#efd6a1,#e2af67)}
  .panel-foot{
    display:flex;
    align-items:center;
    justify-content:space-between;
    gap:7px;
    margin-top:9px;
    padding-top:7px;
    border-top:1px solid rgba(69,87,101,.08);
    color:#8f9ba4;
    font-size:8.5px;
    white-space:nowrap;
  }
  .panel-foot b{color:#64747f;font-weight:600}
  .weapon-line{
    display:grid;
    grid-template-columns:repeat(3,minmax(0,1fr));
    gap:6px;
    padding-bottom:7px;
    border-bottom:1px solid rgba(69,87,101,.08);
  }
  .weapon{
    min-width:0;
    display:flex;
    align-items:baseline;
    gap:5px;
    white-space:nowrap;
  }
  .weapon em{font-style:normal;font-size:9px;color:#839099}
  .weapon b{font-family:var(--mono);font-size:19px;line-height:1;font-weight:600;color:#3b4b59;letter-spacing:-.03em}
  .hull-row{
    display:flex;
    align-items:center;
    gap:7px;
    margin-top:7px;
    color:#839099;
    font-size:9px;
    line-height:1;
  }
  .hull-row > span{flex:none;width:34px}
  .hull-row .bar{flex:1;height:4px;border-radius:999px;background:rgba(76,96,109,.09);overflow:hidden}
  .hull-row .bar i{display:block;height:100%;width:100%;border-radius:inherit;transition:width .2s ease}
  .hull-row b{flex:none;width:32px;text-align:right;color:#67757f;font-family:var(--mono);font-size:9px;font-weight:500}
  .weapon-line .weapon b.low{color:#cb7f70}
  .module-row{display:flex;align-items:center;gap:3px;margin-top:5px;font-size:8px;color:#839099;min-height:13px}
  .module-row > span{flex:none;width:24px}
  .module-pip{width:23px;height:13px;display:inline-flex;align-items:center;justify-content:center;
    border:1px solid rgba(78,101,108,.12);border-radius:4px;background:#edf5ef;color:#6f8179;
    font-style:normal;font-size:7px;line-height:1;transition:background .2s ease,color .2s ease}
  .module-pip.warn{background:#fae9cd;color:#987644;border-color:rgba(181,139,75,.25)}
  .module-pip.dead{background:#f6d8d2;color:#a85f54;border-color:rgba(187,99,84,.32)}
  .hud-module-diagram{position:absolute;left:15px;bottom:148px;z-index:5;width:166px;
    padding:8px 9px 7px;border-radius:13px;pointer-events:none}
  .hud-module-diagram .panel-head{margin-bottom:2px}
  .hud-module-diagram .panel-head b{font-size:8px}
  #moduleCanvas{display:block;width:100%;height:auto;image-rendering:auto}
  .module-legend{display:flex;flex-wrap:wrap;gap:3px 7px;margin-top:2px;font-size:7px;color:#7d8e8a}
  .module-legend span{display:inline-flex;align-items:center;gap:3px;white-space:nowrap}
  .module-legend i{width:7px;height:7px;border-radius:2px;border:1px solid rgba(48,67,69,.22);display:inline-block}
  .debug-panel{position:absolute;left:12px;top:12px;z-index:46;width:min(350px,calc(100% - 24px));
    max-height:calc(100% - 24px);overflow:auto;padding:9px 11px;border-radius:10px;
    border:1px solid rgba(126,205,174,.32);background:rgba(3,12,11,.9);
    color:#b9efd9;font:10px/1.46 "Cascadia Mono",Consolas,monospace;pointer-events:none;
    box-shadow:0 10px 28px rgba(0,0,0,.25)}
  .debug-panel .debug-head{display:flex;justify-content:space-between;gap:10px;align-items:center;
    color:#e6fff2;font-size:10px;letter-spacing:.08em;margin-bottom:6px}
  .debug-panel .debug-head b{color:#ffd88a;font-size:10px;font-weight:600}
  .debug-panel pre{margin:0;white-space:pre-wrap;word-break:break-word;font:inherit;color:inherit}
  .debug-panel .err{color:#ff9e8d}
  @media (max-width:800px){.debug-panel{width:calc(100% - 18px);left:9px;top:9px;font-size:9px}}
  @media (max-width:800px){
    .hud-module-diagram{width:132px;left:9px;bottom:114px;padding:6px 7px}
    .module-legend{font-size:6px;gap:2px 5px}
  }
  .hud-mission.flash-old{animation:none}

  /* ---------------- modal layers ---------------- */
  .modal-card.tutorial-card{
    width:min(1060px,96vw);
    max-height:calc(100dvh - 28px);
    overflow-y:auto;
    padding:28px 32px 24px;
  }
  .save-world-toggle{
    flex:none;height:28px;padding:0 10px;margin-left:8px;
    border:1px solid rgba(164,146,115,.28);border-radius:999px;
    background:rgba(255,249,238,.72);color:#8a7250;
    font:700 8px var(--mono);letter-spacing:.02em;white-space:nowrap;cursor:pointer;
    transition:background .16s ease,border-color .16s ease,color .16s ease;
  }
  .save-world-toggle:hover{background:#fff8ea;border-color:rgba(164,146,115,.55);color:#6e512b}
  body.in-battle .save-world-toggle{display:none}
  .modal-card.world-card{
    width:min(760px,95vw);
    max-height:calc(100dvh - 30px);
    overflow-y:auto;
    padding:26px 28px 22px;
  }
  .world-toolbar{
    display:flex;align-items:center;justify-content:space-between;gap:12px;
    margin:16px 0 10px;padding:10px 12px;border-radius:13px;
    background:rgba(244,247,242,.78);border:1px solid rgba(75,97,108,.1);
  }
  .world-new-btn{min-height:36px;padding:0 18px;font-size:12px}
  .world-toolbar-note{color:#8c9995;font-size:10px}
  .world-list{display:flex;flex-direction:column;gap:8px}
  .world-row{
    display:flex;align-items:center;justify-content:space-between;gap:14px;
    padding:12px 14px;border-radius:13px;
    border:1px solid rgba(75,97,108,.12);background:rgba(255,253,248,.72);
  }
  .world-row.is-current{border-color:rgba(99,151,132,.42);background:rgba(238,248,240,.86)}
  .world-main{min-width:0}
  .world-name{display:flex;align-items:center;gap:7px;flex-wrap:wrap;color:#394b48;font-size:14px;font-weight:700}
  .world-current-tag{
    padding:2px 6px;border-radius:999px;background:#d7eadc;color:#4d7d64;
    font:700 8px var(--mono);letter-spacing:.04em;
  }
  .world-meta{margin-top:4px;color:#7e8d88;font-size:10px;line-height:1.55}
  .world-time{margin-top:2px;color:#a0aaa3;font:600 8px var(--mono)}
  .world-switch{flex:none;min-height:32px;padding:0 12px;font-size:10px}
  .world-switch[disabled]{opacity:.55;cursor:default}
  .world-footer{display:flex;align-items:center;justify-content:space-between;gap:12px;margin-top:14px;color:#8e9a93;font-size:10px}
  .modal-card.reset-confirm-card{
    width:min(540px,94vw);
    padding:30px 32px 26px;
  }
  .reset-confirm-card .modal-title{font-size:32px}
  .reset-confirm-card .modal-sub{font-size:13px;line-height:1.8}
  .reset-confirm-card .btn-primary{background:#9c4f42;color:#fffaf3}
  .reset-confirm-card .btn-primary:hover{background:#864236}
  .tutorial-head{display:flex;align-items:flex-start;justify-content:space-between;gap:18px}
  .tutorial-close{
    flex:none;width:34px;height:34px;border-radius:50%;
    border:1px solid rgba(80,99,112,.14);background:rgba(255,255,255,.6);
    color:#6f7d87;font-size:19px;line-height:1;cursor:pointer;
  }
  .tutorial-grid{
    display:grid;grid-template-columns:repeat(2,minmax(0,1fr));
    gap:11px;margin-top:16px;
  }
  .tutorial-section{
    border:1px solid rgba(75,97,108,.11);
    border-radius:15px;
    background:rgba(244,247,244,.72);
    padding:13px 15px 14px;
  }
  .tutorial-section h3{margin:0 0 6px;font-size:14px;color:#33434f}
  .tutorial-section p{margin:0;color:#65747e;font-size:11px;line-height:1.65}
  .tutorial-section kbd{min-width:20px;height:19px;border-radius:5px;font-size:9px;background:#fffdf8;border:1px solid rgba(76,99,109,.16);color:#53616b;box-shadow:none}
  .tutorial-keys{display:flex;flex-wrap:wrap;gap:5px;margin-top:8px;color:#8b98a1;font-size:9px;align-items:center}
  .tutorial-footer{display:flex;justify-content:space-between;align-items:center;gap:12px;margin-top:16px;color:#8b98a1;font-size:10px}
  .modal-layer{
    position:absolute;
    inset:0;
    z-index:30;
    display:grid;
    place-items:center;
    padding:20px;
    background:rgba(51,65,79,.22);
    -webkit-backdrop-filter:blur(7px) saturate(.92);
    backdrop-filter:blur(7px) saturate(.92);
    pointer-events:auto;
    animation:fadeIn .2s ease both;
  }
  .modal-card{
    width:min(470px,100%);
    border:1px solid rgba(255,255,255,.95);
    border-radius:23px;
    background:rgba(255,252,247,.97);
    box-shadow:0 30px 70px rgba(57,73,88,.22),inset 0 1px rgba(255,255,255,.9);
    padding:25px 27px 22px;
    color:var(--ink);
    animation:riseIn .24s ease both;
  }
  .modal-eyebrow{
    display:flex;align-items:center;gap:7px;
    font-family:var(--mono);font-size:9.5px;letter-spacing:.12em;color:#8d99a2;text-transform:uppercase;
  }
  .modal-eyebrow::before{content:"";width:16px;height:1px;background:#c3ccd1}
  .modal-title{
    margin:9px 0 4px;
    font-family:var(--display);
    font-size:29px;
    line-height:1.18;
    font-weight:650;
    letter-spacing:-.035em;
    color:#2a3847;
  }
  .modal-sub{
    margin:0;
    color:#7b8892;
    font-size:12px;
    line-height:1.65;
  }
  .modal-actions{
    display:flex;
    flex-wrap:wrap;
    gap:8px;
    margin-top:20px;
  }
  .btn{
    appearance:none;
    border:1px solid transparent;
    border-radius:11px;
    min-height:40px;
    padding:0 17px;
    font-family:var(--sans);
    font-size:12px;
    font-weight:600;
    cursor:pointer;
    transition:transform .18s ease,box-shadow .18s ease,background .18s ease,border-color .18s ease;
  }
  .btn:hover{transform:translateY(-1px)}
  .btn:focus-visible{outline:2px solid #9eb9c7;outline-offset:2px}
  .btn-primary{
    background:#2f4050;
    color:#fffdf8;
    box-shadow:0 7px 16px rgba(47,64,80,.17);
  }
  .btn-primary:hover{background:#283845;box-shadow:0 9px 20px rgba(47,64,80,.22)}
  .btn-soft{
    background:rgba(236,240,240,.85);
    color:#5d6d7b;
    border-color:rgba(255,255,255,.9);
  }
  .btn-soft:hover{background:#f3f6f5}
  .btn-quiet{
    background:transparent;
    color:#8a969f;
    border-color:rgba(79,99,114,.12);
  }
  .btn-quiet:hover{color:#596977;border-color:rgba(79,99,114,.24);background:rgba(255,255,255,.42)}
  .modal-hints{
    display:flex;
    flex-wrap:wrap;
    gap:9px 13px;
    margin-top:13px;
    color:#8f9ba4;
    font-size:9.5px;
  }
  .modal-hints span{display:inline-flex;align-items:center;gap:4px}
  .modal-hints kbd{
    min-width:19px;height:18px;border-radius:5px;font-size:8.5px;
    border:1px solid rgba(79,99,114,.12);background:#fffdfa;color:#8a969f;box-shadow:none;
  }
  .result-head{
    display:flex;
    align-items:flex-start;
    justify-content:space-between;
    gap:14px;
  }
  .result-seal{
    display:grid;place-items:center;
    width:52px;height:52px;flex:none;
    border-radius:16px;
    background:var(--aqua-soft);
    color:#5c9f98;
    font-family:var(--mono);font-size:22px;font-weight:600;
  }
  .result-seal.loss{background:var(--coral-soft);color:#c17c6d}
  .result-stats{
    display:grid;
    grid-template-columns:repeat(4,1fr);
    gap:8px;
    margin-top:18px;
  }
  .stat{
    border-radius:12px;
    background:rgba(241,243,241,.78);
    padding:10px 9px;
    min-width:0;
  }
  .stat span{display:block;color:#8c99a2;font-size:9px;letter-spacing:.03em;white-space:nowrap}
  .stat b{display:block;margin-top:4px;font-family:var(--mono);font-size:16px;line-height:1;color:#42525f;font-weight:600;letter-spacing:-.03em;white-space:nowrap}
  .result-divider{height:1px;background:rgba(79,99,114,.09);margin:18px 0 0}

  .error-layer{
    position:absolute;inset:0;z-index:60;display:grid;place-items:center;padding:22px;
    background:#fbf8f2;color:#4b5a66;text-align:center;
  }
  .error-layer h3{margin:0 0 6px;font-size:18px;color:#2e3c4b}
  .error-layer p{margin:0;font-size:11px;color:#85919a;line-height:1.6;max-width:480px}
  .error-layer code{display:inline-block;margin-top:10px;padding:7px 10px;border-radius:8px;background:#f0ece4;color:#a26e63;font-size:10px}

  @keyframes fadeIn{from{opacity:0}to{opacity:1}}
  @keyframes riseIn{from{opacity:0;transform:translateY(8px)}to{opacity:1;transform:translateY(0)}}
  @keyframes softFloat{0%,100%{transform:translateY(0)}50%{transform:translateY(-3px)}}

  @media (max-width:1050px){
    .menu-content{width:min(940px,100%)}
    .hud-mission{width:min(285px,36%)}
    .hud-lock{top:152px}
    .hud-toast{max-width:58%}
  }
  @media (max-width:940px){
    .hud-bottom{grid-template-columns:1.04fr 1.2fr}
    .hud-energy{display:none}
  }
  @media (max-width:800px){
    .shell{width:min(1240px,100vw - 24px);gap:9px}
    body{padding:12px}
    .header-actions .status-pill{display:none}
    .brand-line strong{font-size:15px}
    .brand-line span{font-size:8px}
    .brand-sub{font-size:7.5px}
    .menu-content{padding:18px 18px 14px}
    .menu-head{align-items:flex-start}
    .menu-stamp{display:none}
    .menu-sub{max-width:100%}
    .mode-grid{grid-template-columns:1fr;gap:8px}
    .mode-card{min-height:0;padding:12px 14px}
    .card-icon{float:right;margin-top:-30px;width:38px;height:38px}
    .card-title{margin-top:5px}
    .card-foot{display:none}
    .side-row{flex-wrap:wrap}
    .menu-note{display:none}
    .hud-mission{width:min(255px,44%);padding:9px 11px}
    .hud-objective{font-size:13px}
    .hud-radar{width:120px;padding:6px}
    .hud-alert{top:auto;bottom:119px;max-width:calc(100% - 28px);min-width:0}
    .hud-toast{top:auto;bottom:167px;max-width:calc(100% - 40px)}
    .hud-bottom{grid-template-columns:1fr 1fr;bottom:9px;left:9px;right:9px;gap:7px}
    .hud-instruments,.hud-weapons{padding:9px 10px;min-height:82px}
    .metric-value{font-size:18px}
    .metric-label{font-size:8px}
    .weapon b{font-size:16px}
    .hud-lock{top:132px;right:9px;padding:7px 10px}
    .hintbar{display:none}
  }
  /* ---------------- 3D canvas + era selection ---------------- */
  #scene3d{
    position:absolute;
    inset:0;
    z-index:0;
    display:block;
    width:100%;
    height:100%;
    background:#dfeef1;
    image-rendering:auto;
  }
  .scene-vignette{
    position:absolute;
    inset:0;
    z-index:2;
    pointer-events:none;
    background:
      radial-gradient(ellipse at 50% 44%, transparent 54%, rgba(47,73,76,.14) 100%),
      linear-gradient(180deg,rgba(255,255,255,.06),transparent 16%,transparent 80%,rgba(42,61,62,.08));
  }
  #game.tactical{
    position:absolute;
    inset:0;
    z-index:3;
    display:block;
    width:100%;
    height:100%;
    background:transparent;
    pointer-events:none;
  }
  .plane-screen{
    overflow-y:auto;
    overflow-x:hidden;
    overscroll-behavior:contain;
    scrollbar-width:thin;
    scrollbar-color:rgba(95,128,131,.35) transparent;
    background:
      radial-gradient(ellipse 62% 76% at 6% 0%, #dfeef5 0%, rgba(223,238,245,0) 68%),
      radial-gradient(ellipse 48% 62% at 100% 0%, #f9e5dc 0%, rgba(249,229,220,0) 64%),
      radial-gradient(circle at 92% 100%, rgba(202,233,226,.5) 0%, rgba(202,233,226,0) 30%),
      linear-gradient(145deg,#fbfaf6 0%,#f8f4ed 45%,#edf5f2 100%);
  }
  .plane-screen::-webkit-scrollbar{width:6px}
  .plane-screen::-webkit-scrollbar-track{background:transparent}
  .plane-screen::-webkit-scrollbar-thumb{background:rgba(95,128,131,.3);border-radius:999px}
  .plane-content{
    position:relative;
    z-index:2;
    width:min(1080px,100%);
    min-height:100%;
    margin:0 auto;
    padding:clamp(16px,2.8vh,26px) clamp(20px,3.6vw,38px) 14px;
    display:flex;
    flex-direction:column;
    justify-content:center;
  }
  .map-picker{display:flex;align-items:center;gap:9px;margin:8px 0 0}
  .map-picker-label{font-size:8px;letter-spacing:.12em;color:#82949a;flex:none}
  .map-tabs{display:flex;flex-wrap:wrap;gap:5px;min-width:0}
  .map-tab{height:24px;padding:0 9px;border:1px solid rgba(75,98,108,.14);border-radius:7px;
    background:rgba(255,255,255,.52);color:#667a7c;font:600 9px "Cascadia Mono",Consolas,monospace;
    cursor:pointer;white-space:nowrap}
  .map-tab:hover{background:#fff;border-color:rgba(75,120,112,.3)}
  .map-tab.is-selected{background:#3f776b;color:#f7fff6;border-color:#3f776b}
  @media (max-width:800px){
    .map-picker{align-items:flex-start}
    .map-picker-label{padding-top:5px}
    .map-tab{height:20px;padding:0 6px;font-size:8px}
  }
  .plane-head{
    display:grid;
    grid-template-columns:auto 1fr auto;
    align-items:center;
    gap:18px;
  }
  .plane-back{
    display:inline-flex;
    align-items:center;
    gap:5px;
    height:32px;
    padding:0 12px 0 9px;
    border:1px solid rgba(255,255,255,.85);
    border-radius:999px;
    background:rgba(255,255,255,.55);
    color:#77858f;
    font-family:var(--sans);
    font-size:10px;
    cursor:pointer;
    box-shadow:0 3px 10px rgba(72,90,103,.05);
    transition:background .2s ease,color .2s ease,transform .2s ease;
  }
  .plane-back:hover{background:#fffdf9;color:#445360;transform:translateX(-2px)}
  .plane-back svg{width:14px;height:14px;stroke:currentColor;fill:none;stroke-width:1.7;stroke-linecap:round;stroke-linejoin:round}
  .plane-head-main{min-width:0}
  .nation-emblem{position:relative;width:48px;height:48px;flex:none;border-radius:50%;
    display:grid;place-items:center;background:linear-gradient(150deg,var(--nat-bg),#f1e9dc);color:var(--nat-fg);
    box-shadow:0 0 0 2px var(--nat-ring),inset 0 0 0 5px color-mix(in srgb,var(--nat-accent) 30%,#fdfaf4),0 3px 10px rgba(74,88,79,.09)}
  .nation-emblem::before{content:"";position:absolute;inset:7px;border-radius:50%;
    border:1px solid color-mix(in srgb,var(--nat-accent) 36%,#c9b99f)}
  .nation-emblem i{position:absolute;inset:0;border-radius:50%;
    background:conic-gradient(from 0deg,transparent 0 22%,color-mix(in srgb,var(--nat-accent) 32%,transparent) 22% 25%,transparent 25% 47%,color-mix(in srgb,var(--nat-fg) 22%,transparent) 47% 50%,transparent 50% 72%,color-mix(in srgb,var(--nat-accent) 32%,transparent) 72% 75%,transparent 75%);
    opacity:.5;filter:saturate(.68)}
  .nation-emblem b{position:relative;z-index:1;font:700 8px var(--mono);letter-spacing:.03em}
  .nation-emblem.nation-lg{width:64px;height:64px}
  .nation-emblem.nation-lg b{font-size:10px}
  .plane-nation-wrap{display:flex;align-items:center;gap:10px;min-width:0}
  .plane-nation-wrap > div{min-width:0}
  body.in-battle .research-toggle{display:none}
  .research-screen{overflow-y:auto;background:
    radial-gradient(ellipse 62% 66% at 8% 0%, #e8efe7 0%, rgba(232,239,231,0) 68%),
    radial-gradient(ellipse 40% 52% at 100% 0%, #f3e7dd 0%, rgba(243,231,221,0) 70%), #f3f0e7}
  .research-target-banner{display:flex;align-items:center;gap:10px;min-height:58px;margin:12px 0 9px;
    padding:8px 12px;border:1px solid rgba(132,151,142,.18);border-radius:12px;
    background:rgba(252,249,241,.72)}
  .target-kicker{display:flex;flex-direction:column;gap:2px;flex:none;min-width:58px;
    font:600 8px var(--mono);color:#879891;letter-spacing:.04em}
  .target-kicker b{font:500 8px var(--sans);color:#b18c55}
  .target-icon{width:82px;height:38px;flex:none;display:grid;place-items:center;border-radius:9px;
    background:rgba(255,255,255,.44);border:1px solid rgba(127,148,139,.12)}
  .target-icon .tech-plane-svg{width:92%;height:34px}
  .target-copy{display:flex;flex-direction:column;gap:1px;min-width:110px}
  .target-copy small{font-size:7px;color:#8b9b95}
  .target-copy strong{font:600 12px var(--sans);color:#48625c}
  .target-meter{display:flex;align-items:center;gap:7px;flex:1;min-width:120px}
  .target-meter > span{display:block;flex:1;height:3px;border-radius:2px;
    background:repeating-linear-gradient(90deg,rgba(139,151,145,.42) 0 5px,transparent 5px 9px)}
  .target-meter i{display:block;height:3px;background:#789d8b;border-radius:2px}
  .target-meter b{font:600 8px var(--mono);color:#6e8b80;flex:none}
  .target-numbers{font:600 8px var(--mono);color:#8a9a93;flex:none}
  .target-clear{height:24px;padding:0 8px;border:1px solid rgba(129,147,139,.2);border-radius:6px;
    background:transparent;color:#84958e;font:600 8px var(--mono);cursor:pointer}
  .target-empty{display:flex;flex-direction:column;gap:2px}
  .target-empty strong{font:600 11px var(--sans);color:#526a63}
  .target-empty small{font-size:8px;color:#91a09a}
  .research-content{width:min(1580px,100%);min-height:100%;margin:0 auto;padding:clamp(20px,3.2vh,34px) clamp(18px,3vw,38px) 24px}
  .hangar-layout{display:grid;grid-template-columns:196px minmax(0,1fr);gap:13px;margin-top:3px}
  .hangar-nations{display:flex;flex-direction:column;gap:6px;padding:8px;border:1px solid rgba(72,101,100,.14);
    border-radius:13px;background:rgba(255,255,255,.46);align-self:start}
  .hangar-nations .research-nation-tab{width:100%;min-width:0;padding:7px 6px;gap:8px}
  .hangar-nations .research-nation-tab .nation-emblem{width:40px;height:40px}
  .hangar-nations .research-nation-tab strong{font-size:11px}
  .hangar-nations .research-nation-tab small{font-size:7px}
  .hangar-tree-pane{min-width:0;display:flex;flex-direction:column}
  .hangar-tree-pane .research-tier-key{margin-top:1px}
  .research-head{display:flex;align-items:center;gap:16px}
  .research-title{min-width:0;flex:1}
  .research-title h2{margin:4px 0 2px;font:650 clamp(26px,3vw,38px)/1.05 var(--display);color:#40544e}
  .research-title p{margin:0;color:#82928c;font-size:10px}
  .research-bank{display:flex;flex-direction:column;align-items:flex-end;gap:2px;flex:none;
    padding:8px 14px;border:1px solid rgba(68,109,101,.16);border-radius:12px;background:rgba(255,255,255,.58)}
  .research-bank span{font-size:8px;letter-spacing:.12em;color:#829696}
  .research-bank b{font:700 19px var(--mono);color:#3f7268}
  .research-nation-tabs{display:flex;gap:7px;margin:15px 0 8px;overflow-x:auto;padding-bottom:3px}
  .research-nation-tab{display:flex;align-items:center;gap:7px;flex:none;min-width:122px;padding:6px 9px;
    border:1px solid rgba(70,99,101,.15);border-radius:10px;background:rgba(255,255,255,.55);
    color:#667d7d;cursor:pointer;text-align:left}
  .research-nation-tab .nation-emblem{width:34px;height:34px}
  .research-nation-tab .nation-emblem b{font-size:7px}
  .research-nation-tab > span:last-child{display:flex;flex-direction:column;min-width:0}
  .research-nation-tab strong{font:600 10px var(--sans);color:#3e5858}
  .research-nation-tab small{font-size:7px;color:#8c9a98;white-space:nowrap}
  .research-nation-tab.is-selected{background:#eaf1e8;border-color:rgba(119,145,129,.42);
    box-shadow:0 0 0 1px rgba(119,145,129,.1)}
  .research-nation-tab.is-gated{opacity:.78}
  .research-nation-tab.is-gated small{color:#9c8d72}
  .research-tier-key{margin:0 0 10px;font-size:8px;color:#8d9b98;display:flex;gap:8px;align-items:center}
  .research-tier-key span{color:#4d746c;font:600 9px var(--mono);letter-spacing:.08em}
  .research-tier-key b{margin-left:auto;font:600 8px var(--mono);color:#8e9a8d;white-space:nowrap}
  .research-tree{display:flex;flex-direction:column;gap:9px;min-height:0}
  .tech-nation-head{display:flex;align-items:center;gap:11px;margin-bottom:2px}
  .tech-nation-head .nation-emblem{width:52px;height:52px}
  .tech-nation-head strong{display:block;font:650 13px var(--sans);color:#354b4d}
  .tech-nation-head small{display:block;font-size:8px;color:#859797;margin-top:2px}
  .tech-late-note{padding:4px 8px;border-radius:6px;background:rgba(181,143,74,.1);
    color:#8d7650;font-size:8px}
  .tech-gate-link{height:25px;padding:0 8px;border:1px solid rgba(154,132,93,.22);border-radius:6px;
    background:rgba(255,250,239,.55);color:#8b7550;font:600 8px var(--mono);cursor:pointer}
  .loan-panel{display:flex;align-items:center;gap:10px;flex-wrap:wrap;padding:7px 10px;margin:0 0 8px;
    border:1px solid rgba(168,154,132,.16);border-radius:9px;background:rgba(255,252,247,.54)}
  .loan-head{display:flex;align-items:baseline;gap:7px;flex:none}
  .loan-head strong{font:650 9px var(--sans);color:#5b6b60}
  .loan-head span{font:600 7px var(--mono);color:#9a927f}
  .loan-copy{flex:1;min-width:180px;font-size:8px;color:#93978b}
  .loan-buttons{display:flex;gap:5px;flex:none}
  .loan-buttons button{height:25px;padding:0 9px;border:1px solid rgba(168,146,111,.25);border-radius:6px;
    background:rgba(255,250,240,.72);color:#8a7553;font:600 8px var(--mono);cursor:pointer}
  .loan-buttons button:hover{background:#fbf2e2;color:#6f5c40}
  .loan-locked{font-size:8px;color:#a29c8f;padding-left:3px}
  .tech-scroll{overflow:auto;border:1px solid rgba(73,104,102,.14);border-radius:12px;background:rgba(255,255,255,.38)}
  .tech-grid{display:grid;grid-template-columns:118px repeat(10,minmax(158px,1fr));min-width:1740px}
  .tech-corner,.tech-tier-head{position:sticky;top:0;z-index:2;background:#eef0e9;border-bottom:1px solid rgba(72,99,97,.16)}
  .tech-corner{left:0;z-index:3;display:flex;flex-direction:column;justify-content:center;gap:2px;padding:8px 10px}
  .tech-corner span{font:600 9px var(--mono);color:#627976;letter-spacing:.06em}
  .tech-corner small{font-size:7px;color:#93a09c}
  .tech-tier-head{display:flex;flex-direction:column;align-items:center;justify-content:center;padding:6px 4px;
    border-left:1px solid rgba(72,99,97,.1)}
  .tech-tier-head b{font:700 10px var(--mono);color:#496d66}
  .tech-tier-head span{font-size:7px;color:#94a09c;margin-top:2px}
  .tech-row-label{position:sticky;left:0;z-index:1;display:flex;flex-direction:column;justify-content:center;gap:2px;
    padding:8px 10px;background:#f0f1e9;border-top:1px solid rgba(72,99,97,.12);border-right:1px solid rgba(72,99,97,.12)}
  .tech-row-label strong{font:650 10px var(--sans);color:#42615c}
  .tech-row-label span{font:600 7px var(--mono);color:#94a19d;letter-spacing:.06em}
  .tech-cell{min-height:66px;padding:5px;border-top:1px solid rgba(72,99,97,.08);border-left:1px solid rgba(72,99,97,.08);
    display:flex;flex-direction:column;gap:5px;background:rgba(255,255,255,.2)}
  .tech-cell:nth-child(odd){background:rgba(255,255,255,.3)}
  .tech-cell-empty{display:block;min-height:52px}
  .tech-lanes{display:flex;flex-direction:column;gap:7px}
  .tech-lane{display:flex;align-items:stretch;border:0;border-top:1px solid rgba(73,104,102,.13);
    border-radius:0;background:transparent;overflow:hidden}
  .tech-lane:last-child{border-bottom:1px solid rgba(73,104,102,.13)}
  .tech-lane-label{width:108px;flex:none;display:flex;flex-direction:column;justify-content:center;gap:2px;
    padding:8px 10px;background:transparent}
  .tech-lane-label strong{font:650 11px var(--sans);color:#42615c}
  .tech-lane-label span{font:600 7px var(--mono);color:#94a19d;letter-spacing:.05em}
  .tech-lane-track{display:flex;align-items:flex-start;overflow-x:auto;padding:8px 5px 7px;min-height:128px;flex:1}
  .lane-plane{width:112px;flex:none;display:flex;flex-direction:column;align-items:center;gap:2px;
    border:0;background:none;padding:0;cursor:pointer;color:#405b58;text-align:center}
  .lane-plane-icon{width:100px;height:52px;display:grid;place-items:center;border-radius:12px;
    background:rgba(255,255,255,.44);border:1px solid rgba(75,102,98,.05);
    transition:background .16s ease,box-shadow .16s ease,transform .16s ease}
  .lane-plane:hover .lane-plane-icon{background:rgba(255,255,255,.82);transform:translateY(-1px);
    box-shadow:0 6px 16px rgba(63,91,88,.11)}
  .lane-plane .tech-plane-svg{width:92%;height:42px}
  .lane-plane strong{display:block;max-width:108px;margin-top:3px;font:600 10px var(--sans);
    white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
  .lane-plane small{display:block;max-width:108px;font-size:7px;color:#8b9a96;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
  .lane-plane em{display:block;font:600 7px var(--mono);font-style:normal;color:#8c9b96;margin-top:1px}
  .lane-plane.unlocked .lane-plane-icon{background:rgba(220,243,231,.62);border-color:rgba(77,148,119,.2)}
  .lane-plane.unlocked em{color:#4d9078}
  .lane-plane.available .lane-plane-icon{background:rgba(255,247,226,.68);border-color:rgba(185,146,78,.18)}
  .lane-plane.available em{color:#a17c40}
  .lane-plane.locked{opacity:.66;filter:saturate(.7)}
  .lane-plane.locked .lane-plane-icon{background:rgba(236,237,231,.55)}
  .lane-plane.selected-plane .lane-plane-icon{box-shadow:0 0 0 2px rgba(61,119,105,.28)}
  .lane-connector{flex:1;min-width:82px;max-width:210px;height:95px;display:flex;flex-direction:column;
    justify-content:flex-start;padding:24px 0 0}
  .lane-line{position:relative;height:2px;display:block}
  .lane-line::before{content:"";position:absolute;left:0;right:0;top:0;height:2px;
    background:repeating-linear-gradient(90deg,rgba(139,151,145,.55) 0 5px,transparent 5px 9px)}
  .lane-line i{position:relative;z-index:1;display:block;height:2px;min-width:0;background:#4f967c;
    box-shadow:0 0 4px rgba(79,150,124,.22);border-radius:2px}
  .lane-connector.available .lane-line i{background:#5a9a80}
  .lane-connector.locked .lane-line::before{background:repeating-linear-gradient(90deg,rgba(144,153,149,.45) 0 5px,transparent 5px 9px)}
  .lane-connector.locked .lane-line i{display:none}
  .lane-progress{display:block;margin-top:7px;text-align:center;font:600 8px var(--mono);
    color:#8f9b96;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
  .lane-connector.unlocked .lane-progress{color:#4d9078}
  .lane-connector.locked .lane-progress{color:#a1aaa6}
  .lane-empty{display:flex;align-items:center;height:86px;padding:0 16px;color:#9aa6a2;font-size:9px}
  .lane-prereq{position:relative;flex:none;display:flex;justify-content:center;padding-top:13px}
  .lane-prereq-label{position:absolute;top:0;left:50%;transform:translateX(-50%);white-space:nowrap;
    font:600 7px var(--mono);color:#a08a66;letter-spacing:.04em}
  .tech-node-wrap{display:flex;flex-direction:column;gap:1px;min-width:0}
  .tech-cell .research-node{width:100%;padding:7px 8px 7px 10px;border-radius:8px;min-height:76px}
  .tech-cell .research-node-main{gap:5px}
  .tech-cell .tech-plane-icon{width:48px;height:23px}
  .tech-cell .research-node-copy strong{font-size:10px}
  .tech-cell .research-node::before{display:none}
  .tech-node-link{position:relative;height:7px;margin:1px -5px 0;display:flex;align-items:center}
  .tech-node-link::before{content:"";position:absolute;left:0;right:0;height:2px;
    background:repeating-linear-gradient(90deg,rgba(116,132,126,.5) 0 5px,transparent 5px 9px)}
  .tech-node-link i{position:relative;z-index:1;display:block;height:2px;min-width:0;background:#5a9a80;
    border-radius:2px;box-shadow:0 0 4px rgba(90,154,128,.2)}
  .tech-node-link.unlocked::before{background:repeating-linear-gradient(90deg,rgba(79,150,124,.35) 0 5px,transparent 5px 9px)}
  .tech-node-link.unlocked i{background:#4f967c;box-shadow:0 0 5px rgba(79,150,124,.3)}
  .tech-node-link.locked::before{background:repeating-linear-gradient(90deg,rgba(144,153,149,.36) 0 5px,transparent 5px 9px)}
  .tech-node-link.locked i{display:none}
  .tech-node-progress{display:flex;justify-content:space-between;gap:4px;margin:0 1px 1px;
    font:600 6.5px var(--mono);color:#9a8b6b;white-space:nowrap}
  .tech-node-progress.unlocked{color:#4d9078}
  .tech-node-progress.locked{color:#a1aaa6}
  .tech-cell .research-node strong{font-size:10.5px}
  .tech-cell .research-node small{font-size:7.5px}
  .tech-cell .research-node-state{font-size:7.5px;margin-top:3px}
  .tech-cell .research-node-top{font-size:7.5px}
  .research-tree{display:block}
  .research-nation{border:1px solid rgba(73,104,102,.14);border-radius:15px;background:rgba(255,255,255,.52);
    padding:11px 13px 13px}
  .research-nation-head{display:flex;align-items:center;gap:11px;margin-bottom:9px}
  .research-nation-head .nation-emblem{width:52px;height:52px}
  .research-nation-head .nation-emblem b{font-size:9px}
  .research-nation-head strong{display:block;font:650 13px var(--sans);color:#354b4d}
  .research-nation-head small{display:block;font-size:8px;color:#859797;letter-spacing:.05em;margin-top:2px}
  .research-lines{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:10px}
  .research-line{border-left:1px solid rgba(79,112,107,.16);padding-left:9px;min-width:0}
  .research-line h4{margin:0 0 7px;font:600 9px var(--mono);color:#758987;letter-spacing:.08em}
  .research-nodes{display:flex;flex-direction:column;gap:6px}
  .research-node{position:relative;width:100%;padding:7px 9px 7px 12px;text-align:left;border:1px solid rgba(72,98,100,.13);
    border-radius:9px;background:rgba(255,255,255,.66);color:#445b5c;cursor:pointer}
  .research-node::before{content:"";position:absolute;left:-10px;top:50%;width:9px;height:1px;background:rgba(79,112,107,.3)}
  .research-node:first-child::before{display:none}
  .research-node:hover{border-color:rgba(75,135,119,.4);background:#fff}
  .research-node.unlocked{background:#e7f4ec;border-color:rgba(76,143,117,.38)}
  .research-node.available{background:#fff8e9;border-color:rgba(183,143,74,.38)}
  .research-node.locked{opacity:.62;filter:saturate(.55);cursor:pointer}
  .research-node.selected-plane{box-shadow:0 0 0 2px rgba(61,119,105,.22)}
  .research-node-top{display:flex;justify-content:space-between;gap:7px;font:600 8px var(--mono);color:#8a9a98}
  .research-node strong{display:block;margin-top:2px;font:600 11px var(--sans);color:#3d5555;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
  .research-node small{display:block;margin-top:1px;font-size:8px;color:#8d9a98;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
  .research-node-main{display:flex;align-items:center;gap:7px;margin-top:4px;min-width:0}
  .research-node-copy{min-width:0;flex:1}
  .research-node-copy strong{margin-top:0}
  .tech-plane-icon{width:54px;height:24px;flex:none;color:#496e66;display:block}
  .research-node.unlocked .tech-plane-icon{color:#44856f}
  .research-node.locked .tech-plane-icon{color:#87938e}
  .tech-plane-svg{width:100%;height:100%;display:block;overflow:visible}
  .tech-plane-svg .icon-wing{fill:var(--icon-wing);fill-opacity:.34;stroke:var(--icon-accent);stroke-width:1.1;stroke-linejoin:round}
  .tech-plane-svg .icon-body{fill:var(--icon-body);stroke:none}
  .tech-plane-svg .icon-tail,.tech-plane-svg .icon-line{fill:none;stroke:var(--icon-accent);stroke-width:1.1;stroke-linecap:round;opacity:.82}
  .tech-plane-svg .icon-prop{fill:none;stroke:var(--icon-accent);stroke-width:1.15}
  .tech-plane-svg .icon-canard{fill:var(--icon-wing);fill-opacity:.3;stroke:var(--icon-accent);stroke-width:.9;stroke-linejoin:round}
  .tech-plane-svg .icon-engine{fill:var(--icon-accent);opacity:.72}
  .tech-plane-svg .icon-accent{fill:none;stroke:var(--icon-accent);stroke-width:2;stroke-linecap:round;opacity:.85}
  .research-node-state{display:block;margin-top:3px;font-size:8px;color:#7c938e}
  .research-node.unlocked .research-node-state{color:#4e8a70}
  .research-node.available .research-node-state{color:#a0783e}
  .research-head-tools{display:flex;align-items:center;gap:8px;flex:none}
  .research-all-toggle{height:31px;padding:0 12px;border:1px solid rgba(72,105,100,.18);border-radius:9px;
    background:rgba(255,255,255,.56);color:#607775;font:600 9px var(--mono);cursor:pointer;white-space:nowrap}
  .research-all-toggle.is-on{background:#708e81;border-color:#708e81;color:#f7fbf6}
  .research-detail{position:absolute;inset:0;z-index:8;display:grid;place-items:center;padding:18px;
    background:rgba(31,52,54,.24);backdrop-filter:blur(5px)}
  .research-detail-card{position:relative;width:min(520px,94vw);max-height:calc(100% - 20px);overflow:auto;
    border:1px solid rgba(255,255,255,.9);border-radius:18px;background:#f6f4ed;padding:18px 20px 16px;
    box-shadow:0 24px 65px rgba(31,48,54,.24)}
  .research-detail-close{position:absolute;right:10px;top:8px;width:28px;height:28px;border:1px solid rgba(75,99,102,.14);
    border-radius:50%;background:rgba(255,255,255,.5);font:20px/1 var(--sans);color:#7a8a8b;cursor:pointer}
  .research-detail-head{display:flex;align-items:center;gap:12px;padding-right:26px}
  .research-detail-head .nation-emblem{width:64px;height:64px}
  .research-detail-head h3{margin:2px 0 2px;font:650 24px/1.1 var(--display);color:#304848}
  .research-detail-head p{margin:0;font-size:9px;color:#82918e}
  .research-detail-desc{margin:10px 0 9px;font-size:10px;line-height:1.55;color:#617471}
  .research-detail-stats{display:grid;grid-template-columns:1fr 1fr;gap:6px 14px;margin:8px 0}
  .research-detail-stat{display:flex;justify-content:space-between;gap:8px;font-size:9px;color:#73847f}
  .research-detail-stat b{color:#405d58}
  .research-detail-load{display:flex;gap:7px;flex-wrap:wrap;margin:9px 0;font-size:9px;color:#6e817c}
  .research-detail-load span{padding:4px 7px;border-radius:6px;background:rgba(80,119,109,.08)}
  .research-detail-actions{display:flex;gap:8px;flex-wrap:wrap;margin-top:12px}
  .research-detail-state{font-size:9px;color:#8d7b58;margin-top:8px}
  .research-detail-card .btn{min-height:32px}
  @media (max-width:900px){
    .research-head-tools{width:100%;justify-content:space-between}
  }
  .research-empty{font-size:9px;color:#98a5a1;padding:6px 0}
  .hangar-empty{display:grid;place-items:center;min-height:74px;border:1px dashed rgba(82,112,105,.28);
    border-radius:10px;color:#8e9f9b;font-size:10px;background:rgba(255,255,255,.35)}
  @media (max-width:900px){
    .research-lines{grid-template-columns:1fr}
    .research-head{flex-wrap:wrap}
    .research-bank{align-items:flex-start}
    .research-line{border-left:0;padding-left:0}
    .hangar-layout{grid-template-columns:1fr}
    .hangar-nations{flex-direction:row;overflow-x:auto;align-self:stretch}
    .hangar-nations .research-nation-tab{width:auto;min-width:124px;flex:none}
  }
  .plane-title{
    margin:5px 0 3px;
    font-family:var(--display);
    font-size:clamp(24px,2.8vw,34px);
    line-height:1.08;
    font-weight:650;
    letter-spacing:-.035em;
    color:#273545;
  }
  .plane-title em{font-style:normal;color:#7d9aaa;font-weight:400}
  .plane-sub{margin:0;color:#74818c;font-size:clamp(10px,.9vw,12px);line-height:1.55}
  .plane-mission-chip{
    align-self:center;
    min-width:150px;
    padding:9px 13px;
    border:1px solid rgba(255,255,255,.9);
    border-radius:13px;
    background:rgba(255,255,255,.53);
    box-shadow:0 6px 18px rgba(72,90,103,.06);
    text-align:right;
  }
  .plane-mission-chip span{display:block;font-size:12px;font-weight:650;color:#354453}
  .plane-mission-chip small{display:block;margin-top:3px;color:#98a4ac;font-family:var(--mono);font-size:7.5px;letter-spacing:.05em}
  .era-grid{
    display:grid;
    grid-template-columns:repeat(3,minmax(0,1fr));
    gap:10px;
    margin-top:clamp(10px,1.7vh,16px);
  }
  .era-card{
    --era-color:#a58a61;
    --era-soft:#f5eee2;
    position:relative;
    display:flex;
    flex-direction:column;
    align-items:stretch;
    min-height:clamp(124px,17vh,158px);
    padding:10px 13px 9px;
    border:1px solid rgba(255,255,255,.9);
    border-radius:15px;
    background:rgba(255,255,255,.50);
    color:var(--ink);
    text-align:left;
    cursor:pointer;
    overflow:hidden;
    transition:background .2s ease,border-color .2s ease,box-shadow .2s ease,transform .2s ease;
  }
  .era-card:hover{background:rgba(255,255,255,.76);transform:translateY(-2px);box-shadow:0 12px 24px rgba(72,90,103,.08)}
  .era-card:focus-visible{outline:2px solid var(--era-color);outline-offset:2px}
  .era-card.is-selected{
    border-color:var(--era-color);
    background:linear-gradient(150deg,rgba(255,255,255,.88),var(--era-soft));
    box-shadow:0 12px 26px color-mix(in srgb,var(--era-color) 16%,transparent);
  }
  .era-card::after{
    content:"";
    position:absolute;
    right:-28px;
    bottom:-38px;
    width:120px;
    height:120px;
    border-radius:50%;
    background:radial-gradient(circle,var(--era-soft),transparent 68%);
    pointer-events:none;
  }
  .era-ww2{--era-color:#b1875b;--era-soft:#f6eee2}
  .era-cold{--era-color:#6a9db6;--era-soft:#eaf2f6}
  .era-modern{--era-color:#6eaa9f;--era-soft:#e9f4f0}
  .era-top{
    display:flex;
    align-items:center;
    justify-content:space-between;
    color:#98a3ab;
    font-family:var(--mono);
    font-size:8px;
    letter-spacing:.08em;
  }
  .era-silhouette{
    position:absolute;
    right:10px;
    top:22px;
    width:44%;
    max-width:118px;
    color:var(--era-color);
    opacity:.55;
    pointer-events:none;
  }
  .era-silhouette svg{display:block;width:100%;height:auto;fill:currentColor}
  .era-card h3{
    position:relative;
    z-index:1;
    margin:11px 0 0;
    font-size:16px;
    line-height:1.2;
    font-weight:650;
    color:#334250;
  }
  .era-card h3 span{
    margin-left:5px;
    font-family:var(--mono);
    font-size:7.5px;
    font-weight:400;
    letter-spacing:.05em;
    color:#98a3ab;
  }
  .era-card p{
    position:relative;
    z-index:1;
    margin:4px 0 0;
    color:#7c8993;
    font-size:9.5px;
    line-height:1.45;
  }
  .era-chips{position:relative;z-index:1;display:flex;gap:4px;margin-top:auto;padding-top:8px;flex-wrap:wrap}
  .era-chips span{
    padding:2px 6px;
    border-radius:999px;
    background:rgba(255,255,255,.58);
    color:#8a979f;
    font-size:7.5px;
  }
  .plane-detail{
    display:grid;
    grid-template-columns:1.08fr 1fr;
    gap:10px;
    margin-top:10px;
    min-height:0;
    align-items:start;
  }
  .plane-preview-panel,.plane-summary{
    border:1px solid rgba(255,255,255,.9);
    border-radius:17px;
    background:rgba(255,255,255,.51);
    box-shadow:0 12px 28px rgba(72,90,103,.07),inset 0 1px rgba(255,255,255,.86);
  }
  .plane-preview-panel{
    position:relative;
    display:flex;
    flex-direction:column;
    overflow:hidden;
    width:100%;
    aspect-ratio:600 / 430;
    align-self:start;
    min-height:186px;
    background:
      radial-gradient(ellipse 58% 54% at 50% 70%, color-mix(in srgb,var(--era-color) 28%,transparent), transparent 70%),
      linear-gradient(160deg,rgba(233,243,242,.88),rgba(213,229,227,.72));
  }
  .preview-top,.preview-bottom{
    position:relative;
    z-index:2;
    display:flex;
    align-items:center;
    justify-content:space-between;
    gap:10px;
    padding:8px 12px;
    color:#8d9aa2;
    font-family:var(--mono);
    font-size:7px;
    letter-spacing:.08em;
  }
  .preview-top{border-bottom:1px solid rgba(65,86,101,.055)}
  .preview-bottom{padding-top:0;border-top:1px solid rgba(65,86,101,.055);font-family:var(--sans);font-size:9px;letter-spacing:0;color:#66747f}
  #planePreview{
    display:block;
    width:100%;
    flex:1;
    min-height:120px;
    height:auto;
    background:transparent;
    image-rendering:auto;
  }
  .same-badge{display:inline-flex;align-items:center;gap:5px;color:#7e9d92;font-size:8px;font-weight:600}
  .same-badge i{width:5px;height:5px;border-radius:50%;background:#79baa6;box-shadow:0 0 0 3px rgba(121,186,166,.12)}
  .plane-summary{padding:11px 14px 10px}
  .plane-summary-head{display:flex;align-items:flex-start;justify-content:space-between;gap:10px}
  .plane-era-label{
    font-family:var(--mono);
    font-size:7.5px;
    letter-spacing:.08em;
    color:#8d9aa2;
  }
  .plane-summary h3{margin:4px 0 0;font-size:clamp(17px,1.6vw,21px);line-height:1.18;font-weight:650;letter-spacing:-.02em;color:#2e3d4b}
  .plane-thumb-mark{
    display:grid;place-items:center;width:31px;height:31px;flex:none;border-radius:9px;
    background:var(--era-soft,#eef4f3);color:var(--era-color,#7caaa0);font-family:var(--mono);font-size:10px;font-weight:600;
  }
  .plane-desc{margin:5px 0 0;color:#77848e;font-size:9px;line-height:1.5}
  .plane-stats{display:grid;grid-template-columns:1fr 1fr;gap:5px 14px;margin-top:8px}
  .plane-stat{display:flex;align-items:center;gap:6px;min-width:0}
  .plane-stat span{flex:none;width:27px;color:#87949d;font-size:8px}
  .plane-stat i{display:block;flex:1;height:3.5px;border-radius:999px;background:rgba(76,96,109,.09);overflow:hidden}
  .plane-stat i b{display:block;height:100%;width:50%;border-radius:inherit;background:var(--era-color,#7caaa0);transition:width .25s ease}
  .plane-stat em{flex:none;width:16px;text-align:right;color:#7d8b95;font-family:var(--mono);font-size:7px;font-style:normal}
  .plane-loadout{display:flex;align-items:center;gap:12px;flex-wrap:wrap;margin-top:8px;padding-top:7px;border-top:1px solid rgba(69,87,101,.08);color:#87949d;font-size:8px}
  .plane-loadout b{margin-left:3px;color:#566773;font-family:var(--mono);font-size:9px;font-weight:600}
  .loadout-note{margin-left:auto;color:#9aa5ac;font-size:7.5px}
  .plane-actions{display:flex;align-items:center;gap:10px;margin-top:9px;flex-wrap:wrap}
  .plane-launch{display:inline-flex;align-items:center;gap:7px;min-height:35px;padding:0 14px;font-size:11px}
  .plane-launch svg{width:13px;height:13px;stroke:currentColor;fill:none;stroke-width:1.8;stroke-linecap:round;stroke-linejoin:round;transition:transform .2s ease}
  .plane-launch:hover svg{transform:translateX(3px)}
  .plane-hint{color:#98a4ab;font-size:8px;display:inline-flex;align-items:center;gap:4px}
  .plane-hint kbd{min-width:17px;height:16px;padding:0 4px;font-size:7.5px;border-radius:4px;box-shadow:none;background:rgba(255,255,255,.55);color:#849099;border-color:rgba(79,99,114,.12)}
  .plane-footer{display:flex;justify-content:space-between;gap:14px;flex-wrap:wrap;color:#9ba5ac;font-size:8px;margin-top:9px}
  @media (max-height:840px) and (min-width:801px){
    .plane-content{padding:12px 26px 10px}
    .plane-title{font-size:27px}
    .plane-sub{font-size:10px}
    .era-grid{margin-top:8px}
    .era-card{min-height:112px;padding:8px 11px}
    .era-card h3{margin-top:7px;font-size:14px}
    .era-card p{font-size:8.5px}
    .era-chips{display:none}
    .plane-detail{margin-top:8px}
    .plane-preview-panel{min-height:166px}
    #planePreview{min-height:106px}
    .plane-summary{padding:9px 12px 8px}
    .plane-summary h3{font-size:17px}
    .plane-desc{font-size:8.5px}
    .plane-stats{margin-top:6px}
    .plane-loadout,.plane-actions{margin-top:6px}
    .plane-footer{display:none}
  }
  @media (max-width:800px){
    .plane-content{padding:14px 14px 18px;justify-content:flex-start}
    .plane-head{grid-template-columns:1fr auto;gap:9px}
    .plane-back{grid-column:1 / -1;justify-self:start;height:28px}
    .plane-mission-chip{min-width:0;padding:7px 9px}
    .plane-mission-chip span{font-size:10px}
    .plane-mission-chip small{font-size:6.5px}
    .plane-title{font-size:24px}
    .plane-sub{font-size:9px}
    .era-grid{grid-template-columns:repeat(3,minmax(0,1fr));gap:6px;margin-top:8px}
    .era-card{min-height:82px;padding:8px 9px}
    .era-silhouette{top:5px;width:48px;opacity:.28}
    .era-card h3{margin-top:5px;font-size:13px}
    .era-card p{display:none}
    .era-chips{display:none}
    .plane-detail{grid-template-columns:1fr;margin-top:8px;gap:6px}
    .plane-preview-panel{min-height:120px}
    #planePreview{min-height:76px}
    .plane-summary{padding:9px 11px 8px}
    .plane-footer{display:none}
  }
  /* ---------------- hangar roster ---------------- */
  .plane-screen .plane-content{justify-content:flex-start}
  .plane-screen .plane-detail{flex:0 0 auto;min-height:238px;margin-top:9px}
  .plane-screen .plane-preview-panel{min-height:0}
  .plane-screen #planePreview{min-height:0}
  .plane-screen .plane-footer{flex:none}
  .era-tabs{margin-top:10px;gap:8px}
  .plane-screen .era-tab{
    min-height:54px;
    padding:8px 11px;
    flex-direction:row;
    align-items:center;
    gap:9px;
    border-radius:13px;
  }
  .plane-screen .era-tab::after{display:none}
  .era-tab-index{
    display:grid;place-items:center;flex:none;width:27px;height:27px;
    border-radius:8px;background:rgba(255,255,255,.6);
    color:var(--era-color);font-family:var(--mono);font-size:8px;font-weight:600;
    border:1px solid color-mix(in srgb,var(--era-color) 22%,transparent);
  }
  .era-tab-copy{display:flex;flex-direction:column;min-width:0;flex:1;position:relative;z-index:1}
  .plane-screen .era-tab h3{margin:0;font-size:14px;line-height:1.2;white-space:nowrap}
  .plane-screen .era-tab h3 span{font-size:7px}
  .plane-screen .era-tab p{margin:2px 0 0;font-size:8px;line-height:1.2;color:#849099;white-space:nowrap}
  .era-tab-arrow{position:relative;z-index:1;color:var(--era-color);font-family:var(--mono);font-size:12px;opacity:.55;transition:transform .2s,opacity .2s}
  .era-tab.is-selected .era-tab-arrow{opacity:1;transform:translateX(2px)}
  .hangar-strip{margin-top:8px;min-width:0}
  .hangar-head{
    display:flex;align-items:center;justify-content:space-between;gap:12px;
    padding:0 2px 5px;color:#8d9aa2;font-family:var(--mono);font-size:7px;letter-spacing:.08em;
  }
  .hangar-hint{display:inline-flex;align-items:center;gap:4px;font-family:var(--sans);font-size:8px;letter-spacing:0;color:#96a2a9}
  .hangar-hint b{
    display:inline-grid;place-items:center;min-width:14px;height:14px;border-radius:4px;
    background:rgba(255,255,255,.55);color:#7d8c94;font-family:var(--mono);font-size:7px;font-weight:400;
    box-shadow:inset 0 0 0 1px rgba(71,92,105,.08);
  }
  .model-strip{
    display:flex;gap:7px;overflow-x:auto;overflow-y:hidden;
    padding:1px 1px 5px;scroll-snap-type:x proximity;scrollbar-width:thin;
    scrollbar-color:rgba(95,128,131,.28) transparent;overscroll-behavior-x:contain;
  }
  .model-strip::-webkit-scrollbar{height:4px}
  .model-strip::-webkit-scrollbar-track{background:transparent}
  .model-strip::-webkit-scrollbar-thumb{background:rgba(95,128,131,.28);border-radius:999px}
  .model-card{
    --plane-color:#7caaa0;
    position:relative;flex:0 0 128px;min-height:55px;padding:7px 9px 6px;
    border:1px solid rgba(255,255,255,.9);border-radius:11px;
    background:rgba(255,255,255,.48);color:#34434f;text-align:left;cursor:pointer;
    scroll-snap-align:start;overflow:hidden;
    transition:background .18s,border-color .18s,box-shadow .18s,transform .18s;
  }
  .model-card::after{
    content:"";position:absolute;left:0;top:8px;bottom:8px;width:2px;border-radius:999px;
    background:var(--plane-color);opacity:.38;
  }
  .model-card:hover{background:rgba(255,255,255,.75);transform:translateY(-1px);box-shadow:0 6px 14px rgba(72,90,103,.07)}
  .model-card:focus-visible{outline:2px solid var(--plane-color);outline-offset:2px}
  .model-card.is-selected{
    border-color:color-mix(in srgb,var(--plane-color) 62%,white);
    background:linear-gradient(150deg,rgba(255,255,255,.93),color-mix(in srgb,var(--plane-color) 11%,white));
    box-shadow:0 7px 16px color-mix(in srgb,var(--plane-color) 14%,transparent);
  }
  .model-card.is-selected::after{opacity:1;width:3px}
  .model-card-top{display:flex;align-items:center;justify-content:space-between;gap:5px}
  .model-code{display:block;color:var(--plane-color);font-family:var(--mono);font-size:6.5px;letter-spacing:.08em;line-height:1}
  .model-tier{
    display:inline-flex;align-items:center;justify-content:center;min-width:18px;height:13px;
    padding:0 4px;border-radius:4px;background:color-mix(in srgb,var(--plane-color) 13%,white);
    color:color-mix(in srgb,var(--plane-color) 70%,#46555b);
    font-family:var(--mono);font-size:6px;line-height:1;font-weight:600;
  }
  .model-card strong{display:block;margin-top:4px;font-size:11px;line-height:1.2;font-weight:650;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
  .model-card small{display:block;margin-top:3px;color:#95a0a7;font-size:7px;line-height:1.2;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
  .plane-screen .plane-preview-panel-min{min-height:0}
  @media (max-height:840px) and (min-width:801px){
    .plane-screen .plane-content{padding:11px 24px 9px}
    .plane-screen .plane-title{font-size:26px}
    .plane-screen .plane-sub{font-size:9.5px}
    .plane-screen .plane-head{gap:12px}
    .plane-screen .era-tabs{margin-top:7px}
    .plane-screen .era-tab{min-height:47px;padding:7px 10px}
    .plane-screen .era-tab p{font-size:7.5px}
    .plane-screen .hangar-strip{margin-top:6px}
    .plane-screen .hangar-head{padding-bottom:4px}
    .plane-screen .model-card{flex-basis:116px;min-height:48px;padding:6px 8px}
    .plane-screen .model-card strong{font-size:10px}
    .plane-screen .plane-detail{margin-top:7px;min-height:224px}
    .plane-screen .plane-summary{padding:9px 12px 8px}
    .plane-screen .plane-summary h3{font-size:17px}
    .plane-screen .plane-desc{font-size:8.5px}
    .plane-screen .plane-stats{margin-top:6px}
    .plane-screen .plane-loadout,.plane-screen .plane-actions{margin-top:6px}
    .plane-screen .plane-footer{display:none}
  }
  @media (min-width:801px){
    .plane-screen{scrollbar-width:none}
    .plane-screen::-webkit-scrollbar{width:0;height:0}
  }
  @media (max-width:800px){
    .plane-screen .plane-content{padding:12px 12px 16px}
    .plane-screen .plane-head{gap:8px}
    .plane-screen .plane-title{font-size:23px}
    .plane-screen .plane-sub{font-size:8.5px}
    .plane-screen .era-tabs{gap:6px}
    .plane-screen .era-tab{min-height:44px;padding:6px 8px;gap:6px}
    .plane-screen .era-tab-index{width:22px;height:22px;border-radius:6px;font-size:7px}
    .plane-screen .era-tab h3{font-size:12px}
    .plane-screen .era-tab h3 span{display:none}
    .plane-screen .era-tab p{font-size:7px;white-space:normal}
    .era-tab-arrow{display:none}
    .hangar-hint{font-size:7px}
    .model-card{flex-basis:108px;min-height:46px;padding:6px 7px}
    .model-card strong{font-size:10px}
    .model-card small{font-size:6.5px}
    .plane-screen .plane-detail{min-height:240px}
    .plane-screen .plane-preview-panel{min-height:120px}
    .plane-screen #planePreview{min-height:76px}
  }
  /* ---------------- touch / mobile controls ---------------- */
  .mobile-controls{display:none;position:absolute;inset:0;z-index:24;pointer-events:none}
  body.is-touch .mobile-controls:not(.is-hidden){display:block}
  body.is-touch .hintbar{display:none}
  body.is-touch .hud-module-diagram,body.is-touch .hud-energy{display:none}
  body.is-touch canvas{cursor:none!important}
  .mobile-stick{
    position:absolute;left:22px;bottom:24px;width:132px;height:132px;
    border-radius:50%;pointer-events:auto;touch-action:none;
    border:1px solid rgba(255,255,255,.75);
    background:radial-gradient(circle at 50% 50%,rgba(255,255,255,.26),rgba(17,30,29,.28));
    box-shadow:inset 0 0 0 1px rgba(10,24,22,.24),0 5px 18px rgba(0,0,0,.22);
  }
  .mobile-stick::after{
    content:"STEER";position:absolute;left:50%;bottom:14px;transform:translateX(-50%);
    font:600 7px var(--mono);letter-spacing:.12em;color:rgba(255,250,235,.65);
  }
  .mobile-knob{
    position:absolute;left:50%;top:50%;width:54px;height:54px;margin:-27px 0 0 -27px;
    border-radius:50%;border:1px solid rgba(255,255,255,.85);
    background:rgba(255,250,237,.78);box-shadow:0 4px 12px rgba(0,0,0,.25);
    pointer-events:none;
  }
  .mobile-buttons{
    position:absolute;right:20px;bottom:22px;width:260px;height:190px;pointer-events:none;
  }
  .mobile-btn{
    position:absolute;pointer-events:auto;touch-action:none;
    border:1px solid rgba(255,255,255,.75);border-radius:14px;
    background:rgba(22,35,34,.58);color:#fff8e7;
    font:700 10px var(--sans);letter-spacing:.04em;
    min-width:60px;height:44px;padding:0 8px;
    -webkit-backdrop-filter:blur(6px);backdrop-filter:blur(6px);
    box-shadow:0 4px 12px rgba(0,0,0,.22);
  }
  .mobile-btn:active{background:rgba(230,180,88,.75);color:#182221}
  .mobile-btn.fire{right:0;bottom:0;width:96px;height:76px;border-radius:50%;font-size:13px}
  .mobile-btn.missile{right:102px;bottom:8px}
  .mobile-btn.flare{right:168px;bottom:8px}
  .mobile-btn.boost{right:0;bottom:84px}
  .mobile-btn.secondary{right:102px;bottom:62px}
  .mobile-btn.thr-up{right:168px;bottom:62px}
  .mobile-btn.thr-down{right:168px;bottom:112px}
  .mobile-btn.pause{right:0;bottom:134px;width:46px;min-width:46px}
  .rotate-hint{
    display:none;position:absolute;inset:0;z-index:40;place-items:center;
    background:rgba(8,16,16,.88);color:#edf1df;text-align:center;
    font:600 14px var(--sans);line-height:1.8;pointer-events:none;
  }
  body.is-touch.is-portrait .rotate-hint{display:grid}
  @media (max-width:760px){
    .tutorial-card{width:96vw;padding:20px 18px 18px}
    .tutorial-grid{grid-template-columns:1fr}
    .tutorial-head h2{font-size:24px}
  }

  /* ---------------- battle scaling / mouse controls ---------------- */
  .header-actions .stage-size-toggle{display:none}
  body.in-battle .header-actions .stage-size-toggle{display:inline-flex}
  body.in-battle .header-actions .tutorial-toggle{display:none}
  body.in-battle .shell{
    width:min(96vw,calc((100dvh - 150px) * 16 / 9),1900px);
  }
  body.battle-immersive{padding:10px}
  body.battle-immersive .shell{
    width:min(calc(100vw - 20px),calc((100dvh - 82px) * 16 / 9),2400px);
    gap:7px;
  }
  body.battle-immersive .hintbar{display:none}
  body.battle-immersive .stage{border-radius:18px}
  body.is-fullscreen{padding:0;min-height:100dvh;background:#fffdf7}
  body.is-fullscreen .shell{width:100vw;height:100dvh;gap:0}
  body.is-fullscreen .topbar{padding:7px 14px;flex:0 0 auto}
  body.is-fullscreen .stage{flex:1;min-height:0;display:flex;align-items:center;justify-content:center;
    padding:0;border:0;border-radius:0;background:#fffdf7;box-shadow:none;overflow:hidden}
  body.is-fullscreen .stage .screen{width:min(100vw,calc((100dvh - 48px) * 16 / 9));
    max-height:calc(100dvh - 48px);height:auto;border-radius:0;box-shadow:none}
  body.is-fullscreen .menu-content{zoom:var(--fs-menu-zoom,1.25)}
  body.is-fullscreen .plane-content{zoom:var(--fs-plane-zoom,1.15)}
  body.is-fullscreen .research-content{zoom:var(--fs-plane-zoom,1.15)}
  body.is-fullscreen .hintbar{display:none}
  body.is-fullscreen .header-actions .status-pill{display:none}
  body.battle-immersive .topbar{min-height:26px}
  body.battle-immersive .brand-sub,body.battle-immersive .tagline{display:none}
  #keybindScreen{z-index:36}
  .keybind-card{width:min(760px,96vw);max-height:calc(100dvh - 36px);overflow-y:auto}
  .keybind-grid{display:grid;grid-template-columns:1fr 1fr;gap:7px 12px;margin:15px 0 16px}
  .keybind-row{display:flex;align-items:center;justify-content:space-between;gap:10px;
    min-height:34px;padding:4px 5px 4px 10px;border:1px solid rgba(72,94,104,.10);
    border-radius:9px;background:rgba(255,255,255,.48)}
  .keybind-row > span{display:flex;flex-direction:column;gap:2px;min-width:0}
  .keybind-row strong{font-size:11px;font-weight:600;color:#43525e}
  .keybind-row small{font-size:8px;color:#98a2a8;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
  .keybind-slots{display:flex;gap:4px;flex:none}
  .keybind-key{flex:none;min-width:56px;height:25px;padding:0 6px;border:1px solid rgba(75,98,108,.16);
    border-radius:6px;background:#fffdf8;color:#53626c;font-family:var(--mono);font-size:9px;cursor:pointer;
    transition:background .15s ease,border-color .15s ease,color .15s ease}
  .keybind-key:hover{background:#f1f8f4;border-color:rgba(89,144,127,.34)}
  .keybind-key.is-listening{background:#fff1cf;border-color:rgba(192,150,75,.55);color:#8e6b34;animation:softFloat 1s ease-in-out infinite}
  .keybind-actions{display:flex;align-items:center;justify-content:space-between;gap:10px}
  .sensitivity-block{display:grid;gap:9px;margin:0 0 16px;padding:11px 12px;
    border:1px solid rgba(72,94,104,.12);border-radius:12px;background:rgba(255,255,255,.5)}
  .sensitivity-row{display:grid;grid-template-columns:minmax(120px,1fr) minmax(120px,1.3fr) 42px;
    align-items:center;gap:11px}
  .sensitivity-row > span{display:flex;flex-direction:column;gap:2px;min-width:0}
  .sensitivity-row strong{font-size:11px;font-weight:600;color:#43525e}
  .sensitivity-row small{font-size:8px;color:#98a2a8;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
  .sensitivity-row input[type="range"]{width:100%;height:16px;margin:0;accent-color:#4f8d7f;cursor:pointer}
  .sensitivity-row b{font-family:"Cascadia Mono",Consolas,monospace;font-size:10px;color:#557a70;text-align:right}
  .sensitivity-reset{justify-self:start;margin-top:1px;padding:0;border:0;background:none;color:#80969a;
    font-size:9px;cursor:pointer;text-decoration:underline;text-underline-offset:2px}
  .sensitivity-reset:hover{color:#527a70}
  .keybind-note{margin-top:12px;color:#9aa4aa;font-size:9px;line-height:1.5}
  body.in-battle .keybind-toggle{display:none}
  @media (max-width:800px){
    .keybind-toggle span{display:none}
    .keybind-grid{grid-template-columns:1fr}
    .keybind-card{padding:18px 16px}
  }
  @media (max-width:1400px){
    .hintbar .sig{display:none}
  }
  @media (max-width:800px){
    body.in-battle .shell{width:calc(100vw - 20px)}
    body.battle-immersive{padding:6px}
    body.battle-immersive .shell{width:calc(100vw - 12px);gap:5px}
    .stage-size-toggle #stageSizeLabel{display:none}
  }
  @media (prefers-reduced-motion:reduce){
    *,*::before,*::after{animation-duration:.01ms !important;animation-iteration-count:1 !important;transition-duration:.01ms !important}
  }
  /* Warm hangar palette: keep the existing cream/teal shell, soften every accent. */
  .hangar-cta{background:linear-gradient(110deg,rgba(253,250,245,.96),rgba(248,244,236,.88));
    border-color:rgba(168,154,132,.2);box-shadow:0 7px 22px rgba(105,91,70,.055)}
  .hangar-cta:hover{background:linear-gradient(110deg,#fffdf9,#faf6ee)}
  .hangar-cta-mark{background:linear-gradient(145deg,#cbbda9,#b8a991);color:#fffcf6;
    box-shadow:0 5px 13px rgba(113,94,69,.12)}
  .hangar-cta-copy strong{color:#53625a}
  .hangar-cta-copy small,.hangar-cta-copy span{color:#918d7e}
  .hangar-cta-go{color:#8e8068}
  .research-screen{background:
    radial-gradient(ellipse 62% 66% at 8% 0%, #f2f4ef 0%, rgba(242,244,239,0) 68%),
    radial-gradient(ellipse 40% 52% at 100% 0%, #f8f1eb 0%, rgba(248,241,235,0) 70%), #f8f5ee}
  .research-title h2{color:#4d5d55}
  .research-title p{color:#8b938b}
  .research-bank{border-color:rgba(168,154,132,.18);background:rgba(255,252,247,.7)}
  .research-bank b{color:#829082}
  .research-nation-tab{background:rgba(255,252,247,.7);border-color:rgba(168,154,132,.16)}
  .research-nation-tab strong{color:#53625a}
  .research-nation-tab.is-selected{background:#f8f0e3;border-color:rgba(178,158,130,.36);
    box-shadow:0 0 0 1px rgba(178,158,130,.08)}
  .research-nation-tab.is-gated small{color:#a18b6d}
  .research-all-toggle{background:rgba(255,252,247,.68);border-color:rgba(168,154,132,.2);color:#78877c}
  .research-all-toggle.is-on{background:#98a493;border-color:#98a493;color:#fdfbf6}
  .research-tier-key{color:#9b998d}
  .research-tier-key span{color:#7f8b7e}
  .research-target-banner{background:rgba(255,252,247,.84);border-color:rgba(168,154,132,.17)}
  .target-kicker{color:#8d9288}
  .target-kicker b{color:#a98558}
  .target-icon{background:rgba(255,253,248,.82);border-color:rgba(168,154,132,.12)}
  .target-copy small{color:#949a90}
  .target-copy strong{color:#58675e}
  .target-meter > span{background:repeating-linear-gradient(90deg,rgba(151,147,132,.45) 0 5px,transparent 5px 9px)}
  .target-meter i{background:#9aa78e}
  .target-meter b,.target-numbers{color:#859082}
  .target-clear{border-color:rgba(158,144,120,.24);color:#918c7d}
  .target-empty strong{color:#5e6b61}
  .target-empty small{color:#95988c}
  .hangar-nations{background:rgba(255,252,247,.58);border-color:rgba(168,154,132,.14)}
  .tech-nation-head strong{color:#526159}
  .tech-nation-head small{color:#91978c}
  .tech-late-note{background:rgba(184,158,117,.11);color:#907b59}
  .tech-gate-link{background:rgba(251,246,236,.65);border-color:rgba(170,147,110,.22);color:#8e7956}
  .tech-lane{border-color:rgba(157,147,126,.18)}
  .tech-lane:last-child{border-color:rgba(157,147,126,.18)}
  .tech-lane-label strong{color:#5a6a60}
  .tech-lane-label span{color:#9a9d90}
  .lane-plane-icon{background:rgba(255,253,249,.78);border-color:rgba(168,154,132,.09)}
  .lane-plane:hover .lane-plane-icon{background:rgba(255,254,251,.96);box-shadow:0 6px 16px rgba(105,91,70,.08)}
  .lane-plane.unlocked .lane-plane-icon{background:rgba(249,246,238,.86);border-color:rgba(168,154,132,.18)}
  .lane-plane.available .lane-plane-icon{background:rgba(253,247,237,.82);border-color:rgba(190,163,122,.16)}
  .lane-plane.locked .lane-plane-icon{background:rgba(246,244,239,.62)}
  .lane-plane strong{color:#59675f}
  .lane-plane small{color:#95988d}
  .lane-plane em,.lane-plane.unlocked em{color:#8f998b}
  .lane-plane.available em{color:#a18458}
  .lane-plane.selected-plane .lane-plane-icon{box-shadow:0 0 0 2px rgba(168,151,119,.3)}
  .lane-plane .tech-plane-svg{filter:saturate(.7) sepia(.05)}
  .lane-plane.locked .tech-plane-svg{filter:saturate(.35) sepia(.1) opacity(.72)}
  .lane-line i,.lane-connector.available .lane-line i{background:#8fa188}
  .lane-line::before{background:repeating-linear-gradient(90deg,rgba(151,147,132,.46) 0 5px,transparent 5px 9px)}
  .lane-connector.locked .lane-line::before{background:repeating-linear-gradient(90deg,rgba(157,153,141,.38) 0 5px,transparent 5px 9px)}
  .lane-connector.unlocked .lane-progress{color:#7f927f}
  .lane-progress{color:#949282}
  .lane-connector.locked .lane-progress{color:#aaa79b}
  .lane-empty{color:#a3a196}
  .profile-screen{position:fixed;inset:0;z-index:90;display:grid;place-items:center;overflow-y:auto;padding:28px;
    background:
      radial-gradient(ellipse 55% 60% at 12% 0%, #eef3ef 0%, rgba(238,243,239,0) 70%),
      radial-gradient(ellipse 45% 55% at 100% 0%, #f7eee7 0%, rgba(247,238,231,0) 70%), #f8f5ee}
  .profile-card{width:min(1120px,100%);padding:24px 28px 20px;border:1px solid rgba(168,154,132,.22);
    border-radius:20px;background:rgba(255,252,247,.82);box-shadow:0 24px 70px rgba(83,94,83,.1)}
  .profile-heading-top{display:flex;align-items:flex-start;justify-content:space-between;gap:18px}
  .profile-heading h2{margin:5px 0 4px;font:650 clamp(28px,3vw,38px)/1.1 var(--display);color:#4d5d55}
  .profile-heading p{margin:0;color:#8b958d;font-size:10px;line-height:1.6}
  .profile-bank{display:flex;flex-direction:column;align-items:flex-end;gap:2px;flex:none;padding:8px 12px;
    border:1px solid rgba(168,154,132,.18);border-radius:10px;background:rgba(255,252,247,.72)}
  .profile-bank span{font:600 8px var(--mono);color:#979a8d;letter-spacing:.1em}
  .profile-bank b{font:700 20px var(--mono);color:#7e8d7e}
  .profile-grid{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:10px;margin:18px 0 14px}
  .profile-nation{display:flex;flex-direction:column;align-items:center;gap:5px;min-height:186px;padding:13px 10px 11px;
    border:1px solid rgba(168,154,132,.2);border-radius:13px;background:rgba(255,253,249,.7);
    color:#53625a;cursor:pointer;text-align:center;transition:transform .16s ease,background .16s ease,box-shadow .16s ease}
  .profile-nation:hover{transform:translateY(-2px);background:#fffdf9;box-shadow:0 9px 24px rgba(90,94,78,.09)}
  .profile-nation.is-unaffordable{opacity:.55;filter:saturate(.6)}
  .profile-nation.is-unaffordable:hover{transform:none}
  .profile-nation.is-unaffordable .profile-cost{color:#a06e5c}
  .profile-nation .nation-emblem{width:58px;height:58px}
  .profile-nation .nation-emblem b{font-size:9px}
  .profile-nation > strong{font:650 14px var(--sans);margin-top:2px}
  .profile-nation > small{font:600 7px var(--mono);letter-spacing:.06em;color:#9b9b8e}
  .profile-starter{display:flex;flex-direction:column;align-items:center;gap:2px;width:100%;margin-top:2px}
  .profile-starter-label{font:600 7px var(--mono);color:#a19a89;letter-spacing:.08em;margin-bottom:1px}
  .profile-starter-icon{width:108px;height:44px;display:grid;place-items:center;border-radius:8px;
    background:rgba(255,253,248,.72);border:1px solid rgba(168,154,132,.1)}
  .profile-starter-icon .tech-plane-svg{width:92%;height:36px;filter:saturate(.7) sepia(.05)}
  .profile-starter b{font:600 10px var(--sans);color:#5e6c63}
  .profile-starter span{font-size:8px;color:#9b9a8c}
  .profile-cost{font:600 8px var(--mono);color:#a0865e;margin-top:1px}
  .profile-late{font-size:7px;color:#a38b68;min-height:10px}
  .profile-foot{text-align:center;font-size:8px;color:#9a9d90}
  @media (max-width:900px){
    .profile-grid{grid-template-columns:repeat(2,minmax(0,1fr))}
    .profile-card{padding:18px 14px 14px}
  }
  .story-screen{position:fixed;inset:0;z-index:95;display:grid;place-items:center;overflow-y:auto;padding:24px;
    background:
      radial-gradient(ellipse 55% 65% at 15% 0%, #eef3ef 0%, rgba(238,243,239,0) 70%),
      radial-gradient(ellipse 45% 55% at 100% 0%, #f7eee7 0%, rgba(247,238,231,0) 70%), rgba(248,245,238,.96);
    animation:storyBackdrop .32s ease both}
  .story-card{width:min(620px,94vw);padding:26px 30px 22px;border:1px solid rgba(168,154,132,.22);
    border-radius:20px;background:rgba(255,252,247,.92);box-shadow:0 26px 80px rgba(80,92,82,.12);
    animation:storyCardIn .48s cubic-bezier(.18,.82,.22,1) both;position:relative;overflow:hidden}
  .story-card::after{content:"";position:absolute;left:0;right:0;top:0;height:2px;
    background:linear-gradient(90deg,transparent,#c6ae86,transparent);opacity:.7;
    animation:storyTrace .65s ease .08s both}
  .story-card > #storyEmblem{animation:storyEmblemIn .6s cubic-bezier(.2,.8,.2,1) .08s both}
  .story-card h2{animation:storyRise .35s ease .24s both}
  .story-card p{animation:storyRise .35s ease .32s both}
  .story-card .story-debt{animation:storyRise .3s ease .42s both}
  .story-card .story-go{animation:storyRise .3s ease .5s both}
  @keyframes storyBackdrop{from{opacity:0}to{opacity:1}}
  @keyframes storyCardIn{from{opacity:0;transform:translateY(14px) scale(.985)}to{opacity:1;transform:none}}
  @keyframes storyTrace{from{transform:scaleX(0);transform-origin:left;opacity:0}to{transform:scaleX(1);opacity:.7}}
  @keyframes storyEmblemIn{from{opacity:0;transform:scale(.82) rotate(-4deg)}to{opacity:1;transform:none}}
  @keyframes storyRise{from{opacity:0;transform:translateY(6px)}to{opacity:1;transform:none}}
  .menu-footer .reset-origin{margin-left:0;order:3}
  .menu-footer .menu-version{margin-left:auto;order:2}
  .reset-origin{
    height:36px;padding:0 18px;border:1px solid rgba(164,146,115,.38);border-radius:10px;
    background:rgba(255,249,238,.9);color:#8b6f48;font:700 12px var(--mono);
    cursor:pointer;white-space:nowrap;letter-spacing:.04em;
    box-shadow:0 4px 12px rgba(116,93,58,.1),inset 0 1px rgba(255,255,255,.8);
    transition:transform .16s ease,background .16s ease,box-shadow .16s ease,color .16s ease;
  }
  .reset-origin:hover{color:#6e512b;border-color:rgba(164,146,115,.65);background:#fff7e8;
    transform:translateY(-1px);box-shadow:0 7px 16px rgba(116,93,58,.16)}
  .story-card > #storyEmblem{float:right;margin:-4px 0 8px 14px}
  .story-card > #storyEmblem .nation-emblem{width:64px;height:64px}
  .story-card h2{margin:6px 0 8px;font:650 clamp(26px,3vw,34px)/1.1 var(--display);color:#4b5d54}
  .story-card p{margin:0 0 10px;color:#77857d;font-size:11px;line-height:1.8}
  .story-card .story-note{font-size:9px;color:#9a957f;padding:9px 11px;border-radius:8px;
    background:rgba(186,164,126,.09)}
  .story-debt{display:flex;align-items:baseline;gap:7px;margin:14px 0 16px;font:600 9px var(--mono);color:#9a8b6b}
  .story-debt b{font:700 22px var(--mono);color:#a87c56}
  .story-go{min-height:38px}
  .story-screen.cinematic{padding:18px;background:#161d1d;place-items:center;animation:none}
  .cinematic-frame{position:relative;width:min(1080px,95vw);aspect-ratio:16/9;max-height:calc(100vh - 36px);
    overflow:hidden;border:1px solid rgba(255,246,226,.2);border-radius:14px;background:#111819;
    box-shadow:0 30px 90px rgba(10,16,16,.5),inset 0 0 0 1px rgba(255,255,255,.04);
    animation:cineFrameIn .45s cubic-bezier(.2,.8,.2,1) both}
  .cine-top{position:absolute;z-index:9;left:0;right:0;top:0;display:flex;align-items:center;gap:10px;
    padding:11px 15px;background:linear-gradient(180deg,rgba(13,20,20,.78),transparent);color:#d9d3c2}
  .cine-kicker{font:600 8px var(--mono);letter-spacing:.14em;color:#b7b09d}
  .cine-country{margin-left:auto;font:600 9px var(--mono);color:#d4c6a9;letter-spacing:.06em}
  .cine-skip{height:25px;padding:0 10px;border:1px solid rgba(230,220,197,.28);border-radius:6px;
    background:rgba(30,37,35,.6);color:#cfc8b5;font:600 8px var(--mono);cursor:pointer}
  .cine-skip:hover{background:rgba(224,207,172,.14);color:#fff7e6}
  .cine-canvas{position:absolute;inset:0;z-index:0;width:100%;height:100%;display:block;
    image-rendering:pixelated;image-rendering:crisp-edges;background:#0a0f0e}
  .cinematic-frame::after{content:"";position:absolute;inset:0;z-index:8;pointer-events:none;
    background:repeating-linear-gradient(0deg,rgba(255,246,226,.045) 0 1px,transparent 1px 3px);
    mix-blend-mode:screen;opacity:.45}
  .cine-scenes{position:absolute;inset:0;z-index:2}
  .cine-scene{position:absolute;inset:0;opacity:0;pointer-events:none;transition:opacity .38s ease;
    overflow:hidden;background:transparent}
  .cine-scene.is-active{opacity:1;pointer-events:auto;z-index:2}
  .cine-caption{position:absolute;left:18px;bottom:15px;z-index:6;font:600 7px var(--mono);
    letter-spacing:.12em;color:rgba(238,228,207,.56)}
  .cine-label{display:block;font:600 7px var(--mono);letter-spacing:.12em;color:#bca375;margin-bottom:6px}
  .office-bg{position:absolute;inset:0;background:
    radial-gradient(ellipse 50% 70% at 74% 44%, rgba(220,188,132,.17), transparent 65%),
    linear-gradient(135deg,#1e2927,#101716 68%,#090d0d)}
  .office-bg::before{content:"";position:absolute;right:9%;top:5%;width:36%;height:64%;
    background:repeating-linear-gradient(90deg,rgba(216,190,141,.13) 0 7px,transparent 7px 17px);
    transform:skewY(-4deg);filter:blur(.2px);opacity:.7}
  .office-bg::after{content:"";position:absolute;left:0;right:0;bottom:0;height:28%;
    background:linear-gradient(180deg,transparent,#080d0d 82%);border-top:1px solid rgba(203,178,129,.13)}
  .office-emblem{position:absolute;left:8%;top:12%;z-index:4;opacity:.9;filter:sepia(.15)}
  .office-emblem .nation-emblem{width:54px;height:54px}
  .commander{position:absolute;right:17%;bottom:23%;z-index:3;width:210px;height:310px;
    filter:drop-shadow(0 14px 18px rgba(0,0,0,.35));transform-origin:50% 100%}
  .commander i{position:absolute;display:block}
  .commander-cap{left:54px;top:0;width:104px;height:28px;border-radius:50% 50% 14% 14%;background:#151d1b;
    box-shadow:inset 0 -4px 0 #2b3932}
  .commander-cap::after{content:"";position:absolute;left:6px;right:6px;bottom:-7px;height:9px;background:#0c1211;border-radius:50%}
  .commander-head{left:76px;top:29px;width:70px;height:80px;border-radius:46% 46% 42% 42%;background:#293530}
  .commander-body{left:27px;top:102px;width:170px;height:208px;border-radius:30px 30px 8px 8px;
    background:linear-gradient(145deg,#26332d,#111817 72%);box-shadow:inset 0 0 0 1px rgba(202,180,137,.13)}
  .commander-body::before{content:"";position:absolute;left:50%;top:0;width:2px;height:100%;background:rgba(198,172,124,.18)}
  .commander-body::after{content:"";position:absolute;left:73px;top:5px;width:24px;height:64px;
    clip-path:polygon(50% 0,100% 28%,78% 100%,22% 100%,0 28%);background:#101714}
  .commander-arm{right:0;top:128px;width:70px;height:36px;border-radius:20px;background:#1a2521;transform:rotate(-28deg)}
  .commander-arm::after{content:"";position:absolute;right:-10px;top:-8px;width:26px;height:30px;border-radius:45%;background:#5f5542}
  .commander-shout{position:absolute;right:-4px;top:0;font:800 42px var(--sans);color:#d79a67;
    text-shadow:0 0 20px rgba(215,154,103,.32);animation:shoutPulse 1.1s ease-in-out infinite}
  .pilot-silhouette{position:absolute;left:4%;bottom:-2%;z-index:5;width:260px;height:260px;
    filter:drop-shadow(0 -8px 24px rgba(0,0,0,.6))}
  .pilot-silhouette .pilot-head{position:absolute;left:82px;top:0;width:98px;height:108px;border-radius:45%;
    background:#0a1010}
  .pilot-silhouette .pilot-shoulders{position:absolute;left:0;bottom:0;width:260px;height:185px;border-radius:50% 50% 0 0;
    background:linear-gradient(180deg,#111918,#070b0b)}
  .office-dialogue{position:absolute;z-index:7;left:8%;bottom:14%;width:min(650px,72%);padding:14px 18px;
    border-left:2px solid #ad8f61;background:linear-gradient(90deg,rgba(12,18,17,.92),rgba(18,25,23,.62))}
  .office-dialogue p{margin:0;font:500 clamp(12px,1.4vw,16px)/1.5 var(--sans);color:#e4dac5;letter-spacing:.02em}
  .cine-scene.scene-office.is-active .commander{animation:commanderYell 2.6s ease both}
  .cine-scene.scene-office.is-active .office-dialogue{animation:cineLineIn .42s ease .15s both}
  .cine-scene.scene-office.is-active .office-emblem{animation:storyRise .45s ease .15s both}
  .hangar-bg{position:absolute;inset:0;background:
    radial-gradient(ellipse 48% 44% at 67% 25%, rgba(231,224,199,.18), transparent 72%),
    linear-gradient(160deg,#252d2b,#131a19 64%,#0a0f0e)}
  .hangar-bg::before{content:"";position:absolute;left:4%;right:4%;top:8%;height:48%;
    border:1px solid rgba(214,197,162,.13);border-bottom:0;background:
      linear-gradient(90deg,transparent 49.7%,rgba(214,197,162,.09) 50%,transparent 50.3%),
      repeating-linear-gradient(90deg,rgba(214,197,162,.06) 0 2px,transparent 2px 92px)}
  .hangar-bg::after{content:"";position:absolute;left:0;right:0;bottom:0;height:41%;
    background:
      linear-gradient(165deg,transparent 48%,rgba(197,180,147,.11) 49%,transparent 50%),
      linear-gradient(15deg,transparent 48%,rgba(197,180,147,.09) 49%,transparent 50%),
      linear-gradient(180deg,transparent,#080d0c 82%)}
  .hangar-bg i{position:absolute;top:10%;width:1px;height:38%;background:rgba(208,192,160,.12)}
  .hangar-bg i:nth-child(1){left:24%}.hangar-bg i:nth-child(2){left:52%}.hangar-bg i:nth-child(3){left:81%}
  .hangar-plane{position:absolute;right:5%;top:16%;width:52%;height:40%;z-index:3;
    display:grid;place-items:center;filter:drop-shadow(0 18px 22px rgba(0,0,0,.36))}
  .hangar-plane .tech-plane-svg{width:100%;height:100%;filter:saturate(.6) brightness(1.35)}
  .hangar-pilot{position:absolute;left:6%;bottom:-4%;z-index:4;width:180px;height:240px;opacity:.85}
  .hangar-pilot .pilot-head{position:absolute;left:55px;top:0;width:76px;height:84px;border-radius:45%;background:#0a0f0e}
  .hangar-pilot .pilot-shoulders{position:absolute;left:0;bottom:0;width:180px;height:165px;border-radius:50% 50% 0 0;
    background:linear-gradient(180deg,#111817,#070b0b)}
  .debt-paper{position:absolute;z-index:6;left:2%;top:61%;width:min(122px,13.5%);min-height:0;padding:8px 9px;
    border:1px solid rgba(107,83,54,.25);background:repeating-linear-gradient(0deg,#e7ddc8 0 24px,#e1d5bd 25px);
    box-shadow:0 22px 30px rgba(0,0,0,.28);transform:rotate(-3deg);color:#5c4d3a}
  .debt-paper span{display:block;font:600 6px var(--mono);letter-spacing:.14em;color:#8d7b61}
  .debt-paper strong{display:block;margin-top:5px;font:650 11px var(--display);letter-spacing:.04em}
  .debt-paper b{display:block;margin:5px 0 0;font:700 clamp(15px,1.8vw,22px) var(--mono);color:#8d4f3f}
  .debt-paper em{font:500 7px var(--sans);font-style:normal;color:#8d7c62}
  .debt-paper i{position:absolute;right:9px;bottom:8px;padding:3px 4px;border:1px solid rgba(145,78,60,.42);
    color:#9a5b4a;font:600 7px var(--mono);font-style:normal;transform:rotate(7deg)}
  .hangar-sigh{position:absolute;left:22%;bottom:14%;z-index:6;font:500 clamp(12px,1.5vw,17px) var(--sans);
    color:#d2c5aa;letter-spacing:.06em}
  .cine-scene.scene-hangar.is-active .hangar-plane{animation:hangarPlaneIn .65s ease .15s both}
  .cine-scene.scene-hangar.is-active .debt-paper{animation:paperDrop .55s cubic-bezier(.2,.8,.2,1) .25s both}
  .cine-scene.scene-hangar.is-active .hangar-sigh{animation:storyRise .45s ease .8s both}
  .runway-bg{position:absolute;inset:0;background:
    radial-gradient(ellipse 60% 45% at 50% 38%, rgba(232,222,196,.21), transparent 70%),
    linear-gradient(180deg,#1c2927,#0d1413 74%,#070b0b)}
  .runway-bg::before{content:"";position:absolute;left:42%;right:42%;bottom:0;height:70%;
    background:linear-gradient(180deg,transparent,#424b45 68%,#7b7c6a);clip-path:polygon(44% 0,56% 0,82% 100%,18% 100%)}
  .runway-bg::after{content:"";position:absolute;left:46%;right:46%;bottom:0;height:47%;
    background:repeating-linear-gradient(180deg,rgba(217,200,165,.42) 0 4%,transparent 4% 9%);
    clip-path:polygon(46% 0,54% 0,82% 100%,18% 100%)}
  .runway-bg i{position:absolute;bottom:18%;width:33%;height:1px;background:rgba(197,181,150,.22)}
  .runway-bg i:nth-child(1){left:2%;transform:rotate(12deg)}.runway-bg i:nth-child(2){right:2%;transform:rotate(-12deg)}
  .runway-bg i:nth-child(3){left:7%;bottom:31%;width:22%;opacity:.55}.runway-bg i:nth-child(4){right:7%;bottom:31%;width:22%;opacity:.55}
  .launch-plane{position:absolute;z-index:4;left:50%;bottom:28%;width:48%;height:36%;transform:translateX(-50%);
    display:grid;place-items:center;filter:drop-shadow(0 16px 20px rgba(0,0,0,.42))}
  .launch-plane .tech-plane-svg{width:100%;height:100%;filter:saturate(.5) brightness(1.45)}
  .launch-copy{position:absolute;z-index:5;left:9%;bottom:14%;text-align:left;color:#ded3bd}
  .launch-copy small{display:block;font:600 8px var(--mono);letter-spacing:.18em;color:#b9a37b}
  .launch-copy strong{display:block;margin:4px 0 2px;font:600 clamp(17px,2.1vw,25px) var(--display)}
  .launch-copy span{font:500 9px var(--mono);letter-spacing:.14em;color:#b4aa95}
  .cine-scene.scene-launch.is-active .launch-plane{animation:takeoff 2.6s cubic-bezier(.4,0,.6,1) both}
  .cine-scene.scene-launch.is-active .launch-copy{animation:cineLineIn .45s ease .1s both}
  .cine-bottom{position:absolute;z-index:9;left:0;right:0;bottom:0;display:flex;align-items:center;gap:11px;
    padding:11px 15px;background:linear-gradient(0deg,rgba(10,15,14,.88),transparent);color:#938c7c}
  .cine-progress{height:2px;flex:1;background:rgba(226,211,181,.15);overflow:hidden}
  .cine-progress i{display:block;height:100%;width:0;background:#c1a679;transition:width .4s ease}
  .cine-dots{display:flex;gap:5px}
  .cine-dots b{width:5px;height:5px;border-radius:50%;background:rgba(220,205,175,.25)}
  .cine-dots b.is-on{background:#c6ae83}
  .cine-foot{font:600 7px var(--mono);letter-spacing:.1em;color:#807b6d}
  @keyframes cineFrameIn{from{opacity:0;transform:scale(.98)}to{opacity:1;transform:none}}
  @keyframes commanderYell{0%{transform:translateX(0)}22%{transform:translateX(-5px)}40%{transform:translateX(4px)}
    55%{transform:translateX(-3px)}70%{transform:translateX(2px)}100%{transform:none}}
  @keyframes shoutPulse{0%,100%{opacity:.55;transform:scale(.9)}50%{opacity:1;transform:scale(1.08)}}
  @keyframes cineLineIn{from{opacity:0;transform:translateY(8px)}to{opacity:1;transform:none}}
  @keyframes hangarPlaneIn{from{opacity:0;transform:translateX(18px) scale(.96)}to{opacity:1;transform:none}}
  @keyframes paperDrop{from{opacity:0;transform:translateY(-18px) rotate(-6deg)}to{opacity:1;transform:rotate(-3deg)}}
  @keyframes takeoff{0%{opacity:0;transform:translate(-50%,12px) scale(.92)}18%{opacity:1}100%{
    opacity:.12;transform:translate(-50%,-90px) scale(1.42)}}
  @media (max-width:700px){
    .cinematic-frame{aspect-ratio:4/5;width:min(94vw,460px)}
    .commander{right:5%;transform:scale(.8);transform-origin:100% 100%}
    .office-dialogue{left:6%;width:88%;bottom:10%}
    .hangar-plane{width:66%;right:-4%}
    .debt-paper{left:6%;width:36%}
    .hangar-sigh{left:8%;bottom:18%;font-size:11px}
  }
  .achievement-stack{position:fixed;right:18px;bottom:84px;z-index:140;display:flex;flex-direction:column;gap:8px;
    width:min(310px,calc(100vw - 36px));pointer-events:none}
  .achievement-toast{display:flex;align-items:flex-start;gap:10px;padding:10px 12px;border:1px solid rgba(166,146,115,.3);
    border-radius:11px;background:rgba(255,250,241,.97);box-shadow:0 12px 32px rgba(70,80,70,.16);
    animation:achIn .28s ease both;pointer-events:auto}
  .achievement-toast.is-out{animation:achOut .25s ease both}
  .achievement-seal{width:30px;height:30px;flex:none;display:grid;place-items:center;border-radius:50%;
    background:#d8c7a7;color:#6b5b40;font:700 13px var(--mono)}
  .achievement-copy{display:flex;flex-direction:column;gap:2px}
  .achievement-copy small{font:600 7px var(--mono);color:#9d957f;letter-spacing:.09em}
  .achievement-copy strong{font:650 12px var(--sans);color:#5c5948}
  .achievement-copy span{font-size:8px;color:#909687}
  @keyframes achIn{from{opacity:0;transform:translateY(10px) scale(.97)}to{opacity:1;transform:none}}
  @keyframes achOut{to{opacity:0;transform:translateY(6px) scale(.98)}}

  /* Touch landscape: battle fills the phone; controls get the bottom, HUD
     keeps only the information needed while flying. */
  body.is-touch.in-battle{padding:0!important;overflow:hidden}
  body.is-touch.in-battle .topbar,
  body.is-touch.in-battle .hintbar{display:none!important}
  body.is-touch.in-battle .shell{
    width:100vw!important;height:100dvh!important;gap:0!important;
  }
  body.is-touch.in-battle .stage{
    flex:1;width:100vw;height:100dvh;padding:0;
    display:flex;align-items:center;justify-content:center;
    border:0;border-radius:0;background:#fffdf7;box-shadow:none;overflow:hidden;
  }
  body.is-touch.in-battle .screen{
    width:min(100vw,calc(100dvh * 16 / 9))!important;height:auto;
    max-height:100dvh;border-radius:0;box-shadow:none;
  }
  body.is-touch .hud-bottom{display:none!important}
  body.is-touch .hud-toast{
    top:auto;bottom:186px;max-width:76%;padding:9px 12px;gap:8px;border-radius:12px;
  }
  body.is-touch .hud-toast strong{font-size:14px}
  body.is-touch .hud-toast span{font-size:10px}
  body.is-touch .hud-toast .toast-mark{width:6px;height:6px}
  body.is-touch .hud-mission{
    top:6px;left:6px;width:192px;padding:8px 10px;border-radius:12px;
  }
  body.is-touch .hud-mission .mission-title{font-size:15px}
  body.is-touch .hud-mission .mission-name{font-size:8px}
  body.is-touch .hud-radar{top:6px;right:6px;width:118px;padding:5px;border-radius:12px}
  body.is-touch .hud-radar .radar-meta{font-size:6px}
  body.is-touch .hud-lock{top:132px;right:6px;padding:6px 8px;border-radius:10px}
  body.is-touch .hud-lock .lock-copy em{font-size:7px}
  body.is-touch .hud-lock .lock-key{display:none}
  body.is-touch .hud-alert{
    top:22%;max-width:78%;min-width:0;padding:9px 14px;gap:9px;border-radius:13px;
  }
  body.is-touch .alert-copy b{font-size:15px}
  body.is-touch .alert-copy span{font-size:10px}
  body.is-touch .alert-dot{width:9px;height:9px}
  body.is-touch .hud-alt-center{top:8px;padding:2px 7px;font-size:6px}
  body.is-touch .hud-mobile-status{
    position:absolute;z-index:12;left:50%;top:36px;transform:translateX(-50%);
    display:flex;align-items:baseline;gap:8px;padding:3px 9px;border-radius:999px;
    border:1px solid rgba(255,255,255,.55);background:rgba(15,28,27,.46);
    color:rgba(246,244,226,.8);font:600 7px var(--mono);letter-spacing:.02em;
    white-space:nowrap;pointer-events:none;
  }
  body.is-touch .hud-mobile-status b{font-size:9px;color:#fff7da}
  body.is-touch .mobile-stick{left:14px;bottom:14px;width:116px;height:116px}
  body.is-touch .mobile-knob{width:46px;height:46px;margin:-23px 0 0 -23px}
  body.is-touch .mobile-buttons{right:12px;bottom:12px;width:232px;height:176px}
  body.is-touch .mobile-btn{font-size:9px;min-width:54px;height:40px;border-radius:12px}
  body.is-touch .mobile-btn.fire{right:0;bottom:0;width:88px;height:72px;font-size:12px}
  body.is-touch .mobile-btn.missile{right:94px;bottom:4px}
  body.is-touch .mobile-btn.flare{right:158px;bottom:4px}
  body.is-touch .mobile-btn.boost{right:0;bottom:78px}
  body.is-touch .mobile-btn.secondary{right:94px;bottom:58px}
  body.is-touch .mobile-btn.thr-up{right:158px;bottom:58px}
  body.is-touch .mobile-btn.thr-down{right:158px;bottom:104px}
  body.is-touch .mobile-btn.pause{right:0;bottom:130px;width:44px;min-width:44px;height:40px}
  body.is-touch .rotate-hint{font-size:16px}

  /* BVR: rectangular Doppler B-scope radar in the bottom-right corner. */
  body.is-bvr .hud-radar{
    top:auto;right:14px;bottom:14px;width:350px;padding:6px;border-radius:14px;
  }
  body.is-bvr #radarCanvas{
    width:100%;height:auto;aspect-ratio:auto;border-radius:8px;background:#06161a;
  }
  body.is-bvr .radar-meta{padding:5px 3px 0;color:#6d9992}
  body.is-bvr .hud-weapons,
  body.is-bvr .hud-energy{display:none!important}
  body.is-bvr .hud-bottom{
    grid-template-columns:minmax(280px,430px);right:auto;width:min(430px,44vw);
  }
  body.is-touch.is-bvr .hud-radar{
    top:auto;bottom:188px;right:6px;width:196px;
  }
  body.is-touch.is-bvr .hud-radar #radarCanvas{height:auto}

  /* Touch main menu: fit every mission button without squeezing or scrolling. */
  body.is-touch #menuScreen{overflow:hidden}
  body.is-touch #menuScreen .menu-content{
    width:100%;height:100%;min-height:0;padding:8px 14px 7px;
    justify-content:center;gap:0;
  }
  body.is-touch #menuScreen .menu-head,
  body.is-touch #menuScreen .hangar-cta,
  body.is-touch #menuScreen .menu-note,
  body.is-touch #menuScreen .menu-footer .left-hint,
  body.is-touch #menuScreen .menu-footer .menu-version{display:none}
  body.is-touch #menuScreen .mode-grid{grid-template-columns:repeat(4,minmax(0,1fr));margin-top:0;gap:8px}
  body.is-touch #menuScreen .mode-card{
    min-height:0;height:auto;padding:10px 10px 9px;border-radius:14px;
  }
  body.is-touch #menuScreen .mode-card .card-top,
  body.is-touch #menuScreen .mode-card .card-desc,
  body.is-touch #menuScreen .mode-card .card-foot{display:none}
  body.is-touch #menuScreen .mode-card .card-icon{
    width:44px;height:44px;margin-top:0;border-radius:12px;
  }
  body.is-touch #menuScreen .mode-card .card-title{
    margin-top:7px;font-size:17px;line-height:1.15;
  }
  body.is-touch #menuScreen .mode-card .card-title span{
    display:block;margin-top:2px;font-family:var(--mono);font-size:7.5px;
    letter-spacing:.08em;color:#8e9aa4;
  }
  body.is-touch #menuScreen .side-row{
    display:grid;grid-template-columns:1fr 1fr;gap:8px;margin-top:8px;
  }
  body.is-touch #menuScreen .mini-card{min-height:42px;padding:6px 10px}
  body.is-touch #menuScreen .mini-icon{width:28px;height:28px;border-radius:8px}
  body.is-touch #menuScreen .mini-icon svg{width:16px;height:16px}
  body.is-touch #menuScreen .mini-copy span{display:none}
  body.is-touch #menuScreen .mini-key{display:none}
  body.is-touch #menuScreen .menu-footer{
    margin-top:8px;justify-content:flex-end;flex-wrap:nowrap;
  }
  body.is-touch #menuScreen .reset-origin{height:34px;padding:0 14px;font-size:11px}
</style>
</head>
<body>
<div class="profile-screen is-hidden" id="profileScreen">
  <div class="profile-card">
    <div class="profile-heading">
      <div class="profile-heading-top">
        <div>
          <div class="menu-eyebrow">FIRST SORTIE / 选择国家</div>
          <h2>先选一个国家的空军</h2>
          <p>初始机只能选二战机型，并且要花费研发点。开局研发点为 -1000，先还清债务才能开始研发。</p>
        </div>
        <div class="profile-bank"><span>初始研发点</span><b id="profilePoints">1500</b></div>
      </div>
    </div>
    <div class="profile-grid" id="profileGrid"></div>
    <div class="profile-foot">初始机成本会继续记入 -1000 的研发债务；中国和俄罗斯没有二战初始机，不在此次选择里。</div>
  </div>
</div>
<div class="story-screen cinematic is-hidden" id="storyScreen">
  <div class="cinematic-frame">
    <div class="cine-top">
      <span class="cine-kicker">SORTIE 00 / 开场档案</span>
      <span class="cine-country" id="cineCountry"></span>
      <button class="cine-skip" id="storySkip" type="button">跳过</button>
    </div>

    <canvas class="cine-canvas" id="cineCanvas" width="480" height="270" aria-label="开场 3D 像素画面"></canvas>
    <div class="cine-scenes">
      <section class="cine-scene scene-office is-active" data-scene="0">
        <div class="office-dialogue">
          <span class="cine-label">司令部 · 训话</span>
          <p id="cineLine"></p>
        </div>
        <span class="cine-caption">COMMAND OFFICE / 欠款通知</span>
      </section>

      <section class="cine-scene scene-hangar" data-scene="1">
        <div class="debt-paper">
          <span>DEBT CERTIFICATE</span>
          <strong>债务证明</strong>
          <b id="cineDebt">-1000</b>
          <em>研发点欠款</em>
          <i>司令部财务章</i>
        </div>
        <div class="hangar-sigh">“<span id="cineSigh">……唉，先飞吧。</span>”</div>
        <span class="cine-caption">HANGAR 01 / <span id="cineStarterName"></span></span>
      </section>

      <section class="cine-scene scene-launch" data-scene="2">
        <div class="launch-copy"><small>SORTIE 01</small><strong>债务不会自己消失。</strong><span>起飞。</span></div>
        <span class="cine-caption">RUNWAY / CLEARED FOR TAKEOFF</span>
      </section>
    </div>

    <div class="cine-bottom">
      <div class="cine-progress"><i id="cineProgressBar"></i></div>
      <div class="cine-dots"><b class="is-on"></b><b></b><b></b></div>
      <span class="cine-foot">DEBT / HANGAR / TAKEOFF</span>
    </div>
  </div>
</div>
<div class="achievement-stack" id="achievementStack" aria-live="polite"></div>
<main class="shell">
  <noscript>
    <div class="noscript-note">任务选单已经显示出来了，但这个游戏需要启用 JavaScript 才能起飞。</div>
  </noscript>
  <header class="topbar">
    <div class="brand">
      <svg class="whale" viewBox="0 0 32 20" aria-hidden="true" shape-rendering="crispEdges">
        <rect x="2" y="7" width="4" height="2" fill="#2a697b"/>
        <rect x="5" y="5" width="13" height="2" fill="#3f9eb7"/>
        <rect x="6" y="7" width="16" height="6" fill="#59c9dd"/>
        <rect x="7" y="13" width="10" height="2" fill="#34879e"/>
        <rect x="21" y="9" width="4" height="3" fill="#6edfed"/>
        <rect x="24" y="6" width="3" height="2" fill="#3f9eb7"/>
        <rect x="25" y="4" width="2" height="2" fill="#3f9eb7"/>
        <rect x="9" y="8" width="2" height="2" fill="#f1ffff"/>
        <rect x="10" y="8" width="1" height="1" fill="#0b2429"/>
        <rect x="13" y="11" width="4" height="1" fill="#2d7282"/>
        <rect x="4" y="15" width="5" height="1" fill="#276979"/>
        <rect x="25" y="12" width="4" height="2" fill="#276979"/>
      </svg>
      <div class="brand-copy">
        <div class="brand-line">
          <strong>SORTIE-0</strong>
          <span>3D ARCADE COMBAT</span>
        </div>
        <div class="brand-sub">SORTIE-0 FLIGHT LAB · 二战 / 冷战 / 现代 · 同代不同型</div>
      </div>
      <button class="save-world-toggle" id="saveWorldToggle" type="button" title="建立及查看存档世界">建立及查看存档</button>
    </div>
    <div class="header-actions">
      <span class="status-pill"><i></i>3D 街机 · 本地单文件</span>
      <button class="sound-toggle research-toggle" id="researchToggle" type="button" aria-label="打开机库科技树">
        <svg viewBox="0 0 16 16" aria-hidden="true"><path d="M8 2v11M4 4h8M5 4 3 8h4L5 4zM11 4 9 8h4l-2-4z"/><path d="M5 13h6"/></svg>
        <span>机库</span>
      </button>
      <button class="sound-toggle keybind-toggle" id="keybindToggle" type="button" aria-label="设置与灵敏度">
        <svg viewBox="0 0 16 16" aria-hidden="true"><rect x="1.8" y="4" width="12.4" height="8.5" rx="1.6"/><path d="M4.2 6.5h.5M6.7 6.5h.5M9.2 6.5h.5M11.7 6.5h.5M5 9h6"/></svg>
        <span>设置</span>
      </button>
      <button class="sound-toggle tutorial-toggle" id="tutorialToggle" type="button" aria-label="打开新手教程">
        <svg viewBox="0 0 16 16" aria-hidden="true"><path d="M8 2.2 3.5 4v3.6c0 2.8 1.8 4.8 4.5 6.2 2.7-1.4 4.5-3.4 4.5-6.2V4L8 2.2Z"/><path d="M6.4 7.8h3.2M8 6.2v3.2"/></svg>
        <span>教程</span>
      </button>
      <button class="sound-toggle stage-size-toggle" id="stageSizeToggle" type="button" aria-label="放大战斗界面">
        <svg viewBox="0 0 16 16" aria-hidden="true"><path d="M3 6V3h3M10 3h3v3M13 10v3h-3M6 13H3v-3"/><path d="M3 3l4 4M13 13l-4-4"/></svg>
        <span id="stageSizeLabel">放大战场</span>
      </button>
      <button class="sound-toggle fullscreen-toggle" id="fullscreenToggle" type="button" aria-label="进入全屏">
        <svg viewBox="0 0 16 16" aria-hidden="true"><path d="M2.5 6V2.5H6M10 2.5h3.5V6M13.5 10v3.5H10M6 13.5H2.5V10"/></svg>
        <span id="fullscreenLabel">全屏</span>
      </button>
      <button class="sound-toggle" id="soundToggle" type="button" aria-label="切换声音">
        <svg viewBox="0 0 16 16" aria-hidden="true"><path d="M3 6h2l3-2.5v9L5 10H3z"/><path d="M10.5 6.2a3 3 0 0 1 0 3.6"/><path d="M12.2 4.5a5.3 5.3 0 0 1 0 7"/></svg>
        <span id="soundLabel">声音 开</span>
      </button>
    </div>
  </header>

  <section class="stage" id="gameStage" aria-label="SORTIE-0 3D 游戏">
    <div class="screen">
      <canvas id="scene3d" aria-hidden="true"></canvas>
      <div class="scene-vignette" aria-hidden="true"></div>
      <canvas id="game" class="tactical" width="480" height="270" tabindex="0" aria-label="3D 空战。W S 爬升俯冲，A D 转向，Shift 加力，空格机炮，F 红外弹，C 热诱弹，Esc 暂停。"></canvas>

      <div class="ui-layer">
        <section class="debug-panel is-hidden" id="debugPanel" aria-label="调试信息">
          <div class="debug-head"><span>SORTIE-0 // DEBUG</span><b id="debugFps">60 FPS</b></div>
          <pre id="debugBody">F2 关闭调试</pre>
        </section>
        <!-- Mission select is plain HTML on purpose: it is visible immediately,
             even before the canvas loop starts. -->
        <section class="screen-menu" id="menuScreen" aria-label="选择任务">
          <svg class="menu-art" viewBox="0 0 720 340" aria-hidden="true">
            <path class="flight-path" d="M-20 276C108 244 156 148 288 167S492 238 720 108"/>
            <circle cx="237" cy="172" r="3.5"/>
            <circle cx="520" cy="209" r="2.5"/>
            <g class="ghost-jet" transform="translate(500 190) rotate(-16)">
              <path d="M0 0 34-5l12 4-18 6-6 20-6-1 2-20-14 2-7 9-4-1 5-11z"/>
              <path d="m-3 15-5 2M-18 16l-7 8M-20 6l-4 5"/>
            </g>
          </svg>
          <div class="menu-content">
            <div class="menu-head">
              <div>
                <div class="menu-eyebrow">MISSION SELECT / 空域任务</div>
                <h2 class="menu-title">选择今天的<em>空域</em></h2>
                <p class="menu-sub">全 3D 街机空战。先选空域任务，再进机库挑机型。对手会驾驶同年代、等级接近的不同机型。</p>
              </div>
              <div class="menu-stamp">
                <b>3D ARCADE / LOW POLY</b><br>
                WWII · COLD WAR · MODERN<br>
                SAME ERA · RIVAL AIRFRAMES
              </div>
            </div>

            <button class="hangar-cta" id="menuHangar" type="button">
              <span class="hangar-cta-mark" aria-hidden="true">
                <svg viewBox="0 0 32 32"><path d="M4 20h24M7 20V9l9-4 9 4v11M11 20v-6h10v6M8 25h16"/><path d="m16 9 1.8 3.2"/></svg>
              </span>
              <span class="hangar-cta-copy">
                <small>HANGAR / HORIZONTAL TECH TREE</small>
                <strong>进入机库</strong>
                <span>国家科技树 · 战斗机 / 轰炸机 / 攻击机三条线 · 70 架飞机</span>
              </span>
              <span class="hangar-cta-go">查看科技树 <b>→</b></span>
            </button>

            <div class="mode-grid">
              <button class="mode-card mode-air" type="button" data-mode="dogfight">
                <div class="card-top">
                  <span class="card-index">01 / 06</span>
                  <span class="card-kicker">AIR SUPERIORITY</span>
                </div>
                <span class="card-icon" aria-hidden="true">
                  <svg viewBox="0 0 24 24"><path d="M3 14.5h4l2.2 3h1.4l-.8-3h3.6l2.3 4h1.3l-1-4H20"/><path d="M15.6 9.3 18 3l1.8 6.3 1.9 1.2-.1 1.3-2.6-.4-1.1 4.4"/><path d="M8.2 9.8 6.7 5.2 5 9.7l-1.8 1 .8 1 2-.5"/></svg>
                </span>
                <h3 class="card-title">空对空 <span>DOGFIGHT</span></h3>
                <p class="card-desc">与 4 架同年代敌机缠斗。抢高度、保速度，在导弹警告响起之前先咬住对方。</p>
                <div class="card-foot"><span>4 个目标 · 同年代</span><span class="card-go">选机型 <svg viewBox="0 0 16 16"><path d="M3 8h9M8.5 4.5 12 8l-3.5 3.5"/></svg></span></div>
              </button>

              <button class="mode-card mode-ground" type="button" data-mode="strike">
                <div class="card-top">
                  <span class="card-index">02 / 06</span>
                  <span class="card-kicker">AIR-TO-GROUND</span>
                </div>
                <span class="card-icon" aria-hidden="true">
                  <svg viewBox="0 0 24 24"><path d="M3 8.5h7l2.6 3.2H15l-1.1-3.2h3.4L20 12h1"/><path d="M12 15v4"/><path d="m9.7 17 2.3 2.4 2.3-2.4"/><circle cx="12" cy="20.5" r="1.5"/></svg>
                </span>
                <h3 class="card-title">空对地 <span>STRIKE</span></h3>
                <p class="card-desc">低空进入河谷，撕开防空网。机炮扫射与红外弹都能解决地面的 SPAAG 和 SAM。</p>
                <div class="card-foot"><span>9 个阵地 · 低空</span><span class="card-go">选机型 <svg viewBox="0 0 16 16"><path d="M3 8h9M8.5 4.5 12 8l-3.5 3.5"/></svg></span></div>
              </button>

              <button class="mode-card mode-sea" type="button" data-mode="sea">
                <div class="card-top">
                  <span class="card-index">03 / 06</span>
                  <span class="card-kicker">ANTI-SHIP</span>
                </div>
                <span class="card-icon" aria-hidden="true">
                  <svg viewBox="0 0 24 24"><path d="M4 17.5c1.2-2.1 3.3-2.1 4.5 0s3.3 2.1 4.5 0 3.3-2.1 4.5 0 2 .8 3-.2"/><path d="M6 13.5 10.5 12 16 13l3 1-2 2H8z"/><path d="M11 12V8h4v4"/><path d="M12.5 8V5.5H15"/></svg>
                </span>
                <h3 class="card-title">空对海 <span>ANTI-SHIP</span></h3>
                <p class="card-desc">掠过海面，击沉 3 艘敌舰。舰载防空会同时抬起炮口，低空掠海并不轻松。</p>
                <div class="card-foot"><span>3 艘舰艇 · 反舰</span><span class="card-go">选机型 <svg viewBox="0 0 16 16"><path d="M3 8h9M8.5 4.5 12 8l-3.5 3.5"/></svg></span></div>
              </button>
              <button class="mode-card mode-bvr" type="button" data-mode="bvr">
                <div class="card-top">
                  <span class="card-index">06 / 06</span>
                  <span class="card-kicker">BVR · DOPPLER PULSE</span>
                </div>
                <span class="card-icon" aria-hidden="true">
                  <svg viewBox="0 0 24 24"><circle cx="12" cy="12" r="7.5"/><circle cx="12" cy="12" r="3.2"/><path d="M12 2v2.2M12 19.8V22M2 12h2.2M19.8 12H22"/><path d="m12 12 6-6"/></svg>
                </span>
                <h3 class="card-title">空对空 · 超视距 <span>BVR INTERCEPT</span></h3>
                <p class="card-desc">仅限现代机，超视距导弹为主，2 KM 内双方解锁机炮。40 公里超大空域，多普勒脉冲雷达，只有 3 架敌机；命中按机件损毁判定。</p>
                <div class="card-foot"><span>3 架敌机 · 2 KM 机炮</span><span class="card-go">选机型 <svg viewBox="0 0 16 16"><path d="M3 8h9M8.5 4.5 12 8l-3.5 3.5"/></svg></span></div>
              </button>
            </div>

            <div class="side-row">
              <button class="mini-card" type="button" data-mode="range">
                <span class="mini-icon" aria-hidden="true"><svg viewBox="0 0 24 24"><circle cx="12" cy="12" r="6.5"/><circle cx="12" cy="12" r="2.2"/><path d="M12 2.5v3M12 18.5v3M2.5 12h3M18.5 12h3"/></svg></span>
                <span class="mini-copy"><strong>靶场训练</strong><span>熟悉能量机动，击落 8 架靶机</span></span>
                <span class="mini-key">4</span>
              </button>
              <button class="mini-card" type="button" data-mode="free">
                <span class="mini-icon" aria-hidden="true"><svg viewBox="0 0 24 24"><circle cx="12" cy="12" r="8"/><path d="m14.8 9.2-1.7 4-4 1.7 1.7-4z"/></svg></span>
                <span class="mini-copy"><strong>自由飞行</strong><span>没有威胁的雪原巡航</span></span>
                <span class="mini-key">5</span>
              </button>
              <div class="menu-note">键盘 <kbd>1</kbd>–<kbd>6</kbd><br>先选任务，再挑机型</div>
            </div>

            <div class="menu-footer">
              <div class="left-hint">
                <span><kbd data-key-action="climb">W</kbd><kbd data-key-action="dive">S</kbd> 能量机动</span>
                <span class="sep"></span>
                <span><kbd data-key-action="afterburner">SHIFT</kbd> 加力</span>
                <span class="sep"></span>
                <span><kbd data-key-action="cannon">左键</kbd> 主武器</span>
                <span class="sep"></span>
                <span><kbd data-key-action="missile">F</kbd> 红外弹</span>
                <span class="sep"></span>
                <span><kbd data-key-action="flares">C</kbd> 热诱弹</span>
              </div>
              <span class="menu-version">SORTIE-0 / LOW-POLY 3D</span>
              <button class="reset-origin" id="resetOrigin" type="button" title="清空全部进度，回到第一次进入游戏">一切的起点</button>
            </div>
          </div>
        </section>

        <section class="screen-menu plane-screen is-hidden" id="planeScreen" aria-label="选择机型">
          <div class="plane-content">
            <div class="plane-head">
              <button class="plane-back" id="planeBack" type="button">
                <svg viewBox="0 0 16 16" aria-hidden="true"><path d="M10 3 5 8l5 5"/></svg>
                返回任务
              </button>
              <div class="plane-head-main">
                <div class="menu-eyebrow">HANGAR / 机库</div>
                <h2 class="plane-title">挑一架<em>座机</em></h2>
                <p class="plane-sub">先选年代，再挑具体机型。你会遇到同年代、等级接近的不同机型。</p>
              </div>
              <div class="plane-mission-chip">
                <span id="planeMissionName">空对空</span>
                <small id="planeMissionCodeLabel">A2A · AIR SUPERIORITY</small>
              </div>
            </div>

            <div class="map-picker">
              <span class="map-picker-label">战区</span>
              <div class="map-tabs" id="mapTabs" role="group" aria-label="选择战区地图"></div>
            </div>

            <div class="era-grid era-tabs">
              <button class="era-card era-tab era-ww2" type="button" data-era="ww2">
                <span class="era-tab-index">01</span>
                <span class="era-tab-copy"><h3>二战 <span>WWII</span></h3><p>1939—1945 · 11 架</p></span>
                <span class="era-tab-arrow" aria-hidden="true">→</span>
              </button>
              <button class="era-card era-tab era-cold" type="button" data-era="cold">
                <span class="era-tab-index">02</span>
                <span class="era-tab-copy"><h3>冷战 <span>COLD WAR</span></h3><p>1947—1991 · 7 架</p></span>
                <span class="era-tab-arrow" aria-hidden="true">→</span>
              </button>
              <button class="era-card era-tab era-modern" type="button" data-era="modern">
                <span class="era-tab-index">03</span>
                <span class="era-tab-copy"><h3>现代 <span>MODERN</span></h3><p>1991—NOW · 10 架</p></span>
                <span class="era-tab-arrow" aria-hidden="true">→</span>
              </button>
            </div>

            <div class="hangar-strip">
              <div class="hangar-head">
                <span>AIRFRAME / 选择机型</span>
                <span class="hangar-hint"><b>←</b><b>→</b> 切换 · <span id="modelCount">10 架可选</span></span>
              </div>
              <div class="model-strip" id="modelStrip" role="listbox" aria-label="年代内机型"></div>
            </div>

            <div class="plane-detail">
              <div class="plane-preview-panel">
                <div class="preview-top"><span>YOUR AIRFRAME</span><span>ENEMY · SAME ERA</span></div>
                <canvas id="planePreview" width="600" height="340" aria-label="座机 3D 预览"></canvas>
                <div class="preview-bottom"><span id="previewCaption">美国 · F-22 猛禽</span><span class="same-badge"><i></i> 敌机同年代</span></div>
              </div>
              <div class="plane-summary">
                <div class="plane-summary-head">
                  <div class="plane-nation-wrap">
                    <div id="planeNationEmblem"></div>
                    <div>
                      <span class="plane-era-label" id="planeEraLabel">美国 · 隐身制空战斗机 · 2005</span>
                      <h3 id="planeName">F-22 猛禽</h3>
                    </div>
                  </div>
                  <div class="plane-thumb-mark" id="planeThumbMark">01</div>
                </div>
                <p class="plane-desc" id="planeDesc">超巡、隐身和推力矢量都在线，综合性能顶格。</p>
                <div class="plane-stats">
                  <div class="plane-stat"><span>速度</span><i><b id="planeStatSpeed"></b></i><em id="planeStatSpeedNum">78</em></div>
                  <div class="plane-stat"><span>盘旋</span><i><b id="planeStatTurn"></b></i><em id="planeStatTurnNum">92</em></div>
                  <div class="plane-stat"><span>火力</span><i><b id="planeStatGun"></b></i><em id="planeStatGunNum">80</em></div>
                  <div class="plane-stat"><span>结构</span><i><b id="planeStatArmor"></b></i><em id="planeStatArmorNum">72</em></div>
                </div>
                <div class="plane-loadout">
                  <span><span id="planeGunLabel">机炮</span> <b id="planeGun">680</b></span>
                  <span><span id="planeMissilesLabel">红外弹</span> <b id="planeMissiles">06</b></span>
                  <span><span id="planeFlaresLabel">热诱弹</span> <b id="planeFlares">04</b></span>
                  <span class="loadout-note" id="planeMatchInfo">对手：同年代 T1–T2 · 不同型</span>
                </div>
                <div class="plane-actions">
                  <button class="btn btn-primary plane-launch" id="planeLaunch" type="button">进入空域 <svg viewBox="0 0 16 16" aria-hidden="true"><path d="M3 8h9M8.5 4.5 12 8l-3.5 3.5"/></svg></button>
                  <span class="plane-hint"><kbd>←</kbd><kbd>→</kbd> 换机型 · <kbd>ENTER</kbd> 起飞 · <kbd>ESC</kbd> 返回</span>
                </div>
              </div>
            </div>

            <div class="plane-footer">
              <span>相对性能为街机化数值，不追求精确飞行手册。</span>
              <span>3D LOW-POLY · SAME ERA · DIFFERENT AIRFRAMES</span>
            </div>
          </div>
        </section>

        <section class="screen-menu research-screen is-hidden" id="researchScreen" aria-label="科研树">
          <div class="research-content">
            <div class="research-head">
              <button class="plane-back" id="researchBack" type="button">
                <svg viewBox="0 0 16 16" aria-hidden="true"><path d="m10 3-5 5 5 5M5 8h8"/></svg>
                返回
              </button>
              <div class="research-title">
                <div class="menu-eyebrow">HANGAR / TECH TREE</div>
                <h2>机库</h2>
                <p>选择国家，沿横向科技树查看和研发飞机。完成任务和驾驶该线飞机会增加研发进度。</p>
              </div>
              <div class="research-head-tools">
                <button class="research-all-toggle" id="allUnlockToggle" type="button">全解锁：关</button>
                <div class="research-bank"><span>研发点</span><b id="researchPoints">4200</b></div>
              </div>
            </div>
            <div class="research-target-banner" id="researchTargetBanner"></div>
            <div class="hangar-layout">
              <aside class="hangar-nations" id="researchNationTabs" aria-label="选择国家"></aside>
              <div class="hangar-tree-pane">
                <div class="research-tier-key"><span>横向研发线</span> 二战早期 → 冷战 → 现代 · 飞机图标连着研发线 · 点图标看详情 <b id="yearGateInfo"></b></div>
                <div class="research-tree" id="researchTree"></div>
              </div>
            </div>
          </div>
          <div class="research-detail is-hidden" id="researchDetail">
            <div class="research-detail-card">
              <button class="research-detail-close" id="researchDetailClose" type="button" aria-label="关闭详情">×</button>
              <div id="researchDetailBody"></div>
            </div>
          </div>
        </section>

        <div class="game-hud is-hidden" id="gameHud">
          <div class="hud-alt-center" aria-hidden="true"><span>海拔 ALT</span><b id="hudAltBig">12000</b><i>FT</i></div>
          <div class="hud-mobile-status" id="hudMobileStatus" aria-hidden="true">
            <span>速度 <b id="hudMobileSpeed">0</b></span>
            <span>温度 <b id="hudMobileTemp">44</b></span>
            <span>机炮 <b id="hudMobileGun">0</b></span>
            <span>导弹 <b id="hudMobileMissile">0</b></span>
            <span>热诱 <b id="hudMobileFlare">0</b></span>
          </div>
          <section class="hud-mission glass">
            <div class="hud-mode-line">
              <span class="hud-mode-dot"></span>
              <span id="hudModeIndex">MISSION 01</span>
              <span class="hud-mode-code" id="hudModeCode">A2A</span>
            </div>
            <h3 class="hud-objective" id="hudObjective">击落 4 架敌机</h3>
            <div class="hud-mission-meta">
              <span id="hudProgressText">进度 0 / 4</span>
              <span><span id="hudTime">00:00</span></span>
              <span><span id="hudScore">0 分</span></span>
            </div>
            <div class="hud-progress"><i id="hudProgressFill"></i></div>
          </section>

          <div class="hud-alert" id="hudAlert">
            <span class="alert-dot"></span>
            <span class="alert-copy"><b id="hudAlertTitle">导弹逼近</b><span id="hudAlertSub">按 C 投放热诱弹</span></span>
          </div>

          <div class="hud-toast" id="hudToast">
            <span class="toast-mark"></span>
            <strong id="hudToastTitle">导弹警告</strong>
            <span id="hudToastSub">按 C 投放热诱弹</span>
          </div>

          <section class="hud-radar glass">
            <canvas id="radarCanvas" width="180" height="180" aria-label="战术小地图"></canvas>
            <div class="radar-meta"><span id="radarRangeLabel">10 KM MAP</span><span id="radarContacts">LIVE</span></div>
          </section>

          <div class="hud-lock" id="hudLock">
            <span class="lock-dot"></span>
            <span class="lock-copy"><strong id="hudLockTitle">红外锁定</strong><em id="hudLockInfo">F01 · 0.8 km</em></span>
            <span class="lock-key" id="hudLockKey"><span id="missileKeyLabel">F</span> <b>发射</b></span>
          </div>

          <div class="hud-bottom">
            <section class="hud-instruments glass">
              <div class="metrics">
                <div class="metric">
                  <span class="metric-label">速度 / KT</span>
                  <strong class="metric-value" id="hudSpeed">440</strong><span class="metric-unit">KT</span>
                </div>
                <div class="metric">
                  <span class="metric-label">高度 / FT</span>
                  <strong class="metric-value" id="hudAlt">12000</strong><span class="metric-unit">FT</span>
                </div>
                <div class="metric">
                  <span class="metric-label">引擎温度</span>
                  <strong class="metric-value" id="hudTemp">044</strong><span class="metric-unit">°C</span>
                  <div class="mini-bar"><i id="hudTempMini"></i></div>
                </div>
              </div>
              <div class="substats">
                <span>油门 <b id="hudThrottle">100%</b></span>
                <span>垂直速度 <b id="hudVs">+0</b></span>
                <span>引擎健康 <b id="hudEngine">100%</b></span>
              </div>
            </section>

            <section class="hud-energy glass">
              <div class="panel-head"><span>能量机动</span><b id="hudEnergyState">平飞 · 能量平衡</b></div>
              <div class="bar-row"><span>高度能</span><div class="bar"><i class="fill-aqua" id="hudPotBar"></i></div><b id="hudPotValue">30%</b></div>
              <div class="bar-row"><span>速度能</span><div class="bar"><i class="fill-sand" id="hudKinBar"></i></div><b id="hudKinValue">55%</b></div>
              <div class="panel-foot"><span id="hudTrade">W 爬升 · S 俯冲</span><span>总量 <b id="hudEnergyTotal">42%</b></span></div>
            </section>

            <section class="hud-weapons glass">
              <div class="weapon-line">
                <span class="weapon"><em id="hudGunLabel">机炮</em><b id="hudGun">650</b></span>
                <span class="weapon"><em id="hudIrLabel">红外弹</em><b id="hudIr">06</b></span>
                <span class="weapon"><em id="hudFlareLabel">热诱弹</em><b id="hudFlare">08</b></span>
              </div>
              <div class="hull-row"><span>机体</span><div class="bar"><i class="fill-coral" id="hudHpBar"></i></div><b id="hudHp">100%</b></div>
              <div class="hull-row"><span>温度</span><div class="bar"><i class="fill-amber" id="hudTempBar"></i></div><b id="hudTempPct">44°</b></div>
              <div class="module-row" id="hudModules" aria-label="机体模块">
                <span>模块</span>
                <i class="module-pip" data-mod="engine" title="引擎">引</i>
                <i class="module-pip" data-mod="wing" title="机翼">翼</i>
                <i class="module-pip" data-mod="weapons" title="火控">火</i>
                <i class="module-pip" data-mod="avionics" title="航电">电</i>
                <i class="module-pip" data-mod="tail" title="尾翼">尾</i>
              </div>
            </section>
          </div>

          <section class="hud-module-diagram glass" aria-label="机体模块状态">
            <div class="panel-head"><span>机体模块</span><b id="hudModuleState">完好</b></div>
            <canvas id="moduleCanvas" width="220" height="112"></canvas>
            <div class="module-legend">
              <span><i style="background:#f4f2e8"></i>完好</span>
              <span><i style="background:#efce6f"></i>轻伤</span>
              <span><i style="background:#e46f5f"></i>重伤</span>
              <span><i style="background:#202728;border-color:#202728"></i>损毁</span>
            </div>
          </section>
        </div>

        <div class="rotate-hint" id="rotateHint">请把手机横过来<br><small>横屏后继续飞行</small></div>
        <div class="mobile-controls is-hidden" id="mobileControls" aria-hidden="true">
          <div class="mobile-stick" id="mobileStick" aria-label="移动摇杆">
            <div class="mobile-knob" id="mobileKnob"></div>
          </div>
          <div class="mobile-buttons">
            <button class="mobile-btn pause" type="button" data-mobile-tap="pause">暂停</button>
            <button class="mobile-btn missile" type="button" data-mobile-tap="missile">导弹</button>
            <button class="mobile-btn flare" type="button" data-mobile-tap="flares">热诱</button>
            <button class="mobile-btn boost" type="button" data-mobile-hold="afterburner">加力</button>
            <button class="mobile-btn secondary" type="button" data-mobile-tap="secondary">副武器</button>
            <button class="mobile-btn thr-up" type="button" data-mobile-hold="throttleUp">油门+</button>
            <button class="mobile-btn thr-down" type="button" data-mobile-hold="throttleDown">油门-</button>
            <button class="mobile-btn fire" type="button" data-mobile-hold="cannon">开火</button>
          </div>
        </div>

        <div class="modal-layer is-hidden" id="pauseScreen">
          <div class="modal-card" role="dialog" aria-modal="true" aria-labelledby="pauseTitle">
            <div class="modal-eyebrow">PAUSED / FLIGHT HOLD</div>
            <h2 class="modal-title" id="pauseTitle">先喘口气</h2>
            <p class="modal-sub">飞行状态已冻结。别忘了，速度、高度和温度都还停在刚才的位置。</p>
            <div class="modal-actions">
              <button class="btn btn-primary" id="pauseResume" type="button">继续飞行</button>
              <button class="btn btn-soft" id="pauseRestart" type="button">重新开始</button>
              <button class="btn btn-quiet" id="pauseKeybinds" type="button">设置 / 灵敏度</button>
              <button class="btn btn-quiet" id="pauseTutorial" type="button">新手教程</button>
              <button class="btn btn-quiet" id="pauseMenu" type="button">返回机库</button>
            </div>
            <div class="modal-hints">
              <span><kbd data-key-action="pause">ESC</kbd> 继续</span>
              <span><kbd data-key-action="restart">R</kbd> 重开</span>
              <span><kbd data-key-action="hangar">ENTER</kbd> 机库</span>
            </div>
          </div>
        </div>

        <div class="modal-layer is-hidden" id="keybindScreen">
          <div class="modal-card keybind-card" role="dialog" aria-modal="true" aria-labelledby="keybindTitle">
            <div class="modal-eyebrow">CONTROLS / SETTINGS</div>
            <h2 class="modal-title" id="keybindTitle">键位与灵敏度</h2>
            <p class="modal-sub">每个动作可设主键和副键；灵敏度即时生效，并和键位一起保存在本机。Esc 取消按键录制。</p>
            <div class="keybind-grid" id="keybindRows"></div>
            <div class="sensitivity-block">
              <div class="sensitivity-row">
                <span><strong>鼠标灵敏度</strong><small>普通瞄准 / 自由视角 / 炮塔拖动</small></span>
                <input type="range" id="mouseSensSlider" min="20" max="200" step="5" value="100" aria-label="鼠标灵敏度">
                <b id="mouseSensValue">100%</b>
              </div>
              <div class="sensitivity-row">
                <span><strong>放大镜灵敏度</strong><small>按住 Zoom 时相对普通灵敏度</small></span>
                <input type="range" id="zoomSensSlider" min="20" max="100" step="5" value="55" aria-label="放大镜灵敏度">
                <b id="zoomSensValue">55%</b>
              </div>
              <button class="sensitivity-reset" id="sensitivityReset" type="button">还原 100% / 55%</button>
            </div>
            <div class="keybind-actions">
              <button class="btn btn-quiet" id="keybindReset" type="button">恢复默认</button>
              <button class="btn btn-primary" id="keybindClose" type="button">完成</button>
            </div>
            <div class="keybind-note">左键主武器，Space 副武器，右键投弹，Alt 放大镜，中键自由视角。滚轮专用于 0–100% 油门；有炸弹的机型右键投弹，战斗机右键可继续当放大镜用。F2 开关调试面板。</div>
          </div>
        </div>

        <div class="modal-layer is-hidden" id="tutorialScreen">
          <div class="modal-card tutorial-card" role="dialog" aria-modal="true" aria-labelledby="tutorialTitle">
            <div class="tutorial-head">
              <div>
                <div class="modal-eyebrow">FLIGHT SCHOOL / 新手教程</div>
                <h2 class="modal-title" id="tutorialTitle">先学会活着，再学会赢</h2>
                <p class="modal-sub">六个要点：能量、防止坠毁、瞄准、导弹、热诱弹、发动机温度。可以在暂停菜单里随时再看。</p>
              </div>
              <button class="tutorial-close" id="tutorialCloseX" type="button" aria-label="关闭教程">×</button>
            </div>
            <div class="tutorial-grid">
              <section class="tutorial-section">
                <h3>1. 能量：高度换速度</h3>
                <p>能量就是高度和速度的总和。低头俯冲速度变快，拉机头爬升速度变慢。不要长时间一边爬升一边失速；速度低时先俯冲换速度，再拉起来。</p>
                <div class="tutorial-keys"><kbd>W</kbd> 爬升 <kbd>S</kbd> 俯冲 <kbd>SHIFT</kbd> 加力 <kbd>滚轮</kbd> 油门</div>
              </section>
              <section class="tutorial-section">
                <h3>2. 防止坠毁</h3>
                <p>高度低时不要继续压 S。看到 PULL UP 警告立刻松开俯冲并拉机头。撞山、撞楼、撞地都会真坠机，地面目标不要追到贴地。</p>
                <div class="tutorial-keys"><kbd>W</kbd> 拉起 <kbd>Shift</kbd> 加力脱离</div>
              </section>
              <section class="tutorial-section">
                <h3>3. 瞄准</h3>
                <p>移动鼠标，让 AIM 圆点进入敌方载具的目标框，出现 LOCK 后按住开火。机炮和火箭会自动修正到锁定点；圆点压在载具框内时是必中的。</p>
                <div class="tutorial-keys"><kbd>鼠标</kbd> 移动 AIM <kbd>左键</kbd> 开火</div>
              </section>
              <section class="tutorial-section">
                <h3>4. 发射导弹</h3>
                <p>先把机头指向目标，等 HUD 出现红外锁定提示，再按 F 发射。没有导弹的二战机不能发射；导弹数量看武器栏。导弹逼近时不要直线飞。</p>
                <div class="tutorial-keys"><kbd>F</kbd> 红外弹</div>
              </section>
              <section class="tutorial-section">
                <h3>5. 热诱弹</h3>
                <p>被导弹锁定时，按 C 投放热诱弹，再配合急转或俯冲脱离。热诱弹有冷却和数量限制，不要等导弹贴脸才按。</p>
                <div class="tutorial-keys"><kbd>C</kbd> 热诱弹 <kbd>急转</kbd> 脱锁</div>
              </section>
              <section class="tutorial-section">
                <h3>6. 发动机温度</h3>
                <p>加力会让温度快速上升，超过 100°C 会损伤发动机。松开 Shift、降低油门、俯冲或保持高速都能降温。温度表是 HUD 左下角。</p>
                <div class="tutorial-keys"><kbd>Shift</kbd> 加力 <kbd>俯冲</kbd> 冷却</div>
              </section>
            </div>
            <div class="tutorial-footer">
              <span>手机横屏：左下摇杆控制方向和俯仰，右下按钮开火、导弹、热诱、加力、油门。</span>
              <button class="btn btn-primary" id="tutorialClose" type="button">知道了</button>
            </div>
          </div>
        </div>

        <div class="modal-layer is-hidden" id="worldScreen">
          <div class="modal-card world-card" role="dialog" aria-modal="true" aria-labelledby="worldTitle">
            <div class="tutorial-head">
              <div>
                <div class="modal-eyebrow">SAVE WORLDS / 存档世界</div>
                <h2 class="modal-title" id="worldTitle">建立及查看存档</h2>
                <p class="modal-sub">每个世界是独立存档：进度、债务、研发、成就和设置互不影响。新世界会类似“一切的起点”，但原来的世界会留在下面。</p>
              </div>
              <button class="tutorial-close" id="worldCloseX" type="button" aria-label="关闭存档界面">×</button>
            </div>
            <div class="world-toolbar">
              <button class="btn btn-primary world-new-btn" id="worldNew" type="button">＋ 新世界</button>
              <span class="world-toolbar-note">当前世界会自动保存</span>
            </div>
            <div class="world-list" id="worldList"></div>
            <div class="world-footer">
              <span>切换世界会重新加载页面；原来的世界不会消失。</span>
              <button class="btn btn-soft" id="worldClose" type="button">关闭</button>
            </div>
          </div>
        </div>

        <div class="modal-layer is-hidden" id="resetConfirmScreen">
          <div class="modal-card reset-confirm-card" role="dialog" aria-modal="true" aria-labelledby="resetConfirmTitle">
            <div class="modal-eyebrow">RESET / 一切的起点</div>
            <h2 class="modal-title" id="resetConfirmTitle">要回到一切的起点吗？</h2>
            <p class="modal-sub">当前世界的进度、债务、研发、成就、初始国家和设置会被清空，其他存档世界保留。这一步不能撤回。</p>
            <div class="modal-actions">
              <button class="btn btn-soft" id="resetCancel" type="button">取消</button>
              <button class="btn btn-primary" id="resetConfirm" type="button">确定，重新开始</button>
            </div>
          </div>
        </div>

        <div class="modal-layer is-hidden" id="resultScreen">
          <div class="modal-card" role="dialog" aria-modal="true" aria-labelledby="resultTitle">
            <div class="result-head">
              <div>
                <div class="modal-eyebrow">DEBRIEF / 飞行报告</div>
                <h2 class="modal-title" id="resultTitle">任务完成</h2>
                <p class="modal-sub" id="resultSub">干得漂亮，收队返航。</p>
              </div>
              <span class="result-seal" id="resultSeal">S</span>
            </div>
            <div class="result-stats">
              <div class="stat"><span>得分</span><b id="resultScore">0000</b></div>
              <div class="stat"><span>完成</span><b id="resultKills">0 / 0</b></div>
              <div class="stat"><span>用时</span><b id="resultTime">00:00</b></div>
              <div class="stat"><span>命中率</span><b id="resultAccuracy">0%</b></div>
            </div>
            <div class="result-divider"></div>
            <div class="modal-actions">
              <button class="btn btn-primary" id="resultRestart" type="button">再飞一次</button>
              <button class="btn btn-soft" id="resultMenu" type="button">返回机库</button>
            </div>
            <div class="modal-hints">
              <span><kbd data-key-action="restart">R</kbd> 再飞一次</span>
              <span><kbd data-key-action="hangar">ENTER</kbd> 返回机库</span>
              <span><kbd>1–5</kbd> 换任务</span>
            </div>
          </div>
        </div>

        <div class="error-layer is-hidden" id="fatalError">
          <div>
            <h3>页面没能完成起飞</h3>
            <p>请刷新页面。如果问题持续，通常是因为浏览器拦截了本地脚本，而不是游戏文件缺失。</p>
            <code id="fatalErrorDetail">UNKNOWN ERROR</code>
          </div>
        </div>
      </div>
    </div>
  </section>

  <footer class="hintbar" aria-label="操作说明">
    <span class="hint"><kbd>1</kbd>–<kbd>6</kbd> 选任务</span>
    <span class="hint"><kbd data-key-action="climb">W</kbd><kbd data-key-action="dive">S</kbd> 爬升 / 俯冲</span>
    <span class="hint"><kbd data-key-action="left">A</kbd><kbd data-key-action="right">D</kbd> 转向</span>
    <span class="hint"><kbd>MOUSE</kbd> 瞄准 / Alt 放大</span>
    <span class="hint"><kbd>WHEEL</kbd> 油门</span>
    <span class="hint"><kbd data-key-action="throttleUp">1</kbd> 加速</span>
    <span class="hint"><kbd data-key-action="throttleDown">2</kbd> 减速</span>
    <span class="hint"><kbd data-key-action="secondary">SPACE</kbd> 副武器</span>
    <span class="hint"><kbd data-key-action="bomb">右键</kbd> 投弹</span>
    <span class="hint"><kbd data-key-action="afterburner">SHIFT</kbd> 加力</span>
    <span class="hint"><kbd data-key-action="cannon">左键</kbd> 主武器</span>
    <span class="hint role-hint-missile"><kbd data-key-action="missile">F</kbd> 红外弹</span>
    <span class="hint role-hint-flare"><kbd data-key-action="flares">C</kbd> 热诱弹</span>
    <span class="hint"><kbd data-key-action="pause">ESC</kbd> 暂停</span>
    <span class="hint"><kbd data-key-action="mute">M</kbd> 静音</span>
    <span class="spacer"></span>
    <span class="sig"><b>SORTIE-0</b> // BUILD 03 / 3D</span>
  </footer>
</main>

<script>
  window.addEventListener('error', function (event) {
    var box = document.getElementById('fatalError');
    var detail = document.getElementById('fatalErrorDetail');
    if (!box) return;
    box.classList.remove('is-hidden');
    if (detail) detail.textContent = event && event.message ? event.message : 'UNKNOWN ERROR';
  });
</script>
<script src="three.min.js"></script>
<script src="scene3d.js"></script>
<script>
(() => {
'use strict';

const canvas = document.getElementById('game');
const ctx = canvas.getContext('2d', { alpha:true });
ctx.imageSmoothingEnabled = false;

const $id = id => document.getElementById(id);
const ui = {
  menu: $id('menuScreen'),
  hud: $id('gameHud'),
  pause: $id('pauseScreen'),
  result: $id('resultScreen'),
  tutorialScreen: $id('tutorialScreen'),
  tutorialToggle: $id('tutorialToggle'),
  tutorialClose: $id('tutorialClose'),
  tutorialCloseX: $id('tutorialCloseX'),
  pauseTutorial: $id('pauseTutorial'),
  mobileControls: $id('mobileControls'),
  mobileStick: $id('mobileStick'),
  mobileKnob: $id('mobileKnob'),
  fatal: $id('fatalError'),
  soundToggle: $id('soundToggle'),
  soundLabel: $id('soundLabel'),
  hudModeIndex: $id('hudModeIndex'),
  hudModeCode: $id('hudModeCode'),
  hudObjective: $id('hudObjective'),
  hudProgressText: $id('hudProgressText'),
  hudTime: $id('hudTime'),
  hudScore: $id('hudScore'),
  hudProgressFill: $id('hudProgressFill'),
  hudAlert: $id('hudAlert'),
  hudAlertTitle: $id('hudAlertTitle'),
  hudAlertSub: $id('hudAlertSub'),
  hudToast: $id('hudToast'),
  hudToastTitle: $id('hudToastTitle'),
  hudToastSub: $id('hudToastSub'),
  radarCanvas: $id('radarCanvas'),
  radarContacts: $id('radarContacts'),
  radarRangeLabel: $id('radarRangeLabel'),
  hudLock: $id('hudLock'),
  hudLockTitle: $id('hudLockTitle'),
  hudLockKey: $id('hudLockKey'),
  hudLockInfo: $id('hudLockInfo'),
  missileKeyLabel: $id('missileKeyLabel'),
  hudSpeed: $id('hudSpeed'),
  hudAlt: $id('hudAlt'),
  hudAltBig: $id('hudAltBig'),
  hudMobileSpeed: $id('hudMobileSpeed'),
  hudMobileTemp: $id('hudMobileTemp'),
  hudMobileGun: $id('hudMobileGun'),
  hudMobileMissile: $id('hudMobileMissile'),
  hudMobileFlare: $id('hudMobileFlare'),
  hudTemp: $id('hudTemp'),
  hudTempMini: $id('hudTempMini'),
  hudThrottle: $id('hudThrottle'),
  hudVs: $id('hudVs'),
  hudEngine: $id('hudEngine'),
  hudEnergyState: $id('hudEnergyState'),
  hudPotBar: $id('hudPotBar'),
  hudPotValue: $id('hudPotValue'),
  hudKinBar: $id('hudKinBar'),
  hudKinValue: $id('hudKinValue'),
  hudTrade: $id('hudTrade'),
  hudEnergyTotal: $id('hudEnergyTotal'),
  hudGun: $id('hudGun'),
  hudGunLabel: $id('hudGunLabel'),
  hudIr: $id('hudIr'),
  hudIrLabel: $id('hudIrLabel'),
  hudFlare: $id('hudFlare'),
  hudFlareLabel: $id('hudFlareLabel'),
  hudHpBar: $id('hudHpBar'),
  hudHp: $id('hudHp'),
  hudTempBar: $id('hudTempBar'),
  hudTempPct: $id('hudTempPct'),
  hudModules: $id('hudModules'),
  moduleCanvas: $id('moduleCanvas'),
  hudModuleState: $id('hudModuleState'),
  debugPanel: $id('debugPanel'),
  debugFps: $id('debugFps'),
  debugBody: $id('debugBody'),
  gameStage: $id('gameStage'),
  stageSizeToggle: $id('stageSizeToggle'),
  stageSizeLabel: $id('stageSizeLabel'),
  fullscreenToggle: $id('fullscreenToggle'),
  fullscreenLabel: $id('fullscreenLabel'),
  planeScreen: $id('planeScreen'),
  planeBack: $id('planeBack'),
  planeMissionName: $id('planeMissionName'),
  planeMissionCodeLabel: $id('planeMissionCodeLabel'),
  mapTabs: $id('mapTabs'),
  researchToggle: $id('researchToggle'),
  menuHangar: $id('menuHangar'),
  profileScreen: $id('profileScreen'),
  profileGrid: $id('profileGrid'),
  profilePoints: $id('profilePoints'),
  storyScreen: $id('storyScreen'),
  cineCanvas: $id('cineCanvas'),
  cineCountry: $id('cineCountry'),
  cineEmblem: $id('cineEmblem'),
  cineLine: $id('cineLine'),
  cineDebt: $id('cineDebt'),
  cineSigh: $id('cineSigh'),
  cineStarterName: $id('cineStarterName'),
  cineStarterIcon: $id('cineStarterIcon'),
  cineLaunchIcon: $id('cineLaunchIcon'),
  storySkip: $id('storySkip'),
  cineProgressBar: $id('cineProgressBar'),
  achievementStack: $id('achievementStack'),
  saveWorldToggle: $id('saveWorldToggle'),
  worldScreen: $id('worldScreen'),
  worldNew: $id('worldNew'),
  worldList: $id('worldList'),
  worldClose: $id('worldClose'),
  worldCloseX: $id('worldCloseX'),
  resetOrigin: $id('resetOrigin'),
  resetConfirmScreen: $id('resetConfirmScreen'),
  resetCancel: $id('resetCancel'),
  resetConfirm: $id('resetConfirm'),
  researchScreen: $id('researchScreen'),
  researchBack: $id('researchBack'),
  researchPoints: $id('researchPoints'),
  researchNationTabs: $id('researchNationTabs'),
  researchTargetBanner: $id('researchTargetBanner'),
  researchTree: $id('researchTree'),
  yearGateInfo: $id('yearGateInfo'),
  allUnlockToggle: $id('allUnlockToggle'),
  researchDetail: $id('researchDetail'),
  researchDetailClose: $id('researchDetailClose'),
  researchDetailBody: $id('researchDetailBody'),
  modelStrip: $id('modelStrip'),
  modelCount: $id('modelCount'),
  planePreview: $id('planePreview'),
  previewCaption: $id('previewCaption'),
  planeEraLabel: $id('planeEraLabel'),
  planeNationEmblem: $id('planeNationEmblem'),
  planeName: $id('planeName'),
  planeDesc: $id('planeDesc'),
  planeThumbMark: $id('planeThumbMark'),
  planeStatSpeed: $id('planeStatSpeed'),
  planeStatSpeedNum: $id('planeStatSpeedNum'),
  planeStatTurn: $id('planeStatTurn'),
  planeStatTurnNum: $id('planeStatTurnNum'),
  planeStatGun: $id('planeStatGun'),
  planeStatGunNum: $id('planeStatGunNum'),
  planeStatArmor: $id('planeStatArmor'),
  planeStatArmorNum: $id('planeStatArmorNum'),
  planeGun: $id('planeGun'),
  planeGunLabel: $id('planeGunLabel'),
  planeMissiles: $id('planeMissiles'),
  planeMissilesLabel: $id('planeMissilesLabel'),
  planeFlares: $id('planeFlares'),
  planeFlaresLabel: $id('planeFlaresLabel'),
  planeMatchInfo: $id('planeMatchInfo'),
  planeLaunch: $id('planeLaunch'),
  scene3d: $id('scene3d'),
  resultTitle: $id('resultTitle'),
  resultSub: $id('resultSub'),
  resultSeal: $id('resultSeal'),
  resultScore: $id('resultScore'),
  resultKills: $id('resultKills'),
  resultTime: $id('resultTime'),
  resultAccuracy: $id('resultAccuracy'),
  pauseResume: $id('pauseResume'),
  pauseRestart: $id('pauseRestart'),
  pauseKeybinds: $id('pauseKeybinds'),
  pauseMenu: $id('pauseMenu'),
  keybindToggle: $id('keybindToggle'),
  keybindScreen: $id('keybindScreen'),
  keybindRows: $id('keybindRows'),
  mouseSensSlider: $id('mouseSensSlider'),
  mouseSensValue: $id('mouseSensValue'),
  zoomSensSlider: $id('zoomSensSlider'),
  zoomSensValue: $id('zoomSensValue'),
  sensitivityReset: $id('sensitivityReset'),
  keybindReset: $id('keybindReset'),
  keybindClose: $id('keybindClose'),
  resultRestart: $id('resultRestart'),
  resultMenu: $id('resultMenu')
};
const radarCtx = ui.radarCanvas ? ui.radarCanvas.getContext('2d') : null;
if (radarCtx) radarCtx.imageSmoothingEnabled = false;
const moduleCtx = ui.moduleCanvas ? ui.moduleCanvas.getContext('2d') : null;
let debugPanelVisible = false;
let debugFpsValue = 60;
let debugFpsFrames = 0;
let debugFpsTime = 0;
let debugUiTime = 0;
const debugErrors = [];
function pushDebugError(message) {
  const text = String(message || '').split('\n')[0].slice(0, 180);
  if (!text) return;
  debugErrors.push(text);
  if (debugErrors.length > 8) debugErrors.shift();
}
window.addEventListener('error', e => pushDebugError(e.message || 'window error'));
window.addEventListener('unhandledrejection', e => pushDebugError(e.reason && e.reason.message ? e.reason.message : e.reason));
const originalConsoleError = console.error.bind(console);
console.error = (...args) => {
  pushDebugError(args.map(x => x && x.message ? x.message : x).join(' '));
  originalConsoleError(...args);
};
window.__AC_DEBUG_ERRORS__ = () => debugErrors.slice();
function toggleDebugPanel() {
  debugPanelVisible = !debugPanelVisible;
  if (ui.debugPanel) ui.debugPanel.classList.toggle('is-hidden', !debugPanelVisible);
  if (debugPanelVisible) {
    debugFpsFrames = 0;
    debugFpsTime = 0;
    updateDebugPanel(0.016, true);
  }
}
function updateDebugPanel(dt = 0, force = false) {
  if (!debugPanelVisible || !ui.debugBody) return;
  debugFpsFrames++;
  debugFpsTime += dt;
  if (debugFpsTime >= 0.25 || force) {
    debugFpsValue = debugFpsTime > 0 ? debugFpsFrames / debugFpsTime : 60;
    debugFpsFrames = 0;
    debugFpsTime = 0;
    if (ui.debugFps) ui.debugFps.textContent = `${debugFpsValue.toFixed(0)} FPS`;
    const lines = [];
    lines.push(`STATE ${appState}`);
    if (game) {
      const p = game.player;
      lines.push(`MODE  ${game.mode}   TIME ${game.time.toFixed(1)}s`);
      lines.push(`PLANE ${p.planeName || '?'}  ROLE ${p.roleClass || '-'}  HP ${Math.round(p.hp)}/${p.maxHp}`);
      lines.push(`POS   x${p.x.toFixed(0)} y${p.y.toFixed(0)} alt${p.alt.toFixed(0)}  hdg${p.heading.toFixed(2)}`);
      lines.push(`SPD   ${p.speed.toFixed(0)}  THR ${Math.round((p.throttle ?? 1) * 100)}%/${Math.round((p.throttleSpool ?? 1) * 100)}%  AB ${p.ab ? 'ON' : 'off'}`);
      lines.push(`REPAIR ${p.repairActive ? `ON ${p.repairTime.toFixed(1)}s` : 'off'}  COOLDOWN ${(p.repairCooldown || 0).toFixed(1)}s`);
      lines.push(`TURRET ${p.turretActive ? 'ON' : 'off'}  LOCK ${game.lockTarget ? `${game.lockTarget.id} ${Math.round(game.lockRange)}u` : 'none'}`);
      const mods = p.modules ? Object.entries(p.modules).map(([k,m]) => `${k.slice(0,3)}:${Math.round(m.hp)}/${m.max}${m.destroyed ? '×' : ''}`).join(' ') : '';
      lines.push(`MOD   ${mods}`);
      lines.push(`LIVE  enemies ${game.enemies.filter(e => !e.dead).length} ground ${game.ground.filter(g => !g.dead).length} bullets ${game.bullets.length} missiles ${game.missiles.length} bombs ${(game.bombs || []).length}`);
      lines.push(`INPUT ${game.lastInput || '-'}  MOUSE ${mouseFlight.x.toFixed(2)},${mouseFlight.y.toFixed(2)}  SENS ${mouseSensitivity.toFixed(2)}/${zoomSensitivity.toFixed(2)}`);
    } else {
      lines.push(`SETTINGS SENS ${mouseSensitivity.toFixed(2)}/${zoomSensitivity.toFixed(2)}  FULLSCREEN ${document.fullscreenElement ? 'ON' : 'off'}`);
    }
    lines.push(`ERR   ${debugErrors.length}`);
    for (const err of debugErrors) lines.push(`  ! ${err}`);
    ui.debugBody.textContent = lines.join('\n');
    if (ui.debugBody) ui.debugBody.classList.toggle('err', debugErrors.length > 0);
    debugUiTime = 0;
  }
}
let lastDomToastSeq = 0;
let domHudTimer = 0;
let lastScreenKey = '';
let Scene3D = null;
function setPlanePreviewAircraft(plane) {
  if (Scene3D) Scene3D.setPreviewAircraft(plane);
}

const VW = 480;
const VH = 270;
const HUD_Y = 216;
const DEFAULT_WORLD_SIZE = 4000;
const BVR_WORLD_SIZE = 16000; // 40 km across at 400 world units per km
let WORLD_W = DEFAULT_WORLD_SIZE;
let WORLD_H = DEFAULT_WORLD_SIZE;
const TAU = Math.PI * 2;
const SPEED_SCALE = 0.23;
const KM_TO_WORLD = 400;
const REPAIR_TIME = 5;
const REPAIR_SAFE_DELAY = 1.6;
const REPAIR_COOLDOWN = 30;
const REPAIR_NEARBY_RANGE = KM_TO_WORLD;
const REPAIR_LOCK_RANGE = 1120;
const REPAIR_LOCK_CONE = 0.46;
const DEBUG = new URLSearchParams(location.search).get('debug') === '1';
const IS_TOUCH = (navigator.maxTouchPoints > 0 && matchMedia('(pointer: coarse)').matches) ||
  /Android|iPhone|iPad|iPod|Mobile/i.test(navigator.userAgent || '');
if (IS_TOUCH) document.body.classList.add('is-touch');
function updateOrientation() {
  document.body.classList.toggle('is-portrait', window.innerHeight > window.innerWidth);
}
updateOrientation();
window.addEventListener('resize', updateOrientation);
window.addEventListener('orientationchange', () => setTimeout(updateOrientation, 120));

const clamp = (v, a, b) => v < a ? a : (v > b ? b : v);
const lerp = (a, b, t) => a + (b - a) * t;
const dist = (ax, ay, bx, by) => Math.hypot(bx - ax, by - ay);
const len2 = (ax, ay, bx, by) => {
  const dx = bx - ax, dy = by - ay;
  return dx * dx + dy * dy;
};
function segmentHitsCircle(x1, y1, x2, y2, cx, cy, r) {
  const dx = x2 - x1, dy = y2 - y1;
  const l2 = dx * dx + dy * dy;
  if (l2 < 0.0001) return len2(x1, y1, cx, cy) <= r * r;
  let t = ((cx - x1) * dx + (cy - y1) * dy) / l2;
  t = clamp(t, 0, 1);
  return len2(x1 + dx * t, y1 + dy * t, cx, cy) <= r * r;
}
const rand = (a = 0, b = 1) => a + Math.random() * (b - a);
const pick = arr => arr[(Math.random() * arr.length) | 0];
const wrapAngle = a => {
  while (a > Math.PI) a -= TAU;
  while (a < -Math.PI) a += TAU;
  return a;
};
const angleDiff = (a, b) => wrapAngle(b - a);
const turnToward = (cur, target, maxStep) => cur + clamp(angleDiff(cur, target), -maxStep, maxStep);
const pad = (n, w = 2) => String(Math.max(0, Math.round(n))).padStart(w, '0');
const fmtTime = s => `${pad(Math.floor(s / 60), 2)}:${pad(Math.floor(s % 60), 2)}`;
const fmtAlt = a => `${a >= 10000 ? (a / 1000).toFixed(1) + 'K' : Math.round(a / 100) * 100 + 'FT'}`;
const signedK = v => `${v >= 0 ? '+' : '-'}${Math.abs(v / 1000).toFixed(1)}K`;

function mulberry32(a) {
  return function() {
    a |= 0;
    a = (a + 0x6D2B79F5) | 0;
    let t = Math.imul(a ^ (a >>> 15), 1 | a);
    t = (t + Math.imul(t ^ (t >>> 7), 61 | t)) ^ t;
    return ((t ^ (t >>> 14)) >>> 0) / 4294967296;
  };
}
function hash2(x, y, seed = 0) {
  let h = Math.imul(x | 0, 374761393) + Math.imul(y | 0, 668265263) + Math.imul(seed | 0, 1442695041);
  h = Math.imul(h ^ (h >>> 13), 1274126177);
  return ((h ^ (h >>> 16)) >>> 0) / 4294967296;
}

/* ------------------------------------------------------------------ */
/* 5x7 cockpit font                                                    */
/* ------------------------------------------------------------------ */
const GLYPH_SRC = {
  A:'01110/10001/10001/11111/10001/10001/10001',
  B:'11110/10001/10001/11110/10001/10001/11110',
  C:'01111/10000/10000/10000/10000/10000/01111',
  D:'11110/10001/10001/10001/10001/10001/11110',
  E:'11111/10000/10000/11110/10000/10000/11111',
  F:'11111/10000/10000/11110/10000/10000/10000',
  G:'01111/10000/10000/10111/10001/10001/01111',
  H:'10001/10001/10001/11111/10001/10001/10001',
  I:'11111/00100/00100/00100/00100/00100/11111',
  J:'00111/00010/00010/00010/00010/10010/01100',
  K:'10001/10010/10100/11000/10100/10010/10001',
  L:'10000/10000/10000/10000/10000/10000/11111',
  M:'10001/11011/10101/10101/10001/10001/10001',
  N:'10001/11001/10101/10011/10001/10001/10001',
  O:'01110/10001/10001/10001/10001/10001/01110',
  P:'11110/10001/10001/11110/10000/10000/10000',
  Q:'01110/10001/10001/10001/10101/10010/01101',
  R:'11110/10001/10001/11110/10100/10010/10001',
  S:'01111/10000/10000/01110/00001/00001/11110',
  T:'11111/00100/00100/00100/00100/00100/00100',
  U:'10001/10001/10001/10001/10001/10001/01110',
  V:'10001/10001/10001/10001/10001/01010/00100',
  W:'10001/10001/10001/10101/10101/10101/01010',
  X:'10001/10001/01010/00100/01010/10001/10001',
  Y:'10001/10001/01010/00100/00100/00100/00100',
  Z:'11111/00001/00010/00100/01000/10000/11111',
  '0':'01110/10001/10011/10101/11001/10001/01110',
  '1':'00100/01100/00100/00100/00100/00100/01110',
  '2':'01110/10001/00001/00110/01000/10000/11111',
  '3':'11110/00001/00001/01110/00001/00001/11110',
  '4':'00010/00110/01010/10010/11111/00010/00010',
  '5':'11111/10000/11110/00001/00001/10001/01110',
  '6':'00110/01000/10000/11110/10001/10001/01110',
  '7':'11111/00001/00010/00100/01000/01000/01000',
  '8':'01110/10001/10001/01110/10001/10001/01110',
  '9':'01110/10001/10001/01111/00001/00010/01100',
  ' ':'00000/00000/00000/00000/00000/00000/00000',
  ':':'00000/00100/00100/00000/00100/00100/00000',
  '.':'00000/00000/00000/00000/00000/00100/00100',
  ',':'00000/00000/00000/00000/00100/00100/01000',
  '-':'00000/00000/00000/11111/00000/00000/00000',
  '+':'00000/00100/00100/11111/00100/00100/00000',
  '/':'00001/00010/00100/00100/01000/10000/10000',
  '%':'11001/11010/00100/00100/01000/01011/10011',
  '!':'00100/00100/00100/00100/00100/00000/00100',
  '?':'01110/10001/00001/00010/00100/00000/00100',
  '>':'01000/00100/00010/00001/00010/00100/01000',
  '<':'00010/00100/01000/10000/01000/00100/00010',
  '[':'01110/01000/01000/01000/01000/01000/01110',
  ']':'01110/00010/00010/00010/00010/00010/01110',
  '=':'00000/00000/11111/00000/11111/00000/00000',
  '*':'00000/10101/01110/11111/01110/10101/00000',
  "'":'00100/00100/00000/00000/00000/00000/00000'
};
const GLYPH = {};
for (const k in GLYPH_SRC) GLYPH[k] = GLYPH_SRC[k].split('/');

function pxText(str, x, y, color, scale = 1, align = 'left', shadow = null) {
  str = String(str).toUpperCase();
  const adv = 6 * scale;
  const width = str.length * adv - scale;
  if (align === 'center') x = Math.round(x - width / 2);
  else if (align === 'right') x = Math.round(x - width);
  else x = Math.round(x);
  y = Math.round(y);
  const paint = (col, ox, oy) => {
    ctx.fillStyle = col;
    let cx = ox;
    for (let i = 0; i < str.length; i++) {
      const g = GLYPH[str[i]] || GLYPH['?'];
      for (let ry = 0; ry < 7; ry++) {
        const row = g[ry];
        for (let rx = 0; rx < 5; rx++) {
          if (row[rx] === '1') ctx.fillRect(cx + rx * scale, oy + ry * scale, scale, scale);
        }
      }
      cx += adv;
    }
  };
  if (shadow) paint(shadow, x + scale, y + scale);
  paint(color, x, y);
  return width;
}

function cjkText(str, x, y, size, color, align = 'left', weight = '') {
  ctx.save();
  ctx.font = `${weight ? weight + ' ' : ''}${size}px "Microsoft YaHei UI","Microsoft YaHei","PingFang SC","Noto Sans SC",sans-serif`;
  ctx.fillStyle = color;
  ctx.textAlign = align;
  ctx.textBaseline = 'top';
  ctx.fillText(str, Math.round(x), Math.round(y));
  ctx.restore();
}

function panel(x, y, w, h, fill = 'rgba(3,12,12,0.74)', border = 'rgba(111,170,151,0.28)') {
  ctx.fillStyle = fill;
  ctx.fillRect(x, y, w, h);
  if (border) {
    ctx.fillStyle = border;
    ctx.fillRect(x, y, w, 1);
    ctx.fillRect(x, y + h - 1, w, 1);
    ctx.fillRect(x, y, 1, h);
    ctx.fillRect(x + w - 1, y, 1, h);
  }
}

function hline(x, y, w, color) {
  ctx.fillStyle = color;
  ctx.fillRect(Math.round(x), Math.round(y), Math.round(w), 1);
}

/* ------------------------------------------------------------------ */
/* Audio                                                               */
/* ------------------------------------------------------------------ */
const Sound = {
  ac:null, master:null, noiseBuf:null, engineOsc:null, engineGain:null, engineFilter:null,
  muted:false, engineOn:false, lastGun:0,
  musicBus:null, musicTimer:null, musicStep:0,
  init() {
    if (this.ac) {
      if (this.ac.state === 'suspended') this.ac.resume().catch(() => {});
      return;
    }
    try {
      const AC = window.AudioContext || window.webkitAudioContext;
      if (!AC) return;
      const ac = new AC();
      this.ac = ac;
      const master = ac.createGain();
      master.gain.value = this.muted ? 0 : 0.55;
      master.connect(ac.destination);
      this.master = master;
      const len = Math.floor(ac.sampleRate * 0.5);
      const buf = ac.createBuffer(1, len, ac.sampleRate);
      const d = buf.getChannelData(0);
      for (let i = 0; i < len; i++) d[i] = Math.random() * 2 - 1;
      this.noiseBuf = buf;

      const osc = ac.createOscillator();
      osc.type = 'sawtooth';
      osc.frequency.value = 58;
      const filter = ac.createBiquadFilter();
      filter.type = 'lowpass';
      filter.frequency.value = 220;
      filter.Q.value = 0.7;
      const eg = ac.createGain();
      eg.gain.value = 0;
      osc.connect(filter);
      filter.connect(eg);
      eg.connect(master);
      osc.start();
      this.engineOsc = osc;
      this.engineGain = eg;
      this.engineFilter = filter;
      const musicBus = ac.createGain();
      musicBus.gain.value = 0.26;
      musicBus.connect(master);
      this.musicBus = musicBus;
      this.startMusic();
      if (ac.state === 'suspended') ac.resume().catch(() => {});
    } catch (e) {
      this.ac = null;
    }
  },
  startMusic() {
    if (!this.ac || !this.musicBus || this.musicTimer) return;
    const chords = [
      [110.00, 164.81, 220.00],
      [98.00, 146.83, 196.00],
      [123.47, 185.00, 246.94],
      [82.41, 123.47, 164.81]
    ];
    const pad = (freq, dur, gain) => {
      try {
        const ac = this.ac;
        const t = ac.currentTime + 0.02;
        for (const [type, mul, gmul] of [['sine', 1, 1], ['triangle', 2, 0.42]]) {
          const o = ac.createOscillator();
          const g = ac.createGain();
          o.type = type;
          o.frequency.value = freq * mul;
          g.gain.setValueAtTime(0.0001, t);
          g.gain.exponentialRampToValueAtTime(gain * gmul, t + 0.55);
          g.gain.exponentialRampToValueAtTime(0.0001, t + dur);
          o.connect(g);
          g.connect(this.musicBus);
          o.start(t);
          o.stop(t + dur + 0.05);
        }
      } catch (e) {}
    };
    const play = () => {
      if (!this.ac || this.muted) return;
      const notes = chords[this.musicStep % chords.length];
      pad(notes[0] * 0.5, 2.35, 0.022);
      pad(notes[1] * 0.5, 2.35, 0.012);
      pad(notes[2] * 0.5, 2.35, 0.007);
      this.musicStep++;
    };
    play();
    this.musicTimer = setInterval(play, 2300);
  },
  setMuted(m) {
    this.muted = m;
    if (this.master) this.master.gain.setTargetAtTime(m ? 0 : 0.55, this.ac.currentTime, 0.03);
  },
  tone(freq, dur, type = 'square', gain = 0.03, slide = 0) {
    if (!this.ac || this.muted) return;
    try {
      const ac = this.ac;
      const t = ac.currentTime;
      const o = ac.createOscillator();
      const g = ac.createGain();
      o.type = type;
      o.frequency.setValueAtTime(freq, t);
      if (slide) o.frequency.exponentialRampToValueAtTime(Math.max(20, freq + slide), t + dur);
      g.gain.setValueAtTime(gain, t);
      g.gain.exponentialRampToValueAtTime(0.0001, t + dur);
      o.connect(g); g.connect(this.master);
      o.start(t); o.stop(t + dur + 0.02);
    } catch (e) {}
  },
  noise(dur = 0.1, gain = 0.05, freq = 1400, q = 0.8, sweep = 0) {
    if (!this.ac || this.muted || !this.noiseBuf) return;
    try {
      const ac = this.ac;
      const t = ac.currentTime;
      const src = ac.createBufferSource();
      src.buffer = this.noiseBuf;
      const f = ac.createBiquadFilter();
      f.type = 'bandpass';
      f.frequency.setValueAtTime(freq, t);
      f.Q.value = q;
      if (sweep) f.frequency.exponentialRampToValueAtTime(Math.max(40, sweep), t + dur);
      const g = ac.createGain();
      g.gain.setValueAtTime(gain, t);
      g.gain.exponentialRampToValueAtTime(0.0001, t + dur);
      src.connect(f); f.connect(g); g.connect(this.master);
      src.start(t); src.stop(t + dur + 0.02);
    } catch (e) {}
  },
  gun(player = true) {
    if (!this.ac || this.muted) return;
    this.noise(0.035, player ? 0.035 : 0.018, player ? 1900 : 1200, 0.9, 650);
    this.tone(player ? 120 : 90, 0.03, 'square', player ? 0.012 : 0.006, -60);
  },
  explosion(big = false) {
    if (!this.ac || this.muted) return;
    this.noise(big ? 0.62 : 0.28, big ? 0.14 : 0.06, big ? 260 : 380, 0.6, 55);
    this.tone(big ? 52 : 75, big ? 0.45 : 0.18, 'sine', big ? 0.08 : 0.035, -28);
  },
  missile() {
    if (!this.ac || this.muted) return;
    this.noise(0.42, 0.06, 500, 0.7, 160);
    this.tone(110, 0.28, 'sawtooth', 0.016, 55);
  },
  flare() {
    if (!this.ac || this.muted) return;
    this.noise(0.16, 0.05, 2600, 1.2, 500);
    this.tone(680, 0.05, 'triangle', 0.016, -260);
  },
  hit() {
    this.tone(145, 0.08, 'square', 0.025, -70);
  },
  deny() {
    this.tone(180, 0.06, 'square', 0.025, -30);
    setTimeout(() => this.tone(140, 0.08, 'square', 0.022, -30), 85);
  },
  select() {
    this.tone(420, 0.06, 'square', 0.02, 120);
    setTimeout(() => this.tone(640, 0.09, 'square', 0.018, 80), 60);
  },
  lock() {
    this.tone(880, 0.06, 'sine', 0.018, 90);
    setTimeout(() => this.tone(1240, 0.08, 'sine', 0.014, 20), 75);
  },
  moduleBreak() {
    this.noise(0.18, 0.035, 900, 0.8, 220);
    this.tone(120, 0.22, 'sawtooth', 0.025, -55);
  },
  warn(kind = 'missile') {
    if (!this.ac || this.muted) return;
    if (kind === 'missile') {
      this.tone(1040, 0.075, 'square', 0.024, -150);
      setTimeout(() => this.tone(820, 0.06, 'square', 0.019, -100), 115);
    } else {
      this.tone(560, 0.08, 'square', 0.018, -60);
    }
  },
  engine(level, ab, on) {
    if (!this.ac || !this.engineGain) return;
    try {
      const now = this.ac.currentTime;
      const target = on ? (0.014 + level * 0.017 + (ab ? 0.018 : 0)) : 0;
      this.engineGain.gain.setTargetAtTime(target, now, 0.09);
      this.engineOsc.frequency.setTargetAtTime(48 + level * 58 + (ab ? 18 : 0), now, 0.12);
      if (this.engineFilter) this.engineFilter.frequency.setTargetAtTime(140 + level * 340 + (ab ? 220 : 0), now, 0.12);
      this.engineOn = on;
    } catch (e) {}
  }
};

/* ------------------------------------------------------------------ */
/* Modes, palettes, terrain                                            */
/* ------------------------------------------------------------------ */
const MODE_ORDER = ['dogfight', 'strike', 'sea', 'range', 'free', 'bvr'];
const MODES = {
  dogfight: {
    key:'1', name:'空对空', en:'AIR SUPERIORITY', code:'A2A',
    desc:'击落 4 架敌机 · 抢高度、骗导弹',
    objective:'击落 4 架敌机', objectiveEn:'SPLASH 4 HOSTILE FIGHTERS',
    total:4, initial:2, maxActive:2, theme:'ocean',
    player:{ x:2000, y:2000, heading:0, alt:14000, speed:480, missiles:6, flares:10, cannon:600, hp:100 },
    tips:[
      { at:3.0, title:'先抢高度', sub:'SHIFT 加力烧引擎，速度也会帮你冷却', color:'#a4f0cb' },
      { at:9.0, title:'导弹警告', sub:'红色警告亮起时按 C 投放热诱弹', color:'#ff8c7d' }
    ]
  },
  strike: {
    key:'2', name:'空对地', en:'AIR-TO-GROUND', code:'A2G',
    desc:'摧毁 4 个防空阵地 · 低空扫射',
    objective:'摧毁 9 个地面防空单位', objectiveEn:'DESTROY 9 AIR-DEFENSE VEHICLES',
    total:9, initial:9, maxActive:9, theme:'desert',
    player:{ x:2000, y:2000, heading:0, alt:9000, speed:430, missiles:7, flares:8, cannon:700, hp:100 },
    tips:[
      { at:3.0, title:'低空进入', sub:'降到 6000 FT 以下，机炮才能扫射地面载具', color:'#ffd783' },
      { at:10.0, title:'防空火力', sub:'SAM 会从地面追你，俯冲或热诱弹都能脱锁', color:'#ff8c7d' }
    ]
  },
  sea: {
    key:'3', name:'空对海', en:'ANTI-SHIP STRIKE', code:'A2S',
    desc:'击沉 3 艘敌舰 · 低空掠海',
    objective:'击沉 3 艘敌方舰艇', objectiveEn:'SINK 3 HOSTILE SHIPS',
    total:3, initial:3, maxActive:3, theme:'ocean',
    player:{ x:2000, y:2000, heading:0, alt:12000, speed:470, missiles:8, flares:9, cannon:720, hp:100 },
    tips:[
      { at:3.0, title:'掠海突击', sub:'敌舰防空会同时开火，压低高度或用热诱弹脱锁', color:'#ffd783' },
      { at:9.0, title:'红外锁定', sub:'舰船也是热源。机头指向目标，出现锁定后按 F', color:'#a4f0cb' }
    ]
  },
  range: {
    key:'4', name:'靶场训练', en:'TRAINING RANGE', code:'TRG',
    desc:'击落 8 架训练靶机 · 熟悉能量转换',
    objective:'击落 8 架训练靶机', objectiveEn:'DESTROY 8 TARGET DRONES',
    total:8, initial:4, maxActive:4, theme:'range',
    player:{ x:2000, y:2000, heading:0, alt:12000, speed:440, missiles:6, flares:8, cannon:650, hp:100 },
    tips:[
      { at:3.2, title:'能量机动', sub:'W 爬升换高度，S 俯冲换速度', color:'#a4f0cb' },
      { at:9.0, title:'红外锁定', sub:'机头指向热源，出现 IR LOCK 后按 F', color:'#ffd783' }
    ]
  },
  bvr: {
    key:'6', name:'超视距', en:'BVR INTERCEPT', code:'BVR',
    desc:'现代机专属 · 超视距导弹 · 2 KM 内机炮 · 3 架敌机 · 40 KM 多普勒雷达',
    objective:'击落 3 架现代敌机 · 2 KM 内可机炮', objectiveEn:'SPLASH 3 MODERN FIGHTERS / BVR + 2 KM GUN',
    total:3, initial:3, maxActive:3, theme:'ocean',
    player:{ x:8000, y:8000, heading:0, alt:18000, speed:600, missiles:8, flares:8, cannon:760, hp:100 },
    tips:[
      { at:2.8, title:'多普勒雷达', sub:'大空域搜索 · 鼠标指向目标框锁定', color:'#9fe3ff' },
      { at:8.0, title:'超视距导弹', sub:'F 发射远程雷达弹 · 2 KM 内双方解锁机炮', color:'#ffd783' }
    ]
  },
  free: {
    key:'5', name:'自由飞行', en:'FREE FLIGHT', code:'FREE',
    desc:'无威胁雪原巡航 · 随便飞',
    objective:'自由飞行 · 无战斗目标', objectiveEn:'UNRESTRICTED PATROL / NO THREAT',
    total:0, initial:0, maxActive:0, theme:'snow',
    player:{ x:2000, y:2000, heading:0, alt:16000, speed:460, missiles:6, flares:8, cannon:650, hp:100 },
    tips:[
      { at:2.8, title:'自由飞行', sub:'没有敌人。试试低空掠过雪原和冰河', color:'#b9e5ff' },
      { at:9.0, title:'能量机动', sub:'速度、高度和温度，三者随时都在换算', color:'#a4f0cb' }
    ]
  }
};

const MAP_DEFS = {
  plains: { key:'plains', label:'平原', en:'PLAINS', theme:'plains', desc:'开阔农田和低矮树线' },
  jungle: { key:'jungle', label:'丛林', en:'JUNGLE', theme:'jungle', desc:'密林、河流和低矮树冠' },
  city: { key:'city', label:'城市', en:'CITY', theme:'city', desc:'城区高楼和道路网' },
  mountain: { key:'mountain', label:'山脉', en:'MOUNTAINS', theme:'mountain', desc:'高峰会挡住低飞航线' },
  desert: { key:'desert', label:'沙漠', en:'DESERT', theme:'desert', desc:'开阔荒漠和防空阵地' },
  ocean: { key:'ocean', label:'海洋', en:'OCEAN', theme:'ocean', desc:'岛链和开阔海面' },
  snow: { key:'snow', label:'雪原', en:'SNOWFIELD', theme:'snow', desc:'冰河与雪地' },
  range: { key:'range', label:'靶场', en:'RANGE', theme:'range', desc:'训练农田和跑道' },
  bvr: { key:'bvr', label:'超视距战区', en:'BVR SECTOR', theme:'ocean', desc:'40 km 超大空域 · 3 架现代敌机分散部署' }
};
const MAP_OPTIONS = {
  dogfight:['plains','jungle','city','mountain','ocean','snow','desert'],
  strike:['desert','plains','jungle','city','mountain'],
  sea:['ocean'],
  range:['range'],
  free:['plains','jungle','city','mountain','snow','ocean','desert'],
  bvr:['bvr']
};
const DEFAULT_MAP_BY_MODE = { dogfight:'ocean', strike:'desert', sea:'ocean', range:'range', free:'snow', bvr:'bvr' };
let selectedMapKey = 'ocean';

const ERAS = {
  ww2: {
    key:'ww2', index:1, label:'二战', en:'WORLD WAR II', code:'WWII',
    years:'1939—1945', title:'螺旋桨战斗机', model:'prop',
    color:'#b1875b', soft:'#f6eee2',
    desc:'速度不是全部。咬住对手的六点方向，用更小的转弯半径结束战斗。',
    speed:0.82, turn:1.22, armor:0.9, firepower:1.18,
    hp:92, cannon:660, missiles:6, flares:4,
    display:{ speed:64, turn:94, gun:82, armor:72 },
    radarColor:'#c8a06d'
  },
  cold: {
    key:'cold', index:2, label:'冷战', en:'COLD WAR', code:'COLD',
    years:'1947—1991', title:'早期喷气战斗机', model:'jet',
    color:'#6a9db6', soft:'#eaf2f6',
    desc:'后掠翼和第一代红外弹的舞台。速度更快，开火窗口却更短。',
    speed:1.0, turn:1.06, armor:1.0, firepower:1.02,
    hp:100, cannon:680, missiles:7, flares:6,
    display:{ speed:78, turn:78, gun:76, armor:82 },
    radarColor:'#7faabd'
  },
  modern: {
    key:'modern', index:3, label:'现代', en:'MODERN ERA', code:'MODERN',
    years:'1991—NOW', title:'多用途战斗机', model:'modern',
    color:'#6eaa9f', soft:'#e9f4f0',
    desc:'能量机动的黄金时代。速度、升限和红外弹都在你这边，对手也一样。',
    speed:1.18, turn:0.96, armor:1.08, firepower:1.12,
    hp:108, cannon:720, missiles:8, flares:8,
    display:{ speed:94, turn:66, gun:86, armor:92 },
    radarColor:'#7fc0b3'
  }
};
const NATION_STYLES = {
  '美国': { code:'USAF', name:'美国空军', bg:'#f8f4eb', ring:'#c8bca9', accent:'#9aa6a3', fg:'#5f6862' },
  '苏联': { code:'VVS', name:'苏联空军', bg:'#f9f3e9', ring:'#cbbca7', accent:'#b18f84', fg:'#6a5d54' },
  '俄罗斯': { code:'VKS', name:'俄罗斯空天军', bg:'#f8f4eb', ring:'#c7baa5', accent:'#96a398', fg:'#59655d' },
  '德国': { code:'LW', name:'德国空军', bg:'#f9f5ed', ring:'#cabaa3', accent:'#ae9c81', fg:'#615c51' },
  '英国': { code:'RAF', name:'英国皇家空军', bg:'#f8f4ec', ring:'#c7bba9', accent:'#96a0a2', fg:'#59645f' },
  '日本': { code:'IJN', name:'日本海军航空队', bg:'#f9f4eb', ring:'#cbbaa6', accent:'#b4978e', fg:'#6b5b55' },
  '中国': { code:'PLAAF', name:'中国空军', bg:'#f9f3e8', ring:'#cdbb9b', accent:'#b49a78', fg:'#6a5a4a' },
  '法国': { code:'AAE', name:'法国空天军', bg:'#f8f4ec', ring:'#c7baa7', accent:'#96a0a4', fg:'#59645e' }
};
function nationStyle(nation) {
  return NATION_STYLES[nation] || { code:'AIR', name:nation || '空军', bg:'#4f6f6b', ring:'#e4eee9', accent:'#b7d8cd', fg:'#ffffff' };
}
function nationEmblemHTML(nation, extraClass = '') {
  const s = nationStyle(nation);
  return `<span class="nation-emblem ${extraClass}" title="${s.name}" style="--nat-bg:${s.bg};--nat-ring:${s.ring};--nat-accent:${s.accent};--nat-fg:${s.fg}"><i></i><b>${s.code}</b></span>`;
}

const AIRCRAFT_DATA = [
  {
    key:'spitfire', era:'ww2', name:'喷火式', en:'SUPERMARINE SPITFIRE', code:'SPIT',
    nation:'英国', role:'制空战斗机', year:1938,
    desc:'椭圆翼的空中舞者，转弯细腻，适合贴身缠斗。',
    speed:.87, turn:1.36, armor:.92, firepower:1.06,
    hp:96, cannon:700, missiles:2, flares:2,
    visual:{kind:'propFighter', span:3.65, chord:2.25, tipChord:1.45, sweep:.12, scale:1.22,
      propBlades:4, rounded:true, body:'#b2bfa3', wing:'#6f8c6f', accent:'#d6b45e', dark:'#45564a'}
  },
  {
    key:'p51', era:'ww2', name:'P-51 野马', en:'P-51 MUSTANG', code:'P-51',
    nation:'美国', role:'远程战斗机', year:1940,
    desc:'高速巡航和长航程，能量打法顺手，滚转轻快。',
    speed:.98, turn:1.12, armor:1.00, firepower:1.14,
    hp:108, cannon:760, missiles:2, flares:2,
    visual:{kind:'propFighter', span:3.55, chord:2.55, tipChord:1.35, sweep:.34, scale:1.22,
      propBlades:4, body:'#d8d9ce', wing:'#adb4ac', accent:'#d7a54d', dark:'#545d5d'}
  },
  {
    key:'bf109', era:'ww2', name:'Bf 109', en:'MESSERSCHMITT BF 109', code:'BF109',
    nation:'德国', role:'制空战斗机', year:1937,
    desc:'爬升和火力凶，速度别耗光，不然转弯会发硬。',
    speed:.91, turn:1.27, armor:.93, firepower:1.22,
    hp:98, cannon:700, missiles:2, flares:2,
    visual:{kind:'propFighter', span:3.2, chord:2.1, tipChord:1.1, sweep:.42, scale:1.2,
      propBlades:3, body:'#aeb1a2', wing:'#7e8977', accent:'#d7b34f', dark:'#4e574c'}
  },
  {
    key:'zero', era:'ww2', name:'零式舰上战斗机', en:'MITSUBISHI A6M ZERO', code:'A6M',
    nation:'日本', role:'舰载战斗机', year:1940,
    desc:'轻、灵、转得快，但结构脆，被咬住就很难挨。',
    speed:.78, turn:1.50, armor:.76, firepower:.92,
    hp:80, cannon:680, missiles:2, flares:2,
    visual:{kind:'propFighter', span:3.75, chord:2.0, tipChord:1.45, sweep:.2, scale:1.18,
      propBlades:3, rounded:true, body:'#e5dfca', wing:'#c2c5a9', accent:'#c85c49', dark:'#5b6054'}
  },
  {
    key:'b17', era:'ww2', name:'B-17 空中堡垒', en:'BOEING B-17 FLYING FORTRESS', code:'B-17',
    nation:'美国', role:'重型轰炸机', year:1938,
    desc:'四发重型堡垒，结构厚实，转向像卡车。',
    speed:.60, turn:.34, armor:2.10, firepower:1.55,
    hp:300, cannon:1300, missiles:4, flares:2,
    visual:{kind:'propHeavy', span:5.6, chord:2.6, tipChord:1.4, sweep:.36, scale:1.08,
      fuselageLength:10.2, fuselageRadius:.95, engines:4, propBlades:3,
      cameraBack:42, cameraUp:13, body:'#b4b39d', wing:'#8b9179', accent:'#d6bf58', dark:'#4e5745'}
  },
  {
    key:'b29', era:'ww2', name:'B-29 超级堡垒', en:'BOEING B-29 SUPERFORTRESS', code:'B-29',
    nation:'美国', role:'战略轰炸机', year:1944,
    desc:'更大的四发轰炸机，皮厚挂载多，盘旋别想太多。',
    speed:.68, turn:.30, armor:1.95, firepower:1.72,
    hp:320, cannon:1500, missiles:4, flares:2,
    visual:{kind:'propHeavy', span:5.9, chord:2.9, tipChord:1.5, sweep:.42, scale:1.08,
      fuselageLength:11.2, fuselageRadius:1.0, engines:4, propBlades:4,
      cameraBack:44, cameraUp:14, body:'#c7c8bc', wing:'#9ca29a', accent:'#d0a65a', dark:'#525b58'}
  },
  {
    key:'il2', era:'ww2', name:'伊尔-2', en:'ILYUSHIN IL-2 STURMOVIK', code:'IL-2',
    nation:'苏联', role:'对地攻击机', year:1941,
    desc:'装甲飞行坦克，低空扫地很稳，速度不算快。',
    speed:.63, turn:.72, armor:1.90, firepower:1.58,
    hp:190, cannon:1000, missiles:2, flares:2,
    visual:{kind:'propAttacker', span:3.8, chord:2.8, tipChord:1.7, sweep:.14, scale:1.18,
      fuselageLength:6.9, fuselageRadius:.72, propBlades:3,
      body:'#9a9f82', wing:'#6c7558', accent:'#c65d46', dark:'#48513d'}
  },
  {
    key:'fw190', era:'ww2', name:'Fw 190', en:'FOCKE-WULF FW 190', code:'FW190',
    nation:'德国', role:'战斗轰炸机', year:1941,
    desc:'滚转和火力都硬，适合一击脱离，别恋战。',
    speed:.95, turn:1.06, armor:1.05, firepower:1.34,
    hp:112, cannon:760, missiles:2, flares:2,
    visual:{kind:'propFighter', span:3.5, chord:2.4, tipChord:1.25, sweep:.26, scale:1.22,
      propBlades:3, body:'#9da394', wing:'#6d786b', accent:'#cda84f', dark:'#4b5449'}
  },
  {
    key:'me262', era:'ww2', name:'Me 262', en:'MESSERSCHMITT ME 262', code:'ME262',
    nation:'德国', role:'早期喷气战斗机', year:1944,
    desc:'早期喷气机，速度优势大，转弯半径也大。',
    speed:1.10, turn:.92, armor:1.02, firepower:1.62,
    hp:108, cannon:720, missiles:2, flares:2,
    visual:{kind:'earlyJet', span:3.7, chord:2.4, tipChord:1.0, sweep:.4, scale:1.22,
      fuselageLength:7.1, fuselageRadius:.62, engines:2, engineLayout:'underwing',
      body:'#9aa69f', wing:'#72827d', accent:'#b7c66a', dark:'#46524f'}
  },
  {
    key:'meteor', era:'ww2', name:'流星', en:'GLOSTER METEOR', code:'METEOR',
    nation:'英国', role:'早期喷气战斗机', year:1944,
    desc:'英国早期喷气机，速度稳、皮实，机炮抓窗口。',
    speed:1.13, turn:.98, armor:1.05, firepower:1.40,
    hp:112, cannon:760, missiles:2, flares:2,
    visual:{kind:'earlyJet', span:3.9, chord:2.6, tipChord:1.1, sweep:.16, scale:1.2,
      fuselageLength:7.2, fuselageRadius:.64, engines:2, engineLayout:'wingroot',
      body:'#b9c2bf', wing:'#839490', accent:'#d2b45e', dark:'#4c5957'}
  },
  {
    key:'me163', era:'ww2', name:'Me-163 彗星', en:'MESSERSCHMITT ME 163 KOMET', code:'ME163',
    nation:'德国', role:'火箭截击机', year:1944,
    desc:'火箭截击机，速度爆炸、结构单薄，弹药也少。',
    speed:1.24, turn:1.16, armor:.62, firepower:1.52,
    hp:72, cannon:340, missiles:2, flares:0,
    visual:{kind:'rocket', span:2.9, chord:1.8, tipChord:.9, sweep:.7, scale:1.0,
      fuselageLength:5.4, fuselageRadius:.5, engines:1, engineType:'rocket',
      engineLayout:'rear', noTailplane:true,
      body:'#afb3a2', wing:'#7b846e', accent:'#ca5c47', dark:'#4b5347'}
  },
  {
    key:'mig15', era:'cold', name:'米格-15', en:'MIKOYAN-GUREVICH MIG-15', code:'MIG-15',
    nation:'苏联', role:'喷气战斗机', year:1949,
    desc:'后掠翼、爬升快，火力集中，适合垂直机动。',
    speed:1.18, turn:1.20, armor:.98, firepower:1.24,
    hp:104, cannon:720, missiles:4, flares:4,
    visual:{kind:'coldJet', span:3.25, chord:2.1, tipChord:.95, sweep:.7, scale:1.18,
      fuselageLength:6.9, fuselageRadius:.62, engines:1,
      body:'#b7c0bc', wing:'#82938f', accent:'#c94e45', dark:'#4b5754'}
  },
  {
    key:'f86', era:'cold', name:'F-86 佩刀', en:'NORTH AMERICAN F-86 SABRE', code:'F-86',
    nation:'美国', role:'喷气战斗机', year:1949,
    desc:'速度和滚转都顺，机炮窗口很短，提前量要准。',
    speed:1.20, turn:1.14, armor:1.00, firepower:1.16,
    hp:108, cannon:720, missiles:4, flares:4,
    visual:{kind:'coldJet', span:3.3, chord:2.2, tipChord:1.0, sweep:.62, scale:1.2,
      fuselageLength:6.9, fuselageRadius:.62, engines:1,
      body:'#cbd2cf', wing:'#9ca9a5', accent:'#d4a94e', dark:'#505c5a'}
  },
  {
    key:'f4', era:'cold', name:'F-4 鬼怪 II', en:'MCDONNELL DOUGLAS F-4 PHANTOM II', code:'F-4',
    nation:'美国', role:'多用途战斗机', year:1960,
    desc:'双发重型多用途机，速度快、挂载多，转弯半径大。',
    speed:1.40, turn:.92, armor:1.10, firepower:1.58,
    hp:124, cannon:760, missiles:6, flares:6,
    visual:{kind:'coldJet', span:3.7, chord:2.7, tipChord:1.0, sweep:.8, scale:1.14,
      fuselageLength:8.2, fuselageRadius:.7, engines:2, engineLayout:'rear', twinTail:true,
      body:'#b4bfbb', wing:'#7f918d', accent:'#d5a84d', dark:'#4b5855'}
  },
  {
    key:'mig21', era:'cold', name:'米格-21', en:'MIKOYAN-GUREVICH MIG-21', code:'MIG-21',
    nation:'苏联', role:'超声速战斗机', year:1959,
    desc:'三角翼轻型截击机，速度漂亮，低速转弯吃亏。',
    speed:1.46, turn:1.02, armor:.98, firepower:1.38,
    hp:112, cannon:720, missiles:5, flares:5,
    visual:{kind:'deltaJet', span:3.2, chord:2.6, tipChord:.5, sweep:1.2, scale:1.16,
      fuselageLength:7.3, fuselageRadius:.58, engines:1,
      body:'#b4bdb9', wing:'#7d918d', accent:'#ca5648', dark:'#4a5653'}
  },
  {
    key:'sr71', era:'cold', name:'SR-71 黑鸟', en:'LOCKHEED SR-71 BLACKBIRD', code:'SR-71',
    nation:'美国', role:'战略侦察机', year:1966,
    desc:'一架会飞的导弹。极速惊人，但别指望它缠斗。',
    speed:1.80, turn:.28, armor:.82, firepower:.40,
    hp:90, cannon:180, missiles:2, flares:2,
    visual:{kind:'reconJet', span:4.8, chord:3.8, tipChord:.8, sweep:2.1, scale:1.03,
      fuselageLength:12.4, fuselageRadius:.5, engines:2, engineLayout:'nacelle',
      twinTail:true, cameraBack:34,
      body:'#3f4a4e', wing:'#2f393c', accent:'#c1a468', dark:'#232c2f'}
  },
  {
    key:'b52', era:'cold', name:'B-52 同温层堡垒', en:'BOEING B-52 STRATOFORTRESS', code:'B-52',
    nation:'美国', role:'战略轰炸机', year:1955,
    desc:'八发巨兽，挂载和结构都夸张，转弯像搬家。',
    speed:1.05, turn:.28, armor:2.20, firepower:1.78,
    hp:340, cannon:1600, missiles:8, flares:8,
    visual:{kind:'heavyJet', span:7.0, chord:3.6, tipChord:1.0, sweep:2.0, scale:1.0,
      fuselageLength:12.5, fuselageRadius:1.0, engines:8, engineLayout:'underwing',
      cameraBack:50, cameraUp:16,
      body:'#aeb6b1', wing:'#84908b', accent:'#c5a65a', dark:'#4a5753'}
  },
  {
    key:'c130', era:'cold', name:'C-130 大力神', en:'LOCKHEED C-130 HERCULES', code:'C-130',
    nation:'美国', role:'战术运输机', year:1956,
    desc:'高翼四发运输机，皮糙肉厚，转向和大卡车差不多。',
    speed:.84, turn:.38, armor:1.70, firepower:1.25,
    hp:280, cannon:1200, missiles:4, flares:4,
    visual:{kind:'transport', span:5.6, chord:2.6, tipChord:1.3, sweep:.15, scale:1.05,
      fuselageLength:9.8, fuselageRadius:1.0, engines:4, engineType:'prop',
      engineLayout:'wing', highWing:true, propBlades:4, cameraBack:40, cameraUp:13,
      body:'#b7b8a8', wing:'#8a8d7e', accent:'#d0a759', dark:'#4c5547'}
  },
  {
    key:'a10', era:'modern', name:'A-10 雷电 II', en:'FAIRCHILD REPUBLIC A-10 THUNDERBOLT II', code:'A-10',
    nation:'美国', role:'对地攻击机', year:1975,
    desc:'机炮就是灵魂，皮厚低速，专治地面目标。',
    speed:.92, turn:1.04, armor:1.85, firepower:1.92,
    hp:190, cannon:1400, missiles:4, flares:6,
    visual:{kind:'attackJet', span:4.1, chord:2.2, tipChord:1.2, sweep:.05, scale:1.2,
      fuselageLength:6.9, fuselageRadius:.78, engines:2, engineLayout:'rear', twinTail:true,
      cameraBack:28,
      body:'#9ba79b', wing:'#73806f', accent:'#d0a44e', dark:'#49544a'}
  },
  {
    key:'f14', era:'modern', name:'F-14 雄猫', en:'GRUMMAN F-14 TOMCAT', code:'F-14',
    nation:'美国', role:'舰队防空战斗机', year:1972,
    desc:'可变后掠翼的重型舰载机，远程弹多，近战偏重。',
    speed:1.52, turn:.98, armor:1.08, firepower:1.52,
    hp:120, cannon:760, missiles:8, flares:8,
    visual:{kind:'modernJet', span:3.8, chord:2.7, tipChord:.9, sweep:1.15, scale:1.18,
      fuselageLength:8.2, fuselageRadius:.64, engines:2, engineLayout:'rear', twinTail:true,
      cameraBack:28,
      body:'#b6c3c2', wing:'#839490', accent:'#d7b05a', dark:'#4b5856'}
  },
  {
    key:'f15', era:'modern', name:'F-15 鹰', en:'MCDONNELL DOUGLAS F-15 EAGLE', code:'F-15',
    nation:'美国', role:'制空战斗机', year:1974,
    desc:'能量和推力的代名词，速度高，缠斗窗口舒服。',
    speed:1.58, turn:1.10, armor:1.12, firepower:1.52,
    hp:124, cannon:800, missiles:8, flares:8,
    visual:{kind:'modernJet', span:4.0, chord:2.9, tipChord:1.0, sweep:.95, scale:1.18,
      fuselageLength:8.2, fuselageRadius:.66, engines:2, engineLayout:'rear', twinTail:true,
      cameraBack:28,
      body:'#b7c2bd', wing:'#81928d', accent:'#d7b05a', dark:'#4b5855'}
  },
  {
    key:'su27', era:'modern', name:'苏-27', en:'SUKHOI SU-27 FLANKER', code:'SU-27',
    nation:'俄罗斯', role:'重型制空战斗机', year:1985,
    desc:'大航程重型侧卫，低速大迎角很能转。',
    speed:1.55, turn:1.18, armor:1.12, firepower:1.48,
    hp:126, cannon:800, missiles:8, flares:8,
    visual:{kind:'modernJet', span:4.4, chord:3.0, tipChord:.95, sweep:.95, scale:1.18,
      fuselageLength:8.8, fuselageRadius:.68, engines:2, engineLayout:'rear', twinTail:true,
      cameraBack:30,
      body:'#b2c2bd', wing:'#7b918d', accent:'#ca6152', dark:'#4b5b58'}
  },
  {
    key:'b2', era:'modern', name:'B-2 幽灵', en:'NORTHROP GRUMMAN B-2 SPIRIT', code:'B-2',
    nation:'美国', role:'隐身战略轰炸机', year:1997,
    desc:'飞翼隐身怪兽，速度快、结构厚，但转向非常迟钝。',
    speed:1.20, turn:.34, armor:2.00, firepower:1.40,
    hp:330, cannon:900, missiles:8, flares:8,
    visual:{kind:'flyingWing', span:6.8, chord:4.2, tipChord:1.0, sweep:2.3, scale:1.1,
      fuselageLength:5.8, fuselageRadius:1.2, engines:2, engineLayout:'buried',
      tailless:true, cameraBack:38, cameraUp:13,
      body:'#505a5e', wing:'#3c474a', accent:'#8f9d96', dark:'#2c3538'}
  },
  {
    key:'f22', era:'modern', name:'F-22 猛禽', en:'LOCKHEED MARTIN F-22 RAPTOR', code:'F-22',
    nation:'美国', role:'隐身制空战斗机', year:2005,
    desc:'超巡、隐身和推力矢量都在线，综合性能顶格。',
    speed:1.62, turn:1.08, armor:1.15, firepower:1.52,
    hp:124, cannon:820, missiles:8, flares:8,
    visual:{kind:'modernJet', span:3.9, chord:2.9, tipChord:.85, sweep:1.05, scale:1.18,
      fuselageLength:8.0, fuselageRadius:.64, engines:2, engineLayout:'rear', twinTail:true,
      cameraBack:28,
      body:'#aebfba', wing:'#748b86', accent:'#d4b46a', dark:'#48534f'}
  },
  {
    key:'j10a', era:'modern', name:'歼10A', en:'CHENGDU J-10A VIGOROUS DRAGON', code:'J-10A',
    nation:'中国', role:'多用途战斗机', year:2006,
    desc:'鸭翼三角翼，瞬时盘旋快，轻巧灵活。',
    speed:1.48, turn:1.20, armor:1.05, firepower:1.44,
    hp:118, cannon:760, missiles:7, flares:7,
    visual:{kind:'modernJet', span:3.3, chord:3.0, tipChord:.6, sweep:1.2, scale:1.12,
      fuselageLength:7.7, fuselageRadius:.6, engines:1, engineLayout:'rear', canards:true,
      cameraBack:27,
      body:'#b5c3bd', wing:'#7d928c', accent:'#ca5f4c', dark:'#4b5652'}
  },
  {
    key:'j20', era:'modern', name:'歼20', en:'CHENGDU J-20 MIGHTY DRAGON', code:'J-20',
    nation:'中国', role:'隐身制空战斗机', year:2017,
    desc:'鸭翼加隐身，速度高、导弹多，近战靠能量。',
    speed:1.55, turn:1.06, armor:1.12, firepower:1.50,
    hp:124, cannon:790, missiles:8, flares:8,
    visual:{kind:'modernJet', span:3.9, chord:3.4, tipChord:.8, sweep:1.3, scale:1.18,
      fuselageLength:9.0, fuselageRadius:.68, engines:2, engineLayout:'rear',
      twinTail:true, canards:true, cameraBack:29,
      body:'#aab8b6', wing:'#748987', accent:'#c9a957', dark:'#475450'}
  },
  {
    key:'su25', era:'modern', name:'苏-25', en:'SUKHOI SU-25 FROGFOOT', code:'SU-25',
    nation:'俄罗斯', role:'对地攻击机', year:1981,
    desc:'装甲强击机，低空皮实，速度不快但很耐打。',
    speed:.90, turn:.96, armor:1.82, firepower:1.68,
    hp:180, cannon:1250, missiles:4, flares:6,
    visual:{kind:'attackJet', span:4.2, chord:2.5, tipChord:1.25, sweep:.1, scale:1.18,
      fuselageLength:7.2, fuselageRadius:.72, engines:2, engineLayout:'wingroot',
      cameraBack:27,
      body:'#979f8c', wing:'#6a7462', accent:'#c4604d', dark:'#47503f'}
  },
  {
    key:'su57', era:'modern', name:'苏-57', en:'SUKHOI SU-57 FELON', code:'SU-57',
    nation:'俄罗斯', role:'隐身多用途战斗机', year:2020,
    desc:'宽体隐身侧卫，速度高，机动和载弹都不差。',
    speed:1.60, turn:1.14, armor:1.10, firepower:1.50,
    hp:122, cannon:800, missiles:8, flares:8,
    visual:{kind:'modernJet', span:4.0, chord:3.0, tipChord:.9, sweep:1.05, scale:1.18,
      fuselageLength:8.6, fuselageRadius:.68, engines:2, engineLayout:'rear',
      twinTail:true, cameraBack:29,
      body:'#a8b4b0', wing:'#70847f', accent:'#c7a45c', dark:'#46514d'}
  },
  {
    key:'p38', era:'ww2', name:'P-38 闪电', en:'LOCKHEED P-38 LIGHTNING', code:'P-38',
    nation:'美国', role:'双发重型战斗机', year:1939,
    desc:'双发双尾撑重战，火力和爬升都强，滚转稍慢。',
    speed:.96, turn:.96, armor:1.12, firepower:1.36,
    hp:118, cannon:780, missiles:2, flares:2,
    visual:{kind:'propFighter', span:4.55, chord:2.2, tipChord:1.1, sweep:.22, scale:1.24,
      fuselageLength:7.8, fuselageRadius:.6, engines:2, engineLayout:'wing', propBlades:3,
      twinTail:true, cameraBack:30,
      body:'#c4c7bf', wing:'#8c958e', accent:'#c94f45', dark:'#4b5552'}
  },
  {
    key:'hurricane', era:'ww2', name:'飓风', en:'HAWKER HURRICANE', code:'HURR',
    nation:'英国', role:'制空战斗机', year:1937,
    desc:'稳定的八挺机枪平台，转弯厚实，适合咬住不放。',
    speed:.82, turn:1.32, armor:1.02, firepower:1.10,
    hp:100, cannon:760, missiles:2, flares:2,
    visual:{kind:'propFighter', span:3.95, chord:2.35, tipChord:1.5, sweep:.16, scale:1.22,
      propBlades:3, rounded:true, body:'#b0b698', wing:'#6f8268', accent:'#d2b45a', dark:'#4b5a49'}
  },
  {
    key:'yak3', era:'ww2', name:'雅克-3', en:'YAKOVLEV YAK-3', code:'YAK-3',
    nation:'苏联', role:'前线战斗机', year:1944,
    desc:'轻巧的苏联前线战机，低空转向非常灵。',
    speed:.90, turn:1.38, armor:.88, firepower:1.12,
    hp:92, cannon:700, missiles:2, flares:2,
    visual:{kind:'propFighter', span:3.15, chord:2.0, tipChord:1.0, sweep:.28, scale:1.2,
      propBlades:3, body:'#8b9b7c', wing:'#5e7352', accent:'#d0a34b', dark:'#3e5040'}
  },
  {
    key:'f4u', era:'ww2', name:'F4U 海盗', en:'VOUGHT F4U CORSAIR', code:'F4U',
    nation:'美国', role:'舰载战斗机', year:1942,
    desc:'倒鸥翼舰载机，高速俯冲凶猛，低速转弯略笨。',
    speed:1.00, turn:1.12, armor:1.05, firepower:1.28,
    hp:110, cannon:780, missiles:2, flares:2,
    visual:{kind:'propFighter', span:4.15, chord:2.5, tipChord:1.2, sweep:.34, scale:1.22,
      propBlades:4, highWing:true, body:'#536f84', wing:'#344b62', accent:'#d7d2b8', dark:'#293b4a'}
  },
  {
    key:'ju87', era:'ww2', name:'Ju 87 斯图卡', en:'JUNKERS JU 87 STUKA', code:'JU87',
    nation:'德国', role:'俯冲轰炸机', year:1937,
    desc:'俯冲轰炸机，低速稳定，机炮防御弱。',
    speed:.58, turn:.62, armor:1.30, firepower:1.34,
    hp:150, cannon:950, missiles:2, flares:2,
    visual:{kind:'propAttacker', span:4.6, chord:3.0, tipChord:1.55, sweep:.30, scale:1.2,
      fuselageLength:7.6, fuselageRadius:.8, propBlades:3, highWing:true,
      body:'#7b807b', wing:'#555d59', accent:'#d2b64c', dark:'#3e4643'}
  },
  {
    key:'lancaster', era:'ww2', name:'兰开斯特', en:'AVRO LANCASTER', code:'LANC',
    nation:'英国', role:'重型轰炸机', year:1942,
    desc:'四发夜间轰炸机，载弹多、皮实，转向很迟缓。',
    speed:.60, turn:.30, armor:1.95, firepower:1.48,
    hp:290, cannon:1450, missiles:4, flares:2,
    visual:{kind:'propHeavy', span:6.5, chord:2.9, tipChord:1.5, sweep:.30, scale:1.06,
      fuselageLength:11.5, fuselageRadius:1.0, engines:4, propBlades:4,
      highWing:true, twinTail:true, cameraBack:44, cameraUp:14,
      body:'#7b6653', wing:'#4d4b3d', accent:'#c8ad5a', dark:'#3e3a32'}
  },
  {
    key:'ki84', era:'ww2', name:'疾风', en:'NAKAJIMA KI-84 HAYATE', code:'KI-84',
    nation:'日本', role:'陆航战斗机', year:1943,
    desc:'日本陆航高性能战机，速度和盘旋都不错。',
    speed:.94, turn:1.30, armor:.90, firepower:1.20,
    hp:96, cannon:720, missiles:2, flares:2,
    visual:{kind:'propFighter', span:3.5, chord:2.2, tipChord:1.1, sweep:.28, scale:1.2,
      propBlades:4, body:'#8c987e', wing:'#5f7058', accent:'#c64e44', dark:'#414f3f'}
  },
  {
    key:'bf110', era:'ww2', name:'Bf 110', en:'MESSERSCHMITT BF 110', code:'BF110',
    nation:'德国', role:'双发重型战斗机', year:1937,
    desc:'双发重战，火力集中，近战机动不如单发机。',
    speed:.84, turn:.82, armor:1.28, firepower:1.44,
    hp:135, cannon:820, missiles:2, flares:2,
    visual:{kind:'propFighter', span:4.2, chord:2.4, tipChord:1.2, sweep:.3, scale:1.22,
      fuselageLength:7.2, fuselageRadius:.7, engines:2, engineLayout:'wing', propBlades:3,
      twinTail:true, cameraBack:29,
      body:'#81877f', wing:'#545d56', accent:'#d1b14e', dark:'#3d4641'}
  },
  {
    key:'f100', era:'cold', name:'F-100 超级佩刀', en:'NORTH AMERICAN F-100 SUPER SABRE', code:'F-100',
    nation:'美国', role:'超音速战斗机', year:1953,
    desc:'早期超音速战机，速度不错，转弯半径偏大。',
    speed:1.12, turn:.92, armor:1.0, firepower:1.2,
    hp:108, cannon:740, missiles:6, flares:6,
    visual:{kind:'coldJet', span:3.5, chord:2.4, tipChord:.9, sweep:.78, scale:1.2,
      fuselageLength:7.6, fuselageRadius:.65, engines:1, engineLayout:'nose', cameraBack:27,
      body:'#c5c8c0', wing:'#8d9792', accent:'#c85a47', dark:'#4d5a57'}
  },
  {
    key:'f104', era:'cold', name:'F-104 星战士', en:'LOCKHEED F-104 STARFIGHTER', code:'F-104',
    nation:'美国', role:'高速截击机', year:1958,
    desc:'小翼高速截击机，速度极快，转向需要提前规划。',
    speed:1.32, turn:.72, armor:.92, firepower:1.15,
    hp:100, cannon:720, missiles:6, flares:6,
    visual:{kind:'coldJet', span:2.55, chord:2.2, tipChord:.45, sweep:.95, scale:1.16,
      fuselageLength:8.4, fuselageRadius:.55, engines:1, engineLayout:'nose', cameraBack:28,
      body:'#c9ccc5', wing:'#939c97', accent:'#cd5446', dark:'#4c5956'}
  },
  {
    key:'f105', era:'cold', name:'F-105 雷公', en:'REPUBLIC F-105 THUNDERCHIEF', code:'F-105',
    nation:'美国', role:'战斗轰炸机', year:1958,
    desc:'重型战斗轰炸机，挂载多，低空高速突防。',
    speed:1.14, turn:.82, armor:1.20, firepower:1.34,
    hp:128, cannon:860, missiles:6, flares:7,
    visual:{kind:'coldJet', span:3.6, chord:2.8, tipChord:1.0, sweep:.7, scale:1.18,
      fuselageLength:8.0, fuselageRadius:.72, engines:1, engineLayout:'nose', cameraBack:29,
      body:'#7c8a7c', wing:'#526453', accent:'#c25b48', dark:'#3f4b40'}
  },
  {
    key:'mig17', era:'cold', name:'米格-17', en:'MIKOYAN-GUREVICH MIG-17', code:'MIG-17',
    nation:'苏联', role:'前线战斗机', year:1952,
    desc:'灵巧的早期喷气机，低速转向表现优秀。',
    speed:1.02, turn:1.08, armor:.94, firepower:1.16,
    hp:102, cannon:760, missiles:6, flares:6,
    visual:{kind:'coldJet', span:3.1, chord:2.1, tipChord:.95, sweep:.62, scale:1.18,
      fuselageLength:7.0, fuselageRadius:.62, engines:1, engineLayout:'nose', cameraBack:27,
      body:'#b7bdb6', wing:'#7d8a85', accent:'#c95748', dark:'#485550'}
  },
  {
    key:'mig23', era:'cold', name:'米格-23', en:'MIKOYAN-GUREVICH MIG-23 FLOGGER', code:'MIG-23',
    nation:'苏联', role:'可变后掠翼战斗机', year:1970,
    desc:'高速可变后掠翼战机，火力和速度都在线。',
    speed:1.26, turn:.90, armor:1.02, firepower:1.24,
    hp:110, cannon:760, missiles:7, flares:7,
    visual:{kind:'coldJet', span:3.8, chord:2.7, tipChord:.85, sweep:1.05, scale:1.18,
      fuselageLength:8.2, fuselageRadius:.66, engines:1, engineLayout:'nose', cameraBack:29,
      body:'#9aa39a', wing:'#67756a', accent:'#c65b46', dark:'#3f4c42'}
  },
  {
    key:'mig25', era:'cold', name:'米格-25', en:'MIKOYAN-GUREVICH MIG-25 FOXBAT', code:'MIG-25',
    nation:'苏联', role:'高空高速截击机', year:1970,
    desc:'不锈钢高空截击机，速度极快，缠斗很笨重。',
    speed:1.42, turn:.58, armor:1.24, firepower:1.34,
    hp:136, cannon:820, missiles:7, flares:7,
    visual:{kind:'heavyJet', span:4.6, chord:3.3, tipChord:.8, sweep:1.35, scale:1.08,
      fuselageLength:10.4, fuselageRadius:.8, engines:2, engineLayout:'underwing',
      twinTail:true, cameraBack:34, cameraUp:11,
      body:'#b0b5ad', wing:'#818b84', accent:'#c65b49', dark:'#48534e'}
  },
  {
    key:'a6', era:'cold', name:'A-6 入侵者', en:'GRUMMAN A-6 INTRUDER', code:'A-6',
    nation:'美国', role:'舰载攻击机', year:1963,
    desc:'全天候舰载攻击机，低空稳，载弹量大。',
    speed:.82, turn:.78, armor:1.34, firepower:1.28,
    hp:145, cannon:980, missiles:5, flares:6,
    visual:{kind:'attackJet', span:4.4, chord:2.8, tipChord:1.3, sweep:.18, scale:1.18,
      fuselageLength:7.8, fuselageRadius:.8, engines:2, engineLayout:'wingroot',
      highWing:true, cameraBack:30,
      body:'#9aa39a', wing:'#68756c', accent:'#c4a45b', dark:'#424e46'}
  },
  {
    key:'j7', era:'cold', name:'歼-7', en:'CHENGDU J-7', code:'J-7',
    nation:'中国', role:'轻型战斗机', year:1966,
    desc:'三角翼轻型战机，爬升快，火力以机炮为主。',
    speed:1.08, turn:1.02, armor:.90, firepower:1.12,
    hp:100, cannon:740, missiles:6, flares:6,
    visual:{kind:'deltaJet', span:3.0, chord:2.5, tipChord:.5, sweep:1.12, scale:1.16,
      fuselageLength:7.6, fuselageRadius:.6, engines:1, engineLayout:'nose', cameraBack:27,
      body:'#b7beb7', wing:'#7e8b84', accent:'#c94c42', dark:'#47544e'}
  },
  {
    key:'f16', era:'modern', name:'F-16 战隼', en:'GENERAL DYNAMICS F-16 FIGHTING FALCON', code:'F-16',
    nation:'美国', role:'多用途战斗机', year:1978,
    desc:'轻型电传战机，机动均衡，狗斗表现极佳。',
    speed:1.16, turn:1.04, armor:1.02, firepower:1.30,
    hp:112, cannon:760, missiles:7, flares:8,
    visual:{kind:'modernJet', span:3.6, chord:2.8, tipChord:.8, sweep:.9, scale:1.18,
      fuselageLength:8.0, fuselageRadius:.64, engines:1, engineLayout:'rear', cameraBack:28,
      body:'#aab4b0', wing:'#76857f', accent:'#c65b4c', dark:'#46524e'}
  },
  {
    key:'fa18', era:'modern', name:'F/A-18 大黄蜂', en:'BOEING F/A-18 HORNET', code:'F/A-18',
    nation:'美国', role:'舰载多用途战斗机', year:1983,
    desc:'舰载多用途战机，低速操控好，挂载灵活。',
    speed:1.12, turn:1.02, armor:1.08, firepower:1.34,
    hp:116, cannon:780, missiles:8, flares:8,
    visual:{kind:'modernJet', span:4.0, chord:2.9, tipChord:.9, sweep:.96, scale:1.18,
      fuselageLength:8.2, fuselageRadius:.68, engines:2, engineLayout:'rear',
      twinTail:true, cameraBack:29,
      body:'#a8b4b2', wing:'#718580', accent:'#c8584b', dark:'#45544f'}
  },
  {
    key:'f35', era:'modern', name:'F-35 闪电 II', en:'LOCKHEED MARTIN F-35 LIGHTNING II', code:'F-35',
    nation:'美国', role:'隐身多用途战斗机', year:2015,
    desc:'隐身多用途战机，感知强，速度和机动均衡。',
    speed:1.10, turn:.94, armor:1.18, firepower:1.38,
    hp:122, cannon:760, missiles:8, flares:8,
    visual:{kind:'modernJet', span:3.7, chord:2.9, tipChord:.8, sweep:1.0, scale:1.18,
      fuselageLength:8.0, fuselageRadius:.7, engines:1, engineLayout:'rear', cameraBack:29,
      body:'#aab5b2', wing:'#727f7b', accent:'#c7a65a', dark:'#45514d'}
  },
  {
    key:'rafale', era:'modern', name:'阵风', en:'DASSAULT RAFALE', code:'RAFALE',
    nation:'法国', role:'多用途战斗机', year:2001,
    desc:'法国鸭翼多用途战机，低速操控灵活，挂载全面。',
    speed:1.12, turn:1.04, armor:1.04, firepower:1.32,
    hp:114, cannon:760, missiles:8, flares:8,
    visual:{kind:'modernJet', span:3.7, chord:2.6, tipChord:.7, sweep:1.06, scale:1.17,
      fuselageLength:7.8, fuselageRadius:.64, engines:2, engineLayout:'rear',
      canards:true, cameraBack:28,
      body:'#9faeb0', wing:'#6b8082', accent:'#c8a358', dark:'#435356'}
  },
  {
    key:'typhoon', era:'modern', name:'台风', en:'EUROFIGHTER TYPHOON', code:'TYPHOON',
    nation:'英国', role:'多用途战斗机', year:2003,
    desc:'欧洲鸭翼战机，高速截击和超视距作战强。',
    speed:1.18, turn:.98, armor:1.05, firepower:1.36,
    hp:118, cannon:780, missiles:8, flares:8,
    visual:{kind:'modernJet', span:4.0, chord:2.8, tipChord:.8, sweep:1.1, scale:1.18,
      fuselageLength:8.4, fuselageRadius:.68, engines:2, engineLayout:'rear',
      canards:true, cameraBack:29,
      body:'#a7b2ad', wing:'#74847f', accent:'#c6a55a', dark:'#46534e'}
  },
  {
    key:'mig31', era:'modern', name:'米格-31', en:'MIKOYAN MIG-31 FOXHOUND', code:'MIG-31',
    nation:'俄罗斯', role:'重型截击机', year:1981,
    desc:'重型高空截击机，雷达和导弹强，转弯半径大。',
    speed:1.38, turn:.60, armor:1.25, firepower:1.42,
    hp:138, cannon:820, missiles:8, flares:8,
    visual:{kind:'heavyJet', span:4.7, chord:3.2, tipChord:.8, sweep:1.15, scale:1.08,
      fuselageLength:10.6, fuselageRadius:.82, engines:2, engineLayout:'underwing',
      twinTail:true, cameraBack:35, cameraUp:11,
      body:'#aeb4ac', wing:'#7f8a82', accent:'#c95948', dark:'#47524c'}
  },
  {
    key:'su35', era:'modern', name:'苏-35', en:'SUKHOI SU-35 FLANKER-E', code:'SU-35',
    nation:'俄罗斯', role:'超机动战斗机', year:2014,
    desc:'超机动侧卫，矢量推力，近距离狗斗很凶。',
    speed:1.20, turn:1.02, armor:1.12, firepower:1.44,
    hp:124, cannon:800, missiles:9, flares:9,
    visual:{kind:'modernJet', span:4.3, chord:3.0, tipChord:.9, sweep:.96, scale:1.18,
      fuselageLength:8.8, fuselageRadius:.7, engines:2, engineLayout:'rear',
      twinTail:true, canards:true, cameraBack:30,
      body:'#a7b6b0', wing:'#70857e', accent:'#c7a35b', dark:'#45534e'}
  },
  {
    key:'j16', era:'modern', name:'歼-16', en:'SHENYANG J-16', code:'J-16',
    nation:'中国', role:'多用途战斗机', year:2013,
    desc:'重型多用途战机，载弹和航程出色，低空突防强。',
    speed:1.14, turn:.94, armor:1.18, firepower:1.46,
    hp:128, cannon:820, missiles:9, flares:8,
    visual:{kind:'modernJet', span:4.2, chord:3.1, tipChord:.9, sweep:.96, scale:1.18,
      fuselageLength:9.0, fuselageRadius:.72, engines:2, engineLayout:'rear',
      twinTail:true, cameraBack:30,
      body:'#9eadae', wing:'#697f80', accent:'#c8a458', dark:'#425153'}
  },
  {
    key:'p40', era:'ww2', name:'P-40 战鹰', en:'CURTISS P-40 WARHAWK', code:'P-40',
    nation:'美国', role:'制空战斗机', year:1938,
    desc:'战争初期的主力战机，俯冲稳、火力可靠。',
    speed:.86, turn:1.12, armor:1.02, firepower:1.16,
    hp:102, cannon:740, missiles:2, flares:2,
    visual:{kind:'propFighter', span:3.45, chord:2.35, tipChord:1.25, sweep:.28, scale:1.2,
      propBlades:3, body:'#6f7f6b', wing:'#495a4b', accent:'#d7c06a', dark:'#38463b'}
  },
  {
    key:'sbd', era:'ww2', name:'SBD 无畏', en:'DOUGLAS SBD DAUNTLESS', code:'SBD',
    nation:'美国', role:'舰载俯冲轰炸机', year:1940,
    desc:'舰载俯冲轰炸机，低空稳定，载弹可靠。',
    speed:.64, turn:.78, armor:1.22, firepower:.92,
    hp:142, cannon:900, missiles:2, flares:2,
    visual:{kind:'propAttacker', span:4.3, chord:2.9, tipChord:1.45, sweep:.12, scale:1.18,
      fuselageLength:7.2, fuselageRadius:.78, propBlades:3,
      body:'#8896a0', wing:'#5b6b78', accent:'#d8c06a', dark:'#3c4b56'}
  },
  {
    key:'b25', era:'ww2', name:'B-25 米切尔', en:'NORTH AMERICAN B-25 MITCHELL', code:'B-25',
    nation:'美国', role:'中型轰炸机', year:1940,
    desc:'双发中型轰炸机，载弹和低空扫射都很实用。',
    speed:.72, turn:.48, armor:1.55, firepower:1.42,
    hp:220, cannon:1150, missiles:3, flares:2,
    visual:{kind:'propHeavy', span:5.0, chord:2.7, tipChord:1.4, sweep:.3, scale:1.06,
      fuselageLength:9.0, fuselageRadius:.82, engines:2, engineLayout:'wing', propBlades:3,
      twinTail:true, cameraBack:36, cameraUp:12,
      body:'#9a9d8c', wing:'#70766a', accent:'#d0ae5c', dark:'#464e43'}
  },
  {
    key:'he111', era:'ww2', name:'He 111', en:'HEINKEL HE 111', code:'HE111',
    nation:'德国', role:'中型轰炸机', year:1939,
    desc:'德国双发轰炸机，玻璃机鼻辨识度高，转向笨重。',
    speed:.66, turn:.42, armor:1.42, firepower:1.34,
    hp:205, cannon:1050, missiles:3, flares:2,
    visual:{kind:'propHeavy', span:5.4, chord:2.8, tipChord:1.45, sweep:.36, scale:1.06,
      fuselageLength:9.8, fuselageRadius:.9, engines:2, engineLayout:'wing', propBlades:3,
      cameraBack:36, cameraUp:12,
      body:'#7f877c', wing:'#5e6a5b', accent:'#c8ad57', dark:'#414b42'}
  },
  {
    key:'yak9', era:'ww2', name:'雅克-9', en:'YAKOVLEV YAK-9', code:'YAK-9',
    nation:'苏联', role:'前线战斗机', year:1943,
    desc:'苏联前线主力，低空快、转弯灵，火力升级型不少。',
    speed:.92, turn:1.28, armor:.94, firepower:1.24,
    hp:98, cannon:740, missiles:2, flares:2,
    visual:{kind:'propFighter', span:3.25, chord:2.15, tipChord:1.05, sweep:.25, scale:1.2,
      propBlades:3, body:'#7f8f72', wing:'#596d50', accent:'#d2aa4d', dark:'#40503d'}
  },
  {
    key:'i180', era:'ww2', name:'I-180', en:'POLIKARPOV I-180', code:'I-180',
    nation:'苏联', role:'前线战斗机', year:1939,
    desc:'1939 年苏联前线战斗机，低空轻快，机体偏轻。', 
    speed:.84, turn:1.20, armor:.92, firepower:1.10,
    hp:94, cannon:700, missiles:2, flares:2,
    visual:{kind:'propFighter', span:3.2, chord:2.1, tipChord:1.05, sweep:.22, scale:1.18,
      propBlades:3, body:'#839077', wing:'#5c6d52', accent:'#d2aa4d', dark:'#414e3b'}
  },
  {
    key:'a5m', era:'ww2', name:'九六式舰战', en:'MITSUBISHI A5M CLAUDE', code:'A5M',
    nation:'日本', role:'舰载战斗机', year:1939,
    desc:'1939 年日本舰载战斗机，轻巧灵活，火力偏弱。', 
    speed:.80, turn:1.24, armor:.82, firepower:.94,
    hp:90, cannon:660, missiles:2, flares:2,
    visual:{kind:'propFighter', span:3.05, chord:2.0, tipChord:1.0, sweep:.18, scale:1.16,
      propBlades:3, body:'#9b9a7c', wing:'#6c7358', accent:'#c74d40', dark:'#414b3d'}
  },
  {
    key:'ms406', era:'ww2', name:'MS.406', en:'MORANE-SAULNIER MS.406', code:'MS.406',
    nation:'法国', role:'制空战斗机', year:1939,
    desc:'1939 年法国制空战斗机，火力稳定，速度中等。', 
    speed:.82, turn:1.12, armor:.94, firepower:1.02,
    hp:98, cannon:700, missiles:2, flares:2,
    visual:{kind:'propFighter', span:3.35, chord:2.2, tipChord:1.1, sweep:.2, scale:1.18,
      propBlades:3, body:'#8b9787', wing:'#61705e', accent:'#d2b45a', dark:'#435143'}
  },
  {
    key:'d3a', era:'ww2', name:'九九式舰爆', en:'AICHI D3A VAL', code:'D3A',
    nation:'日本', role:'舰载俯冲轰炸机', year:1940,
    desc:'日本舰载俯冲轰炸机，轻巧，防御薄弱。',
    speed:.58, turn:.94, armor:.78, firepower:.82,
    hp:115, cannon:780, missiles:2, flares:2,
    visual:{kind:'propAttacker', span:3.9, chord:2.5, tipChord:1.4, sweep:.16, scale:1.16,
      fuselageLength:6.8, fuselageRadius:.7, propBlades:3, highWing:true,
      body:'#9b9a7c', wing:'#666e54', accent:'#c74d40', dark:'#3f493b'}
  },
  {
    key:'mirage3', era:'cold', name:'幻影 III', en:'DASSAULT MIRAGE III', code:'MIRAGE3',
    nation:'法国', role:'三角翼战斗机', year:1961,
    desc:'法国三角翼战斗机，爬升快，低速盘旋一般。',
    speed:1.22, turn:.94, armor:1.0, firepower:1.24,
    hp:108, cannon:760, missiles:7, flares:6,
    visual:{kind:'deltaJet', span:3.2, chord:2.6, tipChord:.5, sweep:1.18, scale:1.16,
      fuselageLength:7.8, fuselageRadius:.6, engines:1, engineLayout:'nose', cameraBack:27,
      body:'#b7bdb5', wing:'#7d8c83', accent:'#c7a550', dark:'#46524b'}
  },
  {
    key:'j10c', era:'modern', name:'歼-10C', en:'CHENGDU J-10C', code:'J-10C',
    nation:'中国', role:'多用途战斗机', year:2017,
    desc:'鸭翼单发多用途战机，雷达和空空火力现代化。',
    speed:1.16, turn:1.02, armor:1.04, firepower:1.36,
    hp:116, cannon:780, missiles:8, flares:8,
    visual:{kind:'modernJet', span:3.7, chord:2.8, tipChord:.8, sweep:1.02, scale:1.17,
      fuselageLength:8.0, fuselageRadius:.64, engines:1, engineLayout:'rear',
      canards:true, cameraBack:28,
      body:'#aab6b5', wing:'#718685', accent:'#c94d42', dark:'#44524f'}
  },
  {
    key:'harrier', era:'modern', name:'鹞式', en:'BAE HARRIER', code:'HARRIER',
    nation:'英国', role:'垂直起降攻击机', year:1978,
    desc:'垂直起降攻击机，低空灵活，速度不快但很难被咬住。',
    speed:.86, turn:1.08, armor:1.28, firepower:1.34,
    hp:146, cannon:1040, missiles:5, flares:7,
    visual:{kind:'attackJet', span:3.9, chord:2.4, tipChord:1.3, sweep:.1, scale:1.18,
      fuselageLength:7.0, fuselageRadius:.74, engines:1, engineLayout:'center',
      highWing:true, cameraBack:28,
      body:'#929b8c', wing:'#5f6d60', accent:'#d0b25c', dark:'#404a41'}
  },
  {
    key:'su34', era:'modern', name:'苏-34', en:'SUKHOI SU-34 FULLBACK', code:'SU-34',
    nation:'俄罗斯', role:'战斗轰炸机', year:2014,
    desc:'重型战斗轰炸机，并列双座，挂载和装甲都很强。',
    speed:.98, turn:.84, armor:1.45, firepower:1.48,
    hp:162, cannon:1180, missiles:6, flares:8,
    visual:{kind:'attackJet', span:4.5, chord:3.0, tipChord:1.25, sweep:.3, scale:1.18,
      fuselageLength:9.4, fuselageRadius:.96, engines:2, engineLayout:'wingroot',
      twinTail:true, cameraBack:34, cameraUp:11,
      body:'#9ca6a0', wing:'#68756c', accent:'#c8a45b', dark:'#414d46'}
  },
  {
    key:'p47', era:'ww2', name:'P-47 雷电', en:'REPUBLIC P-47 THUNDERBOLT', code:'P-47',
    nation:'美国', role:'重型战斗机', year:1942,
    desc:'重型高速战斗机，皮厚火力猛，滚转和俯冲凶。',
    speed:.98, turn:1.02, armor:1.36, firepower:1.40,
    hp:132, cannon:880, missiles:2, flares:2,
    visual:{kind:'propFighter', span:4.25, chord:2.7, tipChord:1.35, sweep:.24, scale:1.24,
      propBlades:4, body:'#8b958c', wing:'#5d6d60', accent:'#d2b45a', dark:'#3f4c41'}
  },
  {
    key:'hawk_typhoon', era:'ww2', name:'台风（霍克）', en:'HAWKER TYPHOON', code:'TYPH',
    nation:'英国', role:'战斗轰炸机', year:1941,
    desc:'厚实的高速战斗轰炸机，低空火箭和机炮扫射很凶。',
    speed:.94, turn:.90, armor:1.22, firepower:1.38,
    hp:128, cannon:860, missiles:2, flares:2,
    visual:{kind:'propAttacker', span:4.25, chord:2.8, tipChord:1.45, sweep:.2, scale:1.2,
      propBlades:4, body:'#7d897c', wing:'#536253', accent:'#d5b04e', dark:'#3c493d'}
  },
  {
    key:'b24', era:'ww2', name:'B-24 解放者', en:'CONSOLIDATED B-24 LIBERATOR', code:'B-24',
    nation:'美国', role:'重型轰炸机', year:1941,
    desc:'四发重型轰炸机，航程远，载弹多。',
    speed:.64, turn:.34, armor:1.86, firepower:1.52,
    hp:280, cannon:1400, missiles:4, flares:2,
    visual:{kind:'propHeavy', span:6.2, chord:2.8, tipChord:1.45, sweep:.32, scale:1.06,
      fuselageLength:11.0, fuselageRadius:.96, engines:4, propBlades:3,
      twinTail:true, highWing:true, cameraBack:42, cameraUp:13,
      body:'#9ca08b', wing:'#707660', accent:'#c9ad58', dark:'#444d3e'}
  },
  {
    key:'pe2', era:'ww2', name:'Pe-2', en:'PETLYAKOV PE-2', code:'PE-2',
    nation:'苏联', role:'俯冲轰炸机', year:1941,
    desc:'苏联双发俯冲轰炸机，速度快，低空突防犀利。',
    speed:.84, turn:.64, armor:1.28, firepower:1.26,
    hp:158, cannon:940, missiles:3, flares:2,
    visual:{kind:'propAttacker', span:4.3, chord:2.7, tipChord:1.3, sweep:.26, scale:1.16,
      fuselageLength:7.7, fuselageRadius:.76, engines:2, engineLayout:'wing', propBlades:3,
      twinTail:true, cameraBack:30,
      body:'#7f8a72', wing:'#58664e', accent:'#c95a49', dark:'#3e4b39'}
  },
  {
    key:'mig29', era:'cold', name:'米格-29', en:'MIKOYAN MIG-29 FULCRUM', code:'MIG-29',
    nation:'苏联', role:'前线战斗机', year:1983,
    desc:'前线制空战斗机，高速机动好，航程偏短。',
    speed:1.22, turn:1.10, armor:1.04, firepower:1.30,
    hp:112, cannon:780, missiles:8, flares:7,
    visual:{kind:'modernJet', span:3.9, chord:2.8, tipChord:.9, sweep:1.0, scale:1.18,
      fuselageLength:8.2, fuselageRadius:.66, engines:2, engineLayout:'rear',
      twinTail:true, cameraBack:29,
      body:'#9daaa5', wing:'#6d7f78', accent:'#c85747', dark:'#41504a'}
  },
  {
    key:'f117', era:'modern', name:'F-117 夜鹰', en:'LOCKHEED F-117 NIGHTHAWK', code:'F-117',
    nation:'美国', role:'隐身攻击机', year:1983,
    desc:'隐身攻击机，雷达特征极低，机动和空战能力很弱。',
    speed:.82, turn:.62, armor:1.08, firepower:1.30,
    hp:118, cannon:980, missiles:4, flares:6,
    visual:{kind:'flyingWing', span:5.2, chord:3.4, tipChord:.7, sweep:2.0, scale:1.06,
      fuselageLength:6.2, fuselageRadius:.75, engines:2, engineLayout:'buried',
      tailless:true, cameraBack:31, cameraUp:10,
      body:'#3c4344', wing:'#2d3435', accent:'#8f9a92', dark:'#20292a'}
  },
  {
    key:'tu160', era:'modern', name:'图-160', en:'TUPOLEV TU-160 BLACKJACK', code:'TU-160',
    nation:'俄罗斯', role:'战略轰炸机', year:1987,
    desc:'超音速战略轰炸机，载弹极大，转向非常迟缓。',
    speed:1.18, turn:.30, armor:2.02, firepower:1.70,
    hp:330, cannon:1500, missiles:6, flares:4,
    visual:{kind:'heavyJet', span:7.4, chord:3.8, tipChord:1.0, sweep:1.65, scale:1.02,
      fuselageLength:12.2, fuselageRadius:1.0, engines:4, engineLayout:'underwing',
      twinTail:false, cameraBack:48, cameraUp:16,
      body:'#c8c7b8', wing:'#a1a297', accent:'#c85a48', dark:'#555852'}
  },
  {
    key:'j35', era:'modern', name:'歼-35', en:'SHENYANG J-35', code:'J-35',
    nation:'中国', role:'隐身多用途战斗机', year:2021,
    desc:'中国隐身舰载多用途战机，态势感知和空空作战强。',
    speed:1.12, turn:.98, armor:1.12, firepower:1.36,
    hp:120, cannon:780, missiles:8, flares:8,
    visual:{kind:'modernJet', span:3.8, chord:2.9, tipChord:.8, sweep:1.04, scale:1.17,
      fuselageLength:8.2, fuselageRadius:.68, engines:2, engineLayout:'rear',
      twinTail:true, cameraBack:29,
      body:'#a2b1b3', wing:'#6b8183', accent:'#c94c42', dark:'#425255'}
  },
  {
    key:'d520', era:'ww2', name:'D.520', en:'DEWOITINE D.520', code:'D.520',
    nation:'法国', role:'制空战斗机', year:1940,
    desc:'法国战前主力战斗机，火力扎实，低空缠斗灵活。',
    speed:.88, turn:1.15, armor:1.03, firepower:1.14,
    hp:102, cannon:700, missiles:2, flares:2,
    visual:{kind:'propFighter', span:3.25, chord:2.2, tipChord:1.1, sweep:.26, scale:1.18,
      propBlades:3, body:'#8d9277', wing:'#5b6852', accent:'#d3b45c', dark:'#404a3a'}
  },
  {
    key:'tu2', era:'ww2', name:'图-2', en:'TUPOLEV TU-2', code:'TU-2',
    nation:'苏联', role:'中型轰炸机', year:1942,
    desc:'苏联双发中型轰炸机，速度快、载弹可靠，低空突防好用。',
    speed:.78, turn:.52, armor:1.38, firepower:1.34,
    hp:196, cannon:1040, missiles:3, flares:2,
    visual:{kind:'propHeavy', span:5.1, chord:2.7, tipChord:1.35, sweep:.3, scale:1.06,
      fuselageLength:8.8, fuselageRadius:.8, engines:2, engineLayout:'wing', propBlades:3,
      twinTail:true, cameraBack:34, cameraUp:11,
      body:'#949b82', wing:'#68745a', accent:'#ca5d49', dark:'#424c3b'}
  }
];

const AIRCRAFT_TIERS = {
  b17:1,
  b29:2, il2:2, zero:2,
  spitfire:3, p51:3, bf109:3, fw190:3,
  me262:4, meteor:4, me163:4,
  c130:5, f86:5, mig15:5,
  f4:6, mig21:6,
  sr71:7, b52:7,
  a10:6, su25:6,
  b2:7,
  f14:8, f15:8, su27:8, j10a:8,
  j20:9, su57:9,
  p38:3, hurricane:3, yak3:3, f4u:3, ju87:2, lancaster:2, ki84:3, bf110:3,
  f100:6, f104:7, f105:6, mig17:5, mig23:6, mig25:7, a6:6, j7:6,
  f16:8, fa18:8, f35:9, rafale:9, typhoon:9, mig31:9, su35:9, j16:9,
  p40:2, sbd:1, b25:2, he111:1, yak9:3, d3a:1, mirage3:6, j10c:8, harrier:7, su34:8,
  p47:4, hawk_typhoon:3, b24:3, pe2:2, mig29:8, f117:7, tu160:8, j35:9,
  d520:2, tu2:2,
  i180:2, a5m:2, ms406:2,
  f22:10
};

const AIRCRAFTS = {};
const AIRCRAFT_BY_ERA = { ww2:[], cold:[], modern:[] };
for (const plane of AIRCRAFT_DATA) {
  plane.index = AIRCRAFT_BY_ERA[plane.era].length + 1;
  plane.title = plane.name;
  plane.tier = AIRCRAFT_TIERS[plane.key] || 5;
  plane.tierLow = Math.max(1, plane.tier - 1);
  plane.tierHigh = Math.min(10, plane.tier + 1);
  plane.color = plane.visual.accent;
  plane.soft = (ERAS[plane.era] && ERAS[plane.era].soft) || '#eef4f3';
  plane.eraLabel = (ERAS[plane.era] && ERAS[plane.era].label) || '';
  plane.display = {
    speed: clamp(Math.round(30 + plane.speed * 38), 18, 99),
    turn: clamp(Math.round(108 * plane.turn - 38), 18, 99),
    gun: clamp(Math.round(55 + 25 * plane.firepower), 18, 99),
    armor: clamp(Math.round(50 + Math.sqrt(plane.hp) * 2.8), 18, 99)
  };
  AIRCRAFTS[plane.key] = plane;
  AIRCRAFT_BY_ERA[plane.era].push(plane);
}

const RESEARCH_LINES = ['fighter','bomber','attacker'];
const LINE_LABELS = { fighter:'战斗机', bomber:'轰炸机', attacker:'攻击机' };
// Initial selectable roster is early-war: 1939 or older. Once any research
// has been completed, the normal research / unlock rules take over.
const INITIAL_SELECTION_YEAR_CAP = 1939;
const NATION_STARTERS = {
  '美国': 'p40',
  '苏联': 'i180',
  '德国': 'bf109',
  '英国': 'spitfire',
  '日本': 'a5m',
  '法国': 'ms406'
};
const PROFILE_STORAGE = 'sortie0ProfileV1';
const RESEARCH_STORAGE = 'sortie0ResearchV3';
let profileNation = null;
let profileStarterKey = null;
let profileChosen = false;
let profileStorySeen = false;
let profileOpen = false;
let storyOpen = false;
let cinematicTimers = [];
let cinematicScene = 0;
function loadProfile() {
  try {
    const raw = localStorage.getItem(PROFILE_STORAGE);
    if (!raw) return;
    const saved = JSON.parse(raw);
    if (saved && NATION_STARTERS[saved.nation] && AIRCRAFTS[NATION_STARTERS[saved.nation]]) {
      profileNation = saved.nation;
      profileStarterKey = NATION_STARTERS[saved.nation];
      profileChosen = true;
      profileStorySeen = !!saved.storySeen;
    }
  } catch (err) {}
}
function saveProfile() {
  try {
    localStorage.setItem(PROFILE_STORAGE, JSON.stringify({
      nation:profileNation,
      starter:profileStarterKey,
      storySeen:profileStorySeen
    }));
  } catch (err) {}
  saveCurrentWorldSnapshot();
}
/* ------------------------------------------------------------------ */
/* Save worlds (separate progress slots)                               */
/* ------------------------------------------------------------------ */
const WORLD_STORAGE = 'sortie0WorldsV1';
const WORLD_CURRENT_STORAGE = 'sortie0CurrentWorldV1';
const WORLD_DATA_KEYS = [
  'sortie0ProfileV1', 'sortie0ResearchV3', 'sortie0AchievementsV1',
  'sortie0SensitivityV1', 'microAcesKeybindsV3'
];
function readWorlds() {
  try {
    const raw = localStorage.getItem(WORLD_STORAGE);
    const list = raw ? JSON.parse(raw) : [];
    return Array.isArray(list) ? list : [];
  } catch (err) { return []; }
}
function writeWorlds(list) {
  try { localStorage.setItem(WORLD_STORAGE, JSON.stringify(list)); } catch (err) {}
}
function snapshotWorldData() {
  const out = {};
  for (const key of WORLD_DATA_KEYS) {
    try {
      const value = localStorage.getItem(key);
      if (value !== null) out[key] = value;
    } catch (err) {}
  }
  return out;
}
function applyWorldData(data) {
  const source = data && typeof data === 'object' ? data : {};
  for (const key of WORLD_DATA_KEYS) {
    try {
      if (source[key] !== undefined && source[key] !== null) localStorage.setItem(key, source[key]);
      else localStorage.removeItem(key);
    } catch (err) {}
  }
}
function newWorldRecord(name, data) {
  return {
    id: 'world_' + Date.now().toString(36) + '_' + Math.random().toString(36).slice(2, 7),
    name,
    createdAt: Date.now(),
    updatedAt: Date.now(),
    data: data || {}
  };
}
function ensureWorldState() {
  try {
    let worlds = readWorlds();
    let current = localStorage.getItem(WORLD_CURRENT_STORAGE);
    if (!worlds.length) {
      const initial = newWorldRecord('初始世界', snapshotWorldData());
      worlds = [initial];
      current = initial.id;
      writeWorlds(worlds);
      localStorage.setItem(WORLD_CURRENT_STORAGE, current);
      return;
    }
    if (!worlds.some(w => w.id === current)) {
      current = worlds[0].id;
      localStorage.setItem(WORLD_CURRENT_STORAGE, current);
      applyWorldData(worlds[0].data);
    }
  } catch (err) {}
}
function saveCurrentWorldSnapshot() {
  try {
    const worlds = readWorlds();
    if (!worlds.length) return;
    const current = localStorage.getItem(WORLD_CURRENT_STORAGE);
    const world = worlds.find(w => w.id === current);
    if (!world) return;
    world.data = snapshotWorldData();
    world.updatedAt = Date.now();
    writeWorlds(worlds);
  } catch (err) {}
}
ensureWorldState();
window.addEventListener('beforeunload', saveCurrentWorldSnapshot);
window.addEventListener('pagehide', saveCurrentWorldSnapshot);
loadProfile();
const RESEARCH_INITIAL_POINTS = -1000;
let researchPoints = RESEARCH_INITIAL_POINTS;
let researchedPlanes = new Set();
let researchProgress = {};
let manualResearchTargetKey = null;
let loanOutstanding = 0;
let allPlanesUnlockedMode = false;
const LOAN_TIERS = [100, 200, 500, 1000];
const ACHIEVEMENT_STORAGE = 'sortie0AchievementsV1';
let achievementSet = new Set();
function loadAchievements() {
  try {
    const raw = localStorage.getItem(ACHIEVEMENT_STORAGE);
    if (raw) achievementSet = new Set(JSON.parse(raw) || []);
  } catch (err) {}
}
function saveAchievements() {
  try { localStorage.setItem(ACHIEVEMENT_STORAGE, JSON.stringify([...achievementSet])); } catch (err) {}
  saveCurrentWorldSnapshot();
}
loadAchievements();
let researchEraKey = 'ww2';
let researchNationKey = '美国';
let researchOpen = false;
let researchDetailKey = null;
function aircraftLine(plane) {
  const role = (plane && plane.role) || '';
  // Dive bombers and strike aircraft belong to the attacker branch even
  // though their names contain "轰炸机".
  if (/(攻击机|强击|俯冲|战斗轰炸)/.test(role)) return 'attacker';
  if (/(轰炸机|战略|运输机)/.test(role)) return 'bomber';
  return 'fighter';
}
for (const plane of AIRCRAFT_DATA) {
  plane.line = aircraftLine(plane);
  plane.lineLabel = LINE_LABELS[plane.line];
}
function loadResearchState() {
  try {
    const raw = localStorage.getItem(RESEARCH_STORAGE);
    if (raw) {
      const saved = JSON.parse(raw);
      if (saved && Number.isFinite(saved.points)) researchPoints = Math.round(saved.points);
      if (saved && Array.isArray(saved.unlocked)) {
        researchedPlanes = new Set(saved.unlocked.filter(key => AIRCRAFTS[key]));
      }
      if (saved && saved.progress && typeof saved.progress === 'object') {
        researchProgress = {};
        for (const [key, value] of Object.entries(saved.progress)) {
          if (AIRCRAFTS[key] && Number.isFinite(value)) researchProgress[key] = Math.max(0, value);
        }
      }
      if (saved && saved.manualTarget && AIRCRAFTS[saved.manualTarget]) {
        manualResearchTargetKey = saved.manualTarget;
      }
      if (saved && Number.isFinite(saved.loanOutstanding)) loanOutstanding = Math.max(0, Math.round(saved.loanOutstanding));
      if (saved) allPlanesUnlockedMode = !!saved.allUnlocked;
    }
  } catch (err) {}
}
function saveResearchState() {
  try {
    localStorage.setItem(RESEARCH_STORAGE, JSON.stringify({
      points:Math.round(researchPoints),
      unlocked:[...researchedPlanes],
      progress:researchProgress,
      manualTarget:manualResearchTargetKey,
      loanOutstanding:Math.max(0, Math.round(loanOutstanding)),
      allUnlocked:!!allPlanesUnlockedMode
    }));
  } catch (err) {}
  saveCurrentWorldSnapshot();
}
function planeMeetsStarterYear(plane) {
  if (!plane) return false;
  if (researchedPlanes.size > 0) return true;
  // Initial roster is capped at 1939 (USSR starter is the new 1939 I-180).
  return plane.year <= INITIAL_SELECTION_YEAR_CAP;
}
function isPlaneUnlocked(key) {
  const plane = AIRCRAFTS[key];
  // BVR is modern-only and lends all modern airframes for that mode.
  if (pendingModeKey === 'bvr' && plane && plane.era === 'modern') return true;
  // All-unlock mode must really unlock every aircraft, including newer ones
  // normally held back by the initial 1939 roster cap.
  if (allPlanesUnlockedMode) return true;
  if (!planeMeetsStarterYear(plane)) return false;
  if (key === profileStarterKey || researchedPlanes.has(key)) return true;
  if (plane && plane.nation === '中国') {
    const first = researchTreeLinePlanes('中国', plane.line)[0];
    if (first && first.key === key && chinaGateOpen(plane.line)) return true;
  }
  return false;
}
function nextResearchPlane(plane) {
  if (!plane) return null;
  const line = researchTreeLinePlanes(plane.nation, plane.line);
  const idx = line.findIndex(p => p.key === plane.key);
  for (let i = idx + 1; i < line.length; i++) {
    if (!researchedPlanes.has(line[i].key) && line[i].key !== profileStarterKey) return line[i];
  }
  return null;
}
function lastSovietLinePlane(line) {
  const linePlanes = allLineAircraft('苏联', line);
  return linePlanes.length ? linePlanes[linePlanes.length - 1] : null;
}
function chinaGatePlane(line) {
  return lastSovietLinePlane(line);
}
function chinaGateOpen(line) {
  const gate = chinaGatePlane(line);
  return !gate || isPlaneUnlocked(gate.key);
}
function researchTargetForPlane(plane) {
  if (!plane) return null;
  if (plane.nation === '中国') {
    const target = AIRCRAFTS[manualResearchTargetKey];
    if (!target || target.nation !== '中国' || target.line !== plane.line) return null;
    if (isPlaneUnlocked(target.key) || researchStatus(target) !== 'available') return null;
    return target;
  }
  return nextResearchPlane(plane);
}
function activeResearchTarget() {
  if (allPlanesUnlockedMode) return null;
  const manual = AIRCRAFTS[manualResearchTargetKey];
  if (manual && !isPlaneUnlocked(manual.key) && researchStatus(manual) === 'available') return manual;
  const current = currentAircraft();
  if (current && current.nation === '中国') return null;
  return nextResearchPlane(current);
}
function setManualResearchTarget(key) {
  const plane = AIRCRAFTS[key];
  if (!plane || plane.nation !== '中国' || isPlaneUnlocked(key)) return;
  if (researchStatus(plane) !== 'available') {
    const gate = chinaGatePlane(plane.line);
    showToast('中国线尚未开放', gate ? `先研发苏联最后一架${LINE_LABELS[plane.line]}：${gate.name}` : '先完成前置机型', '#ffcf7b', 2.0);
    Sound.deny();
    return;
  }
  manualResearchTargetKey = key;
  saveResearchState();
  renderResearchScreen();
  showToast('已设为研发目标', `${plane.name} · 手动研发`, '#8ff0c9', 1.8);
  Sound.select();
}
function clearManualResearchTarget() {
  manualResearchTargetKey = null;
  saveResearchState();
  renderResearchScreen();
}
function canTakeLoan() {
  return researchPoints >= 0 && highestOwnedYear() >= 1947;
}
function takeLoan(amount) {
  if (!canTakeLoan()) return;
  researchPoints += amount;
  loanOutstanding += amount;
  saveResearchState();
  unlockAchievement('debt-again', '负债累累-又一次？', `司令部借贷 +${amount}，账本又厚了`);
  renderResearchScreen();
  showToast('司令部借贷到账', `+${amount} 研发点 · 贷款余额 ${loanOutstanding}`, '#c8e2c9', 2.0);
  Sound.select();
}
function researchCost(plane) {
  return Math.round(90 + (plane.tier || 5) * 70 + Math.max(0, plane.index || 1) * 4);
}
function unlockedAircraftForEra(eraKey) {
  // BVR is a modern-only sandbox: every modern airframe is available there,
  // regardless of the normal research unlock state.
  if (pendingModeKey === 'bvr') return eraKey === 'modern' ? AIRCRAFT_BY_ERA.modern.slice() : [];
  return (AIRCRAFT_BY_ERA[eraKey] || []).filter(plane => isPlaneUnlocked(plane.key));
}
function addResearchPoints(amount) {
  researchPoints += Math.max(0, Math.round(amount));
  saveResearchState();
  if (ui.researchPoints) ui.researchPoints.textContent = String(Math.round(researchPoints));
}
function awardResearchForSortie(plane, earnedPoints) {
  const result = { gained:0, target:null, unlocked:null };
  if (!plane || allPlanesUnlockedMode || researchPoints < 0) return result;
  const target = researchTargetForPlane(plane);
  if (!target) return result;
  const gain = Math.max(18, Math.round(earnedPoints * 0.72));
  const cost = researchCost(target);
  researchProgress[target.key] = Math.min(cost, (researchProgress[target.key] || 0) + gain);
  result.gained = gain;
  result.target = target;
  if (researchProgress[target.key] >= cost && researchStatus(target) === 'available') {
    researchedPlanes.add(target.key);
    researchProgress[target.key] = cost;
    checkAircraftAchievements(target);
    if (target.nation === '中国' && manualResearchTargetKey === target.key) manualResearchTargetKey = null;
    result.unlocked = target;
  }
  saveResearchState();
  return result;
}
loadResearchState();

const initialProfilePlane = profileStarterKey ? AIRCRAFTS[profileStarterKey] : null;
const selectedPlaneByEra = { ww2:null, cold:null, modern:null };
if (initialProfilePlane) selectedPlaneByEra[initialProfilePlane.era] = profileStarterKey;
let selectedEraKey = initialProfilePlane ? initialProfilePlane.era : 'ww2';
let selectedPlaneKey = initialProfilePlane ? profileStarterKey : 'p40';
let pendingModeKey = null;
function currentAircraft() {
  const selected = AIRCRAFTS[selectedPlaneKey];
  if (selected && isPlaneUnlocked(selected.key)) return selected;
  return unlockedAircraftForEra(selectedEraKey)[0] || AIRCRAFT_BY_ERA[selectedEraKey][0] || AIRCRAFT_DATA[0];
}

const THEMES = {
  range: {
    base:'#7f9f7d', shade1:'#91b18b', shade2:'#6d8e6e', shade3:'#a9bf9b',
    accent:'#c5cf99', water:'#5e9293', tint:'rgba(255,246,218,0.055)'
  },
  ocean: {
    base:'#4e8b9b', shade1:'#5f9dab', shade2:'#3f7d8e', shade3:'#77b1b3',
    accent:'#a1bcaa', water:'#6fb0af', tint:'rgba(215,244,240,0.055)'
  },
  desert: {
    base:'#b7a078', shade1:'#c8b28a', shade2:'#a38962', shade3:'#d8c49a',
    accent:'#d4bd8a', water:'#7ea6a0', tint:'rgba(255,246,226,0.06)'
  },
  snow: {
    base:'#bccbcb', shade1:'#d3deda', shade2:'#a3b6b6', shade3:'#e4ebe5',
    accent:'#809d94', water:'#9db9bf', tint:'rgba(234,248,250,0.08)'
  },
  plains: {
    base:'#8cac71', shade1:'#a4bf7e', shade2:'#789b64', shade3:'#b8cb91',
    accent:'#d7c47a', water:'#6f9f98', tint:'rgba(247,241,198,0.06)'
  },
  jungle: {
    base:'#496f4c', shade1:'#5b8154', shade2:'#3c6044', shade3:'#6d925d',
    accent:'#c2a65b', water:'#5b8f8a', tint:'rgba(198,236,197,0.055)'
  },
  city: {
    base:'#969a90', shade1:'#a6aaa0', shade2:'#858c84', shade3:'#b4b4a7',
    accent:'#c7b47d', water:'#789ca0', tint:'rgba(236,238,226,0.055)'
  },
  mountain: {
    base:'#8a897d', shade1:'#9d9a8a', shade2:'#74776f', shade3:'#b0ab97',
    accent:'#c8bbb0', water:'#72979a', tint:'rgba(225,232,225,0.06)'
  }
};

const STRIKE_TARGETS = [
  { x:2680, y:1460, type:'spaag' },
  { x:3160, y:1820, type:'sam' },
  { x:2460, y:2580, type:'spaag' },
  { x:3380, y:2940, type:'sam' },
  { x:1800, y:1180, type:'spaag' },
  { x:1240, y:2520, type:'sam' },
  { x:3020, y:720, type:'sam' },
  { x:2240, y:3340, type:'spaag' },
  { x:3420, y:2380, type:'spaag' }
];

const SEA_TARGETS = [
  { x:2720, y:1460, type:'destroyer', heading:1.24 },
  { x:3180, y:2180, type:'corvette', heading:-1.08 },
  { x:2860, y:2980, type:'destroyer', heading:1.42 }
];

const TARGET_CODE = {
  drone:'DRN', fighter:'FTR', spaag:'AAA', sam:'SAM',
  destroyer:'DD', corvette:'PC'
};

function makeCanvas(w, h) {
  const c = document.createElement('canvas');
  c.width = w;
  c.height = h;
  const cc = c.getContext('2d');
  cc.imageSmoothingEnabled = false;
  return { canvas:c, ctx:cc };
}

function blockBlob(c, cx, cy, rx, ry, seed, color, roughness = 0.25, step = 4) {
  c.fillStyle = color;
  const grid = Math.max(2, step);
  for (let y = -ry; y <= ry; y += grid) {
    for (let x = -rx; x <= rx; x += grid) {
      const nx = x / Math.max(1, rx);
      const ny = y / Math.max(1, ry);
      const edge = nx * nx + ny * ny;
      const n = hash2((cx + x) / grid, (cy + y) / grid, seed);
      if (edge < 0.72 + (n - 0.5) * roughness * 2) {
        c.fillRect(Math.round(cx + x), Math.round(cy + y), grid, grid);
      }
    }
  }
}

function jaggedBlob(c, cx, cy, rx, ry, seed, color, step = 4) {
  blockBlob(c, cx, cy, rx, ry, seed, color, 0.6, step);
}

function buildTerrain(themeKey) {
  const theme = THEMES[themeKey];
  // The BVR map is 40 km across. Keep the painted terrain texture capped at
  // 4000 px so the huge logical map does not allocate a 16000 x 16000 canvas.
  const terrainW = WORLD_W > 5000 ? 4000 : WORLD_W;
  const terrainH = WORLD_H > 5000 ? 4000 : WORLD_H;
  const { canvas:tc, ctx:c } = makeCanvas(terrainW, terrainH);
  c.scale(terrainW / WORLD_W, terrainH / WORLD_H);
  const rnd = mulberry32(themeKey.length * 7001 + themeKey.charCodeAt(0) * 137 + 17);
  c.imageSmoothingEnabled = false;
  c.fillStyle = theme.base;
  c.fillRect(0, 0, WORLD_W, WORLD_H);

  // Broad tonal patches, deliberately blocky.
  const shades = [theme.shade1, theme.shade2, theme.shade3];
  for (let i = 0; i < 260; i++) {
    const x = rnd() * WORLD_W;
    const y = rnd() * WORLD_H;
    const w = 28 + rnd() * 150;
    const h = 14 + rnd() * 90;
    c.globalAlpha = themeKey === 'ocean' ? 0.08 + rnd() * 0.16 : 0.25 + rnd() * 0.38;
    c.fillStyle = shades[(rnd() * shades.length) | 0];
    if (themeKey !== 'ocean' && rnd() < 0.5) {
      c.fillRect(x | 0, y | 0, w | 0, h | 0);
    } else {
      jaggedBlob(c, x, y, w * 0.55, h * 0.55, (i * 71) | 0, c.fillStyle, 6);
    }
  }
  c.globalAlpha = 1;

  if (themeKey === 'range') {
    // Patchwork farmland: field fills, crop rows and hedgerow seams.
    for (let i = 0; i < 260; i++) {
      const x = (rnd() * (WORLD_W - 90)) | 0;
      const y = (rnd() * (WORLD_H - 70)) | 0;
      const w = 24 + (rnd() * 130) | 0;
      const h = 18 + (rnd() * 70) | 0;
      c.fillStyle = [
        'rgba(30,52,35,0.34)', 'rgba(167,177,104,0.16)',
        'rgba(75,96,57,0.22)', 'rgba(120,118,66,0.12)'
      ][(rnd() * 4) | 0];
      c.fillRect(x, y, w, h);
      c.fillStyle = 'rgba(24,43,29,0.26)';
      c.fillRect(x, y, w, 1);
      c.fillRect(x, y, 1, h);
      for (let row = 8; row < h - 3; row += 8) {
        c.fillStyle = 'rgba(188,192,126,0.08)';
        c.fillRect(x + 2, y + row, w - 4, 1);
      }
    }
    // Hedgerows and tree clumps.
    for (let i = 0; i < 150; i++) {
      const x = (rnd() * WORLD_W) | 0;
      const y = (rnd() * WORLD_H) | 0;
      c.fillStyle = 'rgba(26,48,32,0.42)';
      c.fillRect(x, y, 7 + (rnd() * 28) | 0, 2);
      if (rnd() < 0.45) c.fillRect(x + 4, y - 2, 2 + (rnd() * 8) | 0, 2);
    }
    for (let i = 0; i < 55; i++) {
      const x = 150 + rnd() * (WORLD_W - 300);
      const y = 150 + rnd() * (WORLD_H - 300);
      jaggedBlob(c, x, y, 8 + rnd() * 16, 5 + rnd() * 10, 500 + i, 'rgba(24,48,33,0.64)', 3);
      for (let k = 0; k < 5; k++) {
        c.fillStyle = 'rgba(45,75,47,0.8)';
        c.fillRect(Math.round(x + (rnd() - 0.5) * 22), Math.round(y + (rnd() - 0.5) * 14), 2, 2);
      }
    }
    // Small training pond and tracks.
    jaggedBlob(c, 390, 1010, 66, 32, 808, 'rgba(35,78,74,0.72)', 4);
    c.fillStyle = 'rgba(136,180,164,0.28)';
    c.fillRect(362, 1002, 54, 2);
    c.fillRect(378, 1018, 30, 1);
    c.fillStyle = 'rgba(51,74,47,0.55)';
    for (let k = 0; k < 22; k++) {
      const x = 300 + rnd() * 160, y = 955 + rnd() * 100;
      c.fillRect(Math.round(x), Math.round(y), 2 + (rnd() * 8) | 0, 1);
    }
    // A dirt service track crossing the farmland.
    c.strokeStyle = 'rgba(151,141,93,0.32)';
    c.lineWidth = 4;
    c.beginPath();
    c.moveTo(-20, 890);
    c.bezierCurveTo(280, 880, 480, 760, 760, 770);
    c.bezierCurveTo(1040, 780, 1180, 920, 1500, 870);
    c.stroke();
    // A training runway, visible from the first camera position.
    c.fillStyle = '#2c3a33';
    c.fillRect(535, 742, 330, 44);
    c.fillStyle = '#53635a';
    c.fillRect(535, 744, 330, 2);
    c.fillRect(535, 782, 330, 2);
    c.fillStyle = '#bfc6a1';
    for (let x = 560; x < 840; x += 38) c.fillRect(x, 763, 18, 2);
    c.fillStyle = '#d7dcc0';
    c.fillRect(552, 760, 15, 8);
    c.fillRect(823, 760, 15, 8);
    c.fillStyle = 'rgba(25,39,30,0.35)';
    c.fillRect(515, 725, 380, 4);
    c.fillRect(515, 799, 380, 4);
    // Little target circles on the grass.
    c.fillStyle = 'rgba(207,210,171,0.32)';
    c.fillRect(690, 918, 34, 2); c.fillRect(690, 946, 34, 2);
    c.fillRect(690, 918, 2, 30); c.fillRect(722, 918, 2, 30);
    c.fillStyle = 'rgba(210,215,175,0.22)';
    c.fillRect(1090, 726, 26, 2); c.fillRect(1090, 748, 26, 2);
    for (let i = 0; i < 16; i++) {
      const x = (rnd() * WORLD_W) | 0, y = (rnd() * WORLD_H) | 0;
      c.fillStyle = 'rgba(238,235,188,0.25)';
      c.fillRect(x, y, 2, 2);
    }
  } else if (themeKey === 'ocean') {
    // Waves and sea texture.
    for (let i = 0; i < 460; i++) {
      const x = (rnd() * WORLD_W) | 0;
      const y = (rnd() * WORLD_H) | 0;
      c.fillStyle = rnd() < 0.5 ? 'rgba(102,169,181,0.13)' : 'rgba(4,28,44,0.23)';
      c.fillRect(x, y, 3 + (rnd() * 13) | 0, 1);
    }
    // Islands with sand fringes.
    const islands = [
      { x:1030, y:610, rx:150, ry:92, s:33 },
      { x:1620, y:1190, rx:220, ry:120, s:44 },
      { x:420, y:1230, rx:120, ry:74, s:77 },
      { x:2050, y:430, rx:180, ry:100, s:91 }
    ];
    for (const is of islands) {
      jaggedBlob(c, is.x, is.y, is.rx + 18, is.ry + 16, is.s, '#6c7258', 7);
      jaggedBlob(c, is.x, is.y, is.rx, is.ry, is.s + 1, '#536348', 6);
      jaggedBlob(c, is.x - 8, is.y - 8, is.rx * 0.55, is.ry * 0.55, is.s + 2, '#354c3c', 5);
      for (let i = 0; i < 18; i++) {
        c.fillStyle = 'rgba(28,43,32,0.45)';
        c.fillRect(is.x + (rnd() - 0.5) * is.rx * 1.4, is.y + (rnd() - 0.5) * is.ry * 1.4, 2, 2);
      }
    }
    // Friendly carrier, kept away from the opening camera as a distant landmark.
    c.fillStyle = 'rgba(4,18,28,0.20)';
    c.fillRect(1597, 1284, 184, 34);
    c.fillStyle = '#5d777d';
    c.fillRect(1590, 1270, 190, 44);
    c.fillStyle = '#899c9c';
    c.fillRect(1595, 1274, 180, 36);
    c.fillStyle = '#52696d';
    c.fillRect(1614, 1281, 138, 24);
    c.fillStyle = '#e6dfc6';
    for (let x = 1640; x < 1738; x += 27) c.fillRect(x, 1292, 10, 2);
    c.fillStyle = '#b0b9b3';
    c.fillRect(1702, 1277, 22, 13);
    c.fillStyle = '#cc6a5f';
    c.fillRect(1712, 1279, 4, 2);
    c.fillStyle = 'rgba(212,246,246,0.28)';
    c.fillRect(1560, 1322, 250, 4);
  } else if (themeKey === 'desert') {
    // Dry wadi, road and scattered scrub.
    for (let i = 0; i < 80; i++) {
      const x = (rnd() * WORLD_W) | 0;
      const y = (rnd() * WORLD_H) | 0;
      c.fillStyle = rnd() < 0.5 ? 'rgba(61,58,42,0.22)' : 'rgba(196,177,126,0.16)';
      c.fillRect(x, y, 4 + (rnd() * 16) | 0, 1 + (rnd() * 4) | 0);
    }
    c.strokeStyle = 'rgba(55,65,53,0.5)';
    c.lineWidth = 2;
    c.beginPath();
    c.moveTo(200, 700);
    c.bezierCurveTo(500, 640, 700, 930, 1130, 860);
    c.bezierCurveTo(1400, 820, 1620, 930, 2060, 800);
    c.stroke();
    c.strokeStyle = '#a4936b';
    c.lineWidth = 10;
    c.beginPath();
    c.moveTo(580, 840);
    c.bezierCurveTo(760, 820, 840, 700, 1000, 720);
    c.bezierCurveTo(1130, 740, 1190, 960, 1400, 850);
    c.bezierCurveTo(1600, 760, 1780, 620, 2010, 700);
    c.stroke();
    c.strokeStyle = '#5b513d';
    c.lineWidth = 1;
    c.stroke();
    for (let i = 0; i < 130; i++) {
      const x = rnd() * WORLD_W, y = rnd() * WORLD_H;
      c.fillStyle = rnd() < 0.5 ? 'rgba(71,64,43,0.45)' : 'rgba(185,163,112,0.3)';
      c.fillRect(x | 0, y | 0, 2, 2);
    }
    // Dry river bed.
    c.strokeStyle = 'rgba(101,102,78,0.4)';
    c.lineWidth = 14;
    c.beginPath();
    c.moveTo(-30, 1300);
    c.bezierCurveTo(350, 1120, 470, 1240, 690, 1070);
    c.bezierCurveTo(830, 960, 1010, 1100, 1180, 1040);
    c.stroke();
    c.strokeStyle = 'rgba(207,185,131,0.28)';
    c.lineWidth = 3;
    c.stroke();
  } else if (themeKey === 'snow') {
    // Frozen river and pine stands.
    c.strokeStyle = '#7e9ba4';
    c.lineWidth = 38;
    c.beginPath();
    c.moveTo(-40, 1150);
    c.bezierCurveTo(300, 1060, 500, 1210, 740, 1040);
    c.bezierCurveTo(980, 870, 1140, 1000, 1440, 820);
    c.bezierCurveTo(1700, 680, 1880, 760, 2140, 600);
    c.stroke();
    c.strokeStyle = '#adc9ce';
    c.lineWidth = 22;
    c.stroke();
    c.strokeStyle = 'rgba(238,250,255,0.55)';
    c.lineWidth = 2;
    c.stroke();
    // Freeze patterns and wind-packed snow.
    for (let i = 0; i < 150; i++) {
      const x = (rnd() * WORLD_W) | 0;
      const y = (rnd() * WORLD_H) | 0;
      c.fillStyle = rnd() < 0.55 ? 'rgba(231,246,246,0.26)' : 'rgba(100,133,139,0.18)';
      c.fillRect(x, y, 3 + (rnd() * 20) | 0, 1);
      if (rnd() < 0.35) c.fillRect(x + 5, y + 1, 2 + (rnd() * 9) | 0, 1);
    }
    // Blocky pine clusters.
    for (let i = 0; i < 190; i++) {
      const x = (rnd() * WORLD_W) | 0;
      const y = (rnd() * WORLD_H) | 0;
      const rr = 1 + (rnd() * 3 | 0);
      c.fillStyle = 'rgba(37,64,58,0.68)';
      c.fillRect(x, y, rr + 1, rr + 1);
      c.fillStyle = 'rgba(51,83,72,0.5)';
      c.fillRect(x + 1, y - 2, 1, 2);
      if (rnd() < 0.4) {
        c.fillStyle = 'rgba(37,64,58,0.45)';
        c.fillRect(x + 4, y + 2, 2, 2);
      }
    }
    // A half-frozen pond in the patrol area.
    jaggedBlob(c, 640, 858, 92, 44, 919, 'rgba(113,156,166,0.55)', 4);
    c.fillStyle = 'rgba(177,205,206,0.5)';
    c.fillRect(568, 844, 136, 3);
    c.fillRect(590, 864, 84, 2);
    c.fillStyle = 'rgba(231,245,245,0.45)';
    c.fillRect(588, 836, 60, 2);
    c.fillRect(620, 872, 96, 1);
    c.fillStyle = 'rgba(60,98,94,0.45)';
    for (let k = 0; k < 16; k++) {
      const a = rnd() * TAU, rr = rnd();
      c.fillRect(Math.round(640 + Math.cos(a) * 88 * rr), Math.round(858 + Math.sin(a) * 38 * rr), 2, 1);
    }
    // A tiny mountain lodge.
    c.fillStyle = 'rgba(49,52,47,0.35)';
    c.fillRect(830, 600, 36, 24);
    c.fillStyle = '#4c372d';
    c.fillRect(824, 588, 34, 18);
    c.fillStyle = '#7e5f48';
    c.fillRect(820, 582, 40, 8);
    c.fillStyle = '#cfdbd1';
    c.fillRect(822, 580, 40, 3);
    c.fillStyle = '#dbc58d';
    c.fillRect(836, 592, 4, 5);
    // Snow drifts.
    for (let i = 0; i < 220; i++) {
      const x = rnd() * WORLD_W, y = rnd() * WORLD_H;
      c.fillStyle = rnd() < 0.5 ? 'rgba(237,247,246,0.3)' : 'rgba(114,143,145,0.2)';
      c.fillRect(x | 0, y | 0, 2 + (rnd() * 7) | 0, 1);
    }
  }

  // Universal fine grain: enough density that the ground still reads as a
  // surface when the camera is pulled out over a 480px battlefield.
  const grainLight = {
    range:'rgba(222,227,174,0.11)', ocean:'rgba(150,215,221,0.10)',
    desert:'rgba(226,207,156,0.12)', snow:'rgba(239,248,246,0.16)'
  }[themeKey];
  const grainDark = {
    range:'rgba(13,28,18,0.12)', ocean:'rgba(2,17,28,0.15)',
    desert:'rgba(45,40,28,0.13)', snow:'rgba(89,118,121,0.10)'
  }[themeKey];
  for (let i = 0; i < 18000; i++) {
    const x = (rnd() * WORLD_W) | 0;
    const y = (rnd() * WORLD_H) | 0;
    c.fillStyle = rnd() < 0.47 ? grainLight : grainDark;
    c.fillRect(x, y, rnd() < 0.2 ? 2 : 1, 1);
  }
  if (themeKey === 'range') {
    // Crop rows and contour seams.
    for (let i = 0; i < 700; i++) {
      const x = (rnd() * WORLD_W) | 0;
      const y = (rnd() * WORLD_H) | 0;
      c.fillStyle = rnd() < 0.5 ? 'rgba(206,211,150,0.1)' : 'rgba(18,35,23,0.1)';
      if (rnd() < 0.55) c.fillRect(x, y, 3 + (rnd() * 12) | 0, 1);
      else c.fillRect(x, y, 1, 3 + (rnd() * 8) | 0);
    }
  } else if (themeKey === 'ocean') {
    for (let i = 0; i < 900; i++) {
      const x = (rnd() * WORLD_W) | 0;
      const y = (rnd() * WORLD_H) | 0;
      c.fillStyle = rnd() < 0.35 ? 'rgba(177,227,229,0.16)' : 'rgba(58,124,139,0.12)';
      c.fillRect(x, y, 4 + (rnd() * 15) | 0, 1);
    }
  } else if (themeKey === 'desert') {
    for (let i = 0; i < 500; i++) {
      const x = (rnd() * WORLD_W) | 0;
      const y = (rnd() * WORLD_H) | 0;
      c.fillStyle = rnd() < 0.4 ? 'rgba(219,198,144,0.13)' : 'rgba(63,53,36,0.13)';
      c.fillRect(x, y, 2 + (rnd() * 9) | 0, 1);
    }
  } else if (themeKey === 'snow') {
    for (let i = 0; i < 600; i++) {
      const x = (rnd() * WORLD_W) | 0;
      const y = (rnd() * WORLD_H) | 0;
      c.fillStyle = rnd() < 0.5 ? 'rgba(245,253,252,0.18)' : 'rgba(91,124,127,0.10)';
      c.fillRect(x, y, 2 + (rnd() * 14) | 0, 1);
    }
  } else if (themeKey === 'plains') {
    // Patchwork farmland and long dirt roads.
    for (let i = 0; i < 150; i++) {
      const x = (rnd() * WORLD_W) | 0;
      const y = (rnd() * WORLD_H) | 0;
      const w = 28 + (rnd() * 130) | 0;
      const h = 18 + (rnd() * 70) | 0;
      c.fillStyle = rnd() < 0.5 ? 'rgba(206,214,147,0.12)' : 'rgba(65,105,61,0.10)';
      c.fillRect(x, y, w, h);
      c.fillRect(x, y + h / 2, w, 1);
    }
    c.strokeStyle = 'rgba(195,177,118,0.32)';
    c.lineWidth = 4;
    c.beginPath();
    for (let y = 330; y < WORLD_H; y += 640) { c.moveTo(0, y + 60); c.lineTo(WORLD_W, y - 40); }
    c.stroke();
    for (let i = 0; i < 90; i++) {
      const x = (rnd() * WORLD_W) | 0, y = (rnd() * WORLD_H) | 0;
      c.fillStyle = 'rgba(52,83,47,0.32)';
      c.fillRect(x, y, 5 + (rnd() * 7) | 0, 4);
    }
  } else if (themeKey === 'jungle') {
    // Dense canopy dots, a winding river, and dark undergrowth.
    for (let i = 0; i < 1700; i++) {
      const x = (rnd() * WORLD_W) | 0, y = (rnd() * WORLD_H) | 0;
      c.fillStyle = rnd() < 0.55 ? 'rgba(31,68,36,0.28)' : 'rgba(127,157,88,0.18)';
      c.fillRect(x, y, 3 + (rnd() * 11) | 0, 2 + (rnd() * 5) | 0);
    }
    c.strokeStyle = 'rgba(80,133,128,0.55)';
    c.lineWidth = 18;
    c.beginPath();
    c.moveTo(-50, 900);
    c.bezierCurveTo(800, 700, 1250, 1600, 1950, 1450);
    c.bezierCurveTo(2700, 1300, 3150, 2300, 4050, 2100);
    c.stroke();
    c.strokeStyle = 'rgba(164,196,132,0.18)';
    c.lineWidth = 2;
    c.stroke();
  } else if (themeKey === 'city') {
    // Grey asphalt blocks with roads and building footprints.
    c.fillStyle = 'rgba(70,77,73,0.28)';
    for (let x = 260; x < WORLD_W; x += 520) c.fillRect(x, 0, 18, WORLD_H);
    for (let y = 280; y < WORLD_H; y += 500) c.fillRect(0, y, WORLD_W, 16);
    for (let i = 0; i < 180; i++) {
      const x = 30 + (rnd() * (WORLD_W - 80)) | 0;
      const y = 30 + (rnd() * (WORLD_H - 80)) | 0;
      const w = 16 + (rnd() * 54) | 0, h = 14 + (rnd() * 46) | 0;
      c.fillStyle = rnd() < 0.55 ? 'rgba(213,208,188,0.38)' : 'rgba(95,101,95,0.36)';
      c.fillRect(x, y, w, h);
      c.fillStyle = 'rgba(246,242,222,0.18)';
      c.fillRect(x + 2, y + 2, Math.max(2, w - 4), 2);
    }
    c.fillStyle = 'rgba(202,193,150,0.32)';
    for (let i = 0; i < 60; i++) c.fillRect((rnd() * WORLD_W) | 0, (rnd() * WORLD_H) | 0, 3, 3);
  } else if (themeKey === 'mountain') {
    // Long rock ridges with bright snow caps.
    for (let i = 0; i < 22; i++) {
      const x = 170 + rnd() * (WORLD_W - 340);
      const y = 170 + rnd() * (WORLD_H - 340);
      const rx = 80 + rnd() * 260;
      const ry = 44 + rnd() * 150;
      jaggedBlob(c, x, y, rx, ry, 800 + i, 'rgba(69,72,62,0.42)', 5);
      jaggedBlob(c, x - rx * 0.12, y - ry * 0.18, rx * 0.54, ry * 0.52, 900 + i, 'rgba(209,210,191,0.48)', 4);
      jaggedBlob(c, x + rx * 0.1, y - ry * 0.25, rx * 0.22, ry * 0.25, 950 + i, 'rgba(244,245,231,0.62)', 3);
    }
  }
  // Faint sector lines, like a moving map overlay.
  c.fillStyle = 'rgba(179,210,190,0.028)';
  for (let x = 0; x < WORLD_W; x += 200) c.fillRect(x, 0, 1, WORLD_H);
  for (let y = 0; y < WORLD_H; y += 200) c.fillRect(0, y, WORLD_W, 1);
  return tc;
}

function buildMapObstacles(themeKey, mapKey) {
  const rnd = mulberry32(12011 + String(themeKey).length * 97 + String(mapKey || '').length * 13);
  const list = [];
  const add = (type, x, y, radius, height, color, colliderOnly = false) => {
    if (x < 80 || x > WORLD_W - 80 || y < 80 || y > WORLD_H - 80) return;
    list.push({ type, x, y, radius, height, topAlt:height, color, colliderOnly });
  };
  if (themeKey === 'city') {
    for (let gx = 0; gx < 8; gx++) {
      for (let gy = 0; gy < 8; gy++) {
        if (rnd() < 0.12) continue;
        const x = 260 + gx * 460 + rnd() * 150;
        const y = 260 + gy * 460 + rnd() * 150;
        add('building', x, y, 12 + rnd() * 18, 900 + rnd() * 2800, rnd() < 0.3 ? '#c2bdac' : '#939b92');
      }
    }
    for (let i = 0; i < 42; i++) add('building', 160 + rnd() * (WORLD_W - 320), 160 + rnd() * (WORLD_H - 320), 8 + rnd() * 18, 500 + rnd() * 2200, rnd() < 0.4 ? '#a7a99c' : '#b5b3a3');
    for (let i = 0; i < 34; i++) add('tree', 160 + rnd() * (WORLD_W - 320), 160 + rnd() * (WORLD_H - 320), 4 + rnd() * 7, 180 + rnd() * 240, '#4f6b4b');
    for (let i = 0; i < 18; i++) add('rock', 160 + rnd() * (WORLD_W - 320), 160 + rnd() * (WORLD_H - 320), 10 + rnd() * 20, 160 + rnd() * 300, '#7c8075');
  } else if (themeKey === 'jungle') {
    for (let i = 0; i < 190; i++) add('tree', 120 + rnd() * (WORLD_W - 240), 120 + rnd() * (WORLD_H - 240), 5 + rnd() * 9, 220 + rnd() * 460, rnd() < 0.5 ? '#365b3a' : '#4b7044');
    for (let i = 0; i < 26; i++) add('rock', 160 + rnd() * (WORLD_W - 320), 160 + rnd() * (WORLD_H - 320), 18 + rnd() * 34, 300 + rnd() * 700, '#677165');
    for (let i = 0; i < 12; i++) add('building', 200 + rnd() * (WORLD_W - 400), 200 + rnd() * (WORLD_H - 400), 8 + rnd() * 14, 300 + rnd() * 700, '#6e7465');
  } else if (themeKey === 'mountain') {
    const cx = WORLD_W / 2, cy = WORLD_H / 2;
    for (let i = 0; i < 15; i++) {
      let x, y, guard = 0;
      do {
        x = 260 + rnd() * (WORLD_W - 520);
        y = 260 + rnd() * (WORLD_H - 520);
        guard++;
      } while (Math.hypot(x - cx, y - cy) < 680 && guard < 20);
      add('mountain', x, y, 180 + rnd() * 260, 8400 + rnd() * 9600, i % 3 === 0 ? '#7e8178' : '#8a8b7f');
    }
    for (let i = 0; i < 34; i++) add('rock', 160 + rnd() * (WORLD_W - 320), 160 + rnd() * (WORLD_H - 320), 12 + rnd() * 26, 220 + rnd() * 420, '#777c72');
    for (let i = 0; i < 18; i++) add('tree', 160 + rnd() * (WORLD_W - 320), 160 + rnd() * (WORLD_H - 320), 4 + rnd() * 7, 160 + rnd() * 260, '#4b654a');
  } else if (themeKey === 'plains') {
    for (let i = 0; i < 58; i++) add('tree', 180 + rnd() * (WORLD_W - 360), 180 + rnd() * (WORLD_H - 360), 5 + rnd() * 7, 130 + rnd() * 190, rnd() < 0.3 ? '#5b7b4b' : '#4e7047');
    for (let i = 0; i < 18; i++) add('rock', 160 + rnd() * (WORLD_W - 320), 160 + rnd() * (WORLD_H - 320), 10 + rnd() * 22, 140 + rnd() * 280, '#807b67');
    for (let i = 0; i < 7; i++) add('building', 200 + rnd() * (WORLD_W - 400), 200 + rnd() * (WORLD_H - 400), 10 + rnd() * 14, 320 + rnd() * 520, '#8b876f');
  } else if (themeKey === 'desert') {
    for (let i = 0; i < 36; i++) add('rock', 160 + rnd() * (WORLD_W - 320), 160 + rnd() * (WORLD_H - 320), 12 + rnd() * 32, 160 + rnd() * 420, rnd() < 0.3 ? '#9b835f' : '#8d7859');
    for (let i = 0; i < 8; i++) add('building', 200 + rnd() * (WORLD_W - 400), 200 + rnd() * (WORLD_H - 400), 8 + rnd() * 13, 280 + rnd() * 560, '#987f5f');
  } else if (themeKey === 'snow') {
    for (let i = 0; i < 32; i++) add('rock', 160 + rnd() * (WORLD_W - 320), 160 + rnd() * (WORLD_H - 320), 14 + rnd() * 30, 180 + rnd() * 360, rnd() < 0.3 ? '#bcc7c1' : '#aab7b2');
    for (let i = 0; i < 28; i++) add('tree', 160 + rnd() * (WORLD_W - 320), 160 + rnd() * (WORLD_H - 320), 4 + rnd() * 7, 160 + rnd() * 280, '#405c50');
    for (let i = 0; i < 6; i++) add('building', 200 + rnd() * (WORLD_W - 400), 200 + rnd() * (WORLD_H - 400), 9 + rnd() * 14, 280 + rnd() * 520, '#8f9992');
  } else if (themeKey === 'ocean') {
    for (let i = 0; i < 9; i++) {
      let x, y, guard = 0;
      do {
        x = 180 + rnd() * (WORLD_W - 360);
        y = 180 + rnd() * (WORLD_H - 360);
        guard++;
      } while ((Math.hypot(x - 2000, y - 2000) < 620 ||
        SEA_TARGETS.some(t => Math.hypot(x - t.x, y - t.y) < 300)) && guard < 24);
      add('rock', x, y, 26 + rnd() * 52, 380 + rnd() * 900, i % 2 ? '#6f7f72' : '#5f7267');
    }
  } else if (themeKey === 'range') {
    for (let i = 0; i < 22; i++) add('rock', 180 + rnd() * (WORLD_W - 360), 180 + rnd() * (WORLD_H - 360), 12 + rnd() * 26, 150 + rnd() * 360, '#7f877a');
    for (let i = 0; i < 5; i++) add('building', 240 + rnd() * (WORLD_W - 480), 240 + rnd() * (WORLD_H - 480), 8 + rnd() * 12, 260 + rnd() * 360, '#9b9b88');
  }
  // Low solid ridge lines on every map. These are real 3D/conical colliders
  // used by collision and line-of-sight; they are not just ground texture.
  const hillProfiles = {
    city:    { n:3, min:900,  max:1800, color:'#8d9388' },
    jungle:  { n:4, min:1000, max:2200, color:'#667961' },
    mountain:{ n:3, min:2600, max:4200, color:'#7c8178' },
    plains:  { n:4, min:700,  max:1500, color:'#89926f' },
    desert:  { n:5, min:650,  max:1700, color:'#9b8867' },
    snow:    { n:4, min:700,  max:1600, color:'#a9b7b1' },
    ocean:   { n:3, min:450,  max:1100, color:'#63786c' },
    range:   { n:3, min:450,  max:900,  color:'#7e8779' }
  };
  const hills = hillProfiles[themeKey];
  if (hills) {
    for (let i = 0; i < hills.n; i++) {
      let x, y, guard = 0;
      do {
        x = 260 + rnd() * (WORLD_W - 520);
        y = 260 + rnd() * (WORLD_H - 520);
        guard++;
      } while (Math.hypot(x - 2000, y - 2000) < 620 && guard < 16);
      add('mountain', x, y, 90 + rnd() * 130, hills.min + rnd() * (hills.max - hills.min), hills.color);
    }
  }
  // The renderer also generates a ring of low-poly mountains outside the
  // center. Mirror those exact positions as collider-only entries so ground
  // vehicles never spawn inside a visual mountain and LOS cannot pass through.
  if (themeKey !== 'city' && themeKey !== 'plains') {
    const mountainRnd = mulberry32(8103 + themeKey.length * 17);
    const isOcean = themeKey === 'ocean';
    const islandCoords = [[1030, 610], [1620, 1190], [420, 1230], [2050, 430]];
    const count = isOcean ? islandCoords.length : 12;
    for (let i = 0; i < count; i++) {
      let x, y, h, radius;
      if (isOcean) {
        const c = islandCoords[i];
        x = c[0]; y = c[1];
        h = 22 + mountainRnd() * 32;
        radius = 58 + mountainRnd() * 70;
      } else {
        const angle = mountainRnd() * TAU;
        const dist = 480 + mountainRnd() * 720;
        x = WORLD_W * 0.5 + Math.cos(angle) * dist;
        y = WORLD_H * 0.5 + Math.sin(angle) * dist;
        h = themeKey === 'snow' ? 44 + mountainRnd() * 90 : 22 + mountainRnd() * 55;
        radius = (70 + mountainRnd() * 120) * 1.12;
      }
      // The visual cone is in 3D units; convert its height back to feet.
      add('mountain', x, y, radius, h / 0.022, themeKey === 'snow' ? '#d0ddd8' : '#7f8f78', true);
      // Match the renderer's extra random draw for mountain rotation.
      mountainRnd() * TAU;
    }
  }
  return list;
}

function decorateTerrain(tc, ground) {
  const c = tc.getContext('2d');
  c.imageSmoothingEnabled = false;
  for (const gv of ground) {
    jaggedBlob(c, gv.x + 4, gv.y + 8, 30, 20, 99 + gv.x, 'rgba(54,47,35,0.32)', 4);
    c.fillStyle = 'rgba(202,183,133,0.24)';
    c.fillRect(gv.x - 20, gv.y + 15, 44, 2);
    c.fillRect(gv.x + 20, gv.y - 19, 2, 38);
    c.fillStyle = 'rgba(39,46,32,0.35)';
    c.fillRect(gv.x - 27, gv.y + 6, 8, 4);
    c.fillRect(gv.x + 19, gv.y - 29, 5, 4);
    // Revetment corners.
    c.fillStyle = 'rgba(74,68,48,0.6)';
    c.fillRect(gv.x - 31, gv.y - 23, 15, 3);
    c.fillRect(gv.x + 17, gv.y - 23, 14, 3);
    c.fillRect(gv.x - 31, gv.y + 20, 15, 3);
    c.fillRect(gv.x + 17, gv.y + 20, 14, 3);
    c.fillStyle = 'rgba(205,190,142,0.18)';
    c.fillRect(gv.x - 20, gv.y + 28, 42, 2);
  }
}

function makeClouds(themeKey) {
  const rnd = mulberry32(themeKey.charCodeAt(0) * 81 + 9001);
  const clouds = [];
  const count = themeKey === 'ocean' ? 16 : 16;
  for (let i = 0; i < count; i++) {
    const sx = 42 + rnd() * 100;
    const sy = 16 + rnd() * 34;
    const puffs = [];
    const n = 7 + (rnd() * 6 | 0);
    for (let p = 0; p < n; p++) {
      puffs.push({
        dx:(rnd() - 0.5) * sx,
        dy:(rnd() - 0.5) * sy * 1.35,
        w:4 + rnd() * 15,
        h:2 + rnd() * 4
      });
    }
    clouds.push({
      x:rnd() * WORLD_W, y:rnd() * WORLD_H,
      w:sx, h:sy, alpha:(themeKey === 'ocean' ? 0.035 : 0.033) + rnd() * 0.04,
      speed:1.2 + rnd() * 3.4, puffs
    });
  }
  return clouds;
}

function makeAmbient(themeKey) {
  const list = [];
  const n = themeKey === 'snow' ? 64 : themeKey === 'desert' ? 38 : 28;
  for (let i = 0; i < n; i++) {
    list.push({
      x:Math.random() * VW, y:Math.random() * VH,
      vx:themeKey === 'desert' ? 8 + Math.random() * 18 : (Math.random() - 0.5) * 8,
      vy:themeKey === 'snow' ? 8 + Math.random() * 17 : (Math.random() - 0.5) * 4,
      z:0.35 + Math.random() * 0.8,
      ph:Math.random() * TAU,
      size:Math.random() < 0.25 ? 2 : 1
    });
  }
  return list;
}

/* ------------------------------------------------------------------ */
/* App state, input                                                    */
/* ------------------------------------------------------------------ */
let appState = 'menu';
let game = null;
let menuT = 0;
let hoverRow = -1;
let lastFrame = performance.now();
const keys = new Set();
const mouseFlight = {
  inStage:false, active:false, freeLook:false,
  x:0, y:0, px:VW * 0.5, py:VH * 0.5,
  lookYaw:0, lookPitch:0,
  aimX:0, aimSens:1,
  pointerId:null, turretPointerId:null, lastX:0, lastY:0
};
// Actual impact marker. It chases the mouse pointer; when the aircraft is
// settled the two reticles overlap, during a sharp input they separate.
const impactFlight = { px:VW * 0.5, py:VH * 0.5, x:0, y:0 };
const MOUSE_AIM_HALF_FOV = 0.84;
const SENSITIVITY_STORAGE = 'sortie0SensitivityV1';
function loadSensitivitySettings() {
  const out = { mouse:1, zoom:0.55 };
  try {
    const raw = localStorage.getItem(SENSITIVITY_STORAGE);
    if (raw) {
      const saved = JSON.parse(raw);
      if (saved && Number.isFinite(saved.mouse)) out.mouse = clamp(saved.mouse, 0.2, 2);
      if (saved && Number.isFinite(saved.zoom)) out.zoom = clamp(saved.zoom, 0.2, 1);
    }
  } catch (err) {}
  return out;
}
const initialSensitivity = loadSensitivitySettings();
let mouseSensitivity = initialSensitivity.mouse;
let zoomSensitivity = initialSensitivity.zoom;
function saveSensitivitySettings() {
  try {
    localStorage.setItem(SENSITIVITY_STORAGE, JSON.stringify({
      mouse:+mouseSensitivity.toFixed(2),
      zoom:+zoomSensitivity.toFixed(2)
    }));
  } catch (err) {}
  saveCurrentWorldSnapshot();
}
function syncSensitivityUi() {
  if (ui.mouseSensSlider) ui.mouseSensSlider.value = Math.round(mouseSensitivity * 100);
  if (ui.mouseSensValue) ui.mouseSensValue.textContent = `${Math.round(mouseSensitivity * 100)}%`;
  if (ui.zoomSensSlider) ui.zoomSensSlider.value = Math.round(zoomSensitivity * 100);
  if (ui.zoomSensValue) ui.zoomSensValue.textContent = `${Math.round(zoomSensitivity * 100)}%`;
}
function initSensitivityControls() {
  syncSensitivityUi();
  if (ui.mouseSensSlider) {
    ui.mouseSensSlider.addEventListener('input', () => {
      mouseSensitivity = clamp((Number(ui.mouseSensSlider.value) || 100) / 100, 0.2, 2);
      if (ui.mouseSensValue) ui.mouseSensValue.textContent = `${Math.round(mouseSensitivity * 100)}%`;
      saveSensitivitySettings();
    });
  }
  if (ui.zoomSensSlider) {
    ui.zoomSensSlider.addEventListener('input', () => {
      zoomSensitivity = clamp((Number(ui.zoomSensSlider.value) || 55) / 100, 0.2, 1);
      if (ui.zoomSensValue) ui.zoomSensValue.textContent = `${Math.round(zoomSensitivity * 100)}%`;
      saveSensitivitySettings();
    });
  }
  if (ui.sensitivityReset) {
    ui.sensitivityReset.addEventListener('click', () => {
      mouseSensitivity = 1;
      zoomSensitivity = 0.55;
      syncSensitivityUi();
      saveSensitivitySettings();
      Sound.select();
    });
  }
}
let cameraWorldYaw = 0;
let cameraPitch = 0;
function mouseAimOffset(sensitivity = 1) {
  const rawX = mouseFlight.aimX !== undefined ? mouseFlight.aimX : mouseFlight.x;
  return Math.atan(clamp(rawX, -1, 1) * Math.tan(MOUSE_AIM_HALF_FOV) * clamp(sensitivity, 0.08, 3));
}

function resetMouseFlight() {
  if (mouseFlight.pointerId !== null && ui.gameStage) {
    try { ui.gameStage.releasePointerCapture(mouseFlight.pointerId); } catch (err) {}
  }
  mouseFlight.inStage = false;
  mouseFlight.active = false;
  mouseFlight.freeLook = false;
  mouseFlight.x = 0;
  mouseFlight.y = 0;
  mouseFlight.px = VW * 0.5;
  mouseFlight.py = VH * 0.5;
  impactFlight.px = VW * 0.5;
  impactFlight.py = VH * 0.5;
  impactFlight.x = 0;
  impactFlight.y = 0;
  mouseFlight.lookYaw = 0;
  mouseFlight.lookPitch = 0;
  mouseFlight.aimX = 0;
  mouseFlight.aimSens = 1;
  mouseFlight.pointerId = null;
  mouseFlight.turretPointerId = null;
  if (Scene3D && typeof Scene3D.setCameraOrbit === 'function') Scene3D.setCameraOrbit(0, 0);
  if (Scene3D && typeof Scene3D.setZoomHold === 'function') Scene3D.setZoomHold(false);
  if (Scene3D && typeof Scene3D.setTurretView === 'function') Scene3D.setTurretView(false);
}

const MENU_ROW_X = 102;
const MENU_ROW_Y = 100;
const MENU_ROW_W = 276;
const MENU_ROW_H = 25;
const MENU_ROW_GAP = 27;
const MENU_ROWS = MODE_ORDER.map((mode, i) => ({
  x:MENU_ROW_X,
  y:MENU_ROW_Y + i * MENU_ROW_GAP,
  w:MENU_ROW_W,
  h:MENU_ROW_H,
  mode
}));

const MOVE_CODES = ['KeyW','KeyA','KeyS','KeyD','ArrowUp','ArrowDown','ArrowLeft','ArrowRight','ShiftLeft','ShiftRight'];
function isDown(...codes) {
  for (const c of codes) if (keys.has(c)) return true;
  return false;
}

const KEYBIND_DEFAULTS = {
  climb:['KeyW', 'ArrowUp'],
  dive:['KeyS', 'ArrowDown'],
  left:['KeyA', 'ArrowLeft'],
  right:['KeyD', 'ArrowRight'],
  throttleUp:['Digit1', null],
  throttleDown:['Digit2', null],
  afterburner:['Digit3', 'ShiftLeft'],
  cannon:['MouseLeft', null],
  secondary:['Space', null],
  bomb:['MouseRight', null],
  missile:['KeyF', null],
  flares:['KeyC', null],
  look:['MouseMiddle', null],
  zoomHold:['AltLeft', null],
  pause:['Escape', null],
  restart:['KeyR', null],
  hangar:['Enter', null],
  mute:['KeyM', null]
};
const KEYBIND_META = {
  climb:{ label:'爬升', hint:'拉机头 / 爬高' },
  dive:{ label:'俯冲', hint:'压机头 / 降高' },
  left:{ label:'左转', hint:'向左压坡度' },
  right:{ label:'右转', hint:'向右压坡度' },
  throttleUp:{ label:'加速', hint:'按住推油门' },
  throttleDown:{ label:'减速', hint:'按住收油门 / 减速' },
  afterburner:{ label:'加力', hint:'按住加力 / 自动推满油门' },
  cannon:{ label:'主武器', hint:'机炮 / 重轰自卫炮塔' },
  secondary:{ label:'副武器', hint:'火箭 / 弹舱 / 炸弹' },
  bomb:{ label:'精确投弹', hint:'右键单发炸弹' },
  missile:{ label:'导弹发射', hint:'锁定后发射 / 需在框内' },
  flares:{ label:'热诱弹', hint:'脱锁 / 反制导弹' },
  look:{ label:'自由视角', hint:'按住拖拽观察' },
  zoomHold:{ label:'放大镜 Zoom', hint:'按住拉近 / 降低灵敏度' },
  pause:{ label:'暂停', hint:'暂停 / 继续飞行' },
  restart:{ label:'重新开始', hint:'暂停或结算界面' },
  hangar:{ label:'返回机库', hint:'暂停或结算界面' },
  mute:{ label:'静音', hint:'声音与 BGM 开关' }
};
const KEYBIND_ORDER = Object.keys(KEYBIND_DEFAULTS);
const KEYBIND_STORAGE = 'microAcesKeybindsV3';
let keybindOpen = false;
let tutorialOpen = false;
let keybindListening = null;
let keybindMouseCaptureAt = 0;

function keyLabel(code) {
  if (!code) return '--';
  const special = {
    Space:'SPACE', Escape:'ESC', ShiftLeft:'SHIFT', ShiftRight:'SHIFT',
    ControlLeft:'CTRL', ControlRight:'CTRL', AltLeft:'ALT', AltRight:'ALT',
    ArrowUp:'↑', ArrowDown:'↓', ArrowLeft:'←', ArrowRight:'→',
    Enter:'ENTER', Backspace:'BACK', Tab:'TAB', Equal:'=', Minus:'-',
    MouseLeft:'左键', MouseRight:'右键', MouseMiddle:'中键',
    Mouse4:'侧键1', Mouse5:'侧键2', WheelUp:'滚轮↑', WheelDown:'滚轮↓'
  };
  if (special[code]) return special[code];
  if (code.startsWith('Key')) return code.slice(3);
  if (code.startsWith('Digit')) return code.slice(5);
  if (code.startsWith('Numpad')) return 'NUM' + code.slice(6);
  if (code.startsWith('Mouse')) return 'M' + code.slice(5);
  return code.toUpperCase();
}

const MOUSE_CODES = ['MouseLeft', 'MouseMiddle', 'MouseRight', 'Mouse4', 'Mouse5'];
function mouseCodeFromButton(button) {
  return MOUSE_CODES[button] || ('Mouse' + button);
}

function loadKeybinds() {
  const out = {};
  for (const action of KEYBIND_ORDER) out[action] = KEYBIND_DEFAULTS[action].slice();
  try {
    const raw = localStorage.getItem(KEYBIND_STORAGE);
    if (raw) {
      const saved = JSON.parse(raw);
      for (const action of KEYBIND_ORDER) {
        if (!saved || saved[action] === undefined) continue;
        if (Array.isArray(saved[action])) {
          out[action] = [0, 1].map(i =>
            typeof saved[action][i] === 'string' && saved[action][i] ? saved[action][i] : null
          );
        } else if (typeof saved[action] === 'string' && saved[action]) {
          // Migrate the old single-binding format, keeping the default alternate.
          out[action][0] = saved[action];
        }
      }
    }
  } catch (err) {}
  return out;
}
let keybinds = loadKeybinds();

function saveKeybinds() {
  try { localStorage.setItem(KEYBIND_STORAGE, JSON.stringify(keybinds)); } catch (err) {}
  saveCurrentWorldSnapshot();
}

function primaryCode(action) {
  const codes = keybinds[action] || [];
  return codes[0] || codes[1] || '';
}

function isCodeForAction(action, code) {
  return (keybinds[action] || []).includes(code);
}

function isActionDown(action) {
  const codes = keybinds[action] || [];
  return codes.some(code => !!code && keys.has(code));
}

function actionsForCode(code) {
  return KEYBIND_ORDER.filter(action => isCodeForAction(action, code));
}

function assignKeybind(action, slot, code) {
  if (!keybinds[action] || slot < 0 || slot > 1 || !code) return;
  const old = keybinds[action][slot];
  let conflict = null;
  for (const other of KEYBIND_ORDER) {
    for (let i = 0; i < 2; i++) {
      if (other === action && i === slot) continue;
      if (keybinds[other][i] === code) { conflict = { action:other, slot:i }; break; }
    }
    if (conflict) break;
  }
  keybinds[action][slot] = code;
  if (conflict) keybinds[conflict.action][conflict.slot] = old || null;
}

function updateKeyHints() {
  document.querySelectorAll('[data-key-action]').forEach(el => {
    const action = el.getAttribute('data-key-action');
    const code = primaryCode(action);
    if (code) el.textContent = keyLabel(code);
  });
  if (ui.missileKeyLabel) ui.missileKeyLabel.textContent = keyLabel(primaryCode('missile'));
}
function clearKeys() {
  keys.clear();
}

function initAudioIfNeeded() {
  Sound.init();
}
function toggleMute() {
  initAudioIfNeeded();
  Sound.setMuted(!Sound.muted);
  updateSoundButton();
  if (game && appState === 'playing') {
    showToast(Sound.muted ? '声音已关闭' : '声音已开启', `按 ${keyLabel(primaryCode('mute'))} 可随时切换`, '#b9e5d0', 1.4);
  }
}
function pointerToCanvas(e) {
  const r = canvas.getBoundingClientRect();
  return {
    x:(e.clientX - r.left) * VW / r.width,
    y:(e.clientY - r.top) * VH / r.height
  };
}
function menuRowAt(p) {
  for (let i = 0; i < MENU_ROWS.length; i++) {
    const r = MENU_ROWS[i];
    if (p.x >= r.x && p.x <= r.x + r.w && p.y >= r.y && p.y <= r.y + r.h) return i;
  }
  return -1;
}

function triggerBoundAction(action) {
  if (game && game.player && game.player.repairActive &&
      ['cannon', 'secondary', 'bomb', 'missile', 'flares'].includes(action)) {
    return;
  }
  switch (action) {
    case 'cannon':
      if (appState === 'playing') {
        const p = game.player;
        if (p && p.roleClass === 'heavy') {
          if (!p.turretActive) p.turretAngle = p.heading + Math.PI;
          p.turretActive = true;
          firePlayerTurret();
        } else {
          firePlayerCannon();
        }
      }
      break;
    case 'secondary':
      if (appState === 'playing') fireRoleSecondary();
      break;
    case 'bomb':
      if (appState === 'playing') {
        const p = game.player;
        if (p && p.hasBombs) dropPlayerBomb('single');
      }
      break;
    case 'missile':
      if (appState === 'playing') tryFireMissile();
      break;
    case 'flares':
      if (appState === 'playing') dropPlayerFlares();
      break;
    case 'pause':
      if (appState === 'playing') pauseGame();
      else if (appState === 'paused') resumeGame();
      break;
    case 'mute':
      toggleMute();
      break;
    case 'restart':
      if (appState === 'paused' || appState === 'ended') restartGame();
      break;
    case 'hangar':
      if (appState === 'paused' || appState === 'ended') returnToMenu();
      break;
    default:
      break;
  }
}

function onKeyDown(e) {
  if (storyOpen) {
    if (e.code === 'Escape' || e.code === 'Enter' || e.code === 'Space') {
      e.preventDefault();
      finishStory();
    }
    return;
  }
  if (worldOpen) {
    if (e.code === 'Escape') {
      e.preventDefault();
      closeWorldScreen();
    }
    return;
  }
  if (resetConfirmOpen) {
    if (e.code === 'Escape') {
      e.preventDefault();
      closeResetConfirm();
    }
    return;
  }
  if (tutorialOpen) {
    if (e.code === 'Escape' || e.code === 'Enter') {
      e.preventDefault();
      closeTutorial();
    }
    return;
  }
  if (profileOpen) return;
  if (e.code === 'F2') {
    e.preventDefault();
    toggleDebugPanel();
    return;
  }
  if (researchOpen) {
    if (e.code === 'Escape' || e.code === 'Backspace') {
      e.preventDefault();
      closeResearchScreen();
    }
    return;
  }
  if (keybindOpen) return;
  const code = e.code;
  const blocked = ['ArrowUp','ArrowDown','ArrowLeft','ArrowRight','Space','AltLeft','AltRight'].includes(code);
  if (blocked) e.preventDefault();

  if (isCodeForAction('mute', code) && !e.repeat) {
    toggleMute();
    return;
  }

  if (appState === 'menu') {
    const idx = ['Digit1','Digit2','Digit3','Digit4','Digit5','Digit6'].indexOf(code);
    if (idx >= 0 && !e.repeat) {
      e.preventDefault();
      openPlaneSelect(MODE_ORDER[idx]);
    }
    return;
  }

  if (appState === 'planeSelect') {
    if (code === 'Escape' || code === 'Backspace') {
      e.preventDefault();
      closePlaneSelect();
      return;
    }
    if (code === 'Enter') {
      e.preventDefault();
      launchSelectedAircraft();
      return;
    }
    const idx = ['Digit1','Digit2','Digit3'].indexOf(code);
    if (idx >= 0 && !e.repeat) {
      e.preventDefault();
      selectEra(ERA_ORDER[idx]);
      return;
    }
    if ((code === 'ArrowLeft' || code === 'ArrowRight') && !e.repeat) {
      e.preventDefault();
      cycleAircraft(code === 'ArrowRight' ? 1 : -1);
      return;
    }
    if ((code === 'ArrowUp' || code === 'ArrowDown') && !e.repeat) {
      e.preventDefault();
      const cur = ERA_ORDER.indexOf(selectedEraKey);
      const next = (cur + (code === 'ArrowDown' ? 1 : ERA_ORDER.length - 1)) % ERA_ORDER.length;
      selectEra(ERA_ORDER[next]);
    }
    return;
  }

  if (appState === 'playing') {
    const actions = actionsForCode(code);
    if (actions.includes('pause') && !e.repeat) {
      e.preventDefault();
      pauseGame();
      return;
    }
    if (!e.repeat) keys.add(code);
    if (blocked) e.preventDefault();
    if (!e.repeat) {
      for (const action of actions) {
        if (['cannon', 'secondary', 'bomb', 'missile', 'flares'].includes(action)) {
          triggerBoundAction(action);
        }
      }
    }
    return;
  }

  if (appState === 'paused') {
    const actions = actionsForCode(code);
    if (actions.includes('pause') && !e.repeat) {
      e.preventDefault();
      resumeGame();
    } else if (actions.includes('restart') && !e.repeat) {
      e.preventDefault();
      restartGame();
    } else if (actions.includes('hangar') && !e.repeat) {
      e.preventDefault();
      returnToMenu();
    }
    return;
  }

  if (appState === 'ended') {
    if (!game || game.endTime < game.overlayDelay) return;
    const actions = actionsForCode(code);
    if (actions.includes('restart') && !e.repeat) {
      e.preventDefault();
      restartGame();
    } else if (actions.includes('hangar') && !e.repeat) {
      e.preventDefault();
      returnToMenu();
    } else {
      const idx = ['Digit1','Digit2','Digit3','Digit4','Digit5','Digit6'].indexOf(code);
      if (idx >= 0 && !e.repeat) {
        e.preventDefault();
        openPlaneSelect(MODE_ORDER[idx]);
      }
    }
  }
}

function onKeyUp(e) {
  keys.delete(e.code);
  if (['ArrowUp','ArrowDown','ArrowLeft','ArrowRight','Space','AltLeft','AltRight'].includes(e.code)) e.preventDefault();
}

window.addEventListener('keydown', onKeyDown);
window.addEventListener('keyup', onKeyUp);
function clearInputState() {
  clearKeys();
  if (mouseFlight.pointerId !== null && ui.gameStage) {
    try { ui.gameStage.releasePointerCapture(mouseFlight.pointerId); } catch (err) {}
  }
  mouseFlight.pointerId = null;
  mouseFlight.freeLook = false;
  mouseFlight.active = false;
  mouseFlight.inStage = false;
}
window.addEventListener('blur', clearInputState);

canvas.addEventListener('pointermove', e => {
  if (appState !== 'menu') {
    hoverRow = -1;
    canvas.style.cursor = appState === 'playing' ? 'crosshair' : 'default';
    return;
  }
  const row = menuRowAt(pointerToCanvas(e));
  hoverRow = row;
  canvas.style.cursor = row >= 0 ? 'pointer' : 'default';
});
canvas.addEventListener('pointerleave', () => {
  hoverRow = -1;
});
canvas.addEventListener('pointerdown', e => {
  initAudioIfNeeded();
  if (appState === 'menu') {
    const row = menuRowAt(pointerToCanvas(e));
    if (row >= 0) startGame(MENU_ROWS[row].mode);
    canvas.focus({ preventScroll:true });
  } else if (appState === 'paused') {
    // Clicking the dark pause overlay resumes, but only outside the option text.
    const p = pointerToCanvas(e);
    if (p.y > 80 && p.y < 220) resumeGame();
  } else if (appState === 'ended') {
    const p = pointerToCanvas(e);
    if (game && game.endTime >= game.overlayDelay && p.y > 200) restartGame();
  }
});

/* ------------------------------------------------------------------ */
/* Game construction                                                   */
/* ------------------------------------------------------------------ */
const HEAVY_BOMBER_KEYS = new Set(['b17', 'b29', 'b52', 'b2', 'lancaster', 'b24', 'tu160']);
const ATTACKER_KEYS = new Set([
  'a10','su25','ju87','sbd','d3a','a6','harrier','su34','f117','pe2','hawk_typhoon'
]);
function getAircraftRole(plane) {
  const key = plane && plane.key;
  const heavy = HEAVY_BOMBER_KEYS.has(key);
  const attacker = ATTACKER_KEYS.has(key);
  const ww2 = !!plane && plane.era === 'ww2';
  return {
    heavy, attacker, ww2,
    roleClass: heavy ? 'heavy' : attacker ? 'attack' : ww2 ? 'ww2' : 'fighter'
  };
}
function getPlaneLoadout(plane) {
  const role = getAircraftRole(plane);
  let missiles = plane.missiles || 0;
  let flares = plane.flares || 0;
  let bombs = 0;
  let rockets = 0;
  let turret = false;
  if (role.heavy) {
    missiles = 0;
    flares = 0;
    turret = true;
    bombs = plane.key === 'b52' ? 24 : plane.key === 'b29' ? 20 : plane.key === 'b2' ? 12 : 16;
  } else if (role.attacker) {
    missiles = 0;
    flares = 0;
    rockets = 12;
    bombs = 4;
  } else if (role.ww2) {
    missiles = 0;
    flares = 0;
    bombs = 4;
  }
  return {
    ...role, missiles, flares, bombs, rockets, turret,
    secondaryKind: role.heavy ? 'bombRack' : role.attacker ? 'rocket' : role.ww2 ? 'bomb' : 'none'
  };
}

const MODULE_DEFS = {
  engine:{ label:'引擎', factor:0.32 },
  wing:{ label:'机翼', factor:0.28 },
  weapons:{ label:'火控', factor:0.23 },
  avionics:{ label:'航电', factor:0.18 },
  tail:{ label:'尾翼', factor:0.20 }
};
function createModules(maxHp) {
  const out = {};
  for (const key of Object.keys(MODULE_DEFS)) {
    const max = Math.max(12, Math.round(maxHp * MODULE_DEFS[key].factor));
    out[key] = { hp:max, max, destroyed:false };
  }
  return out;
}
function moduleRatio(owner, key) {
  const m = owner && owner.modules && owner.modules[key];
  if (!m) return 1;
  return clamp(m.hp / Math.max(1, m.max), 0, 1);
}
function chooseImpactModule(owner, impact, source) {
  if (!owner || !owner.modules || !impact) return null;
  let fromX = Number.isFinite(impact.fromX) ? impact.fromX : null;
  let fromY = Number.isFinite(impact.fromY) ? impact.fromY : null;
  if (fromX === null || fromY === null) {
    if (Number.isFinite(impact.vx) || Number.isFinite(impact.vy)) {
      fromX = owner.x - (impact.vx || 0) * 0.35;
      fromY = owner.y - (impact.vy || 0) * 0.35;
    } else {
      fromX = owner.x;
      fromY = owner.y;
    }
  }
  const rel = wrapAngle(Math.atan2(fromY - owner.y, fromX - owner.x) - owner.heading);
  const front = Math.cos(rel);
  const altDelta = (Number.isFinite(impact.fromAlt) ? impact.fromAlt
    : Number.isFinite(impact.alt) ? impact.alt : owner.alt) - owner.alt;
  let pools;
  if (front > 0.36) pools = ['avionics','weapons','engine'];
  else if (front < -0.36) pools = ['tail','engine','wing'];
  else pools = ['wing','weapons','engine'];
  if (source === 'missile') pools = ['engine','tail'].concat(pools);
  if (altDelta < -1600) pools = ['engine','wing'].concat(pools);
  if (altDelta > 1600) pools = ['avionics','wing'].concat(pools);
  const available = pools.filter(key => owner.modules[key] && !owner.modules[key].destroyed);
  if (!available.length) return null;
  return available[(Math.random() * available.length) | 0];
}

function applyModuleDamage(owner, amount, source, isPlayer, preferredKey = null) {
  if (!owner || !owner.modules || amount <= 0) return null;
  const pools = source === 'missile'
    ? ['engine','wing','avionics','weapons','tail']
    : source === 'flak'
      ? ['wing','engine','tail']
      : ['wing','engine','tail','weapons'];
  let key = preferredKey && owner.modules[preferredKey] ? preferredKey
    : pools[(Math.random() * pools.length) | 0];
  const mod = owner.modules[key];
  if (!mod || mod.destroyed) return key;
  const scale = source === 'missile' ? 0.82 : source === 'cannon' ? 0.42 : 0.55;
  mod.hp = Math.max(0, mod.hp - Math.max(2, amount * scale));
  if (mod.hp <= 0) {
    mod.destroyed = true;
    if (isPlayer) {
      showToast(`${MODULE_DEFS[key].label}模块损坏`, key === 'engine' ? '推力下降，注意黑烟和速度'
        : key === 'weapons' ? '机炮/导弹火控失效'
        : key === 'avionics' ? '锁定距离和导引头性能下降'
        : key === 'wing' ? '滚转和转向能力下降'
        : '俯仰和尾翼控制下降', '#ff9c82', 2.8);
      Sound.moduleBreak();
      game.shake = Math.max(game.shake, 1.6);
    } else {
      addFloater(owner.x, owner.y - 16, `${MODULE_DEFS[key].label} FAIL`, '#ffb08d');
    }
  }
  return key;
}
function createPlayer(def, aircraft) {
  const plane = aircraft || currentAircraft();
  const maxHp = Math.round(plane.hp);
  const loadout = getPlaneLoadout(plane);
  return {
    kind:'player', side:'player', id:'YOU',
    x:def.x, y:def.y, heading:def.heading, speed:def.speed * plane.speed, alt:def.alt,
    temp:44, engineHealth:100, hp:maxHp, maxHp,
    throttle:1, throttleSpool:1,
    modules:createModules(maxHp),
    roleClass:loadout.roleClass,
    secondaryKind:loadout.secondaryKind,
    hasTurret:loadout.turret,
    hasBombs:loadout.bombs > 0,
    hasRockets:loadout.rockets > 0,
    missileCapable:loadout.missiles > 0,
    flareCapable:loadout.flares > 0,
    missiles:loadout.missiles, maxMissiles:loadout.missiles,
    flares:loadout.flares, maxFlares:loadout.flares,
    bombs:loadout.bombs, maxBombs:loadout.bombs,
    rockets:loadout.rockets, maxRockets:loadout.rockets,
    bombCooldown:0, rocketCooldown:0, bombRipple:0, aimPitch:0, mousePitch:0,
    turretActive:false, turretAngle:def.heading + Math.PI, turretCooldown:0,
    repairActive:false, repairTime:0, repairTotal:REPAIR_TIME,
    repairSafe:0, repairCooldown:0, enemyLocked:false,
    lastHitModule:null, lastHitTime:-99,
    obstacleCooldown:0,
    cannon:plane.cannon, maxCannon:plane.cannon,
    eraKey:plane.era, planeKey:plane.key, planeName:plane.name,
    speedMult:plane.speed, turnMult:plane.turn,
    gunDamage:7 * plane.firepower * (loadout.roleClass === 'attack' ? 1.55 : 1),
    gunCooldown:0, missileCooldown:0, flareCooldown:0, lockDenyCooldown:0,
    vs:0, bank:0, ab:false, stall:false, alive:true,
    hitFlash:0, trailCooldown:0, smokeCooldown:0,
    outOfBounds:false, borderCooldown:0,
    overheatWarned:false, stallWarned:false, emptyGunWarned:false,
    vx:0, vy:0
  };
}

function nextHostileId(prefix) {
  game.idCounter++;
  return prefix + pad(game.idCounter, 2);
}

function pickEnemyAircraft(excludeKeys = []) {
  const player = (game && game.aircraft) || currentAircraft();
  const poolEra = AIRCRAFT_BY_ERA[player.era] || [];
  const excluded = new Set(excludeKeys);
  const eligible = p => p.key !== player.key && !excluded.has(p.key);
  const inRange = p => p.tier >= player.tierLow && p.tier <= player.tierHigh;
  let pool = poolEra.filter(p => eligible(p) && inRange(p));
  if (!pool.length) {
    pool = poolEra.filter(p => eligible(p) && Math.abs(p.tier - player.tier) <= 2);
  }
  if (!pool.length) pool = poolEra.filter(eligible);
  if (!pool.length) pool = poolEra.filter(p => p.key !== player.key);
  if (!pool.length) return player;
  return pool[Math.floor(Math.random() * pool.length)];
}

function createDrone(x, y, alt, heading, excludeKeys = []) {
  const plane = pickEnemyAircraft(excludeKeys);
  return {
    kind:'drone', side:'enemy', type:'drone', code:'DRN',
    id:nextHostileId('D'),
    x, y, alt, heading, speed:124 + rand(0, 20),
    hp:26, maxHp:26, radius:7, score:100, alive:true, dead:false,
    baseHeading:heading, phase:rand(0, TAU), baseAlt:alt,
    hitFlash:0, smokeCooldown:0, vx:0, vy:0,
    aircraft:plane, planeKey:plane.key, planeName:plane.name, tier:plane.tier,
    isTarget:true
  };
}

function createFighter(x, y, alt, heading, excludeKeys = []) {
  const plane = pickEnemyAircraft(excludeKeys);
  const hp = Math.round(plane.hp * 0.8);
  const enemyLoadout = getPlaneLoadout(plane);
  return {
    kind:'fighter', side:'enemy', type:'fighter', code:'FTR',
    id:nextHostileId('F'),
    x, y, alt, heading, speed:(390 + rand(0, 25)) * plane.speed,
    hp, maxHp:hp, radius:8, score:180, alive:true, dead:false,
    modules:createModules(hp),
    gunCooldown:1.2 + rand(0, 1.2), gunBurst:0, gunShotCooldown:0,
    missileCooldown:4.5 + rand(0, 4.5),
    missileCount:game && game.mode === 'bvr'
      ? 4
      : (enemyLoadout.missiles > 0 ? Math.max(1, Math.min(8, Math.round(enemyLoadout.missiles * 0.6))) : 0),
    flareCooldown:0, flares:enemyLoadout.flares > 0 ? Math.max(1, Math.min(6, Math.round(enemyLoadout.flares * 0.6))) : 0,
    evadeTimer:0, evadeDir:1,
    altBias:rand(-2400, 2400), phase:rand(0, TAU),
    hitFlash:0, smokeCooldown:0, burstDamage:0,
    eraKey:plane.era, planeKey:plane.key, planeName:plane.name,
    aircraft:plane, tier:plane.tier,
    speedMult:plane.speed, turnMult:plane.turn,
    gunDamage:3.8 * plane.firepower,
    vx:0, vy:0
  };
}

function createGroundVehicle(data) {
  const isSam = data.type === 'sam';
  return {
    kind:'ground', side:'enemy', type:data.type, code:isSam ? 'SAM' : 'AAA',
    id:isSam ? 'S' : 'A',
    x:data.x, y:data.y, alt:0, heading:rand(-Math.PI, Math.PI),
    spawnX:data.x, spawnY:data.y, speed:isSam ? 8 : 13,
    waypointX:data.x, waypointY:data.y, moveCooldown:rand(0.5, 2.0),
    hp:isSam ? 78 : 56, maxHp:isSam ? 78 : 56,
    radius:11, score:isSam ? 260 : 210, alive:true, dead:false,
    fireCooldown:isSam ? 3.2 + rand(0, 2.4) : 1.4 + rand(0, 1.7),
    // Enemy ground missile racks mirror the player's missile capability.
    hasMissileRack:true,
    samCooldown:isSam ? 2.8 + rand(0, 1.8) : 4.8 + rand(0, 2.4),
    turretAngle:rand(-Math.PI, Math.PI),
    hitFlash:0, smokeCooldown:0, vx:0, vy:0
  };
}

function createShip(data) {
  const isDestroyer = data.type === 'destroyer';
  return {
    kind:'ground', side:'enemy', naval:true,
    type:data.type, code:isDestroyer ? 'DD' : 'PC',
    id:nextHostileId('V'),
    x:data.x, y:data.y, alt:0,
    heading:data.heading || rand(-0.15, 0.15),
    speed:isDestroyer ? 4.6 : 6.2,
    hp:isDestroyer ? 132 : 88, maxHp:isDestroyer ? 132 : 88,
    radius:isDestroyer ? 26 : 20, score:isDestroyer ? 420 : 320,
    alive:true, dead:false,
    fireCooldown:isDestroyer ? 2.2 + rand(0, 1.8) : 1.4 + rand(0, 1.4),
    hasMissileRack:true,
    samCooldown:isDestroyer ? 3.0 + rand(0, 1.5) : 4.4 + rand(0, 2.0),
    turretAngle:rand(-Math.PI, Math.PI),
    hitFlash:0, smokeCooldown:0, wakeCooldown:0,
    phase:rand(0, TAU), vx:0, vy:0
  };
}

function groundPointBlocked(x, y, radius, ignore = null) {
  if (!game) return true;
  if (x < 110 || x > WORLD_W - 110 || y < 110 || y > WORLD_H - 110) return true;
  for (const o of game.obstacles || []) {
    const base = (o.radius || 10) * (o.type === 'mountain' ? 1.28 : 1);
    const pad = base + radius + 4;
    if (dist(x, y, o.x, o.y) < pad) return true;
  }
  for (const other of game.ground || []) {
    if (!other || other === ignore || other.dead) continue;
    if (dist(x, y, other.x, other.y) < radius + other.radius + 8) return true;
  }
  return false;
}
function navalPointBlocked(x, y, radius, ignore = null) {
  if (!game) return true;
  if (x < 130 || x > WORLD_W - 130 || y < 130 || y > WORLD_H - 130) return true;
  for (const o of game.obstacles || []) {
    const base = (o.radius || 10) * (o.type === 'mountain' ? 1.34 : 1.18);
    if (dist(x, y, o.x, o.y) < base + radius + 5) return true;
  }
  for (const other of game.ground || []) {
    if (!other || other === ignore || other.dead) continue;
    if (dist(x, y, other.x, other.y) < radius + other.radius + 12) return true;
  }
  return false;
}
function placeNavalUnit(gv) {
  if (!navalPointBlocked(gv.x, gv.y, gv.radius)) return true;
  const sx = gv.x, sy = gv.y;
  for (let i = 1; i <= 90; i++) {
    const a = i * 2.399;
    const r = i * 10;
    const x = clamp(sx + Math.cos(a) * r, 140, WORLD_W - 140);
    const y = clamp(sy + Math.sin(a) * r, 140, WORLD_H - 140);
    if (!navalPointBlocked(x, y, gv.radius)) { gv.x = x; gv.y = y; return true; }
  }
  return false;
}
function placeGroundVehicle(gv) {
  if (!groundPointBlocked(gv.x, gv.y, gv.radius)) {
    gv.spawnX = gv.x; gv.spawnY = gv.y;
    return true;
  }
  const sx = gv.x, sy = gv.y;
  for (let i = 1; i <= 90; i++) {
    const a = i * 2.399;
    const r = i * 9;
    const x = clamp(sx + Math.cos(a) * r, 120, WORLD_W - 120);
    const y = clamp(sy + Math.sin(a) * r, 120, WORLD_H - 120);
    if (!groundPointBlocked(x, y, gv.radius)) {
      gv.x = x; gv.y = y; gv.spawnX = x; gv.spawnY = y;
      return true;
    }
  }
  return false;
}
function chooseGroundWaypoint(gv) {
  for (let i = 0; i < 24; i++) {
    const a = rand(0, TAU);
    const r = rand(70, 260);
    const x = clamp(gv.spawnX + Math.cos(a) * r, 120, WORLD_W - 120);
    const y = clamp(gv.spawnY + Math.sin(a) * r, 120, WORLD_H - 120);
    if (!groundPointBlocked(x, y, gv.radius, gv)) {
      gv.waypointX = x;
      gv.waypointY = y;
      gv.moveCooldown = rand(6, 13);
      return;
    }
  }
  gv.waypointX = gv.x;
  gv.waypointY = gv.y;
  gv.moveCooldown = 3;
}
function updateLandVehicle(gv, dt) {
  gv.moveCooldown -= dt;
  if (gv.moveCooldown <= 0 || dist(gv.x, gv.y, gv.waypointX, gv.waypointY) < 24) {
    chooseGroundWaypoint(gv);
  }
  const desired = Math.atan2(gv.waypointY - gv.y, gv.waypointX - gv.x);
  gv.heading = turnToward(gv.heading, desired, clamp(dt * 0.72, 0, 0.12));
  gv.vx = Math.cos(gv.heading) * gv.speed;
  gv.vy = Math.sin(gv.heading) * gv.speed;
  const nx = gv.x + gv.vx * dt;
  const ny = gv.y + gv.vy * dt;
  if (groundPointBlocked(nx, ny, gv.radius + 2, gv)) {
    gv.heading += 1.15;
    gv.moveCooldown = Math.min(gv.moveCooldown, 0.35);
    return;
  }
  gv.x = nx;
  gv.y = ny;
}

function roleControlHint(plane, modeKey) {
  if (modeKey === 'bvr') return 'BVR 超视距 · F 导弹 · 2 KM 内左键机炮 · C 热诱弹 · Alt 放大';
  const role = getAircraftRole(plane);
  if (role.heavy) return '左键自卫炮塔 · Space弹舱连投 · 右键精确投弹 · Alt放大';
  if (role.attacker) return '左键重机炮 · Space火箭弹 · 右键低空投弹 · Alt放大';
  if (role.ww2) return '左键机炮 · Space炸弹 · 右键投弹 · Alt放大';
  return '左键机炮 · Space机炮 · F红外弹 · C热诱弹 · 右键/Alt放大';
}

function startGame(modeKey) {
  const def = MODES[modeKey];
  if (!def || !profileChosen || storyOpen) return;
  closeResearchScreen();
  const isBvr = modeKey === 'bvr';
  WORLD_W = isBvr ? BVR_WORLD_SIZE : DEFAULT_WORLD_SIZE;
  WORLD_H = isBvr ? BVR_WORLD_SIZE : DEFAULT_WORLD_SIZE;
  document.body.classList.toggle('is-bvr', isBvr);
  if (ui.radarCanvas) {
    ui.radarCanvas.width = isBvr ? 360 : 180;
    ui.radarCanvas.height = isBvr ? 150 : 180;
  }
  if (Scene3D && typeof Scene3D.setWorldSize === 'function') Scene3D.setWorldSize(WORLD_W, WORLD_H);
  const mapDef = MAP_DEFS[selectedMapKey] || MAP_DEFS[def.theme] || MAP_DEFS.ocean;
  const gameDef = { ...def, theme:mapDef.theme, mapKey:mapDef.key, mapLabel:mapDef.label };
  if (!Scene3D) {
    showFatalError('3D 渲染器没有初始化，游戏无法起飞。');
    return;
  }
  initAudioIfNeeded();
  Sound.select();
  Sound.engine(0, false, false);
  clearKeys();
  resetMouseFlight();
  mouseFlight.inStage = true;
  mouseFlight.active = true;
  mouseFlight.px = VW * 0.5;
  mouseFlight.py = VH * 0.5;
  impactFlight.px = VW * 0.5;
  impactFlight.py = VH * 0.5;
  impactFlight.x = 0;
  impactFlight.y = 0;
  const plane = currentAircraft();
  const era = ERAS[plane.era] || ERAS.modern;
  const p = createPlayer(gameDef.player, plane);
  // Attack sorties start nose-down toward the ground picture instead of
  // level flight; otherwise the first cannon burst flies over the target.
  if (modeKey === 'strike') p.vs = -1500;
  else if (modeKey === 'sea') p.vs = -950;
  if (isBvr) {
    // BVR keeps the gun, but it is only usable inside 2 km. Bombs, rockets,
    // secondary weapons and the turret remain disabled.
    p.bombs = 0;
    p.hasBombs = false;
    p.rockets = 0;
    p.hasRockets = false;
    p.hasTurret = false;
    p.secondaryKind = null;
    p.missileOnly = false;
    p.bvrCannonRange = 800; // 2 km at 400 world units per km
    p.missileCapable = true;
    p.flareCapable = true;
    p.missiles = Math.max(8, p.missiles || 0);
    p.maxMissiles = Math.max(p.missiles, p.maxMissiles || 0);
    p.flares = Math.max(8, p.flares || 0);
    p.maxFlares = Math.max(p.flares, p.maxFlares || 0);
  }
  p.aimHeading = p.heading;
  cameraWorldYaw = p.heading;
  cameraPitch = 0;
  const g = {
    mode:modeKey, def:gameDef, mapKey:mapDef.key, mapLabel:mapDef.label,
    era, aircraft:plane,
    player:p,
    obstacles:buildMapObstacles(mapDef.theme, mapDef.key),
    enemies:[], ground:[], bullets:[], missiles:[], flares:[], flak:[], bombs:[],
    particles:[], floaters:[],
    clouds:makeClouds(gameDef.theme), ambient:makeAmbient(gameDef.theme),
    camera:{ x:clamp(p.x - VW / 2, 0, WORLD_W - VW), y:clamp(p.y - VH / 2, 0, WORLD_H - VH) },
    lockTarget:null, lockRange:0, hitMarker:null,
    kills:0, score:0, spawned:0, spawnDelay:1.4, idCounter:0,
    time:0, scoreHistory:0,
    stats:{ cannonShots:0, cannonHits:0, missilesFired:0, missileHits:0, flaresUsed:0, hitsTaken:0, rocketsFired:0, bombsDropped:0 },
    toast:null, toastSeq:0,
    tips:gameDef.tips.map(tip => {
      let sub = tip.sub
        .replace('按 C', `按 ${keyLabel(primaryCode('flares'))}`)
        .replace('按 F', `按 ${keyLabel(primaryCode('missile'))}`);
      if (!p.flareCapable) {
        sub = sub
          .replace(/按 [^，。]*投放热诱弹/, '急转/俯冲脱离')
          .replace(/或热诱弹/g, '')
          .replace(/热诱弹/g, '急转/俯冲');
      }
      if (!p.missileCapable && /红外|按 F/.test(sub)) {
        sub = '本机型未挂载红外弹，用机炮、火箭或炸弹完成攻击';
      }
      return { ...tip, sub };
    }),
    tipIndex:0,
    shake:0, hitFlash:0, alertCooldown:0, audioTick:0, soundActive:true,
    outcome:null, endTime:0, overlayDelay:0.95,
    lastInput:'', startText:''
  };
  game = g;
  g.terrain = buildTerrain(gameDef.theme);

  if (modeKey === 'range') {
    const usedDrones = [];
    for (const spawn of [
      [2650, 1520, 12000, 0.0], [2980, 2450, 13000, 0.10],
      [3320, 1320, 10600, -0.04], [3460, 2220, 11900, 0.07]
    ]) {
      const e = spawnInitialDrone(spawn[0], spawn[1], spawn[2], spawn[3], usedDrones);
      if (e) usedDrones.push(e.planeKey);
    }
    g.spawned = 4;
  } else if (modeKey === 'dogfight') {
    const e1 = spawnInitialFighter(3060, 1340, 14000, Math.PI - 0.1);
    spawnInitialFighter(3260, 2740, 12700, Math.PI + 0.12, e1 ? [e1.planeKey] : []);
    g.spawned = 2;
  } else if (modeKey === 'bvr') {
    // Exactly three modern fighters, widely separated across a 40 km map.
    for (const spawn of [
      [13400, 4700, 16000],
      [14100, 10300, 17600],
      [11200, 13400, 15200]
    ]) {
      const e = spawnInitialFighter(spawn[0], spawn[1], spawn[2], Math.atan2(p.y - spawn[1], p.x - spawn[0]));
      if (e) { e.score = 320; e.bvr = true; }
    }
    g.spawned = 3;
  } else if (modeKey === 'strike') {
    for (const t of STRIKE_TARGETS) {
      const gv = createGroundVehicle(t);
      if (!placeGroundVehicle(gv)) continue;
      gv.id = t.type === 'sam' ? 'S' + (g.ground.length + 1) : 'A' + (g.ground.length + 1);
      g.ground.push(gv);
    }
    decorateTerrain(g.terrain, g.ground);
    g.def.total = g.ground.length;
    g.def.objective = `摧毁 ${g.ground.length} 个地面防空单位`;
    g.def.objectiveEn = `DESTROY ${g.ground.length} AIR-DEFENSE VEHICLES`;
    g.spawned = g.ground.length;
  } else if (modeKey === 'sea') {
    for (const t of SEA_TARGETS) {
      const gv = createShip(t);
      if (!placeNavalUnit(gv)) continue;
      g.ground.push(gv);
    }
    g.def.total = g.ground.length;
    g.spawned = g.ground.length;
  }
  // A no-missile airframe faces a no-missile ground/naval threat set.
  for (const gv of g.ground) gv.hasMissileRack = p.missileCapable;
  appState = 'playing';
  canvas.style.cursor = 'crosshair';
  const initialCameraLead = 56;
  g.camera.x = clamp(p.x - VW / 2 + Math.cos(p.heading) * initialCameraLead, 0, WORLD_W - VW);
  g.camera.y = clamp(p.y - VH / 2 + Math.sin(p.heading) * initialCameraLead, 0, WORLD_H - VH);
  try {
    Scene3D.start(g);
    if (typeof Scene3D.setMapObstacles === 'function') Scene3D.setMapObstacles(g.obstacles);
  } catch (err) {
    console.error('[SORTIE-0] 3D start failed', err);
    appState = 'menu';
    pendingModeKey = null;
    game = null;
    syncScreens(true);
    showFatalError(err && err.message ? err.message : '3D 场景启动失败');
    return;
  }
  showToast(
    `${def.name} · ${plane.name} T${plane.tier}`,
    roleControlHint(plane, modeKey),
    '#d7ff7a', 3.6
  );
  updateLockTarget();
  syncScreens(true);
  updateDomHud(true);
  canvas.focus({ preventScroll:true });
  if (DEBUG) console.info('[SORTIE-0] started', modeKey, plane.key);
}

function spawnInitialDrone(x, y, alt, heading, excludeKeys = []) {
  const enemy = createDrone(x, y, alt, heading, excludeKeys);
  game.enemies.push(enemy);
  return enemy;
}

function spawnInitialFighter(x, y, alt, heading, excludeKeys = []) {
  const enemy = createFighter(x, y, alt, heading, excludeKeys);
  game.enemies.push(enemy);
  return enemy;
}

function pauseGame() {
  if (appState !== 'playing') return;
  appState = 'paused';
  clearKeys();
  resetMouseFlight();
  Sound.engine(0, false, false);
  canvas.style.cursor = 'default';
  syncScreens(true);
  updateDomHud(true);
}

function resumeGame() {
  if (appState !== 'paused') return;
  appState = 'playing';
  lastFrame = performance.now();
  resetMouseFlight();
  if (game && game.player) {
    cameraWorldYaw = game.player.heading;
    cameraPitch = 0;
    game.player.aimHeading = game.player.heading;
  }
  mouseFlight.inStage = true;
  mouseFlight.active = true;
  canvas.style.cursor = 'crosshair';
  initAudioIfNeeded();
  syncScreens(true);
}

function restartGame() {
  if (!game) return;
  const mode = game.mode;
  startGame(mode);
}

function returnToMenu() {
  appState = 'menu';
  game = null;
  pendingModeKey = null;
  document.body.classList.remove('is-bvr');
  if (ui.radarCanvas) {
    ui.radarCanvas.width = 180;
    ui.radarCanvas.height = 180;
  }
  WORLD_W = DEFAULT_WORLD_SIZE;
  WORLD_H = DEFAULT_WORLD_SIZE;
  if (Scene3D && typeof Scene3D.setWorldSize === 'function') Scene3D.setWorldSize(WORLD_W, WORLD_H);
  clearKeys();
  resetMouseFlight();
  hoverRow = -1;
  canvas.style.cursor = 'default';
  Sound.engine(0, false, false);
  if (Scene3D) Scene3D.clear();
  setBattleImmersive(false);
  syncScreens(true);
}

/* ------------------------------------------------------------------ */
/* Utility: toasts, particles, locks                                   */
/* ------------------------------------------------------------------ */
function showToast(title, sub, color = '#ccefe1', duration = 2.2) {
  if (!game) return;
  game.toastSeq++;
  game.toast = {
    title, sub:sub || '', color, t:0, dur:duration, seq:game.toastSeq
  };
}

function addParticle(x, y, vx, vy, life, size, color, type = 'spark', gravity = 0, drag = 0.985) {
  if (!game) return;
  if (game.particles.length > 520) game.particles.splice(0, game.particles.length - 520);
  game.particles.push({ x, y, vx, vy, life, maxLife:life, size, color, type, gravity, drag });
}

function addFloater(x, y, text, color = '#d7ff9c') {
  if (!game) return;
  game.floaters.push({ x, y, text, color, life:1.35, maxLife:1.35 });
}

function addMuzzleSmoke(x, y, heading, color = '#e7f6e8') {
  const a = heading + rand(-0.25, 0.25);
  addParticle(
    x, y,
    Math.cos(a) * rand(8, 26), Math.sin(a) * rand(8, 26),
    rand(0.18, 0.35), rand(1, 2), color, 'smoke', 0, 0.94
  );
}

function explosionAt(x, y, scale = 1, colorSet = 'air', alt = null) {
  if (!game) return;
  const ground = colorSet === 'ground';
  const effectAlt = alt === null || alt === undefined ? (game.player ? game.player.alt : 0) : alt;
  if (Scene3D) Scene3D.spawnExplosion(x, y, effectAlt, scale, colorSet);
  const n = Math.round(16 + 16 * scale);
  for (let i = 0; i < n; i++) {
    const a = rand(0, TAU);
    const sp = rand(10, 85) * scale;
    const pal = ground
      ? ['#ffd36b','#ff9c43','#d96534','#7f5633','#3c3528']
      : ['#fff3b0','#ffcf64','#ff7e4c','#e6583e','#6b4a3c'];
    addParticle(
      x, y, Math.cos(a) * sp, Math.sin(a) * sp,
      rand(0.28, 0.9) * Math.min(1.5, scale), rand(1.2, 2.6) * scale,
      pick(pal), i < n * 0.55 ? 'boom' : 'smoke', ground ? 18 : 4, 0.965
    );
  }
  for (let i = 0; i < 5 + scale * 4; i++) {
    const a = rand(0, TAU);
    addParticle(
      x, y, Math.cos(a) * rand(4, 35), Math.sin(a) * rand(4, 35),
      rand(0.5, 1.4), rand(2, 4.5) * scale,
      ground ? '#6e5c42' : '#667a73', 'smoke', ground ? -4 : -1, 0.97
    );
  }
  addParticle(x, y, 0, 0, 0.16, 9 * scale, '#fff7d0', 'flash');
  game.shake = Math.max(game.shake, 1.2 + scale * 1.3);
  Sound.explosion(scale > 1.15);
}

function bakeCrater(gv, big = false) {
  if (!game || !game.terrain) return;
  const c = game.terrain.getContext('2d');
  c.imageSmoothingEnabled = false;
  const n = big ? 20 : 13;
  for (let i = 0; i < n; i++) {
    const a = rand(0, TAU), d = rand(0, big ? 25 : 16);
    c.fillStyle = i < n * 0.5 ? 'rgba(32,28,23,0.62)' : 'rgba(65,52,38,0.45)';
    c.fillRect(Math.round(gv.x + Math.cos(a) * d), Math.round(gv.y + Math.sin(a) * d), rand(1, 5) | 0, rand(1, 4) | 0);
  }
  c.fillStyle = 'rgba(25,22,18,0.6)';
  c.fillRect(Math.round(gv.x - 8), Math.round(gv.y - 4), 16, 9);
}

function obstacleSurfaceAt(o, d) {
  if (!o) return 0;
  const baseRadius = Math.max(1, o.radius || 10);
  if (o.type === 'mountain') {
    const slopeRadius = baseRadius * 1.34;
    if (d >= slopeRadius) return 0;
    return (o.topAlt || o.height || 0) * Math.max(0, 1 - d / slopeRadius);
  }
  if (d >= baseRadius) return 0;
  return o.topAlt || o.height || 0;
}
function hasLineOfSight(a, b) {
  if (!game || !a || !b || !game.obstacles || !game.obstacles.length) return true;
  const ax = a.x, ay = a.y, aa = a.alt || 0;
  const bx = b.x, by = b.y, ba = b.alt || 0;
  const samples = 28;
  for (let i = 1; i < samples; i++) {
    const f = i / samples;
    const sx = ax + (bx - ax) * f;
    const sy = ay + (by - ay) * f;
    const sa = aa + (ba - aa) * f;
    for (const o of game.obstacles) {
      if (!o || (o.topAlt || o.height || 0) < 80) continue;
      const d = Math.hypot(sx - o.x, sy - o.y);
      const surface = obstacleSurfaceAt(o, d);
      if (surface > sa + 6) return false;
    }
  }
  return true;
}
function targetUnderAimBox() {
  if (IS_TOUCH || !game || !mouseFlight.inStage) return null;
  const p = game.player;
  let best = null;
  let bestD = Infinity;
  for (const t of (game.enemies || []).concat(game.ground || [])) {
    if (!t || t.dead || t.alive === false) continue;
    const pr = Scene3D.project(t.x, t.alt || 0, t.y);
    if (pr.behind || !pr.onScreen) continue;
    const locked = game.lockTarget === t;
    const sizeX = locked ? (t.naval ? 27 : (t.kind === 'ground' ? 15 : 15))
      : (t.naval ? 22 : (t.kind === 'ground' ? 11 : 9));
    const sizeY = locked ? (t.naval ? 13 : (t.kind === 'ground' ? 9 : 10))
      : (t.naval ? 10 : (t.kind === 'ground' ? 7 : 7));
    // The actual impact point is the guaranteed-hit marker; mouse pointer is
    // only the steering input and can lead it during hard turns.
    const dx = Math.abs(impactFlight.px - pr.x);
    const dy = Math.abs(impactFlight.py - pr.y);
    if (dx > sizeX + 4 || dy > sizeY + 4) continue;
    if (!hasLineOfSight(p, t)) continue;
    const d = Math.hypot(t.x - p.x, t.y - p.y);
    if (d > (game.mode === 'bvr' ? 10000 : 1400)) continue;
    if (d < bestD) { bestD = d; best = t; }
  }
  return best;
}
function acquireTarget(p) {
  if (!game || !p || !p.alive) return null;
  const bvrRadar = game.mode === 'bvr';
  let best = null;
  let bestScore = Infinity;
  const all = game.enemies.concat(game.ground);
  for (const t of all) {
    if (!t || t.dead || t.alive === false) continue;
    if (t.kind === 'ground' && !hasLineOfSight(p, t)) continue;
    const dx = t.x - p.x;
    const dy = t.y - p.y;
    const d = Math.hypot(dx, dy);
    if (d < 14) continue;
    const aimHeading = p.aimHeading !== undefined ? p.aimHeading : p.heading;
    const angle = Math.abs(angleDiff(aimHeading, Math.atan2(dy, dx)));
    const avionics = moduleRatio(p, 'avionics');
    const maxCone = bvrRadar ? 1.25 : (0.55 + avionics * 0.37);
    if (angle > maxCone) continue;
    let maxRange = bvrRadar
      ? 9200 * (0.62 + avionics * 0.38)
      : (1030 + (p.speed - 300) * 1.18 + clamp((p.alt - (t.alt || 0)) * 0.018, -220, 320)) * (0.62 + avionics * 0.38);
    if (t.kind === 'ground') maxRange *= 0.90;
    if (d > maxRange) continue;
    const score = angle * 520 + d * 0.65 + (t.type === 'fighter' ? -35 : 0);
    if (score < bestScore) {
      bestScore = score;
      best = t;
    }
  }
  return best;
}

function updateLockTarget() {
  if (!game) return;
  const p = game.player;
  if (!p || !p.alive) {
    game.lockTarget = null;
    game.lockRange = 0;
    return;
  }
  const prev = game.lockTarget;
  const hovered = targetUnderAimBox();
  const t = hovered || acquireTarget(p);
  game.lockTarget = t;
  game.lockRange = t ? dist(p.x, p.y, t.x, t.y) : 0;
  if (t && (!prev || prev.id !== t.id || prev.dead)) Sound.lock();
}

/* ------------------------------------------------------------------ */
/* Weapons                                                             */
/* ------------------------------------------------------------------ */
function computeBombImpact(p) {
  const alt = Math.max(0, p.alt || 0);
  // Same fall model as updateBombs: initial -140, gravity 2500.
  const fallTime = clamp((-140 + Math.sqrt(19600 + 5000 * alt)) / 2500, 0.35, 5.2);
  const baseVx = p.vx !== undefined ? p.vx : Math.cos(p.heading) * (p.speed || 300) * SPEED_SCALE;
  const baseVy = p.vy !== undefined ? p.vy : Math.sin(p.heading) * (p.speed || 300) * SPEED_SCALE;
  return {
    x:p.x + baseVx * 0.72 * fallTime + Math.cos(p.heading) * 11,
    y:p.y + baseVy * 0.72 * fallTime + Math.sin(p.heading) * 11,
    time:fallTime
  };
}

function computeGunLead(p, t) {
  if (!p || !t) return { x:t ? t.x : p.x, y:t ? t.y : p.y, time:0 };
  const baseSpeed = 500 + (p.speed || 300) * 0.18;
  const tvx = Math.cos(t.heading || 0) * (t.speed || 0) * SPEED_SCALE;
  const tvy = Math.sin(t.heading || 0) * (t.speed || 0) * SPEED_SCALE;
  let leadX = t.x, leadY = t.y;
  for (let i = 0; i < 2; i++) {
    const d = Math.hypot(leadX - p.x, leadY - p.y);
    const time = d / Math.max(160, baseSpeed);
    leadX = t.x + tvx * time;
    leadY = t.y + tvy * time;
  }
  return { x:leadX, y:leadY, time:Math.hypot(leadX - p.x, leadY - p.y) / Math.max(160, baseSpeed) };
}

function firePlayerCannon() {
  const g = game;
  const p = g.player;
  if (p.missileOnly) return;
  if (g.mode === 'bvr') {
    const near = (g.enemies || []).some(e => e && !e.dead && e.alive !== false &&
      dist(e.x, e.y, p.x, p.y) <= (p.bvrCannonRange || 800));
    if (!near) {
      if (p.gunCooldown <= 0) {
        showToast('机炮超出射程', '超视距模式只能在 2 KM 内使用机炮', '#ffcf7b', 1.6);
        p.gunCooldown = 0.6;
        Sound.deny();
      }
      return;
    }
  }
  if (!p.alive || p.cannon <= 0 || p.gunCooldown > 0) return;
  const weapons = p.modules && p.modules.weapons;
  if (weapons && weapons.destroyed) {
    if (!p.weaponDeadWarned) {
      p.weaponDeadWarned = true;
      showToast('机炮损坏', '火控模块失效，靠红外弹或返航', '#ff9b82', 2.0);
    }
    p.gunCooldown = 0.4;
    Sound.deny();
    return;
  }
  const weaponsRatio = weapons ? clamp(weapons.hp / Math.max(1, weapons.max), 0, 1) : 1;
  const hoverTarget = targetUnderAimBox();
  const mouseOverTarget = !!hoverTarget;
  const target = hoverTarget || game.lockTarget;
  const baseAim = p.aimHeading !== undefined ? p.aimHeading : p.heading;
  const speed = 515 + p.speed * 0.16;
  let assisted = false;
  let groundAssist = false;
  let aimAngle = baseAim;
  let aimVAlt = p.vs || 0;
  if (target && !target.dead && target.alive !== false) {
    const lead = computeGunLead(p, target);
    const leadAngle = Math.atan2(lead.y - p.y, lead.x - p.x);
    const align = Math.abs(angleDiff(baseAim, leadAngle));
    const distToLead = Math.hypot(lead.x - p.x, lead.y - p.y);
    const altDiff = Math.abs((target.alt || 0) - p.alt);
    if (target.kind === 'ground') {
      if (mouseOverTarget || (align < 0.22 && distToLead < 1100)) {
        assisted = true;
        groundAssist = true;
        aimAngle = leadAngle;
        const flightTime = Math.max(0.12, lead.time || distToLead / Math.max(200, speed));
        aimVAlt = ((target.alt || 0) - p.alt) / flightTime;
      }
    } else if (mouseOverTarget || (align < 0.17 && distToLead < 950 && altDiff < 3300)) {
      assisted = true;
      aimAngle = leadAngle;
      const flightTime = Math.max(0.12, lead.time || distToLead / Math.max(200, speed));
      aimVAlt = ((target.alt || p.alt) - p.alt) / flightTime;
    }
  }
  const spreadScale = mouseOverTarget ? 0 : (assisted ? 0.012 : 0.018);
  const spread = mouseOverTarget ? 0 : rand(-spreadScale, spreadScale) * (1.8 - weaponsRatio * 0.8);
  const a = aimAngle + spread;
  const px = p.x + Math.cos(a) * 10;
  const py = p.y + Math.sin(a) * 10;
  const pvx = Math.cos(p.heading) * p.speed * SPEED_SCALE;
  const pvy = Math.sin(p.heading) * p.speed * SPEED_SCALE;
  g.bullets.push({
    side:'player', owner:p, kind:'cannon',
    x:px, y:py, alt:p.alt, prevX:px, prevY:py, prevAlt:p.alt, vAlt:aimVAlt,
    vx:Math.cos(a) * speed + pvx, vy:Math.sin(a) * speed + pvy,
    life:mouseOverTarget ? 3.2 : 1.85, maxLife:mouseOverTarget ? 3.2 : 1.85,
    damage:(p.gunDamage || 7) * (0.82 + weaponsRatio * 0.18),
    radius:2.5, alive:true, assisted, groundAssist,
    guaranteedTarget:mouseOverTarget ? target : null
  });
  p.cannon--;
  p.gunCooldown = 0.082;
  p.muzzleFlash = 0.08;
  g.stats.cannonShots++;
  g.shake = Math.max(g.shake, 0.35);
  addParticle(px, py, Math.cos(a) * 55, Math.sin(a) * 55, 0.09, 2, '#fff4bc', 'muzzle');
  addMuzzleSmoke(px, py, a, 'rgba(231,235,206,0.8)');
  Sound.gun(true);
  if (p.cannon === 0 && !p.emptyGunWarned) {
    p.emptyGunWarned = true;
    showToast('机炮弹药耗尽', `还剩红外弹：${keyLabel(primaryCode('missile'))} 键`, '#ffcf7b', 2.0);
  }
}

function firePlayerTurret() {
  const g = game;
  const p = g && g.player;
  if (!p || g.mode === 'bvr' || !p.alive || p.cannon <= 0 || p.turretCooldown > 0) return;
  const a = p.turretAngle;
  const speed = 535 + p.speed * 0.14;
  const px = p.x + Math.cos(a) * 10;
  const py = p.y + Math.sin(a) * 10;
  g.bullets.push({
    side:'player', owner:p, kind:'turret',
    x:px, y:py, alt:p.alt, prevX:px, prevY:py, prevAlt:p.alt, vAlt:0,
    vx:Math.cos(a) * speed, vy:Math.sin(a) * speed,
    life:1.35, maxLife:1.35, damage:(p.gunDamage || 7) * 0.9,
    radius:3, alive:true
  });
  p.cannon--;
  p.turretCooldown = 0.072;
  p.muzzleFlash = 0.08;
  g.stats.cannonShots++;
  g.shake = Math.max(g.shake, 0.22);
  addParticle(px, py, Math.cos(a) * 45, Math.sin(a) * 45, 0.08, 2, '#fff0b8', 'muzzle');
  Sound.gun(true);
  if (p.cannon === 0 && !p.emptyGunWarned) {
    p.emptyGunWarned = true;
    showToast('自卫炮塔弹药耗尽', '炸弹还在：Space 弹舱 / 右键精确投弹', '#ffcf7b', 2.0);
  }
}

function fireRocketSalvo() {
  const g = game;
  const p = g && g.player;
  if (!p || g.mode === 'bvr' || !p.alive || p.rockets <= 0 || p.rocketCooldown > 0) return;
  p.rockets = Math.max(0, p.rockets - 2);
  p.rocketCooldown = 0.34;
  let base = p.heading;
  let rocketVAlt = p.vs || 0;
  const hoverTarget = targetUnderAimBox();
  const mouseOverTarget = !!hoverTarget;
  const target = hoverTarget || game.lockTarget;
  if (target && !target.dead && target.alive !== false) {
    const lead = computeGunLead(p, target);
    const leadAngle = Math.atan2(lead.y - p.y, lead.x - p.x);
    const distToLead = Math.hypot(lead.x - p.x, lead.y - p.y);
    if (mouseOverTarget || (Math.abs(angleDiff(base, leadAngle)) < 0.30 && distToLead < 1100)) {
      base = leadAngle;
      const flightTime = Math.max(0.12, lead.time || distToLead / 620);
      rocketVAlt = ((target.alt || 0) - p.alt) / flightTime;
    }
  }
  for (let i = 0; i < 2; i++) {
    const speed = 680 + p.speed * 0.08;
    const a = base + (mouseOverTarget ? 0 : (i === 0 ? -0.022 : 0.022)) + (mouseOverTarget ? 0 : rand(-0.012, 0.012));
    const rocketVx = Math.cos(a) * speed + p.vx * 0.25;
    const rocketVy = Math.sin(a) * speed + p.vy * 0.25;
    const px = p.x + Math.cos(a) * 11;
    const py = p.y + Math.sin(a) * 11;
    g.bullets.push({
      side:'player', owner:p, kind:'rocket',
      x:px, y:py, alt:p.alt, prevX:px, prevY:py, prevAlt:p.alt, vAlt:rocketVAlt,
      vx:rocketVx,
      vy:rocketVy,
      life:mouseOverTarget ? 3.2 : 1.8, maxLife:mouseOverTarget ? 3.2 : 1.8,
      damage:34, radius:4.2, alive:true, rocket:true,
      guaranteedTarget:mouseOverTarget ? target : null
    });
    addParticle(px, py, Math.cos(a) * 70, Math.sin(a) * 70, 0.12, 2, '#ffd17c', 'muzzle');
  }
  g.stats.rocketsFired = (g.stats.rocketsFired || 0) + 2;
  g.shake = Math.max(g.shake, 0.5);
  Sound.gun(true);
  if (p.rockets === 0) showToast('火箭弹耗尽', '还剩机炮和炸弹', '#ffcf7b', 1.6);
}

function dropPlayerBomb(mode = 'single') {
  const g = game;
  const p = g && g.player;
  if (!p || g.mode === 'bvr' || !p.alive || !p.hasBombs || p.bombs <= 0 || p.bombCooldown > 0) return;
  p.bombs--;
  p.bombCooldown = mode === 'rack' ? 0.16 : 0.8;
  const heading = p.heading;
  const b = {
    x:p.x + Math.cos(heading) * 11,
    y:p.y + Math.sin(heading) * 11,
    alt:p.alt,
    vx:p.vx * 0.72,
    vy:p.vy * 0.72,
    vs:-140,
    life:9,
    maxLife:9,
    side:'player',
    alive:true,
    kind:mode === 'rack' ? 'bay' : 'single'
  };
  g.bombs.push(b);
  g.stats.bombsDropped = (g.stats.bombsDropped || 0) + 1;
  addParticle(b.x, b.y, -Math.cos(heading) * 20, -Math.sin(heading) * 20, 0.35, 2, '#d9d2ae', 'smoke');
  Sound.missile();
  if (p.bombs === 0) showToast('炸弹耗尽', '自卫炮塔还在：左键开火', '#ffcf7b', 1.8);
}

function fireRoleSecondary() {
  const p = game && game.player;
  if (!p || !p.alive || (game && game.mode === 'bvr')) return;
  if (p.roleClass === 'attack') {
    fireRocketSalvo();
    return;
  }
  if (p.roleClass === 'heavy') {
    dropPlayerBomb('rack');
    return;
  }
  if (p.roleClass === 'ww2') {
    dropPlayerBomb('single');
    return;
  }
  if (p.gunCooldown <= 0) firePlayerCannon();
}

function updateBombs(dt) {
  const g = game;
  if (!g) return;
  for (const b of g.bombs) {
    if (!b.alive) continue;
    b.life -= dt;
    b.vs -= 2500 * dt;
    b.alt += b.vs * dt;
    b.x += b.vx * dt;
    b.y += b.vy * dt;
    if (b.alt <= 0 || b.life <= 0) {
      b.alive = false;
      const x = b.x;
      const y = b.y;
      explosionAt(x, y, 1.5, 'ground', 0);
      Sound.explosion(true);
      g.shake = Math.max(g.shake, 3.2);
      for (const gv of g.ground) {
        if (!gv || gv.dead) continue;
        if (dist(x, y, gv.x, gv.y) < 72 && hasLineOfSight(g.player, gv)) damageGround(gv, 120, 'bomb');
      }
      for (const e of g.enemies) {
        if (!e || e.dead) continue;
        if (dist(x, y, e.x, e.y) < 42) damageEnemy(e, 68, 'bomb');
      }
    }
  }
  g.bombs = g.bombs.filter(b => b.alive);
}

function fireEnemyCannon(e) {
  const p = game.player;
  if (!p.alive) return;
  const lead = 0.10 + rand(0, 0.16);
  const px = p.x + Math.cos(p.heading) * p.speed * SPEED_SCALE * lead;
  const py = p.y + Math.sin(p.heading) * p.speed * SPEED_SCALE * lead;
  const a = Math.atan2(py - e.y, px - e.x) + rand(-0.045, 0.045);
  const speed = 475 + e.speed * 0.1;
  const flightTime = Math.max(0.12, Math.hypot(px - e.x, py - e.y) / Math.max(200, speed));
  const vAlt = (p.alt - e.alt) / flightTime;
  game.bullets.push({
    side:'enemy', owner:e, kind:'cannon',
    x:e.x + Math.cos(a) * 9, y:e.y + Math.sin(a) * 9, alt:e.alt,
    prevX:e.x, prevY:e.y, prevAlt:e.alt, vAlt,
    vx:Math.cos(a) * speed, vy:Math.sin(a) * speed,
    life:0.62, maxLife:0.62, damage:e.gunDamage || 3.8, radius:2.2, alive:true
  });
  addMuzzleSmoke(e.x, e.y, a, 'rgba(255,224,185,0.65)');
  if (dist(e.x, e.y, p.x, p.y) < 450) Sound.gun(false);
}

function tryFireMissile() {
  if (!game || appState !== 'playing') return;
  const p = game.player;
  const bvr = game.mode === 'bvr';
  if (!p.alive) return;
  if (!p.missileCapable) {
    if (p.missileCooldown <= 0) {
      showToast('本机型未挂载红外弹', '这架飞机用机炮、炸弹或火箭弹', '#ffcf7b', 1.8);
      p.missileCooldown = 0.7;
      Sound.deny();
    }
    return;
  }
  if (p.modules && p.modules.weapons && p.modules.weapons.destroyed) {
    if (!p.weaponDeadWarned) {
      p.weaponDeadWarned = true;
      showToast('火控损坏', '导弹发射架失效，只能使用机炮', '#ff9b82', 2.0);
    }
    p.missileCooldown = 0.6;
    Sound.deny();
    return;
  }
  if (p.missileCooldown > 0) return;
  if (p.missiles <= 0) {
    if (p.missileCooldown <= 0) showToast('红外弹耗尽', '用机炮和能量优势解决它', '#ffb38a', 1.8);
    p.missileCooldown = 0.7;
    Sound.deny();
    return;
  }
  updateLockTarget();
  const t = game.lockTarget;
  if (!t) {
    if (p.lockDenyCooldown <= 0) {
      showToast(bvr ? '没有多普勒锁定' : '没有红外锁定',
        bvr ? '把 AIM 圆点压到目标框，或等脉冲雷达捕获' : '把机头指向目标，进入 55° 导引锥',
        '#ffcf7b', 1.6);
      p.lockDenyCooldown = 1.2;
      Sound.deny();
    }
    p.missileCooldown = 0.45;
    return;
  }
  const heading = p.heading;
  const m = {
    kind:'missile', side:'player', source:bvr ? 'BVR' : 'AAM', friendly:true,
    x:p.x + Math.cos(heading) * 12, y:p.y + Math.sin(heading) * 12, alt:p.alt,
    heading,
    speed:bvr ? 480 : 280,
    maxSpeed:bvr ? 1500 : 690,
    turnRate:bvr ? 1.25 : 2.75,
    life:bvr ? 18 : 4.2,
    target:t, targetFlare:null, lastPoint:{ x:t.x, y:t.y },
    damage:bvr ? 140 : 105, radius:4, alive:true, smokeCooldown:0, decoyed:false,
    age:0, targetEvaded:false, flareCountered:false, missShown:false
  };
  game.missiles.push(m);
  p.missiles--;
  p.missileCooldown = 0.9;
  game.stats.missilesFired++;
  game.lastInput = 'missile';
  Sound.missile();
  for (let i = 0; i < 5; i++) {
    addParticle(m.x - Math.cos(heading) * rand(2, 12), m.y - Math.sin(heading) * rand(2, 12),
      -Math.cos(heading) * rand(15, 45) + rand(-10, 10),
      -Math.sin(heading) * rand(15, 45) + rand(-10, 10),
      rand(0.2, 0.5), rand(1, 2.5), '#ffe6a0', 'smoke', 0, 0.95);
  }
  showToast(bvr ? 'BVR 超视距导弹发射' : 'IR 红外弹发射',
    `${TARGET_CODE[t.type] || 'TGT'} ${t.id} · ${Math.round(game.lockRange)} PX`, '#ffd77a', 1.25);
}

function dropPlayerFlares() {
  if (!game || appState !== 'playing') return;
  const p = game.player;
  if (!p.alive) return;
  if (!p.flareCapable) {
    if (p.flareCooldown <= 0) {
      showToast('本机型未挂载热诱弹', '二战机/轰炸机/强击机用机动和火力解决', '#ffcf7b', 1.7);
      p.flareCooldown = 0.7;
      Sound.deny();
    }
    return;
  }
  if (p.flareCooldown > 0) return;
  if (p.flares <= 0) {
    showToast('热诱弹耗尽', '用急转和俯冲甩掉导弹', '#ffb38a', 1.7);
    p.flareCooldown = 0.8;
    Sound.deny();
    return;
  }
  p.flares--;
  p.flareCooldown = 1.05;
  game.stats.flaresUsed++;
  game.lastInput = 'flare';
  emitFlareCartridge(p);
  Sound.flare();
  showToast('热诱弹投放', `剩余 ${p.flares} 组 · 急转脱离`, '#ffd37d', 1.3);
}

function emitFlareCartridge(owner) {
  const back = owner.heading + Math.PI;
  const sideSign = rand() < 0.5 ? 1 : -1;
  for (let i = 0; i < 4; i++) {
    const a = back + rand(-0.5, 0.5);
    const sp = rand(18, 46);
    const f = {
      x:owner.x + Math.cos(back) * rand(4, 13) + Math.cos(back + Math.PI / 2) * sideSign * (i * 2),
      y:owner.y + Math.sin(back) * rand(4, 13) + Math.sin(back + Math.PI / 2) * sideSign * (i * 2),
      alt:owner.alt,
      vx:Math.cos(a) * sp + Math.cos(back) * 12,
      vy:Math.sin(a) * sp + Math.sin(back) * 12,
      life:rand(1.7, 2.35), maxLife:2.35, side:owner.side,
      owner, phase:rand(0, TAU), trailCooldown:rand(0, 0.05)
    };
    game.flares.push(f);
    for (let k = 0; k < 3; k++) {
      addParticle(f.x, f.y, rand(-8, 8), rand(-8, 8), rand(0.3, 0.8), rand(1, 3), '#8b9b8c', 'smoke', -3, 0.96);
    }
    // Missiles on the opposing side may bite on the new heat source.
    for (const m of game.missiles) {
      if (!m.alive || m.decoyed || m.side === owner.side) continue;
      if (Math.hypot(m.x - f.x, m.y - f.y) < 330 && Math.random() < 0.68) {
        m.targetFlare = f;
        m.target = null;
        m.lastPoint = { x:f.x, y:f.y };
        m.decoyed = true;
        m.life = Math.max(m.life, 1.25);
        m.turnRate = Math.max(1.9, m.turnRate);
        if (owner === game.player) {
          addFloater(f.x, f.y - 12, 'DECOY', '#b9ffd0');
        }
      }
    }
  }
  if (owner === game.player) {
    game.shake = Math.max(game.shake, 0.45);
    for (let i = 0; i < 10; i++) {
      addParticle(owner.x, owner.y, rand(-15, 15), rand(-15, 15), rand(0.2, 0.5), rand(1, 2), '#fff3b0', 'spark', 0, 0.94);
    }
  }
}

function emitEnemyFlares(e) {
  if (e.flares <= 0 || e.flareCooldown > 0) return;
  e.flares--;
  e.flareCooldown = 2.8;
  emitFlareCartridge(e);
  Sound.flare();
}

function launchEnemyMissile(e, source = 'AAM') {
  const p = game.player;
  if (!p.alive) return;
  // Ground/naval missile racks are only fielded against a missile-capable
  // player aircraft. A no-missile WWII sortie faces guns/flak only.
  if (source === 'SAM' && !p.missileCapable) return;
  const isGround = e.kind === 'ground';
  const heading = isGround ? Math.atan2(p.y - e.y, p.x - e.x) : e.heading;
  const speed = isGround ? 180 : 300;
  const maxSpeed = isGround ? 500 : 620;
  const turnRate = isGround ? 1.42 : 2.05;
  const life = isGround ? 5.8 : 4.6;
  const dmg = isGround ? 38 : 32;
  const m = {
    kind:'missile', side:'enemy', source, friendly:false,
    x:e.x + Math.cos(heading) * (isGround ? 7 : 10),
    y:e.y + Math.sin(heading) * (isGround ? 7 : 10),
    alt:isGround ? 0 : e.alt,
    heading, speed, maxSpeed, turnRate, life,
    target:p, targetFlare:null, lastPoint:{ x:p.x, y:p.y },
    damage:dmg, radius:4, alive:true, smokeCooldown:0, decoyed:false, owner:e
  };
  game.missiles.push(m);
  Sound.missile();
  if (source === 'SAM') {
    addParticle(m.x, m.y, 0, 0, 1.0, 10, 'rgba(255,230,160,0.75)', 'smoke', -4, 0.98);
  }
  if (!game.enemyMissileToastShown) {
    game.enemyMissileToastShown = true;
    showToast('导弹警告',
      p.flareCapable
        ? `按 ${keyLabel(primaryCode('flares'))} 投放热诱弹，再急转脱离`
        : '本机型无热诱弹：急转/俯冲脱离',
      '#ff786b', 2.4);
  }
}

/* ------------------------------------------------------------------ */
/* Player update                                                       */
/* ------------------------------------------------------------------ */
function playerNeedsRepair(p) {
  if (!p) return false;
  if (p.hp < p.maxHp - 0.5) return true;
  if ((p.engineHealth || 0) < 99.5) return true;
  if (p.modules) {
    for (const key in p.modules) {
      const m = p.modules[key];
      if (m && m.hp < m.max - 0.5) return true;
    }
  }
  return false;
}

function repairAircraftNear(p) {
  const g = game;
  if (!g) return false;
  for (const e of g.enemies) {
    if (!e || e.dead || e.alive === false) continue;
    if (dist(p.x, p.y, e.x, e.y) <= REPAIR_NEARBY_RANGE) return true;
  }
  return false;
}

function repairEnemyLock(p) {
  const g = game;
  if (!g) return false;
  for (const e of g.enemies) {
    if (!e || e.dead || e.alive === false || !e.missileCount) continue;
    const d = dist(p.x, p.y, e.x, e.y);
    if (d < 150 || d > REPAIR_LOCK_RANGE) continue;
    if (Math.abs((e.alt || 0) - p.alt) > 7200) continue;
    const toPlayer = Math.atan2(p.y - e.y, p.x - e.x);
    if (Math.abs(angleDiff(e.heading, toPlayer)) < REPAIR_LOCK_CONE) return true;
  }
  for (const gv of g.ground || []) {
    if (!gv || gv.dead || gv.type !== 'sam') continue;
    if (dist(p.x, p.y, gv.x, gv.y) < 1350) return true;
  }
  return false;
}

function repairThreat(p) {
  if (!game) return true;
  if (repairAircraftNear(p) || repairEnemyLock(p)) return true;
  return game.missiles.some(m => m && m.alive && m.side === 'enemy' && m.target === p);
}

function startSafeRepair(p) {
  p.repairActive = true;
  p.repairTime = REPAIR_TIME;
  p.repairTotal = REPAIR_TIME;
  p.repairSafe = 0;
  p.turretActive = false;
  showToast('安全维修', '空域安全 · 瘫痪 5 秒修复机体和模块', '#8bf0cf', 2.2);
  Sound.select();
}

function finishSafeRepair(p) {
  p.repairActive = false;
  p.repairTime = 0;
  p.repairCooldown = REPAIR_COOLDOWN;
  p.hp = p.maxHp;
  p.engineHealth = 100;
  p.temp = Math.min(p.temp, 60);
  if (p.modules) {
    for (const key in p.modules) {
      const m = p.modules[key];
      if (!m) continue;
      m.hp = m.max;
      m.destroyed = false;
    }
  }
  showToast('维修完成', '机体、引擎和模块已恢复', '#c7ffb0', 1.8);
  Sound.tone(520, 0.14, 'triangle', 0.03, 140);
}

function abortSafeRepair(p) {
  p.repairActive = false;
  p.repairTime = 0;
  p.repairCooldown = 7;
  p.repairSafe = 0;
  showToast('维修中断', '重新被锁定或敌机进入 1 km', '#ffcf7b', 1.8);
  Sound.deny();
}

function updateAutoRepair(dt) {
  const g = game;
  const p = g && g.player;
  if (!p || !p.alive || appState !== 'playing') return;
  p.enemyLocked = repairEnemyLock(p);
  p.repairCooldown = Math.max(0, (p.repairCooldown || 0) - dt);
  if (p.repairActive) {
    if (repairThreat(p)) {
      abortSafeRepair(p);
      return;
    }
    p.repairTime = Math.max(0, p.repairTime - dt);
    const rate = dt / Math.max(0.1, p.repairTotal || REPAIR_TIME);
    p.hp = Math.min(p.maxHp, p.hp + p.maxHp * rate);
    p.engineHealth = Math.min(100, (p.engineHealth || 0) + 100 * rate);
    p.temp = Math.max(44, p.temp - 18 * dt);
    if (p.modules) {
      for (const key in p.modules) {
        const m = p.modules[key];
        if (!m) continue;
        m.hp = Math.min(m.max, m.hp + m.max * rate);
        if (m.hp > 0) m.destroyed = false;
      }
    }
    if (p.repairTime <= 0) finishSafeRepair(p);
    return;
  }
  if (p.repairCooldown > 0 || !playerNeedsRepair(p)) {
    p.repairSafe = 0;
    return;
  }
  if (repairThreat(p)) {
    p.repairSafe = 0;
    return;
  }
  p.repairSafe = (p.repairSafe || 0) + dt;
  if (p.repairSafe >= REPAIR_SAFE_DELAY) startSafeRepair(p);
}

function updateMapCollision(p, dt) {
  p.obstacleCooldown = Math.max(0, (p.obstacleCooldown || 0) - dt);
  if (!game || !game.obstacles || !game.obstacles.length || p.obstacleCooldown > 0) return;
  for (const o of game.obstacles) {
    if (!o || o.topAlt < 80) continue;
    if (p.alt > o.topAlt + 30) continue;
    const solidRadius = (o.type === 'mountain' ? 1.32 : 1) * o.radius + 7;
    if (Math.hypot(p.x - o.x, p.y - o.y) > solidRadius) continue;
    const heavy = o.type === 'mountain';
    const damage = heavy ? 58 : o.type === 'building' ? 32 : o.type === 'rock' ? 26 : 16;
    p.speed = Math.max(73, p.speed * (heavy ? 0.35 : 0.58));
    p.obstacleCooldown = 1.1;
    game.shake = Math.max(game.shake, heavy ? 3 : 1.8);
    addParticle(p.x, p.y, rand(-20, 20), rand(-20, 20), 0.3, 3, '#ffd098', 'spark');
    if (Scene3D && typeof Scene3D.spawnHitSpark === 'function') Scene3D.spawnHitSpark(p.x, p.alt, p.y, heavy ? 1.6 : 1.0);
    damagePlayer(damage, 'crash', {
      x:p.x, y:p.y, alt:p.alt,
      fromX:o.x, fromY:o.y, fromAlt:o.topAlt
    });
    showToast(heavy ? '撞山' : '撞上障碍物', heavy ? '立刻拉起，机体严重受损' : '低空障碍物，拉起来', '#ff9b82', 1.8);
    break;
  }
}

function updatePlayer(dt) {
  const g = game;
  const p = g.player;
  if (!p || !p.alive) return;

  // Impact marker follows the mouse with a short flight-control lag.
  const chase = 1 - Math.exp(-dt * 8);
  impactFlight.px += (mouseFlight.px - impactFlight.px) * chase;
  impactFlight.py += (mouseFlight.py - impactFlight.py) * chase;
  if (Math.hypot(mouseFlight.px - impactFlight.px, mouseFlight.py - impactFlight.py) < 0.12) {
    impactFlight.px = mouseFlight.px;
    impactFlight.py = mouseFlight.py;
  }
  impactFlight.x = clamp(impactFlight.px / VW * 2 - 1, -1, 1);
  impactFlight.y = clamp(impactFlight.py / VH * 2 - 1, -1, 1);

  updateAutoRepair(dt);

  p.gunCooldown = Math.max(0, p.gunCooldown - dt);
  p.turretCooldown = Math.max(0, (p.turretCooldown || 0) - dt);
  p.bombCooldown = Math.max(0, (p.bombCooldown || 0) - dt);
  p.rocketCooldown = Math.max(0, (p.rocketCooldown || 0) - dt);
  p.missileCooldown = Math.max(0, p.missileCooldown - dt);
  p.flareCooldown = Math.max(0, p.flareCooldown - dt);
  p.lockDenyCooldown = Math.max(0, p.lockDenyCooldown - dt);
  p.borderCooldown = Math.max(0, p.borderCooldown - dt);
  p.hitFlash = Math.max(0, p.hitFlash - dt * 5);
  p.muzzleFlash = Math.max(0, p.muzzleFlash - dt);

  const lookHeld = isActionDown('look');
  if (lookHeld && !mouseFlight.freeLook) {
    mouseFlight.freeLook = true;
    mouseFlight.active = false;
  } else if (!lookHeld && mouseFlight.freeLook && mouseFlight.pointerId === null) {
    mouseFlight.freeLook = false;
    mouseFlight.active = true;
  }
  const zoomHeld = !p.repairActive && (isActionDown('zoomHold') || (!p.hasBombs && keys.has('MouseRight')));
  if (Scene3D && typeof Scene3D.setZoomHold === 'function') Scene3D.setZoomHold(zoomHeld);
  const aimTargetSensitivity = zoomHeld ? zoomSensitivity : 1;
  mouseFlight.aimSens = lerp(mouseFlight.aimSens !== undefined ? mouseFlight.aimSens : 1,
    aimTargetSensitivity, 1 - Math.exp(-dt * 8));
  const aimTargetX = clamp(mouseFlight.x, -1, 1);
  mouseFlight.aimX = lerp(mouseFlight.aimX !== undefined ? mouseFlight.aimX : aimTargetX,
    aimTargetX, 1 - Math.exp(-dt * (zoomHeld ? 10 : 18)));
  const aimSensitivity = mouseFlight.aimSens * mouseSensitivity;

  const wasTurret = p.turretActive;
  p.turretActive = !p.repairActive && p.roleClass === 'heavy' && p.hasTurret && isActionDown('cannon');
  if (p.turretActive && !wasTurret) p.turretAngle = wrapAngle(p.heading + Math.PI);
  if (Scene3D && typeof Scene3D.setTurretView === 'function') Scene3D.setTurretView(p.turretActive);

  const mouseSteer = mouseFlight.active && !mouseFlight.freeLook && !p.turretActive && !p.repairActive && appState === 'playing';
  let climb = isActionDown('climb');
  let dive = isActionDown('dive');
  const left = isActionDown('left');
  const right = isActionDown('right');
  const keyboardTurn = (right ? 1 : 0) - (left ? 1 : 0);
  let turning = keyboardTurn;
  let mouseDesired = null;
  if (mouseSteer) {
    mouseDesired = wrapAngle(cameraWorldYaw + mouseAimOffset(aimSensitivity) + keyboardTurn * 0.55);
    p.aimHeading = mouseDesired;
    turning = clamp(keyboardTurn + clamp(angleDiff(p.heading, mouseDesired) * 2.1, -1, 1), -1, 1);
    if (mouseFlight.y < -0.14) climb = true;
    else if (mouseFlight.y > 0.14) dive = true;
  } else {
    p.aimHeading = p.heading;
  }
  if (p.repairActive) {
    climb = false;
    dive = false;
    turning = 0;
    mouseDesired = null;
    p.aimHeading = p.heading;
  } else if (p.turretActive) {
    climb = false;
    dive = false;
    turning = 0;
    mouseDesired = null;
    p.aimHeading = p.turretAngle;
  }
  const throttleUpHeld = !p.repairActive && isActionDown('throttleUp');
  const throttleDownHeld = !p.repairActive && isActionDown('throttleDown');
  const abHeld = !p.repairActive && isActionDown('afterburner');
  let throttleCommand = clamp(p.throttle !== undefined ? p.throttle : 1, 0, 1);
  if (!p.repairActive) {
    if (abHeld) throttleCommand = Math.min(1, Math.max(throttleCommand, 0.55) + dt * 1.35);
    if (throttleUpHeld) throttleCommand = Math.min(1, throttleCommand + dt * 0.62);
    if (throttleDownHeld) throttleCommand = Math.max(0, throttleCommand - dt * 0.95);
    p.throttle = throttleCommand;
  }
  p.throttleSpool = lerp(p.throttleSpool !== undefined ? p.throttleSpool : throttleCommand,
    throttleCommand, 1 - Math.exp(-dt * 7));
  const throttle = p.throttleSpool;
  const ab = abHeld && p.engineHealth > 0 && throttle > 0.35;
  p.ab = ab;

  const tempPenalty = clamp((p.temp - 92) / 30, 0, 1);
  const healthFactor = clamp(p.engineHealth / 100, 0, 1);
  const engineRatio = moduleRatio(p, 'engine');
  const wingRatio = moduleRatio(p, 'wing');
  const tailRatio = moduleRatio(p, 'tail');
  const turnAuthority =
    clamp(p.speed / 300, 0.33, 1) *
    clamp(1 - (p.alt - 26000) / 62000, 0.76, 1) *
    (1 - tempPenalty * 0.26) *
    clamp(0.58 + healthFactor * 0.42, 0.58, 1) *
    (0.55 + wingRatio * 0.45) * (0.72 + tailRatio * 0.28);
  if (mouseDesired !== null && p.speed > 84) {
    p.heading = turnToward(p.heading, mouseDesired, 1.98 * (p.turnMult || 1) * turnAuthority * dt);
    g.lastInput = 'mouse';
  } else if (turning !== 0 && p.speed > 84) {
    p.heading = wrapAngle(p.heading + turning * 1.98 * (p.turnMult || 1) * turnAuthority * dt);
    g.lastInput = 'turn';
  }
  p.bank = lerp(p.bank, turning * 0.85, 1 - Math.exp(-dt * 7.2));

  if (!mouseFlight.freeLook) {
    // Chase camera: stay behind the airframe through every turn, including
    // a full reversal. While the bomber turret is active, orbit with the turret.
    if (p.turretActive) {
      cameraWorldYaw = p.turretAngle;
    } else {
      const chaseHeading = p.heading;
      const headingGap = Math.abs(angleDiff(cameraWorldYaw, chaseHeading));
      const followRate = 5.4 + clamp(headingGap, 0, Math.PI) * 2.1;
      const followK = 1 - Math.exp(-Math.max(0, dt) * followRate);
      cameraWorldYaw = lerpAngleSimple(cameraWorldYaw, chaseHeading, followK);
    }
  }
  if (mouseSteer) {
    p.aimHeading = wrapAngle(cameraWorldYaw + mouseAimOffset(aimSensitivity) + keyboardTurn * 0.55);
  } else {
    p.aimHeading = p.heading;
  }

  let targetVs = 0;
  if (climb && !dive) {
    targetVs = 1550 + p.speed * 1.55;
    if (p.speed < 170) targetVs *= clamp(p.speed / 170, 0.2, 1);
    g.lastInput = 'climb';
  } else if (dive && !climb) {
    targetVs = -2150 - p.speed * 0.78;
    g.lastInput = 'dive';
  }
  p.vs = lerp(p.vs, targetVs, clamp(dt * 4.4, 0, 1));
  p.alt = clamp(p.alt + p.vs * dt, 0, 43800);
  // Nose, camera and weapon use the same actual flight pitch. There is no
  // target snapping: where the mouse aims, the aircraft goes and fires.
  const flightPitch = Math.atan2((p.vs || 0) * 0.022, Math.max(40, (p.speed || 300) * SPEED_SCALE));
  p.aimPitch = clamp(flightPitch, -1.5, 0.8);

  const planeSpeedMult = p.speedMult || 1;
  const militaryTarget = lerp(150, 610, throttle);
  let engineTarget = (ab ? 760 : militaryTarget) - p.alt * 0.0042;
  engineTarget += (1 - clamp(p.alt / 18000, 0, 1)) * 20;
  if (climb && !dive) engineTarget -= 74;
  if (dive && !climb) engineTarget += 72;
  engineTarget *= planeSpeedMult * (0.58 + engineRatio * 0.42);
  const hardMax = Math.max(270, ((ab ? 900 : 840) - p.alt * 0.0044) * planeSpeedMult * (0.55 + engineRatio * 0.45));
  engineTarget = clamp(engineTarget, 80, hardMax);
  const thrustFactor = clamp(1 - tempPenalty * 0.58, 0.32, 1) *
    clamp(0.48 + healthFactor * 0.52, 0.48, 1) *
    (0.62 + engineRatio * 0.38) * (0.55 + throttle * 0.45);
  p.speed += (engineTarget - p.speed) * (ab ? 0.48 : 0.33) * thrustFactor * dt;
  if (climb && !dive) p.speed -= 62 * dt;
  if (dive && !climb) p.speed += 54 * dt;
  if (throttleDownHeld) p.speed = Math.max(73, p.speed - (36 + p.speed * 0.045) * dt);
  p.stall = p.speed < 145 || (p.alt > 39700 && p.speed < 260);
  if (p.speed < 73) p.speed = 73;
  p.speed = clamp(p.speed, 73, hardMax);

  // Heat: afterburner and climbing add heat, speed and low altitude cool the engine.
  // Level flight is roughly neutral; climbs bank heat, dives dump it.
  const heatIn = (ab ? 33 : 19) + ((climb && !dive) ? 6 : 0) + clamp((p.temp - 82) * 0.03, 0, 2.5);
  const cooling = 8 + p.speed * 0.018 + (1 - clamp(p.alt / 45000, 0, 1)) * 4 + ((dive && !climb) ? 8 : 0);
  p.temp = clamp(p.temp + (heatIn - cooling) * dt, 0, 128);
  if (p.temp > 102) {
    p.engineHealth = Math.max(0, p.engineHealth - (p.temp - 94) * 0.48 * dt);
    if (!p.overheatWarned) {
      p.overheatWarned = true;
      showToast('引擎过热', '松开加力，俯冲或用速度冷却', '#ffb66d', 2.1);
    }
  } else if (p.temp < 94) {
    p.overheatWarned = false;
    p.engineHealth = Math.min(100, p.engineHealth + 1.05 * dt);
  }
  if (p.stall && !p.stallWarned) {
    p.stallWarned = true;
    showToast('失速警告', '速度过低，俯冲换取速度', '#ffd070', 1.8);
  } else if (!p.stall && p.speed > 190) {
    p.stallWarned = false;
  }

  // Horizontal motion. Top-down projection of the flight path; altitude is energy,
  // not a camera axis.
  p.vx = Math.cos(p.heading) * p.speed * SPEED_SCALE;
  p.vy = Math.sin(p.heading) * p.speed * SPEED_SCALE;
  p.x += p.vx * dt;
  p.y += p.vy * dt;
  const edge = 36;
  p.outOfBounds = false;
  if (p.x < edge || p.x > WORLD_W - edge || p.y < edge || p.y > WORLD_H - edge) {
    p.outOfBounds = true;
    p.x = clamp(p.x, edge, WORLD_W - edge);
    p.y = clamp(p.y, edge, WORLD_H - edge);
    if (p.borderCooldown <= 0) {
      p.borderCooldown = 6;
      showToast('接近战区边界', '调头，别把空域浪费在边界上', '#ffcf7b', 1.7);
    }
  }

  if (p.alt <= 185) {
    destroyPlayer('撞地', true);
    return;
  }
  if (p.engineHealth <= 0) {
    destroyPlayer('引擎烧毁', false);
    return;
  }

  if (!p.repairActive && isActionDown('cannon')) {
    if (p.turretActive) {
      if (p.turretCooldown <= 0) firePlayerTurret();
    } else {
      firePlayerCannon();
    }
  }
  if (!p.repairActive && isActionDown('secondary')) fireRoleSecondary();

  // Contrails / damage smoke.
  p.trailCooldown -= dt;
  if (p.trailCooldown <= 0 && (p.alt > 20000 || p.ab)) {
    p.trailCooldown = p.ab ? 0.045 : 0.12;
    addParticle(
      p.x - Math.cos(p.heading) * 9, p.y - Math.sin(p.heading) * 9,
      -Math.cos(p.heading) * rand(2, 8), -Math.sin(p.heading) * rand(2, 8),
      p.ab ? 0.6 : 1.1, rand(1, 2.5), p.ab ? 'rgba(221,239,223,0.5)' : 'rgba(232,246,239,0.3)',
      'smoke', 0, 0.99
    );
  }
  p.smokeCooldown -= dt;
  if (p.smokeCooldown <= 0 && (p.temp > 104 || p.engineHealth < 45)) {
    p.smokeCooldown = 0.09;
    addParticle(
      p.x - Math.cos(p.heading) * 8, p.y - Math.sin(p.heading) * 8,
      -Math.cos(p.heading) * rand(8, 20) + rand(-6, 6),
      -Math.sin(p.heading) * rand(8, 20) + rand(-6, 6),
      rand(0.35, 0.8), rand(1, 3), p.engineHealth < 45 ? '#4a4640' : '#817a68', 'smoke', -2, 0.97
    );
  }

  updateMapCollision(p, dt);

  if (g.audioTick <= 0) {
    g.audioTick = 0.12;
    Sound.engine(clamp((p.speed - 90) / 760, 0, 1), p.ab, true);
  }
}

function updateEnemies(dt) {
  const g = game;
  const p = g.player;
  for (const e of g.enemies) {
    if (!e || e.dead) continue;
    e.hitFlash = Math.max(0, e.hitFlash - dt * 5);
    if (e.kind === 'drone') {
      updateDrone(e, dt, p);
    } else {
      updateFighter(e, dt, p);
    }
    if (e.dead) continue;
    e.vx = Math.cos(e.heading) * e.speed * SPEED_SCALE;
    e.vy = Math.sin(e.heading) * e.speed * SPEED_SCALE;
    e.x = clamp(e.x + e.vx * dt, 70, WORLD_W - 70);
    e.y = clamp(e.y + e.vy * dt, 70, WORLD_H - 70);
    e.alt = clamp(e.alt, 1200, 43000);
  }
  g.enemies = g.enemies.filter(e => !e.dead);
}

function updateDrone(e, dt, p) {
  e.phase += dt * 0.55;
  e.heading = wrapAngle(e.baseHeading + Math.sin(e.phase * 0.72) * 0.34);
  e.speed = lerp(e.speed, 122 + Math.sin(e.phase * 0.8) * 8, dt * 1.2);
  const targetAlt = e.baseAlt + Math.sin(e.phase * 0.62) * 950;
  e.alt = lerp(e.alt, targetAlt, clamp(dt * 0.8, 0, 1));
  if (e.x < 110 || e.x > WORLD_W - 110 || e.y < 110 || e.y > WORLD_H - 110) {
    e.baseHeading = wrapAngle(Math.atan2(WORLD_H / 2 - e.y, WORLD_W / 2 - e.x));
  }
}

function updateFighter(e, dt, p) {
  if (!p.alive) return;
  e.phase += dt;
  const dx = p.x - e.x;
  const dy = p.y - e.y;
  const d = Math.hypot(dx, dy) || 1;
  const angleToPlayer = Math.atan2(dy, dx);
  e.gunCooldown -= dt;
  e.missileCooldown -= dt;
  e.flareCooldown = Math.max(0, e.flareCooldown - dt);
  e.evadeTimer = Math.max(0, e.evadeTimer - dt);
  e.gunShotCooldown -= dt;
  e.reactionCooldown = Math.max(0, (e.reactionCooldown || 0) - dt);

  let desired = angleToPlayer;
  if (e.evadeTimer > 0) {
    desired = e.heading + e.evadeDir * 1.6;
  } else if (d < 320) {
    // Give the close-in chase a little overshoot and weave instead of a
    // perfectly glued pursuit.
    desired = angleToPlayer + (Math.sin(e.phase * 1.7) >= 0 ? 0.40 : -0.40);
  }
  desired += Math.sin(e.phase * 1.05) * 0.14;
  if (e.x < 170 || e.x > WORLD_W - 170 || e.y < 170 || e.y > WORLD_H - 170) {
    desired = Math.atan2(WORLD_H / 2 - e.y, WORLD_W / 2 - e.x);
  }
  const aiEngine = moduleRatio(e, 'engine');
  const aiWing = moduleRatio(e, 'wing');
  const aiTail = moduleRatio(e, 'tail');
  const turnRate = (1.14 + (e.evadeTimer > 0 ? 0.26 : 0)) * (e.turnMult || 1) *
    (1 - clamp((e.alt - 32000) / 80000, 0, 0.2)) * (0.55 + aiWing * 0.45) * (0.72 + aiTail * 0.28);
  e.heading = turnToward(e.heading, desired, turnRate * dt);

  let targetSpeed = (390 + (d > 520 ? 80 : 0)) * (e.speedMult || 1) * (0.62 + aiEngine * 0.38);
  if (e.evadeTimer > 0) targetSpeed += 85;
  if (Math.abs(angleDiff(e.heading, angleToPlayer)) > 0.9) targetSpeed -= 50;
  e.speed = lerp(e.speed, clamp(targetSpeed, 160, 980), clamp(dt * 0.8, 0, 1));

  const desiredAlt = clamp(p.alt + e.altBias, 2600, 39500);
  const altDelta = desiredAlt - e.alt;
  const altRate = e.evadeTimer > 0 ? 700 : 1300;
  e.alt += clamp(altDelta, -altRate * dt, altRate * dt);

  const aim = Math.abs(angleDiff(e.heading, angleToPlayer));
  const altDiff = Math.abs(e.alt - p.alt);
  const aiWeapons = !(e.modules && e.modules.weapons && e.modules.weapons.destroyed);

  // Cannon bursts while the target is in front and near.
  if (aiWeapons && e.gunBurst > 0) {
    e.gunBurst -= dt;
    if (e.gunShotCooldown <= 0) {
      e.gunShotCooldown = 0.085;
      fireEnemyCannon(e);
    }
  } else if (aiWeapons && d < (game.mode === 'bvr' ? 800 : 285) && aim < 0.19 && altDiff < 3300 && e.gunCooldown <= 0) {
    e.gunBurst = 0.30 + rand(0, 0.22);
    e.gunCooldown = 1.25 + rand(0, 1.1);
    e.gunShotCooldown = 0;
  }

  // IR missile launches.
  if (aiWeapons && e.missileCount > 0 && e.missileCooldown <= 0 && d > 230 && d < 1120 && aim < 0.46 && altDiff < 7200) {
    e.missileCount--;
    e.missileCooldown = 9.5 + rand(0, 5.5);
    launchEnemyMissile(e, 'AAM');
  }

  // Defensive reaction: dodge and/or flares. Both layers count independently;
  // an un-countered missile is allowed to reach the target.
  if (e.reactionCooldown <= 0) {
    const threats = game.missiles.filter(m => m.alive && m.side === 'player' && m.target === e &&
      (m.age || 0) > 0.08 && dist(m.x, m.y, e.x, e.y) < 780);
    if (threats.length) {
      const tier = clamp(e.tier || 5, 1, 10);
      const evadeChance = clamp(0.16 + tier * 0.035, 0.20, 0.58);
      const flareChance = e.flares > 0 ? clamp(0.24 + tier * 0.032, 0.28, 0.60) : 0;
      let evaded = false;
      let flared = false;
      if (e.evadeTimer <= 0 && Math.random() < evadeChance) {
        e.evadeTimer = 1.35 + rand(0, 0.45);
        e.evadeDir = rand() < 0.5 ? -1 : 1;
        evaded = true;
        addFloater(e.x, e.y - 12, 'EVADE', '#eaf5cf');
      }
      if (flareChance > 0 && e.flareCooldown <= 0 && Math.random() < flareChance) {
        emitEnemyFlares(e);
        flared = true;
      }
      for (const m of threats) {
        if (evaded) m.targetEvaded = true;
        if (flared) m.flareCountered = true;
      }
      e.reactionCooldown = 0.9 + rand(0, 1.15);
    }
  }

  // Little exhaust if running hard.
  if (Math.random() < dt * 8) {
    addParticle(
      e.x - Math.cos(e.heading) * 8, e.y - Math.sin(e.heading) * 8,
      -Math.cos(e.heading) * rand(7, 22) + rand(-4, 4),
      -Math.sin(e.heading) * rand(7, 22) + rand(-4, 4),
      rand(0.25, 0.6), rand(1, 2), 'rgba(235,230,210,0.35)', 'smoke', 0, 0.98
    );
  }
}

function updateGround(dt) {
  const g = game;
  const p = g.player;
  for (const gv of g.ground) {
    if (!gv || gv.dead) continue;
    gv.hitFlash = Math.max(0, gv.hitFlash - dt * 5);
    gv.fireCooldown -= dt;
    gv.samCooldown = (gv.samCooldown === undefined ? 6 : gv.samCooldown) - dt;
    if (!gv.naval) updateLandVehicle(gv, dt);
    if (gv.naval) {
      // Ships patrol slowly across open water and leave a soft wake.
      gv.phase += dt * 0.22;
      gv.heading = wrapAngle(gv.heading + Math.sin(gv.phase) * 0.018 * dt);
      if (gv.x < 190 || gv.x > WORLD_W - 190 || gv.y < 190 || gv.y > WORLD_H - 190) {
        gv.heading = turnToward(gv.heading, Math.atan2(WORLD_H / 2 - gv.y, WORLD_W / 2 - gv.x), dt * 0.16);
      }
      gv.vx = Math.cos(gv.heading) * gv.speed;
      gv.vy = Math.sin(gv.heading) * gv.speed;
      const nx = clamp(gv.x + gv.vx * dt, 120, WORLD_W - 120);
      const ny = clamp(gv.y + gv.vy * dt, 120, WORLD_H - 120);
      if (navalPointBlocked(nx, ny, gv.radius + 2, gv)) {
        gv.heading += 0.9;
      } else {
        gv.x = nx;
        gv.y = ny;
      }
      gv.wakeCooldown -= dt;
      if (gv.wakeCooldown <= 0) {
        gv.wakeCooldown = 0.11;
        addParticle(
          gv.x - Math.cos(gv.heading) * (gv.radius + 8) + rand(-5, 5),
          gv.y - Math.sin(gv.heading) * (gv.radius + 8) + rand(-5, 5),
          -Math.cos(gv.heading) * rand(1, 6) + rand(-3, 3),
          -Math.sin(gv.heading) * rand(1, 6) + rand(-3, 3),
          rand(1.1, 1.9), rand(2, 4), 'rgba(235,250,249,0.52)', 'smoke', 0, 0.99
        );
      }
    }
    gv.turretAngle = lerpAngleSimple(gv.turretAngle, Math.atan2(p.y - gv.y, p.x - gv.x), clamp(dt * 2.4, 0, 1));
    if (!p.alive) continue;
    const d = dist(gv.x, gv.y, p.x, p.y);
    if (gv.type === 'spaag' || gv.type === 'destroyer' || gv.type === 'corvette') {
      const flakRange = gv.naval ? (gv.type === 'destroyer' ? 920 : 720) : 650;
      const flakAlt = gv.naval ? (gv.type === 'destroyer' ? 15000 : 12000) : 10700;
      if (d < flakRange && p.alt < flakAlt && gv.fireCooldown <= 0) {
        gv.fireCooldown = (gv.naval ? 2.4 : 2.9) + rand(0, 1.6);
        spawnFlak(gv);
        if (gv.naval) {
          addParticle(gv.x + Math.cos(gv.turretAngle) * 9, gv.y + Math.sin(gv.turretAngle) * 9,
            Math.cos(gv.turretAngle) * 22, Math.sin(gv.turretAngle) * 22,
            0.24, 2, '#fff2c8', 'muzzle');
        }
      }
    }
    // Ground/naval missile racks mirror the player: no player missiles means
    // no SAM/anti-ship racks in this sortie.
    const hasMissileRack = p.missileCapable && (gv.naval || gv.type === 'sam' || gv.type === 'spaag');
    if (hasMissileRack) {
      const samRange = gv.naval ? (gv.type === 'destroyer' ? 1800 : 1600) : (gv.type === 'sam' ? 1560 : 1180);
      if (d < samRange && p.alt > 500 && gv.samCooldown <= 0) {
        gv.samCooldown = gv.naval ? 8.2 + rand(0, 3.2) : (gv.type === 'sam' ? 7.5 + rand(0, 3.0) : 10.5 + rand(0, 3.5));
        launchEnemyMissile(gv, 'SAM');
        addParticle(gv.x, gv.y, 0, 0, 0.8, 9, 'rgba(255,226,161,0.6)', 'smoke', -3, 0.98);
      }
    }
  }
}

function lerpAngleSimple(a, b, t) {
  return a + angleDiff(a, b) * t;
}

function spawnFlak(gv) {
  const p = game.player;
  const lead = clamp(dist(gv.x, gv.y, p.x, p.y) / 900, 0.18, 0.75);
  const tx = p.x + Math.cos(p.heading) * p.speed * SPEED_SCALE * lead;
  const ty = p.y + Math.sin(p.heading) * p.speed * SPEED_SCALE * lead;
  for (let i = 0; i < 3; i++) {
    game.flak.push({
      x:tx + rand(-48, 48), y:ty + rand(-48, 48),
      delay:0.55 + i * 0.16 + rand(0, 0.1), life:1.5,
      exploded:false, radius:43, from:gv, alt:p.alt + rand(-700, 700),
      seed:rand(0, TAU)
    });
  }
  addParticle(gv.x, gv.y, 0, 0, 0.38, 4, '#ffe49c', 'flash');
}

/* ------------------------------------------------------------------ */
/* Projectile / effects updates                                        */
/* ------------------------------------------------------------------ */
function updateBullets(dt) {
  const g = game;
  const p = g.player;
  for (const b of g.bullets) {
    if (!b.alive) continue;
    b.life -= dt;
    if (b.side === 'player' && b.guaranteedTarget) {
      const gt = b.guaranteedTarget;
      if (!gt || gt.dead || gt.alive === false || !hasLineOfSight(p, gt)) {
        b.guaranteedTarget = null;
      } else {
        // Mouse dot is inside the target box: make the round follow that
        // target to impact instead of relying on a lead approximation.
        const hd = Math.hypot(gt.x - b.x, gt.y - b.y);
        const sp = Math.max(260, Math.hypot(b.vx, b.vy));
        if (hd > 0.02) {
          b.vx = (gt.x - b.x) / hd * sp;
          b.vy = (gt.y - b.y) / hd * sp;
        }
        b.vAlt = ((gt.alt || 0) - b.alt) / Math.max(0.02, hd / sp);
      }
    }
    b.prevX = b.x;
    b.prevY = b.y;
    b.prevAlt = b.alt;
    b.x += b.vx * dt;
    b.y += b.vy * dt;
    b.alt += (b.vAlt || 0) * dt;
    if (b.life <= 0 || b.x < 20 || b.x > WORLD_W - 20 || b.y < 20 || b.y > WORLD_H - 20) {
      b.alive = false;
      continue;
    }
    if (b.side === 'player') {
      // Air targets.
      for (const e of g.enemies) {
        if (!e || e.dead) continue;
        const assistPad = b.assisted ? 3.5 : 0;
        const hitRadius = e.radius + b.radius + assistPad;
        // Convert altitude to the same visual scale as the 3D model so a
        // tracer has to actually pass through the aircraft, not a 3km-tall box.
        if (Math.abs(b.alt - e.alt) * 0.022 > hitRadius) continue;
        if (segmentHitsCircle(b.prevX, b.prevY, b.x, b.y, e.x, e.y, hitRadius)) {
          b.alive = false;
          g.stats.cannonHits++;
          hitFlashEntity(e);
          for (let i = 0; i < 7; i++) {
            addParticle(b.x + rand(-3, 3), b.y + rand(-3, 3), -b.vx * 0.10 + rand(-24, 24), -b.vy * 0.10 + rand(-24, 24), rand(0.16, 0.4), rand(1.2, 3), i < 4 ? '#fff0b0' : '#ffb56d', 'spark');
          }
          if (Scene3D && typeof Scene3D.spawnHitSpark === 'function') Scene3D.spawnHitSpark(b.x, b.alt, b.y, 1.0);
          damageEnemy(e, b.damage, 'cannon');
          g.hitMarker = {
            x:b.x, y:b.y, alt:b.alt, t:0.34, max:0.34,
            kill:!!e.dead
          };
          break;
        }
      }
      if (!b.alive) continue;
      // Normal cannon strafing needs low altitude; heavy attack guns and
      // rockets are cleared for ground work from the strike profile.
      if (b.alt < 6600 || b.groundAssist || b.kind === 'rocket' || (b.owner && b.owner.roleClass === 'attack')) {
        for (const gv of g.ground) {
          if (!gv || gv.dead) continue;
          if (!hasLineOfSight(p, gv)) continue;
          // A tracer crossing the ground target's x/y footprint at 3,000 ft
          // is not a hit; it must actually pass through the vehicle's volume.
          if (Math.abs((b.alt || 0) - (gv.alt || 0)) * 0.022 > 10 + gv.radius * 0.25) continue;
          if (segmentHitsCircle(b.prevX, b.prevY, b.x, b.y, gv.x, gv.y, gv.radius + b.radius)) {
            b.alive = false;
            g.stats.cannonHits++;
            gv.hitFlash = 0.1;
            addParticle(b.x, b.y, -b.vx * 0.1, -b.vy * 0.1, 0.25, 2, '#ffdd93', 'spark');
            damageGround(gv, b.damage, 'cannon');
            break;
          }
        }
      }
    } else {
      if (p.alive && Math.abs(b.alt - p.alt) * 0.022 <= 10 + b.radius &&
          segmentHitsCircle(b.prevX, b.prevY, b.x, b.y, p.x, p.y, 10 + b.radius)) {
        b.alive = false;
        for (let i = 0; i < 4; i++) {
          addParticle(b.x + rand(-3, 3), b.y + rand(-3, 3), rand(-18, 18), rand(-18, 18), rand(0.14, 0.3), rand(1, 2.4), '#ffe2a3', 'spark');
        }
        if (Scene3D && typeof Scene3D.spawnHitSpark === 'function') Scene3D.spawnHitSpark(b.x, p.alt, b.y, 0.9);
        damagePlayer(b.damage, 'cannon', {
          x:b.x, y:b.y, alt:b.alt,
          fromX:b.owner ? b.owner.x : b.x - b.vx * 0.35,
          fromY:b.owner ? b.owner.y : b.y - b.vy * 0.35,
          fromAlt:b.owner ? b.owner.alt : b.alt,
          vx:b.vx, vy:b.vy
        });
      }
    }
  }
  g.bullets = g.bullets.filter(b => b.alive);
  if (g.bullets.length > 160) g.bullets.splice(0, g.bullets.length - 160);
}

function updateMissiles(dt) {
  const g = game;
  const p = g.player;
  for (const m of g.missiles) {
    if (!m || !m.alive) continue;
    m.life -= dt;
    m.age = (m.age || 0) + dt;
    if (m.life <= 0) {
      m.alive = false;
      explosionAt(m.x, m.y, 0.45, 'air', m.alt);
      continue;
    }
    let tx = null, ty = null;
    if (m.targetFlare) {
      const fl = m.targetFlare;
      if (fl.life > 0) {
        tx = fl.x; ty = fl.y;
        m.lastPoint.x = tx; m.lastPoint.y = ty;
      } else {
        tx = m.lastPoint.x; ty = m.lastPoint.y;
      }
    } else if (m.target && !m.target.dead && m.target.alive !== false) {
      tx = m.target.x;
      ty = m.target.y;
      m.lastPoint.x = tx; m.lastPoint.y = ty;
    } else {
      tx = m.lastPoint.x; ty = m.lastPoint.y;
    }
    let targetAlt = m.alt;
    if (m.targetFlare) targetAlt = m.targetFlare.alt || 0;
    else if (m.target && !m.target.dead) targetAlt = m.target.alt || 0;
    m.alt = lerp(m.alt, targetAlt, clamp(dt * 2.1, 0, 1));
    const desired = Math.atan2(ty - m.y, tx - m.x);
    m.heading = turnToward(m.heading, desired, m.turnRate * dt);
    m.speed = Math.min(m.maxSpeed, m.speed + 460 * dt);
    m.x += Math.cos(m.heading) * m.speed * dt;
    m.y += Math.sin(m.heading) * m.speed * dt;
    m.smokeCooldown -= dt;
    if (m.smokeCooldown <= 0) {
      m.smokeCooldown = 0.032;
      addParticle(
        m.x - Math.cos(m.heading) * 5, m.y - Math.sin(m.heading) * 5,
        -Math.cos(m.heading) * rand(5, 14) + rand(-3, 3),
        -Math.sin(m.heading) * rand(5, 14) + rand(-3, 3),
        rand(0.45, 1.0), rand(1, 2.5),
        m.side === 'player' ? 'rgba(236,242,220,0.55)' : 'rgba(235,212,184,0.5)',
        'smoke', 0, 0.985
      );
    }
    if (m.side === 'player') {
      const countered = !!(m.targetEvaded || m.flareCountered);
      if (countered && m.target && !m.target.dead) {
        if (dist(m.x, m.y, m.target.x, m.target.y) < 120) {
          m.alive = false;
          g.stats.missileMisses = (g.stats.missileMisses || 0) + 1;
          explosionAt(m.x, m.y, 0.22, 'air', m.alt);
          addFloater(m.target.x, m.target.y - 14,
            m.flareCountered ? 'FLARE DECOY' : 'EVADED',
            m.flareCountered ? '#ffe0a0' : '#d6f0c8');
        }
        if (!m.alive) continue;
      }
      for (const e of g.enemies) {
        if (!e || e.dead) continue;
        if (countered) continue;
        if (m.target && m.target.kind !== 'ground' && e !== m.target) continue;
        const pad = m.target === e ? 46 : 0;
        if (len2(m.x, m.y, e.x, e.y) < (e.radius + m.radius + 3 + pad) * (e.radius + m.radius + 3 + pad)) {
          m.alive = false;
          g.stats.missileHits++;
          explosionAt(m.x, m.y, pad ? 1.05 : 0.8, 'air', e.alt);
          damageEnemy(e, m.damage, 'missile', {
            x:m.x, y:m.y, alt:m.alt,
            fromX:p.x, fromY:p.y, fromAlt:p.alt,
            vx:Math.cos(m.heading) * m.speed,
            vy:Math.sin(m.heading) * m.speed
          });
          break;
        }
      }
      if (!m.alive) continue;
      for (const gv of g.ground) {
        if (!gv || gv.dead) continue;
        if (Math.abs((m.alt || 0) - (gv.alt || 0)) * 0.022 > 10 + gv.radius * 0.25) continue;
        if (len2(m.x, m.y, gv.x, gv.y) < (gv.radius + m.radius + 4) * (gv.radius + m.radius + 4)) {
          if (!hasLineOfSight(p, gv)) continue;
          m.alive = false;
          g.stats.missileHits++;
          explosionAt(m.x, m.y, 1.05, 'ground', 0);
          damageGround(gv, m.damage, 'missile');
          break;
        }
      }
      if (!m.alive) continue;
      if (m.targetFlare && m.targetFlare.life > 0 && dist(m.x, m.y, m.targetFlare.x, m.targetFlare.y) < 10) {
        m.alive = false;
        explosionAt(m.x, m.y, 0.35, 'air', m.alt);
      }
    } else {
      if (!m.targetFlare && p.alive && len2(m.x, m.y, p.x, p.y) < (10 + m.radius) * (10 + m.radius)) {
        m.alive = false;
        explosionAt(m.x, m.y, 0.7, 'air', p.alt);
        const missileVx = Math.cos(m.heading) * m.speed;
        const missileVy = Math.sin(m.heading) * m.speed;
        damagePlayer(m.damage, 'missile', {
          x:m.x, y:m.y, alt:m.alt,
          fromX:m.owner ? m.owner.x : m.x - missileVx * 0.4,
          fromY:m.owner ? m.owner.y : m.y - missileVy * 0.4,
          fromAlt:m.owner ? m.owner.alt : m.alt,
          vx:missileVx, vy:missileVy
        });
        if (p.alive) addFloater(p.x, p.y - 14, 'MISSILE HIT', '#ff9a8f');
      }
      if (m.targetFlare && m.targetFlare.life > 0 && dist(m.x, m.y, m.targetFlare.x, m.targetFlare.y) < 10) {
        m.alive = false;
        explosionAt(m.x, m.y, 0.35, 'air', m.alt);
      }
    }
  }
  g.missiles = g.missiles.filter(m => m.alive);
}

function updateFlares(dt) {
  const g = game;
  for (const f of g.flares) {
    f.life -= dt;
    f.vx *= Math.pow(0.90, dt * 60);
    f.vy *= Math.pow(0.90, dt * 60);
    f.vx += rand(-4, 4) * dt * 20;
    f.vy += rand(-4, 4) * dt * 20;
    f.x += f.vx * dt;
    f.y += f.vy * dt;
    f.trailCooldown -= dt;
    if (f.trailCooldown <= 0) {
      f.trailCooldown = 0.045;
      addParticle(f.x, f.y, rand(-5, 5), rand(-5, 5), rand(0.35, 0.8), rand(1, 3), 'rgba(176,164,137,0.55)', 'smoke', -3, 0.96);
      addParticle(f.x + rand(-1, 1), f.y + rand(-1, 1), rand(-2, 2), rand(-2, 2), rand(0.08, 0.18), 1.5, pick(['#fff7c6','#ffd15c','#ffa442']), 'spark');
    }
  }
  g.flares = g.flares.filter(f => f.life > 0);
}

function updateFlak(dt) {
  const g = game;
  const p = g.player;
  for (const f of g.flak) {
    f.delay -= dt;
    f.life -= dt;
    if (!f.exploded && f.delay <= 0) {
      f.exploded = true;
      for (let i = 0; i < 14; i++) {
        const a = rand(0, TAU), s = rand(8, 46);
        addParticle(f.x, f.y, Math.cos(a) * s, Math.sin(a) * s, rand(0.25, 0.65), rand(1, 3), pick(['#ffe7a0','#f5c76c','#6d665b','#443f36']), i < 7 ? 'boom' : 'smoke', 4, 0.96);
      }
      addParticle(f.x, f.y, 0, 0, 0.13, 7, '#fff2b7', 'flash');
      if (Scene3D) Scene3D.spawnFlak(f.x, f.y, f.alt);
      if (p.alive && p.alt < 11400 && dist(f.x, f.y, p.x, p.y) < f.radius) {
        const falloff = 1 - dist(f.x, f.y, p.x, p.y) / f.radius;
        damagePlayer(6 + falloff * 11, 'flak', {
          x:f.x, y:f.y, alt:f.alt,
          fromX:f.x, fromY:f.y, fromAlt:f.alt
        });
      }
      game.shake = Math.max(game.shake, 1.25);
      if (dist(f.x, f.y, p.x, p.y) < 500) Sound.noise(0.18, 0.035, 500, 0.8, 100);
    }
  }
  g.flak = g.flak.filter(f => f.life > 0 || !f.exploded);
}

function updateParticles(dt) {
  if (!game) return;
  const ps = game.particles;
  for (let i = ps.length - 1; i >= 0; i--) {
    const p = ps[i];
    p.life -= dt;
    if (p.life <= 0) {
      ps.splice(i, 1);
      continue;
    }
    p.vy += p.gravity * dt;
    const drag = Math.pow(p.drag, dt * 60);
    p.vx *= drag;
    p.vy *= drag;
    p.x += p.vx * dt;
    p.y += p.vy * dt;
  }
  const fl = game.floaters;
  for (let i = fl.length - 1; i >= 0; i--) {
    fl[i].life -= dt;
    fl[i].y -= 11 * dt;
    if (fl[i].life <= 0) fl.splice(i, 1);
  }
}

function updateFlakOnly(dt) {
  // Flak visuals are carried by the particle system; nothing else to advance here.
}

function updateCamera(dt) {
  const p = game.player;
  const lead = 48 + clamp(p.speed * 0.04, 0, 26);
  const tx = clamp(p.x - VW / 2 + Math.cos(p.heading) * lead, 0, WORLD_W - VW);
  const ty = clamp(p.y - VH / 2 + Math.sin(p.heading) * lead, 0, WORLD_H - VH);
  const k = 1 - Math.exp(-dt * 5.6);
  game.camera.x = lerp(game.camera.x, tx, k);
  game.camera.y = lerp(game.camera.y, ty, k);
}

function updateClouds(dt) {
  for (const c of game.clouds) {
    c.x += c.speed * dt;
    if (c.x > WORLD_W + c.w) c.x = -c.w;
  }
}

function updateAmbient(dt) {
  const list = game.ambient;
  for (const a of list) {
    a.x += a.vx * a.z * dt;
    a.y += a.vy * a.z * dt;
    if (a.x < -8) a.x = VW + 8;
    if (a.x > VW + 8) a.x = -8;
    if (a.y > VH + 8) { a.y = -8; a.x = Math.random() * VW; }
    if (a.y < -8) a.y = VH + 8;
  }
}

function updateToast(dt) {
  if (!game || !game.toast) return;
  game.toast.t += dt;
  if (game.toast.t > game.toast.dur) game.toast = null;
}

function updateTips() {
  const g = game;
  while (g.tipIndex < g.tips.length && g.time >= g.tips[g.tipIndex].at) {
    const tip = g.tips[g.tipIndex++];
    showToast(tip.title, tip.sub, tip.color, 2.5);
  }
}

function updateSpawns(dt) {
  const g = game;
  if (!g.def.total || g.mode === 'strike' || g.mode === 'sea') return;
  if (g.spawned >= g.def.total) return;
  g.spawnDelay -= dt;
  const active = g.enemies.filter(e => !e.dead).length;
  if (active >= g.def.maxActive || g.spawnDelay > 0) return;
  if (g.kills >= g.def.total) return;
  const p = g.player;
  const forward = p.heading + rand(-1.1, 1.1);
  const d = g.mode === 'range' ? rand(720, 1050) : rand(900, 1350);
  const x = clamp(p.x + Math.cos(forward) * d, 120, WORLD_W - 120);
  const y = clamp(p.y + Math.sin(forward) * d, 120, WORLD_H - 120);
  const alt = clamp(p.alt + rand(-2600, 2600), 3000, 33000);
  if (g.mode === 'range') {
    g.enemies.push(createDrone(x, y, alt, forward + Math.PI * 0.15));
  } else {
    g.enemies.push(createFighter(x, y, alt, Math.atan2(p.y - y, p.x - x)));
  }
  g.spawned++;
  g.spawnDelay = g.mode === 'range' ? 1.35 : 2.2;
}

/* ------------------------------------------------------------------ */
/* Damage and mission state                                            */
/* ------------------------------------------------------------------ */
function hitFlashEntity(e) {
  e.hitFlash = 0.1;
}

function finishEnemyKill(e) {
  if (!e || e.dead) return;
  e.dead = true;
  e.alive = false;
  game.kills++;
  game.score += e.score;
  explosionAt(e.x, e.y, e.kind === 'fighter' ? 1.3 : 0.85, 'air', e.alt);
  addFloater(e.x, e.y - 9, '+' + e.score, '#d7ff9c');
  game.shake = Math.max(game.shake, e.kind === 'fighter' ? 3.4 : 2.2);
  game.spawnDelay = Math.max(game.spawnDelay, e.kind === 'fighter' ? 2.4 : 1.3);
  Sound.explosion(e.kind === 'fighter');
  if (game.lockTarget === e) updateLockTarget();
  showToast('目标摧毁', `${e.code} ${e.id} · +${e.score}`, '#d7ff9c', 1.5);
  checkMissionComplete();
}

function damageEnemyBvr(e, damage, source, impact) {
  if (!e || e.dead) return;
  e.hitFlash = 0.12;
  if (!e.modules) e.modules = createModules(e.maxHp);
  const imp = impact || {
    fromX:e.x - Math.cos(e.heading || 0) * 60,
    fromY:e.y - Math.sin(e.heading || 0) * 60,
    alt:e.alt
  };
  // Component algorithm: pick the module facing the impact (geometry +
  // source weights), damage that component, then test for a lethal
  // combination. Enemy HP is never subtracted; the bar is only a derived
  // display of destroyed components.
  let key = chooseImpactModule(e, imp, source === 'missile' ? 'missile' : source);
  if (!key || (e.modules[key] && e.modules[key].destroyed)) {
    key = Object.keys(e.modules).find(k => e.modules[k] && !e.modules[k].destroyed) || null;
  }
  if (!key) { finishEnemyKill(e); return; }
  const mod = e.modules[key];
  mod.hp = Math.max(0, mod.hp - Math.max(mod.max * 1.25, damage * 2.4));
  if (mod.hp <= 0) mod.destroyed = true;

  // A missile has a chance to spray a neighboring component as well.
  if (source === 'missile' && Math.random() < 0.4) {
    const others = Object.keys(e.modules).filter(k => k !== key && e.modules[k] && !e.modules[k].destroyed);
    if (others.length) {
      const k2 = others[(Math.random() * others.length) | 0];
      const m2 = e.modules[k2];
      m2.hp = Math.max(0, m2.hp - m2.max * 0.55);
      if (m2.hp <= 0) m2.destroyed = true;
    }
  }

  const destroyed = Object.keys(e.modules).filter(k => e.modules[k] && e.modules[k].destroyed);
  const dead = e.modules.engine.destroyed || e.modules.wing.destroyed || e.modules.tail.destroyed ||
    (e.modules.avionics.destroyed && e.modules.weapons.destroyed) || destroyed.length >= 3;
  e.hp = e.maxHp * Math.max(0, 1 - destroyed.length / 5);
  if (dead) {
    finishEnemyKill(e);
    return;
  }
  const hitLabel = MODULE_DEFS[key] ? MODULE_DEFS[key].label : key;
  addFloater(e.x, e.y - 12, `${hitLabel} 损毁`, '#ffb08d');
  Sound.hit();
}

function damageEnemy(e, damage, source, impact = null) {
  if (!e || e.dead) return;
  if (game && game.mode === 'bvr' && e.kind === 'fighter') {
    damageEnemyBvr(e, damage, source, impact);
    return;
  }
  e.hp -= damage;
  e.hitFlash = 0.12;
  if (e.hp > 0) {
    if (e.kind === 'fighter') applyModuleDamage(e, damage, source, false);
    Sound.hit();
    return;
  }
  finishEnemyKill(e);
}

function damageGround(gv, damage, source) {
  if (!gv || gv.dead) return;
  gv.hp -= damage;
  gv.hitFlash = 0.12;
  if (gv.hp > 0) {
    Sound.hit();
    return;
  }
  gv.dead = true;
  gv.alive = false;
  game.kills++;
  game.score += gv.score;
  explosionAt(gv.x, gv.y, gv.naval ? 1.8 : 1.5, 'ground', 0);
  if (gv.naval) {
    for (let i = 0; i < 22; i++) {
      const a = rand(0, TAU);
      addParticle(
        gv.x + Math.cos(a) * rand(4, 25), gv.y + Math.sin(a) * rand(4, 20),
        Math.cos(a) * rand(8, 30), Math.sin(a) * rand(8, 30),
        rand(0.5, 1.4), rand(1.5, 4), pick(['#e8f8f8','#c8e7e9','#9dcfd6']),
        'smoke', -5, 0.97
      );
    }
  } else {
    bakeCrater(gv, true);
  }
  addFloater(gv.x, gv.y - 10, '+' + gv.score, '#ffd77a');
  game.shake = Math.max(game.shake, 4.0);
  Sound.explosion(true);
  if (game.lockTarget === gv) updateLockTarget();
  showToast(gv.naval ? '敌舰击沉' : '防空阵地摧毁', `${gv.code} ${gv.id} · +${gv.score}`, gv.naval ? '#8ed8dd' : '#ffd77a', 1.6);
  checkMissionComplete();
}

function damagePlayer(amount, source, impact = null) {
  if (!game) return;
  const p = game.player;
  if (!p.alive || appState !== 'playing') return;
  const hitModule = chooseImpactModule(p, impact, source);
  p.hp -= amount;
  p.hitFlash = 0.28;
  p.lastHitModule = hitModule;
  p.lastHitTime = game.time;
  game.hitFlash = Math.min(1, game.hitFlash + 0.32);
  game.shake = Math.max(game.shake, 2.0);
  game.stats.hitsTaken++;
  Sound.hit();
  if (impact && Number.isFinite(impact.x)) {
    if (Scene3D && typeof Scene3D.spawnHitSpark === 'function') {
      Scene3D.spawnHitSpark(impact.x, Number.isFinite(impact.alt) ? impact.alt : p.alt, impact.y, 1.05);
    }
    for (let i = 0; i < 6; i++) {
      addParticle(impact.x, impact.y, rand(-22, 22), rand(-22, 22), rand(0.15, 0.32), rand(1, 2.4), '#ffd79a', 'spark');
    }
  }
  if (p.hp > 0) {
    applyModuleDamage(p, amount, source, true, hitModule);
    if (hitModule) {
      const label = MODULE_DEFS[hitModule].label;
      addFloater(p.x, p.y - 12, `${label}受创`, hitModule === 'engine' ? '#ffb38a' : '#ffd08a');
    }
  }
  if (p.hp <= 0) {
    p.hp = 0;
    destroyPlayer(source === 'missile' ? '导弹命中' : '机体被击毁', false);
  }
}

function destroyPlayer(reason, groundCrash) {
  if (!game || !game.player.alive) return;
  const p = game.player;
  p.alive = false;
  p.hp = 0;
  explosionAt(p.x, p.y, groundCrash ? 2.0 : 1.7, groundCrash ? 'ground' : 'air', p.alt);
  Sound.explosion(true);
  showToast('飞机被击落', reason, '#ff786b', 3.0);
  endGame('loss');
}

function checkMissionComplete() {
  if (!game || game.outcome) return;
  if (game.def.total > 0 && game.kills >= game.def.total) {
    showToast('任务完成', `${game.def.name} · ${game.score} 分`, '#d7ff7a', 2.0);
    Sound.tone(520, 0.14, 'triangle', 0.03, 140);
    setTimeout(() => Sound.tone(720, 0.2, 'triangle', 0.028, 120), 150);
    endGame('win');
  }
}

function endGame(outcome) {
  if (!game || game.outcome) return;
  game.outcome = outcome;
  game.endTime = 0;
  game.overlayDelay = outcome === 'win' ? 0.8 : 1.25;
  const wasDebt = researchPoints < 0;
  let loanBonus = 0;
  if (loanOutstanding > 0) {
    loanBonus = Math.min(100, loanOutstanding);
    loanOutstanding -= loanBonus;
    saveResearchState();
  }
  // A single sortie pays at most 300 research points, including loan bonus.
  const rawResearch = Math.max(30, 25 + game.kills * 24 + Math.round(game.score * 0.04)) + loanBonus;
  const earnedResearch = Math.min(300, Math.max(0, Math.round(rawResearch)));
  game.researchEarned = earnedResearch;
  game.loanBonus = loanBonus;
  addResearchPoints(earnedResearch);
  if (wasDebt && researchPoints >= 0) {
    unlockAchievement('debt-free', '无债一身轻', '司令部的债务已经还清');
  }
  if (researchPoints < 0) {
    game.researchLineGain = 0;
    game.researchTargetName = '';
    game.researchAutoUnlocked = '';
    game.researchDebt = researchPoints;
  } else {
    game.researchDebt = null;
    const lineAward = awardResearchForSortie(game.aircraft, earnedResearch);
    game.researchLineGain = lineAward.gained;
    game.researchTargetName = lineAward.target ? lineAward.target.name : '';
    game.researchAutoUnlocked = lineAward.unlocked ? lineAward.unlocked.name : '';
  }
  appState = 'ended';
  clearKeys();
  resetMouseFlight();
  Sound.engine(0, false, false);
  canvas.style.cursor = 'default';
  syncScreens(true);
  updateDomHud(true);
}

function updateWarningAudio() {
  if (!game || appState !== 'playing') return;
  const p = game.player;
  if (!p.alive) return;
  game.alertCooldown -= 0.0;
  const incoming = game.missiles.some(m => m.side === 'enemy' && m.alive);
  const warning = incoming || p.alt < 1200 || p.temp > 104 || p.speed < 140;
  if (warning && game.alertCooldown <= 0) {
    Sound.warn(incoming ? 'missile' : 'alert');
    game.alertCooldown = incoming ? 0.95 : 1.8;
  }
}

function updateGame(dt) {
  if (!game) return;
  const g = game;
  g.time += dt;
  g.shake = Math.max(0, g.shake - dt * 10);
  g.hitFlash = Math.max(0, g.hitFlash - dt * 2.4);
  g.alertCooldown = Math.max(0, g.alertCooldown - dt);
  g.audioTick = Math.max(0, g.audioTick - dt);
  if (g.hitMarker) {
    g.hitMarker.t -= dt;
    if (g.hitMarker.t <= 0) g.hitMarker = null;
  }

  updateTips();
  updateToast(dt);
  updatePlayer(dt);
  if (appState !== 'playing') return;
  updateEnemies(dt);
  updateGround(dt);
  updateBullets(dt);
  updateBombs(dt);
  updateMissiles(dt);
  updateFlak(dt);
  updateFlares(dt);
  updateParticles(dt);
  updateSpawns(dt);
  updateClouds(dt);
  updateAmbient(dt);
  updateLockTarget();
  updateCamera(dt);
  updateWarningAudio();
}

function updateEnded(dt) {
  if (!game) return;
  game.endTime += dt;
  game.shake = Math.max(0, game.shake - dt * 8);
  game.hitFlash = Math.max(0, game.hitFlash - dt * 2);
  updateParticles(dt);
  updateFlares(dt);
  updateClouds(dt);
  updateAmbient(dt);
}

/* ------------------------------------------------------------------ */
/* Rendering: shared pixel helpers                                     */
/* ------------------------------------------------------------------ */
const vignette = (() => {
  const { canvas:v, ctx:c } = makeCanvas(VW, VH);
  const grad = c.createRadialGradient(VW / 2, VH * 0.45, 55, VW / 2, VH * 0.5, 310);
  grad.addColorStop(0, 'rgba(35,61,66,0)');
  grad.addColorStop(0.7, 'rgba(35,61,66,0.025)');
  grad.addColorStop(0.9, 'rgba(35,61,66,0.11)');
  grad.addColorStop(1, 'rgba(35,61,66,0.30)');
  c.fillStyle = grad;
  c.fillRect(0, 0, VW, VH);
  return v;
})();

const MENU_STARS = Array.from({ length:76 }, (_, i) => ({
  x:hash2(i, 3, 12) * VW,
  y:hash2(i, 7, 22) * 175 + 5,
  ph:hash2(i, 11, 33) * TAU,
  s:hash2(i, 17, 44) < 0.18 ? 2 : 1,
  a:0.22 + hash2(i, 19, 55) * 0.6
}));
const MENU_CLOUDS = Array.from({ length:9 }, (_, i) => ({
  x:hash2(i, 31, 70) * VW,
  y:64 + hash2(i, 32, 71) * 120,
  w:28 + hash2(i, 33, 72) * 68,
  h:5 + hash2(i, 34, 73) * 11,
  speed:2 + hash2(i, 35, 74) * 5,
  alpha:0.035 + hash2(i, 36, 75) * 0.055
}));

function drawPixelDisc(cx, cy, r, color, step = 2) {
  ctx.fillStyle = color;
  for (let y = -r; y < r; y += step) {
    for (let x = -r; x < r; x += step) {
      if (x * x + y * y <= r * r) ctx.fillRect(cx + x, cy + y, step, step);
    }
  }
}

function drawBar(x, y, w, h, frac, color, bg = 'rgba(4,14,13,0.9)', tick = true) {
  ctx.fillStyle = bg;
  ctx.fillRect(x, y, w, h);
  ctx.fillStyle = color;
  ctx.fillRect(x, y, Math.max(1, Math.round(w * clamp(frac, 0, 1))), h);
  if (tick) {
    ctx.fillStyle = 'rgba(2,9,8,0.35)';
    for (let i = 1; i < 5; i++) ctx.fillRect(x + Math.round(w * i / 5), y, 1, h);
  }
  ctx.fillStyle = 'rgba(190,235,218,0.12)';
  ctx.fillRect(x, y, w, 1);
}

function tempColor(t) {
  if (t > 108) return '#ff554d';
  if (t > 94) return '#ffc35a';
  if (t > 72) return '#e8e08a';
  return '#83e0b0';
}

function healthColor(h) {
  if (h < 30) return '#d67b70';
  if (h < 60) return '#d8a966';
  return '#84bfa4';
}

/* ------------------------------------------------------------------ */
/* Main menu                                                           */
/* ------------------------------------------------------------------ */
function drawMenuBackdrop() {
  const top = [4, 12, 17];
  const mid = [14, 35, 38];
  const low = [30, 51, 48];
  for (let y = 0; y < VH; y += 3) {
    const t = y / VH;
    const a = t < 0.55 ? top : mid;
    const b = t < 0.55 ? mid : low;
    const k = t < 0.55 ? t / 0.55 : (t - 0.55) / 0.45;
    const col = `rgb(${Math.round(lerp(a[0], b[0], k))},${Math.round(lerp(a[1], b[1], k))},${Math.round(lerp(a[2], b[2], k))})`;
    ctx.fillStyle = col;
    ctx.fillRect(0, y, VW, 3);
  }
  for (const s of MENU_STARS) {
    const a = s.a * (0.55 + 0.45 * Math.sin(menuT * 1.4 + s.ph));
    ctx.globalAlpha = clamp(a, 0.05, 0.85);
    ctx.fillStyle = s.s > 1 ? '#d9fff0' : '#a5c9bd';
    ctx.fillRect(Math.round(s.x), Math.round(s.y), s.s, s.s);
  }
  ctx.globalAlpha = 1;

  drawPixelDisc(390, 51, 28, 'rgba(169,222,205,0.045)', 4);
  drawPixelDisc(390, 51, 22, 'rgba(196,240,220,0.055)', 3);
  drawPixelDisc(390, 51, 15, '#bedbc8', 3);
  ctx.globalAlpha = 0.22;
  ctx.fillStyle = '#678b80';
  const moonMarks = [[-7,-3,4,3], [3,-8,3,2], [5,4,4,3], [-4,7,3,2]];
  for (const m of moonMarks) ctx.fillRect(390 + m[0], 51 + m[1], m[2], m[3]);
  ctx.globalAlpha = 1;

  for (const c of MENU_CLOUDS) {
    const x = ((c.x + menuT * c.speed) % (VW + c.w * 2)) - c.w;
    ctx.globalAlpha = c.alpha * (0.7 + Math.sin(menuT * 0.3 + c.y) * 0.3);
    ctx.fillStyle = '#d8f0e7';
    ctx.fillRect(Math.round(x), Math.round(c.y), Math.round(c.w), Math.round(c.h));
    ctx.fillRect(Math.round(x + c.w * 0.18), Math.round(c.y - c.h * 0.5), Math.round(c.w * 0.42), Math.round(c.h * 0.65));
    ctx.fillRect(Math.round(x - c.w * 0.16), Math.round(c.y + c.h * 0.25), Math.round(c.w * 0.30), Math.round(c.h * 0.55));
    ctx.globalAlpha = 1;
  }

  const px = 88 + Math.sin(menuT * 0.12) * 32;
  const py = 124 + Math.sin(menuT * 0.2) * 8;
  drawMenuJet(px, py, 1, '#0b1a1b');
  drawMenuJet(px - 13, py + 6, 0.8, '#122528');
  ctx.globalAlpha = 0.16;
  ctx.fillStyle = '#e4f6ee';
  ctx.fillRect(px - 43, py + 1, 26, 1);
  ctx.fillRect(px - 55, py + 7, 35, 1);
  ctx.globalAlpha = 1;

  const ridge = (baseY, amp, freq, color, step, detail) => {
    ctx.fillStyle = color;
    for (let x = -step; x < VW + step; x += step) {
      const h = amp * (0.55 + 0.45 * Math.sin(x * freq + baseY * 0.06)) +
                 amp * 0.24 * Math.sin(x * freq * 2.7 + 1.3);
      const y = Math.round(baseY - h);
      ctx.fillRect(x, y, step + 1, 290 - y);
      if (detail && hash2(x, baseY, 7) > 0.86) {
        ctx.fillStyle = detail;
        ctx.fillRect(x, y, step + 1, 1);
        ctx.fillStyle = color;
      }
    }
  };
  ridge(204, 30, 0.021, '#091e20', 4, 'rgba(147,180,165,0.13)');
  ridge(226, 23, 0.032, '#061517', 3, 'rgba(166,195,181,0.10)');
  ridge(246, 15, 0.048, '#030d0e', 2, null);

  const grad = ctx.createLinearGradient(0, 188, 0, VH);
  grad.addColorStop(0, 'rgba(1,7,8,0)');
  grad.addColorStop(0.44, 'rgba(1,7,8,0.48)');
  grad.addColorStop(1, 'rgba(1,4,5,0.93)');
  ctx.fillStyle = grad;
  ctx.fillRect(0, 188, VW, VH - 188);
}

function drawMenuJet(x, y, s, color) {
  ctx.fillStyle = color;
  ctx.fillRect(x, y, Math.round(11 * s), Math.max(1, Math.round(s)));
  ctx.fillRect(x + Math.round(4 * s), y - Math.round(3 * s), Math.round(3 * s), Math.max(1, Math.round(s)));
  ctx.fillRect(x + Math.round(2 * s), y - Math.round(5 * s), Math.round(2 * s), Math.max(1, Math.round(s)));
  ctx.fillRect(x + Math.round(4 * s), y + Math.round(3 * s), Math.round(3 * s), Math.max(1, Math.round(s)));
  ctx.fillRect(x + Math.round(8 * s), y - Math.round(2 * s), Math.round(2 * s), Math.max(1, Math.round(s)));
}

function drawMenu() {
  drawMenuBackdrop();

  ctx.fillStyle = 'rgba(2,9,9,0.48)';
  ctx.fillRect(0, 0, VW, 22);
  ctx.fillStyle = 'rgba(147,240,193,0.55)';
  ctx.fillRect(17, 7, 3, 8);
  ctx.fillRect(23, 9, 3, 4);
  pxText('SORTIE-0 FLIGHT LAB', 32, 8, 'rgba(171,214,196,0.8)', 1);
  pxText(Sound.muted ? 'MUTE' : 'SND ON', 462, 8, Sound.muted ? '#ffb46d' : 'rgba(125,170,154,0.7)', 1, 'right');
  pxText('SINGLE FILE // 480X270', 462, 18, 'rgba(76,113,104,0.75)', 1, 'right');

  pxText('SORTIE-0', 240, 28, '#e3fff2', 3, 'center', 'rgba(2,20,16,0.7)');
  pxText('// AIR COMBAT //', 240, 53, '#a4ebc9', 1, 'center', 'rgba(2,20,16,0.7)');
  pxText('SPEED <-> ALTITUDE <-> HEAT', 240, 71, 'rgba(125,168,152,0.85)', 1, 'center');
  ctx.fillStyle = 'rgba(147,240,193,0.32)';
  ctx.fillRect(144, 84, 192, 1);
  ctx.fillRect(222, 82, 36, 1);
  ctx.fillRect(222, 86, 36, 1);

  panel(96, 86, 288, 126, 'rgba(2,11,11,0.84)', 'rgba(109,170,149,0.36)');
  ctx.fillStyle = 'rgba(2,11,11,0.55)';
  ctx.fillRect(98, 88, 284, 3);
  pxText('SELECT SORTIE', 106, 90, 'rgba(130,170,156,0.85)', 1);
  pxText('01-04', 374, 90, 'rgba(89,126,113,0.7)', 1, 'right');

  for (let i = 0; i < MENU_ROWS.length; i++) {
    const row = MENU_ROWS[i];
    const def = MODES[row.mode];
    const hover = hoverRow === i;
    if (hover) {
      ctx.fillStyle = 'rgba(143,238,193,0.085)';
      ctx.fillRect(row.x, row.y, row.w, row.h);
      ctx.fillStyle = 'rgba(147,240,193,0.55)';
      ctx.fillRect(row.x, row.y, 2, row.h);
    }
    const kx = row.x + 7;
    const ky = row.y + 4;
    if (hover) {
      ctx.fillStyle = '#d7ff7a';
      ctx.fillRect(kx, ky, 19, 17);
      pxText(def.key, kx + 7, ky + 5, '#07110e', 1);
    } else {
      ctx.strokeStyle = 'rgba(112,157,142,0.46)';
      ctx.strokeRect(kx + 0.5, ky + 0.5, 18, 16);
      pxText(def.key, kx + 7, ky + 5, 'rgba(177,221,204,0.86)', 1);
    }
    const nameColor = hover ? '#effff7' : '#c9e7dc';
    cjkText(def.name, row.x + 34, row.y + 2, 10.5, nameColor, 'left', hover ? 'bold' : '');
    cjkText(def.desc, row.x + 34, row.y + 14, 7.6, hover ? 'rgba(193,235,217,0.8)' : 'rgba(113,153,140,0.88)', 'left');
    pxText(def.code, row.x + row.w - 8, row.y + 3, hover ? '#d7ff7a' : 'rgba(87,125,112,0.72)', 1, 'right');
    if (hover) {
      ctx.fillStyle = 'rgba(215,255,122,0.75)';
      ctx.fillRect(row.x + row.w - 13, row.y + 14, 2, 2);
      ctx.fillRect(row.x + row.w - 11, row.y + 16, 2, 2);
      ctx.fillRect(row.x + row.w - 13, row.y + 18, 2, 2);
    }
    if (i < MENU_ROWS.length - 1) {
      ctx.fillStyle = 'rgba(94,137,123,0.16)';
      ctx.fillRect(row.x + 6, row.y + row.h + 0.5, row.w - 12, 1);
    }
  }

  ctx.fillStyle = 'rgba(1,6,7,0.76)';
  ctx.fillRect(0, 216, VW, VH - 216);
  ctx.fillStyle = 'rgba(123,179,157,0.2)';
  ctx.fillRect(0, 216, VW, 1);
  pxText('1-4 SELECT  /  CLICK TO LAUNCH  /  M MUTE', 240, 221, 'rgba(154,198,180,0.8)', 1, 'center');
  cjkText(`${keyLabel(primaryCode('climb'))}/${keyLabel(primaryCode('dive'))} 能量机动 · ${keyLabel(primaryCode('left'))}/${keyLabel(primaryCode('right'))} 转向 · ${keyLabel(primaryCode('afterburner'))} 加力 · ${keyLabel(primaryCode('cannon'))} 机炮`, 240, 233, 7.2, 'rgba(118,154,141,0.86)', 'center');
  cjkText(`${keyLabel(primaryCode('missile'))} 红外弹 · ${keyLabel(primaryCode('flares'))} 热诱弹 · ${keyLabel(primaryCode('pause'))} 暂停`, 240, 245, 7.2, 'rgba(118,154,141,0.86)', 'center');
  pxText('NO NETWORK / NO ASSETS / JUST THE JET', 240, 258, 'rgba(65,100,90,0.8)', 1, 'center');
  ctx.strokeStyle = 'rgba(151,233,195,0.22)';
  ctx.strokeRect(5.5, 5.5, VW - 11, VH - 11);
  ctx.fillStyle = 'rgba(151,233,195,0.42)';
  ctx.fillRect(5, 5, 15, 1);
  ctx.fillRect(5, 5, 1, 15);
  ctx.fillRect(VW - 20, VH - 6, 15, 1);
  ctx.fillRect(VW - 6, VH - 20, 1, 15);
}

/* ------------------------------------------------------------------ */
/* World rendering                                                     */
/* ------------------------------------------------------------------ */
let renderCamX = 0;
let renderCamY = 0;
let renderShakeX = 0;
let renderShakeY = 0;

function drawWorld() {
  const g = game;
  const p = g.player;
  const camX = clamp(Math.round(g.camera.x), 0, WORLD_W - VW);
  const camY = clamp(Math.round(g.camera.y), 0, WORLD_H - VH);
  const shake = Math.min(5.5, g.shake);
  const shx = Math.round((Math.random() * 2 - 1) * shake);
  const shy = Math.round((Math.random() * 2 - 1) * shake);
  renderCamX = camX;
  renderCamY = camY;
  renderShakeX = shx;
  renderShakeY = shy;

  ctx.fillStyle = THEMES[g.def.theme].base;
  ctx.fillRect(0, 0, VW, VH);
  const terrainScaleX = g.terrain.width / WORLD_W;
  const terrainScaleY = g.terrain.height / WORLD_H;
  ctx.drawImage(g.terrain, camX * terrainScaleX, camY * terrainScaleY, VW * terrainScaleX, VH * terrainScaleY, shx, shy, VW, VH);

  ctx.save();
  ctx.translate(shx - camX, shy - camY);
  drawCloudLayer(camX, camY);
  drawGroundLayer(camX, camY);
  drawFlakMarkers(camX, camY);
  drawEnemyAircraft(camX, camY);
  if (p.alive) drawAircraft(p);
  drawBulletsAndMissiles(camX, camY);
  drawFlares(camX, camY);
  drawParticles();
  drawFloaters();
  ctx.restore();

  drawAmbient();
  drawVignetteAndTint();
  drawTargetBrackets(camX, camY, shx, shy);
  drawPlayerReticle(camX, camY, shx, shy);
  drawMissileEdgeMarkers(camX, camY, shx, shy);
}

function drawVignetteAndTint() {
  const theme = THEMES[game.def.theme];
  ctx.fillStyle = theme.tint;
  ctx.fillRect(0, 0, VW, VH);
  ctx.drawImage(vignette, 0, 0);
  if (game.hitFlash > 0.01) {
    ctx.fillStyle = `rgba(255,58,45,${clamp(game.hitFlash * 0.26, 0, 0.26)})`;
    ctx.fillRect(0, 0, VW, VH);
  }
  if (game.player.temp > 104 && game.player.alive) {
    const a = 0.03 + 0.02 * Math.sin(game.time * 8);
    ctx.fillStyle = `rgba(255,117,64,${a})`;
    ctx.fillRect(0, 0, VW, VH);
  }
}

function drawCloudLayer(camX, camY) {
  for (const c of game.clouds) {
    if (c.x + c.w < camX - 30 || c.x - c.w > camX + VW + 30 ||
        c.y + c.h < camY - 30 || c.y - c.h > camY + VH + 30) continue;
    const cloudCol = game.def.theme === 'snow' ? '#e5f0ec' : '#e8f2e5';
    ctx.globalAlpha = c.alpha;
    ctx.fillStyle = cloudCol;
    for (const p of c.puffs) {
      ctx.fillRect(Math.round(c.x + p.dx), Math.round(c.y + p.dy), Math.round(p.w), Math.round(p.h));
    }
    ctx.globalAlpha = c.alpha * 0.55;
    ctx.fillStyle = '#ffffff';
    for (const p of c.puffs) {
      ctx.fillRect(Math.round(c.x + p.dx + 1), Math.round(c.y + p.dy), Math.max(2, Math.round(p.w * 0.5)), 1);
    }
    ctx.globalAlpha = 1;
  }
}

function drawGroundLayer(camX, camY) {
  for (const gv of game.ground) {
    if (gv.x < camX - 50 || gv.x > camX + VW + 50 || gv.y < camY - 50 || gv.y > camY + VH + 50) continue;
    drawGroundVehicle(gv);
  }
}

function drawShip(gv) {
  const x = Math.round(gv.x);
  const y = Math.round(gv.y);
  const isDestroyer = gv.type === 'destroyer';
  const len = isDestroyer ? 38 : 29;
  const half = isDestroyer ? 6 : 5;
  if (gv.dead) {
    ctx.save();
    ctx.translate(x, y);
    ctx.rotate(gv.heading);
    ctx.globalAlpha = 0.34;
    ctx.fillStyle = '#d8ecec';
    ctx.fillRect(-len * 0.8, -half * 1.8, len * 1.2, half * 0.9);
    ctx.fillRect(-len * 0.6, half * 1.2, len * 0.85, half * 0.7);
    ctx.globalAlpha = 1;
    ctx.fillStyle = '#384b52';
    ctx.beginPath();
    ctx.moveTo(len * 0.42, 0);
    ctx.lineTo(-len * 0.28, half * 0.9);
    ctx.lineTo(-len * 0.36, 0);
    ctx.lineTo(-len * 0.2, -half);
    ctx.closePath();
    ctx.fill();
    ctx.fillStyle = '#24373e';
    ctx.fillRect(-len * 0.26, -2, len * 0.34, 3);
    ctx.restore();
    return;
  }

  // Wake shadow in the water.
  ctx.save();
  ctx.translate(x + 4, y + 6);
  ctx.rotate(gv.heading);
  ctx.globalAlpha = 0.18;
  ctx.fillStyle = '#19464e';
  ctx.beginPath();
  ctx.moveTo(len * 0.5, 0);
  ctx.lineTo(-len * 0.35, half * 1.15);
  ctx.lineTo(-len * 0.45, 0);
  ctx.lineTo(-len * 0.35, -half * 1.15);
  ctx.closePath();
  ctx.fill();
  ctx.globalAlpha = 1;
  ctx.restore();

  ctx.save();
  ctx.translate(x, y);
  ctx.rotate(gv.heading);

  // Foam wake streaks left by the displacement hull.
  ctx.globalAlpha = 0.52;
  ctx.fillStyle = '#e9f6f4';
  ctx.fillRect(-len * 0.72, -half * 0.7, len * 0.37, 2);
  ctx.fillRect(-len * 0.68, half * 0.35, len * 0.42, 2);
  ctx.globalAlpha = 0.3;
  ctx.fillRect(-len * 0.56, -half * 1.1, len * 0.24, 1);
  ctx.fillRect(-len * 0.52, half * 0.9, len * 0.28, 1);
  ctx.globalAlpha = 1;

  // Hull.
  ctx.fillStyle = '#4d6971';
  ctx.beginPath();
  ctx.moveTo(len * 0.5, 0);
  ctx.lineTo(len * 0.18, half);
  ctx.lineTo(-len * 0.35, half * 0.86);
  ctx.lineTo(-len * 0.43, 0);
  ctx.lineTo(-len * 0.35, -half * 0.86);
  ctx.lineTo(len * 0.18, -half);
  ctx.closePath();
  ctx.fill();
  ctx.fillStyle = '#748a90';
  ctx.beginPath();
  ctx.moveTo(len * 0.47, 0);
  ctx.lineTo(len * 0.15, half * 0.72);
  ctx.lineTo(-len * 0.32, half * 0.66);
  ctx.lineTo(-len * 0.38, 0);
  ctx.lineTo(-len * 0.32, -half * 0.66);
  ctx.lineTo(len * 0.15, -half * 0.72);
  ctx.closePath();
  ctx.fill();
  ctx.fillStyle = '#dfded4';
  ctx.fillRect(-len * 0.26, -half * 0.58, len * 0.54, half * 1.16);
  ctx.fillStyle = '#c5c7bd';
  ctx.fillRect(-len * 0.22, -half * 0.42, len * 0.33, half * 0.84);
  ctx.fillStyle = '#f1ede2';
  ctx.fillRect(len * 0.02, -half * 0.42, len * 0.1, half * 0.84);

  // Bow line and deck markings.
  ctx.fillStyle = '#f3f0e6';
  ctx.fillRect(len * 0.38, -1, len * 0.08, 2);
  ctx.fillStyle = '#9cb7bb';
  ctx.fillRect(-len * 0.14, -half * 0.34, len * 0.09, half * 0.2);
  ctx.fillRect(-len * 0.14, half * 0.14, len * 0.09, half * 0.2);

  // Bridge and mast.
  ctx.fillStyle = '#f2eee4';
  ctx.fillRect(-len * 0.11, -half * 0.48, len * 0.16, half * 0.96);
  ctx.fillStyle = '#9db4b7';
  ctx.fillRect(-len * 0.08, -half * 0.3, len * 0.07, 2);
  ctx.fillStyle = '#6d858b';
  ctx.fillRect(-len * 0.025, -1, 2, 2);
  ctx.fillRect(-len * 0.13, -half * 1.4, 1, half * 0.95);
  ctx.fillStyle = '#d9c17c';
  ctx.fillRect(-len * 0.13, -half * 1.4, 2, 1);

  // Missile canister on destroyers only when the sortie fields missile threats.
  if (isDestroyer && gv.hasMissileRack !== false) {
    ctx.fillStyle = '#7d9294';
    ctx.fillRect(-len * 0.33, -half * 0.7, len * 0.12, half * 1.4);
    ctx.fillStyle = '#d7d5c8';
    ctx.fillRect(-len * 0.31, -half * 0.55, len * 0.08, half * 0.4);
    ctx.fillRect(-len * 0.31, half * 0.15, len * 0.08, half * 0.4);
  }

  // CIWS / AA gun hardware.
  ctx.fillStyle = '#576f77';
  ctx.fillRect(len * 0.2, -2, 4, 4);
  ctx.fillRect(len * 0.05, -half * 0.9, 3, 3);
  ctx.fillRect(-len * 0.38, -half * 0.5, 3, 3);

  // Deckside stripe.
  ctx.fillStyle = '#df8b79';
  ctx.fillRect(-len * 0.33, half * 0.72, len * 0.3, 1);

  ctx.restore();

  // Rotating main gun.
  ctx.save();
  ctx.translate(x, y);
  ctx.rotate(gv.turretAngle);
  ctx.fillStyle = '#e6e1d3';
  ctx.fillRect(-3, -3, 6, 6);
  ctx.fillStyle = '#6e8588';
  ctx.fillRect(1, -1, isDestroyer ? 12 : 9, 2);
  ctx.fillRect(isDestroyer ? 10 : 8, -2, 3, 1);
  ctx.restore();

  if (Math.sin(game.time * 7 + gv.x) > 0.7) {
    ctx.fillStyle = '#ff8a72';
    ctx.fillRect(x - 2, y - half - 4, 2, 2);
  }
  if (gv.hp < gv.maxHp) {
    ctx.fillStyle = 'rgba(28,50,50,0.42)';
    ctx.fillRect(x - 14, y - 18, 28, 3);
    ctx.fillStyle = healthColor(gv.hp / gv.maxHp * 100);
    ctx.fillRect(x - 13, y - 17, Math.round(26 * clamp(gv.hp / gv.maxHp, 0, 1)), 1);
  }
}

function drawGroundVehicle(gv) {
  if (gv.naval) { drawShip(gv); return; }
  const x = Math.round(gv.x);
  const y = Math.round(gv.y);
  if (gv.dead) {
    ctx.globalAlpha = 0.8;
    ctx.fillStyle = '#24231d';
    ctx.fillRect(x - 8, y - 3, 16, 7);
    ctx.fillStyle = '#3f3628';
    ctx.fillRect(x - 11, y + 1, 5, 3);
    ctx.fillRect(x + 7, y - 2, 4, 2);
    ctx.fillStyle = '#11130f';
    ctx.fillRect(x - 1, y - 8, 2, 6);
    ctx.fillRect(x + 4, y - 5, 2, 4);
    ctx.globalAlpha = 1;
    return;
  }
  const sam = gv.type === 'sam';
  const body = sam ? '#555b43' : '#4b583b';
  const dark = sam ? '#252c22' : '#232b22';
  const light = sam ? '#77805b' : '#69784b';
  ctx.globalAlpha = 0.28;
  ctx.fillStyle = '#152018';
  ctx.fillRect(x - 10, y + 7, 21, 4);
  ctx.globalAlpha = 1;
  ctx.fillStyle = '#171a15';
  ctx.fillRect(x - 9, y - 7, 4, 15);
  ctx.fillRect(x + 6, y - 7, 4, 15);
  ctx.fillStyle = body;
  ctx.fillRect(x - 7, y - 6, 14, 12);
  ctx.fillStyle = light;
  ctx.fillRect(x - 5, y - 5, 10, 3);
  ctx.fillStyle = dark;
  ctx.fillRect(x - 6, y + 2, 12, 4);
  ctx.fillStyle = '#b9a06c';
  ctx.fillRect(x - 5, y + 7, 3, 1);
  ctx.fillRect(x + 3, y + 7, 3, 1);

  ctx.save();
  ctx.translate(x, y - 2);
  ctx.rotate(gv.turretAngle);
  if (sam) {
    ctx.fillStyle = '#20291f';
    ctx.fillRect(-7, -7, 12, 5);
    ctx.fillRect(-7, 2, 12, 5);
    ctx.fillStyle = '#918a64';
    ctx.fillRect(-6, -6, 10, 2);
    ctx.fillRect(-6, 3, 10, 2);
    ctx.fillStyle = '#d6c27b';
    ctx.fillRect(3, -5, 2, 1);
    ctx.fillRect(3, 4, 2, 1);
    ctx.fillStyle = '#1a2017';
    ctx.fillRect(-3, -2, 8, 4);
  } else {
    ctx.fillStyle = '#2d3728';
    ctx.fillRect(-5, -4, 10, 8);
    ctx.fillStyle = light;
    ctx.fillRect(-3, -2, 6, 4);
    ctx.fillStyle = '#20261c';
    ctx.fillRect(-2, -1, 11, 2);
    ctx.fillRect(-2, 0, 11, 1);
    ctx.fillStyle = '#b6aa74';
    ctx.fillRect(7, -1, 2, 1);
    ctx.fillRect(7, 1, 2, 1);
  }
  ctx.restore();

  if (Math.sin(game.time * 7 + gv.x) > 0.48) {
    ctx.fillStyle = '#ff685a';
    ctx.fillRect(x - 9, y - 9, 2, 2);
  }
  if (gv.hp < gv.maxHp) {
    ctx.fillStyle = 'rgba(2,8,7,0.7)';
    ctx.fillRect(x - 10, y - 15, 20, 3);
    ctx.fillStyle = healthColor(gv.hp / gv.maxHp * 100);
    ctx.fillRect(x - 9, y - 14, Math.round(18 * clamp(gv.hp / gv.maxHp, 0, 1)), 1);
  }
}

function drawEnemyAircraft(camX, camY) {
  for (const e of game.enemies) {
    if (!e || e.dead) continue;
    if (e.x < camX - 45 || e.x > camX + VW + 45 || e.y < camY - 45 || e.y > camY + VH + 45) continue;
    drawAircraft(e);
  }
}

function aircraftBodyPath() {
  ctx.beginPath();
  ctx.moveTo(11, 0);
  ctx.lineTo(4, 2);
  ctx.lineTo(-7, 2);
  ctx.lineTo(-10, 0);
  ctx.lineTo(-7, -2);
  ctx.lineTo(4, -2);
  ctx.closePath();
  ctx.moveTo(3, 1);
  ctx.lineTo(-3, 9);
  ctx.lineTo(-5, 9);
  ctx.lineTo(-1, 1);
  ctx.closePath();
  ctx.moveTo(3, -1);
  ctx.lineTo(-3, -9);
  ctx.lineTo(-5, -9);
  ctx.lineTo(-1, -1);
  ctx.closePath();
  ctx.moveTo(-6, 1);
  ctx.lineTo(-10, 5);
  ctx.lineTo(-12, 5);
  ctx.lineTo(-8, 1);
  ctx.closePath();
  ctx.moveTo(-6, -1);
  ctx.lineTo(-10, -5);
  ctx.lineTo(-12, -5);
  ctx.lineTo(-8, -1);
  ctx.closePath();
}

function drawAircraft(a) {
  const isPlayer = a.kind === 'player';
  const isDrone = a.kind === 'drone';
  const x = Math.round(a.x);
  const y = Math.round(a.y);
  const altitude = a.alt || 0;
  const shadowDist = 2 + clamp(altitude / 5800, 0, 7);
  const hit = a.hitFlash > 0;

  ctx.save();
  ctx.translate(x + shadowDist, y + shadowDist * 1.25);
  ctx.rotate(a.heading);
  ctx.globalAlpha = 0.20;
  ctx.fillStyle = '#020907';
  aircraftBodyPath();
  ctx.fill();
  ctx.globalAlpha = 1;
  ctx.restore();

  ctx.save();
  ctx.translate(x, y);
  ctx.rotate(a.heading);

  if (isDrone) {
    ctx.fillStyle = hit ? '#ffffff' : '#d1cda5';
    ctx.beginPath();
    ctx.moveTo(7, 0);
    ctx.lineTo(-2, 2);
    ctx.lineTo(-6, 7);
    ctx.lineTo(-7, 7);
    ctx.lineTo(-4, 1);
    ctx.lineTo(-7, 0);
    ctx.lineTo(-4, -1);
    ctx.lineTo(-7, -7);
    ctx.lineTo(-6, -7);
    ctx.lineTo(-2, -2);
    ctx.closePath();
    ctx.fill();
    ctx.fillStyle = hit ? '#ffffff' : '#73765e';
    ctx.fillRect(-2, -1, 5, 2);
    ctx.fillStyle = hit ? '#ffffff' : '#ffb75f';
    ctx.fillRect(1, -1, 2, 2);
    ctx.fillStyle = '#30352b';
    ctx.fillRect(-5, -1, 3, 2);
    ctx.fillStyle = 'rgba(255,210,132,0.55)';
    ctx.fillRect(-8, 0, 2, 1);
  } else {
    const body = isPlayer ? (hit ? '#ffffff' : '#254b43') : (hit ? '#ffffff' : '#482720');
    const wing = isPlayer ? (hit ? '#ffffff' : '#75c7ad') : (hit ? '#ffffff' : '#c05a43');
    const wingDark = isPlayer ? (hit ? '#ffffff' : '#397f6d') : (hit ? '#ffffff' : '#71372c');
    const canopy = isPlayer ? (hit ? '#ffffff' : '#b8fff0') : (hit ? '#ffffff' : '#ffd39b');
    ctx.fillStyle = wingDark;
    aircraftBodyPath();
    ctx.fill();
    ctx.fillStyle = wing;
    ctx.beginPath();
    ctx.moveTo(1, 1);
    ctx.lineTo(-3, 8);
    ctx.lineTo(-4, 8);
    ctx.lineTo(0, 1);
    ctx.closePath();
    ctx.moveTo(1, -1);
    ctx.lineTo(-3, -8);
    ctx.lineTo(-4, -8);
    ctx.lineTo(0, -1);
    ctx.closePath();
    ctx.fill();
    ctx.fillStyle = body;
    ctx.beginPath();
    ctx.moveTo(10, 0);
    ctx.lineTo(4, 2);
    ctx.lineTo(-7, 2);
    ctx.lineTo(-10, 0);
    ctx.lineTo(-7, -2);
    ctx.lineTo(4, -2);
    ctx.closePath();
    ctx.fill();
    ctx.fillStyle = wingDark;
    ctx.fillRect(-9, -5, 4, 2);
    ctx.fillRect(-9, 3, 4, 2);
    ctx.fillStyle = canopy;
    ctx.fillRect(3, -1, 3, 2);
    ctx.fillStyle = 'rgba(235,255,246,0.85)';
    ctx.fillRect(8, 0, 2, 1);
    ctx.fillStyle = isPlayer ? '#d7ff7a' : '#f0ad75';
    ctx.fillRect(-6, -1, 2, 2);
    if (isPlayer) {
      ctx.fillStyle = 'rgba(219,255,240,0.8)';
      ctx.fillRect(-2, -7, 1, 8);
      ctx.fillRect(-2, -1, 1, 8);
      ctx.fillStyle = '#ff635b';
      ctx.fillRect(-4, -8, 1, 1);
      ctx.fillStyle = '#90ffc5';
      ctx.fillRect(-4, 7, 1, 1);
    } else {
      ctx.fillStyle = '#ffb174';
      ctx.fillRect(-8, 0, 2, 1);
      ctx.fillStyle = '#ff7166';
      ctx.fillRect(0, -2, 1, 1);
    }
    const exhaustStrong = (isPlayer && a.ab) || (!isPlayer && a.evadeTimer > 0);
    if (exhaustStrong) {
      const flick = Math.random() < 0.5 ? 1 : 2;
      ctx.fillStyle = 'rgba(255,148,74,0.9)';
      ctx.fillRect(-12 - flick, -1, 3 + flick, 2);
      ctx.fillStyle = '#fff2b0';
      ctx.fillRect(-11, 0, 2, 1);
      ctx.fillStyle = 'rgba(255,98,68,0.5)';
      ctx.fillRect(-15 - flick, 0, 3, 1);
    } else {
      ctx.fillStyle = 'rgba(255,172,97,0.6)';
      ctx.fillRect(-11, 0, 2, 1);
    }
  }
  ctx.restore();
}

function drawBulletsAndMissiles(camX, camY) {
  for (const b of game.bullets) {
    if (b.x < camX - 20 || b.x > camX + VW + 20 || b.y < camY - 20 || b.y > camY + VH + 20) continue;
    const col = b.side === 'player' ? '#fff0a4' : '#ff8d72';
    ctx.strokeStyle = col;
    ctx.globalAlpha = 0.9;
    ctx.lineWidth = 1;
    ctx.beginPath();
    ctx.moveTo(b.prevX + 0.5, b.prevY + 0.5);
    ctx.lineTo(b.x + 0.5, b.y + 0.5);
    ctx.stroke();
    ctx.globalAlpha = 1;
    ctx.fillStyle = col;
    ctx.fillRect(Math.round(b.x), Math.round(b.y), 1, 1);
  }
  for (const m of game.missiles) {
    if (m.x < camX - 30 || m.x > camX + VW + 30 || m.y < camY - 30 || m.y > camY + VH + 30) continue;
    ctx.save();
    ctx.translate(Math.round(m.x), Math.round(m.y));
    ctx.rotate(m.heading);
    const enemy = m.side === 'enemy';
    ctx.fillStyle = enemy ? '#ffd0ad' : '#e6f0dc';
    ctx.fillRect(-5, -1, 10, 2);
    ctx.fillStyle = enemy ? '#ff765e' : '#9bf0ce';
    ctx.fillRect(4, -1, 2, 2);
    ctx.fillStyle = enemy ? '#6e2c23' : '#326f60';
    ctx.fillRect(-6, -2, 2, 4);
    ctx.fillStyle = 'rgba(255,248,189,0.95)';
    ctx.fillRect(-8, -1, 2, 2);
    ctx.fillStyle = 'rgba(255,141,74,0.75)';
    ctx.fillRect(-10 - (Math.random() < 0.5 ? 1 : 0), 0, 2, 1);
    ctx.restore();
    if (enemy && game.time % 0.6 < 0.3) {
      ctx.fillStyle = 'rgba(255,95,82,0.8)';
      ctx.fillRect(Math.round(m.x) - 1, Math.round(m.y) - 6, 2, 2);
    }
  }
}

function drawFlares(camX, camY) {
  for (const f of game.flares) {
    if (f.x < camX - 20 || f.x > camX + VW + 20 || f.y < camY - 20 || f.y > camY + VH + 20) continue;
    const a = clamp(f.life / 0.7, 0, 1);
    const blink = Math.sin(game.time * 34 + f.phase) > -0.1;
    ctx.globalAlpha = a;
    ctx.fillStyle = '#ffbd4d';
    ctx.fillRect(Math.round(f.x) - 2, Math.round(f.y) - 1, 5, 2);
    ctx.fillRect(Math.round(f.x) - 1, Math.round(f.y) - 2, 2, 5);
    ctx.fillStyle = blink ? '#fffbd1' : '#ffed9c';
    ctx.fillRect(Math.round(f.x), Math.round(f.y), 1, 1);
    ctx.globalAlpha = 1;
  }
}

function drawParticles() {
  for (const p of game.particles) {
    const alpha = clamp(p.life / p.maxLife, 0, 1);
    if (p.x < renderCamX - 40 || p.x > renderCamX + VW + 40 || p.y < renderCamY - 40 || p.y > renderCamY + VH + 40) continue;
    ctx.globalAlpha = p.type === 'flash' ? Math.pow(alpha, 2) * 0.8 : alpha * (p.type === 'smoke' ? 0.65 : 0.95);
    ctx.fillStyle = p.color;
    if (p.type === 'smoke') {
      const grow = p.size * (1 + (1 - alpha) * 1.35);
      ctx.fillRect(Math.round(p.x - grow / 2), Math.round(p.y - grow / 2), Math.round(grow), Math.round(grow));
    } else if (p.type === 'flash') {
      const size = p.size * (0.7 + (1 - alpha) * 1.8);
      ctx.fillRect(Math.round(p.x - size / 2), Math.round(p.y - size / 2), Math.round(size), Math.round(size));
      ctx.globalAlpha = Math.pow(alpha, 3) * 0.35;
      ctx.fillRect(Math.round(p.x - size), Math.round(p.y - size), Math.round(size * 2), Math.round(size * 2));
    } else if (p.type === 'boom') {
      const size = p.size * (0.8 + (1 - alpha) * 1.1);
      ctx.fillRect(Math.round(p.x - size / 2), Math.round(p.y - size / 2), Math.ceil(size), Math.ceil(size));
    } else {
      ctx.fillRect(Math.round(p.x), Math.round(p.y), Math.max(1, Math.round(p.size)), Math.max(1, Math.round(p.size)));
    }
  }
  ctx.globalAlpha = 1;
}

function drawFloaters() {
  for (const f of game.floaters) {
    const a = clamp(f.life / f.maxLife, 0, 1);
    ctx.globalAlpha = clamp(a * 1.7, 0, 1);
    pxText(f.text, f.x, f.y, f.color, 1, 'center', 'rgba(2,9,7,0.8)');
  }
  ctx.globalAlpha = 1;
}

function drawFlakMarkers(camX, camY) {
  for (const f of game.flak) {
    if (f.x < camX - 40 || f.x > camX + VW + 40 || f.y < camY - 40 || f.y > camY + VH + 40) continue;
    if (!f.exploded) {
      const blink = Math.sin(game.time * 22 + f.seed * 9) > 0;
      if (blink) {
        ctx.fillStyle = 'rgba(255,190,91,0.75)';
        ctx.fillRect(Math.round(f.x) - 5, Math.round(f.y), 3, 1);
        ctx.fillRect(Math.round(f.x) + 3, Math.round(f.y), 3, 1);
        ctx.fillRect(Math.round(f.x), Math.round(f.y) - 5, 1, 3);
        ctx.fillRect(Math.round(f.x), Math.round(f.y) + 3, 1, 3);
      }
    } else {
      const a = clamp(f.life / 1.5, 0, 1);
      ctx.globalAlpha = a * 0.28;
      ctx.fillStyle = '#f4d691';
      ctx.fillRect(Math.round(f.x) - 16, Math.round(f.y) - 9, 32, 18);
      ctx.fillRect(Math.round(f.x) - 9, Math.round(f.y) - 15, 18, 30);
      ctx.globalAlpha = 1;
    }
  }
}

function drawAmbient() {
  const kind = game.def.theme;
  for (const a of game.ambient) {
    const tw = 0.35 + 0.4 * (0.5 + 0.5 * Math.sin(menuT * 2 + a.ph));
    if (kind === 'snow') {
      ctx.globalAlpha = clamp(a.z * 0.55 + tw * 0.25, 0.15, 0.8);
      ctx.fillStyle = '#e8f8fc';
      ctx.fillRect(Math.round(a.x), Math.round(a.y), a.size, a.size);
      if (a.z > 0.96) {
        ctx.fillStyle = 'rgba(232,248,252,0.32)';
        ctx.fillRect(Math.round(a.x) + 1, Math.round(a.y) - 2, 1, 2);
      }
    } else if (kind === 'desert') {
      ctx.globalAlpha = clamp(a.z * 0.26, 0.05, 0.25);
      ctx.fillStyle = '#e3c68b';
      ctx.fillRect(Math.round(a.x), Math.round(a.y), 2 + Math.round(a.z * 4), 1);
    } else if (kind === 'ocean') {
      ctx.globalAlpha = clamp(a.z * 0.32, 0.06, 0.3);
      ctx.fillStyle = '#d2f0e7';
      ctx.fillRect(Math.round(a.x), Math.round(a.y), 1, 1);
      ctx.fillRect(Math.round(a.x) + 2, Math.round(a.y), 1, 1);
    } else {
      ctx.globalAlpha = clamp(a.z * 0.25, 0.05, 0.2);
      ctx.fillStyle = '#e7f0c7';
      ctx.fillRect(Math.round(a.x), Math.round(a.y), 1 + a.size, 1);
    }
  }
  ctx.globalAlpha = 1;
  if (kind === 'snow') {
    ctx.fillStyle = 'rgba(133,182,190,0.045)';
    ctx.fillRect(0, 0, VW, VH);
  }
}

function drawTargetBrackets(camX, camY, shx, shy) {
  const p = game.player;
  const all = game.enemies.concat(game.ground.filter(g => !g.dead));
  for (const t of all) {
    if (!t || t.dead) continue;
    const sx = Math.round(t.x - camX + shx);
    const sy = Math.round(t.y - camY + shy);
    if (sx < -20 || sx > VW + 20 || sy < 8 || sy > VH - 8) continue;
    const locked = game.lockTarget === t;
    const isGround = t.kind === 'ground';
    const col = locked ? '#f4d8a0' : isGround ? (t.naval ? '#9fd6da' : '#efc48e') : (t.kind === 'drone' ? '#f0eccb' : '#ed9f92');
    const sizeX = isGround ? 9 : 8;
    const sizeY = isGround ? 7 : 7;
    ctx.fillStyle = col;
    const corner = 4;
    ctx.fillRect(sx - sizeX - 2, sy - sizeY, corner, 1);
    ctx.fillRect(sx - sizeX - 2, sy - sizeY, 1, corner);
    ctx.fillRect(sx + sizeX + 1 - corner, sy - sizeY, corner, 1);
    ctx.fillRect(sx + sizeX + 1, sy - sizeY, 1, corner);
    ctx.fillRect(sx - sizeX - 2, sy + sizeY, corner, 1);
    ctx.fillRect(sx - sizeX - 2, sy + sizeY + 1 - corner, 1, corner);
    ctx.fillRect(sx + sizeX + 1 - corner, sy + sizeY, corner, 1);
    ctx.fillRect(sx + sizeX + 1, sy + sizeY + 1 - corner, 1, corner);
    if (locked) {
      ctx.fillStyle = '#fff7e4';
      ctx.fillRect(sx, sy - sizeY - 5, 1, 2);
      ctx.fillRect(sx, sy + sizeY + 3, 1, 2);
      ctx.fillRect(sx - sizeX - 5, sy, 2, 1);
      ctx.fillRect(sx + sizeX + 3, sy, 2, 1);
    }
    const altDiff = Math.round((t.alt - p.alt) / 100) * 100;
    if (locked && sy - sizeY - 21 > 108) {
      ctx.fillStyle = 'rgba(255,250,242,0.91)';
      ctx.fillRect(sx - 50, sy - sizeY - 21, 100, 13);
      pxText(`${t.id} ${TARGET_CODE[t.type]}`, sx - 47, sy - sizeY - 20, '#68727a', 1);
      pxText(`${Math.round(dist(p.x, p.y, t.x, t.y))}PX`, sx + 47, sy - sizeY - 20, '#9b8667', 1, 'right');
      if (Math.abs(altDiff) > 3300) {
        pxText('ALT ' + signedK(altDiff), sx, sy + sizeY + 7, '#b6785f', 1, 'center', 'rgba(255,250,242,0.72)');
      }
    }
    if (t.hp < t.maxHp) {
      ctx.fillStyle = 'rgba(255,250,242,0.72)';
      ctx.fillRect(sx - 10, sy + sizeY + 2, 20, 2);
      ctx.fillStyle = healthColor(t.hp / t.maxHp * 100);
      ctx.fillRect(sx - 9, sy + sizeY + 2, Math.round(18 * clamp(t.hp / t.maxHp, 0, 1)), 1);
    }
  }
}

function drawPlayerReticle(camX, camY, shx, shy) {
  const p = game.player;
  if (!p.alive) return;
  const sx = p.x - camX + shx;
  const sy = p.y - camY + shy;
  const rx = p.x + Math.cos(p.heading) * 36;
  const ry = p.y + Math.sin(p.heading) * 36;
  const x = Math.round(rx - camX + shx);
  const y = Math.round(ry - camY + shy);
  if (y < 8 || y > VH - 8) return;
  const col = game.lockTarget ? 'rgba(237,202,135,0.9)' : 'rgba(255,252,243,0.62)';
  ctx.fillStyle = col;
  ctx.fillRect(x - 7, y, 4, 1);
  ctx.fillRect(x + 4, y, 4, 1);
  ctx.fillRect(x, y - 7, 1, 4);
  ctx.fillRect(x, y + 4, 1, 4);
  ctx.fillRect(x - 1, y - 1, 2, 2);
  const hx = Math.round(sx + Math.cos(p.heading) * 12);
  const hy = Math.round(sy + Math.sin(p.heading) * 12);
  ctx.globalAlpha = 0.48;
  ctx.fillStyle = '#fffdf5';
  ctx.fillRect(hx, hy, 1, 1);
  ctx.globalAlpha = 1;
}

function drawMissileEdgeMarkers(camX, camY, shx, shy) {
  const incoming = game.missiles.filter(m => m.side === 'enemy' && m.alive);
  if (!incoming.some(m => game.time * 3 % 1 > 0.35)) return;
  for (const m of incoming) {
    let sx = m.x - camX + shx;
    let sy = m.y - camY + shy;
    if (sx > 12 && sx < VW - 12 && sy > 26 && sy < HUD_Y - 8) {
      ctx.fillStyle = '#ff665c';
      ctx.fillRect(Math.round(sx) - 4, Math.round(sy) - 4, 2, 2);
      ctx.fillRect(Math.round(sx) + 2, Math.round(sy) - 4, 2, 2);
      ctx.fillRect(Math.round(sx) - 4, Math.round(sy) + 2, 2, 2);
      ctx.fillRect(Math.round(sx) + 2, Math.round(sy) + 2, 2, 2);
    } else {
      const ang = Math.atan2(sy - VH / 2, sx - VW / 2);
      const mx = clamp(VW / 2 + Math.cos(ang) * 220, 12, VW - 12);
      const my = clamp(VH / 2 + Math.sin(ang) * 185, 30, HUD_Y - 10);
      ctx.fillStyle = '#ff6157';
      ctx.fillRect(Math.round(mx) - 2, Math.round(my) - 1, 5, 2);
      ctx.fillRect(Math.round(mx) - 1, Math.round(my) - 3, 3, 2);
    }
  }
}

/* ------------------------------------------------------------------ */
/* Cockpit HUD                                                         */
/* ------------------------------------------------------------------ */
function drawRadar() {
  const x = 392, y = 4, w = 84, h = 84;
  panel(x, y, w, h, 'rgba(2,10,10,0.95)', 'rgba(111,170,151,0.32)');
  const cx = x + w / 2;
  const cy = y + h / 2 - 1;
  const r = 31;
  ctx.save();
  ctx.beginPath();
  ctx.arc(cx, cy, r, 0, TAU);
  ctx.clip();
  ctx.fillStyle = 'rgba(20,63,53,0.16)';
  ctx.fillRect(cx - r, cy - r, r * 2, r * 2);
  ctx.strokeStyle = 'rgba(121,198,169,0.22)';
  ctx.lineWidth = 1;
  for (const rr of [r * 0.38, r * 0.72, r]) {
    ctx.beginPath();
    ctx.arc(cx, cy, rr, 0, TAU);
    ctx.stroke();
  }
  ctx.beginPath();
  ctx.moveTo(cx - r, cy + 0.5);
  ctx.lineTo(cx + r, cy + 0.5);
  ctx.moveTo(cx + 0.5, cy - r);
  ctx.lineTo(cx + 0.5, cy + r);
  ctx.strokeStyle = 'rgba(121,198,169,0.12)';
  ctx.stroke();
  const sweep = game.time * 0.55;
  ctx.strokeStyle = 'rgba(125,241,193,0.18)';
  ctx.beginPath();
  ctx.moveTo(cx, cy);
  ctx.lineTo(cx + Math.cos(sweep) * r, cy + Math.sin(sweep) * r);
  ctx.stroke();

  const range = 1300;
  const scale = (r - 3) / range;
  for (const e of game.enemies) {
    if (!e || e.dead) continue;
    const dx = (e.x - game.player.x) * scale;
    const dy = (e.y - game.player.y) * scale;
    if (dx * dx + dy * dy > (r - 3) * (r - 3)) continue;
    ctx.fillStyle = '#ff4d42';
    ctx.fillRect(Math.round(cx + dx), Math.round(cy + dy), 2, 2);
  }
  for (const gv of game.ground) {
    if (!gv || gv.dead) continue;
    const dx = (gv.x - game.player.x) * scale;
    const dy = (gv.y - game.player.y) * scale;
    if (dx * dx + dy * dy > (r - 3) * (r - 3)) continue;
    ctx.fillStyle = '#d94b40';
    ctx.fillRect(Math.round(cx + dx), Math.round(cy + dy), 3, 2);
  }
  for (const m of game.missiles) {
    if (!m.alive || m.side !== 'enemy') continue;
    const dx = (m.x - game.player.x) * scale;
    const dy = (m.y - game.player.y) * scale;
    if (dx * dx + dy * dy > (r - 3) * (r - 3)) continue;
    if (game.time % 0.5 < 0.25) {
      ctx.fillStyle = '#ff4f46';
      ctx.fillRect(Math.round(cx + dx), Math.round(cy + dy), 2, 2);
    }
  }
  ctx.fillStyle = '#a6ffcd';
  ctx.fillRect(cx - 1, cy - 1, 2, 2);
  ctx.fillRect(cx - 4, cy + 2, 9, 1);
  ctx.fillRect(cx + Math.cos(game.player.heading) * 6 - 1, cy + Math.sin(game.player.heading) * 6 - 1, 2, 2);
  ctx.restore();
  ctx.strokeStyle = 'rgba(137,210,181,0.38)';
  ctx.strokeRect(x + 4.5, y + 4.5, w - 9, h - 9);
  pxText('RDR', x + 6, y + h - 11, 'rgba(121,173,152,0.8)', 1);
  pxText('10K MAP', x + w - 6, y + h - 11, 'rgba(88,125,113,0.8)', 1, 'right');
  pxText('N', cx - 2, y + 5, 'rgba(123,177,157,0.55)', 1);
}

function drawTopHud() {
  const g = game;
  const def = g.def;
  panel(4, 4, 144, 43, 'rgba(2,10,10,0.95)', 'rgba(111,170,151,0.3)');
  pxText('MODE ' + def.key + ' // ' + fmtTime(g.time), 8, 8, 'rgba(102,141,127,0.9)', 1);
  pxText(def.code, 8, 18, '#a6f4cd', 2);
  cjkText(def.name, 61, 19, 10.5, 'rgba(221,250,237,0.95)', 'left');
  pxText('KILL ' + pad(g.kills, 2) + '/' + pad(def.total, 2), 8, 35, 'rgba(197,229,213,0.9)', 1);
  pxText('SCORE ' + pad(g.score, 4), 72, 35, 'rgba(169,202,186,0.9)', 1);

  panel(152, 4, 234, 35, 'rgba(2,10,10,0.95)', 'rgba(111,170,151,0.26)');
  cjkText(def.objective, 269, 6, 10, 'rgba(226,250,238,0.95)', 'center');
  if (def.total > 0) {
    const progress = g.kills / def.total;
    pxText('PROGRESS ' + pad(g.kills, 2) + '/' + pad(def.total, 2) + '   TIME ' + fmtTime(g.time), 269, 21, 'rgba(138,180,163,0.9)', 1, 'center');
    drawBar(160, 32, 218, 2, progress, '#b5ef9a', 'rgba(5,17,15,0.8)', false);
  } else {
    pxText('PATROL TIME ' + fmtTime(g.time) + '   NO THREAT', 269, 20, 'rgba(153,197,219,0.85)', 1, 'center');
    drawBar(160, 32, 218, 2, (Math.sin(g.time * 0.6) + 1) / 2, 'rgba(160,219,238,0.45)', 'rgba(5,17,15,0.8)', false);
  }
  drawRadar();
}

function drawBottomHud() {
  const g = game;
  const p = g.player;
  ctx.fillStyle = 'rgba(2,9,9,0.86)';
  ctx.fillRect(0, HUD_Y, VW, VH - HUD_Y);
  ctx.fillStyle = 'rgba(143,231,194,0.34)';
  ctx.fillRect(0, HUD_Y, VW, 1);
  ctx.fillStyle = 'rgba(91,137,122,0.2)';
  ctx.fillRect(0, HUD_Y + 2, VW, 1);
  ctx.fillStyle = 'rgba(107,157,140,0.28)';
  ctx.fillRect(190, HUD_Y + 6, 1, 48);
  ctx.fillRect(320, HUD_Y + 6, 1, 48);

  pxText('SPD KT', 8, 220, 'rgba(124,161,147,0.9)', 1);
  pxText('ALT FT', 69, 220, 'rgba(124,161,147,0.9)', 1);
  pxText('TMP C', 132, 220, 'rgba(124,161,147,0.9)', 1);
  pxText(pad(p.speed, 3), 8, 229, p.stall ? '#ffcf68' : '#e8fff4', 2);
  pxText(pad(p.alt, 5), 69, 229, p.alt < 1500 ? '#ff7769' : '#e8fff4', 2);
  pxText(pad(p.temp, 3), 132, 229, tempColor(p.temp), 2);

  pxText('TEMP', 8, 246, 'rgba(104,141,129,0.9)', 1);
  drawBar(38, 248, 51, 3, p.temp / 115, tempColor(p.temp), 'rgba(16,30,26,0.9)');
  pxText('HULL', 105, 246, 'rgba(104,141,129,0.9)', 1);
  drawBar(137, 248, 38, 3, p.hp / 100, healthColor(p.hp), 'rgba(16,30,26,0.9)');

  pxText('THR', 8, 255, 'rgba(104,141,129,0.9)', 1);
  pxText(p.ab ? 'AB' : 'MIL', 32, 255, p.ab ? '#ffb85d' : '#b9e8d5', 1);
  pxText('V/S', 67, 255, 'rgba(104,141,129,0.9)', 1);
  const vsText = (p.vs >= 0 ? '+' : '-') + (Math.abs(p.vs) / 1000).toFixed(1) + 'K';
  pxText(vsText, 91, 255, p.vs > 80 ? '#a8efc9' : p.vs < -80 ? '#ffc46d' : 'rgba(177,208,194,0.8)', 1);
  pxText('ENG', 139, 255, 'rgba(104,141,129,0.9)', 1);
  pxText(pad(p.engineHealth, 3), 161, 255, p.engineHealth < 55 ? '#ff7f6f' : '#bbefd8', 1);
  if (p.outOfBounds) pxText('BOUNDARY', 139, 246, '#ffb567', 1);

  const pot = clamp(p.alt / 40000, 0, 1);
  const kin = clamp(p.speed / 800, 0, 1);
  const energy = clamp(pot * 0.55 + kin * 0.45, 0, 1);
  pxText('ENERGY', 198, 220, 'rgba(124,161,147,0.9)', 1);
  pxText('E ' + pad(energy * 100, 2) + '%', 316, 220, '#c8f2d9', 1, 'right');
  pxText('POT', 198, 228, 'rgba(116,176,156,0.9)', 1);
  drawBar(220, 228, 79, 4, pot, '#7fe0b3', 'rgba(14,31,26,0.9)');
  pxText(pad(pot * 100, 2), 316, 228, 'rgba(135,206,177,0.9)', 1, 'right');
  pxText('KIN', 198, 237, 'rgba(202,172,102,0.9)', 1);
  drawBar(220, 237, 79, 4, kin, '#e5cb76', 'rgba(31,26,14,0.9)');
  pxText(pad(kin * 100, 2), 316, 237, 'rgba(223,195,121,0.9)', 1, 'right');
  const tradeLabel = p.vs > 120 ? 'CLIMB  KIN>POT' : p.vs < -120 ? 'DIVE  POT>KIN' : 'LEVEL  ENERGY HOLDS';
  pxText(tradeLabel, 198, 248, p.vs > 120 ? '#9de8bf' : p.vs < -120 ? '#e9c979' : 'rgba(153,188,173,0.8)', 1);
  if (p.temp > 102) pxText('HEAT LIMIT', 198, 257, '#ff725f', 1);
  else if (p.stall) pxText('STALL', 198, 257, '#ffca64', 1);
  else if (p.ab) pxText('AFTERBURNER', 198, 257, '#ffb95e', 1);
  else pxText('MIL POWER', 198, 257, 'rgba(126,161,148,0.8)', 1);

  pxText('GUN', 328, 220, 'rgba(124,161,147,0.9)', 1);
  pxText(pad(p.cannon, 3), 350, 220, p.cannon ? '#e7fff4' : '#ff6b60', 1);
  pxText('IR', 385, 220, 'rgba(124,161,147,0.9)', 1);
  pxText(pad(p.missiles, 2), 399, 220, p.missiles ? '#e7fff4' : '#ff6b60', 1);
  pxText('FLR', 426, 220, 'rgba(124,161,147,0.9)', 1);
  pxText(pad(p.flares, 2), 448, 220, p.flares ? '#e7fff4' : '#ff6b60', 1);

  const lock = g.lockTarget;
  if (lock && p.alive) {
    pxText('IR LOCK', 328, 230, '#ffe178', 1);
    pxText('RNG ' + pad(dist(p.x, p.y, lock.x, lock.y), 4), 468, 230, 'rgba(205,227,196,0.9)', 1, 'right');
    pxText('TGT ' + lock.id + ' ' + (TARGET_CODE[lock.type] || ''), 328, 240, 'rgba(221,243,211,0.9)', 1);
    const da = Math.round((lock.alt - p.alt) / 100) * 100;
    pxText('DALT ' + signedK(da), 468, 240, Math.abs(da) > 3300 ? '#ffae6c' : 'rgba(193,219,180,0.85)', 1, 'right');
    const hpFrac = clamp(lock.hp / lock.maxHp, 0, 1);
    pxText(game.mode === 'bvr' ? 'SYS' : 'HP', 328, 250, 'rgba(124,161,147,0.9)', 1);
    drawBar(344, 252, 57, 3, hpFrac, healthColor(hpFrac * 100), 'rgba(14,31,26,0.9)', false);
    pxText(pad(lock.hp, 3), 408, 250, 'rgba(200,226,207,0.9)', 1);
  } else {
    pxText('NO IR LOCK', 328, 230, 'rgba(134,166,152,0.8)', 1);
    pxText('RNG ----', 468, 230, 'rgba(99,129,117,0.7)', 1, 'right');
    pxText('NOSE ON TARGET', 328, 240, 'rgba(108,143,131,0.74)', 1);
    pxText('F  SEEK', 468, 250, 'rgba(151,192,171,0.7)', 1, 'right');
  }
  const inbound = g.missiles.filter(m => m.side === 'enemy' && m.alive).length;
  if (inbound > 0 && (game.time * 4 % 1 > 0.35)) {
    pxText('MISSILE ' + inbound, 328, 259, '#ff6c5f', 1);
  } else {
    pxText('C  FLARE ' + pad(p.flares, 2), 328, 259, 'rgba(151,192,171,0.8)', 1);
    if (p.flares <= 0) pxText('NO CM', 468, 259, 'rgba(151,100,86,0.8)', 1, 'right');
  }

  ctx.fillStyle = 'rgba(160,201,184,0.22)';
  ctx.fillRect(4, VH - 4, 2, 1);
  ctx.fillRect(VW - 6, VH - 4, 2, 1);
}

function drawWarning() {
  const g = game;
  const p = g.player;
  if (!p.alive || appState !== 'playing') return;
  const incoming = g.missiles.filter(m => m.side === 'enemy' && m.alive).length;
  let warn = null;
  if (incoming > 0) {
    warn = {
      title:'MISSILE INBOUND',
      sub:`导弹逼近 ×${incoming} · 按 C 投放热诱弹`,
      color:'#ff665c',
      dim:'rgba(255,102,92,0.25)'
    };
  } else if (p.alt < 1200) {
    warn = { title:'PULL UP', sub:'高度过低 · 立即爬升', color:'#ff815e', dim:'rgba(255,129,94,0.22)' };
  } else if (p.temp > 102) {
    warn = { title:'ENGINE OVERHEAT', sub:'松开加力 · 俯冲冷却', color:'#ffb45c', dim:'rgba(255,180,92,0.2)' };
  } else if (p.speed < 140) {
    warn = { title:'STALL', sub:'速度过低 · 俯冲换取速度', color:'#ffd06b', dim:'rgba(255,208,107,0.18)' };
  }
  if (!warn) return;
  const blink = 0.62 + 0.38 * (Math.sin(game.time * 12) > -0.2 ? 1 : 0);
  ctx.globalAlpha = blink;
  panel(136, 45, 208, 35, 'rgba(12,5,5,0.82)', warn.dim);
  ctx.fillStyle = warn.color;
  ctx.fillRect(136, 45, 3, 35);
  pxText(warn.title, 240, 50, warn.color, 2, 'center');
  cjkText(warn.sub, 240, 66, 7.5, 'rgba(255,224,206,0.88)', 'center');
  ctx.globalAlpha = 1;
}

function drawToast() {
  if (!game || !game.toast || game.outcome) return;
  const t = game.toast;
  const fadeIn = clamp(t.t / 0.15, 0, 1);
  const fadeOut = clamp((t.dur - t.t) / 0.35, 0, 1);
  const alpha = Math.min(fadeIn, fadeOut);
  if (alpha <= 0) return;
  ctx.globalAlpha = alpha;
  panel(112, 184, 256, 27, 'rgba(2,11,10,0.82)', 'rgba(142,213,181,0.32)');
  ctx.fillStyle = t.color;
  ctx.fillRect(112, 184, 2, 27);
  cjkText(t.title, 122, 187, 9.5, t.color, 'left', 'bold');
  cjkText(t.sub, 126, 199, 7.5, 'rgba(190,216,201,0.88)', 'left');
  ctx.fillStyle = 'rgba(213,255,184,0.5)';
  ctx.fillRect(348, 189, 10, 1);
  ctx.globalAlpha = 1;
}

function drawHud() {
  drawTopHud();
  drawBottomHud();
  // Warnings and toasts are rendered as large DOM banners (hudAlert/hudToast)
  // so they are readable on both desktop and phones.
}

/* ------------------------------------------------------------------ */
/* Overlays                                                            */
/* ------------------------------------------------------------------ */
function drawPauseOverlay() {
  ctx.fillStyle = 'rgba(1,6,6,0.62)';
  ctx.fillRect(0, 0, VW, VH);
  panel(126, 70, 228, 140, 'rgba(2,13,12,0.94)', 'rgba(143,231,194,0.45)');
  ctx.fillStyle = 'rgba(141,231,194,0.52)';
  ctx.fillRect(126, 70, 3, 140);
  pxText('PAUSED', 240, 86, '#e3fff2', 3, 'center', 'rgba(2,24,17,0.8)');
  cjkText('战斗暂停', 240, 113, 9.5, '#91c8b1', 'center');
  ctx.fillStyle = 'rgba(120,177,155,0.2)';
  ctx.fillRect(152, 128, 176, 1);
  pxText('ESC', 159, 139, '#d7ff7a', 1);
  cjkText('继续飞行', 196, 136, 9.5, 'rgba(214,244,231,0.9)');
  pxText('R', 171, 155, '#b8e8d4', 1);
  cjkText('重新开始', 196, 152, 9.5, 'rgba(214,244,231,0.9)');
  pxText('ENTER', 145, 171, '#b8e8d4', 1);
  cjkText('返回机库', 196, 168, 9.5, 'rgba(214,244,231,0.9)');
  cjkText('点击暗处继续 · M 静音', 240, 191, 7, 'rgba(118,156,141,0.85)', 'center');
  pxText('FLIGHT SUSPENDED', 240, 75, 'rgba(92,134,120,0.8)', 1, 'center');
}

function accuracyPct() {
  if (!game) return 0;
  const s = game.stats;
  const attempts = s.cannonShots + s.missilesFired;
  const hits = s.cannonHits + s.missileHits;
  return attempts > 0 ? Math.round(hits / attempts * 100) : 0;
}

function rankForGame() {
  if (!game) return 'C';
  if (game.outcome === 'win') {
    const hpPct = game.player.hp / Math.max(1, game.player.maxHp) * 100;
    if (hpPct >= 65 && game.time < 150) return 'S';
    if (hpPct >= 35) return 'A';
    return 'B';
  }
  return 'C';
}

function drawEndOverlay() {
  if (!game || game.endTime < game.overlayDelay) return;
  ctx.fillStyle = 'rgba(1,6,6,0.6)';
  ctx.fillRect(0, 0, VW, VH);
  const won = game.outcome === 'win';
  panel(104, 53, 272, 176, 'rgba(2,13,12,0.95)', won ? 'rgba(170,240,176,0.52)' : 'rgba(255,121,101,0.4)');
  const accent = won ? '#d7ff7a' : '#ff8876';
  ctx.fillStyle = accent;
  ctx.fillRect(104, 53, 3, 176);
  pxText(won ? 'MISSION COMPLETE' : 'AIRCRAFT LOST', 240, 68, accent, 2, 'center', 'rgba(2,20,16,0.8)');
  cjkText(won ? '任务完成，收队返航。' : '这次没能回来。再试一次。', 240, 88, 9, 'rgba(213,244,226,0.9)', 'center', 'bold');
  ctx.fillStyle = 'rgba(131,184,160,0.22)';
  ctx.fillRect(122, 104, 236, 1);

  const rows = [
    ['SCORE', pad(game.score, 4)],
    ['KILLS', `${pad(game.kills, 2)} / ${pad(game.def.total, 2)}`],
    ['TIME', fmtTime(game.time)],
    ['ACCURACY', accuracyPct() + '%']
  ];
  for (let i = 0; i < rows.length; i++) {
    const y = 116 + i * 13;
    pxText(rows[i][0], 148, y, 'rgba(124,160,145,0.9)', 1);
    pxText(rows[i][1], 326, y, i === 0 ? accent : 'rgba(217,245,229,0.94)', 1, 'right');
  }
  ctx.strokeStyle = 'rgba(159,230,185,0.3)';
  ctx.strokeRect(349, 114, 25, 25);
  pxText('R', 353, 118, 'rgba(124,167,148,0.8)', 1);
  pxText(rankForGame(), 356, 127, accent, 2);
  ctx.fillStyle = 'rgba(131,184,160,0.2)';
  ctx.fillRect(122, 173, 236, 1);
  cjkText('R 再飞一次 · ENTER 返回机库 · 1-4 换任务', 240, 183, 8, 'rgba(192,225,207,0.9)', 'center');
  pxText(won ? 'RTB / WHEELS DOWN' : 'BETTER LUCK NEXT SORTIE', 240, 199, 'rgba(93,133,118,0.8)', 1, 'center');
  cjkText('点击底部重新起飞', 240, 215, 7, 'rgba(83,121,107,0.75)', 'center');
}

/* ------------------------------------------------------------------ */
/* DOM interface                                                       */
/* ------------------------------------------------------------------ */
const DOM_TYPE_LABEL = {
  drone:'靶机', fighter:'敌机', spaag:'防空炮', sam:'防空车',
  destroyer:'驱逐舰', corvette:'护卫舰'
};

function updateSoundButton() {
  if (!ui.soundToggle) return;
  if (ui.soundLabel) ui.soundLabel.textContent = Sound.muted ? '声音 关' : '声音 开';
  ui.soundToggle.setAttribute('aria-pressed', String(!Sound.muted));
  ui.soundToggle.classList.toggle('is-muted', Sound.muted);
}

function renderKeybindRows() {
  if (!ui.keybindRows) return;
  ui.keybindRows.innerHTML = '';
  for (const action of KEYBIND_ORDER) {
    const meta = KEYBIND_META[action];
    const row = document.createElement('div');
    row.className = 'keybind-row';
    const copy = document.createElement('span');
    const title = document.createElement('strong');
    title.textContent = meta.label;
    const hint = document.createElement('small');
    hint.textContent = meta.hint;
    copy.appendChild(title);
    copy.appendChild(hint);
    const slots = document.createElement('div');
    slots.className = 'keybind-slots';
    for (let slot = 0; slot < 2; slot++) {
      const key = document.createElement('button');
      key.type = 'button';
      const listening = keybindListening && keybindListening.action === action && keybindListening.slot === slot;
      key.className = 'keybind-key' + (listening ? ' is-listening' : '');
      key.textContent = listening ? '按键…' : (keybinds[action][slot] ? keyLabel(keybinds[action][slot]) : '—');
      key.title = slot === 0 ? '主键' : '副键';
      key.setAttribute('aria-label', `设置${meta.label}${slot === 0 ? '主键' : '副键'}，当前 ${key.textContent}`);
      key.addEventListener('click', () => beginKeybind(action, slot));
      slots.appendChild(key);
    }
    row.appendChild(copy);
    row.appendChild(slots);
    ui.keybindRows.appendChild(row);
  }
}

function beginKeybind(action, slot) {
  if (!keybindOpen) return;
  if (performance.now() - keybindMouseCaptureAt < 250) return;
  keybindListening = { action, slot };
  renderKeybindRows();
}

function openTutorial() {
  if (tutorialOpen) return;
  tutorialOpen = true;
  if (ui.tutorialScreen) ui.tutorialScreen.classList.remove('is-hidden');
  Sound.select();
}
function closeTutorial() {
  if (!tutorialOpen) return;
  tutorialOpen = false;
  if (ui.tutorialScreen) ui.tutorialScreen.classList.add('is-hidden');
}
function openKeybindScreen() {
  if (keybindOpen) return;
  if (appState === 'playing') pauseGame();
  keybindOpen = true;
  keybindListening = null;
  clearKeys();
  if (ui.keybindScreen) ui.keybindScreen.classList.remove('is-hidden');
  renderKeybindRows();
}

function closeKeybindScreen() {
  if (!keybindOpen) return;
  keybindOpen = false;
  keybindListening = null;
  if (ui.keybindScreen) ui.keybindScreen.classList.add('is-hidden');
  updateKeyHints();
}

function resetKeybinds() {
  keybinds = {};
  for (const action of KEYBIND_ORDER) keybinds[action] = KEYBIND_DEFAULTS[action].slice();
  keybindListening = null;
  saveKeybinds();
  updateKeyHints();
  renderKeybindRows();
  Sound.select();
}

function finishKeybind(code, mouse = false) {
  if (!keybindListening) return false;
  const { action, slot } = keybindListening;
  assignKeybind(action, slot, code);
  keybindListening = null;
  saveKeybinds();
  updateKeyHints();
  renderKeybindRows();
  Sound.select();
  if (mouse) keybindMouseCaptureAt = performance.now();
  return true;
}

function onKeybindKeyDown(e) {
  if (!keybindOpen) return;
  if (e.code === 'F2') {
    e.preventDefault();
    e.stopPropagation();
    toggleDebugPanel();
    return;
  }
  const code = e.code;
  if (keybindListening) {
    e.preventDefault();
    e.stopPropagation();
    if (code === 'Escape') {
      keybindListening = null;
      renderKeybindRows();
      return;
    }
    finishKeybind(code);
    return;
  }
  if (code === 'Escape') {
    e.preventDefault();
    e.stopPropagation();
    closeKeybindScreen();
  }
}

function onKeybindMouseDown(e) {
  if (!keybindOpen || !keybindListening) return;
  e.preventDefault();
  e.stopPropagation();
  finishKeybind(mouseCodeFromButton(e.button), true);
}



function ensureStageSizeToggle() {
  if (ui.stageSizeToggle) return;
  const actions = document.querySelector('.header-actions');
  if (!actions) return;
  const btn = document.createElement('button');
  btn.id = 'stageSizeToggle';
  btn.type = 'button';
  btn.className = 'sound-toggle stage-size-toggle';
  btn.setAttribute('aria-label', '放大战斗界面');
  btn.setAttribute('aria-pressed', 'false');
  btn.innerHTML = '<svg viewBox="0 0 16 16" aria-hidden="true"><path d="M3 6V3h3M10 3h3v3M13 10v3h-3M6 13H3v-3"/><path d="M3 3l4 4M13 13l-4-4"/></svg><span id="stageSizeLabel">放大战场</span>';
  const sound = actions.querySelector('#soundToggle');
  actions.insertBefore(btn, sound || null);
  ui.stageSizeToggle = btn;
  ui.stageSizeLabel = btn.querySelector('#stageSizeLabel');
}

function updateFullscreenScale() {
  const screen = document.querySelector('#gameStage .screen');
  const rect = screen ? screen.getBoundingClientRect() : { width: window.innerWidth, height: window.innerHeight };
  const menuScale = clamp(rect.width / 1120, 1, 3.2);
  const planeScale = clamp(Math.min(rect.width / 1120, (rect.height - 8) / 690), 1, 3.2);
  document.documentElement.style.setProperty('--fs-menu-zoom', menuScale.toFixed(3));
  document.documentElement.style.setProperty('--fs-plane-zoom', planeScale.toFixed(3));
}

function viewportLooksImmersive() {
  // F11 fullscreen does not populate document.fullscreenElement; a maximized
  // Chrome window also uses the whole available monitor. Treat both as the
  // full-screen layout so the proportional UI scale applies.
  const sw = (window.screen && (screen.availWidth || screen.width)) || 0;
  const sh = (window.screen && (screen.availHeight || screen.height)) || 0;
  if (sw > 0 && sh > 0 && window.innerWidth >= sw - 2 && window.innerHeight >= sh - 2) return true;
  return sw > 0 && sh > 0 &&
    window.outerWidth >= sw - 8 && window.outerHeight >= sh - 8;
}
function updateFullscreenUi() {
  const nativeFullscreen = !!document.fullscreenElement;
  const active = nativeFullscreen || viewportLooksImmersive();
  document.body.classList.toggle('is-fullscreen', active);
  if (ui.fullscreenLabel) ui.fullscreenLabel.textContent = nativeFullscreen ? '退出全屏' : '全屏';
  if (ui.fullscreenToggle) {
    ui.fullscreenToggle.setAttribute('aria-label', nativeFullscreen ? '退出全屏' : '进入全屏');
    ui.fullscreenToggle.setAttribute('aria-pressed', String(nativeFullscreen));
  }
  updateFullscreenScale();
}

async function toggleFullscreen() {
  try {
    if (!document.fullscreenElement) {
      if (!document.documentElement.requestFullscreen) {
        showToast('全屏不可用', '当前浏览器不支持全屏 API', '#ffcf7b', 1.8);
        return;
      }
      await document.documentElement.requestFullscreen();
    } else {
      await document.exitFullscreen();
    }
  } catch (err) {
    showToast('全屏切换失败', '浏览器拒绝了全屏请求', '#ff9b82', 2.0);
  }
}

function setBattleImmersive(on) {
  const available = appState === 'playing' || appState === 'paused' || appState === 'ended';
  const next = !!on && available;
  document.body.classList.toggle('battle-immersive', next);
  if (ui.stageSizeLabel) ui.stageSizeLabel.textContent = next ? '还原战场' : '放大战场';
  if (ui.stageSizeToggle) ui.stageSizeToggle.setAttribute('aria-pressed', String(next));
}

const ERA_ORDER = ['ww2', 'cold', 'modern'];

const ERA_RESEARCH_ORDER = { ww2:0, cold:1, modern:2 };
function allLineAircraft(nation, line) {
  return AIRCRAFT_DATA
    .filter(plane => plane.nation === nation && plane.line === line)
    .sort((a, b) => (ERA_RESEARCH_ORDER[a.era] - ERA_RESEARCH_ORDER[b.era]) ||
      (a.year - b.year) || (a.tier - b.tier));
}
function researchTreeLinePlanes(nation, line) {
  let list = allLineAircraft(nation, line);
  // China joins the hangar tree after the Cold War in this alternate timeline.
  if (nation === '中国') list = list.filter(p => p.era === 'modern');
  return list;
}
function wwiiRootForLine(nation, line) {
  if (nation !== '俄罗斯') return null;
  const candidates = allLineAircraft('苏联', line).filter(p => p.era === 'ww2');
  return candidates.length ? candidates[candidates.length - 1] : null;
}
function researchPrerequisite(plane) {
  const line = researchTreeLinePlanes(plane.nation, plane.line);
  const idx = line.findIndex(p => p.key === plane.key);
  if (idx > 0) return line[idx - 1];
  return wwiiRootForLine(plane.nation, plane.line);
}
function previousAvailableYear(year) {
  let previous = null;
  for (const plane of AIRCRAFT_DATA) {
    if (plane.year < year && (previous === null || plane.year > previous)) previous = plane.year;
  }
  return previous;
}
function highestOwnedYear() {
  let highest = 0;
  for (const plane of AIRCRAFT_DATA) {
    if (isPlaneUnlocked(plane.key)) highest = Math.max(highest, plane.year);
  }
  return highest;
}
function yearGateMet(plane) {
  if (!plane || allPlanesUnlockedMode) return true;
  const previous = previousAvailableYear(plane.year);
  return previous === null || highestOwnedYear() >= previous;
}
function researchStatus(plane) {
  if (isPlaneUnlocked(plane.key)) return 'unlocked';
  if (researchPoints < 0) return 'locked';
  if (plane.nation === '中国' && !chinaGateOpen(plane.line)) return 'locked';
  const previousPlane = researchPrerequisite(plane);
  if (previousPlane && !isPlaneUnlocked(previousPlane.key)) return 'locked';
  if (!yearGateMet(plane)) return 'locked';
  return 'available';
}
function aircraftIconSVG(plane) {
  const v = (plane && plane.visual) || {};
  const kind = v.kind || 'propFighter';
  const twin = !!v.twinTail;
  const engines = Math.max(1, v.engines || 1);
  const prop = /^prop/.test(kind);
  const iconStyle = `--icon-body:${v.body || '#8b9b91'};--icon-wing:${v.wing || '#60766b'};--icon-accent:${v.accent || '#c6a34e'}`;
  let shapes = '';
  if (kind === 'flyingWing') {
    shapes = '<path class="icon-wing" d="M14 24 88 8l20 16-20 16Z"/><path class="icon-body" d="M76 20h22l8 4-8 4H76z"/>';
  } else if (kind === 'deltaJet') {
    shapes = '<path class="icon-wing" d="M16 24 82 11l22 13-22 13Z"/><path class="icon-body" d="M78 20h24l8 4-8 4H78z"/><path class="icon-line" d="M32 24h50"/>';
  } else if (kind === 'heavyJet') {
    shapes = '<path class="icon-wing" d="M62 23 36 5h-11l18 18M62 25 36 43h-11l18-18"/><path class="icon-body" d="M26 20h66l12 4-12 4H26l-10-4z"/><path class="icon-line" d="M72 19v10M84 19v10"/>';
  } else if (kind === 'modernJet' || kind === 'coldJet' || kind === 'earlyJet' || kind === 'reconJet') {
    shapes = '<path class="icon-wing" d="M60 23 38 7h-10l16 16M60 25 38 41h-10l16-16"/><path class="icon-body" d="M24 21h66l12 3-12 3H24l-8-3z"/><path class="icon-tail" d="M35 18v12M42 19v10"/>';
  } else if (kind === 'attackJet') {
    shapes = '<path class="icon-wing" d="M62 23 45 8h-10l13 15M62 25 45 40h-10l13-15"/><path class="icon-body" d="M25 21h64l12 3-12 3H25l-8-3z"/><path class="icon-tail" d="M35 18v12M43 19v10"/>';
  } else if (kind === 'propHeavy' || kind === 'transport') {
    shapes = '<path class="icon-wing" d="M64 23 36 7h-12l20 16M64 25 36 41h-12l20-16"/><path class="icon-body" d="M24 20h64l10 4-10 4H24l-9-4z"/><path class="icon-line" d="M57 18v12M70 18v12"/><circle class="icon-prop" cx="95" cy="24" r="4"/>';
  } else {
    shapes = '<path class="icon-wing" d="M61 23 43 8h-10l14 15M61 25 43 40h-10l14-15"/><path class="icon-body" d="M26 21h64l10 3-10 3H26l-8-3z"/><path class="icon-tail" d="M36 18v12M44 19v10M92 17v14"/>';
  }
  if (v.canards) shapes += '<path class="icon-canard" d="M71 18 64 12h-5l7 9M71 30 64 36h-5l7-9"/><path class="icon-line" d="M67 19h9M67 29h9"/>';
  if (twin && !prop) shapes += '<path class="icon-tail" d="M30 18v12M35 18v12"/>';
  if (prop && kind !== 'propHeavy') shapes += '<circle class="icon-prop" cx="96" cy="24" r="4"/><path class="icon-line" d="M96 16v16"/>';
  if (prop && engines > 1 && kind === 'propAttacker') shapes += '<circle class="icon-prop" cx="64" cy="20" r="2.4"/><circle class="icon-prop" cx="64" cy="28" r="2.4"/>';
  if (!prop && engines > 1) {
    const ey = engines >= 4 ? [17, 22, 26, 31] : [20, 28];
    for (const y of ey) shapes += `<circle class="icon-engine" cx="62" cy="${y}" r="1.5"/>`;
  }
  shapes += '<path class="icon-accent" d="M68 20h11M68 28h11"/>';
  return `<svg class="tech-plane-svg" viewBox="0 0 120 48" aria-hidden="true" style="${iconStyle}">${shapes}</svg>`;
}
function researchNodeHTML(plane) {
  const status = researchStatus(plane);
  const selected = plane.key === selectedPlaneKey;
  const state = status === 'unlocked'
    ? (selected ? '当前选择' : '已解锁')
    : status === 'locked' ? '未研发' : '可研发';
  return `<button class="lane-plane ${status}${selected ? ' selected-plane' : ''}" type="button"
    data-research-plane="${plane.key}" data-locked="${status === 'locked'}">
    <span class="lane-plane-icon">${aircraftIconSVG(plane)}</span>
    <strong>${plane.name}</strong>
    <small>${plane.code} · T${plane.tier} · ${plane.year}</small>
    <em>${state}</em>
  </button>`;
}
function researchLinkHTML(next) {
  const status = researchStatus(next);
  const cost = researchCost(next);
  const progress = researchProgress[next.key] || 0;
  const pct = status === 'unlocked' ? 100 : cost > 0 ? clamp(progress / cost * 100, 0, 100) : 0;
  const label = status === 'unlocked'
    ? '已研发'
    : status === 'locked'
      ? '未研发'
      : `研发 ${Math.round(progress)} / ${cost} · ${Math.round(pct)}%`;
  return `<div class="lane-connector ${status}">
    <span class="lane-line"><i style="width:${pct.toFixed(1)}%"></i></span>
    <span class="lane-progress">${label}</span>
  </div>`;
}
const NATION_ORDER = ['美国','苏联','俄罗斯','德国','英国','日本','中国','法国'];
const TIER_ERA_LABEL = {
  1:'二战早期', 2:'二战早期', 3:'二战中期', 4:'二战后期', 5:'冷战早期',
  6:'冷战', 7:'冷战后期', 8:'现代早期', 9:'现代', 10:'现代顶阶'
};
function researchNationList() {
  return NATION_ORDER.filter(n => AIRCRAFT_DATA.some(p => p.nation === n));
}
function researchNationPlanes(nation) {
  let planes = AIRCRAFT_DATA.filter(p => p.nation === nation);
  if (nation === '中国') planes = planes.filter(p => p.era === 'modern');
  return planes;
}
function nationTreeStart(nation) {
  const planes = researchNationPlanes(nation);
  if (!planes.length) return '无';
  if (nation === '中国') return '现代起';
  const minTier = planes.reduce((m, p) => Math.min(m, p.tier || 10), 10);
  return minTier >= 6 ? '冷战起' : minTier >= 5 ? '冷战前后' : '二战起';
}
function renderResearchTargetBanner() {
  if (!ui.researchTargetBanner) return;
  if (researchPoints < 0 && !allPlanesUnlockedMode) {
    ui.researchTargetBanner.innerHTML = `
      <span class="target-kicker">研发点债务</span>
      <span class="target-empty"><strong>当前 ${Math.round(researchPoints)} 点 · 先还清才能研发</strong>
        <small>每局赚到的研发点先抵扣债务，债务还清后才会开始累计研发进度</small></span>`;
    return;
  }
  const viewingChina = researchNationKey === '中国';
  const target = (viewingChina && !manualResearchTargetKey) ? null : activeResearchTarget();
  if (target) {
    const cost = researchCost(target);
    const progress = researchProgress[target.key] || 0;
    const pct = clamp(progress / cost * 100, 0, 100);
    const manual = manualResearchTargetKey === target.key;
    ui.researchTargetBanner.innerHTML = `
      <span class="target-kicker">研发目标 <b>${manual ? '手动' : '自动'}</b></span>
      <span class="target-icon">${aircraftIconSVG(target)}</span>
      <span class="target-copy"><small>${target.nation} · ${target.lineLabel}</small><strong>${target.name}</strong></span>
      <span class="target-meter"><span><i style="width:${pct.toFixed(1)}%"></i></span><b>${Math.round(pct)}%</b></span>
      <span class="target-numbers">${Math.round(progress)} / ${cost}</span>
      ${manual ? '<button class="target-clear" type="button" data-clear-target>取消目标</button>' : ''}`;
    return;
  }
  const current = currentAircraft();
  const chinaHint = current.nation === '中国' || researchNationKey === '中国';
  const allHint = allPlanesUnlockedMode;
  const gate = chinaGatePlane('fighter');
  const gated = gate && !chinaGateOpen('fighter');
  const emptyTitle = allHint ? '全解锁模式'
    : (viewingChina || chinaHint) && gated ? `中国线未开放：先研发苏联最后一架战斗机 ${gate.name}`
      : chinaHint ? '中国线需要手动选择研发目标'
        : '暂无自动研发目标';
  const emptySub = allHint ? '所有飞机直接可用，科研状态仍会保留'
    : (viewingChina || chinaHint) && gated ? '去苏联树研发该机后，中国现代线开放'
      : chinaHint ? '点中国飞机详情，再点“设为研发目标”'
        : '驾驶飞机会自动研发同国家、同机型线的下一架';
  ui.researchTargetBanner.innerHTML = `
    <span class="target-kicker">研发目标</span>
    <span class="target-empty"><strong>${emptyTitle}</strong><small>${emptySub}</small></span>`;
}
function renderResearchScreen() {
  if (!ui.researchScreen) return;
  if (ui.researchPoints) ui.researchPoints.textContent = String(Math.round(researchPoints));
  if (ui.allUnlockToggle) {
    ui.allUnlockToggle.textContent = `全解锁：${allPlanesUnlockedMode ? '开' : '关'}`;
    ui.allUnlockToggle.classList.toggle('is-on', allPlanesUnlockedMode);
    ui.allUnlockToggle.setAttribute('aria-pressed', String(allPlanesUnlockedMode));
  }
  const nations = researchNationList();
  if (!nations.includes(researchNationKey)) researchNationKey = nations[0] || '美国';
  if (ui.researchNationTabs) {
    ui.researchNationTabs.innerHTML = nations.map(nation => {
      const style = nationStyle(nation);
      const total = researchNationPlanes(nation).length;
      const gate = nation === '中国' ? chinaGatePlane('fighter') : null;
      const gated = gate && !chinaGateOpen('fighter');
      const gateText = gated ? `需苏联末级 ${gate.code}` : nationTreeStart(nation);
      return `<button class="research-nation-tab${nation === researchNationKey ? ' is-selected' : ''}${gated ? ' is-gated' : ''}" type="button"
        data-research-nation="${nation}" title="${style.name} · ${total} 架 · ${gateText}">
        ${nationEmblemHTML(nation)}
        <span><strong>${nation}</strong><small>${style.code} · ${total} 架 · ${gateText}</small></span>
      </button>`;
    }).join('');
  }
  if (ui.researchTargetBanner) renderResearchTargetBanner();
  if (ui.yearGateInfo) ui.yearGateInfo.textContent = `当前最高年份：${highestOwnedYear() || '—'} 年`;
  if (!ui.researchTree) return;
  const planes = researchNationPlanes(researchNationKey);
  const style = nationStyle(researchNationKey);
  const chinaGate = researchNationKey === '中国' ? chinaGatePlane('fighter') : null;
  const chinaGated = chinaGate && !chinaGateOpen('fighter');
  const lateNationNote = researchNationKey === '中国'
    ? (chinaGated
      ? `中国线尚未开放：先研发苏联最后一架战斗机 ${chinaGate.name}（${chinaGate.code}）`
      : '中国线已开放；中国飞机需要手动选择研发目标')
    : researchNationKey === '法国' ? '法国树从冷战阶段开始' : '';
  const loanCleared = researchPoints >= 0;
  const loanCold = highestOwnedYear() >= 1947;
  const loanOpen = loanCleared && loanCold;
  const loanReason = !loanCleared ? '债务还清后开放' : !loanCold ? '进入冷战档后开放' : '';
  const loanPanel = `<div class="loan-panel">
    <div class="loan-head"><strong>司令部借贷</strong><span>贷款余额 ${loanOutstanding}</span></div>
    ${loanOpen
      ? `<div class="loan-copy">预支研发点；之后每打完一局，额外获得 100 点贷款补贴，直到贷款结清。</div>
         <div class="loan-buttons">${LOAN_TIERS.map(n => `<button type="button" data-loan-amount="${n}">借 ${n}</button>`).join('')}</div>`
      : `<div class="loan-locked">${loanReason}</div>`}
  </div>`;
  const lines = RESEARCH_LINES.map(line => {
    const linePlanes = researchTreeLinePlanes(researchNationKey, line);
    let track = '';
    if (!linePlanes.length) {
      track = '<span class="lane-empty">本线暂无飞机</span>';
    } else {
      const first = linePlanes[0];
      const root = researchPrerequisite(first);
      const crossRoot = root && !linePlanes.some(p => p.key === root.key) ? root : null;
      if (crossRoot) {
        track += `<div class="lane-prereq"><span class="lane-prereq-label">二战线源</span>${researchNodeHTML(crossRoot)}</div>`;
        track += researchLinkHTML(first);
      }
      linePlanes.forEach((plane, idx) => {
        track += researchNodeHTML(plane);
        if (idx < linePlanes.length - 1) track += researchLinkHTML(linePlanes[idx + 1]);
      });
    }
    return `<div class="tech-lane">
      <div class="tech-lane-label"><strong>${LINE_LABELS[line]}</strong><span>${line.toUpperCase()} · ${linePlanes.length}</span></div>
      <div class="tech-lane-track">${track}</div>
    </div>`;
  }).join('');
  ui.researchTree.innerHTML = `
    <div class="tech-nation-head">
      ${nationEmblemHTML(researchNationKey, 'nation-lg')}
      <div><strong>${style.name}</strong><small>${style.code} · 本树 ${planes.length} 架 · ${nationTreeStart(researchNationKey)}</small></div>
      ${lateNationNote ? `<span class="tech-late-note">${lateNationNote}</span>` : ''}
      ${chinaGated ? '<button class="tech-gate-link" type="button" data-research-nation="苏联">去看苏联线 →</button>' : ''}
    </div>
    ${loanPanel}
    <div class="tech-lanes">${lines}</div>`;
}
function showResearchDetail(key) {
  const plane = AIRCRAFTS[key];
  if (!plane || !ui.researchDetail || !ui.researchDetailBody) return;
  researchDetailKey = key;
  const status = researchStatus(plane);
  const cost = researchCost(plane);
  const progress = researchProgress[key] || 0;
  const loadout = getPlaneLoadout(plane);
  const gate = plane.nation === '中国' ? chinaGatePlane(plane.line) : null;
  const gated = gate && !chinaGateOpen(plane.line);
  const previousYear = previousAvailableYear(plane.year);
  const highestYear = highestOwnedYear();
  const prevPlane = researchPrerequisite(plane);
  const debtLocked = status === 'locked' && researchPoints < 0 && !allPlanesUnlockedMode;
  const yearLocked = status === 'locked' && !gated && !debtLocked && previousYear !== null && highestYear < previousYear;
  const lineLocked = status === 'locked' && !gated && !debtLocked && prevPlane && !isPlaneUnlocked(prevPlane.key);
  const stateText = status === 'unlocked'
    ? (allPlanesUnlockedMode ? '全解锁模式 · 可直接选用' : '已解锁')
    : status === 'locked'
      ? (debtLocked
        ? `研发点债务：当前 ${Math.round(researchPoints)} 点，先还清才能研发`
        : gated
          ? `需要先研发苏联最后一架${LINE_LABELS[plane.line]}：${gate.name}（${gate.code}）`
          : lineLocked
            ? `需要先研发上一架：${prevPlane.name}（${prevPlane.code}）`
            : yearLocked
              ? `年份不足：需要先拥有 ${previousYear} 年的飞机（当前最高 ${highestYear} 年）`
              : `需要先研发：${prevPlane?.name || '上一级'}`)
      : `研发需 ${cost} 点 · 当前进度 ${Math.round(progress)}/${cost}`;
  const canSelect = status === 'unlocked';
  const canResearch = status === 'available';
  const canTarget = plane.nation === '中国' && status === 'available';
  const isManualTarget = manualResearchTargetKey === plane.key;
  ui.researchDetailBody.innerHTML = `
    <div class="research-detail-head">
      ${nationEmblemHTML(plane.nation, 'nation-lg')}
      <div><span class="menu-eyebrow">${plane.eraLabel} / ${plane.lineLabel}</span>
        <h3>${plane.name}</h3><p>${plane.nation} · ${plane.role} · ${plane.year} · T${plane.tier}</p></div>
    </div>
    <p class="research-detail-desc">${plane.desc}</p>
    <div class="research-detail-stats">
      <span class="research-detail-stat"><span>速度</span><b>${plane.display.speed}</b></span>
      <span class="research-detail-stat"><span>盘旋</span><b>${plane.display.turn}</b></span>
      <span class="research-detail-stat"><span>火力</span><b>${plane.display.gun}</b></span>
      <span class="research-detail-stat"><span>结构</span><b>${plane.display.armor}</b></span>
    </div>
    <div class="research-detail-load">
      <span>机炮 ${plane.cannon}</span>
      <span>${loadout.missiles > 0 ? `红外弹 ${loadout.missiles}` : '无红外弹'}</span>
      <span>${loadout.flares > 0 ? `热诱弹 ${loadout.flares}` : '无热诱弹'}</span>
      ${loadout.bombs > 0 ? `<span>炸弹 ${loadout.bombs}</span>` : ''}
      ${loadout.rockets > 0 ? `<span>火箭 ${loadout.rockets}</span>` : ''}
    </div>
    <div class="research-detail-state">${stateText}</div>
    <div class="research-detail-actions">
      ${canSelect ? '<button class="btn btn-primary" type="button" data-detail-select>设为当前机型</button>' : ''}
      ${canTarget ? `<button class="btn btn-soft" type="button" data-detail-target>${isManualTarget ? '当前研发目标' : '设为研发目标'}</button>` : ''}
      ${canResearch ? `<button class="btn btn-soft" type="button" data-detail-research>${progress >= cost ? '完成研发' : `研发 (${cost} 点)`}</button>` : ''}
    </div>`;
  ui.researchDetail.classList.remove('is-hidden');
}
function closeResearchDetail() {
  if (ui.researchDetail) ui.researchDetail.classList.add('is-hidden');
  researchDetailKey = null;
}
function selectResearchPlane(key) {
  const plane = AIRCRAFTS[key];
  if (!plane || !isPlaneUnlocked(key)) return;
  selectedPlaneKey = key;
  selectedEraKey = plane.era;
  selectedPlaneByEra[plane.era] = key;
  if (appState === 'planeSelect') updatePlaneScreen();
  closeResearchDetail();
  closeResearchScreen();
  showToast('已设为当前机型', `${plane.name} · ${plane.lineLabel}`, '#8ff0c9', 1.8);
  Sound.select();
}
function toggleAllUnlockMode() {
  allPlanesUnlockedMode = !allPlanesUnlockedMode;
  if (!allPlanesUnlockedMode && !isPlaneUnlocked(selectedPlaneKey)) {
    const list = unlockedAircraftForEra(selectedEraKey);
    if (list.length) {
      selectedPlaneKey = list[0].key;
      selectedPlaneByEra[selectedEraKey] = selectedPlaneKey;
    }
  }
  saveResearchState();
  renderResearchScreen();
  if (appState === 'planeSelect') updatePlaneScreen();
  showToast(allPlanesUnlockedMode ? '全解锁模式开启' : '全解锁模式关闭',
    allPlanesUnlockedMode ? '所有飞机可直接选用，科研树仍可查看' : '恢复按科研进度解锁',
    '#8ff0c9', 1.8);
  Sound.select();
}

function renderProfileScreen() {
  if (!ui.profileGrid) return;
  if (ui.profilePoints) ui.profilePoints.textContent = String(Math.round(researchPoints));
  const nations = Object.keys(NATION_STARTERS);
  ui.profileGrid.innerHTML = nations.map(nation => {
    const style = nationStyle(nation);
    const plane = AIRCRAFTS[NATION_STARTERS[nation]];
    if (!plane) return '';
    const cost = researchCost(plane);
    return `<button class="profile-nation" type="button" data-profile-nation="${nation}">
      ${nationEmblemHTML(nation)}
      <strong>${nation}</strong>
      <small>${style.code} · ${style.name}</small>
      <span class="profile-starter">
        <span class="profile-starter-label">初始机</span>
        <span class="profile-starter-icon">${aircraftIconSVG(plane)}</span>
        <b>${plane.name}</b>
        <span>${plane.role} · ${plane.year}</span>
      </span>
      <span class="profile-cost">花费 ${cost} 研发点</span>
    </button>`;
  }).join('');
}
function openProfileScreen() {
  if (!ui.profileScreen) return;
  profileOpen = true;
  renderProfileScreen();
  ui.profileScreen.classList.remove('is-hidden');
}
function closeProfileScreen() {
  profileOpen = false;
  if (ui.profileScreen) ui.profileScreen.classList.add('is-hidden');
}
function chooseProfileNation(nation) {
  const key = NATION_STARTERS[nation];
  const plane = AIRCRAFTS[key];
  if (!plane) return;
  if (plane.era !== 'ww2') return;
  const cost = researchCost(plane);
  researchPoints -= cost;
  profileNation = nation;
  profileStarterKey = key;
  profileChosen = true;
  profileStorySeen = false;
  saveProfile();
  saveResearchState();
  selectedPlaneKey = key;
  selectedEraKey = plane.era;
  selectedPlaneByEra[plane.era] = key;
  appState = 'menu';
  closeProfileScreen();
  syncScreens(true);
  Sound.select();
  showStoryForProfile();
}
function clearCinematicTimers() {
  for (const timer of cinematicTimers) clearTimeout(timer);
  cinematicTimers = [];
}
function setCinematicScene(index) {
  cinematicScene = index;
  document.querySelectorAll('.cine-scene').forEach((scene, i) => {
    scene.classList.toggle('is-active', i === index);
  });
  document.querySelectorAll('.cine-dots b').forEach((dot, i) => {
    dot.classList.toggle('is-on', i === index);
  });
  if (ui.cineProgressBar) ui.cineProgressBar.style.width = `${((index + 1) / 3) * 100}%`;
  Cinematic3D.setAct(index);
}
const Cinematic3D = (() => {
  let renderer = null, scene = null, camera = null, canvas = null;
  let raf = 0, active = false, act = 0, showStart = 0, actStart = 0;
  let officeGroup = null, hangarGroup = null, runwayGroup = null;
  let commander = null, commanderArm = null, hangarPilot = null, hangarLamp = null;
  let hangarPlaneSlot = null, runwayPlaneSlot = null, runwayPlane = null;
  let currentPlaneKey = null;
  const props = [];
  const matCache = new Map();

  function material(color) {
    const key = String(color);
    if (!matCache.has(key)) matCache.set(key, new THREE.MeshLambertMaterial({ color, flatShading: true }));
    return matCache.get(key);
  }
  function basic(color, opacity = 1) {
    return new THREE.MeshBasicMaterial({ color, transparent: opacity < 1, opacity });
  }
  function box(parent, w, h, d, color, x, y, z, ry = 0) {
    const mesh = new THREE.Mesh(new THREE.BoxGeometry(w, h, d), material(color));
    mesh.position.set(x, y, z);
    if (ry) mesh.rotation.y = ry;
    parent.add(mesh);
    return mesh;
  }
  function cyl(parent, rt, rb, h, seg, color, x, y, z, rx = 0, rz = 0) {
    const mesh = new THREE.Mesh(new THREE.CylinderGeometry(rt, rb, h, seg), material(color));
    mesh.position.set(x, y, z);
    if (rx) mesh.rotation.x = rx;
    if (rz) mesh.rotation.z = rz;
    parent.add(mesh);
    return mesh;
  }
  function disc(parent, r, color, x, y, z, rx = 0, rz = 0) {
    const mesh = new THREE.Mesh(new THREE.CylinderGeometry(r, r, .035, 12), material(color));
    mesh.position.set(x, y, z);
    mesh.rotation.x = rx;
    if (rz) mesh.rotation.z = rz;
    parent.add(mesh);
    return mesh;
  }
  function sphere(parent, r, color, x, y, z, sy = 1) {
    const mesh = new THREE.Mesh(new THREE.SphereGeometry(r, 8, 6), material(color));
    mesh.position.set(x, y, z);
    mesh.scale.y = sy;
    parent.add(mesh);
    return mesh;
  }

  function makeCharacter(o) {
    const g = new THREE.Group();
    const uniform = o.uniform || '#3e4a3c';
    const dark = o.dark || '#242d28';
    const skin = o.skin || '#b48766';
    const capColor = o.cap || '#2b352d';
    const accent = o.accent || '#b59b65';
    // legs and boots
    box(g, .16, .58, .18, dark, -.16, .31, 0);
    box(g, .16, .58, .18, dark, .16, .31, 0);
    box(g, .2, .1, .3, '#20221d', -.16, .06, .03);
    box(g, .2, .1, .3, '#20221d', .16, .06, .03);
    // torso and belt
    box(g, .48, .62, .3, uniform, 0, 1.05, 0);
    box(g, .5, .055, .32, '#1d2621', 0, .77, 0);
    box(g, .1, .055, .02, accent, 0, .77, .17);
    // collar and tie
    box(g, .38, .08, .31, '#e0d5be', 0, 1.37, 0);
    if (o.commander) {
      box(g, .1, .3, .02, '#8e443c', 0, 1.18, .17);
      box(g, .12, .04, .02, '#ede0c6', 0, 1.34, .18);
      box(g, .1, .03, .31, accent, -.22, 1.35, 0);
      box(g, .1, .03, .31, accent, .22, 1.35, 0);
    }
    // head and ears
    box(g, .3, .31, .29, skin, 0, 1.57, 0);
    box(g, .045, .08, .06, skin, -.17, 1.58, 0);
    box(g, .045, .08, .06, skin, .17, 1.58, 0);
    // nose, eyes, brows
    box(g, .055, .08, .06, '#a87557', 0, 1.57, .17);
    box(g, .04, .035, .02, '#151816', -.08, 1.62, .16);
    box(g, .04, .035, .02, '#151816', .08, 1.62, .16);
    box(g, .1, .025, .02, '#3b2a20', -.08, 1.68, .16, -.08);
    box(g, .1, .025, .02, '#3b2a20', .08, 1.68, .16, .08);
    // cap
    box(g, .34, .14, .33, capColor, 0, 1.76, 0);
    box(g, .38, .045, .38, capColor, 0, 1.81, 0);
    box(g, .3, .045, .12, '#111715', 0, 1.71, .23);
    box(g, .1, .05, .02, accent, 0, 1.77, .202);
    if (o.commander) {
      box(g, .2, .035, .02, '#5d4a39', 0, 1.52, .175);
    }
    // arms
    const armL = new THREE.Group();
    armL.position.set(-.3, 1.28, 0);
    box(armL, .13, .55, .14, uniform, 0, -.25, 0);
    box(armL, .11, .13, .12, skin, 0, -.56, 0);
    g.add(armL);
    const armR = new THREE.Group();
    armR.position.set(.3, 1.28, 0);
    box(armR, .13, .55, .14, uniform, 0, -.25, 0);
    box(armR, .11, .13, .12, skin, 0, -.56, 0);
    g.add(armR);
    if (o.pilot) {
      // helmet and scarf instead of cap detail
      box(g, .36, .13, .35, '#6a553b', 0, 1.74, 0);
      box(g, .31, .09, .1, '#d6c79c', 0, 1.66, .2);
      box(g, .36, .08, .34, '#51432f', 0, 1.38, 0);
      box(g, .38, .08, .3, '#a85c45', 0, 1.34, .02);
    }
    g.userData.armL = armL;
    g.userData.armR = armR;
    return g;
  }

  function makePlane(plane) {
    const v = (plane && plane.visual) || {};
    const g = new THREE.Group();
    const body = new THREE.Color(v.body || '#89988d').lerp(new THREE.Color('#ded8c4'), .24).getStyle();
    const wing = new THREE.Color(v.wing || '#5e7367').multiplyScalar(.72).getStyle();
    const accent = v.accent || '#c7a24e';
    const dark = v.dark || '#3d4c43';
    const kind = v.kind || 'propFighter';
    const jet = /Jet$/.test(kind) || kind === 'flyingWing';
    const heavy = /propHeavy|heavyJet/.test(kind);
    const span = Math.max(2.3, Math.min(6.8, heavy ? 5.7 : (v.span || 3.8)));
    const len = heavy ? 4.6 : Math.max(3.2, Math.min(5.4, (v.fuselageLength || 7) * .55));
    const r = heavy ? .38 : .3;
    // fuselage sits above the wing so the body reads at a distance
    cyl(g, r * .7, r, len, 8, body, 0, 1.12, 0, Math.PI / 2);
    cyl(g, r * .2, r * .75, .7, 8, body, 0, 1.12, len / 2 + .27, Math.PI / 2);
    cyl(g, r * .7, r * .2, .9, 8, body, 0, 1.12, -len / 2 - .3, Math.PI / 2);
    // wings with dark leading edges, wingtip blocks and roundels
    const wingThick = heavy ? .12 : .08;
    const chord = heavy ? 1.25 : .9;
    box(g, span, wingThick, chord, wing, 0, .72, .12);
    box(g, span * 1.015, .035, .06, dark, 0, .78, .12 - chord * .48);
    box(g, span * 1.015, .035, .06, '#1a211d', 0, .78, .12 + chord * .5);
    box(g, .12, .09, chord * 1.05, dark, -span * .49, .78, .12);
    box(g, .12, .09, chord * 1.05, dark, span * .49, .78, .12);
    box(g, .16, .11, .24, accent, -span * .4, .77, .52);
    box(g, .16, .11, .24, accent, span * .4, .77, .52);
    disc(g, .17, accent, -span * .26, .785, .1, Math.PI / 2);
    disc(g, .17, accent, span * .26, .785, .1, Math.PI / 2);
    box(g, .04, .035, chord * .9, '#1a221d', 0, .79, .12);
    if (jet) {
      box(g, span * .55, .07, .55, wing, 0, .8, -1.54);
      if (v.twinTail) {
        box(g, .08, .55, .55, dark, -.26, 1.43, -1.9);
        box(g, .08, .55, .55, dark, .26, 1.43, -1.9);
      } else {
        box(g, .08, .62, .62, dark, 0, 1.44, -1.9);
      }
      if (v.canards) {
        box(g, 1.2, .055, .35, wing, 0, .84, 1.25);
      }
      // engine intakes
      if (v.engines > 1) {
        box(g, .36, .3, .55, dark, -.22, .95, .45);
        box(g, .36, .3, .55, dark, .22, .95, .45);
      }
    } else {
      box(g, span * .46, .055, .5, wing, 0, .86, -1.55);
      box(g, span * .48, .025, .06, '#1a211d', 0, .9, -1.8);
      // tall tail assembly reads clearly from the side
      box(g, .12, .98, .7, dark, 0, 1.63, -1.92);
      box(g, .15, .68, .58, accent, 0, 1.78, -1.9);
      box(g, span * .34, .055, .48, wing, 0, 1.02, -1.82);
      box(g, span * .36, .025, .05, '#1a211d', 0, 1.055, -2.02);
      // engine cowling and propeller
      cyl(g, .34, .3, .32, 8, dark, 0, 1.12, len / 2 + .15, Math.PI / 2);
      const prop = new THREE.Group();
      prop.position.set(0, 1.12, len / 2 + .62);
      cyl(prop, .06, .06, .18, 8, '#131915', 0, 0, 0, Math.PI / 2);
      for (let i = 0; i < 3; i++) {
        const blade = box(prop, .1, 1.2, .05, '#1d241f', 0, .55, 0);
        blade.rotation.z = i * Math.PI * 2 / 3;
      }
      g.add(prop);
      props.push(prop);
    }
    // canopy / cockpit
    box(g, .42, .16, .6, '#344f52', 0, 1.36, .55);
    box(g, .28, .1, .4, '#71908d', 0, 1.46, .55);
    // landing gear
    box(g, .07, .55, .07, '#2b312b', -.7, .55, .1);
    box(g, .07, .55, .07, '#2b312b', .7, .55, .1);
    box(g, .2, .16, .2, '#181d19', -.7, .32, .12);
    box(g, .2, .16, .2, '#181d19', .7, .32, .12);
    // national/unit blocks and side livery
    box(g, .48, .1, .02, accent, 0, 1.16, -1.3);
    box(g, .02, .07, 2.4, accent, r + .01, 1.12, .15);
    disc(g, .14, accent, r + .025, 1.12, .2, 0, Math.PI / 2);
    disc(g, .12, accent, -.7, .79, .1, Math.PI / 2);
    disc(g, .12, accent, .7, .79, .1, Math.PI / 2);
    if (heavy) {
      box(g, .05, .4, .8, dark, 0, 1.55, -1.9);
      box(g, .05, .4, .8, dark, -.8, 1.55, -1.9);
      box(g, .05, .4, .8, dark, .8, 1.55, -1.9);
    }
    g.scale.setScalar(heavy ? 1.15 : 1.0);
    return g;
  }

  function buildOffice() {
    const g = new THREE.Group();
    // room
    box(g, 10, .18, 8, '#3b3429', 0, -.12, 0);
    box(g, 10, 4, .18, '#443d31', 0, 1.9, -4);
    box(g, .18, 4, 8, '#332f26', -5, 1.9, 0);
    box(g, .18, 4, 8, '#332f26', 5, 1.9, 0);
    // window and blinds
    box(g, 3, 1.9, .04, '#8f7e5e', 2.4, 2.25, -3.89);
    for (let i = 0; i < 9; i++) box(g, 2.85, .07, .06, '#5d4c35', 2.4, 1.48 + i * .19, -3.82);
    box(g, .08, 1.9, .07, '#5d4c35', 2.4, 2.25, -3.8);
    // filing cabinet and shelves
    box(g, 1.25, 1.7, .8, '#586052', -4.0, .84, -3.2);
    for (let i = 0; i < 3; i++) box(g, 1.05, .035, .03, '#2c332d', -4.0, .35 + i * .48, -2.77);
    box(g, 2.4, .12, .8, '#4e5143', -2.8, 2.55, -3.55);
    for (let i = 0; i < 6; i++) box(g, .18, .42, .5, i % 2 ? '#6b5a42' : '#4a5a4b', -3.8 + i * .36, 2.82, -3.55);
    // wall emblem
    disc(g, .48, '#7d7158', -3.2, 2.75, -3.85, Math.PI / 2);
    disc(g, .35, '#d3c39f', -3.2, 2.75, -3.8, Math.PI / 2);
    box(g, .16, .48, .035, '#6e4e40', -3.2, 2.75, -3.72, .15);
    box(g, .38, .12, .035, '#6e4e40', -3.2, 2.75, -3.72, -.15);
    // clock
    disc(g, .26, '#b6a583', 3.8, 3.0, -3.8, Math.PI / 2);
    disc(g, .2, '#332f26', 3.8, 3.0, -3.74, Math.PI / 2);
    box(g, .025, .18, .03, '#c7b58f', 3.8, 3.02, -3.7);
    box(g, .13, .025, .03, '#c7b58f', 3.86, 3.08, -3.7, .5);
    // desk
    box(g, 4.3, .15, 1.65, '#6e5538', 0, .94, -.1);
    box(g, 4.0, .58, 1.35, '#4d3e2c', 0, .62, -.1);
    box(g, .15, .95, .15, '#3c3023', -1.85, .44, -.7);
    box(g, .15, .95, .15, '#3c3023', 1.85, .44, -.7);
    box(g, 1.15, .1, .72, '#66563b', 0, 1.03, 1.7);
    box(g, .12, .75, .12, '#4d4535', 0, .55, 2.1);
    // desk clutter
    box(g, 1.0, .035, .65, '#d8cfb8', -.8, 1.03, -.05, -.07);
    box(g, .78, .035, .5, '#e2dbc9', -1.1, 1.06, -.18, .12);
    box(g, .6, .06, .34, '#383c31', 1.3, 1.05, -.2);
    box(g, .3, .16, .18, '#9e8f75', 1.55, 1.1, -.45);
    cyl(g, .06, .05, .14, 8, '#d4c7a7', 1.8, 1.12, .3);
    sphere(g, .08, '#b9a77f', 1.8, 1.2, .3, .7);
    box(g, .32, .18, .22, '#3e3a2d', -1.65, 1.1, .25);
    box(g, .03, .36, .03, '#af9b70', -1.25, 1.2, .1, .4);
    cyl(g, .15, .18, .22, 8, '#b8a36e', .35, 1.13, .36);
    box(g, .65, .04, .46, '#394437', .9, 1.05, .3, -.15);
    // lamp
    cyl(g, .16, .2, .06, 8, '#3f463a', .35, 1.05, .36);
    cyl(g, .025, .025, 1.0, 6, '#5f664f', .35, 1.55, .36);
    const lampShade = new THREE.Mesh(new THREE.ConeGeometry(.34, .3, 8, 1, true), material('#b58c57'));
    lampShade.position.set(.35, 2.02, .36);
    lampShade.rotation.x = Math.PI;
    g.add(lampShade);
    const lampGlow = new THREE.Mesh(new THREE.SphereGeometry(.11, 8, 6), basic('#ffdca0'));
    lampGlow.position.set(.35, 1.91, .36);
    g.add(lampGlow);
    const lampLight = new THREE.PointLight('#e9bf7d', .55, 4.5);
    lampLight.position.set(.35, 1.8, .36);
    g.add(lampLight);
    // commander behind desk
    commander = makeCharacter({ uniform:'#3f4a3d', cap:'#252f28', accent:'#b49a65', commander:true });
    commander.position.set(1.1, .08, -1.05);
    g.add(commander);
    commanderArm = commander.userData.armR;
    // pilot from behind in foreground
    const pilot = makeCharacter({ uniform:'#554936', dark:'#29281f', cap:'#4a3c2c', skin:'#a6785a', pilot:true });
    pilot.position.set(-2.7, .08, 2.25);
    pilot.rotation.y = Math.PI;
    pilot.scale.setScalar(1.15);
    g.add(pilot);
    // ceiling lamp
    box(g, .06, .35, .06, '#2d352e', 0, 3.72, 0);
    const ceil = new THREE.Mesh(new THREE.ConeGeometry(.38, .24, 8, 1, true), material('#8b7553'));
    ceil.position.set(0, 3.48, 0); ceil.rotation.x = Math.PI; g.add(ceil);
    const ceilLight = new THREE.PointLight('#b59b74', .35, 6); ceilLight.position.set(0,3.2,0); g.add(ceilLight);
    return g;
  }

  function buildHangar() {
    const g = new THREE.Group();
    box(g, 12, .18, 9, '#353a34', 0, -.12, 0);
    box(g, 12, 4.4, .18, '#454e46', 0, 2.1, -4.3);
    box(g, .18, 4.4, 9, '#303a33', -6, 2.1, 0);
    box(g, .18, 4.4, 9, '#303a33', 6, 2.1, 0);
    // hangar door
    box(g, 8.4, 3.5, .1, '#3f4841', 0, 1.75, -4.2);
    for (let i = 0; i < 9; i++) box(g, .05, 3.35, .06, '#232a25', -4.0 + i, 1.75, -4.12);
    box(g, 7, .08, .08, '#7c866f', 0, 3.38, -4.05);
    // roof trusses
    for (let i = -1; i <= 1; i++) {
      box(g, 12, .18, .18, '#38423a', 0, 4.15, i * 2.5);
      box(g, .06, .7, .06, '#303a32', -5.3, 3.8, i * 2.5);
      box(g, .06, .7, .06, '#303a32', 5.3, 3.8, i * 2.5);
    }
    // wall shelves + clutter
    box(g, 2.8, .1, .7, '#5a5848', -3.9, 2.7, -4.05);
    for (let i = 0; i < 8; i++) box(g, .24, .36, .3, i % 3 ? '#766447' : '#485d4d', -5.1 + i * .32, 2.93, -4.05);
    box(g, 2.2, .1, .65, '#5a5848', 3.8, 2.45, -4.05);
    for (let i = 0; i < 6; i++) box(g, .22, .3, .3, i % 2 ? '#8b6a46' : '#4f6553', 2.9 + i * .3, 2.67, -4.05);
    // hanging lamps
    hangarLamp = new THREE.Group();
    hangarLamp.position.set(0, 0, 0);
    box(hangarLamp, .04, 1.2, .04, '#1d241f', 0, 2.9, 0);
    const shade = new THREE.Mesh(new THREE.ConeGeometry(.42, .28, 8, 1, true), material('#6e735d'));
    shade.position.set(0, 2.26, 0); shade.rotation.x = Math.PI; hangarLamp.add(shade);
    const bulb = new THREE.Mesh(new THREE.SphereGeometry(.12, 8, 6), basic('#ffe2a4'));
    bulb.position.set(0, 2.1, 0); hangarLamp.add(bulb);
    const light = new THREE.PointLight('#e4bd7c', .85, 8); light.position.set(0,2.1,0); hangarLamp.add(light);
    g.add(hangarLamp);
    // plane holder
    hangarPlaneSlot = new THREE.Group();
    hangarPlaneSlot.position.set(.8, .1, -.9);
    hangarPlaneSlot.rotation.y = -.35;
    hangarPlaneSlot.scale.setScalar(.95);
    g.add(hangarPlaneSlot);
    const planeLight = new THREE.PointLight('#e7c48a', 1.0, 7);
    planeLight.position.set(.8, 3.2, -.4);
    g.add(planeLight);
    // shadow and maintenance platform under the aircraft
    const shadow = new THREE.Mesh(new THREE.CircleGeometry(2.2, 16), basic('#141816', .34));
    shadow.rotation.x = -Math.PI / 2;
    shadow.position.set(.7, .015, -.8);
    g.add(shadow);
    box(g, 2.6, .1, 1.0, '#3f453d', .7, .03, -.8);
    box(g, .08, .65, .08, '#72755f', -2.5, .34, -.1);
    box(g, .6, .08, .08, '#72755f', -2.2, .62, -.1);
    // pilot looking at clipboard
    hangarPilot = makeCharacter({ uniform:'#584b3b', dark:'#2d2a21', cap:'#3d3528', skin:'#ac7f5f', pilot:true });
    hangarPilot.position.set(2.85, .05, -2.25);
    hangarPilot.rotation.y = -2.25;
    hangarPilot.scale.setScalar(.92);
    g.add(hangarPilot);
    const helper = makeCharacter({ uniform:'#4e5b49', dark:'#242c25', cap:'#b59a54', skin:'#a97b5b' });
    helper.position.set(-1.35, .05, -2.55);
    helper.rotation.y = .7;
    helper.scale.setScalar(.72);
    g.add(helper);
    // workbench (right rear, behind the aircraft)
    box(g, 2.8, .14, 1.0, '#66553d', -4.55, .92, -3.25);
    box(g, 2.5, .62, .8, '#4b4231', -4.55, .57, -3.25);
    box(g, .16, .9, .16, '#3b3328', -5.65, .45, -3.65);
    box(g, .16, .9, .16, '#3b3328', -3.45, .45, -3.65);
    // tool chest
    box(g, 1.1, .75, .6, '#8d4c3d', -5.15, .4, -2.9);
    for (let i = 0; i < 3; i++) box(g, 1.0, .035, .02, '#3b2d26', -5.15, .27 + i * .22, -2.59);
    box(g, .7, .12, .3, '#1d2420', -4.3, 1.06, -3.3);
    // crates (left wall, behind the walkway)
    for (let i = 0; i < 4; i++) box(g, .78, .7, .78, i % 2 ? '#776044' : '#5e513b', -4.7 + (i % 2) * .86, .24, -3.0 - Math.floor(i / 2) * .82);
    box(g, 1.2, .9, .9, '#6d5b42', -4.65, .43, -2.2);
    box(g, 1.0, .7, .8, '#7b6749', -4.65, 1.25, -2.2);
    // barrels
    for (let i = 0; i < 3; i++) cyl(g, .28, .32, .88, 8, i === 1 ? '#5d694f' : '#8b5d3d', -3.5 + i * .7, .38, 2.7);
    // tires
    for (let i = 0; i < 2; i++) {
      const tire = new THREE.Mesh(new THREE.TorusGeometry(.38, .13, 8, 12), material('#1c211d'));
      tire.rotation.x = Math.PI / 2;
      tire.position.set(-3.1 + i * .8, .16, .7);
      g.add(tire);
    }
    // ladder (left side, leaning against the wall clutter)
    box(g, .08, 2.2, .08, '#8a795b', -3.55, 1.0, -1.7, .1);
    box(g, .08, 2.2, .08, '#8a795b', -2.9, 1.0, -1.7, .1);
    for (let i = 0; i < 5; i++) box(g, .6, .05, .06, '#6f5e45', -3.22, .25 + i * .42, -1.7);
    // leaning spare wing
    box(g, 2.2, .08, .8, '#596c62', 2.4, .6, -.1, .22).rotation.z = -.35;
    // engine on stand
    cyl(g, .34, .4, .8, 8, '#353d38', -1.1, .55, 2.8, .2);
    box(g, .9, .1, .8, '#4e5649', -1.1, .1, 2.8);
    // cables and oil
    for (let i = 0; i < 5; i++) {
      box(g, 1.1, .025, .025, '#171b18', -1 + i * .5, .04, .9 + Math.sin(i) * .4, i * .5);
    }
    for (let i = 0; i < 4; i++) {
      const oil = new THREE.Mesh(new THREE.CircleGeometry(.22 + i * .08, 10), basic('#1b211d', .32));
      oil.rotation.x = -Math.PI / 2;
      oil.position.set(-.6 + i * 1.5, .015, .1 + i * .9);
      g.add(oil);
    }
    // cart
    box(g, .8, .08, .55, '#7b6a4e', -1.9, .5, 1.8);
    cyl(g, .09, .09, .08, 8, '#1c221e', -2.2, .2, 1.8, Math.PI/2);
    cyl(g, .09, .09, .08, 8, '#1c221e', -1.6, .2, 1.8, Math.PI/2);
    return g;
  }

  function buildRunway() {
    const g = new THREE.Group();
    box(g, 16, .18, 22, '#333a35', 0, -.12, 0);
    box(g, 3.8, .06, 20, '#777568', 0, .005, 0);
    for (let i = 0; i < 10; i++) box(g, .22, .025, .8, '#d0c6a7', 0, .04, 9 - i * 2);
    for (let i = 0; i < 9; i++) {
      box(g, .16, .08, .16, '#ead7a5', -2.1, .09, 9 - i * 2.2);
      box(g, .16, .08, .16, '#ead7a5', 2.1, .09, 9 - i * 2.2);
    }
    // warm low sky and horizon haze
    const sky = new THREE.Mesh(new THREE.PlaneGeometry(26, 9), basic('#202b27'));
    sky.position.set(0, 4.3, -12); g.add(sky);
    const horizon = new THREE.Mesh(new THREE.PlaneGeometry(26, 1.6), basic('#876f52'));
    horizon.position.set(0, .7, -11.8); g.add(horizon);
    // distant hangar / tower with lit windows
    box(g, 6.5, 2.8, 1.4, '#202a25', -5.0, 1.3, -9.2);
    for (let i = 0; i < 4; i++) box(g, .34, .2, .04, '#e0b76d', -7.0 + i * .85, 1.65, -8.47);
    box(g, 1.15, 4.6, 1.1, '#1c2521', 4.6, 2.2, -9);
    box(g, 1.55, .2, 1.45, '#141b18', 4.6, 4.5, -9);
    for (let i = 0; i < 2; i++) box(g, .25, .28, .04, '#d8ad69', 4.32 + i * .52, 3.4, -8.42);
    // floodlight poles and fuel drums
    for (let i = 0; i < 2; i++) {
      box(g, .07, 3.4, .07, '#2b332d', 5.7, 1.6, -4.3 + i * 3.2);
      box(g, .5, .12, .18, '#8b7654', 5.5, 3.25, -4.3 + i * 3.2);
      const lamp = new THREE.Mesh(new THREE.SphereGeometry(.14, 8, 6), basic('#ffe0a1'));
      lamp.position.set(5.5, 3.15, -4.3 + i * 3.2); g.add(lamp);
    }
    cyl(g, .3, .34, .78, 8, '#67513c', -5.4, .35, -3.2);
    cyl(g, .3, .34, .78, 8, '#4e5e4d', -4.85, .35, -3.2);
    // little ground crew silhouettes
    const crew1 = makeCharacter({ uniform:'#4d5d4c', dark:'#242b25', cap:'#d0a64f', skin:'#a87858' });
    crew1.position.set(-3.0, .04, 1.0); crew1.scale.setScalar(.62); g.add(crew1);
    const crew2 = makeCharacter({ uniform:'#514b3b', dark:'#28281f', cap:'#d0a64f', skin:'#b08361' });
    crew2.position.set(-2.35, .04, 1.3); crew2.scale.setScalar(.58); crew2.rotation.y = .5; g.add(crew2);
    // scattered gear
    for (let i = 0; i < 5; i++) box(g, .45, .35, .45, i % 2 ? '#5c5543' : '#454e41', -5.3 + i * .7, .17, -1.8 + i * .35);
    runwayPlaneSlot = new THREE.Group();
    runwayPlaneSlot.position.set(0, .58, 3.0);
    runwayPlaneSlot.rotation.y = Math.PI;
    runwayPlaneSlot.scale.setScalar(1.18);
    g.add(runwayPlaneSlot);
    return g;
  }

  function ensurePlanes(plane) {
    if (!plane || currentPlaneKey === plane.key) return;
    currentPlaneKey = plane.key;
    props.length = 0;
    if (hangarPlaneSlot) {
      while (hangarPlaneSlot.children.length) hangarPlaneSlot.remove(hangarPlaneSlot.children[0]);
      hangarPlaneSlot.add(makePlane(plane));
    }
    if (runwayPlaneSlot) {
      while (runwayPlaneSlot.children.length) runwayPlaneSlot.remove(runwayPlaneSlot.children[0]);
      runwayPlane = makePlane(plane);
      runwayPlaneSlot.add(runwayPlane);
    }
  }

  function init() {
    if (renderer) return true;
    if (typeof THREE === 'undefined' || !ui.cineCanvas) return false;
    canvas = ui.cineCanvas;
    renderer = new THREE.WebGLRenderer({ canvas, antialias: false, alpha: false, powerPreference: 'low-power' });
    renderer.setPixelRatio(1);
    renderer.setSize(384, 216, false);
    renderer.outputEncoding = THREE.sRGBEncoding;
    renderer.toneMapping = THREE.ACESFilmicToneMapping;
    renderer.toneMappingExposure = 1.05;
    scene = new THREE.Scene();
    scene.background = new THREE.Color('#080d0c');
    scene.fog = new THREE.Fog('#080d0c', 9, 28);
    camera = new THREE.PerspectiveCamera(42, 16 / 9, .1, 60);
    scene.add(new THREE.AmbientLight('#837d6b', .42));
    const key = new THREE.DirectionalLight('#e0bb83', 1.0);
    key.position.set(-3, 6, 3); scene.add(key);
    const fill = new THREE.DirectionalLight('#89a79a', .24);
    fill.position.set(2, 2, 5); scene.add(fill);
    const rim = new THREE.DirectionalLight('#6d8f82', .5);
    rim.position.set(4, 3, -4); scene.add(rim);
    officeGroup = buildOffice(); scene.add(officeGroup);
    hangarGroup = buildHangar(); scene.add(hangarGroup);
    runwayGroup = buildRunway(); scene.add(runwayGroup);
    return true;
  }

  function setAct(n) {
    if (!renderer) return;
    act = n;
    actStart = performance.now();
    if (officeGroup) officeGroup.visible = n === 0;
    if (hangarGroup) hangarGroup.visible = n === 1;
    if (runwayGroup) runwayGroup.visible = n === 2;
    if (n === 2 && runwayPlaneSlot) {
      runwayPlaneSlot.position.set(0, .58, 3.0);
      runwayPlaneSlot.rotation.set(0, Math.PI, 0);
    }
  }

  function animate(now) {
    if (!active) return;
    const t = (now - showStart) / 1000;
    const at = (now - actStart) / 1000;
    const dt = Math.min(.05, (now - (animate.last || now)) / 1000);
    animate.last = now;
    for (const prop of props) prop.rotation.z += dt * (act === 2 ? 18 : 6);
    if (act === 0) {
      camera.position.set(4.2 + Math.sin(t * .6) * .08, 2.15 + Math.sin(t * .4) * .02, 5.5);
      camera.lookAt(0, 1.1, -.6);
      if (commander) {
        commander.position.x = 1.1 + Math.sin(at * 20) * .012;
        commander.rotation.z = Math.sin(at * 13) * .006;
      }
      if (commanderArm) commanderArm.rotation.z = -.85 + Math.sin(at * 7) * .3;
      if (officeGroup) officeGroup.position.x = Math.sin(t * 9) * .002;
    } else if (act === 1) {
      camera.position.set(4.3 - Math.sin(t * .22) * .24, 3.25, 5.75);
      camera.lookAt(.75, .98, -.82);
      if (hangarLamp) hangarLamp.rotation.z = Math.sin(t * 1.4) * .08;
      if (hangarPilot) hangarPilot.rotation.z = Math.sin(t * .8) * .015;
      if (hangarPlaneSlot) hangarPlaneSlot.position.y = .1 + Math.sin(t * .9) * .015;
    } else {
      camera.position.set(3.5 + Math.sin(at * .9) * .08, 2.2 + Math.sin(at * 1.5) * .06, 7.5);
      camera.lookAt(0, 1.25, -2.2);
      if (runwayPlaneSlot) {
        const p = Math.min(1, Math.max(0, at / 2.6));
        runwayPlaneSlot.position.z = 3.0 - p * 8;
        runwayPlaneSlot.position.y = .58 + p * 1.7;
        runwayPlaneSlot.rotation.z = Math.sin(p * 3) * .035;
      }
      camera.position.x += Math.sin(at * 8) * (.015 + Math.min(at, 2) * .012);
    }
    renderer.render(scene, camera);
    raf = requestAnimationFrame(animate);
  }

  function show(plane) {
    if (!init()) return;
    ensurePlanes(plane);
    active = true;
    showStart = performance.now();
    setAct(0);
    raf && cancelAnimationFrame(raf);
    raf = requestAnimationFrame(animate);
  }
  function hide() {
    active = false;
    if (raf) cancelAnimationFrame(raf);
    raf = 0;
  }
  return { show, hide, setAct };
})();

function showStoryForProfile() {
  const plane = AIRCRAFTS[profileStarterKey];
  if (!plane || !ui.storyScreen) return;
  const style = nationStyle(profileNation);
  const debt = Math.round(researchPoints);
  if (ui.cineCountry) ui.cineCountry.textContent = `${profileNation} · ${style.name}`;
  if (ui.cineEmblem) ui.cineEmblem.innerHTML = nationEmblemHTML(profileNation);
  if (ui.cineLine) ui.cineLine.textContent = `你欠司令部 ${Math.abs(debt)} 点研发经费！还不上，就别想再碰新飞机！`;
  if (ui.cineDebt) ui.cineDebt.textContent = String(debt);
  if (ui.cineSigh) ui.cineSigh.textContent = '……唉，先飞吧。';
  if (ui.cineStarterName) ui.cineStarterName.textContent = plane.name;
  if (ui.cineStarterIcon) ui.cineStarterIcon.innerHTML = aircraftIconSVG(plane);
  if (ui.cineLaunchIcon) ui.cineLaunchIcon.innerHTML = aircraftIconSVG(plane);
  storyOpen = true;
  clearCinematicTimers();
  Cinematic3D.show(plane);
  setCinematicScene(0);
  ui.storyScreen.classList.remove('is-hidden');
  cinematicTimers.push(setTimeout(() => setCinematicScene(1), 2600));
  cinematicTimers.push(setTimeout(() => setCinematicScene(2), 6200));
  cinematicTimers.push(setTimeout(() => finishStory(), 8200));
}
function closeStoryScreen() {
  storyOpen = false;
  clearCinematicTimers();
  Cinematic3D.hide();
  if (ui.storyScreen) ui.storyScreen.classList.add('is-hidden');
}
function finishStory() {
  profileStorySeen = true;
  saveProfile();
  closeStoryScreen();
  appState = 'menu';
  syncScreens(true);
  Sound.select();
}
let worldOpen = false;
let resetConfirmOpen = false;
function worldMetaText(world) {
  const data = world && world.data ? world.data : {};
  const bits = [];
  let profile = null;
  try { profile = JSON.parse(data.sortie0ProfileV1 || 'null'); } catch (err) {}
  if (profile && profile.nation) {
    const starterKey = profile.starter || NATION_STARTERS[profile.nation];
    const starter = AIRCRAFTS[starterKey];
    bits.push(profile.nation);
    if (starter) bits.push(`初始机 ${starter.name}`);
    else bits.push('初始机未选择');
  } else {
    bits.push('尚未选择国家');
  }
  let research = null;
  try { research = JSON.parse(data.sortie0ResearchV3 || 'null'); } catch (err) {}
  if (research) {
    bits.push(`研发点 ${Math.round(research.points || 0)}`);
    bits.push(`已解锁 ${Array.isArray(research.unlocked) ? research.unlocked.length : 0} 架`);
  }
  let achievements = [];
  try { achievements = JSON.parse(data.sortie0AchievementsV1 || '[]'); } catch (err) {}
  if (Array.isArray(achievements) && achievements.length) bits.push(`成就 ${achievements.length}`);
  return bits.join(' · ');
}
function formatWorldTime(ts) {
  if (!ts) return '';
  try {
    return new Date(ts).toLocaleString('zh-CN', {
      month:'2-digit', day:'2-digit', hour:'2-digit', minute:'2-digit'
    });
  } catch (err) { return ''; }
}
function renderWorldScreen() {
  if (!ui.worldList) return;
  const worlds = readWorlds();
  const current = localStorage.getItem(WORLD_CURRENT_STORAGE);
  ui.worldList.innerHTML = worlds.map(world => {
    const isCurrent = world.id === current;
    const time = formatWorldTime(world.updatedAt || world.createdAt);
    return `<div class="world-row${isCurrent ? ' is-current' : ''}">
      <div class="world-main">
        <div class="world-name">${world.name || '世界'}${isCurrent ? '<span class="world-current-tag">当前世界</span>' : ''}</div>
        <div class="world-meta">${worldMetaText(world)}</div>
        <div class="world-time">最后保存 ${time}</div>
      </div>
      <button class="btn btn-soft world-switch" type="button" data-world-switch="${world.id}"${isCurrent ? ' disabled' : ''}>${isCurrent ? '当前世界' : '切换世界'}</button>
    </div>`;
  }).join('');
}
function openWorldScreen() {
  if (worldOpen) return;
  saveCurrentWorldSnapshot();
  worldOpen = true;
  renderWorldScreen();
  if (ui.worldScreen) ui.worldScreen.classList.remove('is-hidden');
  Sound.select();
}
function closeWorldScreen() {
  if (!worldOpen) return;
  worldOpen = false;
  if (ui.worldScreen) ui.worldScreen.classList.add('is-hidden');
  Sound.select();
}
function createNewWorld() {
  saveCurrentWorldSnapshot();
  const worlds = readWorlds();
  const usedNames = new Set(worlds.map(w => w.name));
  let n = worlds.length + 1;
  let name = `世界 ${n}`;
  while (usedNames.has(name)) n++, name = `世界 ${n}`;
  const world = newWorldRecord(name, {});
  worlds.push(world);
  writeWorlds(worlds);
  localStorage.setItem(WORLD_CURRENT_STORAGE, world.id);
  applyWorldData({});
  location.reload();
}
function switchWorld(id) {
  const worlds = readWorlds();
  const world = worlds.find(w => w.id === id);
  if (!world) return;
  const current = localStorage.getItem(WORLD_CURRENT_STORAGE);
  if (id === current) { closeWorldScreen(); return; }
  saveCurrentWorldSnapshot();
  localStorage.setItem(WORLD_CURRENT_STORAGE, world.id);
  applyWorldData(world.data || {});
  location.reload();
}
function openResetConfirm() {
  if (resetConfirmOpen) return;
  resetConfirmOpen = true;
  if (ui.resetConfirmScreen) ui.resetConfirmScreen.classList.remove('is-hidden');
  Sound.select();
}
function closeResetConfirm() {
  if (!resetConfirmOpen) return;
  resetConfirmOpen = false;
  if (ui.resetConfirmScreen) ui.resetConfirmScreen.classList.add('is-hidden');
  Sound.select();
}
function resetToOrigin() {
  openResetConfirm();
}
function confirmResetOrigin() {
  try {
    const worlds = readWorlds();
    const current = localStorage.getItem(WORLD_CURRENT_STORAGE);
    const world = worlds.find(w => w.id === current);
    if (world) {
      world.data = {};
      world.updatedAt = Date.now();
      writeWorlds(worlds);
    }
    applyWorldData({});
  } catch (err) {}
  resetConfirmOpen = false;
  location.reload();
}
function unlockAchievement(id, title, detail) {
  if (achievementSet.has(id)) return;
  achievementSet.add(id);
  saveAchievements();
  if (!ui.achievementStack) return;
  const card = document.createElement('div');
  card.className = 'achievement-toast';
  card.innerHTML = `<span class="achievement-seal">✦</span>
    <span class="achievement-copy"><small>ACHIEVEMENT UNLOCKED</small><strong>${title}</strong><span>${detail}</span></span>`;
  ui.achievementStack.appendChild(card);
  setTimeout(() => card.classList.add('is-out'), 4200);
  setTimeout(() => card.remove(), 4600);
  Sound.moduleBreak();
}
function isJetAircraft(plane) {
  const kind = (plane && plane.visual && plane.visual.kind) || '';
  return /Jet$/.test(kind) || kind === 'flyingWing';
}
function checkAircraftAchievements(plane) {
  if (!plane) return;
  if (isJetAircraft(plane)) {
    unlockAchievement('jet-age', '新时代', `第一架喷气机 ${plane.name} 已加入机库`);
  }
  if (getPlaneLoadout(plane).missiles > 0) {
    unlockAchievement('alien-tech', '外星科技？！', `导弹机 ${plane.name} 已解锁`);
  }
  if (plane.nation === '俄罗斯') {
    unlockAchievement('red-giant', '红色的倒塌，涅槃的巨人', `俄罗斯线 ${plane.name} 已解锁`);
  }
}
function initProfileScreen() {
  if (!ui.profileScreen) return;
  renderProfileScreen();
  if (profileChosen) {
    closeProfileScreen();
    if (!profileStorySeen) {
      showStoryForProfile();
    } else {
      closeStoryScreen();
    }
  } else {
    closeStoryScreen();
    openProfileScreen();
  }
}

function openResearchScreen() {
  if (!ui.researchScreen) return;
  if (!profileChosen || storyOpen) return;
  const current = currentAircraft();
  researchNationKey = current.nation || '美国';
  researchOpen = true;
  closeResearchDetail();
  ui.researchScreen.classList.remove('is-hidden');
  renderResearchScreen();
  Sound.select();
}
function closeResearchScreen() {
  researchOpen = false;
  if (ui.researchScreen) ui.researchScreen.classList.add('is-hidden');
}
function unlockResearchPlane(key) {
  const plane = AIRCRAFTS[key];
  if (!plane) return;
  if (isPlaneUnlocked(key)) {
    selectedPlaneKey = key;
    selectedEraKey = plane.era;
    selectedPlaneByEra[plane.era] = key;
    if (appState === 'planeSelect') updatePlaneScreen();
    showToast('已解锁', `${plane.name} 可在机库中选择`, '#8ff0c9', 1.8);
    renderResearchScreen();
    return;
  }
  const status = researchStatus(plane);
  if (status === 'locked') {
    const gate = plane.nation === '中国' ? chinaGatePlane(plane.line) : null;
    const prev = researchPrerequisite(plane);
    const gated = gate && !chinaGateOpen(plane.line);
    const debtLocked = researchPoints < 0 && !allPlanesUnlockedMode;
    const previousYear = previousAvailableYear(plane.year);
    const highestYear = highestOwnedYear();
    const yearLocked = !gated && !debtLocked && previousYear !== null && highestYear < previousYear;
    const lineLocked = !gated && !debtLocked && prev && !isPlaneUnlocked(prev.key);
    const message = debtLocked
      ? `当前研发点 ${Math.round(researchPoints)}，先还清债务`
      : gated
        ? `先研发苏联最后一架${LINE_LABELS[plane.line]}：${gate.name}`
        : lineLocked
          ? `先研发上一架 ${prev.name}`
          : yearLocked
            ? `先拥有一架 ${previousYear} 年的飞机（当前 ${highestYear} 年）`
            : `先研发 ${prev ? prev.name : '上一级'}`;
    showToast(debtLocked ? '研发点债务未清' : gated ? '中国线尚未开放' : lineLocked ? '不能跨机研发' : yearLocked ? '年份不足' : '需要前置机型', message, '#ffcf7b', 2.0);
    Sound.deny();
    return;
  }
  const cost = researchCost(plane);
  if ((researchProgress[key] || 0) >= cost) {
    researchedPlanes.add(key);
    researchProgress[key] = cost;
    checkAircraftAchievements(plane);
    if (manualResearchTargetKey === key) manualResearchTargetKey = null;
    saveResearchState();
    renderResearchScreen();
    showToast('研发完成', `${plane.name} 已加入机库`, '#c8ffb8', 1.8);
    Sound.moduleBreak();
    return;
  }
  if (researchPoints < cost) {
    showToast('研发点不足', `需要 ${cost} 点，当前 ${Math.round(researchPoints)} 点`, '#ff9b82', 2.0);
    Sound.deny();
    return;
  }
  researchPoints -= cost;
  researchedPlanes.add(key);
  checkAircraftAchievements(plane);
  if (manualResearchTargetKey === key) manualResearchTargetKey = null;
  saveResearchState();
  renderResearchScreen();
  if (appState === 'planeSelect') renderModelStrip();
  showToast('研发完成', `${plane.name} 已加入机库`, '#c8ffb8', 1.8);
  Sound.moduleBreak();
}

function mapOptionsForMode(modeKey) {
  return MAP_OPTIONS[modeKey] || MAP_OPTIONS.dogfight;
}

function renderMapTabs() {
  if (!ui.mapTabs) return;
  const modeKey = pendingModeKey || 'dogfight';
  const options = mapOptionsForMode(modeKey);
  if (!options.includes(selectedMapKey)) selectedMapKey = DEFAULT_MAP_BY_MODE[modeKey] || options[0];
  ui.mapTabs.innerHTML = options.map(key => {
    const map = MAP_DEFS[key];
    if (!map) return '';
    const selected = key === selectedMapKey;
    return `<button class="map-tab${selected ? ' is-selected' : ''}" type="button" data-map="${key}"
      aria-pressed="${selected ? 'true' : 'false'}" title="${map.desc}">${map.label}</button>`;
  }).join('');
}

function selectMap(key) {
  if (!MAP_DEFS[key]) return;
  const options = mapOptionsForMode(pendingModeKey || 'dogfight');
  if (!options.includes(key)) return;
  selectedMapKey = key;
  renderMapTabs();
  Sound.select();
}

function openPlaneSelect(modeKey) {
  if (!MODES[modeKey] || !profileChosen || storyOpen) return;
  pendingModeKey = modeKey;
  selectedMapKey = DEFAULT_MAP_BY_MODE[modeKey] || 'ocean';
  if (modeKey === 'bvr') {
    selectedEraKey = 'modern';
    if (!AIRCRAFTS[selectedPlaneKey] || AIRCRAFTS[selectedPlaneKey].era !== 'modern') {
      selectedPlaneKey = (AIRCRAFT_BY_ERA.modern.find(p => p.key === 'f14') || AIRCRAFT_BY_ERA.modern[0] || {}).key || selectedPlaneKey;
    }
  } else {
    if (!unlockedAircraftForEra(selectedEraKey).length) selectedEraKey = 'ww2';
    if (!AIRCRAFTS[selectedPlaneKey] || !isPlaneUnlocked(selectedPlaneKey)) {
      selectedPlaneKey = (unlockedAircraftForEra(selectedEraKey)[0] || {}).key || 'p40';
    }
  }
  const plane = currentAircraft();
  selectedPlaneKey = plane.key;
  selectedEraKey = plane.era;
  selectedPlaneByEra[selectedEraKey] = plane.key;
  appState = 'planeSelect';
  resetMouseFlight();
  initAudioIfNeeded();
  Sound.select();
  syncScreens(true);
  updatePlaneScreen();
}

function closePlaneSelect() {
  pendingModeKey = null;
  appState = 'menu';
  syncScreens(true);
}

function selectEra(key) {
  if (!ERAS[key] || !AIRCRAFT_BY_ERA[key] || !AIRCRAFT_BY_ERA[key].length) return;
  if (pendingModeKey === 'bvr' && key !== 'modern') {
    showToast('超视距模式仅限现代机', '只允许选择现代喷气式战斗机', '#ffcf7b', 1.8);
    Sound.deny();
    return;
  }
  const list = unlockedAircraftForEra(key);
  if (!list.length) {
    showToast('该年代还没有解锁机型', '去科研树研发一架', '#ffcf7b', 1.8);
    Sound.deny();
    return;
  }
  selectedEraKey = key;
  const remembered = selectedPlaneByEra[key];
  selectedPlaneKey = AIRCRAFTS[remembered] && isPlaneUnlocked(remembered)
    ? remembered
    : (list[0] || AIRCRAFT_BY_ERA[key][0]).key;
  Sound.select();
  updatePlaneScreen();
}

function selectPlane(key) {
  const plane = AIRCRAFTS[key];
  if (!plane || !isPlaneUnlocked(key)) return;
  selectedPlaneKey = key;
  selectedEraKey = plane.era;
  selectedPlaneByEra[plane.era] = key;
  Sound.select();
  updatePlaneScreen();
}

function cycleAircraft(direction) {
  const list = unlockedAircraftForEra(selectedEraKey);
  if (!list.length) return;
  let idx = list.findIndex(p => p.key === selectedPlaneKey);
  if (idx < 0) idx = 0;
  const next = list[(idx + direction + list.length) % list.length];
  selectPlane(next.key);
}

function launchSelectedAircraft() {
  if (!pendingModeKey) return;
  const mode = pendingModeKey;
  startGame(mode);
}

function renderModelStrip() {
  if (!ui.modelStrip) return;
  const list = unlockedAircraftForEra(selectedEraKey);
  if (ui.modelCount) ui.modelCount.textContent = `${list.length} 架可选`;
  if (!list.length) {
    ui.modelStrip.innerHTML = '<div class="hangar-empty">该年代还没有解锁机型，去科研树研发</div>';
    return;
  }
  ui.modelStrip.innerHTML = list.map(plane => {
    const selected = plane.key === selectedPlaneKey;
    return `<button class="model-card${selected ? ' is-selected' : ''}" type="button"
      data-plane="${plane.key}" role="option" aria-selected="${selected ? 'true' : 'false'}"
      style="--plane-color:${plane.color}">
      <span class="model-card-top"><span class="model-code">${plane.code}</span><span class="model-tier">T${plane.tier}</span></span>
      <strong>${plane.name}</strong>
      <small>${plane.nation} · ${plane.role}</small>
    </button>`;
  }).join('');
  const selectedCard = ui.modelStrip.querySelector('.model-card.is-selected');
  if (selectedCard) {
    requestAnimationFrame(() => {
      selectedCard.scrollIntoView({ inline: 'nearest', block: 'nearest', behavior: 'smooth' });
    });
  }
}

function updatePlaneScreen() {
  if (!ui.planeScreen) return;
  const plane = currentAircraft();
  const era = ERAS[plane.era] || ERAS.modern;
  const mode = MODES[pendingModeKey] || MODES.dogfight;
  if (ui.planeScreen) {
    ui.planeScreen.style.setProperty('--era-color', plane.color);
    ui.planeScreen.style.setProperty('--era-soft', plane.soft);
  }
  if (ui.planeMissionName) ui.planeMissionName.textContent = mode.name;
  if (ui.planeMissionCodeLabel) ui.planeMissionCodeLabel.textContent = `${mode.code} · ${mode.en}`;
  renderMapTabs();
  if (ui.planeEraLabel) ui.planeEraLabel.textContent = `${plane.nation} · ${plane.role} · ${plane.year}`;
  if (ui.planeNationEmblem) ui.planeNationEmblem.innerHTML = nationEmblemHTML(plane.nation);
  if (ui.planeName) ui.planeName.textContent = plane.name;
  if (ui.planeDesc) ui.planeDesc.textContent = plane.desc;
  if (ui.previewCaption) ui.previewCaption.textContent = `${plane.nation} · ${plane.name}`;
  if (ui.planeThumbMark) {
    ui.planeThumbMark.textContent = `T${plane.tier}`;
    ui.planeThumbMark.setAttribute('title', `战力等级 ${plane.tier} / 10`);
  }
  if (ui.planeMatchInfo) {
    ui.planeMatchInfo.textContent = `AI：同年代 T${plane.tierLow}–T${plane.tierHigh} · 不同型`;
  }
  const statMap = [
    [ui.planeStatSpeed, ui.planeStatSpeedNum, plane.display.speed],
    [ui.planeStatTurn, ui.planeStatTurnNum, plane.display.turn],
    [ui.planeStatGun, ui.planeStatGunNum, plane.display.gun],
    [ui.planeStatArmor, ui.planeStatArmorNum, plane.display.armor]
  ];
  for (const [fill, num, value] of statMap) {
    if (fill) fill.style.width = `${value}%`;
    if (num) num.textContent = String(value);
  }
  const loadout = getPlaneLoadout(plane);
  if (ui.planeGunLabel) ui.planeGunLabel.textContent = loadout.turret ? '自卫炮' : '机炮';
  if (ui.planeGun) ui.planeGun.textContent = pad(plane.cannon, 3);
  let secondLabel = '红外弹', secondValue = loadout.missiles;
  let thirdLabel = '热诱弹', thirdValue = loadout.flares;
  if (loadout.roleClass === 'attack') {
    secondLabel = '火箭'; secondValue = loadout.rockets;
    thirdLabel = '炸弹'; thirdValue = loadout.bombs;
  } else if (loadout.roleClass === 'heavy') {
    secondLabel = '弹舱'; secondValue = loadout.bombs;
    thirdLabel = '精确弹'; thirdValue = loadout.bombs;
  } else if (loadout.roleClass === 'ww2') {
    secondLabel = '炸弹'; secondValue = loadout.bombs;
    thirdLabel = '—'; thirdValue = null;
  }
  if (ui.planeMissilesLabel) ui.planeMissilesLabel.textContent = secondLabel;
  if (ui.planeMissiles) ui.planeMissiles.textContent = secondValue === null ? '—' : pad(secondValue, 2);
  if (ui.planeFlaresLabel) ui.planeFlaresLabel.textContent = thirdLabel;
  if (ui.planeFlares) ui.planeFlares.textContent = thirdValue === null ? '—' : pad(thirdValue, 2);
  document.querySelectorAll('.era-card').forEach(card => {
    const selected = card.getAttribute('data-era') === selectedEraKey;
    card.classList.toggle('is-selected', selected);
    card.setAttribute('aria-pressed', selected ? 'true' : 'false');
    const eraKey = card.getAttribute('data-era');
    const count = (AIRCRAFT_BY_ERA[eraKey] || []).length;
    const line = card.querySelector('p');
    if (line) line.textContent = line.textContent.replace(/·\s*\d+\s*架/, `· ${count} 架`);
  });
  renderModelStrip();
  setPlanePreviewAircraft(plane);
}

function syncScreens(force = false) {
  const resultVisible = appState === 'ended' && !!game && game.endTime >= game.overlayDelay;
  const hudVisible = appState === 'playing' || appState === 'paused' ||
    (appState === 'ended' && !resultVisible);
  const inBattle = appState === 'playing' || appState === 'paused' || appState === 'ended';
  document.body.classList.toggle('in-battle', inBattle);
  if (!inBattle && document.body.classList.contains('battle-immersive')) {
    document.body.classList.remove('battle-immersive');
    if (ui.stageSizeLabel) ui.stageSizeLabel.textContent = '放大战场';
    if (ui.stageSizeToggle) ui.stageSizeToggle.setAttribute('aria-pressed', 'false');
  }
  if (ui.gameStage) ui.gameStage.style.cursor = appState === 'playing' ? 'none' : '';
  if (ui.mobileControls) ui.mobileControls.classList.toggle('is-hidden', !(IS_TOUCH && appState === 'playing'));
  if (ui.stageSizeToggle) ui.stageSizeToggle.setAttribute('aria-pressed', String(document.body.classList.contains('battle-immersive')));
  const key = `${appState}|${resultVisible ? 1 : 0}`;
  if (!force && key === lastScreenKey) return;
  lastScreenKey = key;
  if (ui.menu) ui.menu.classList.toggle('is-hidden', appState !== 'menu');
  if (ui.planeScreen) ui.planeScreen.classList.toggle('is-hidden', appState !== 'planeSelect');
  if (ui.hud) ui.hud.classList.toggle('is-hidden', !hudVisible);
  if (ui.pause) ui.pause.classList.toggle('is-hidden', appState !== 'paused');
  if (ui.result) ui.result.classList.toggle('is-hidden', !resultVisible);
  if (resultVisible) fillResultScreen();
  if (appState === 'planeSelect') updatePlaneScreen();
}

function fillResultScreen() {
  if (!game) return;
  const won = game.outcome === 'win';
  const modeIndex = MODE_ORDER.indexOf(game.mode) + 1;
  if (ui.resultTitle) ui.resultTitle.textContent = won ? '任务完成' : '任务失败';
  if (ui.resultSub) {
    const plane = game.aircraft || currentAircraft();
    const researchText = game.researchEarned
      ? (game.researchDebt != null && game.researchDebt < 0
        ? ` 研发 +${game.researchEarned} · 还债中（余 ${Math.round(game.researchDebt)}）`
        : ` 研发 +${game.researchEarned}${game.researchLineGain ? ` · ${plane.lineLabel || '本线'} +${game.researchLineGain}` : ''}${game.researchTargetName ? ` → ${game.researchTargetName}` : ''}${game.researchAutoUnlocked ? ' · 已解锁' : ''}`)
        + (game.loanBonus ? ` · 贷款补贴 +${game.loanBonus}` : '')
      : '';
    ui.resultSub.textContent = (won
      ? `${game.def.name} · ${plane.name} · 收队返航，飞行记录已归档。`
      : `${game.def.name} · ${plane.name} · 这次没能回来，再检查一次高度、速度与温度。`) + researchText;
  }
  if (ui.resultSeal) {
    ui.resultSeal.textContent = rankForGame();
    ui.resultSeal.classList.toggle('loss', !won);
  }
  if (ui.resultScore) ui.resultScore.textContent = Math.round(game.score).toLocaleString('en-US');
  if (ui.resultKills) ui.resultKills.textContent = `${pad(game.kills, 2)} / ${pad(game.def.total, 2)}`;
  if (ui.resultTime) ui.resultTime.textContent = fmtTime(game.time);
  if (ui.resultAccuracy) ui.resultAccuracy.textContent = `${accuracyPct()}%`;
  if (ui.resultTitle) ui.resultTitle.dataset.mode = String(modeIndex);
}

function setBarWidth(el, pct) {
  if (!el) return;
  el.style.width = `${clamp(pct, 0, 100).toFixed(1)}%`;
}

function drawBvrRadar(c, W, H, p, gameRef) {
  const g = gameRef;
  c.clearRect(0, 0, W, H);
  c.fillStyle = '#06161a';
  c.fillRect(0, 0, W, H);
  const left = 16, right = W - 16, top = 12, bottom = H - 16;
  const bw = right - left, bh = bottom - top;

  // B-scope: horizontal = relative bearing, vertical = range (40 km).
  c.strokeStyle = 'rgba(94,177,176,.2)';
  c.lineWidth = 1;
  for (const km of [10, 20, 30, 40]) {
    const y = bottom - (km / 40) * bh;
    c.beginPath();
    c.moveTo(left, y + .5);
    c.lineTo(right, y + .5);
    c.stroke();
    c.fillStyle = 'rgba(139,196,184,.65)';
    c.font = '600 7px "Cascadia Mono",Consolas,monospace';
    c.textAlign = 'left';
    c.fillText(`${km}K`, left + 3, y - 2);
  }
  for (const deg of [-180, -90, 0, 90, 180]) {
    const x = W / 2 + (deg / 180) * (bw / 2);
    c.beginPath();
    c.moveTo(x + .5, top);
    c.lineTo(x + .5, bottom);
    c.stroke();
    c.fillStyle = 'rgba(117,164,155,.55)';
    c.font = '600 6px "Cascadia Mono",Consolas,monospace';
    c.textAlign = 'center';
    c.fillText(deg === 0 ? '0' : (deg > 0 ? '+' : '') + deg, x, top - 3);
  }

  // Rectangular scan bar sweeping left to right.
  const sweep = (g.time * 0.32) % 1;
  const sx = left + sweep * bw;
  const grad = c.createLinearGradient(sx - 20, 0, sx, 0);
  grad.addColorStop(0, 'rgba(76,186,196,0)');
  grad.addColorStop(1, 'rgba(76,186,196,.18)');
  c.fillStyle = grad;
  c.fillRect(sx - 20, top, 20, bh);
  c.strokeStyle = 'rgba(105,220,226,.72)';
  c.lineWidth = 1;
  c.beginPath();
  c.moveTo(sx + .5, top);
  c.lineTo(sx + .5, bottom);
  c.stroke();

  const point = (x, y) => ({
    x: W / 2 + clamp(wrapAngle(Math.atan2(y - p.y, x - p.x) - (p.heading || 0)) / Math.PI, -1, 1) * (bw / 2),
    y: bottom - clamp(Math.hypot(x - p.x, y - p.y) / 16000, 0, 1) * bh
  });

  const pp = point(p.x, p.y);
  c.fillStyle = '#7ce3c0';
  c.beginPath();
  c.moveTo(pp.x, pp.y - 6);
  c.lineTo(pp.x - 4, pp.y + 3);
  c.lineTo(pp.x + 4, pp.y + 3);
  c.closePath();
  c.fill();

  let contacts = 0;
  for (const e of g.enemies) {
    if (!e || e.dead) continue;
    contacts++;
    const pt = point(e.x, e.y);
    const km = dist(p.x, p.y, e.x, e.y) * 0.0025;
    const locked = g.lockTarget === e;
    c.fillStyle = locked ? '#ff8a72' : '#e05e50';
    c.beginPath();
    c.arc(pt.x, pt.y, locked ? 3.3 : 2.4, 0, TAU);
    c.fill();
    if (locked) {
      c.strokeStyle = 'rgba(255,156,130,.95)';
      c.beginPath();
      c.arc(pt.x, pt.y, 6.5, 0, TAU);
      c.stroke();
    }
    c.fillStyle = locked ? '#ffc4ae' : 'rgba(240,139,126,.85)';
    c.font = '600 7px "Cascadia Mono",Consolas,monospace';
    c.textAlign = 'left';
    c.fillText(`${e.id} ${km.toFixed(1)}K`, pt.x + 6, pt.y - 4);
  }
  for (const m of g.missiles) {
    if (!m || !m.alive || m.side !== 'enemy') continue;
    const pt = point(m.x, m.y);
    if (g.time % 0.5 < 0.28) {
      c.fillStyle = '#e88a7f';
      c.fillRect(pt.x - 1, pt.y - 1, 2, 2);
    }
  }

  c.strokeStyle = 'rgba(104,189,190,.45)';
  c.strokeRect(left + .5, top + .5, bw - 1, bh - 1);
  c.fillStyle = 'rgba(115,211,209,.85)';
  c.font = '700 8px "Cascadia Mono",Consolas,monospace';
  c.textAlign = 'left';
  c.fillText('PULSE DOPPLER', left + 3, H - 4);
  c.textAlign = 'right';
  c.fillStyle = 'rgba(205,239,231,.8)';
  c.fillText(`MSL ${pad(p.missiles || 0, 2)}  FLR ${pad(p.flares || 0, 2)}`, right - 3, H - 4);
  if (ui.radarRangeLabel) ui.radarRangeLabel.textContent = '40 KM · DOPPLER';
  if (ui.radarContacts) ui.radarContacts.textContent = contacts > 0 ? `${contacts} · PULSE` : 'PULSE CLEAR';
}

function drawDomRadar() {
  if (!radarCtx || !game) return;
  const c = radarCtx;
  const W = ui.radarCanvas.width;
  const H = ui.radarCanvas.height;
  if (game.mode === 'bvr') {
    drawBvrRadar(c, W, H, game.player, game);
    return;
  }
  c.clearRect(0, 0, W, H);

  const pad = 8;
  const mapW = W - pad * 2;
  const mapH = Math.round(mapW * WORLD_H / WORLD_W);
  const mapX = pad;
  const mapY = Math.round((H - mapH) / 2);
  const p = game.player;
  if (ui.radarRangeLabel) {
    ui.radarRangeLabel.textContent = game.mode === 'bvr' ? '40 KM · DOPPLER' : '10 KM MAP';
  }
  const mapPoint = (x, y) => ({
    x: mapX + clamp(x / WORLD_W, 0, 1) * mapW,
    y: mapY + clamp(y / WORLD_H, 0, 1) * mapH
  });

  c.save();
  c.beginPath();
  c.rect(mapX, mapY, mapW, mapH);
  c.clip();
  c.fillStyle = 'rgba(232,246,243,.9)';
  c.fillRect(mapX, mapY, mapW, mapH);
  if (game.terrain) {
    c.globalAlpha = 0.72;
    c.drawImage(game.terrain, 0, 0, game.terrain.width, game.terrain.height, mapX, mapY, mapW, mapH);
    c.globalAlpha = 1;
  }
  c.fillStyle = 'rgba(255,253,248,.13)';
  c.fillRect(mapX, mapY, mapW, mapH);

  // Map grid and border: 4 x 3 sectors.
  c.strokeStyle = 'rgba(78,111,113,.13)';
  c.lineWidth = 1;
  for (let i = 1; i < 4; i++) {
    c.beginPath();
    c.moveTo(mapX + mapW * i / 4, mapY);
    c.lineTo(mapX + mapW * i / 4, mapY + mapH);
    c.stroke();
  }
  for (let i = 1; i < 3; i++) {
    c.beginPath();
    c.moveTo(mapX, mapY + mapH * i / 3);
    c.lineTo(mapX + mapW, mapY + mapH * i / 3);
    c.stroke();
  }
  c.restore();

  c.strokeStyle = 'rgba(79,113,114,.36)';
  c.lineWidth = 1.2;
  c.strokeRect(mapX + .5, mapY + .5, mapW - 1, mapH - 1);

  let contacts = 0;
  c.font = '600 9px "Cascadia Mono",Consolas,monospace';
  c.textAlign = 'center';
  for (const e of game.enemies) {
    if (!e || e.dead) continue;
    const pt = mapPoint(e.x, e.y);
    contacts++;
    const locked = game.lockTarget === e;
    c.save();
    c.translate(pt.x, pt.y);
    c.rotate(e.heading || 0);
    c.fillStyle = locked ? 'rgba(221,50,40,.24)' : 'rgba(211,74,62,.18)';
    c.beginPath();
    c.arc(0, 0, locked ? 5.5 : 4.3, 0, TAU);
    c.fill();
    c.fillStyle = locked ? '#f13228' : '#d84f45';
    c.beginPath();
    c.arc(0, 0, locked ? 2.6 : 2.15, 0, TAU);
    c.fill();
    c.fillStyle = locked ? '#a8241d' : '#a53a32';
    c.fillRect(2, -0.7, 4.5, 1.4);
    c.restore();
    if (locked) {
      c.strokeStyle = 'rgba(226,64,52,.95)';
      c.lineWidth = 1;
      c.beginPath();
      c.arc(pt.x, pt.y, 6.5, 0, TAU);
      c.stroke();
    }
    const altDiff = (e.alt || 0) - p.alt;
    if (Math.abs(altDiff) > 200) {
      c.fillStyle = altDiff > 0 ? '#b68158' : '#6d9ca2';
      c.font = '700 9px "Cascadia Mono",Consolas,monospace';
      c.fillText(altDiff > 0 ? '↑' : '↓', pt.x + 7, pt.y - 4);
    }
    if (locked) {
      const km = (dist(p.x, p.y, e.x, e.y) * 0.0025).toFixed(1);
      c.fillStyle = 'rgba(77,88,82,.92)';
      c.font = '600 8px "Cascadia Mono",Consolas,monospace';
      c.textAlign = 'left';
      c.fillText(`${km}km`, pt.x + 7, pt.y + 7);
      c.textAlign = 'center';
    }
  }
  for (const gv of game.ground) {
    if (!gv || gv.dead) continue;
    const pt = mapPoint(gv.x, gv.y);
    contacts++;
    c.fillStyle = '#b34b42';
    if (gv.naval) {
      c.fillRect(pt.x - 3.5, pt.y - 1.7, 7, 3.4);
    } else {
      c.fillRect(pt.x - 2.5, pt.y - 2.5, 5, 5);
    }
    c.fillStyle = '#7f2d27';
    c.fillRect(pt.x - 1, pt.y - 1, 2, 2);
  }
  for (const m of game.missiles) {
    if (!m.alive || m.side !== 'enemy') continue;
    const pt = mapPoint(m.x, m.y);
    if (game.time % 0.5 < 0.28) {
      c.fillStyle = '#db7a74';
      c.beginPath();
      c.arc(pt.x, pt.y, 2.3, 0, TAU);
      c.fill();
    }
  }

  const pp = mapPoint(p.x, p.y);
  c.save();
  c.translate(pp.x, pp.y);
  c.rotate(p.heading);
  c.fillStyle = '#365f68';
  c.beginPath();
  c.moveTo(7, 0);
  c.lineTo(-4, -4);
  c.lineTo(-2, 0);
  c.lineTo(-4, 4);
  c.closePath();
  c.fill();
  c.restore();

  if (game.mode === 'bvr') {
    // Doppler pulse scope: range rings and a sweeping pulse line around the
    // aircraft. Contacts are moving aircraft only (no ground clutter here).
    c.save();
    c.beginPath();
    c.rect(mapX, mapY, mapW, mapH);
    c.clip();
    const px = pp.x, py = pp.y;
    c.strokeStyle = 'rgba(72,160,188,.42)';
    c.lineWidth = 0.8;
    for (const frac of [0.22, 0.44, 0.66]) {
      c.beginPath();
      c.arc(px, py, Math.min(mapW, mapH) * frac, 0, TAU);
      c.stroke();
    }
    const sweep = game.time * 2.4;
    c.strokeStyle = 'rgba(86,196,224,.62)';
    c.lineWidth = 1.2;
    c.beginPath();
    c.moveTo(px, py);
    c.lineTo(px + Math.cos(sweep) * mapW, py + Math.sin(sweep) * mapW);
    c.stroke();
    c.fillStyle = 'rgba(82,164,187,.78)';
    c.font = '700 7px "Cascadia Mono",Consolas,monospace';
    c.textAlign = 'left';
    c.fillText('PULSE DOPPLER', mapX + 5, mapY + mapH - 5);
    c.restore();
  }

  c.fillStyle = 'rgba(105,143,148,.72)';
  c.font = '700 9px "Cascadia Mono",Consolas,monospace';
  c.textAlign = 'center';
  c.fillText('N ↑', mapX + 14, mapY + 12);
  c.textAlign = 'right';
  c.fillStyle = 'rgba(105,143,148,.5)';
  c.font = '600 7px "Cascadia Mono",Consolas,monospace';
  c.fillText('WORLD', mapX + mapW - 4, mapY + mapH - 4);
  if (ui.radarContacts) ui.radarContacts.textContent = game.mode === 'bvr'
    ? (contacts > 0 ? `${contacts} · PULSE` : 'PULSE CLEAR')
    : (contacts > 0 ? `${contacts} 个目标` : '空域干净');
}

function moduleDamageColor(mod) {
  if (!mod) return '#f4f2e8';
  const ratio = clamp(mod.hp / Math.max(1, mod.max), 0, 1);
  if (mod.destroyed || ratio <= 0.02) return '#202728';
  if (ratio < 0.45) return '#e46f5f';
  if (ratio < 0.85) return '#efce6f';
  return '#f4f2e8';
}

function drawModuleDiagram() {
  if (!moduleCtx || !game || !game.player || !game.player.modules) return;
  const c = moduleCtx;
  const W = ui.moduleCanvas.width, H = ui.moduleCanvas.height;
  const p = game.player;
  c.clearRect(0, 0, W, H);
  const colors = {};
  for (const key of ['engine','wing','weapons','avionics','tail']) colors[key] = moduleDamageColor(p.modules[key]);
  const outline = '#687b77';
  const poly = (pts, fill) => {
    c.beginPath();
    c.moveTo(pts[0][0], pts[0][1]);
    for (let i = 1; i < pts.length; i++) c.lineTo(pts[i][0], pts[i][1]);
    c.closePath();
    c.fillStyle = fill;
    c.fill();
    c.strokeStyle = outline;
    c.lineWidth = 1;
    c.stroke();
  };
  // Wings.
  poly([[104,48],[28,55],[18,63],[102,67]], colors.wing);
  poly([[116,48],[192,55],[202,63],[118,67]], colors.wing);
  // Tailplane.
  poly([[100,84],[72,92],[66,99],[102,97]], colors.tail);
  poly([[120,84],[148,92],[154,99],[118,97]], colors.tail);
  // Fuselage: avionics nose, engine core.
  poly([[102,8],[118,8],[121,34],[99,34]], colors.avionics);
  poly([[99,34],[121,34],[121,83],[99,83]], colors.engine);
  // Weapon pods on outer wings.
  c.fillStyle = colors.weapons;
  c.strokeStyle = outline;
  c.lineWidth = 1;
  for (const x of [27, 181]) {
    c.beginPath();
    c.roundRect ? c.roundRect(x, 53, 27, 7, 3) : c.rect(x, 53, 27, 7);
    c.fill();
    c.stroke();
  }
  // Labels, contrasting against each module color.
  const label = (text, x, y, color) => {
    c.fillStyle = color === '#202728' ? '#f7f5ea' : '#334541';
    c.font = '600 8px "Cascadia Mono",Consolas,monospace';
    c.textAlign = 'center';
    c.textBaseline = 'middle';
    c.fillText(text, x, y);
  };
  label('电', 110, 21, colors.avionics);
  label('引', 110, 57, colors.engine);
  label('翼', 62, 60, colors.wing);
  label('翼', 158, 60, colors.wing);
  label('火', 40, 57, colors.weapons);
  label('火', 194, 57, colors.weapons);
  label('尾', 86, 92, colors.tail);
  label('尾', 134, 92, colors.tail);
  // Nose marker + module-state summary.
  c.fillStyle = 'rgba(74,104,98,.53)';
  c.beginPath();
  c.moveTo(110, 2); c.lineTo(106, 8); c.lineTo(114, 8); c.closePath(); c.fill();
  const dead = Object.keys(p.modules).filter(k => p.modules[k] && (p.modules[k].destroyed || p.modules[k].hp <= 0)).length;
  const severe = Object.keys(p.modules).filter(k => {
    const m = p.modules[k];
    if (!m || m.destroyed || m.hp <= 0) return false;
    return m.hp / Math.max(1, m.max) < 0.45;
  }).length;
  if (ui.hudModuleState) {
    ui.hudModuleState.textContent = dead > 0 ? `损毁 ×${dead}` : severe > 0 ? `重伤 ×${severe}` : '完好';
    ui.hudModuleState.style.color = dead > 0 ? '#dc7669' : severe > 0 ? '#c58b53' : '#6f827a';
  }
}

function updateDomHud(force = false) {
  if (!game || appState === 'menu') return;
  if (appState === 'ended' && game.endTime >= game.overlayDelay) return;
  const now = performance.now();
  if (!force && now - domHudTimer < 55) return;
  domHudTimer = now;
  const p = game.player;
  const def = game.def;
  const modeIndex = MODE_ORDER.indexOf(game.mode) + 1;
  const active = appState === 'playing' && p.alive;

  const era = game.era || ERAS[selectedEraKey] || ERAS.modern;
  if (ui.hudModeIndex) ui.hudModeIndex.textContent = `MISSION ${pad(modeIndex, 2)} / 06 · ${game.mapLabel || '战区'}`;
  if (ui.hudModeCode) {
    const plane = game.aircraft || currentAircraft();
    ui.hudModeCode.textContent = `${def.code} · ${plane.code} · T${plane.tier}`;
  }
  if (ui.hudObjective) ui.hudObjective.textContent = def.objective;
  if (ui.hudProgressText) {
    ui.hudProgressText.textContent = def.total > 0 ? `进度 ${pad(game.kills, 2)} / ${pad(def.total, 2)}` : '自由巡逻';
  }
  if (ui.hudTime) ui.hudTime.textContent = fmtTime(game.time);
  if (ui.hudScore) ui.hudScore.textContent = `${Math.round(game.score).toLocaleString('en-US')} 分`;
  setBarWidth(ui.hudProgressFill, def.total > 0 ? game.kills / def.total * 100 : 0);

  if (ui.hudSpeed) ui.hudSpeed.textContent = String(Math.round(p.speed));
  if (ui.hudAlt) ui.hudAlt.textContent = Math.round(p.alt).toLocaleString('en-US');
  if (ui.hudAltBig) ui.hudAltBig.textContent = Math.round(p.alt).toLocaleString('en-US');
  if (ui.hudMobileSpeed) ui.hudMobileSpeed.textContent = String(Math.round(p.speed));
  if (ui.hudMobileTemp) ui.hudMobileTemp.textContent = String(Math.round(p.temp));
  if (ui.hudMobileGun) ui.hudMobileGun.textContent = String(Math.max(0, p.cannon));
  if (ui.hudMobileMissile) ui.hudMobileMissile.textContent = pad(p.missiles || 0, 2);
  if (ui.hudMobileFlare) ui.hudMobileFlare.textContent = pad(p.flares || 0, 2);
  if (ui.hudTemp) {
    ui.hudTemp.textContent = String(Math.round(p.temp));
    ui.hudTemp.style.color = p.temp > 102 ? '#c56b5d' : p.temp > 88 ? '#b3864d' : '#344353';
  }
  const tempPct = clamp(p.temp / 115 * 100, 0, 100);
  setBarWidth(ui.hudTempMini, tempPct);
  if (ui.hudTempMini) ui.hudTempMini.style.backgroundColor = p.temp > 102 ? '#d78373' : p.temp > 88 ? '#d8b26e' : '#9bc7bb';
  if (ui.hudThrottle) {
    const throttlePct = Math.round(clamp(p.throttleSpool !== undefined ? p.throttleSpool : (p.throttle ?? 1), 0, 1) * 100);
    ui.hudThrottle.textContent = `${throttlePct}%${p.ab ? ' AB' : ''}`;
  }
  if (ui.hudVs) {
    ui.hudVs.textContent = `${p.vs >= 0 ? '+' : ''}${Math.round(p.vs).toLocaleString('en-US')}`;
  }
  if (ui.hudEngine) ui.hudEngine.textContent = `${Math.round(p.engineHealth)}%`;

  const pot = clamp(p.alt / 40000, 0, 1);
  const kin = clamp(p.speed / 800, 0, 1);
  const energy = clamp(pot * 0.55 + kin * 0.45, 0, 1);
  setBarWidth(ui.hudPotBar, pot * 100);
  setBarWidth(ui.hudKinBar, kin * 100);
  if (ui.hudPotValue) ui.hudPotValue.textContent = `${Math.round(pot * 100)}%`;
  if (ui.hudKinValue) ui.hudKinValue.textContent = `${Math.round(kin * 100)}%`;
  if (ui.hudEnergyTotal) ui.hudEnergyTotal.textContent = `${Math.round(energy * 100)}%`;
  if (ui.hudTrade) ui.hudTrade.textContent = 'W 换高度 · S 换速度';
  if (ui.hudEnergyState) {
    let energyState = '平飞 · 能量平衡';
    if (p.temp > 102) energyState = '过热 · 推力受限';
    else if (p.stall) energyState = '失速 · 需要俯冲';
    else if (p.ab) energyState = '加力 · 温度上升';
    else if (p.vs > 120) energyState = '爬升 · 动能转高度';
    else if (p.vs < -120) energyState = '俯冲 · 高度转动能';
    ui.hudEnergyState.textContent = energyState;
  }

  let gunLabel = '机炮';
  let secondLabel = '红外弹', secondValue = p.missiles;
  let thirdLabel = '热诱弹', thirdValue = p.flares;
  if (p.roleClass === 'heavy') {
    gunLabel = '自卫炮'; secondLabel = '弹舱'; secondValue = p.bombs;
    thirdLabel = '精确弹'; thirdValue = p.bombs;
  } else if (p.roleClass === 'attack') {
    secondLabel = '火箭'; secondValue = p.rockets;
    thirdLabel = '炸弹'; thirdValue = p.bombs;
  } else if (p.roleClass === 'ww2') {
    secondLabel = '炸弹'; secondValue = p.bombs;
    thirdLabel = '—'; thirdValue = null;
  }
  if (ui.hudGunLabel) ui.hudGunLabel.textContent = gunLabel;
  if (ui.hudIrLabel) ui.hudIrLabel.textContent = secondLabel;
  if (ui.hudFlareLabel) ui.hudFlareLabel.textContent = thirdLabel;
  if (ui.hudGun) ui.hudGun.textContent = pad(p.cannon, 3);
  if (ui.hudIr) ui.hudIr.textContent = secondValue === null ? '—' : pad(secondValue, 2);
  if (ui.hudFlare) ui.hudFlare.textContent = thirdValue === null ? '—' : pad(thirdValue, 2);
  [ui.hudGun, ui.hudIr, ui.hudFlare].forEach((el, i) => {
    if (!el) return;
    const value = i === 0 ? p.cannon : i === 1 ? secondValue : thirdValue;
    el.classList.toggle('low', value !== null && value <= 0);
  });
  const hpPct = clamp(p.hp / Math.max(1, p.maxHp) * 100, 0, 100);
  if (ui.hudHpBar) {
    setBarWidth(ui.hudHpBar, hpPct);
    ui.hudHpBar.style.backgroundColor = hpPct < 35 ? '#d77b72' : '#e6a798';
  }
  if (ui.hudHp) ui.hudHp.textContent = `${Math.round(hpPct)}%`;
  if (ui.hudTempBar) {
    setBarWidth(ui.hudTempBar, tempPct);
    ui.hudTempBar.style.backgroundColor = p.temp > 102 ? '#d77b72' : '#e2bd81';
  }
  if (ui.hudTempPct) ui.hudTempPct.textContent = `${Math.round(p.temp)}°`;
  if (ui.hudModules && p.modules) {
    for (const pip of ui.hudModules.querySelectorAll('[data-mod]')) {
      const key = pip.getAttribute('data-mod');
      const mod = p.modules[key];
      if (!mod) continue;
      const ratio = clamp(mod.hp / Math.max(1, mod.max), 0, 1);
      pip.className = 'module-pip' + (mod.destroyed ? ' dead' : ratio < 0.55 ? ' warn' : '');
      pip.title = `${MODULE_DEFS[key].label} ${Math.round(ratio * 100)}%`;
    }
  }
  drawModuleDiagram();

  const lock = game.lockTarget;
  const showLock = !!lock && active && !lock.dead;
  if (ui.hudLock) ui.hudLock.classList.toggle('show', showLock);
  if (ui.hudLockTitle) ui.hudLockTitle.textContent = game.mode === 'bvr'
    ? '多普勒锁定'
    : (p.missileCapable ? '红外锁定' : '目标锁定');
  if (ui.hudLockKey) ui.hudLockKey.classList.toggle('is-hidden', !p.missileCapable);
  document.querySelectorAll('.role-hint-missile').forEach(el => { el.style.display = p.missileCapable ? '' : 'none'; });
  document.querySelectorAll('.role-hint-flare').forEach(el => { el.style.display = p.flareCapable ? '' : 'none'; });
  if (showLock && ui.hudLockInfo) {
    const typeLabel = lock.aircraft ? `${lock.aircraft.name} T${lock.aircraft.tier}` : (DOM_TYPE_LABEL[lock.type] || '目标');
    const km = (dist(p.x, p.y, lock.x, lock.y) * 0.0025).toFixed(1);
    const ad = Math.round((lock.alt - p.alt) / 100) * 100;
    const adArrow = ad > 100 ? ' ↑' : ad < -100 ? ' ↓' : ' •';
    const adLabel = ` · ${adArrow}${Math.abs(ad / 1000).toFixed(1)}K`;
    ui.hudLockInfo.textContent = `${lock.id} ${typeLabel} · ${km} km${adLabel}`;
  }

  if (ui.hudAlert) {
    const incoming = game.missiles.filter(m => m.side === 'enemy' && m.alive).length;
    let warn = null;
    if (active && p.repairActive) {
      warn = { title:`安全维修 ${(p.repairTime || 0).toFixed(1)}s`,
        sub:'操纵锁定 · 正在修复机体、引擎和模块', danger:false };
    } else if (active && p.repairSafe > 0 && playerNeedsRepair(p)) {
      warn = { title:'安全维修准备',
        sub:`净空 ${(REPAIR_SAFE_DELAY - p.repairSafe).toFixed(1)}s 后自动瘫痪维修`,
        danger:false };
    } else if (active && incoming > 0) {
      warn = { title:`导弹逼近 ×${incoming}`,
        sub:p.flareCapable ? `按 ${keyLabel(primaryCode('flares'))} 投放热诱弹 · 急转脱离` : '无热诱弹 · 急转/俯冲脱离',
        danger:true };
    } else if (active && p.alt < 1200) {
      warn = { title:'高度过低', sub:'拉起机头，立刻爬升', danger:true };
    } else if (active && p.temp > 102) {
      warn = { title:'引擎过热', sub:'松开加力，俯冲冷却', danger:false };
    } else if (active && p.speed < 140) {
      warn = { title:'失速', sub:'俯冲换取速度', danger:false };
    }
    const show = !!warn;
    ui.hudAlert.classList.toggle('show', show);
    ui.hudAlert.classList.toggle('danger', !!warn && warn.danger);
    if (warn) {
      if (ui.hudAlertTitle) ui.hudAlertTitle.textContent = warn.title;
      if (ui.hudAlertSub) ui.hudAlertSub.textContent = warn.sub;
    }
  }

  if (ui.hudToast) {
    const toast = game.toast;
    const show = !!toast && active && toast.t < toast.dur - 0.24;
    ui.hudToast.classList.toggle('show', show);
    if (show) {
      if (ui.hudToastTitle) ui.hudToastTitle.textContent = toast.title;
      if (ui.hudToastSub) ui.hudToastSub.textContent = toast.sub;
    }
  }

  drawDomRadar();
}

function bindUiEvents() {
  document.querySelectorAll('[data-mode]').forEach(btn => {
    btn.addEventListener('click', () => {
      const mode = btn.getAttribute('data-mode');
      if (!mode || !MODES[mode] || appState !== 'menu') return;
      openPlaneSelect(mode);
    });
  });
  document.querySelectorAll('.era-card').forEach(card => {
    card.addEventListener('click', () => {
      if (appState !== 'planeSelect') return;
      selectEra(card.getAttribute('data-era'));
    });
  });
  if (ui.mapTabs) {
    ui.mapTabs.addEventListener('click', e => {
      const btn = e.target.closest('[data-map]');
      if (!btn) return;
      selectMap(btn.getAttribute('data-map'));
    });
  }
  if (ui.modelStrip) {
    ui.modelStrip.addEventListener('click', e => {
      const card = e.target.closest('[data-plane]');
      if (!card || appState !== 'planeSelect') return;
      selectPlane(card.getAttribute('data-plane'));
    });
    ui.modelStrip.addEventListener('wheel', e => {
      if (Math.abs(e.deltaY) <= Math.abs(e.deltaX)) return;
      e.preventDefault();
      ui.modelStrip.scrollLeft += e.deltaY;
    }, { passive: false });
  }
  if (ui.planeBack) ui.planeBack.addEventListener('click', closePlaneSelect);
  if (ui.planeLaunch) ui.planeLaunch.addEventListener('click', launchSelectedAircraft);
  initSensitivityControls();
  if (ui.researchToggle) ui.researchToggle.addEventListener('click', openResearchScreen);
  if (ui.menuHangar) ui.menuHangar.addEventListener('click', openResearchScreen);
  if (ui.profileGrid) {
    ui.profileGrid.addEventListener('click', e => {
      const card = e.target.closest('[data-profile-nation]');
      if (card) chooseProfileNation(card.getAttribute('data-profile-nation'));
    });
  }
  if (ui.storySkip) ui.storySkip.addEventListener('click', finishStory);
  if (ui.saveWorldToggle) ui.saveWorldToggle.addEventListener('click', openWorldScreen);
  if (ui.worldNew) ui.worldNew.addEventListener('click', createNewWorld);
  if (ui.worldClose) ui.worldClose.addEventListener('click', closeWorldScreen);
  if (ui.worldCloseX) ui.worldCloseX.addEventListener('click', closeWorldScreen);
  if (ui.worldList) {
    ui.worldList.addEventListener('click', e => {
      const btn = e.target.closest('[data-world-switch]');
      if (!btn || btn.disabled) return;
      switchWorld(btn.getAttribute('data-world-switch'));
    });
  }
  if (ui.worldScreen) {
    ui.worldScreen.addEventListener('click', e => {
      if (e.target === ui.worldScreen) closeWorldScreen();
    });
  }
  if (ui.resetOrigin) ui.resetOrigin.addEventListener('click', resetToOrigin);
  if (ui.resetCancel) ui.resetCancel.addEventListener('click', closeResetConfirm);
  if (ui.resetConfirm) ui.resetConfirm.addEventListener('click', confirmResetOrigin);
  if (ui.resetConfirmScreen) {
    ui.resetConfirmScreen.addEventListener('click', e => {
      if (e.target === ui.resetConfirmScreen) closeResetConfirm();
    });
  }
  if (ui.researchBack) ui.researchBack.addEventListener('click', closeResearchScreen);
  if (ui.researchScreen) {
    ui.researchScreen.addEventListener('click', e => {
      const loanBtn = e.target.closest('[data-loan-amount]');
      if (loanBtn) {
        takeLoan(Number(loanBtn.getAttribute('data-loan-amount')) || 0);
        return;
      }
      const nationBtn = e.target.closest('[data-research-nation]');
      if (nationBtn) {
        researchNationKey = nationBtn.getAttribute('data-research-nation');
        renderResearchScreen();
        Sound.select();
        return;
      }
      const node = e.target.closest('[data-research-plane]');
      if (node) showResearchDetail(node.getAttribute('data-research-plane'));
    });
  }
  if (ui.allUnlockToggle) ui.allUnlockToggle.addEventListener('click', toggleAllUnlockMode);
  if (ui.researchTargetBanner) {
    ui.researchTargetBanner.addEventListener('click', e => {
      if (e.target.closest('[data-clear-target]')) clearManualResearchTarget();
    });
  }
  if (ui.researchDetailClose) ui.researchDetailClose.addEventListener('click', closeResearchDetail);
  if (ui.researchDetailBody) {
    ui.researchDetailBody.addEventListener('click', e => {
      if (e.target.closest('[data-detail-select]') && researchDetailKey) {
        selectResearchPlane(researchDetailKey);
        return;
      }
      if (e.target.closest('[data-detail-target]') && researchDetailKey) {
        setManualResearchTarget(researchDetailKey);
        showResearchDetail(researchDetailKey);
        return;
      }
      if (e.target.closest('[data-detail-research]') && researchDetailKey) {
        unlockResearchPlane(researchDetailKey);
        showResearchDetail(researchDetailKey);
      }
    });
  }
  updateFullscreenUi();
  if (ui.fullscreenToggle) ui.fullscreenToggle.addEventListener('click', toggleFullscreen);
  document.addEventListener('fullscreenchange', () => {
    updateFullscreenUi();
    setTimeout(() => {
      updateFullscreenScale();
      if (Scene3D && typeof Scene3D.resize === 'function') Scene3D.resize();
    }, 60);
  });
  window.addEventListener('resize', () => {
    updateFullscreenUi();
    if (Scene3D && typeof Scene3D.resize === 'function') Scene3D.resize();
  });
  if (ui.tutorialToggle) ui.tutorialToggle.addEventListener('click', openTutorial);
  if (ui.pauseTutorial) ui.pauseTutorial.addEventListener('click', openTutorial);
  if (ui.tutorialClose) ui.tutorialClose.addEventListener('click', closeTutorial);
  if (ui.tutorialCloseX) ui.tutorialCloseX.addEventListener('click', closeTutorial);
  if (ui.keybindToggle) ui.keybindToggle.addEventListener('click', openKeybindScreen);
  if (ui.pauseKeybinds) ui.pauseKeybinds.addEventListener('click', openKeybindScreen);
  if (ui.keybindClose) ui.keybindClose.addEventListener('click', closeKeybindScreen);
  if (ui.keybindReset) ui.keybindReset.addEventListener('click', resetKeybinds);
  window.addEventListener('keydown', onKeybindKeyDown, true);
  if (ui.stageSizeToggle) {
    ui.stageSizeToggle.addEventListener('click', () => {
      if (appState !== 'playing' && appState !== 'paused' && appState !== 'ended') return;
      setBattleImmersive(!document.body.classList.contains('battle-immersive'));
    });
  }
  if (IS_TOUCH) {
    const mobileStick = ui.mobileStick;
    const mobileKnob = ui.mobileKnob;
    const mobileStickState = { pointerId:null };
    const resetMobileStick = () => {
      mouseFlight.x = 0;
      mouseFlight.y = 0;
      mouseFlight.active = true;
      mouseFlight.inStage = true;
      if (mobileKnob) mobileKnob.style.transform = 'translate(0px, 0px)';
    };
    if (mobileStick) {
      const moveStick = e => {
        if (mobileStickState.pointerId !== e.pointerId) return;
        const rect = mobileStick.getBoundingClientRect();
        const cx = rect.left + rect.width / 2;
        const cy = rect.top + rect.height / 2;
        const max = rect.width * 0.34;
        let dx = e.clientX - cx;
        let dy = e.clientY - cy;
        const len = Math.hypot(dx, dy);
        if (len > max) { dx = dx / len * max; dy = dy / len * max; }
        mouseFlight.x = clamp(dx / max, -1, 1);
        mouseFlight.y = clamp(dy / max, -1, 1);
        mouseFlight.active = true;
        mouseFlight.inStage = true;
        if (mobileKnob) mobileKnob.style.transform = `translate(${dx}px, ${dy}px)`;
      };
      mobileStick.addEventListener('pointerdown', e => {
        e.preventDefault();
        e.stopPropagation();
        mobileStickState.pointerId = e.pointerId;
        try { mobileStick.setPointerCapture(e.pointerId); } catch (err) {}
        moveStick(e);
      });
      mobileStick.addEventListener('pointermove', e => {
        e.preventDefault();
        e.stopPropagation();
        moveStick(e);
      });
      const endStick = e => {
        if (mobileStickState.pointerId !== e.pointerId) return;
        mobileStickState.pointerId = null;
        resetMobileStick();
      };
      mobileStick.addEventListener('pointerup', endStick);
      mobileStick.addEventListener('pointercancel', endStick);
    }
    if (ui.mobileControls) {
      for (const btn of ui.mobileControls.querySelectorAll('[data-mobile-tap]')) {
        btn.addEventListener('pointerdown', e => {
          e.preventDefault();
          e.stopPropagation();
          handleAction(btn.getAttribute('data-mobile-tap'));
        });
      }
      for (const btn of ui.mobileControls.querySelectorAll('[data-mobile-hold]')) {
        const action = btn.getAttribute('data-mobile-hold');
        const code = primaryCode(action);
        const release = e => {
          if (e) { e.preventDefault(); e.stopPropagation(); }
          if (code) keys.delete(code);
        };
        btn.addEventListener('pointerdown', e => {
          e.preventDefault();
          e.stopPropagation();
          try { btn.setPointerCapture(e.pointerId); } catch (err) {}
          if (code) keys.add(code);
        });
        btn.addEventListener('pointerup', release);
        btn.addEventListener('pointercancel', release);
      }
    }
  }
  if (ui.gameStage) {
    const stage = ui.gameStage;
    const updateMouseFromEvent = e => {
      const rect = canvas.getBoundingClientRect();
      if (rect.width < 2 || rect.height < 2) return;
      const ux = clamp((e.clientX - rect.left) / rect.width, 0, 1);
      const uy = clamp((e.clientY - rect.top) / rect.height, 0, 1);
      mouseFlight.inStage = true;
      mouseFlight.px = ux * VW;
      mouseFlight.py = uy * VH;
      mouseFlight.x = ux * 2 - 1;
      mouseFlight.y = uy * 2 - 1;
      mouseFlight.active = true;
    };
    stage.addEventListener('pointerenter', () => {
      if (appState !== 'playing') return;
      mouseFlight.inStage = true;
      mouseFlight.active = true;
    });
    stage.addEventListener('pointermove', e => {
      if (appState !== 'playing') return;
      if (game && game.player && game.player.turretActive && mouseFlight.turretPointerId === e.pointerId) {
        const dx = e.clientX - mouseFlight.lastX;
        game.player.turretAngle = wrapAngle(game.player.turretAngle + dx * 0.0044 * mouseSensitivity);
        mouseFlight.lastX = e.clientX;
        mouseFlight.lastY = e.clientY;
        return;
      }
      updateMouseFromEvent(e);
      if (mouseFlight.freeLook) {
        const dx = e.clientX - mouseFlight.lastX;
        const dy = e.clientY - mouseFlight.lastY;
        cameraWorldYaw = wrapAngle(cameraWorldYaw + dx * 0.0034 * mouseSensitivity);
        cameraPitch = clamp(cameraPitch + dy * 0.0025 * mouseSensitivity, -0.45, 0.45);
      }
      mouseFlight.lastX = e.clientX;
      mouseFlight.lastY = e.clientY;
    });
    stage.addEventListener('pointerleave', () => {
      if (appState !== 'playing' || mouseFlight.freeLook) return;
      // Keep the last aim when the pointer crosses the stage border. The
      // window-level tracker below continues updating it over the rest of the page.
      mouseFlight.active = true;
    });
    window.addEventListener('pointermove', e => {
      if (appState !== 'playing' || keybindOpen) return;
      if (mouseFlight.freeLook || (game && game.player && game.player.turretActive)) return;
      if (stage.contains(e.target)) return;
      updateMouseFromEvent(e);
      mouseFlight.lastX = e.clientX;
      mouseFlight.lastY = e.clientY;
    });
    stage.addEventListener('pointerdown', e => {
      if (appState !== 'playing') return;
      initAudioIfNeeded();
      e.preventDefault();
      const code = mouseCodeFromButton(e.button);
      keys.add(code);
      const actions = actionsForCode(code);
      const p = game && game.player;
      if (p && !p.repairActive && actions.includes('cannon') && p.roleClass === 'heavy') {
        if (!p.turretActive) p.turretAngle = wrapAngle(p.heading + Math.PI);
        p.turretActive = true;
        mouseFlight.turretPointerId = e.pointerId;
        mouseFlight.lastX = e.clientX;
        mouseFlight.lastY = e.clientY;
        try { stage.setPointerCapture(e.pointerId); } catch (err) {}
      }
      if (actions.includes('look')) {
        mouseFlight.freeLook = true;
        mouseFlight.active = false;
        mouseFlight.pointerId = e.pointerId;
        mouseFlight.lastX = e.clientX;
        mouseFlight.lastY = e.clientY;
        try { stage.setPointerCapture(e.pointerId); } catch (err) {}
      }
      if (e.button === 2) e.preventDefault();
      for (const action of actions) {
        if (action === 'look') continue;
        if (['cannon', 'secondary', 'bomb', 'missile', 'flares', 'pause', 'mute', 'restart', 'hangar'].includes(action)) {
          triggerBoundAction(action);
        }
      }
    });
    const endPointerAction = e => {
      if (e && e.pointerId !== undefined && mouseFlight.pointerId !== null && e.pointerId !== mouseFlight.pointerId) return;
      if (game && game.player && mouseFlight.turretPointerId !== null &&
          (!e || e.pointerId === undefined || e.pointerId === mouseFlight.turretPointerId)) {
        game.player.turretActive = false;
        try { stage.releasePointerCapture(mouseFlight.turretPointerId); } catch (err) {}
        mouseFlight.turretPointerId = null;
      }
      if (e && e.type === 'pointercancel') {
        MOUSE_CODES.forEach(code => keys.delete(code));
      } else if (e && e.button >= 0) {
        keys.delete(mouseCodeFromButton(e.button));
      } else {
        MOUSE_CODES.forEach(code => keys.delete(code));
      }
      if (!isActionDown('look')) {
        if (mouseFlight.pointerId !== null) {
          try { stage.releasePointerCapture(mouseFlight.pointerId); } catch (err) {}
        }
        mouseFlight.pointerId = null;
        mouseFlight.freeLook = false;
        if (mouseFlight.active === false) mouseFlight.active = true;
        mouseFlight.inStage = true;
      }
    };
    stage.addEventListener('pointerup', endPointerAction);
    stage.addEventListener('pointercancel', endPointerAction);
    window.addEventListener('pointerup', endPointerAction);
    stage.addEventListener('contextmenu', e => e.preventDefault());
    stage.addEventListener('wheel', e => {
      if (keybindOpen || appState !== 'playing' || !game || !game.player) return;
      e.preventDefault();
      const p = game.player;
      if (p.repairActive) return;
      p.throttle = clamp((p.throttle !== undefined ? p.throttle : 1) - Math.sign(e.deltaY) * 0.04, 0, 1);
      p.lastInput = 'throttle';
    }, { passive: false });
    window.addEventListener('mousedown', onKeybindMouseDown, true);
    window.addEventListener('contextmenu', e => { if (keybindOpen) e.preventDefault(); }, true);
    window.addEventListener('pointerdown', e => {
      if (keybindOpen || (e.target instanceof Element && e.target.closest('#keybindScreen'))) return;
      if (appState !== 'paused' && appState !== 'ended') return;
      if (appState === 'ended' && (!game || game.endTime < game.overlayDelay)) return;
      const actions = actionsForCode(mouseCodeFromButton(e.button));
      for (const action of actions) {
        if (action === 'pause' || action === 'restart' || action === 'hangar') triggerBoundAction(action);
      }
    }, true);
  }
  if (ui.soundToggle) {
    ui.soundToggle.addEventListener('click', () => {
      initAudioIfNeeded();
      toggleMute();
    });
  }
  if (ui.pauseResume) ui.pauseResume.addEventListener('click', resumeGame);
  if (ui.pauseRestart) ui.pauseRestart.addEventListener('click', restartGame);
  if (ui.pauseMenu) ui.pauseMenu.addEventListener('click', returnToMenu);
  if (ui.resultRestart) ui.resultRestart.addEventListener('click', restartGame);
  if (ui.resultMenu) ui.resultMenu.addEventListener('click', returnToMenu);
  if (ui.planeScreen) updatePlaneScreen();
  updateSoundButton();
  updateKeyHints();
}

function drawSoftMenuCanvas() {
  const grad = ctx.createLinearGradient(0, 0, 0, VH);
  grad.addColorStop(0, '#e5f1f5');
  grad.addColorStop(0.56, '#f4f0e8');
  grad.addColorStop(1, '#dbeae6');
  ctx.fillStyle = grad;
  ctx.fillRect(0, 0, VW, VH);
  ctx.globalAlpha = 0.5;
  ctx.fillStyle = '#fffdf8';
  for (let i = 0; i < 5; i++) {
    const x = ((i * 137 + menuT * (3 + i)) % (VW + 120)) - 60;
    const y = 56 + i * 31;
    ctx.fillRect(Math.round(x), y, 72 + i * 12, 7);
    ctx.fillRect(Math.round(x + 18), y - 4, 38, 5);
  }
  ctx.globalAlpha = 1;
  ctx.fillStyle = 'rgba(255,253,248,0.5)';
  ctx.beginPath();
  ctx.arc(110, 70, 48, 0, TAU);
  ctx.fill();
}

function draw3DTargetBox(pr, t, locked) {
  const p = game.player;
  const col = locked ? '#f2d596' : t.kind === 'ground'
    ? (t.naval ? '#9dd9dc' : '#ecc18b')
    : (t.kind === 'drone' ? '#efe8c8' : '#efa094');
  const sizeX = locked ? (t.naval ? 27 : (t.kind === 'ground' ? 15 : 15)) : (t.naval ? 22 : (t.kind === 'ground' ? 11 : 9));
  const sizeY = locked ? (t.naval ? 13 : (t.kind === 'ground' ? 9 : 10)) : (t.naval ? 10 : (t.kind === 'ground' ? 7 : 7));
  const sx = Math.round(pr.x);
  const sy = Math.round(pr.y);
  const altDiff = (t.alt || 0) - p.alt;
  const km = (dist(p.x, p.y, t.x, t.y) * 0.0025).toFixed(1);
  const altArrow = altDiff > 120 ? '↑' : altDiff < -120 ? '↓' : '•';
  const altK = (Math.abs(altDiff) / 1000).toFixed(1);
  const drawTargetLabel = (text, top, color) => {
    ctx.save();
    ctx.font = '600 8px "Microsoft YaHei UI","Microsoft YaHei",sans-serif';
    const width = Math.min(VW - 16, ctx.measureText(text).width + 10);
    ctx.fillStyle = 'rgba(255,249,240,0.88)';
    ctx.fillRect(Math.round(sx - width / 2), Math.round(top), Math.round(width), 12);
    ctx.restore();
    cjkText(text, sx, top + 2, 8, color, 'center', '600');
  };
  ctx.fillStyle = col;
  const c = locked ? 6 : 4;
  if (locked) {
    ctx.globalAlpha = 0.34;
    ctx.strokeStyle = col;
    ctx.lineWidth = 1;
    ctx.strokeRect(sx - sizeX - 2.5, sy - sizeY - 2.5, sizeX * 2 + 5, sizeY * 2 + 5);
    ctx.globalAlpha = 1;
  }
  if (t.kind === 'ground') {
    const groundName = t.naval ? `${t.code || 'SHIP'} ${t.id || ''}` : `${t.code || 'AAA'} ${t.id || ''}`;
    drawTargetLabel(`${locked ? 'LOCK ' : ''}${groundName}  ${km}km`, sy + sizeY + 9, locked ? '#755c39' : '#7f705b');
  } else {
    const displayName = (t.aircraft && t.aircraft.name) || t.planeName || t.code || t.id;
    const nameLine = `${locked ? 'LOCK ' : ''}${displayName}  ${km}km`;
    const altLine = `${altArrow} ${altK}K`;
    const above = altDiff >= -120;
    if (above) {
      drawTargetLabel(nameLine, sy - sizeY - 22, locked ? '#6d5739' : '#7d6950');
      drawTargetLabel(altLine, sy - sizeY - 34, altDiff > 120 ? '#a57942' : altDiff < -120 ? '#5f8589' : '#8c836d');
    } else {
      drawTargetLabel(nameLine, sy + sizeY + 10, locked ? '#6d5739' : '#7d6950');
      drawTargetLabel(altLine, sy + sizeY + 22, '#5f8589');
    }
  }
  ctx.fillRect(sx - sizeX - 2, sy - sizeY, c, 1);
  ctx.fillRect(sx - sizeX - 2, sy - sizeY, 1, c);
  ctx.fillRect(sx + sizeX + 1 - c, sy - sizeY, c, 1);
  ctx.fillRect(sx + sizeX + 1, sy - sizeY, 1, c);
  ctx.fillRect(sx - sizeX - 2, sy + sizeY, c, 1);
  ctx.fillRect(sx - sizeX - 2, sy + sizeY + 1 - c, 1, c);
  ctx.fillRect(sx + sizeX + 1 - c, sy + sizeY, c, 1);
  ctx.fillRect(sx + sizeX + 1, sy + sizeY + 1 - c, 1, c);
  if (locked) {
    ctx.fillStyle = '#fff8e7';
    ctx.fillRect(sx, sy - sizeY - 5, 1, 2);
    ctx.fillRect(sx, sy + sizeY + 3, 1, 2);
    ctx.fillRect(sx - sizeX - 5, sy, 2, 1);
    ctx.fillRect(sx + sizeX + 3, sy, 2, 1);
  }
  if (t.hp < t.maxHp) {
    ctx.fillStyle = 'rgba(255,250,242,0.7)';
    ctx.fillRect(sx - 10, sy + sizeY + 2, 20, 2);
    ctx.fillStyle = healthColor(t.hp / t.maxHp * 100);
    ctx.fillRect(sx - 9, sy + sizeY + 2, Math.round(18 * clamp(t.hp / t.maxHp, 0, 1)), 1);
  }
  if (t.kind !== 'ground' && Math.abs(altDiff) > 200) {
    ctx.fillStyle = altDiff > 0
      ? (locked ? '#c5a568' : 'rgba(191,150,92,.85)')
      : (locked ? '#6d9ca2' : 'rgba(100,149,153,.85)');
    ctx.beginPath();
    if (altDiff > 0) {
      ctx.moveTo(sx + sizeX + 5, sy - 2);
      ctx.lineTo(sx + sizeX + 2, sy + 3);
      ctx.lineTo(sx + sizeX + 8, sy + 3);
    } else {
      ctx.moveTo(sx + sizeX + 5, sy + 3);
      ctx.lineTo(sx + sizeX + 2, sy - 2);
      ctx.lineTo(sx + sizeX + 8, sy - 2);
    }
    ctx.closePath();
    ctx.fill();
  }
}

function draw3DOverlay() {
  ctx.imageSmoothingEnabled = false;
  ctx.clearRect(0, 0, VW, VH);
  if (!game || !Scene3D) return;
  const p = game.player;

  if (game.hitFlash > 0.01) {
    ctx.fillStyle = `rgba(230,118,102,${clamp(game.hitFlash * 0.18, 0, 0.18)})`;
    ctx.fillRect(0, 0, VW, VH);
  }

  if (game.bullets.length) {
    ctx.globalCompositeOperation = 'lighter';
    for (const b of game.bullets) {
      const tailX = b.x - (b.vx || 0) * 0.045;
      const tailY = b.y - (b.vy || 0) * 0.045;
      const a = Scene3D.project(tailX, b.alt, tailY);
      const c = Scene3D.project(b.x, b.alt, b.y);
      if (a.behind || c.behind) continue;
      if (!c.onScreen && !a.onScreen) continue;
      const playerShot = b.side === 'player';
      ctx.strokeStyle = playerShot ? 'rgba(255,244,184,0.94)' : 'rgba(255,169,148,0.9)';
      ctx.lineWidth = playerShot ? 2 : 1.5;
      ctx.beginPath();
      ctx.moveTo(a.x, a.y);
      ctx.lineTo(c.x, c.y);
      ctx.stroke();
      if (playerShot) {
        ctx.strokeStyle = 'rgba(255,210,107,0.32)';
        ctx.lineWidth = 4;
        ctx.beginPath();
        ctx.moveTo(a.x, a.y);
        ctx.lineTo(c.x, c.y);
        ctx.stroke();
      }
      ctx.fillStyle = playerShot ? '#fffbea' : '#ffd2c4';
      ctx.fillRect(Math.round(c.x), Math.round(c.y), 2, 2);
    }
    ctx.globalCompositeOperation = 'source-over';
  }

  if (game.hitMarker) {
    const hm = game.hitMarker;
    const pr = Scene3D.project(hm.x, hm.alt, hm.y);
    if (!pr.behind) {
      const alpha = clamp(hm.t / Math.max(0.001, hm.max), 0, 1);
      const hx = Math.round(clamp(pr.x, 12, VW - 12));
      const hy = Math.round(clamp(pr.y, 12, VH - 12));
      const r = 7 + (1 - alpha) * 5;
      ctx.save();
      ctx.globalAlpha = 0.55 + alpha * 0.45;
      ctx.strokeStyle = hm.kill ? '#ffd07b' : '#fff4c8';
      ctx.lineWidth = hm.kill ? 2 : 1.5;
      for (const [sx, sy] of [[-1,-1],[1,-1],[-1,1],[1,1]]) {
        ctx.beginPath();
        ctx.moveTo(hx + sx * 5, hy + sy * 5);
        ctx.lineTo(hx + sx * r, hy + sy * r);
        ctx.stroke();
      }
      ctx.fillStyle = hm.kill ? '#ffd07b' : '#fff8dd';
      ctx.fillRect(hx - 1, hy - 1, 2, 2);
      ctx.restore();
      pxText(hm.kill ? 'KILL' : 'HIT', hx, hy - r - 4, hm.kill ? '#c58a3e' : '#8b7b4c', 1, 'center', 'rgba(255,249,240,0.9)');
    }
  }

  const targets = game.enemies.concat(game.ground.filter(g => !g.dead));
  for (const t of targets) {
    if (!t || t.dead) continue;
    const pr = Scene3D.project(t.x, t.alt || 0, t.y);
    const locked = game.lockTarget === t;
    if (!pr.behind && pr.onScreen) {
      draw3DTargetBox(pr, t, locked);
      continue;
    }
    if (t.kind === 'ground' && !locked) continue;
    let ang;
    if (!pr.behind) {
      ang = Math.atan2(pr.y - VH / 2, pr.x - VW / 2);
    } else {
      const bearing = Math.atan2(t.y - p.y, t.x - p.x);
      const rel = wrapAngle(bearing - cameraWorldYaw);
      ang = Math.atan2(-Math.cos(rel), Math.sin(rel));
    }
    const dx = Math.cos(ang), dy = Math.sin(ang);
    const edgeScale = Math.min(
      (VW / 2 - 24) / Math.max(0.001, Math.abs(dx)),
      (VH / 2 - 26) / Math.max(0.001, Math.abs(dy))
    );
    const safeBottom = VH - 76;
    const sx = Math.round(clamp(VW / 2 + dx * edgeScale, 20, VW - 20));
    const sy = Math.round(clamp(VH / 2 + dy * edgeScale, 34, safeBottom));
    const isAir = t.kind !== 'ground';
    const arrowColor = locked ? '#f2d596' : isAir ? '#ef6a5d' : '#e8a65f';
    ctx.save();
    ctx.translate(sx, sy);
    ctx.rotate(ang + Math.PI / 2);
    ctx.fillStyle = arrowColor;
    ctx.beginPath();
    ctx.moveTo(0, 0);
    ctx.lineTo(locked ? -5 : -4, locked ? 8 : 6);
    ctx.lineTo(locked ? 5 : 4, locked ? 8 : 6);
    ctx.closePath();
    ctx.fill();
    ctx.restore();
    const name = isAir
      ? ((t.aircraft && t.aircraft.name) || t.planeName || t.code || t.id)
      : `${t.code || 'TGT'} ${t.id || ''}`;
    const km = (dist(p.x, p.y, t.x, t.y) * 0.0025).toFixed(1);
    const altDiff = (t.alt || 0) - p.alt;
    const altMark = altDiff > 120 ? '↑' : altDiff < -120 ? '↓' : '•';
    const label = `${name} ${km}km ${altMark}${(Math.abs(altDiff) / 1000).toFixed(1)}K`;
    ctx.save();
    ctx.font = '600 8px "Microsoft YaHei UI","Microsoft YaHei",sans-serif';
    const lw = Math.min(VW - 16, ctx.measureText(label).width + 8);
    const lx = clamp(sx - dx * 16, lw / 2 + 4, VW - lw / 2 - 4);
    const ly = clamp(sy - dy * 15, 10, VH - 82);
    ctx.fillStyle = 'rgba(255,249,240,0.78)';
    ctx.fillRect(Math.round(lx - lw / 2), Math.round(ly - 2), Math.round(lw), 11);
    ctx.restore();
    cjkText(label, lx, ly, 8, locked ? '#6f5a39' : isAir ? '#a84d43' : '#9a6c42', 'center', '600');
  }

  if (p.alive && (!mouseFlight.active || mouseFlight.freeLook)) {
    const ahead = 460;
    const aim = Scene3D.project(
      p.x + Math.cos(p.heading) * ahead,
      p.alt,
      p.y + Math.sin(p.heading) * ahead
    );
    const ax = aim.behind ? VW / 2 : clamp(aim.x, 18, VW - 18);
    const ay = aim.behind ? VH / 2 : clamp(aim.y, 18, VH - 18);
    ctx.fillStyle = 'rgba(255,250,239,0.22)';
    ctx.fillRect(ax - 13, ay, 7, 1);
    ctx.fillRect(ax + 6, ay, 7, 1);
    ctx.fillRect(ax, ay - 13, 1, 7);
    ctx.fillRect(ax, ay + 6, 1, 7);
    ctx.fillStyle = game.lockTarget ? 'rgba(242,209,147,0.92)' : 'rgba(255,251,242,0.8)';
    ctx.fillRect(ax - 3, ay, 2, 1);
    ctx.fillRect(ax + 2, ay, 2, 1);
    ctx.fillRect(ax, ay - 3, 1, 2);
    ctx.fillRect(ax, ay + 2, 1, 2);
    ctx.fillRect(ax - 1, ay - 1, 2, 2);
  }

  if (p.alive && p.hasBombs) {
    const impact = computeBombImpact(p);
    const ip = Scene3D.project(impact.x, 0, impact.y);
    if (!ip.behind) {
      const col = p.bombs > 0 ? 'rgba(255,214,133,0.9)' : 'rgba(160,158,145,0.55)';
      const offEdge = !ip.onScreen || ip.y > VH - 62;
      const ix = Math.round(clamp(ip.x, 18, VW - 18));
      const iy = Math.round(clamp(ip.y, 22, VH - 62));
      ctx.strokeStyle = col;
      ctx.lineWidth = 1;
      ctx.beginPath();
      ctx.arc(ix, iy, 10, 0, TAU);
      ctx.stroke();
      ctx.beginPath();
      ctx.arc(ix, iy, 6, 0, TAU);
      ctx.stroke();
      ctx.fillStyle = col;
      ctx.fillRect(ix - 1, iy - 1, 2, 2);
      ctx.fillRect(ix - 15, iy, 4, 1);
      ctx.fillRect(ix + 11, iy, 4, 1);
      ctx.fillRect(ix, iy - 15, 1, 4);
      ctx.fillRect(ix, iy + 11, 1, 4);
      if (offEdge) {
        ctx.beginPath();
        ctx.moveTo(ix, iy + 13);
        ctx.lineTo(ix - 3, iy + 18);
        ctx.lineTo(ix + 3, iy + 18);
        ctx.closePath();
        ctx.fill();
      }
      pxText(offEdge ? 'CCIP ↓' : 'CCIP', ix, iy + (offEdge ? 22 : 16), '#8d744a', 1, 'center', 'rgba(255,249,240,0.72)');
    }
  }
  for (const b of game.bombs || []) {
    if (!b || !b.alive) continue;
    const pr = Scene3D.project(b.x, b.alt, b.y);
    if (pr.behind || !pr.onScreen) continue;
    ctx.fillStyle = '#5f5a4d';
    ctx.fillRect(Math.round(pr.x) - 1, Math.round(pr.y) - 1, 2, 3);
    ctx.fillStyle = 'rgba(255,206,125,0.6)';
    ctx.fillRect(Math.round(pr.x), Math.round(pr.y) - 3, 1, 2);
  }

  for (const m of game.missiles) {
    if (!m || m.alive === false || m.side !== 'enemy') continue;
    const pr = Scene3D.project(m.x, m.alt, m.y);
    if (pr.behind) continue;
    const blink = (game.time * 3 % 1) > 0.4;
    if (!blink) continue;
    if (pr.onScreen) {
      ctx.fillStyle = '#e28278';
      ctx.fillRect(Math.round(pr.x) - 4, Math.round(pr.y) - 4, 2, 2);
      ctx.fillRect(Math.round(pr.x) + 2, Math.round(pr.y) - 4, 2, 2);
      ctx.fillRect(Math.round(pr.x) - 4, Math.round(pr.y) + 2, 2, 2);
      ctx.fillRect(Math.round(pr.x) + 2, Math.round(pr.y) + 2, 2, 2);
    } else {
      const sx = clamp(Math.round(pr.x), 13, VW - 13);
      const sy = clamp(Math.round(pr.y), 20, VH - 20);
      ctx.fillStyle = '#e28278';
      ctx.fillRect(sx - 3, sy - 1, 6, 2);
      ctx.fillRect(sx - 1, sy - 3, 2, 6);
    }
  }

  if (appState === 'playing' && mouseFlight.inStage && !p.turretActive && !IS_TOUCH) {
    // Movable AIM reticle follows the mouse (original pre-aim-rework UI).
    const free = mouseFlight.freeLook;
    const mx = Math.round(mouseFlight.px);
    const my = Math.round(mouseFlight.py);
    const col = free ? 'rgba(130,221,216,0.95)' : 'rgba(255,236,176,0.98)';
    ctx.strokeStyle = col;
    ctx.fillStyle = col;
    ctx.lineWidth = 1;
    ctx.beginPath();
    ctx.arc(mx, my, free ? 6 : 4, 0, TAU);
    ctx.stroke();
    ctx.fillRect(mx - 11, my, 4, 1);
    ctx.fillRect(mx + 7, my, 4, 1);
    ctx.fillRect(mx, my - 11, 1, 4);
    ctx.fillRect(mx, my + 7, 1, 4);
    ctx.fillRect(mx - 1, my - 1, 2, 2);
    pxText(free ? 'LOOK' : 'MOUSE', mx, my - 18, free ? '#5e8e8b' : '#8e7850', 1, 'center', 'rgba(255,250,240,.78)');

    // Impact marker: it is the guaranteed-hit point. It chases the mouse with
    // a small lag, so it overlaps in normal flight and trails on sharp turns.
    const ix = Math.round(impactFlight.px);
    const iy = Math.round(impactFlight.py);
    ctx.strokeStyle = 'rgba(88,202,215,0.98)';
    ctx.fillStyle = 'rgba(88,202,215,0.98)';
    ctx.lineWidth = 1;
    ctx.beginPath();
    ctx.moveTo(ix, iy - 5);
    ctx.lineTo(ix + 5, iy);
    ctx.lineTo(ix, iy + 5);
    ctx.lineTo(ix - 5, iy);
    ctx.closePath();
    ctx.stroke();
    ctx.fillRect(ix - 10, iy, 4, 1);
    ctx.fillRect(ix + 7, iy, 4, 1);
    ctx.fillRect(ix, iy - 10, 1, 4);
    ctx.fillRect(ix, iy + 7, 1, 4);
    ctx.fillRect(ix - 1, iy - 1, 2, 2);
  }

  if (appState === 'playing' && p.alive && p.turretActive) {
    const tx = VW / 2;
    const ty = VH / 2;
    ctx.strokeStyle = 'rgba(255,236,176,0.98)';
    ctx.fillStyle = 'rgba(255,236,176,0.98)';
    ctx.lineWidth = 1;
    ctx.beginPath();
    ctx.arc(tx, ty, 15, 0, TAU);
    ctx.stroke();
    ctx.beginPath();
    ctx.arc(tx, ty, 4, 0, TAU);
    ctx.stroke();
    ctx.fillRect(tx - 24, ty, 7, 1);
    ctx.fillRect(tx + 17, ty, 7, 1);
    ctx.fillRect(tx, ty - 24, 1, 7);
    ctx.fillRect(tx, ty + 17, 1, 7);
    pxText('TURRET', tx, ty + 22, '#8d744a', 1, 'center', 'rgba(255,249,240,0.8)');
  }
}

function render(dt = 0) {
  ctx.imageSmoothingEnabled = false;
  ctx.clearRect(0, 0, VW, VH);
  if (appState === 'menu') {
    return;
  }
  if (appState === 'planeSelect') {
    if (Scene3D) Scene3D.renderPreview(dt);
    return;
  }
  if (!game || !Scene3D) return;
  if (game.player) {
    Scene3D.setCameraOrbit(wrapAngle(cameraWorldYaw - game.player.heading), cameraPitch, true);
  }
  Scene3D.renderGame(game, dt);
  draw3DOverlay();
}

/* ------------------------------------------------------------------ */
/* Boot / debug                                                        */
/* ------------------------------------------------------------------ */
function debugSnapshot() {
  if (!game) {
    return {
      state:appState, mode:null, era:selectedEraKey, aircraft:selectedPlaneKey,
      menuTime:+menuT.toFixed(2), muted:Sound.muted,
      menuVisible:ui.menu ? !ui.menu.classList.contains('is-hidden') : false,
      hudVisible:ui.hud ? !ui.hud.classList.contains('is-hidden') : false
    };
  }
  const p = game.player;
  return {
    state:appState,
    mode:game.mode,
    world:{ w:WORLD_W, h:WORLD_H, kmW:+(WORLD_W * 0.0025).toFixed(1), kmH:+(WORLD_H * 0.0025).toFixed(1) },
    map:{ key:game.mapKey, label:game.mapLabel, theme:game.def.theme },
    era:game.era ? game.era.key : selectedEraKey,
    aircraft:game.aircraft ? game.aircraft.key : selectedPlaneKey,
    aircraftName:game.aircraft ? game.aircraft.name : '',
    tier:game.aircraft ? game.aircraft.tier : null,
    tierRange:game.aircraft ? [game.aircraft.tierLow, game.aircraft.tierHigh] : null,
    mouse:{ x:+mouseFlight.x.toFixed(2), y:+mouseFlight.y.toFixed(2), active:mouseFlight.active, inStage:mouseFlight.inStage, freeLook:mouseFlight.freeLook,
      px:+mouseFlight.px.toFixed(1), py:+mouseFlight.py.toFixed(1) },
    impact:{ px:+impactFlight.px.toFixed(1), py:+impactFlight.py.toFixed(1), x:+impactFlight.x.toFixed(2), y:+impactFlight.y.toFixed(2) },
    cameraZoom:Scene3D && Scene3D.getCameraZoom ? +Scene3D.getCameraZoom().toFixed(2) : 1,
    zoomHold:Scene3D && Scene3D.getZoomHold ? +Scene3D.getZoomHold().toFixed(2) : 0,
    sensitivity:{ mouse:+mouseSensitivity.toFixed(2), zoom:+zoomSensitivity.toFixed(2) },
    research:{ points:Math.round(researchPoints), unlocked:[...researchedPlanes], starter:profileStarterKey, nation:profileNation, progress:{...researchProgress}, manualTarget:manualResearchTargetKey, allUnlocked:allPlanesUnlockedMode },
    aimHeading:p.aimHeading !== undefined ? +p.aimHeading.toFixed(3) : null,
    cameraWorldYaw:+cameraWorldYaw.toFixed(3),
    audio:{ context:Sound.ac ? Sound.ac.state : 'none', music:!!Sound.musicTimer, muted:Sound.muted },
    time:+game.time.toFixed(2),
    endTime:+game.endTime.toFixed(2),
    outcome:game.outcome,
    muted:Sound.muted,
    kills:game.kills,
    score:game.score,
    spawned:game.spawned,
    player:{
      x:+p.x.toFixed(1), y:+p.y.toFixed(1), alt:+p.alt.toFixed(0),
      speed:+p.speed.toFixed(1), heading:+p.heading.toFixed(3),
      temp:+p.temp.toFixed(1), engineHealth:+p.engineHealth.toFixed(1),
      hp:+p.hp.toFixed(1), cannon:p.cannon, missiles:p.missiles,
      flares:p.flares, bombs:p.bombs, rockets:p.rockets, roleClass:p.roleClass,
      turretActive:!!p.turretActive,
      turretAngle:p.turretAngle !== undefined ? +p.turretAngle.toFixed(3) : null,
      repairActive:!!p.repairActive,
      repairTime:+(p.repairTime || 0).toFixed(2),
      repairSafe:+(p.repairSafe || 0).toFixed(2),
      repairCooldown:+(p.repairCooldown || 0).toFixed(1),
      obstacleCooldown:+(p.obstacleCooldown || 0).toFixed(1),
      enemyLocked:!!p.enemyLocked,
      lastHitModule:p.lastHitModule || null,
      alive:p.alive, ab:p.ab, throttle:+(p.throttle ?? 1).toFixed(2),
      throttleSpool:+(p.throttleSpool ?? p.throttle ?? 1).toFixed(2),
      vs:+p.vs.toFixed(0),
    modules:p.modules ? Object.fromEntries(Object.entries(p.modules).map(([k,m]) => [k, { hp:+m.hp.toFixed(0), max:m.max, destroyed:m.destroyed }])) : null
    },
    counts:{
      enemies:game.enemies.filter(e => !e.dead).length,
      ground:game.ground.filter(e => !e.dead).length,
      bullets:game.bullets.length,
      missiles:game.missiles.length,
      obstacles:(game.obstacles || []).length,
      bombs:(game.bombs || []).length,
      flares:game.flares.length,
      flak:game.flak.length,
      particles:game.particles.length
    },
    stats:{ ...game.stats },
    keys:[...keys],
    lock:game.lockTarget ? {
      id:game.lockTarget.id, type:game.lockTarget.type,
      range:+dist(p.x, p.y, game.lockTarget.x, game.lockTarget.y).toFixed(0)
    } : null,
    entities:game.enemies.filter(e => !e.dead).map(e => ({
      id:e.id, kind:e.kind, type:e.type, x:+e.x.toFixed(0), y:+e.y.toFixed(0),
      alt:+e.alt.toFixed(0), hp:+e.hp.toFixed(0), heading:+e.heading.toFixed(2),
      planeKey:e.planeKey, aircraftName:e.planeName, tier:e.tier,
      eraKey:e.aircraft ? e.aircraft.era : null
    })).concat(game.ground.filter(e => !e.dead).map(e => ({
      id:e.id, kind:e.kind, type:e.type, x:+e.x.toFixed(0), y:+e.y.toFixed(0),
      alt:0, hp:+e.hp.toFixed(0), heading:+e.turretAngle.toFixed(2),
      samCooldown:+(e.samCooldown || 0).toFixed(2), naval:!!e.naval
    }))),
    goal:game.def.total,
    menuVisible:ui.menu ? !ui.menu.classList.contains('is-hidden') : false,
    hudVisible:ui.hud ? !ui.hud.classList.contains('is-hidden') : false,
    pauseVisible:ui.pause ? !ui.pause.classList.contains('is-hidden') : false,
    resultVisible:ui.result ? !ui.result.classList.contains('is-hidden') : false
  };
}
if (DEBUG) {
  window.__AC_DEBUG__ = debugSnapshot;
  window.__AC_DEBUG_MATCH__ = () => AIRCRAFT_DATA.map(plane => {
    const pool = AIRCRAFT_BY_ERA[plane.era].filter(p =>
      p.key !== plane.key && p.tier >= plane.tierLow && p.tier <= plane.tierHigh
    );
    return {
      key:plane.key, tier:plane.tier, tierRange:[plane.tierLow, plane.tierHigh],
      era:plane.era, candidates:pool.map(p => `${p.key}:T${p.tier}`)
    };
  });
  window.__AC_DEBUG_END__ = (outcome = 'win') => {
    if (!game || appState !== 'playing') return false;
    if (outcome === 'win') game.kills = Math.max(game.kills, game.def.total);
    endGame(outcome);
    return true;
  };
  window.__AC_DEBUG_HIT__ = (amount = 18, source = 'cannon') => {
    if (!game || appState !== 'playing') return false;
    damagePlayer(amount, source);
    return true;
  };
  window.__AC_DEBUG_LOS__ = (x1, y1, alt1, x2, y2, alt2) =>
    hasLineOfSight({ x:x1, y:y1, alt:alt1 }, { x:x2, y:y2, alt:alt2 });
  window.__AC_DEBUG_NOSE_SCREEN__ = () => {
    if (!game || !game.player) return null;
    const p = game.player;
    const dist = 260;
    const nx = p.x + Math.cos(p.heading) * dist;
    const ny = p.y + Math.sin(p.heading) * dist;
    const na = p.alt + Math.tan(p.aimPitch || 0) * dist / 0.022;
    const pr = Scene3D.project(nx, na, ny);
    return {
      noseX:+pr.x.toFixed(1), noseY:+pr.y.toFixed(1), behind:!!pr.behind, onScreen:!!pr.onScreen,
      mouseX:+mouseFlight.px.toFixed(1), mouseY:+mouseFlight.py.toFixed(1),
      aimPitch:+(p.aimPitch || 0).toFixed(3), heading:+p.heading.toFixed(3)
    };
  };
  window.__AC_DEBUG_TARGET_SCREEN__ = () => {
    if (!game) return null;
    const t = game.lockTarget || game.ground.find(x => x && !x.dead);
    if (!t) return null;
    const pr = Scene3D.project(t.x, t.alt || 0, t.y);
    return { x:+pr.x.toFixed(1), y:+pr.y.toFixed(1), behind:!!pr.behind, onScreen:!!pr.onScreen, id:t.id };
  };
  window.__AC_DEBUG_OBSTACLES__ = () => game ? game.obstacles.map(o => ({
    type:o.type, x:o.x, y:o.y, radius:o.radius, topAlt:o.topAlt
  })) : [];
  window.__AC_DEBUG_RESEARCH_UNLOCK_ALL__ = () => {
    for (const plane of AIRCRAFT_DATA) researchedPlanes.add(plane.key);
    saveResearchState();
    if (ui.researchPoints) ui.researchPoints.textContent = String(Math.round(researchPoints));
    if (researchOpen) renderResearchScreen();
    if (appState === 'planeSelect') renderModelStrip();
    return [...researchedPlanes].length;
  };
  window.__AC_DEBUG_RESEARCH_ADD__ = (points = 1000) => {
    addResearchPoints(points);
    if (researchOpen) renderResearchScreen();
    return Math.round(researchPoints);
  };
  window.__AC_DEBUG_DIRECTION_HIT__ = (angle = 0, source = 'cannon', altDelta = 0, amount = 12) => {
    if (!game || !game.player) return null;
    const p = game.player;
    const a = p.heading + angle;
    const fromX = p.x + Math.cos(a) * 500;
    const fromY = p.y + Math.sin(a) * 500;
    damagePlayer(amount, source, {
      x:p.x, y:p.y, alt:p.alt,
      fromX, fromY, fromAlt:p.alt + altDelta,
      vx:-Math.cos(a) * 600, vy:-Math.sin(a) * 600
    });
    return {
      key:p.lastHitModule,
      modules:Object.fromEntries(Object.entries(p.modules).map(([k,m]) => [k, +m.hp.toFixed(1)]))
    };
  };
  window.__AC_DEBUG_MISSILES__ = () => game ? game.missiles.filter(m => m.side === 'player').map(m => ({
    id:m.target && m.target.id, age:+(m.age || 0).toFixed(2), evaded:!!m.targetEvaded,
    flared:!!m.flareCountered, decoyed:!!m.decoyed, life:+m.life.toFixed(2)
  })) : [];
  window.__AC_DEBUG_COUNTER__ = (kind = 'flare') => {
    if (!game) return false;
    const m = game.missiles.find(x => x.alive && x.side === 'player');
    if (!m) return false;
    if (kind === 'flare') m.flareCountered = true;
    else if (kind === 'evade') m.targetEvaded = true;
    return true;
  };
  window.__AC_DEBUG_PASSIVE__ = () => {
    if (!game) return false;
    for (const e of game.enemies) {
      e.flares = 0;
      e.reactionCooldown = 999;
    }
    return true;
  };
  window.__AC_DEBUG_AIM_LEAD__ = () => {
    if (!game || !game.lockTarget) return false;
    const p = game.player;
    const t = game.lockTarget;
    const lead = computeGunLead(p, t);
    const leadAngle = Math.atan2(lead.y - p.y, lead.x - p.x);
    cameraWorldYaw = leadAngle;
    mouseFlight.x = 0;
    mouseFlight.px = VW * 0.5;
    p.aimHeading = leadAngle;
    p.heading = leadAngle;
    p.bank = 0;
    p.alt = t.alt || p.alt;
    return true;
  };
  window.__AC_DEBUG_DUEL__ = (altOffset = 0) => {
    if (!game || !game.player) return false;
    const p = game.player;
    const e = game.enemies.find(x => x && !x.dead);
    if (!e) return false;
    p.heading = 0;
    p.aimHeading = 0;
    p.bank = 0;
    cameraWorldYaw = 0;
    mouseFlight.x = 0;
    mouseFlight.px = VW * 0.5;
    e.x = p.x + 300;
    e.y = p.y;
    e.alt = p.alt + (Number(altOffset) || 0);
    e.heading = Math.PI;
    e.speed = 0;
    e.maxHp = Math.max(120, e.maxHp || 100);
    e.hp = e.maxHp;
    e.aiWeapons = false;
    e.evadeTimer = 0;
    game.lockTarget = e;
    game.lockRange = dist(p.x, p.y, e.x, e.y);
    return true;
  };
  window.__AC_DEBUG_BEHIND__ = () => {
    if (!game || !game.player) return false;
    const p = game.player;
    const e = game.enemies.find(x => x && !x.dead);
    if (!e) return false;
    p.heading = 0;
    p.aimHeading = 0;
    cameraWorldYaw = 0;
    e.x = p.x - 620;
    e.y = p.y + 120;
    e.alt = p.alt + 640;
    e.heading = 0;
    e.speed = 0;
    game.lockTarget = null;
    return true;
  };
  window.__AC_DEBUG_OBSTACLE__ = () => {
    if (!game || !game.player || !game.obstacles || !game.obstacles.length) return null;
    const p = game.player;
    const o = game.obstacles.slice().sort((a, b) => b.topAlt - a.topAlt)[0];
    p.x = o.x;
    p.y = o.y;
    p.alt = Math.max(120, o.topAlt - 120);
    p.obstacleCooldown = 0;
    return { type:o.type, alt:p.alt, top:o.topAlt, x:o.x, y:o.y };
  };
  window.__AC_DEBUG_GROUND_DUEL__ = () => {
    if (!game || !game.player) return false;
    const p = game.player;
    const gv = game.ground.find(x => x && !x.dead);
    if (!gv) return false;
    p.heading = 0;
    p.aimHeading = 0;
    p.bank = 0;
    p.alt = 3200;
    cameraWorldYaw = 0;
    mouseFlight.x = 0;
    mouseFlight.px = VW * 0.5;
    gv.x = p.x + 280;
    gv.y = p.y;
    gv.alt = 0;
    gv.vx = 0;
    gv.vy = 0;
    game.lockTarget = gv;
    game.lockRange = dist(p.x, p.y, gv.x, gv.y);
    return true;
  };
  window.__AC_DEBUG_FREEZE__ = () => {
    if (!game) return false;
    for (const e of game.enemies) {
      e.speed = 0;
      e.alt = game.player.alt;
      e.evadeTimer = 0;
      e.flares = 0;
      e.reactionCooldown = 999;
    }
    return true;
  };
  window.__AC_DEBUG_BULLETS__ = () => game ? game.bullets.filter(b => b.side === 'player').map(b => ({
    assisted:!!b.assisted, x:+b.x.toFixed(0), y:+b.y.toFixed(0), alt:+((b.alt || 0)).toFixed(0), life:+b.life.toFixed(2)
  })) : [];
  window.__AC_DEBUG_ORDNANCE__ = () => {
    if (!game) return null;
    const p = game.player;
    const impact = computeBombImpact(p);
    const pr = Scene3D.project(impact.x, 0, impact.y);
    return {
      role:p.roleClass, bombs:p.bombs, rockets:p.rockets,
      hasBombs:p.hasBombs, turretActive:!!p.turretActive,
      ccip:{ x:+impact.x.toFixed(0), y:+impact.y.toFixed(0), sx:+pr.x.toFixed(0), sy:+pr.y.toFixed(0), onScreen:!!pr.onScreen, behind:!!pr.behind },
      liveBombs:(game.bombs || []).map(b => ({ x:+b.x.toFixed(0), y:+b.y.toFixed(0), alt:+b.alt.toFixed(0), alive:b.alive }))
    };
  };
  window.__AC_DEBUG_MODULE__ = (key, ratio = 0.2) => {
    if (!game || !game.player.modules || !game.player.modules[key]) return false;
    const mod = game.player.modules[key];
    mod.hp = clamp(Math.round(mod.max * ratio), 0, mod.max);
    mod.destroyed = mod.hp <= 0;
    return true;
  };
}

function showFatalError(message) {
  if (!ui.fatal) return;
  ui.fatal.classList.remove('is-hidden');
  const detail = document.getElementById('fatalErrorDetail');
  if (detail) detail.textContent = message || 'UNKNOWN ERROR';
}

function frame(now) {
  const raw = (now - lastFrame) / 1000;
  const dt = clamp(raw, 0, 0.05);
  lastFrame = now;
  if (appState === 'menu' || appState === 'planeSelect') {
    menuT += dt;
  } else if (appState === 'playing') {
    updateGame(dt);
  } else if (appState === 'ended') {
    updateEnded(dt);
  }
  syncScreens();
  updateDomHud();
  render(dt);
  updateDebugPanel(dt);
  requestAnimationFrame(frame);
}

try {
  if (typeof THREE === 'undefined') throw new Error('Three.js 未加载');
  if (typeof createMicroAcesScene !== 'function') throw new Error('3D 场景模块未加载');
  Scene3D = createMicroAcesScene({
    canvas: ui.scene3d,
    previewCanvas: ui.planePreview,
    worldWidth: WORLD_W,
    worldHeight: WORLD_H,
    viewWidth: VW,
    viewHeight: VH,
    eras: ERAS
  });
  Scene3D.init();
  Scene3D.setPreviewAircraft(currentAircraft());
} catch (err) {
  console.error('[SORTIE-0] 3D init failed', err);
  Scene3D = null;
  showFatalError(err && err.message ? err.message : '3D 初始化失败');
}

ensureStageSizeToggle();
bindUiEvents();
initProfileScreen();
syncScreens(true);
updateSoundButton();
requestAnimationFrame(frame);
})();
</script>
</body>
</html>






============================================================
第 2 部分：scene3d.js
============================================================
/* SORTIE-0 3D scene.
   A deliberately compact, low-poly arcade renderer built on Three.js.
   This file is inlined into index.html for the final single-file build. */
(function () {
  'use strict';

  window.createMicroAcesScene = function createMicroAcesScene(options) {
    const THREE = window.THREE;
    if (!THREE) throw new Error('Three.js runtime is missing');

    const canvas = options.canvas;
    const previewCanvas = options.previewCanvas;
    let worldWidth = options.worldWidth;
    let worldHeight = options.worldHeight;
    const viewWidth = options.viewWidth || 480;
    const viewHeight = options.viewHeight || 270;
    const eras = options.eras || {};

    const ALT_SCALE = 0.022;
    const TAU = Math.PI * 2;
    const clamp = (v, a, b) => v < a ? a : (v > b ? b : v);
    const lerp = (a, b, t) => a + (b - a) * t;
    const wrapAngle = a => {
      while (a > Math.PI) a -= Math.PI * 2;
      while (a < -Math.PI) a += Math.PI * 2;
      return a;
    };
    const worldX = x => x - worldWidth * 0.5;
    const worldZ = y => y - worldHeight * 0.5;
    const worldY = alt => Math.max(0, alt || 0) * ALT_SCALE;
    const rand = (a = 0, b = 1) => a + Math.random() * (b - a);
    const pick = arr => arr[(Math.random() * arr.length) | 0];
    function mulberry32(seed) {
      let a = seed | 0;
      return function () {
        a = (a + 0x6D2B79F5) | 0;
        let t = Math.imul(a ^ (a >>> 15), 1 | a);
        t = (t + Math.imul(t ^ (t >>> 7), 61 | t)) ^ t;
        return ((t ^ (t >>> 14)) >>> 0) / 4294967296;
      };
    }

    function makeCanvas2D(w, h) {
      const c = document.createElement('canvas');
      c.width = w;
      c.height = h;
      return { c, g: c.getContext('2d') };
    }

    function makeRadialTexture(size, stops) {
      const { c, g } = makeCanvas2D(size, size);
      const grad = g.createRadialGradient(size * 0.5, size * 0.5, 0, size * 0.5, size * 0.5, size * 0.5);
      for (const [at, color] of stops) grad.addColorStop(at, color);
      g.fillStyle = grad;
      g.fillRect(0, 0, size, size);
      const tex = new THREE.CanvasTexture(c);
      return tex;
    }

    function makeCloudTexture() {
      const { c, g } = makeCanvas2D(256, 128);
      const blobs = [
        [72, 75, 58, 0.55], [112, 63, 64, 0.6], [155, 74, 56, 0.5],
        [96, 88, 52, 0.48], [137, 90, 48, 0.42], [188, 85, 35, 0.36],
        [52, 87, 34, 0.35]
      ];
      for (const [x, y, r, a] of blobs) {
        const grad = g.createRadialGradient(x, y, 0, x, y, r);
        grad.addColorStop(0, `rgba(255,255,255,${a})`);
        grad.addColorStop(0.55, `rgba(250,253,250,${a * 0.7})`);
        grad.addColorStop(1, 'rgba(255,255,255,0)');
        g.fillStyle = grad;
        g.fillRect(0, 0, 256, 128);
      }
      const tex = new THREE.CanvasTexture(c);
      return tex;
    }

    function makeSparkTexture() {
      const { c, g } = makeCanvas2D(64, 64);
      const grad = g.createRadialGradient(32, 32, 0, 32, 32, 30);
      grad.addColorStop(0, 'rgba(255,255,244,1)');
      grad.addColorStop(0.2, 'rgba(255,241,177,0.95)');
      grad.addColorStop(0.55, 'rgba(255,182,94,0.52)');
      grad.addColorStop(1, 'rgba(255,150,70,0)');
      g.fillStyle = grad;
      g.fillRect(0, 0, 64, 64);
      g.fillStyle = '#fffbe9';
      g.fillRect(30, 11, 4, 42);
      g.fillRect(11, 30, 42, 4);
      const tex = new THREE.CanvasTexture(c);
      return tex;
    }

    const smokeTexture = makeRadialTexture(64, [
      [0, 'rgba(230,235,228,0.62)'],
      [0.35, 'rgba(214,221,216,0.38)'],
      [0.72, 'rgba(200,211,208,0.12)'],
      [1, 'rgba(200,211,208,0)']
    ]);
    const glowTexture = makeRadialTexture(64, [
      [0, 'rgba(255,255,238,1)'],
      [0.16, 'rgba(255,222,156,0.96)'],
      [0.45, 'rgba(255,157,91,0.46)'],
      [1, 'rgba(255,120,62,0)']
    ]);
    const cloudTexture = makeCloudTexture();
    const sparkTexture = makeSparkTexture();

    const materialCache = new Map();
    function material(color, opts = {}) {
      const key = `${color}|${opts.emissive || ''}|${opts.opacity || 1}|${opts.metalness || 0}|${opts.roughness || 0.62}`;
      if (materialCache.has(key)) return materialCache.get(key);
      const mat = new THREE.MeshStandardMaterial({
        color,
        roughness: opts.roughness !== undefined ? opts.roughness : 0.62,
        metalness: opts.metalness !== undefined ? opts.metalness : 0.12,
        flatShading: true,
        emissive: opts.emissive || '#000000',
        emissiveIntensity: opts.emissiveIntensity || 1,
        transparent: (opts.opacity || 1) < 1,
        opacity: opts.opacity !== undefined ? opts.opacity : 1,
        side: opts.doubleSide ? THREE.DoubleSide : THREE.FrontSide
      });
      mat.userData.shared = true;
      materialCache.set(key, mat);
      return mat;
    }
    function glassMaterial(color, emissive) {
      return new THREE.MeshStandardMaterial({
        color, roughness: 0.18, metalness: 0.35,
        emissive: emissive || '#000000', emissiveIntensity: 0.8,
        flatShading: true
      });
    }

    const ERA_STYLE = {
      ww2: {
        friendBody: '#b9ae8b', friendWing: '#809879', friendAccent: '#4e786c',
        enemyBody: '#b37662', enemyWing: '#7c4b40', enemyAccent: '#5d302a',
        prop: true, sweep: 0.04, chord: 2.35, halfSpan: 3.35, tailSpan: 1.25
      },
      cold: {
        friendBody: '#a9b9b6', friendWing: '#6f8c92', friendAccent: '#426e7d',
        enemyBody: '#a46f65', enemyWing: '#70443e', enemyAccent: '#5d312d',
        prop: false, sweep: 0.63, chord: 2.8, halfSpan: 3.3, tailSpan: 1.1
      },
      modern: {
        friendBody: '#a9bab5', friendWing: '#6d9189', friendAccent: '#42766c',
        enemyBody: '#a96e63', enemyWing: '#71443c', enemyAccent: '#5b302b',
        prop: false, sweep: 0.91, chord: 3.15, halfSpan: 3.25, tailSpan: 1.05
      }
    };

    function styleFor(eraKey) {
      return ERA_STYLE[eraKey] || ERA_STYLE.modern;
    }

    function taperedWingGeometry(sign, rootChord, tipChord, span, sweep, thickness) {
      const h = thickness * 0.5;
      const zIn = sign * 0.28;
      const zOut = sign * (span + 0.28);
      const leRoot = rootChord * 0.5;
      const teRoot = -rootChord * 0.5;
      const leTip = leRoot - sweep;
      const teTip = leTip - tipChord;
      const vertices = new Float32Array([
        leRoot, h, zIn, teRoot, h, zIn, teTip, h, zOut, leTip, h, zOut,
        leRoot, -h, zIn, teRoot, -h, zIn, teTip, -h, zOut, leTip, -h, zOut
      ]);
      const indices = [
        0, 1, 2, 0, 2, 3,
        4, 6, 5, 4, 7, 6,
        0, 4, 5, 0, 5, 1,
        3, 2, 6, 3, 6, 7,
        0, 3, 7, 0, 7, 4,
        1, 5, 6, 1, 6, 2
      ];
      const geo = new THREE.BufferGeometry();
      geo.setAttribute('position', new THREE.BufferAttribute(vertices, 3));
      geo.setIndex(indices);
      geo.computeVertexNormals();
      return geo;
    }

    function boxMesh(w, h, d, color, x, y, z, ry = 0, rz = 0, rx = 0) {
      const geo = new THREE.BoxGeometry(w, h, d);
      const mesh = new THREE.Mesh(geo, material(color));
      mesh.position.set(x, y, z);
      mesh.rotation.set(rx, ry, rz);
      return mesh;
    }

    function cylinderMesh(rt, rb, h, seg, color, x, y, z, rx = 0, ry = 0, rz = 0) {
      const geo = new THREE.CylinderGeometry(rt, rb, h, seg);
      const mesh = new THREE.Mesh(geo, material(color));
      mesh.position.set(x, y, z);
      mesh.rotation.set(rx, ry, rz);
      return mesh;
    }

    /**
     * The same low-poly airframe is used for both sides inside an era.
     * Only livery, markings and small team details differ.
     */
    function createAircraftModelLegacy(eraKey, friendly) {
      const s = styleFor(eraKey);
      const root = new THREE.Group();
      const attitude = new THREE.Group();
      root.add(attitude);
      const model = new THREE.Group();
      attitude.add(model);
      model.scale.setScalar(1.35);

      const bodyColor = friendly ? s.friendBody : s.enemyBody;
      const wingColor = friendly ? s.friendWing : s.enemyWing;
      const accentColor = friendly ? s.friendAccent : s.enemyAccent;
      const dark = friendly ? '#3e4d51' : '#432f2c';
      const accentMat = material(accentColor);
      const bodyMat = material(bodyColor, { metalness: 0.18, roughness: 0.48 });
      const wingMat = material(wingColor, { metalness: 0.12, roughness: 0.58, doubleSide: true });
      const darkMat = material(dark, { metalness: 0.25, roughness: 0.54 });
      const cockpit = glassMaterial(friendly ? '#4a737b' : '#6b3e3b', friendly ? '#7bc4c8' : '#a65f55');

      // Fuselage and tapered nose.
      const fuselage = cylinderMesh(s.prop ? 0.56 : 0.52, 0.72, 6.4, 7, bodyColor, -0.1, 0, 0, 0, 0, -Math.PI / 2);
      fuselage.geometry.rotateZ(0);
      fuselage.material = bodyMat;
      model.add(fuselage);
      const nose = new THREE.Mesh(new THREE.ConeGeometry(s.prop ? 0.56 : 0.52, 1.8, 7), bodyMat);
      nose.position.set(4.12, 0, 0);
      nose.rotation.z = -Math.PI / 2;
      model.add(nose);

      // Main wings: tapered, swept planforms with a real thickness.
      const wingSweep = s.prop ? 0.22 : (eraKey === 'cold' ? 1.1 : 1.62);
      const tipChord = s.prop ? s.chord * 0.58 : (eraKey === 'cold' ? s.chord * 0.36 : s.chord * 0.24);
      for (const side of [-1, 1]) {
        const wing = new THREE.Mesh(
          taperedWingGeometry(side, s.chord, tipChord, s.halfSpan, wingSweep, 0.16),
          wingMat
        );
        wing.position.x = 0.1;
        wing.position.y = -0.04;
        model.add(wing);
        const tipX = s.chord * 0.5 - wingSweep - tipChord * 0.5;
        const tip = boxMesh(0.42, 0.18, 0.5, accentColor, tipX, 0.02, side * (s.halfSpan + 0.2));
        tip.rotation.y = -side * 0.08;
        model.add(tip);
        if (!s.prop) {
          const missile = cylinderMesh(0.07, 0.07, 1.2, 6, '#edf0e8',
            tipX + 0.2, -0.18, side * (s.halfSpan + 0.35), 0, 0, Math.PI / 2);
          model.add(missile);
        }
      }

      // Tailplane: small tapered surfaces.
      for (const side of [-1, 1]) {
        const tail = new THREE.Mesh(
          taperedWingGeometry(side, 1.15, 0.52, s.tailSpan, s.prop ? 0.12 : 0.5, 0.09),
          wingMat
        );
        tail.position.set(-3.0, 0.03, 0);
        model.add(tail);
      }

      // Vertical fin. Modern era gets canted twin tails.
      const finGeo = new THREE.BoxGeometry(1.45, s.prop ? 1.32 : 1.55, 0.14);
      if (eraKey === 'modern') {
        for (const side of [-1, 1]) {
          const fin = new THREE.Mesh(finGeo, wingMat);
          fin.position.set(-3.05, 0.78, side * 0.55);
          fin.rotation.x = side * 0.25;
          fin.rotation.z = -0.12;
          model.add(fin);
        }
      } else {
        const fin = new THREE.Mesh(finGeo, wingMat);
        fin.position.set(-3.05, 0.72, 0);
        fin.rotation.z = -0.08;
        model.add(fin);
      }

      // Canopy and cockpit highlight.
      const canopy = new THREE.Mesh(new THREE.SphereGeometry(0.48, 9, 6), cockpit);
      canopy.scale.set(1.8, 0.58, 0.72);
      canopy.position.set(1.25, 0.48, 0);
      model.add(canopy);

      // Engine hardware.
      if (s.prop) {
        const cowl = new THREE.Mesh(new THREE.CylinderGeometry(0.62, 0.62, 0.7, 7), darkMat);
        cowl.position.set(3.25, 0, 0);
        cowl.rotation.z = Math.PI / 2;
        model.add(cowl);
        const propGroup = new THREE.Group();
        propGroup.position.set(4.9, 0, 0);
        const bladeGeo = new THREE.BoxGeometry(0.11, 2.35, 0.16);
        const bladeA = new THREE.Mesh(bladeGeo, material('#f0ecda'));
        const bladeB = new THREE.Mesh(bladeGeo, material('#f0ecda'));
        bladeB.rotation.x = Math.PI / 2;
        propGroup.add(bladeA, bladeB);
        const disc = new THREE.Mesh(
          new THREE.CircleGeometry(1.25, 18),
          new THREE.MeshBasicMaterial({ color: '#f4f3e9', transparent: true, opacity: 0.075, side: THREE.DoubleSide, depthWrite: false })
        );
        disc.rotation.y = Math.PI / 2;
        propGroup.add(disc);
        model.add(propGroup);
        var propeller = propGroup;
      } else {
        const intake = new THREE.Mesh(new THREE.TorusGeometry(0.33, 0.075, 6, 12), darkMat);
        intake.position.set(3.95, 0, 0);
        intake.rotation.y = Math.PI / 2;
        model.add(intake);
        const intakeCore = new THREE.Mesh(new THREE.CircleGeometry(0.3, 10),
          new THREE.MeshBasicMaterial({ color: '#2f3d41', side: THREE.DoubleSide }));
        intakeCore.position.set(3.93, 0, 0);
        intakeCore.rotation.y = -Math.PI / 2;
        model.add(intakeCore);
      }
      const exhausts = [];
      if (!s.prop) {
        for (const side of eraKey === 'modern' ? [-1, 1] : [0]) {
          const nozzle = cylinderMesh(0.18, 0.27, 0.9, 6, '#39464a', -3.65, 0, side * 0.42, 0, 0, Math.PI / 2);
          const glow = new THREE.Mesh(new THREE.CircleGeometry(0.2, 10),
            new THREE.MeshBasicMaterial({ color: '#ffb16d', transparent: true, opacity: 0.7, side: THREE.DoubleSide }));
          glow.position.set(-4.1, 0, side * 0.42);
          glow.rotation.y = -Math.PI / 2;
          model.add(nozzle, glow);
          exhausts.push(glow);
        }
        // Wing-root intakes give the jets a little more silhouette.
        for (const side of [-1, 1]) {
          const intake = boxMesh(1.15, 0.34, 0.28, dark, 0.8, -0.24, side * 0.92);
          model.add(intake);
        }
      } else {
        for (const side of [-1, 1]) {
          const exhaust = new THREE.Mesh(new THREE.CircleGeometry(0.18, 7),
            new THREE.MeshBasicMaterial({ color: '#f0a169', transparent: true, opacity: 0.35, side: THREE.DoubleSide }));
          exhaust.position.set(-3.38, 0.02, side * 0.5);
          exhaust.rotation.y = -Math.PI / 2;
          model.add(exhaust);
          exhausts.push(exhaust);
        }
      }

      // Air-to-air shapes under the wings.
      if (!s.prop) {
        for (const side of [-1, 1]) {
          const missile = cylinderMesh(0.09, 0.09, 1.5, 6,
            friendly ? '#eef1e8' : '#efd7cf', -0.4, -0.2, side * (s.halfSpan * 0.63 + 0.3), 0, 0, Math.PI / 2);
          model.add(missile);
        }
      }

      // Livery accents: team stripes and navigation lights.
      model.add(boxMesh(1.9, 0.1, 0.11, accentColor, 0.7, 0.55, 0));
      const navL = new THREE.Mesh(new THREE.SphereGeometry(0.075, 6, 4), new THREE.MeshBasicMaterial({ color: '#ec8b7d' }));
      navL.position.set(-0.1, 0.02, 3.65);
      const navR = new THREE.Mesh(new THREE.SphereGeometry(0.075, 6, 4), new THREE.MeshBasicMaterial({ color: '#8ed7c2' }));
      navR.position.set(-0.1, 0.02, -3.65);
      model.add(navL, navR);

      return {
        root, attitude, model, propeller,
        exhausts, eraKey, friendly,
        lastHeading: 0, bank: 0, pitch: 0, time: Math.random() * 10
      };
    }

    function createDroneModel(plane) {
      const visual = createAircraftModel(plane, false);
      visual.model.scale.multiplyScalar(0.72);
      const ringMat = new THREE.MeshBasicMaterial({ color: '#f2b36f', side: THREE.DoubleSide });
      const ring = new THREE.Mesh(new THREE.TorusGeometry(1.8, 0.08, 5, 18), ringMat);
      ring.rotation.x = Math.PI / 2;
      ring.position.y = 0.4;
      visual.model.add(ring);
      visual.isDrone = true;
      return visual;
    }

    /* ------------------------------------------------------------------ */
    /* Aircraft roster 3D builder                                          */
    /* ------------------------------------------------------------------ */
    const VISUAL_DEFAULTS = {
      propFighter: {
        scale:1.22, span:3.4, chord:2.2, tipChord:1.2, sweep:.3, wingY:-.02, wingX:.08,
        fuselageLength:6.4, fuselageRadius:.6, noseLength:1.5, wingThickness:.16,
        engineType:'prop', engines:1, propBlades:3, engineLayout:'nose',
        tailSpan:1.2, tailChord:1.1, tailTipChord:.55, tailSweep:.2, tailY:.02,
        twinTail:false, canards:false, tailless:false, highWing:false,
        cameraBack:24, cameraUp:8.4,
        body:'#a9bab5', wing:'#6d9189', accent:'#42766c', dark:'#3e4d51',
        lens:'#4a737b'
      },
      propAttacker: {
        scale:1.18, span:3.8, chord:2.8, tipChord:1.7, sweep:.16, wingY:-.05, wingX:.08,
        fuselageLength:6.9, fuselageRadius:.72, noseLength:1.6, wingThickness:.18,
        engineType:'prop', engines:1, propBlades:3, engineLayout:'nose',
        tailSpan:1.3, tailChord:1.2, tailTipChord:.65, tailSweep:.18,
        cameraBack:26, cameraUp:9,
        body:'#9a9f82', wing:'#6c7558', accent:'#c65d46', dark:'#48513d',
        lens:'#566b63'
      },
      propHeavy: {
        scale:1.08, span:5.6, chord:2.6, tipChord:1.4, sweep:.38, wingY:.02, wingX:.4,
        fuselageLength:10.2, fuselageRadius:.95, noseLength:1.5, wingThickness:.24,
        engineType:'prop', engines:4, propBlades:3, engineLayout:'wing',
        tailSpan:2.0, tailChord:2.0, tailTipChord:1.0, tailSweep:.45, tailY:.05,
        twinTail:false, canards:false, tailless:false, highWing:false,
        cameraBack:42, cameraUp:13,
        body:'#b4b39d', wing:'#8b9179', accent:'#d6bf58', dark:'#4e5745',
        lens:'#5f7468'
      },
      earlyJet: {
        scale:1.2, span:3.7, chord:2.4, tipChord:1.0, sweep:.4, wingY:-.02, wingX:.05,
        fuselageLength:7.1, fuselageRadius:.64, noseLength:1.5, wingThickness:.18,
        engineType:'jet', engines:2, engineLayout:'underwing',
        tailSpan:1.35, tailChord:1.2, tailTipChord:.55, tailSweep:.3,
        twinTail:false, canards:false, tailless:false,
        cameraBack:26, cameraUp:9,
        body:'#9aa69f', wing:'#72827d', accent:'#b7c66a', dark:'#46524f',
        lens:'#4d7478'
      },
      rocket: {
        scale:1.0, span:2.9, chord:1.8, tipChord:.9, sweep:.7, wingY:0, wingX:.1,
        fuselageLength:5.4, fuselageRadius:.5, noseLength:1.0, wingThickness:.14,
        engineType:'rocket', engines:1, engineLayout:'rear',
        tailSpan:1.0, tailChord:.7, tailTipChord:.4, tailSweep:.3,
        noTailplane:true, cameraBack:24, cameraUp:8.4,
        body:'#afb3a2', wing:'#7b846e', accent:'#ca5c47', dark:'#4b5347',
        lens:'#58675b'
      },
      coldJet: {
        scale:1.18, span:3.3, chord:2.1, tipChord:.95, sweep:.7, wingY:-.02, wingX:.02,
        fuselageLength:6.9, fuselageRadius:.62, noseLength:1.3, wingThickness:.17,
        engineType:'jet', engines:1, engineLayout:'nose',
        tailSpan:1.2, tailChord:1.05, tailTipChord:.5, tailSweep:.35,
        twinTail:false, canards:false, tailless:false,
        cameraBack:26, cameraUp:9,
        body:'#b7c0bc', wing:'#82938f', accent:'#c94e45', dark:'#4b5754',
        lens:'#496a70'
      },
      deltaJet: {
        scale:1.16, span:3.2, chord:2.6, tipChord:.5, sweep:1.2, wingY:-.02, wingX:.08,
        fuselageLength:7.3, fuselageRadius:.58, noseLength:1.4, wingThickness:.17,
        engineType:'jet', engines:1, engineLayout:'nose',
        tailSpan:1.0, tailChord:.8, tailTipChord:.35, tailSweep:.4,
        twinTail:false, canards:false, tailless:false,
        cameraBack:26, cameraUp:9,
        body:'#b4bdb9', wing:'#7d918d', accent:'#ca5648', dark:'#4a5653',
        lens:'#4b6a6f'
      },
      reconJet: {
        scale:1.03, span:4.8, chord:3.8, tipChord:.8, sweep:2.1, wingY:0, wingX:.2,
        fuselageLength:12.4, fuselageRadius:.5, noseLength:1.8, wingThickness:.22,
        engineType:'jet', engines:2, engineLayout:'nacelle',
        tailSpan:1.8, tailChord:1.4, tailTipChord:.6, tailSweep:.6,
        twinTail:true, canards:false, tailless:false,
        cameraBack:34, cameraUp:11,
        body:'#3f4a4e', wing:'#2f393c', accent:'#c1a468', dark:'#232c2f',
        lens:'#5d7b82'
      },
      heavyJet: {
        scale:1.0, span:7.0, chord:3.6, tipChord:1.0, sweep:2.0, wingY:0, wingX:.6,
        fuselageLength:12.5, fuselageRadius:1.0, noseLength:2.0, wingThickness:.26,
        engineType:'jet', engines:8, engineLayout:'underwing',
        tailSpan:2.4, tailChord:2.0, tailTipChord:1.0, tailSweep:.55,
        twinTail:false, canards:false, tailless:false,
        cameraBack:50, cameraUp:16,
        body:'#aeb6b1', wing:'#84908b', accent:'#c5a65a', dark:'#4a5753',
        lens:'#58706d'
      },
      transport: {
        scale:1.05, span:5.6, chord:2.6, tipChord:1.3, sweep:.15, wingY:.45, wingX:.2,
        fuselageLength:9.8, fuselageRadius:1.0, noseLength:1.6, wingThickness:.24,
        engineType:'prop', engines:4, propBlades:4, engineLayout:'wing',
        tailSpan:2.2, tailChord:2.0, tailTipChord:1.0, tailSweep:.3,
        highWing:true, twinTail:false, canards:false, tailless:false,
        cameraBack:40, cameraUp:13,
        body:'#b7b8a8', wing:'#8a8d7e', accent:'#d0a759', dark:'#4c5547',
        lens:'#5d6c60'
      },
      attackJet: {
        scale:1.18, span:4.1, chord:2.2, tipChord:1.2, sweep:.05, wingY:-.02, wingX:.25,
        fuselageLength:6.9, fuselageRadius:.78, noseLength:1.6, wingThickness:.2,
        engineType:'jet', engines:2, engineLayout:'rear',
        tailSpan:1.8, tailChord:1.4, tailTipChord:.8, tailSweep:.25,
        twinTail:true, canards:false, tailless:false,
        cameraBack:28, cameraUp:9.5,
        body:'#9ba79b', wing:'#73806f', accent:'#d0a44e', dark:'#49544a',
        lens:'#53675e'
      },
      modernJet: {
        scale:1.18, span:4.0, chord:2.9, tipChord:.95, sweep:.95, wingY:-.02, wingX:.08,
        fuselageLength:8.2, fuselageRadius:.66, noseLength:1.7, wingThickness:.19,
        engineType:'jet', engines:2, engineLayout:'rear',
        tailSpan:1.55, tailChord:1.3, tailTipChord:.55, tailSweep:.45,
        twinTail:true, canards:false, tailless:false,
        cameraBack:28, cameraUp:9.5,
        body:'#b2c2bd', wing:'#7b918d', accent:'#ca6152', dark:'#4b5b58',
        lens:'#4b7176'
      },
      flyingWing: {
        scale:1.1, span:6.8, chord:4.2, tipChord:1.0, sweep:2.3, wingY:0, wingX:.3,
        fuselageLength:5.8, fuselageRadius:1.2, noseLength:1.2, wingThickness:.28,
        engineType:'jet', engines:2, engineLayout:'buried',
        tailSpan:1.0, tailChord:1.0, tailTipChord:.5, tailSweep:.2,
        tailless:true, twinTail:false, canards:false,
        cameraBack:38, cameraUp:13,
        body:'#505a5e', wing:'#3c474a', accent:'#8f9d96', dark:'#2c3538',
        lens:'#5c7b80'
      }
    };
    const HOSTILE_COLORS = {
      body:'#b08074', wing:'#7d5149', accent:'#5c302b', dark:'#3d2b28', lens:'#764843'
    };

    function resolveAircraftSpec(plane) {
      const visual = (plane && plane.visual) ? plane.visual : { kind:'modernJet' };
      const base = VISUAL_DEFAULTS[visual.kind] || VISUAL_DEFAULTS.modernJet;
      const spec = Object.assign({}, base, visual);
      spec.kind = visual.kind || 'modernJet';
      return spec;
    }

    function enginePositions(spec) {
      if (spec.enginePositions && spec.enginePositions.length) return spec.enginePositions;
      const n = spec.engines || 1;
      const half = spec.span;
      if (n === 1) return [{ x:0, z:0, y:0 }];
      if (spec.engineLayout === 'underwing') {
        if (n >= 8) {
          return [-1, 1].flatMap(side => [.3, .5, .7, .88].map((f, i) => ({
            x: spec.wingX - .7, z: side * half * f, y: spec.wingY - .22 - i * .015
          })));
        }
        if (n >= 4) {
          return [-1, 1].flatMap(side => [.42, .74].map(f => ({
            x: spec.wingX - .35, z: side * half * f, y: spec.wingY - .18
          })));
        }
        return [-1, 1].map(side => ({ x: spec.wingX - .35, z: side * half * .52, y: spec.wingY - .2 }));
      }
      if (spec.engineLayout === 'wing') {
        if (n >= 4) {
          return [-1, 1].flatMap(side => [.42, .74].map(f => ({
            x: spec.wingX + .15, z: side * half * f, y: spec.wingY + .02
          })));
        }
        return [-1, 1].map(side => ({ x: spec.wingX + .15, z: side * half * .5, y: spec.wingY + .02 }));
      }
      if (spec.engineLayout === 'nacelle') {
        return [-1, 1].map(side => ({ x: spec.wingX + .1, z: side * half * .47, y: spec.wingY - .05 }));
      }
      if (spec.engineLayout === 'wingroot') {
        return [-1, 1].map(side => ({ x: -.25, z: side * half * .3, y: spec.wingY - .02 }));
      }
      if (spec.engineLayout === 'buried') {
        return [-1, 1].map(side => ({ x: -spec.fuselageLength * .24, z: side * .62, y: .35 }));
      }
      if (spec.engineLayout === 'rear') {
        return [-1, 1].map(side => ({ x: -spec.fuselageLength * .48, z: side * .44, y: .02 }));
      }
      return [-1, 1].map(side => ({ x: 0, z: side * .5, y: 0 }));
    }

    function createAircraftModel(plane, friendly) {
      const spec = resolveAircraftSpec(plane);
      const root = new THREE.Group();
      const attitude = new THREE.Group();
      root.add(attitude);
      const model = new THREE.Group();
      attitude.add(model);
      model.scale.setScalar(spec.scale || 1.2);
      const bodyColor = friendly ? spec.body : HOSTILE_COLORS.body;
      const wingColor = friendly ? spec.wing : HOSTILE_COLORS.wing;
      const accentColor = friendly ? spec.accent : HOSTILE_COLORS.accent;
      const darkColor = friendly ? spec.dark : HOSTILE_COLORS.dark;
      const lensColor = friendly ? (spec.lens || '#4a737b') : HOSTILE_COLORS.lens;
      const accentMat = material(accentColor);
      const bodyMat = material(bodyColor, { metalness: .16, roughness: .5 });
      const wingMat = material(wingColor, { metalness: .12, roughness: .58, doubleSide: true });
      const darkMat = material(darkColor, { metalness: .28, roughness: .52 });
      const cockpit = glassMaterial(lensColor, friendly ? '#79b7b8' : '#9f6158');
      const R = spec.fuselageRadius;
      const L = spec.fuselageLength;
      const flightWing = spec.kind === 'flyingWing';
      const nation = (plane && plane.nation) || '美国';

      function starGeometry(outer, inner) {
        const shape = new THREE.Shape();
        for (let i = 0; i < 10; i++) {
          const radius = i % 2 === 0 ? outer : inner;
          const angle = -Math.PI / 2 + i * Math.PI / 5;
          const x = Math.cos(angle) * radius;
          const y = Math.sin(angle) * radius;
          if (i === 0) shape.moveTo(x, y); else shape.lineTo(x, y);
        }
        shape.closePath();
        return new THREE.ShapeGeometry(shape);
      }
      function addWingMarking(side) {
        if (spec.tailless && spec.kind !== 'flyingWing') return;
        const group = new THREE.Group();
        const radius = spec.kind === 'propHeavy' || spec.kind === 'transport' ? .33 : .23;
        if (nation === '英国') {
          let layer = 0;
          for (const [r, color] of [[radius, '#315c8a'], [radius * .66, '#f4f1e3'], [radius * .33, '#b94e44']]) {
            const disc = new THREE.Mesh(new THREE.CircleGeometry(r, 18),
              new THREE.MeshBasicMaterial({ color, side: THREE.DoubleSide }));
            disc.position.z = layer * .003;
            layer++;
            group.add(disc);
          }
        } else if (nation === '日本') {
          const disc = new THREE.Mesh(new THREE.CircleGeometry(radius, 18),
            new THREE.MeshBasicMaterial({ color: '#b44a40', side: THREE.DoubleSide }));
          const edge = new THREE.Mesh(new THREE.CircleGeometry(radius * 1.08, 18),
            new THREE.MeshBasicMaterial({ color: '#f1eee4', side: THREE.DoubleSide }));
          edge.position.z = 0;
          disc.position.z = .003;
          group.add(edge, disc);
        } else if (nation === '德国') {
          const borderH = new THREE.Mesh(new THREE.PlaneGeometry(radius * 2.25, radius * .8),
            new THREE.MeshBasicMaterial({ color: '#f2eee2', side: THREE.DoubleSide }));
          const borderV = new THREE.Mesh(new THREE.PlaneGeometry(radius * .8, radius * 2.25),
            new THREE.MeshBasicMaterial({ color: '#f2eee2', side: THREE.DoubleSide }));
          const crossH = new THREE.Mesh(new THREE.PlaneGeometry(radius * 1.8, radius * .42),
            new THREE.MeshBasicMaterial({ color: '#252b2b', side: THREE.DoubleSide }));
          const crossV = new THREE.Mesh(new THREE.PlaneGeometry(radius * .42, radius * 1.8),
            new THREE.MeshBasicMaterial({ color: '#252b2b', side: THREE.DoubleSide }));
          for (const part of [borderH, borderV]) part.position.z = -.002;
          for (const part of [crossH, crossV]) part.position.z = .001;
          group.add(borderH, borderV, crossH, crossV);
        } else if (nation === '苏联' || nation === '俄罗斯' || nation === '中国') {
          const outer = new THREE.Mesh(starGeometry(radius, radius * .44),
            new THREE.MeshBasicMaterial({ color: nation === '中国' ? '#c9a94b' : '#e3dfd2', side: THREE.DoubleSide }));
          const inner = new THREE.Mesh(starGeometry(radius * .82, radius * .35),
            new THREE.MeshBasicMaterial({ color: '#b84b42', side: THREE.DoubleSide }));
          inner.position.z = .004;
          group.add(outer, inner);
        } else {
          const blue = new THREE.Mesh(new THREE.CircleGeometry(radius, 18),
            new THREE.MeshBasicMaterial({ color: '#3c5f88', side: THREE.DoubleSide }));
          const star = new THREE.Mesh(starGeometry(radius * .82, radius * .34),
            new THREE.MeshBasicMaterial({ color: '#f4f1e4', side: THREE.DoubleSide }));
          star.position.z = .002;
          group.add(blue, star);
        }
        const fraction = spec.kind === 'propHeavy' || spec.kind === 'transport' || spec.kind === 'heavyJet' ? .88 : .62;
        const sweepAt = (spec.sweep || 0) * fraction;
        const chordAt = (spec.chord || 2) + ((spec.tipChord || 1) - (spec.chord || 2)) * fraction;
        const x = (spec.wingX || 0) + (spec.chord || 2) * .5 - sweepAt - chordAt * .34;
        group.position.set(x, (spec.wingY || 0) + .12, side * (spec.span || 3) * fraction);
        group.rotation.x = -Math.PI / 2;
        if (side < 0) group.rotation.z = Math.PI;
        model.add(group);
      }

      // Main fuselage.
      if (!flightWing) {
        const fuselage = new THREE.Mesh(
          new THREE.CylinderGeometry(R, R * .72, L, 8),
          bodyMat
        );
        fuselage.rotation.z = -Math.PI / 2;
        model.add(fuselage);
        const nose = new THREE.Mesh(new THREE.ConeGeometry(R, spec.noseLength || 1.4, 8), bodyMat);
        nose.position.x = L * .5 + (spec.noseLength || 1.4) * .5;
        nose.rotation.z = -Math.PI / 2;
        model.add(nose);
      } else {
        const centre = new THREE.Mesh(new THREE.CylinderGeometry(R * .82, R, L * .72, 8), bodyMat);
        centre.rotation.z = -Math.PI / 2;
        centre.position.x = .3;
        model.add(centre);
      }

      // Main wings.
      const wingSweep = spec.sweep || 0;
      const tipChord = spec.tipChord || spec.chord * .4;
      const wingThickness = spec.wingThickness || .16;
      if (!flightWing) {
        for (const side of [-1, 1]) {
          const wing = new THREE.Mesh(
            taperedWingGeometry(side, spec.chord, tipChord, spec.span, wingSweep, wingThickness),
            wingMat
          );
          wing.position.set(spec.wingX || 0, spec.wingY || 0, 0);
          model.add(wing);
          if (spec.rounded) {
            const cap = new THREE.Mesh(new THREE.SphereGeometry(.3, 8, 6), wingMat);
            cap.scale.set(1.3, .26, .72);
            cap.position.set(spec.wingX + spec.chord * .5 - wingSweep - tipChord * .45, spec.wingY + .02, side * (spec.span + .3));
            model.add(cap);
          }
          const tipX = (spec.wingX || 0) + spec.chord * .5 - wingSweep - tipChord * .5;
          const tipCap = boxMesh(.42, .08, .3, accentColor, tipX, (spec.wingY || 0) + .045, side * (spec.span + .22));
          model.add(tipCap);
          const nav = new THREE.Mesh(
            new THREE.SphereGeometry(.065, 6, 4),
            new THREE.MeshBasicMaterial({ color: side < 0 ? '#ec8b7d' : '#8ed7c2' })
          );
          nav.position.set(tipX, (spec.wingY || 0) + .02, side * (spec.span + .37));
          model.add(nav);
          addWingMarking(side);
        }
      } else {
        // A broad flying-wing planform for the B-2 silhouette.
        for (const side of [-1, 1]) {
          const wing = new THREE.Mesh(
            taperedWingGeometry(side, spec.chord * 1.18, spec.chord * .26, spec.span, wingSweep, .3),
            wingMat
          );
          wing.position.set(.15, 0, 0);
          model.add(wing);
          const edge = boxMesh(.9, .06, .35, accentColor, .2 - spec.chord * .34, .13, side * (spec.span * .62));
          edge.rotation.y = -side * .18;
          model.add(edge);
          addWingMarking(side);
        }
      }

      // Tailplanes and fins.
      if (!spec.tailless && !spec.noTailplane) {
        for (const side of [-1, 1]) {
          const tail = new THREE.Mesh(
            taperedWingGeometry(side, spec.tailChord || 1.2, spec.tailTipChord || .5,
              spec.tailSpan || 1.2, spec.tailSweep || .3, wingThickness * .6),
            wingMat
          );
          tail.position.set(-L * .5 + (spec.kind === 'propHeavy' ? .6 : .8), spec.tailY || .03, 0);
          model.add(tail);
        }
      }
      if (!spec.tailless) {
        let finHeight = 1.6;
        if (spec.kind === 'propHeavy') finHeight = 2.4;
        else if (spec.kind === 'transport') finHeight = 2.3;
        else if (spec.kind === 'heavyJet') finHeight = 2.8;
        else if (spec.kind === 'reconJet') finHeight = 2.2;
        else if (spec.kind === 'modernJet') finHeight = 2.05;
        else if (spec.kind === 'attackJet') finHeight = 1.8;
        else if (spec.kind === 'coldJet') finHeight = 1.7;
        else if (spec.kind === 'deltaJet') finHeight = 1.7;
        else if (spec.kind === 'earlyJet') finHeight = 1.6;
        if (spec.finHeight) finHeight = spec.finHeight;
        const finChord = spec.kind === 'propHeavy' || spec.kind === 'transport' ? 1.7 : 1.15;
        const finX = -L * .5 + (spec.kind === 'propHeavy' ? .8 : .85);
        const finMat = wingMat;
        const finGeo = new THREE.BoxGeometry(finChord, finHeight, .12);
        if (spec.twinTail) {
          for (const side of [-1, 1]) {
            const fin = new THREE.Mesh(finGeo, finMat);
            const spread = spec.finSpread || Math.max(.62, R * 1.18);
            fin.position.set(finX, R + finHeight * .38, side * spread);
            fin.rotation.x = side * (spec.cantedTail || .18);
            fin.rotation.z = -.12;
            model.add(fin);
            const finTip = boxMesh(.38, .12, .16, accentColor,
              finX, R + finHeight * .38 + finHeight * .47, side * spread);
            model.add(finTip);
          }
        } else {
          const fin = new THREE.Mesh(finGeo, finMat);
          fin.position.set(finX, R + finHeight * .37, 0);
          fin.rotation.z = -.1;
          model.add(fin);
          model.add(boxMesh(.38, .1, .15, accentColor, finX, R + finHeight * .37 + finHeight * .47, 0));
        }
      }

      // Canards.
      if (spec.canards) {
        for (const side of [-1, 1]) {
          const canard = new THREE.Mesh(
            taperedWingGeometry(side, spec.chord * .4, spec.chord * .14, spec.span * .44, .42, .07),
            wingMat
          );
          canard.position.set(L * .29, .05, 0);
          model.add(canard);
          model.add(boxMesh(.16, .05, .34, accentColor,
            L * .29 + spec.chord * .08, .09, side * spec.span * .3));
        }
      }

      // Twin-engine jets get a pair of visible rear nacelles.
      if (spec.engines > 1 && (spec.engineLayout === 'rear' || spec.kind === 'attackJet')) {
        for (const side of [-1, 1]) {
          const boom = new THREE.Mesh(
            new THREE.CylinderGeometry(R * .32, R * .38, L * .4, 7),
            bodyMat
          );
          boom.rotation.z = -Math.PI / 2;
          boom.position.set(-L * .25, -.02, side * (R * .8));
          model.add(boom);
          const nozzle = new THREE.Mesh(
            new THREE.CylinderGeometry(R * .25, R * .28, .28, 7),
            darkMat
          );
          nozzle.rotation.z = Math.PI / 2;
          nozzle.position.set(-L * .45, -.02, side * (R * .8));
          model.add(nozzle);
        }
      }

      // Cockpit / glazed nose.
      if (!flightWing) {
        const canopy = new THREE.Mesh(new THREE.SphereGeometry(.42, 9, 6), cockpit);
        canopy.scale.set(spec.kind === 'propHeavy' || spec.kind === 'transport' ? 1.2 : 1.8,
          spec.kind === 'propHeavy' || spec.kind === 'transport' ? .7 : .55, .74);
        canopy.position.set(spec.kind === 'propHeavy' || spec.kind === 'transport' ? L * .17 : L * .19, R * .72, 0);
        model.add(canopy);
        if (spec.kind === 'propHeavy' || spec.kind === 'transport') {
          const glazed = new THREE.Mesh(new THREE.SphereGeometry(R * .72, 9, 6), cockpit);
          glazed.scale.set(1.7, .72, .9);
          glazed.position.set(L * .5 - .1, R * .2, 0);
          model.add(glazed);
        }
      } else {
        const canopy = new THREE.Mesh(new THREE.SphereGeometry(.48, 8, 5), cockpit);
        canopy.scale.set(1.6, .42, .72);
        canopy.position.set(.7, R * .66, 0);
        model.add(canopy);
      }

      // Engine installation.
      const propellers = [];
      const exhausts = [];
      const positions = enginePositions(spec);
      const isProp = spec.engineType === 'prop';
      const isRocket = spec.engineType === 'rocket';
      const propBlades = spec.propBlades || 3;
      function addPropeller(x, y, z, radius) {
        const group = new THREE.Group();
        group.position.set(x, y, z);
        const bladeMat = material('#e9e6d5');
        for (let i = 0; i < propBlades; i++) {
          const blade = new THREE.Mesh(new THREE.BoxGeometry(.09, radius * 2.1, .14), bladeMat);
          blade.rotation.x = i * TAU / propBlades;
          group.add(blade);
        }
        const spinner = new THREE.Mesh(new THREE.ConeGeometry(radius * .22, radius * .5, 7), accentMat);
        spinner.position.x = radius * .35;
        spinner.rotation.z = -Math.PI / 2;
        group.add(spinner);
        const disc = new THREE.Mesh(
          new THREE.CircleGeometry(radius * 1.02, 16),
          new THREE.MeshBasicMaterial({ color:'#f2f1e6', transparent:true, opacity:.055, side:THREE.DoubleSide, depthWrite:false })
        );
        disc.rotation.y = Math.PI / 2;
        group.add(disc);
        model.add(group);
        propellers.push(group);
      }
      function addExhaustGlow(x, y, z, size, color) {
        const glow = new THREE.Mesh(
          new THREE.CircleGeometry(size, 10),
          new THREE.MeshBasicMaterial({ color: color || '#ffb16d', transparent:true, opacity:.68, side:THREE.DoubleSide })
        );
        glow.position.set(x, y, z);
        glow.rotation.y = -Math.PI / 2;
        model.add(glow);
        exhausts.push(glow);
      }
      function addNacelle(x, y, z, len, rad, jet) {
        const pod = cylinderMesh(rad * .82, rad, len, 7, darkColor, x, y, z, 0, 0, Math.PI / 2);
        model.add(pod);
        if (jet) {
          const intake = new THREE.Mesh(new THREE.CircleGeometry(rad * .72, 9), darkMat);
          intake.position.set(x + len * .5 + .01, y, z);
          intake.rotation.y = -Math.PI / 2;
          model.add(intake);
          addExhaustGlow(x - len * .5 - .08, y, z, rad * .55);
        }
        const pylon = boxMesh(.9, .1, rad * .5, darkColor, x, y + .25, z);
        model.add(pylon);
      }
      if (isProp) {
        if (spec.engines === 1) {
          const propX = L * .5 + (spec.noseLength || 1.4) + .72;
          addPropeller(propX, 0, 0, spec.kind === 'propHeavy' ? 1.15 : (spec.kind === 'propAttacker' ? 1.2 : 1.25));
          const cowl = new THREE.Mesh(new THREE.CylinderGeometry(R * 1.02, R * 1.02, .55, 8), darkMat);
          cowl.position.set(L * .5 + .18, 0, 0);
          cowl.rotation.z = Math.PI / 2;
          model.add(cowl);
        } else {
          for (const pos of positions) {
            const podY = pos.y || spec.wingY || 0;
            const podX = pos.x || spec.wingX || 0;
            addNacelle(podX, podY, pos.z, 2.3, .32, false);
            addPropeller(podX + 1.35, podY, pos.z, spec.kind === 'propHeavy' ? .92 : .8);
          }
        }
      } else if (isRocket) {
        const nozzle = cylinderMesh(.24, .3, .8, 7, darkColor, -L * .5 - .2, 0, 0, 0, 0, Math.PI / 2);
        model.add(nozzle);
        addExhaustGlow(-L * .5 - .7, 0, 0, .38, '#ffd09a');
      } else {
        if (spec.engines === 1) {
          const intake = new THREE.Mesh(new THREE.TorusGeometry(R * .62, .07, 6, 12), darkMat);
          intake.position.set(L * .5 + (spec.noseLength || 1.4) * .7, 0, 0);
          intake.rotation.y = Math.PI / 2;
          model.add(intake);
          const intakeCore = new THREE.Mesh(new THREE.CircleGeometry(R * .56, 10),
            new THREE.MeshBasicMaterial({ color:'#2f3d41', side:THREE.DoubleSide }));
          intakeCore.position.set(L * .5 + (spec.noseLength || 1.4) * .7 - .02, 0, 0);
          intakeCore.rotation.y = -Math.PI / 2;
          model.add(intakeCore);
          addExhaustGlow(-L * .5 - .45, 0, 0, R * .38);
        } else if (spec.engineLayout === 'underwing' || spec.engineLayout === 'nacelle' || spec.engineLayout === 'wingroot') {
          for (const pos of positions) {
            const podX = pos.x || 0;
            const podY = pos.y || 0;
            const podLen = spec.engineLayout === 'nacelle' ? 2.9 : 2.1;
            addNacelle(podX, podY, pos.z, podLen, spec.engineLayout === 'nacelle' ? .42 : .32, true);
          }
          if (spec.kind === 'heavyJet') {
            // Already eight pods; add a central tail exhaust for visual weight.
            addExhaustGlow(-L * .5 - .3, .2, 0, .24);
          }
        } else {
          for (const pos of positions) {
            const nozzle = cylinderMesh(.19, .25, .62, 7, darkColor, pos.x, pos.y || 0, pos.z, 0, 0, Math.PI / 2);
            model.add(nozzle);
            addExhaustGlow(pos.x - .4, pos.y || 0, pos.z, .2);
          }
        }
        // Side intakes give the modern fighters a silhouette.
        if (spec.engines > 1 && spec.engineLayout === 'rear') {
          for (const side of [-1, 1]) {
            const intake = boxMesh(1.1, .28, .24, darkColor, L * .2, -.28, side * R * .98);
            model.add(intake);
          }
        }
        if (spec.kind === 'attackJet' && spec.engines === 2) {
          const gun = new THREE.Mesh(new THREE.CylinderGeometry(.1, .12, 1.5, 6), darkMat);
          gun.rotation.z = Math.PI / 2;
          gun.position.set(L * .5 + .85, -.42, 0);
          model.add(gun);
        }
      }

      // Visible air-to-air stores. Only airframes that actually carry missiles
      // in their loadout get these under-wing rounds.
      const missileStores = [];
      const bombStores = [];
      const planeKey = plane && plane.key;
      const isWw2 = plane && plane.era === 'ww2';
      const isHeavy = ['b17','b29','b52','b2','lancaster','b24','tu160'].includes(planeKey);
      const isAttacker = ['a10','su25','ju87','sbd','d3a','a6','harrier','su34','f117','pe2','hawk_typhoon'].includes(planeKey);
      const showMissiles = !isWw2 && !isHeavy && !isAttacker;
      const missileAmmo = Math.max(0, Math.min(4, Math.round((plane && plane.missiles) || 0)));
      if (showMissiles && missileAmmo > 0) {
        const perSide = missileAmmo >= 4 ? 2 : 1;
        const storeX = spec.wingX - .25;
        const missileMat = material('#edf1e7', { metalness: 0.18, roughness: 0.45 });
        const noseMat = material('#c76450', { metalness: 0.1, roughness: 0.5 });
        const finMat = material(spec.dark || '#4b5552', { metalness: 0.2, roughness: 0.5 });
        for (const side of [-1, 1]) {
          for (let i = 0; i < perSide; i++) {
            const span = spec.span * (perSide === 2 ? (i === 0 ? 0.66 : 0.94) : 0.84);
            const z = side * span;
            const y = (spec.wingY || 0) - .17;
            const store = new THREE.Group();
            const bodyMesh = new THREE.Mesh(new THREE.CylinderGeometry(.1, .1, 1.7, 6), missileMat);
            bodyMesh.rotation.z = Math.PI / 2;
            store.add(bodyMesh);
            const nose = new THREE.Mesh(new THREE.ConeGeometry(.1, .42, 6), noseMat);
            nose.rotation.z = -Math.PI / 2;
            nose.position.x = 1.04;
            store.add(nose);
            for (const finSide of [-1, 1]) {
              const fin = new THREE.Mesh(new THREE.BoxGeometry(.3, .025, .24), finMat);
              fin.position.set(-.58, 0, finSide * .13);
              store.add(fin);
            }
            const pylon = boxMesh(.34, .16, .09, spec.dark || '#4b5552', storeX, y + .085, z);
            model.add(pylon);
            store.position.set(storeX, y, z);
            model.add(store);
            missileStores.push(store);
          }
        }
      } else if (isWw2 || isHeavy || isAttacker) {
        const perSide = isHeavy ? 2 : 1;
        const storeX = spec.wingX - .2;
        const bombMat = material('#6d735b', { metalness: 0.08, roughness: 0.72 });
        const bombNose = material('#4e5645', { metalness: 0.06, roughness: 0.75 });
        for (const side of [-1, 1]) {
          for (let i = 0; i < perSide; i++) {
            const z = side * spec.span * (perSide === 2 ? (i === 0 ? 0.58 : 0.82) : 0.72);
            const y = (spec.wingY || 0) - .22;
            const store = new THREE.Group();
            const bodyMesh = new THREE.Mesh(new THREE.CylinderGeometry(.12, .12, 1.22, 7), bombMat);
            bodyMesh.rotation.z = Math.PI / 2;
            store.add(bodyMesh);
            const nose = new THREE.Mesh(new THREE.ConeGeometry(.12, .36, 7), bombNose);
            nose.rotation.z = -Math.PI / 2;
            nose.position.x = .78;
            store.add(nose);
            for (const finSide of [-1, 1]) {
              const fin = new THREE.Mesh(new THREE.BoxGeometry(.24, .025, .3), bombNose);
              fin.position.set(-.48, 0, finSide * .15);
              store.add(fin);
            }
            const pylon = boxMesh(.34, .14, .09, spec.dark || '#4b5552', storeX, y + .09, z);
            model.add(pylon);
            store.position.set(storeX, y, z);
            model.add(store);
            bombStores.push(store);
          }
        }
      }

      // Livery and team markings.
      const stripeLen = Math.min(L * .55, 2.8);
      model.add(boxMesh(stripeLen, .08, .1, accentColor, .4, R * .74, 0));

      return {
        root, attitude, model, propellers, propeller: propellers[0] || null,
        exhausts, eraKey: plane && plane.era, planeKey: plane && plane.key,
        friendly, spec, missileStores, bombStores,
        lastHeading: 0, bank: 0, pitch: 0, time: Math.random() * 10
      };
    }

    function createGroundModel(kind, hasMissileRack = true) {
      const root = new THREE.Group();
      const turret = new THREE.Group();
      let type = kind;
      if (kind === 'destroyer' || kind === 'corvette') {
        const isDD = kind === 'destroyer';
        const hullMat = material(isDD ? '#657a7f' : '#74878a', { roughness: 0.66, metalness: 0.24 });
        const deckMat = material('#d6d5c7', { roughness: 0.72 });
        const accentMat = material('#d88f7c');
        const darkMat = material('#35484d', { roughness: 0.58, metalness: 0.38 });
        const length = isDD ? 22 : 15;
        const beam = isDD ? 3.6 : 2.7;
        const hull = new THREE.Mesh(new THREE.BoxGeometry(length, 1.5, beam), hullMat);
        hull.position.y = 0.4;
        const deck = new THREE.Mesh(new THREE.BoxGeometry(length * 0.82, 0.22, beam * 0.82), deckMat);
        deck.position.y = 1.2;
        const bow = new THREE.Mesh(new THREE.ConeGeometry(beam * 0.56, 4.2, 4), hullMat);
        bow.position.set(length * 0.5, 0.4, 0);
        bow.rotation.z = -Math.PI / 2;
        bow.rotation.y = Math.PI / 4;
        const bridge = new THREE.Mesh(new THREE.BoxGeometry(isDD ? 3.7 : 2.8, isDD ? 2.4 : 1.8, beam * 0.62), deckMat);
        bridge.position.set(-length * 0.08, isDD ? 2.4 : 2.1, 0);
        const mast = new THREE.Mesh(new THREE.CylinderGeometry(0.09, 0.09, 2.7, 5), darkMat);
        mast.position.set(-length * 0.1, isDD ? 4.7 : 3.8, 0);
        const stripe = new THREE.Mesh(new THREE.BoxGeometry(length * 0.3, 0.06, beam * 0.2), accentMat);
        stripe.position.set(0, 1.33, 0);
        root.add(hull, deck, bow, bridge, mast, stripe);
        const gunBase = new THREE.Mesh(new THREE.CylinderGeometry(0.55, 0.55, 0.35, 8),
          material(isDD ? '#a4a58f' : '#9d9e8c'));
        gunBase.position.set(0, 0.18, 0);
        const mainGun = new THREE.Mesh(new THREE.CylinderGeometry(0.18, 0.25, 1.8, 6), darkMat);
        mainGun.rotation.z = Math.PI / 2;
        mainGun.position.set(0.9, 0.2, 0);
        turret.add(gunBase, mainGun);
        turret.position.set(length * 0.32, 1.22, 0);
        root.add(turret);
        const ciws = new THREE.Mesh(new THREE.CylinderGeometry(0.2, 0.28, 0.9, 6), darkMat);
        ciws.position.set(-length * 0.32, 1.5, 0);
        root.add(ciws);
        root.userData.isShip = true;
        root.userData.length = length;
        // Foam wake is handled with sprites in the entity sync.
      } else {
        const isSam = type === 'sam';
        const hullColor = isSam ? '#5a6049' : '#4d5a40';
        const hullMat = material(hullColor, { roughness: 0.72 });
        const darkMat = material('#252b24', { roughness: 0.7 });
        const lightMat = material(isSam ? '#7b8062' : '#6f7c50');
        const body = new THREE.Mesh(new THREE.BoxGeometry(2.6, 1.1, 4.8), hullMat);
        body.position.y = 1.0;
        const trackL = new THREE.Mesh(new THREE.BoxGeometry(0.7, 0.8, 4.9), darkMat);
        trackL.position.set(-1.2, 0.58, 0);
        const trackR = trackL.clone();
        trackR.position.x = 1.2;
        const turretBase = new THREE.Mesh(new THREE.CylinderGeometry(isSam ? 1.2 : 1.0, isSam ? 1.2 : 1.0, 0.5, 8), lightMat);
        turretBase.position.y = 1.75;
        turret.add(turretBase);
        if (isSam && hasMissileRack) {
          const launcher = new THREE.Mesh(new THREE.BoxGeometry(2.1, 0.75, 1.15), darkMat);
          launcher.position.y = 2.3;
          launcher.rotation.z = -0.16;
          const tube = new THREE.Mesh(new THREE.CylinderGeometry(0.18, 0.18, 2.0, 6), lightMat);
          tube.position.set(0.4, 2.85, 0);
          tube.rotation.z = Math.PI / 2 - 0.16;
          turret.add(launcher, tube);
        } else {
          const gunHouse = new THREE.Mesh(new THREE.BoxGeometry(1.7, 1.0, 1.7), lightMat);
          gunHouse.position.y = 2.18;
          const barrelA = new THREE.Mesh(new THREE.CylinderGeometry(0.08, 0.1, 2.8, 5), darkMat);
          barrelA.position.set(1.8, 2.2, -0.22);
          barrelA.rotation.z = Math.PI / 2;
          const barrelB = barrelA.clone();
          barrelB.position.z = 0.22;
          turret.add(gunHouse, barrelA, barrelB);
        }
        root.add(body, trackL, trackR, turret);
      }
      root.userData.turret = turret;
      return root;
    }

    /* ------------------------------------------------------------------ */
    /* Renderer, sky, lights, world                                        */
    /* ------------------------------------------------------------------ */
    let renderer = null;
    let scene = null;
    let camera = null;
    let sky = null;
    let skyUniforms = null;
    let hemiLight = null;
    let sunLight = null;
    let worldRoot = null;
    let entityRoot = null;
    let fxRoot = null;
    let playerVisual = null;
    let activeGame = null;
    let elapsed = 0;
    let cameraReady = false;
    let cameraPos = new THREE.Vector3();
    let cameraLook = new THREE.Vector3();
    let cameraOrbitYaw = 0;
    let cameraOrbitPitch = 0;
    let cameraOrbitTargetYaw = 0;
    let cameraOrbitTargetPitch = 0;
    let cameraZoom = 1;
    let zoomHoldActive = false;
    let zoomHoldAmount = 0;
    let cameraRoll = 0;
    let turretView = false;
    let lastPlayerAlt = 0;
    let previewRenderer = null;
    let previewScene = null;
    let previewCamera = null;
    let previewWorld = null;
    let previewPlane = null;
    let previewAircraft = null;
    let previewTime = 0;
    const entityVisuals = new Map();
    const groundVisuals = new Map();
    const missileVisuals = new Map();
    const flareVisuals = new Map();
    const effects = [];
    const clouds = [];
    let playerBulletLine = null;
    let enemyBulletLine = null;
    let playerBulletGeo = null;
    let enemyBulletGeo = null;
    let playerBulletPositions = null;
    let enemyBulletPositions = null;
    let playerBulletAttr = null;
    let enemyBulletAttr = null;
    let groundTexture = null;

    const PALETTES = {
      range: {
        skyTop:'#8cc2d9', skyHorizon:'#eef0dc', fog:'#dce8d9',
        sun:'#fff0c3', hemi:'#e9f4e9', groundLight:'#819f7d',
        cloud:'#fbfaf3', sunDirection:[-0.4, 0.7, 0.35]
      },
      ocean: {
        skyTop:'#6faecb', skyHorizon:'#dfeeea', fog:'#c9e3e1',
        sun:'#fff0ca', hemi:'#e6f6f4', groundLight:'#4b8797',
        cloud:'#f9fdfb', sunDirection:[-0.5, 0.68, 0.24]
      },
      desert: {
        skyTop:'#a3c8dc', skyHorizon:'#f0d8c0', fog:'#e8d4bb',
        sun:'#ffe4b1', hemi:'#f5ead6', groundLight:'#b09a72',
        cloud:'#fffaf4', sunDirection:[-0.58, 0.62, 0.3]
      },
      snow: {
        skyTop:'#9fc7dd', skyHorizon:'#f3ece3', fog:'#e1ebeb',
        sun:'#ffeac7', hemi:'#eef7f7', groundLight:'#b7c7c4',
        cloud:'#fdfefe', sunDirection:[-0.48, 0.64, 0.32]
      },
      plains: {
        skyTop:'#8fc1da', skyHorizon:'#eef1d8', fog:'#dce8d1',
        sun:'#fff0c0', hemi:'#edf6e8', groundLight:'#7e9f63',
        cloud:'#fffdf4', sunDirection:[-0.42, 0.68, 0.3]
      },
      jungle: {
        skyTop:'#76b4c5', skyHorizon:'#dcebcf', fog:'#c8dfc7',
        sun:'#ffefbb', hemi:'#e3f3dc', groundLight:'#426b47',
        cloud:'#f8fdf5', sunDirection:[-0.52, 0.62, 0.28]
      },
      city: {
        skyTop:'#9ebdce', skyHorizon:'#e8e2d6', fog:'#d9ddd6',
        sun:'#ffe8be', hemi:'#edf1ec', groundLight:'#858b84',
        cloud:'#fbfaf5', sunDirection:[-0.5, 0.63, 0.33]
      },
      mountain: {
        skyTop:'#8eb9d2', skyHorizon:'#eee7da', fog:'#dfe0da',
        sun:'#ffe8c4', hemi:'#edf2ee', groundLight:'#7e8075',
        cloud:'#fcfcf7', sunDirection:[-0.45, 0.66, 0.3]
      }
    };

    const GROUND_TINT = {
      range: '#b9c9ae',
      ocean: '#a6c9c5',
      desert: '#c7b091',
      snow: '#ccd8d4',
      plains: '#b7c7a0',
      jungle: '#8ea989',
      city: '#b0b4aa',
      mountain: '#aaa99a'
    };

    const SKY_VERTEX = `
      varying vec3 vPos;
      void main() {
        vPos = position;
        vec4 mvPosition = modelViewMatrix * vec4(position, 1.0);
        gl_Position = projectionMatrix * mvPosition;
      }
    `;
    const SKY_FRAGMENT = `
      uniform vec3 topColor;
      uniform vec3 horizonColor;
      uniform vec3 sunColor;
      uniform vec3 sunDirection;
      varying vec3 vPos;
      void main() {
        vec3 dir = normalize(vPos);
        float h = smoothstep(-0.05, 0.34, dir.y);
        vec3 col = mix(horizonColor, topColor, h);
        float sun = pow(max(dot(dir, normalize(sunDirection)), 0.0), 170.0);
        col += sunColor * sun * 0.9;
        float haze = pow(max(0.0, 1.0 - abs(dir.y) * 2.8), 3.0);
        col = mix(col, horizonColor, haze * 0.18);
        gl_FragColor = vec4(col, 1.0);
      }
    `;

    function initRenderer() {
      if (renderer) return;
      if (!canvas) throw new Error('3D canvas missing');
      renderer = new THREE.WebGLRenderer({
        canvas, antialias: true, alpha: false, powerPreference: 'high-performance',
        // Keep the last completed frame available to the compositor. Large
        // BVR scenes otherwise briefly presented half-cleared buffers.
        preserveDrawingBuffer: true
      });
      renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 1.6));
      renderer.setClearColor(0xdfeef1, 1);
      scene = new THREE.Scene();
      camera = new THREE.PerspectiveCamera(64, 16 / 9, 0.5, 18000);

      hemiLight = new THREE.HemisphereLight('#f3fbff', '#91a48c', 0.82);
      scene.add(hemiLight);
      sunLight = new THREE.DirectionalLight('#fff4d8', 0.95);
      sunLight.position.set(-240, 560, 220);
      scene.add(sunLight);

      skyUniforms = {
        topColor: { value: new THREE.Color('#9fc8db') },
        horizonColor: { value: new THREE.Color('#f3eee0') },
        sunColor: { value: new THREE.Color('#fff0c3') },
        sunDirection: { value: new THREE.Vector3(-0.4, 0.7, 0.35) }
      };
      sky = new THREE.Mesh(
        new THREE.SphereGeometry(8800, 28, 18),
        new THREE.ShaderMaterial({
          uniforms: skyUniforms,
          vertexShader: SKY_VERTEX,
          fragmentShader: SKY_FRAGMENT,
          side: THREE.BackSide,
          depthWrite: false,
          fog: false
        })
      );
      sky.frustumCulled = false;
      scene.add(sky);

      if (previewCanvas) initPreview();
      resize();
    }

    function resize() {
      if (!renderer || !canvas) return;
      const rect = canvas.getBoundingClientRect();
      const w = Math.max(1, Math.round(rect.width));
      const h = Math.max(1, Math.round(rect.height));
      if (canvas.width !== Math.round(w * renderer.getPixelRatio()) ||
          canvas.height !== Math.round(h * renderer.getPixelRatio())) {
        renderer.setSize(w, h, false);
      }
      if (camera) {
        const aspect = w / h;
        if (Math.abs(camera.aspect - aspect) > 0.0001) {
          camera.aspect = aspect;
          camera.updateProjectionMatrix();
        }
      }
    }

    function setPalette(themeKey) {
      const p = PALETTES[themeKey] || PALETTES.range;
      if (scene && scene.fog) {
        scene.fog.color.set(p.fog);
        scene.fog.density = 0.00014;
      } else {
        scene.fog = new THREE.FogExp2(p.fog, 0.00014);
      }
      renderer.setClearColor(p.fog, 1);
      if (skyUniforms) {
        skyUniforms.topColor.value.set(p.skyTop);
        skyUniforms.horizonColor.value.set(p.skyHorizon);
        skyUniforms.sunColor.value.set(p.sun);
        skyUniforms.sunDirection.value.set(p.sunDirection[0], p.sunDirection[1], p.sunDirection[2]).normalize();
      }
      if (hemiLight) {
        hemiLight.color.set(p.hemi);
        hemiLight.groundColor.set(p.groundLight);
      }
      if (sunLight) sunLight.color.set(p.sun);
      return p;
    }

    function clearRoot(root) {
      if (!root) return;
      root.traverse(obj => {
        if (obj.geometry) obj.geometry.dispose();
        if (obj.material) {
          const mats = Array.isArray(obj.material) ? obj.material : [obj.material];
          for (const m of mats) {
            if (m.userData && m.userData.shared) continue;
            if (m.map && m.userData && m.userData.ownMap) m.map.dispose();
            m.dispose();
          }
        }
      });
      if (root.parent) root.parent.remove(root);
    }

    function clearWorld() {
      if (!scene) return;
      if (worldRoot) clearRoot(worldRoot);
      if (fxRoot) clearRoot(fxRoot);
      if (playerVisual) {
        clearRoot(playerVisual.root);
        playerVisual = null;
      }
      for (const [, vis] of entityVisuals) {
        if (vis.root.parent) vis.root.parent.remove(vis.root);
        clearRoot(vis.root);
      }
      for (const [, vis] of groundVisuals) {
        if (vis.parent) vis.parent.remove(vis);
        clearRoot(vis);
      }
      for (const [, vis] of missileVisuals) {
        if (vis.root.parent) vis.root.parent.remove(vis.root);
        clearRoot(vis.root);
      }
      for (const [, vis] of flareVisuals) {
        if (vis.sprite.parent) vis.sprite.parent.remove(vis.sprite);
        if (vis.mat) vis.mat.dispose();
      }
      if (playerBulletLine) {
        scene.remove(playerBulletLine);
        playerBulletLine.geometry.dispose();
        playerBulletLine.material.dispose();
        playerBulletLine = null;
      }
      if (enemyBulletLine) {
        scene.remove(enemyBulletLine);
        enemyBulletLine.geometry.dispose();
        enemyBulletLine.material.dispose();
        enemyBulletLine = null;
      }
      if (groundTexture) { groundTexture.dispose(); groundTexture = null; }
      if (entityRoot) {
        scene.remove(entityRoot);
        entityRoot = null;
      }
      entityVisuals.clear();
      groundVisuals.clear();
      missileVisuals.clear();
      flareVisuals.clear();
      effects.length = 0;
      clouds.length = 0;
      activeGame = null;
      worldRoot = null;
      fxRoot = null;
      cameraReady = false;
      cameraOrbitYaw = cameraOrbitPitch = 0;
      cameraOrbitTargetYaw = cameraOrbitTargetPitch = 0;
      cameraZoom = 1;
      zoomHoldActive = false;
      zoomHoldAmount = 0;
      cameraRoll = 0;
      turretView = false;
    }

    function makeCloudLayer(p) {
      const group = new THREE.Group();
      // BVR is a clear long-range engagement; big white cloud sprites passing
      // through the chase camera looked like white flashes.
      if (activeGame && activeGame.mode === 'bvr') return group;
      const rnd = mulberry32(7341 + (activeGame ? activeGame.def.theme.length : 1));
      for (let i = 0; i < 56; i++) {
        const mat = new THREE.SpriteMaterial({
          map: cloudTexture, color: p.cloud,
          transparent: true, opacity: 0.3 + rnd() * 0.32,
          depthWrite: false, fog: true
        });
        const sprite = new THREE.Sprite(mat);
        const size = 190 + rnd() * 470;
        sprite.scale.set(size, size * (0.28 + rnd() * 0.22), 1);
        sprite.position.set(
          (rnd() * worldWidth - worldWidth * 0.5) * 1.35,
          180 + rnd() * 920,
          (rnd() * worldHeight - worldHeight * 0.5) * 1.35
        );
        sprite.material.rotation = rnd() * TAU;
        group.add(sprite);
        clouds.push({ sprite, drift: 1.5 + rnd() * 3 });
      }
      return group;
    }

    let mapObstaclesGroup = null;
    function setMapObstacles(list) {
      if (mapObstaclesGroup) {
        mapObstaclesGroup.removeFromParent();
        mapObstaclesGroup = null;
      }
      if (!scene || !Array.isArray(list) || !list.length) return;
      const group = new THREE.Group();
      group.name = 'map-obstacles';
      for (const o of list) {
        if (!o || !o.type || o.colliderOnly) continue;
        const h = Math.max(1.5, (o.height || 300) * ALT_SCALE);
        const x = worldX(o.x);
        const z = worldZ(o.y);
        const obj = new THREE.Group();
        if (o.type === 'building') {
          const w = Math.max(3, (o.radius || 20) * 1.45);
          const body = new THREE.Mesh(
            new THREE.BoxGeometry(w, h, w),
            new THREE.MeshLambertMaterial({ color: o.color || '#a8a89d' })
          );
          body.position.y = h * 0.5;
          obj.add(body);
          const roof = new THREE.Mesh(
            new THREE.BoxGeometry(w * 0.6, Math.max(0.5, h * 0.06), w * 0.6),
            new THREE.MeshLambertMaterial({ color: '#7e847e' })
          );
          roof.position.y = h + 0.3;
          obj.add(roof);
        } else if (o.type === 'tree') {
          const trunk = new THREE.Mesh(
            new THREE.CylinderGeometry(0.7, 1.1, Math.max(2, h * 0.4), 5),
            new THREE.MeshLambertMaterial({ color: '#5b4b36' })
          );
          trunk.position.y = Math.max(2, h * 0.4) * 0.5;
          obj.add(trunk);
          const crown = new THREE.Mesh(
            new THREE.ConeGeometry(Math.max(2.5, (o.radius || 6) * 0.8), Math.max(4, h * 0.8), 6),
            new THREE.MeshLambertMaterial({ color: o.color || '#3f6640' })
          );
          crown.position.y = Math.max(2, h * 0.4) + Math.max(4, h * 0.8) * 0.5;
          obj.add(crown);
        } else if (o.type === 'mountain') {
          const peak = new THREE.Mesh(
            new THREE.ConeGeometry(Math.max(35, (o.radius || 200) * 1.2), h, 6),
            new THREE.MeshLambertMaterial({ color: o.color || '#888a7e', flatShading: true })
          );
          peak.position.y = h * 0.5;
          peak.rotation.y = (o.x + o.y) * 0.01;
          obj.add(peak);
          const cap = new THREE.Mesh(
            new THREE.ConeGeometry(Math.max(12, (o.radius || 200) * 0.38), h * 0.26, 6),
            new THREE.MeshLambertMaterial({ color: '#e8ece4', flatShading: true })
          );
          cap.position.y = h * 0.87;
          obj.add(cap);
        } else {
          const rock = new THREE.Mesh(
            new THREE.DodecahedronGeometry(Math.max(3, o.radius || 12), 0),
            new THREE.MeshLambertMaterial({ color: o.color || '#7d7b70', flatShading: true })
          );
          rock.scale.y = Math.max(0.5, h / Math.max(6, (o.radius || 12) * 1.2));
          rock.position.y = h * 0.25;
          obj.add(rock);
        }
        obj.position.set(x, 0, z);
        group.add(obj);
      }
      (worldRoot || scene).add(group);
      mapObstaclesGroup = group;
    }

    function addMountains(group, themeKey) {
      const rnd = mulberry32(8103 + themeKey.length * 17);
      const isOcean = themeKey === 'ocean';
      const mountainMat = {
        range:['#729070','#8aa17f'],
        ocean:['#6a8b79','#839b80'],
        desert:['#a68f6a','#c0a985'],
        snow:['#b6c8c8','#dce6e2']
      }[themeKey] || ['#8aa17f','#b0bd98'];
      const islandCoords = [[1030,610],[1620,1190],[420,1230],[2050,430]];
      const count = isOcean ? islandCoords.length : 12;
      for (let i = 0; i < count; i++) {
        let x, z, h, radius;
        if (isOcean) {
          const c = islandCoords[i];
          x = c[0];
          z = c[1];
          h = 22 + rnd() * 32;
          radius = 58 + rnd() * 70;
        } else {
          const angle = rnd() * TAU;
          const dist = 480 + rnd() * 720;
          x = worldWidth * 0.5 + Math.cos(angle) * dist;
          z = worldHeight * 0.5 + Math.sin(angle) * dist;
          h = themeKey === 'snow' ? 44 + rnd() * 90 : 22 + rnd() * 55;
          radius = 70 + rnd() * 120;
        }
        const color = pick(mountainMat);
        const base = new THREE.Mesh(
          new THREE.ConeGeometry(radius, h, 6),
          material(color, { roughness: 0.8, flatShading: true })
        );
        base.position.set(worldX(x), h * 0.5 - 0.5, worldZ(z));
        base.rotation.y = rnd() * TAU;
        group.add(base);
        if (themeKey === 'snow') {
          const cap = new THREE.Mesh(
            new THREE.ConeGeometry(radius * 0.34, h * 0.34, 6),
            material('#edf4f1', { roughness: 0.9 })
          );
          cap.position.set(worldX(x), h * 0.84, worldZ(z));
          cap.rotation.y = base.rotation.y;
          group.add(cap);
        }
        if (isOcean) {
          const beach = new THREE.Mesh(
            new THREE.CylinderGeometry(radius + 5, radius + 9, 1.2, 12),
            material('#c9b98e', { roughness: 0.9 })
          );
          beach.position.set(worldX(x), 0.6, worldZ(z));
          group.add(beach);
        }
      }
    }

    function buildWorld(g) {
      clearWorld();
      activeGame = g;
      elapsed = 0;
      scene.fog = new THREE.FogExp2('#e1ece9', 0.00014);
      const p = setPalette(g.def.theme);
      const groundTint = GROUND_TINT[g.def.theme] || '#c7d2c4';
      worldRoot = new THREE.Group();
      scene.add(worldRoot);

      // A huge base plane avoids an empty void outside the textured play area.
      const base = new THREE.Mesh(
        new THREE.PlaneGeometry(16000, 16000),
        new THREE.MeshLambertMaterial({ color: groundTint })
      );
      base.rotation.x = -Math.PI / 2;
      base.position.y = -1.4;
      worldRoot.add(base);

      groundTexture = new THREE.CanvasTexture(g.terrain);
      groundTexture.minFilter = THREE.LinearMipmapLinearFilter;
      groundTexture.magFilter = THREE.LinearFilter;
      groundTexture.anisotropy = Math.min(8, renderer.capabilities.getMaxAnisotropy());
      groundTexture.wrapS = THREE.RepeatWrapping;
      groundTexture.wrapT = THREE.RepeatWrapping;
      groundTexture.repeat.set(3, 3);
      groundTexture.generateMipmaps = true;
      const groundGeo = new THREE.PlaneGeometry(worldWidth * 3, worldHeight * 3, 1, 1);
      groundGeo.rotateX(-Math.PI / 2);
      const groundMat = new THREE.MeshLambertMaterial({ map: groundTexture, color: groundTint });
      const ground = new THREE.Mesh(groundGeo, groundMat);
      ground.position.y = 0;
      worldRoot.add(ground);

      const worldProps = new THREE.Group();
      worldRoot.add(worldProps);
      if (g.def.theme !== 'city' && g.def.theme !== 'plains') addMountains(worldProps, g.def.theme);
      const cloudGroup = makeCloudLayer(p);
      worldRoot.add(cloudGroup);

      entityRoot = new THREE.Group();
      scene.add(entityRoot);
      fxRoot = new THREE.Group();
      scene.add(fxRoot);

      const maxBulletVerts = 900;
      playerBulletPositions = new Float32Array(maxBulletVerts * 3);
      enemyBulletPositions = new Float32Array(maxBulletVerts * 3);
      playerBulletGeo = new THREE.BufferGeometry();
      playerBulletAttr = new THREE.BufferAttribute(playerBulletPositions, 3);
      playerBulletGeo.setAttribute('position', playerBulletAttr);
      playerBulletGeo.setDrawRange(0, 0);
      playerBulletLine = new THREE.LineSegments(playerBulletGeo, new THREE.LineBasicMaterial({
        color: '#fff0b5', transparent: true, opacity: 0.95,
        depthWrite: false, blending: THREE.AdditiveBlending
      }));
      playerBulletLine.frustumCulled = false;
      scene.add(playerBulletLine);

      enemyBulletGeo = new THREE.BufferGeometry();
      enemyBulletAttr = new THREE.BufferAttribute(enemyBulletPositions, 3);
      enemyBulletGeo.setAttribute('position', enemyBulletAttr);
      enemyBulletGeo.setDrawRange(0, 0);
      enemyBulletLine = new THREE.LineSegments(enemyBulletGeo, new THREE.LineBasicMaterial({
        color: '#f0a28d', transparent: true, opacity: 0.9,
        depthWrite: false, blending: THREE.AdditiveBlending
      }));
      enemyBulletLine.frustumCulled = false;
      scene.add(enemyBulletLine);

      playerVisual = createAircraftModel(g.aircraft, true);
      playerVisual.root.position.set(worldX(g.player.x), worldY(g.player.alt), worldZ(g.player.y));
      attachHitGlow(playerVisual, '#ffb39a');
      scene.add(playerVisual.root);

      cameraReady = false;
      cameraOrbitYaw = cameraOrbitPitch = 0;
      cameraOrbitTargetYaw = cameraOrbitTargetPitch = 0;
      cameraZoom = 1;
      zoomHoldActive = false;
      zoomHoldAmount = 0;
      cameraRoll = 0;
      turretView = false;
      updateCamera(0, true);
      resize();
    }

    /* ------------------------------------------------------------------ */
    /* Effects                                                            */
    /* ------------------------------------------------------------------ */
    function addEffectSprite(texture, color, x, y, z, opts = {}) {
      if (!fxRoot) return null;
      const mat = new THREE.SpriteMaterial({
        map: texture,
        color,
        transparent: true,
        opacity: opts.opacity !== undefined ? opts.opacity : 0.9,
        depthWrite: false,
        blending: opts.additive ? THREE.AdditiveBlending : THREE.NormalBlending
      });
      const sprite = new THREE.Sprite(mat);
      sprite.position.set(x, y, z);
      const size = opts.size || 5;
      sprite.scale.set(size, size, 1);
      fxRoot.add(sprite);
      const effect = {
        sprite, mat,
        vx: opts.vx || 0, vy: opts.vy || 0, vz: opts.vz || 0,
        life: opts.life || 0.8, maxLife: opts.life || 0.8,
        baseOpacity: opts.opacity !== undefined ? opts.opacity : 0.9,
        grow: opts.grow !== undefined ? opts.grow : 1.3,
        startSize: size, gravity: opts.gravity || 0
      };
      effects.push(effect);
      if (effects.length > 220) {
        const old = effects.shift();
        if (old.sprite.parent) old.sprite.parent.remove(old.sprite);
        old.mat.dispose();
      }
      return effect;
    }

    function spawnExplosion(x, y, alt, scale = 1, kind = 'air') {
      if (!activeGame || !fxRoot) return;
      const px = worldX(x);
      const pz = worldZ(y);
      const py = worldY(alt);
      const ground = kind === 'ground';
      const n = Math.round(7 + 8 * scale);
      for (let i = 0; i < n; i++) {
        const a = rand(0, TAU);
        const sp = rand(5, 24) * scale;
        addEffectSprite(glowTexture, ground ? pick(['#ffd184','#ffb26a','#ef8c66']) : pick(['#fff0b0','#ffd184','#ff9f73']),
          px, py + rand(-1, 3), pz,
          {
            vx: Math.cos(a) * sp, vy: rand(1, 13) * scale, vz: Math.sin(a) * sp,
            life: rand(0.35, 0.8) * Math.min(1.4, scale),
            size: rand(3, 7) * scale, grow: 2.2,
            opacity: 0.9, additive: true, gravity: 5
          }
        );
      }
      for (let i = 0; i < 5 + scale * 3; i++) {
        const a = rand(0, TAU);
        addEffectSprite(smokeTexture, ground ? '#766c58' : '#8c9992',
          px, py + rand(-1, 4), pz,
          {
            vx: Math.cos(a) * rand(1, 6), vy: rand(1, 6), vz: Math.sin(a) * rand(1, 6),
            life: rand(0.9, 1.8) * Math.min(1.3, scale),
            size: rand(4, 8) * scale, grow: 2.2,
            opacity: 0.35, additive: false, gravity: 0.4
          }
        );
      }
      addEffectSprite(glowTexture, '#fff5d2', px, py + 2, pz, {
        life: 0.18, size: 12 * scale, grow: 2, opacity: 0.9, additive: true
      });
    }

    function spawnHitSpark(x, y, alt, scale = 1) {
      if (!activeGame || !fxRoot) return;
      const px = worldX(x);
      const pz = worldZ(y);
      const py = worldY(alt);
      for (let i = 0; i < 5; i++) {
        const a = rand(0, TAU);
        addEffectSprite(sparkTexture, pick(['#fff3ba','#ffd173','#ff9e63']),
          px, py, pz, {
            vx: Math.cos(a) * rand(4, 18) * scale, vy: rand(1, 8) * scale,
            vz: Math.sin(a) * rand(4, 18) * scale,
            life: rand(0.12, 0.32), size: rand(0.8, 2.2) * scale,
            grow: 0.8, opacity: 0.95, additive: true, gravity: 6
          }
        );
      }
      addEffectSprite(glowTexture, '#fff6ce', px, py, pz, {
        life: 0.1, size: 3.5 * scale, grow: 1.6, opacity: 0.85, additive: true
      });
    }

    function spawnFlakBurst(x, y, alt) {
      if (!activeGame || !fxRoot) return;
      const px = worldX(x);
      const pz = worldZ(y);
      const py = worldY(alt);
      for (let i = 0; i < 5; i++) {
        addEffectSprite(glowTexture, pick(['#f8dba1','#f2ba7f','#ef9f74']), px, py, pz, {
          vx: rand(-8, 8), vy: rand(-2, 6), vz: rand(-8, 8),
          life: rand(0.3, 0.55), size: rand(2, 4.5), grow: 1.5, additive: true
        });
      }
      addEffectSprite(smokeTexture, '#777568', px, py, pz, {
        life: 0.9, size: 8, grow: 2.4, opacity: 0.3
      });
    }

    function spawnMissileTrail(m) {
      addEffectSprite(smokeTexture, '#e4e5dd',
        worldX(m.x), worldY(m.alt), worldZ(m.y), {
          vx: rand(-1, 1), vy: rand(0.2, 1.6), vz: rand(-1, 1),
          life: rand(0.4, 0.8), size: rand(1.6, 3.2), grow: 2.1,
          opacity: 0.32, additive: false
        }
      );
    }

    function spawnDroneTrail(e) {
      addEffectSprite(smokeTexture, '#d9dfd8',
        worldX(e.x - Math.cos(e.heading) * 5), worldY(e.alt), worldZ(e.y - Math.sin(e.heading) * 5), {
          life: rand(0.3, 0.55), size: rand(1.2, 2.2), grow: 1.8, opacity: 0.22
        }
      );
    }

    function updateEffects(dt) {
      for (let i = effects.length - 1; i >= 0; i--) {
        const fx = effects[i];
        fx.life -= dt;
        if (fx.life <= 0) {
          if (fx.sprite.parent) fx.sprite.parent.remove(fx.sprite);
          fx.mat.dispose();
          effects.splice(i, 1);
          continue;
        }
        fx.vy -= fx.gravity * dt;
        fx.sprite.position.x += fx.vx * dt;
        fx.sprite.position.y += fx.vy * dt;
        fx.sprite.position.z += fx.vz * dt;
        fx.vx *= Math.pow(0.96, dt * 60);
        fx.vz *= Math.pow(0.96, dt * 60);
        const t = 1 - fx.life / fx.maxLife;
        const size = fx.startSize * (1 + t * (fx.grow - 1));
        fx.sprite.scale.set(size, size, 1);
        fx.mat.opacity = fx.baseOpacity * (1 - t) * (1 - t * 0.25);
      }
    }

    /* ------------------------------------------------------------------ */
    /* 3D aircraft / ship / missile presentation                           */
    /* ------------------------------------------------------------------ */
    function syncAircraftVisual(vis, entity, dt, isPlayer = false) {
      if (!vis || !entity) return;
      const x = entity.x;
      const z = entity.y;
      vis.root.position.set(worldX(x), worldY(entity.alt), worldZ(z));
      vis.root.rotation.y = -entity.heading;
      const turnDelta = wrapAngle(entity.heading - (vis.lastHeading || entity.heading));
      vis.lastHeading = entity.heading;
      const derivedBank = clamp((turnDelta / Math.max(0.008, dt)) * 0.36, -0.9, 0.9);
      if (isPlayer) {
        vis.bank = lerp(vis.bank, entity.bank || 0, 1 - Math.exp(-dt * 7.5));
        const playerPitch = entity.aimPitch !== undefined ? entity.aimPitch : (entity.vs || 0) / 3600;
        vis.pitch = lerp(vis.pitch, clamp(playerPitch, -1.5, 0.8), 1 - Math.exp(-dt * 5));
      } else {
        vis.bank = lerp(vis.bank, derivedBank, 1 - Math.exp(-dt * 5.5));
        vis.pitch = lerp(vis.pitch, clamp(Math.sin(vis.time * 0.7) * 0.035, -0.08, 0.08), 1 - Math.exp(-dt * 2.5));
      }
      vis.attitude.rotation.set(vis.bank, 0, vis.pitch);
      vis.time += dt;
      if (vis.propellers && vis.propellers.length) {
        const spin = 20 + (entity.speed || 200) * 0.11;
        for (const prop of vis.propellers) prop.rotation.x += spin * dt;
      } else if (vis.propeller) {
        const spin = 20 + (entity.speed || 200) * 0.11;
        vis.propeller.rotation.x += spin * dt;
      }
      for (let i = 0; i < vis.exhausts.length; i++) {
        const glow = vis.exhausts[i];
        const strong = entity.ab || (isPlayer === false && entity.evadeTimer > 0);
        glow.material.opacity = strong ? 0.88 : 0.22;
        glow.scale.set(strong ? 1.9 : 1, strong ? 1.9 : 1, 1);
      }
      if (vis.hitGlow) {
        const flash = clamp((entity.hitFlash || 0) * 2.6, 0, 0.9);
        vis.hitGlow.material.opacity = flash;
        const s = 6 + flash * 8;
        vis.hitGlow.scale.set(s, s, 1);
      }
      if (vis.trailTimer === undefined) vis.trailTimer = rand(0, 0.12);
      vis.trailTimer -= dt;
      if (vis.trailTimer <= 0) {
        const heavy = !!entity.ab || (entity.engineHealth !== undefined && entity.engineHealth < 65);
        vis.trailTimer = isPlayer ? (heavy ? 0.075 : 0.16) : 0.2;
        const bx = entity.x - Math.cos(entity.heading) * 7.5;
        const by = entity.y - Math.sin(entity.heading) * 7.5;
        addEffectSprite(smokeTexture, isPlayer ? '#f5f5ea' : '#ddd6ca',
          worldX(bx), worldY(entity.alt), worldZ(by), {
            vx: -Math.cos(entity.heading) * 2.2,
            vy: 0.1,
            vz: -Math.sin(entity.heading) * 2.2,
            life: rand(0.35, 0.65), size: rand(1.1, 2.2),
            grow: 2.1, opacity: isPlayer ? 0.16 : 0.12
          }
        );
      }
      if (vis.missileStores && vis.missileStores.length) {
        const ammo = isPlayer ? (entity.missiles || 0) : (entity.missileCount || 0);
        for (let i = 0; i < vis.missileStores.length; i++) {
          vis.missileStores[i].visible = i < ammo;
        }
      }
      if (vis.bombStores && vis.bombStores.length) {
        const bombs = isPlayer ? (entity.bombs || 0) : 0;
        for (let i = 0; i < vis.bombStores.length; i++) {
          vis.bombStores[i].visible = i < bombs;
        }
      }
      if (entity.modules) {
        if (vis.moduleTimer === undefined) vis.moduleTimer = rand(0, 0.16);
        vis.moduleTimer -= dt;
        if (vis.moduleTimer <= 0) {
          vis.moduleTimer = 0.1;
          const engine = entity.modules.engine ? entity.modules.engine.hp / Math.max(1, entity.modules.engine.max) : 1;
          const wing = entity.modules.wing ? entity.modules.wing.hp / Math.max(1, entity.modules.wing.max) : 1;
          const tail = entity.modules.tail ? entity.modules.tail.hp / Math.max(1, entity.modules.tail.max) : 1;
          const backX = entity.x - Math.cos(entity.heading) * 8;
          const backY = entity.y - Math.sin(entity.heading) * 8;
          const sideX = Math.cos(entity.heading + Math.PI / 2);
          const sideY = Math.sin(entity.heading + Math.PI / 2);
          if (engine < 0.58) {
            addEffectSprite(smokeTexture, engine < 0.2 ? '#3c3934' : '#6c6b62',
              worldX(backX), worldY(entity.alt) + 0.5, worldZ(backY), {
                vx: -Math.cos(entity.heading) * rand(2, 6), vy: rand(0.4, 2),
                vz: -Math.sin(entity.heading) * rand(2, 6),
                life: rand(0.7, 1.5), size: rand(2.2, 4.8), grow: 2.5,
                opacity: engine < 0.2 ? 0.55 : 0.32
              }
            );
          }
          if (engine < 0.22 && Math.random() < 0.55) {
            addEffectSprite(glowTexture, pick(['#ffb45f','#ff7f51']),
              worldX(backX), worldY(entity.alt), worldZ(backY), {
                vx: -Math.cos(entity.heading) * rand(1, 4), vy: rand(0.2, 1.5),
                vz: -Math.sin(entity.heading) * rand(1, 4),
                life: rand(0.15, 0.35), size: rand(1.5, 3), grow: 1.4,
                opacity: 0.8, additive: true
              }
            );
          }
          if (wing < 0.42) {
            for (let i = 0; i < 2; i++) {
              const side = i === 0 ? 1 : -1;
              addEffectSprite(sparkTexture, pick(['#ffd58a','#ffb36d','#eef4db']),
                worldX(entity.x + sideX * side * 4), worldY(entity.alt), worldZ(entity.y + sideY * side * 4), {
                  vx: sideX * side * rand(2, 7), vy: rand(-1, 2),
                  vz: sideY * side * rand(2, 7),
                  life: rand(0.15, 0.35), size: rand(0.8, 1.8), grow: 0.7,
                  opacity: 0.8, additive: true
                }
              );
            }
          }
          if (tail < 0.35 && Math.random() < 0.3) {
            addEffectSprite(smokeTexture, '#6f6a61', worldX(backX), worldY(entity.alt), worldZ(backY), {
              vx: rand(-2, 2), vy: 1.2, vz: rand(-2, 2),
              life: 0.8, size: 2.6, grow: 2, opacity: 0.28
            });
          }
        }
      }
    }

    function attachHitGlow(vis, color) {
      const mat = new THREE.SpriteMaterial({
        map: glowTexture, color, transparent: true, opacity: 0,
        depthWrite: false, blending: THREE.AdditiveBlending
      });
      const sprite = new THREE.Sprite(mat);
      sprite.scale.set(6, 6, 1);
      vis.attitude.add(sprite);
      vis.hitGlow = sprite;
    }

    function ensureEnemyVisual(e) {
      let vis = entityVisuals.get(e);
      if (!vis) {
        const visPlane = e.aircraft || activeGame.aircraft;
        vis = e.kind === 'drone' ? createDroneModel(visPlane) : createAircraftModel(visPlane, false);
        if (e.kind === 'drone') vis.root.scale.setScalar(0.9);
        attachHitGlow(vis, '#ffd2ac');
        scene.add(vis.root);
        entityVisuals.set(e, vis);
      }
      return vis;
    }

    function ensureGroundVisual(gv) {
      let vis = groundVisuals.get(gv);
      if (!vis) {
        vis = createGroundModel(gv.type, gv.hasMissileRack !== false);
        vis.scale.setScalar(gv.naval ? 2.4 : 2.8);
        scene.add(vis);
        groundVisuals.set(gv, vis);
      }
      return vis;
    }

    function createMissileVisual(friendly) {
      const group = new THREE.Group();
      const body = new THREE.Mesh(
        new THREE.CylinderGeometry(0.12, 0.12, 2.4, 6),
        material(friendly ? '#eef2e9' : '#efd2c9', { metalness: 0.2, roughness: 0.5 })
      );
      body.rotation.z = Math.PI / 2;
      const nose = new THREE.Mesh(new THREE.ConeGeometry(0.12, 0.55, 6),
        material(friendly ? '#8dc6b8' : '#e39a8d'));
      nose.position.x = 1.45;
      nose.rotation.z = -Math.PI / 2;
      const tail = new THREE.Mesh(new THREE.BoxGeometry(0.45, 0.04, 0.7),
        material('#5b6768'));
      tail.position.x = -1.0;
      tail.rotation.y = Math.PI / 4;
      group.add(body, nose, tail);
      const glowMat = new THREE.SpriteMaterial({
        map: glowTexture, color: friendly ? '#ffd89b' : '#ffad91',
        transparent: true, opacity: 0.9, depthWrite: false, blending: THREE.AdditiveBlending
      });
      const glow = new THREE.Sprite(glowMat);
      glow.position.x = -1.55;
      glow.scale.set(3.2, 3.2, 1);
      group.add(glow);
      group.userData.glow = glow;
      return group;
    }

    function updateBulletLines() {
      let pi = 0;
      let ei = 0;
      for (const b of activeGame.bullets) {
        const arr = b.side === 'player' ? playerBulletPositions : enemyBulletPositions;
        let idx = b.side === 'player' ? pi : ei;
        if (idx + 6 > arr.length) continue;
        arr[idx] = worldX(b.prevX);
        arr[idx + 1] = worldY(b.prevAlt !== undefined ? b.prevAlt : b.alt);
        arr[idx + 2] = worldZ(b.prevY);
        arr[idx + 3] = worldX(b.x);
        arr[idx + 4] = worldY(b.alt);
        arr[idx + 5] = worldZ(b.y);
        idx += 6;
        if (b.side === 'player') pi = idx; else ei = idx;
      }
      if (playerBulletGeo) {
        playerBulletAttr.needsUpdate = true;
        playerBulletGeo.setDrawRange(0, pi / 3);
        playerBulletLine.visible = pi > 0;
      }
      if (enemyBulletGeo) {
        enemyBulletAttr.needsUpdate = true;
        enemyBulletGeo.setDrawRange(0, ei / 3);
        enemyBulletLine.visible = ei > 0;
      }
    }

    function syncCombatVisuals(dt) {
      const liveMissiles = new Set(activeGame.missiles);
      for (const m of activeGame.missiles) {
        let vis = missileVisuals.get(m);
        if (!vis) {
          vis = {
            root: createMissileVisual(m.side === 'player'),
            trail: 0
          };
          scene.add(vis.root);
          missileVisuals.set(m, vis);
        }
        vis.root.position.set(worldX(m.x), worldY(m.alt), worldZ(m.y));
        vis.root.rotation.y = -m.heading;
        vis.trail -= dt;
        if (vis.trail <= 0 && !activeGame.outcome) {
          vis.trail = 0.055;
          spawnMissileTrail(m);
        }
      }
      for (const [m, vis] of missileVisuals) {
        if (!liveMissiles.has(m)) {
          clearRoot(vis.root);
          missileVisuals.delete(m);
        }
      }

      const liveFlares = new Set(activeGame.flares);
      for (const f of activeGame.flares) {
        let vis = flareVisuals.get(f);
        if (!vis) {
          const mat = new THREE.SpriteMaterial({
            map: glowTexture, color: '#ffe08c', transparent: true, opacity: 1,
            depthWrite: false, blending: THREE.AdditiveBlending
          });
          const sprite = new THREE.Sprite(mat);
          sprite.scale.set(3.2, 3.2, 1);
          scene.add(sprite);
          vis = { sprite, mat, trail: 0 };
          flareVisuals.set(f, vis);
        }
        vis.sprite.position.set(worldX(f.x), worldY(f.alt), worldZ(f.y));
        vis.sprite.material.opacity = 0.45 + Math.abs(Math.sin(f.life * 19 + f.phase)) * 0.55;
        vis.trail -= dt;
        if (vis.trail <= 0) {
          vis.trail = 0.09;
          addEffectSprite(smokeTexture, '#cac3b2',
            worldX(f.x), worldY(f.alt), worldZ(f.y), {
              vy: 1.1, life: 0.7, size: 2.1, grow: 2.4, opacity: 0.25
            }
          );
        }
      }
      for (const [f, vis] of flareVisuals) {
        if (!liveFlares.has(f)) {
          if (vis.sprite.parent) vis.sprite.parent.remove(vis.sprite);
          vis.mat.dispose();
          flareVisuals.delete(f);
        }
      }
      updateBulletLines();
    }

    /* ------------------------------------------------------------------ */
    /* Camera, entity sync and frame render                                */
    /* ------------------------------------------------------------------ */
    const tmpForward = new THREE.Vector3();
    const tmpUp = new THREE.Vector3();
    const tmpTarget = new THREE.Vector3();
    const tmpLook = new THREE.Vector3();
    const tmpVec = new THREE.Vector3();
    const tmpProject = new THREE.Vector3();
    const camShake = new THREE.Vector3();

    function setCameraOrbit(yaw, pitch, snap = false) {
      cameraOrbitTargetYaw = clamp(Number(yaw) || 0, -Math.PI, Math.PI);
      cameraOrbitTargetPitch = clamp(Number(pitch) || 0, -0.7, 0.7);
      if (snap) {
        cameraOrbitYaw = cameraOrbitTargetYaw;
        cameraOrbitPitch = cameraOrbitTargetPitch;
      }
    }

    function zoomBy(delta) {
      cameraZoom = clamp(cameraZoom + (Number(delta) || 0), 0.72, 1.7);
      return cameraZoom;
    }

    function setZoomHold(active) {
      zoomHoldActive = !!active;
    }

    function setTurretView(active) {
      turretView = !!active;
    }

    function updateCamera(dt, snap = false) {
      if (!activeGame || !camera) return;
      const orbitK = snap ? 1 : 1 - Math.exp(-Math.max(0, dt) * 9);
      cameraOrbitYaw = lerp(cameraOrbitYaw, cameraOrbitTargetYaw, orbitK);
      cameraOrbitPitch = lerp(cameraOrbitPitch, cameraOrbitTargetPitch, orbitK);
      const zoomK = snap ? 1 : 1 - Math.exp(-Math.max(0, dt) * 10);
      zoomHoldAmount = lerp(zoomHoldAmount, zoomHoldActive ? 1 : 0, zoomK);
      const effectiveZoom = cameraZoom * (1 - zoomHoldAmount * 0.3);
      const p = activeGame.player;
      const camYaw = p.heading + cameraOrbitYaw;
      const viz = (activeGame.aircraft && activeGame.aircraft.visual) || {};
      const baseBack = viz.cameraBack || 24;
      const back = (baseBack + clamp(((p.speed || 0) - 300) * 0.026, 0, 6) + (p.ab ? 2 : 0)) * effectiveZoom;
      const lookAhead = (10 + Math.max(0, baseBack - 24) * 0.25) * (0.92 + effectiveZoom * 0.08);
      const planeX = worldX(p.x);
      const planeY = worldY(p.alt);
      const planeZ = worldZ(p.y);
      // Put the camera on the nose line so screen center is always the nose
      // and the reticle. This is the view the mouse is steering.
      const nosePitch = clamp(p.aimPitch !== undefined ? p.aimPitch : (p.vs || 0) / 3600, -1.5, 0.8);
      const camPitch = clamp(nosePitch + cameraOrbitPitch, -1.5, 0.9);
      const cp = Math.cos(camPitch);
      const sp = Math.sin(camPitch);
      const dirX = Math.cos(camYaw) * cp;
      const dirY = sp;
      const dirZ = Math.sin(camYaw) * cp;
      tmpForward.set(dirX, dirY, dirZ);
      // Classic chase camera behind and above the aircraft.
      const groundMode = activeGame.mode === 'strike' || activeGame.mode === 'sea';
      const camFx = Math.cos(camYaw);
      const camFz = Math.sin(camYaw);
      tmpForward.set(camFx, 0, camFz);
      const lookDown = groundMode ? 6 : 0.5;
      const up = (viz.cameraUp || 8.4) * effectiveZoom;
      tmpTarget.set(planeX - camFx * back, planeY + up, planeZ - camFz * back);
      tmpLook.set(
        planeX + camFx * lookAhead,
        planeY - lookDown - cameraOrbitPitch * 36 * effectiveZoom,
        planeZ + camFz * lookAhead
      );
      if (activeGame.shake > 0.02 && activeGame.mode !== 'bvr') {
        const s = Math.min(4.5, activeGame.shake) * 0.18;
        camShake.set(rand(-s, s), rand(-s * 0.5, s * 0.5), rand(-s, s));
      } else {
        camShake.set(0, 0, 0);
      }
      if (snap || !cameraReady) {
        cameraPos.copy(tmpTarget);
        cameraLook.copy(tmpLook);
        cameraReady = true;
      } else {
        const camRate = turretView ? 24 : 5.5;
        const k = 1 - Math.exp(-dt * camRate);
        cameraPos.lerp(tmpTarget, k);
        cameraLook.lerp(tmpLook, k);
      }
      camera.position.copy(cameraPos).add(camShake);
      camera.position.y = Math.max(3, camera.position.y);
      const targetRoll = clamp(p.bank || 0, -0.8, 0.8) * 0.12;
      cameraRoll = snap ? targetRoll : lerp(cameraRoll, targetRoll, 1 - Math.exp(-dt * 6));
      tmpUp.set(0, 1, 0).applyAxisAngle(tmpForward, cameraRoll);
      camera.up.copy(tmpUp);
      camera.lookAt(cameraLook);
    }

    function syncPlayer(dt) {
      if (!playerVisual || !activeGame) return;
      const p = activeGame.player;
      playerVisual.root.visible = !!p.alive;
      if (!p.alive) return;
      syncAircraftVisual(playerVisual, p, dt, true);
    }

    function syncEntities(dt) {
      if (!activeGame) return;
      const liveEnemies = new Set();
      for (const e of activeGame.enemies) {
        if (!e || e.dead) continue;
        liveEnemies.add(e);
        const vis = ensureEnemyVisual(e);
        syncAircraftVisual(vis, e, dt, false);
        if (e.kind === 'drone' && Math.random() < dt * 4) spawnDroneTrail(e);
      }
      for (const [e, vis] of entityVisuals) {
        if (!liveEnemies.has(e)) {
          if (vis.root.parent) vis.root.parent.remove(vis.root);
          clearRoot(vis.root);
          entityVisuals.delete(e);
        }
      }

      const liveGround = new Set();
      for (const gv of activeGame.ground) {
        if (!gv || gv.dead) continue;
        liveGround.add(gv);
        const vis = ensureGroundVisual(gv);
        vis.position.set(worldX(gv.x), 0, worldZ(gv.y));
        if (gv.naval) {
          vis.rotation.y = -gv.heading;
          const turret = vis.userData.turret;
          if (turret) turret.rotation.y = gv.heading - gv.turretAngle;
          vis.userData.wakeTimer = (vis.userData.wakeTimer || 0) - dt;
          if (vis.userData.wakeTimer <= 0) {
            vis.userData.wakeTimer = 0.14;
            const off = gv.radius * 1.5 + 4;
            addEffectSprite(smokeTexture, '#edf9f6',
              worldX(gv.x - Math.cos(gv.heading) * off),
              0.9,
              worldZ(gv.y - Math.sin(gv.heading) * off),
              {
                vx: -Math.cos(gv.heading) * 1.5, vy: 0.1, vz: -Math.sin(gv.heading) * 1.5,
                life: 1.15, size: rand(3.5, 5.2), grow: 2.4, opacity: 0.32
              }
            );
          }
        } else {
          vis.rotation.y = -gv.heading || 0;
          const turret = vis.userData.turret;
          if (turret) turret.rotation.y = gv.heading - gv.turretAngle;
        }
      }
      for (const [gv, vis] of groundVisuals) {
        if (!liveGround.has(gv)) {
          if (vis.parent) vis.parent.remove(vis);
          clearRoot(vis);
          groundVisuals.delete(gv);
        }
      }
    }

    function updateClouds(dt) {
      if (!activeGame) return;
      const halfW = worldWidth * 0.6;
      const halfH = worldHeight * 0.6;
      for (const c of clouds) {
        if (!c || !c.sprite) continue;
        c.sprite.position.x += c.drift * dt;
        if (c.sprite.position.x > halfW) c.sprite.position.x = -halfW;
        if (c.sprite.position.z > halfH) c.sprite.position.z = -halfH;
      }
    }

    function renderGame(g, dt) {
      if (!g) return;
      if (!renderer) initRenderer();
      if (activeGame !== g) buildWorld(g);
      resize();
      const safeDt = Math.min(0.05, Math.max(0, dt || 0));
      elapsed += safeDt;
      syncPlayer(safeDt);
      syncEntities(safeDt);
      syncCombatVisuals(safeDt);
      updateEffects(safeDt);
      updateClouds(safeDt);
      updateCamera(safeDt);
      if (sky) sky.position.copy(camera.position);
      camera.updateMatrixWorld();
      renderer.render(scene, camera);
    }

    function project(x, alt, y) {
      if (!camera || !activeGame) return { x: 0, y: 0, visible: false, behind: true };
      tmpProject.set(worldX(x), worldY(alt), worldZ(y));
      const toPoint = tmpVec.copy(tmpProject).sub(camera.position);
      camera.getWorldDirection(tmpForward);
      const dot = toPoint.dot(tmpForward);
      tmpProject.project(camera);
      const sx = (tmpProject.x * 0.5 + 0.5) * viewWidth;
      const sy = (-tmpProject.y * 0.5 + 0.5) * viewHeight;
      return {
        x: sx, y: sy,
        ndcX: tmpProject.x, ndcY: tmpProject.y, ndcZ: tmpProject.z,
        visible: dot > 0 && tmpProject.z > -1 && tmpProject.z < 1,
        onScreen: dot > 0 && Math.abs(tmpProject.x) <= 1 && Math.abs(tmpProject.y) <= 1,
        behind: dot <= 0
      };
    }

    /* ------------------------------------------------------------------ */
    /* Aircraft selection preview                                          */
    /* ------------------------------------------------------------------ */
    function initPreview() {
      if (!previewCanvas || previewRenderer) return;
      previewRenderer = new THREE.WebGLRenderer({ canvas: previewCanvas, antialias: true, alpha: true });
      previewRenderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 1.6));
      previewRenderer.setClearColor(0x000000, 0);
      previewScene = new THREE.Scene();
      previewCamera = new THREE.PerspectiveCamera(31, 1.65, 0.1, 120);
      previewCamera.position.set(15.5, 11.5, 19.5);
      previewCamera.lookAt(0, 3.2, 0);
      const hemi = new THREE.HemisphereLight('#f8fcff', '#b7c8c5', 0.68);
      const dir = new THREE.DirectionalLight('#fff4da', 0.92);
      dir.position.set(8, 11, 14);
      const rim = new THREE.DirectionalLight('#c8eef0', 0.46);
      rim.position.set(-12, 4, -7);
      previewScene.add(hemi, dir, rim);
      previewWorld = new THREE.Group();
      previewScene.add(previewWorld);

      const disc = new THREE.Mesh(
        new THREE.CircleGeometry(7.4, 48),
        new THREE.MeshBasicMaterial({ color: '#ffffff', transparent: true, opacity: 0.24, depthWrite: false })
      );
      disc.rotation.x = -Math.PI / 2;
      disc.position.y = 0.2;
      previewWorld.add(disc);
      const shadow = new THREE.Mesh(
        new THREE.CircleGeometry(4.7, 36),
        new THREE.MeshBasicMaterial({ color: '#4b6068', transparent: true, opacity: 0.12, depthWrite: false })
      );
      shadow.rotation.x = -Math.PI / 2;
      shadow.position.y = 0.26;
      shadow.scale.y = 0.36;
      previewWorld.add(shadow);
      const ring = new THREE.Mesh(
        new THREE.RingGeometry(6.25, 6.34, 52),
        new THREE.MeshBasicMaterial({ color: '#9bb7b2', transparent: true, opacity: 0.5, side: THREE.DoubleSide })
      );
      ring.rotation.x = -Math.PI / 2;
      ring.position.y = 0.28;
      previewWorld.add(ring);
      previewWorld.userData.ring = ring;
      previewWorld.userData.disc = disc;
      if (previewAircraft) setPreviewAircraft(previewAircraft);
    }

    function setPreviewAircraft(plane) {
      if (!plane) return;
      previewAircraft = plane;
      if (!previewRenderer || !previewWorld) return;
      if (previewPlane) {
        previewWorld.remove(previewPlane.root);
        clearRoot(previewPlane.root);
        previewPlane = null;
      }
      previewTime = 0;
      previewPlane = createAircraftModel(plane, true);
      previewPlane.root.rotation.y = 0.65;
      previewWorld.add(previewPlane.root);
      previewPlane.root.position.set(0, 0, 0);
      const box = new THREE.Box3().setFromObject(previewPlane.root);
      const size = box.getSize(new THREE.Vector3());
      const center = box.getCenter(new THREE.Vector3());
      const footprint = Math.max(size.x, size.z, size.y * 1.5, 3.2);
      const fit = Math.min(1.5, 11.5 / footprint);
      previewPlane.root.scale.setScalar(fit);
      previewPlane.root.position.set(
        -center.x * fit,
        3.45 - center.y * fit,
        -center.z * fit
      );
      previewPlane.root.userData.baseY = previewPlane.root.position.y;
      const color = new THREE.Color((plane.visual && plane.visual.accent) || '#7caaa0');
      if (previewWorld.userData.ring) previewWorld.userData.ring.material.color.copy(color);
      if (previewWorld.userData.disc) previewWorld.userData.disc.material.color.copy(color).lerp(new THREE.Color('#ffffff'), 0.72);
    }

    function renderPreview(dt) {
      if (!previewRenderer || !previewScene || !previewCamera) initPreview();
      if (!previewRenderer || !previewScene || !previewCamera || !previewPlane) return;
      const rect = previewCanvas.getBoundingClientRect();
      if (rect.width < 4 || rect.height < 4) return;
      const w = Math.round(rect.width);
      const h = Math.round(rect.height);
      if (previewCanvas.width !== Math.round(w * previewRenderer.getPixelRatio()) ||
          previewCanvas.height !== Math.round(h * previewRenderer.getPixelRatio())) {
        previewRenderer.setSize(w, h, false);
        previewCamera.aspect = w / h;
        previewCamera.updateProjectionMatrix();
      }
      previewTime += Math.min(dt, 0.05);
      const plane = previewPlane;
      const baseY = plane.root.userData.baseY || 3.45;
      plane.root.position.y = baseY + Math.sin(previewTime * 1.2) * 0.08;
      plane.root.rotation.y = 0.56 + Math.sin(previewTime * 0.42) * 0.48;
      plane.pitch = Math.sin(previewTime * 0.8) * 0.035;
      plane.bank = Math.sin(previewTime * 0.65) * 0.045;
      plane.attitude.rotation.set(plane.bank, 0, plane.pitch);
      plane.time += dt;
      if (plane.propellers && plane.propellers.length) {
        for (const prop of plane.propellers) prop.rotation.x += 19 * dt;
      } else if (plane.propeller) {
        plane.propeller.rotation.x += 19 * dt;
      }
      for (const glow of plane.exhausts) {
        glow.material.opacity = 0.2 + Math.sin(previewTime * 6 + glow.position.z) * 0.06;
      }
      previewRenderer.render(previewScene, previewCamera);
    }

    function setWorldSize(w, h) {
      worldWidth = Number(w) || 4000;
      worldHeight = Number(h) || 4000;
      if (camera) {
        camera.far = worldWidth > 5000 ? 60000 : 18000;
        camera.updateProjectionMatrix();
      }
    }

    function start(g) {
      initRenderer();
      activeGame = g;
      buildWorld(g);
    }

    function clear() {
      clearWorld();
    }

    return {
      init() { initRenderer(); },
      resize,
      setWorldSize,
      start,
      renderGame,
      renderPreview,
      setPreviewAircraft,
      setCameraOrbit,
      zoomBy,
      setZoomHold,
      setTurretView,
      setMapObstacles,
      getCameraZoom: () => cameraZoom,
      getZoomHold: () => zoomHoldAmount,
      spawnHitSpark,
      project,
      spawnExplosion,
      spawnFlak: spawnFlakBurst,
      clear,
      hasWebGL: () => !!renderer
    };
  };
})();

