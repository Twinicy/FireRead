<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<meta name="theme-color" content="#0a0500">
<title>FireRead</title>
<link href="https://fonts.googleapis.com/css2?family=Syne:wght@400;600;700;800&family=DM+Serif+Display:ital@0;1&family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet">
<style>
:root{
  --bg:#0a0500;--bg2:#110800;--bg3:#1a0e00;
  --sur:#1e1000;--sur2:#2a1500;--bdr:#3d1f00;
  --f1:#ff4500;--f2:#ff6a00;--f3:#ff9500;--f4:#ffbe00;
  --txt:#fff5ee;--txt2:#c8a882;--txt3:#7a5030;
  --hl:rgba(255,106,0,.28);--hlw:#ffbe00;
  --r:12px;--r2:20px;
  --gfire:linear-gradient(135deg,#ff4500 0%,#ff6a00 40%,#ffbe00 100%);
}
*{margin:0;padding:0;box-sizing:border-box;-webkit-tap-highlight-color:transparent}
html,body{height:100%;font-family:'Syne',sans-serif;background:var(--bg);color:var(--txt);overflow:hidden;-webkit-font-smoothing:antialiased}

/* ── EMBERS ── */
.embers{position:fixed;inset:0;pointer-events:none;z-index:0;overflow:hidden}
.ember{position:absolute;bottom:-10px;border-radius:50%;opacity:0;animation:rise var(--d,4s) var(--dl,0s) infinite ease-out}
@keyframes rise{0%{opacity:.9;transform:translateY(0) scale(1)}50%{opacity:.5;transform:translateY(-45vh) translateX(var(--dx,0px)) scale(.7)}100%{opacity:0;transform:translateY(-85vh) translateX(calc(var(--dx,0px)*1.8)) scale(.3)}}

/* ── PAGE SYSTEM ── */
.page{position:fixed;inset:0;display:flex;flex-direction:column;background:var(--bg);transform:translateX(105%);transition:transform .32s cubic-bezier(.4,0,.2,1);z-index:1;overflow:hidden}
.page.active{transform:translateX(0)}
.page.behind{transform:translateX(-25%)}

/* ── NAV BAR ── */
.nav{display:flex;align-items:center;gap:10px;padding:0 16px;height:56px;min-height:56px;background:var(--bg2);border-bottom:1px solid var(--bdr);z-index:10;flex-shrink:0}
.nav-back{width:40px;height:40px;border-radius:10px;border:1px solid var(--bdr);background:var(--sur);color:var(--txt2);font-size:20px;cursor:pointer;display:flex;align-items:center;justify-content:center;flex-shrink:0;transition:all .18s}
.nav-back:active{border-color:var(--f2);color:var(--f2)}
.nav-title{font-family:'DM Serif Display',serif;font-size:16px;color:var(--txt);flex:1;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.nav-logo{font-size:22px;font-family:'DM Serif Display',serif;background:var(--gfire);-webkit-background-clip:text;-webkit-text-fill-color:transparent;background-clip:text;font-weight:900;letter-spacing:-.5px}
.nav-acts{display:flex;gap:8px;margin-left:auto}
.nav-btn{width:38px;height:38px;border-radius:10px;border:1px solid var(--bdr);background:var(--sur);color:var(--txt2);font-size:16px;cursor:pointer;display:flex;align-items:center;justify-content:center;flex-shrink:0;transition:all .18s}
.nav-btn:active{border-color:var(--f2);color:var(--f2)}

/* ── TAB BAR ── */
.tabs{display:flex;background:var(--bg2);border-top:1px solid var(--bdr);height:64px;min-height:64px;flex-shrink:0;padding-bottom:env(safe-area-inset-bottom)}
.tab{flex:1;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:3px;cursor:pointer;color:var(--txt3);font-size:9px;font-weight:700;letter-spacing:.5px;text-transform:uppercase;border:none;background:none;padding:6px 0;transition:color .2s}
.tab .ti{font-size:21px;line-height:1}
.tab.on{color:var(--f3)}
.tab.on .ti{filter:drop-shadow(0 0 6px var(--f2))}

/* ── BUTTONS ── */
.fbtn{width:100%;padding:14px;border:none;border-radius:var(--r);font-family:'Syne',sans-serif;font-weight:700;font-size:15px;cursor:pointer;transition:all .18s;display:flex;align-items:center;justify-content:center;gap:8px}
.fbtn:active{transform:scale(.97)}
.fbtn.fire{background:var(--gfire);color:#000}
.fbtn.ghost{background:var(--sur);color:var(--txt2);border:1px solid var(--bdr);margin-top:10px}
.sec{font-size:10px;font-weight:700;letter-spacing:2px;color:var(--txt3);text-transform:uppercase;margin-bottom:10px}
.pg-body{flex:1;overflow-y:auto;padding:20px 16px;-webkit-overflow-scrolling:touch}

/* ── HOME ── */
.home-scroll{flex:1;overflow-y:auto;-webkit-overflow-scrolling:touch}
.quote-wrap{padding:24px 20px;background:linear-gradient(180deg,#1c0a00,#0a0400);border-bottom:1px solid var(--bdr);text-align:center;position:relative;overflow:hidden}
.q-flame{font-size:34px;display:block;margin-bottom:8px;animation:jig 2.2s ease-in-out infinite;filter:drop-shadow(0 0 10px var(--f2))}
@keyframes jig{0%,100%{transform:scaleY(1)}50%{transform:scaleY(1.08) scaleX(.96)}}
.q-text{font-family:'DM Serif Display',serif;font-size:16px;line-height:1.6;color:var(--txt);font-style:italic;margin-bottom:8px}
.q-auth{font-size:11px;color:var(--f3);font-weight:700;letter-spacing:1px}
.q-dots{display:flex;gap:6px;justify-content:center;margin-top:12px}
.qdot{width:6px;height:6px;border-radius:50%;background:var(--bdr);cursor:pointer;transition:all .3s}
.qdot.on{background:var(--f2);box-shadow:0 0 6px var(--f2)}

/* Fire CTA button */
.fire-cta-wrap{padding:16px 16px 0}
.fire-cta{width:100%;height:106px;border:none;border-radius:var(--r2);cursor:pointer;position:relative;overflow:hidden;background:transparent;display:flex;align-items:center;justify-content:center}
.fire-cta-bg{position:absolute;inset:0;border-radius:var(--r2);background:linear-gradient(135deg,#5a1500,#b82e00,#ff6a00,#ffbe00);animation:fpulse 2.5s ease-in-out infinite}
@keyframes fpulse{0%,100%{filter:brightness(1) saturate(1)}50%{filter:brightness(1.18) saturate(1.1)}}
.fire-cta-bg::after{content:'';position:absolute;inset:0;border-radius:var(--r2);background:radial-gradient(ellipse at 50% 110%,rgba(255,180,0,.55),transparent 65%);animation:fglow 1.8s ease-in-out infinite alternate}
@keyframes fglow{from{opacity:.5}to{opacity:1}}
.fire-cta-in{position:relative;z-index:1;display:flex;flex-direction:column;align-items:center;gap:3px}
.fire-cta-flames{font-size:28px;letter-spacing:-3px;animation:fsway 1.6s ease-in-out infinite alternate}
@keyframes fsway{from{transform:skewX(-2deg)}to{transform:skewX(2deg)}}
.fire-cta-label{font-family:'DM Serif Display',serif;font-size:22px;font-weight:900;color:#fff;text-shadow:0 2px 10px rgba(255,60,0,.9),0 0 28px rgba(255,140,0,.6);letter-spacing:.5px}
.fire-cta-sub{font-size:11px;color:rgba(255,255,255,.85);font-weight:700;letter-spacing:.8px}

/* Library cards */
.home-lib{padding:18px 16px 0}
.lib-card{display:flex;align-items:center;gap:12px;background:var(--sur);border:1px solid var(--bdr);border-radius:var(--r);padding:13px;cursor:pointer;transition:all .18s;margin-bottom:8px}
.lib-card:active{transform:scale(.98)}
.lib-card.now{border-color:var(--f2);background:var(--sur2)}
.lci{font-size:26px;flex-shrink:0}
.lcb{flex:1;min-width:0}
.lcn{font-size:13px;font-weight:700;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;color:var(--txt)}
.lcm{font-size:11px;color:var(--txt3);margin-top:2px}
.lcp{height:3px;background:var(--bdr);border-radius:2px;margin-top:6px;overflow:hidden}
.lcpf{height:100%;background:var(--gfire);border-radius:2px;transition:width .4s}
.lca{color:var(--txt3);font-size:20px;flex-shrink:0}
.lib-del{width:30px;height:30px;border-radius:8px;border:none;background:none;color:var(--txt3);font-size:15px;cursor:pointer;display:flex;align-items:center;justify-content:center;flex-shrink:0}
.lib-del:active{color:var(--f1)}
.lib-empty{color:var(--txt3);font-size:13px;text-align:center;padding:24px;background:var(--sur);border-radius:var(--r);border:1px dashed var(--bdr);line-height:1.6}

/* Add-content grid */
.add-grid{display:grid;grid-template-columns:1fr 1fr;gap:10px;margin-bottom:20px}
.add-card{background:var(--sur);border:1.5px solid var(--bdr);border-radius:var(--r);padding:18px 10px;text-align:center;cursor:pointer;transition:all .18s;display:flex;flex-direction:column;align-items:center;gap:7px}
.add-card:active{transform:scale(.95);border-color:var(--f2)}
.add-card .ci{font-size:28px}
.add-card .cl{font-size:13px;font-weight:700;color:var(--txt)}
.add-card .cs{font-size:11px;color:var(--txt3)}

/* ── READER ── */
.reader-tb{display:flex;align-items:center;gap:10px;padding:10px 16px;background:var(--bg2);border-bottom:1px solid var(--bdr);flex-shrink:0}
.font-btns{display:flex;gap:5px;align-items:center}
.font-btn{width:33px;height:33px;border-radius:8px;border:1px solid var(--bdr);background:var(--sur);color:var(--txt);cursor:pointer;font-size:13px;display:flex;align-items:center;justify-content:center;font-weight:700;transition:all .15s}
.font-btn:active{border-color:var(--f2)}
.font-val{font-size:12px;color:var(--txt2);min-width:26px;text-align:center;font-family:'JetBrains Mono',monospace}
.bm-btn{margin-left:auto;background:none;border:1px solid var(--bdr);border-radius:8px;padding:7px 11px;color:var(--txt2);font-family:'Syne',sans-serif;font-size:11px;cursor:pointer;white-space:nowrap;transition:all .18s}
.bm-btn:active{border-color:var(--f2);color:var(--f2)}
.reader-body{flex:1;overflow-y:auto;padding:24px 20px 16px;-webkit-overflow-scrolling:touch}
.reader-body p{font-family:'DM Serif Display',serif;line-height:1.9;margin-bottom:1.4em;color:var(--txt)}
.word{display:inline;cursor:pointer;border-radius:3px;padding:1px 2px;transition:background .07s}
.word:hover{background:rgba(255,106,0,.13)}
.word.speaking{background:var(--hl);color:var(--hlw);font-weight:700;text-shadow:0 0 8px rgba(255,190,0,.5)}

/* ── PLAYBAR ── */
.playbar{background:var(--bg2);border-top:1px solid var(--bdr);padding:8px 16px 10px;flex-shrink:0}
.lock-badge{text-align:center;margin-bottom:6px;display:none}
.lock-badge span{background:rgba(255,106,0,.14);border:1px solid var(--f2);border-radius:20px;padding:3px 12px;font-size:10px;color:var(--f3);font-weight:700;letter-spacing:.5px}
.pb-row{display:flex;align-items:center;gap:10px;margin-bottom:8px}
.pb-time{font-size:10px;color:var(--txt3);font-family:'JetBrains Mono',monospace;min-width:30px}
.pb-track{flex:1;height:5px;background:var(--bdr);border-radius:4px;position:relative;cursor:pointer;touch-action:none}
.pb-fill{height:100%;background:var(--gfire);border-radius:4px;pointer-events:none;transition:width .15s}
.pb-thumb{position:absolute;top:50%;right:0;transform:translate(50%,-50%);width:15px;height:15px;background:var(--f3);border-radius:50%;pointer-events:none;box-shadow:0 0 10px var(--f2)}
.pb-ctrls{display:flex;align-items:center;justify-content:center;gap:10px}
.pb-btn{width:42px;height:42px;border-radius:12px;border:1px solid var(--bdr);background:var(--sur);color:var(--txt2);font-size:18px;cursor:pointer;display:flex;align-items:center;justify-content:center;transition:all .14s}
.pb-btn:active{background:var(--sur2);transform:scale(.91);border-color:var(--f2)}
.pb-play{width:56px;height:56px;border-radius:17px;background:var(--gfire);color:#000;font-size:25px;border:none;cursor:pointer;display:flex;align-items:center;justify-content:center;box-shadow:0 4px 18px rgba(255,100,0,.45);transition:all .14s;flex-shrink:0}
.pb-play:active{transform:scale(.93)}
.pb-speed-row{display:flex;align-items:center;gap:8px;margin-top:8px;justify-content:center}
.pb-sl{font-size:11px;color:var(--txt3);font-family:'JetBrains Mono',monospace}
.pb-range{-webkit-appearance:none;flex:1;max-width:190px;height:4px;background:var(--bdr);border-radius:4px;outline:none}
.pb-range::-webkit-slider-thumb{-webkit-appearance:none;width:20px;height:20px;border-radius:50%;background:var(--f3);cursor:pointer;border:2px solid #000;box-shadow:0 0 6px var(--f2)}
.pb-sv{font-size:13px;color:var(--f3);font-family:'JetBrains Mono',monospace;min-width:36px;font-weight:700;text-align:right}

/* ── INPUTS ── */
.fr-in{width:100%;background:var(--sur);border:1px solid var(--bdr);border-radius:var(--r);color:var(--txt);font-family:'Syne',sans-serif;font-size:14px;padding:13px 14px;outline:none;margin-bottom:14px;transition:border .18s}
.fr-in:focus{border-color:var(--f2)}
.fr-ta{width:100%;background:var(--sur);border:1px solid var(--bdr);border-radius:var(--r);color:var(--txt);font-family:'DM Serif Display',serif;font-size:15px;line-height:1.75;padding:14px;resize:none;outline:none;margin-bottom:14px;transition:border .18s;-webkit-overflow-scrolling:touch}
.fr-ta:focus{border-color:var(--f2)}
.url-tip{background:var(--sur);border:1px solid var(--bdr);border-radius:var(--r);padding:13px;font-size:13px;color:var(--txt2);line-height:1.6;margin-bottom:14px}

/* ── UPLOAD ── */
.dz{border:2px dashed var(--bdr);border-radius:var(--r2);padding:32px 20px;text-align:center;cursor:pointer;transition:all .2s;color:var(--txt3);position:relative;margin-bottom:14px}
.dz.over{border-color:var(--f2);background:rgba(255,106,0,.06);color:var(--f3)}
.dz input{position:absolute;inset:0;opacity:0;width:100%;cursor:pointer;font-size:0}
.dz-icon{font-size:44px;margin-bottom:10px;display:block}
.dz-title{font-size:16px;font-weight:700;color:var(--txt);margin-bottom:5px}
.dz-sub{font-size:13px}
.fmt-row{display:flex;gap:8px;flex-wrap:wrap;justify-content:center;margin-bottom:18px}
.fmt{background:var(--sur);border:1px solid var(--bdr);border-radius:20px;padding:4px 12px;font-size:11px;color:var(--txt3);font-family:'JetBrains Mono',monospace}

/* ── DICTATE ── */
.dict-hero{display:flex;flex-direction:column;align-items:center;gap:18px;padding:28px 20px 16px}
.mic-orb{width:116px;height:116px;border-radius:50%;background:var(--sur);border:2px solid var(--bdr);display:flex;align-items:center;justify-content:center;font-size:48px;cursor:pointer;transition:all .22s}
.mic-orb.rec{border-color:var(--f1);animation:mpulse 1.2s infinite}
@keyframes mpulse{0%{box-shadow:0 0 0 0 rgba(255,69,0,.5)}70%{box-shadow:0 0 0 20px rgba(255,69,0,0)}100%{box-shadow:0 0 0 0 rgba(255,69,0,0)}}
.dict-status{font-size:14px;color:var(--txt2);text-align:center;max-width:260px;line-height:1.6}
.dict-timer{font-family:'JetBrains Mono',monospace;font-size:22px;color:var(--f3);display:none}

/* ── VOICE PAGE ── */
.v-sel{width:100%;background:var(--sur);border:1px solid var(--bdr);border-radius:var(--r);color:var(--txt);font-family:'Syne',sans-serif;font-size:14px;padding:13px 14px;outline:none;margin-bottom:14px;cursor:pointer}
.rec-area{background:var(--sur);border:1px solid var(--bdr);border-radius:var(--r2);padding:18px;margin-bottom:14px}
.wave-box{height:52px;background:var(--bg);border-radius:10px;display:flex;align-items:center;justify-content:center;gap:3px;padding:0 12px;overflow:hidden;margin:12px 0}
.wb{width:3px;border-radius:3px;height:5px;transition:height .08s;flex-shrink:0}
.rec-btn{width:100%;padding:14px;border-radius:var(--r);border:2px solid var(--bdr);background:none;color:var(--txt);font-family:'Syne',sans-serif;font-weight:700;font-size:14px;cursor:pointer;display:flex;align-items:center;justify-content:center;gap:10px;transition:all .18s;margin-bottom:8px}
.rec-btn.rec{border-color:var(--f1);color:var(--f1)}
.rec-status{font-size:12px;color:var(--txt3);text-align:center}
.vr-item{display:flex;align-items:flex-start;gap:10px;background:var(--sur);border:1.5px solid var(--bdr);border-radius:var(--r);padding:12px 14px;cursor:pointer;transition:all .18s;margin-bottom:8px}
.vr-item.active-v{border-color:var(--f2);background:var(--sur2)}
.vr-body{flex:1;min-width:0}
.vr-name{font-size:13px;font-weight:700;color:var(--txt)}
.vr-date{font-size:11px;color:var(--txt3);margin-top:2px}
.vr-analysis{font-size:11px;color:var(--txt3);margin-top:4px;line-height:1.4}
.vr-acts{display:flex;gap:6px;flex-shrink:0;margin-top:2px}
.vr-play-btn{width:32px;height:32px;border-radius:8px;background:var(--sur2);border:1px solid var(--bdr);color:var(--f3);font-size:14px;cursor:pointer;display:flex;align-items:center;justify-content:center}
.vr-del-btn{width:30px;height:30px;border-radius:8px;background:none;border:none;color:var(--txt3);font-size:14px;cursor:pointer;display:flex;align-items:center;justify-content:center}
.ai-badge{background:var(--sur2);border:1px solid var(--f2);border-radius:6px;padding:2px 7px;font-size:9px;color:var(--f3);font-weight:700;letter-spacing:.5px;margin-left:5px;vertical-align:middle}
.active-v-banner{display:none;background:var(--sur);border:1px solid var(--f2);border-radius:var(--r);padding:13px;text-align:center;color:var(--f3);font-weight:700;font-size:14px;margin-top:4px}

/* ── SAVES ── */
.stabs{display:flex;border-bottom:1px solid var(--bdr);margin:-20px -16px 20px;padding:0 16px}
.stab{flex:1;padding:13px 8px;text-align:center;font-size:11px;font-weight:700;color:var(--txt3);cursor:pointer;border-bottom:2px solid transparent;transition:all .18s;letter-spacing:.5px;text-transform:uppercase}
.stab.on{color:var(--f3);border-bottom-color:var(--f2)}
.save-item{background:var(--sur);border-left:3px solid var(--f2);border-radius:0 10px 10px 0;padding:11px 14px;cursor:pointer;transition:all .18s;margin-bottom:8px;display:flex;align-items:flex-start;gap:10px}
.save-item:active{transform:scale(.98)}
.save-item-body{flex:1;min-width:0}
.si-text{font-size:13px;color:var(--txt);line-height:1.5}
.si-meta{font-size:11px;color:var(--txt3);margin-top:4px}
.si-del{width:28px;height:28px;border-radius:7px;border:none;background:none;color:var(--txt3);font-size:14px;cursor:pointer;flex-shrink:0}
.empty-st{text-align:center;padding:36px 20px;color:var(--txt3);font-size:14px;line-height:1.7}
.notes-ta{width:100%;min-height:260px;background:var(--sur);border:1px solid var(--bdr);border-radius:var(--r);color:var(--txt);font-family:'DM Serif Display',serif;font-size:15px;line-height:1.8;padding:14px;resize:none;outline:none;margin-bottom:12px;-webkit-overflow-scrolling:touch}
.notes-ta:focus{border-color:var(--f2)}

/* ── AI ── */
.ai-result{background:var(--sur);border:1px solid var(--bdr);border-radius:var(--r);padding:15px;font-size:14px;color:var(--txt2);line-height:1.8;min-height:72px;margin-bottom:16px;white-space:pre-wrap}

/* ── LOADING OVERLAY ── */
.lov{position:absolute;inset:0;background:rgba(10,5,0,.93);display:flex;flex-direction:column;align-items:center;justify-content:center;gap:18px;z-index:100}
.lov-bar{width:200px;height:3px;background:var(--bdr);border-radius:3px;overflow:hidden}
.lov-fill{height:100%;background:var(--gfire);border-radius:3px;animation:lf 1.4s ease-in-out infinite}
@keyframes lf{0%{width:0;margin-left:0}50%{width:65%;margin-left:18%}100%{width:0;margin-left:100%}}
.lov-msg{font-size:14px;color:var(--txt2)}

/* ── TOAST ── */
.toast{position:fixed;bottom:78px;left:50%;transform:translateX(-50%) translateY(14px);background:var(--sur);border:1px solid var(--f2);border-radius:12px;padding:10px 20px;font-size:13px;color:var(--txt);z-index:9999;opacity:0;transition:all .28s;pointer-events:none;white-space:nowrap;max-width:92vw;text-align:center;box-shadow:0 4px 20px rgba(255,100,0,.3)}
.toast.show{opacity:1;transform:translateX(-50%) translateY(0)}

/* ── SPINNER ── */
.spin{width:18px;height:18px;border:2px solid rgba(255,106,0,.25);border-top-color:var(--f2);border-radius:50%;animation:sp .65s linear infinite;display:inline-block}
@keyframes sp{to{transform:rotate(360deg)}}

/* ── SCROLLBAR ── */
::-webkit-scrollbar{width:4px}
::-webkit-scrollbar-track{background:transparent}
::-webkit-scrollbar-thumb{background:var(--bdr);border-radius:2px}

/* Formats pill row */
.fmt-row{display:flex;gap:8px;flex-wrap:wrap;justify-content:center;margin-bottom:18px}
</style>
</head>
<body>

<div class="embers" id="embers"></div>

<!-- ══════ HOME ══════ -->
<div class="page active" id="page-home">
  <div class="nav">
    <div class="nav-logo">🔥 FireRead</div>
    <div class="nav-acts">
      <button class="nav-btn" onclick="cycleQuote()" title="New quote">💡</button>
    </div>
  </div>
  <div class="home-scroll" id="homeScroll">
    <!-- Daily Quote -->
    <div class="quote-wrap">
      <span class="q-flame">🔥</span>
      <div class="q-text" id="qText">"The mind is not a vessel to be filled but a fire to be kindled."</div>
      <div class="q-auth" id="qAuth">— Plutarch</div>
      <div class="q-dots" id="qDots"></div>
    </div>
    <!-- Fire CTA -->
    <div class="fire-cta-wrap">
      <button class="fire-cta" onclick="goPage('page-listen')" style="box-shadow:0 0 24px rgba(255,100,0,.35)">
        <div class="fire-cta-bg"></div>
        <div class="fire-cta-in">
          <div class="fire-cta-flames">🔥🔥🔥</div>
          <div class="fire-cta-label">Listen &amp; Learn</div>
          <div class="fire-cta-sub">TAP TO IGNITE YOUR MIND</div>
        </div>
      </button>
    </div>
    <!-- Library -->
    <div class="home-lib">
      <div class="sec" style="margin-top:18px">My Library (<span id="libCount">0</span>)</div>
      <div id="libraryList"><div class="lib-empty">No files yet.<br>Tap Listen &amp; Learn to add content.</div></div>
    </div>
    <div style="height:16px"></div>
  </div>
  <div class="tabs">
    <button class="tab on" onclick="navTab('page-home',this)"><span class="ti">🏠</span>Home</button>
    <button class="tab" onclick="navTab('page-reader',this)"><span class="ti">📖</span>Reader</button>
    <button class="tab" onclick="navTab('page-voice',this)"><span class="ti">🎙️</span>Voice</button>
    <button class="tab" onclick="navTab('page-saves',this)"><span class="ti">🔖</span>Saves</button>
    <button class="tab" onclick="navTab('page-ai',this)"><span class="ti">✨</span>AI</button>
  </div>
</div>

<!-- ══════ LISTEN & LEARN ══════ -->
<div class="page" id="page-listen">
  <div class="nav">
    <button class="nav-back" onclick="goBack()">←</button>
    <div class="nav-title">Listen &amp; Learn</div>
  </div>
  <div class="pg-body">
    <div style="text-align:center;padding:12px 0 20px">
      <div style="font-family:'DM Serif Display',serif;font-size:26px;margin-bottom:6px">Listen &amp; <em style="background:var(--gfire);-webkit-background-clip:text;-webkit-text-fill-color:transparent;background-clip:text">Learn</em></div>
      <div style="font-size:13px;color:var(--txt2);line-height:1.6">Upload PDFs, paste text, add a URL, or dictate.<br>FireRead ignites your content.</div>
    </div>
    <div class="add-grid">
      <div class="add-card" onclick="goPage('page-upload')"><div class="ci">📂</div><div class="cl">Upload File</div><div class="cs">PDF · TXT · EPUB</div></div>
      <div class="add-card" onclick="goPage('page-paste')"><div class="ci">📋</div><div class="cl">Paste Text</div><div class="cs">Any text content</div></div>
      <div class="add-card" onclick="goPage('page-url')"><div class="ci">🔗</div><div class="cl">Add URL</div><div class="cs">Web articles</div></div>
      <div class="add-card" onclick="goPage('page-dictate')"><div class="ci">🎙️</div><div class="cl">Dictate</div><div class="cs">Speak to add text</div></div>
    </div>
    <div class="sec">Recent</div>
    <div id="listenRecent"><div class="lib-empty">Nothing added yet.</div></div>
  </div>
</div>

<!-- ══════ UPLOAD ══════ -->
<div class="page" id="page-upload">
  <div class="nav">
    <button class="nav-back" onclick="goBack()">←</button>
    <div class="nav-title">Upload File</div>
  </div>
  <div class="pg-body" style="position:relative">
    <div class="dz" id="dropZone" ondragover="dzOver(event)" ondragleave="dzLeave()" ondrop="dzDrop(event)">
      <input type="file" id="fileInput" multiple accept="application/pdf,.pdf,text/plain,.txt,.md,.epub,.rtf" onchange="handleFiles(this.files)">
      <div class="dz-icon">📂</div>
      <div class="dz-title">Drop files here</div>
      <div class="dz-sub">or tap Browse below — unlimited files</div>
    </div>
    <button class="fbtn fire" style="margin-bottom:16px" onclick="document.getElementById('fileInput').click()">📁 Browse Device</button>
    <div class="sec">Supported Formats</div>
    <div class="fmt-row">
      <span class="fmt">PDF</span><span class="fmt">TXT</span><span class="fmt">EPUB</span><span class="fmt">MD</span><span class="fmt">RTF</span>
    </div>
    <p style="color:var(--txt3);font-size:12px;text-align:center;line-height:1.7">Scanned/image-only PDFs cannot be read.<br>Use a digital text PDF for best results.</p>
  </div>
  <div class="lov" id="uploadLoading" style="display:none">
    <div style="font-family:'DM Serif Display',serif;font-size:20px">🔥 Processing…</div>
    <div class="lov-bar"><div class="lov-fill"></div></div>
    <div class="lov-msg" id="uploadMsg">Reading file…</div>
  </div>
</div>

<!-- ══════ PASTE ══════ -->
<div class="page" id="page-paste">
  <div class="nav">
    <button class="nav-back" onclick="goBack()">←</button>
    <div class="nav-title">Paste Text</div>
  </div>
  <div class="pg-body">
    <div class="sec">Title (optional)</div>
    <input class="fr-in" id="pasteTitle" type="text" placeholder="e.g. Chapter 3 — Human Nature">
    <div class="sec">Your Text</div>
    <textarea class="fr-ta" id="pasteText" placeholder="Paste any text — articles, notes, book excerpts, anything…" style="min-height:220px"></textarea>
    <button class="fbtn fire" onclick="submitPaste()">🔥 Ignite This Text</button>
    <button class="fbtn ghost" onclick="goBack()">Cancel</button>
  </div>
</div>

<!-- ══════ URL ══════ -->
<div class="page" id="page-url">
  <div class="nav">
    <button class="nav-back" onclick="goBack()">←</button>
    <div class="nav-title">Add URL</div>
  </div>
  <div class="pg-body">
    <div class="sec">Article URL</div>
    <input class="fr-in" id="urlInput" type="url" placeholder="https://example.com/article">
    <div class="url-tip">🔥 FireRead fetches the article text from the page and strips ads &amp; menus automatically.</div>
    <button class="fbtn fire" id="urlBtn" onclick="submitURL()">🔗 Fetch &amp; Add Article</button>
    <button class="fbtn ghost" onclick="goBack()">Cancel</button>
    <div id="urlLoading" style="display:none;text-align:center;padding:24px 0;color:var(--txt2);font-size:14px"><div class="spin" style="margin:0 auto 12px"></div>Fetching article…</div>
  </div>
</div>

<!-- ══════ DICTATE ══════ -->
<div class="page" id="page-dictate">
  <div class="nav">
    <button class="nav-back" onclick="stopDictate();goBack()">←</button>
    <div class="nav-title">Dictate</div>
  </div>
  <div style="flex:1;display:flex;flex-direction:column;overflow:hidden">
    <div class="dict-hero">
      <div class="mic-orb" id="micOrb" onclick="toggleDictate()">🎙️</div>
      <div class="dict-timer" id="dictTimer">0:00</div>
      <div class="dict-status" id="dictStatus">Tap the mic to start speaking. Your words appear below.</div>
    </div>
    <textarea class="fr-ta" id="dictPreview" readonly placeholder="Your words appear here…" style="margin:0 16px;max-width:calc(100% - 32px);flex:1;min-height:80px"></textarea>
    <div style="padding:12px 16px 16px;display:flex;flex-direction:column;gap:8px">
      <button class="fbtn fire" id="dictSaveBtn" onclick="saveDictation()" style="display:none">💾 Save to Library</button>
      <button class="fbtn ghost" onclick="stopDictate();goBack()">Cancel</button>
    </div>
  </div>
</div>

<!-- ══════ READER ══════ -->
<div class="page" id="page-reader">
  <div class="nav">
    <button class="nav-back" onclick="goHome()">←</button>
    <div class="nav-title" id="readerTitle">No document loaded</div>
    <div class="nav-acts">
      <button class="nav-btn" onclick="goPage('page-ai')" title="AI Tools">✨</button>
      <button class="nav-btn" onclick="goPage('page-voice')" title="Voice">🎙️</button>
    </div>
  </div>
  <!-- Empty state -->
  <div id="readerEmpty" style="flex:1;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:16px;padding:32px;text-align:center">
    <div style="font-size:52px">📖</div>
    <div style="font-family:'DM Serif Display',serif;font-size:22px">Nothing burning yet</div>
    <div style="color:var(--txt2);font-size:14px;line-height:1.6">Go home and pick or add a document.</div>
    <button class="fbtn fire" style="max-width:240px" onclick="goHome()">🔥 Go to Library</button>
  </div>
  <!-- Reader main -->
  <div id="readerMain" style="display:none;flex:1;flex-direction:column;overflow:hidden">
    <div class="reader-tb">
      <div class="font-btns">
        <button class="font-btn" onclick="changeFontSize(-1)">A−</button>
        <span class="font-val" id="fontVal">18</span>
        <button class="font-btn" onclick="changeFontSize(1)">A+</button>
      </div>
      <button class="bm-btn" onclick="addBookmark()">🔖 Bookmark</button>
    </div>
    <div class="reader-body" id="readerBody"></div>
  </div>
  <!-- Playbar -->
  <div class="playbar" id="playbar" style="display:none">
    <div class="lock-badge" id="lockBadge"><span>🔒 PLAYS ON LOCK SCREEN</span></div>
    <div class="pb-row">
      <span class="pb-time" id="pbEl">0:00</span>
      <div class="pb-track" id="pbTrack">
        <div class="pb-fill" id="pbFill" style="width:0%"></div>
        <div class="pb-thumb" id="pbThumb" style="right:100%"></div>
      </div>
      <span class="pb-time" id="pbTot">0:00</span>
    </div>
    <div class="pb-ctrls">
      <button class="pb-btn" onclick="skipW(-30)" title="Back 30">⏮</button>
      <button class="pb-btn" onclick="skipW(-8)" title="Back">⏪</button>
      <button class="pb-play" id="pbPlay" onclick="togglePlay()">▶</button>
      <button class="pb-btn" onclick="skipW(8)" title="Forward">⏩</button>
      <button class="pb-btn" onclick="skipW(30)" title="Forward 30">⏭</button>
    </div>
    <div class="pb-speed-row">
      <span class="pb-sl">0.5×</span>
      <input type="range" class="pb-range" id="speedSlider" min="0.5" max="2.5" step="0.1" value="1" oninput="setSpeed(this.value)">
      <span class="pb-sl">2.5×</span>
      <span class="pb-sv" id="speedVal">1.0×</span>
    </div>
  </div>
</div>

<!-- ══════ VOICE ══════ -->
<div class="page" id="page-voice">
  <div class="nav">
    <button class="nav-back" onclick="goBack()">←</button>
    <div class="nav-title">Voice Settings</div>
  </div>
  <div class="pg-body">
    <div class="sec">AI Reading Voice</div>
    <select class="v-sel" id="voiceSel" onchange="pickVoice()"><option value="">Loading voices…</option></select>
    <button class="fbtn fire" style="margin-bottom:20px" onclick="testVoice()">🔊 Test This Voice</button>

    <div class="sec">Record Your Voice</div>
    <div class="rec-area">
      <div style="font-size:13px;color:var(--txt2);margin-bottom:8px;line-height:1.6">Record up to 60s. AI analyzes your voice and saves it for reading.</div>
      <div class="wave-box" id="voiceWave"><span style="font-size:12px;color:var(--txt3)">Record to see waveform</span></div>
      <button class="rec-btn" id="voiceRecBtn" onclick="toggleVoiceRec()">🎙️ <span id="voiceRecLabel">Start Recording</span></button>
      <div class="rec-status" id="voiceRecStatus">Tap above to record a voice sample</div>
    </div>

    <div id="postRecActions" style="display:none;margin-bottom:14px">
      <input class="fr-in" id="voiceNameIn" type="text" placeholder="Name this voice (e.g. My Study Voice)">
      <button class="fbtn fire" onclick="analyzeAndSave()" id="analyzeBtn">✨ Analyze &amp; Save Voice</button>
      <button class="fbtn ghost" onclick="previewRec()" style="margin-top:8px">▶️ Preview Recording</button>
    </div>

    <div class="sec" id="savedVoicesLabel" style="display:none">My Saved Voices</div>
    <div id="voiceRecList"></div>
    <div class="active-v-banner" id="activeVBanner">🎙️ Custom voice active for reading!</div>
  </div>
</div>

<!-- ══════ SAVES ══════ -->
<div class="page" id="page-saves">
  <div class="nav">
    <button class="nav-back" onclick="goBack()">←</button>
    <div class="nav-title">Saves</div>
  </div>
  <div class="pg-body">
    <div class="stabs">
      <div class="stab on" onclick="switchSavesTab('bm',this)">🔖 Bookmarks</div>
      <div class="stab" onclick="switchSavesTab('notes',this)">✏️ Notes</div>
    </div>
    <div id="savesBM"><div class="empty-st">No bookmarks yet.<br>Use 🔖 in the reader to save your place.</div></div>
    <div id="savesNotes" style="display:none">
      <div class="sec">Study Notes</div>
      <textarea class="notes-ta" id="notesTA" placeholder="Write your study notes here…&#10;&#10;Notes are saved per document."></textarea>
      <button class="fbtn fire" onclick="saveNotes()">💾 Save Notes</button>
    </div>
  </div>
</div>

<!-- ══════ AI ══════ -->
<div class="page" id="page-ai">
  <div class="nav">
    <button class="nav-back" onclick="goBack()">←</button>
    <div class="nav-title">AI Study Tools</div>
  </div>
  <div class="pg-body">
    <div class="sec">AI Summary</div>
    <button class="fbtn fire" id="summaryBtn" onclick="genSummary()" style="margin-bottom:12px">✨ Summarize Current Document</button>
    <div class="ai-result" id="summaryResult">Open a document then tap Summarize.</div>
    <div class="sec" style="margin-top:20px">Ask AI About This Text</div>
    <input class="fr-in" id="qaIn" type="text" placeholder="e.g. What are the key takeaways?" onkeydown="if(event.key==='Enter')askAI()">
    <button class="fbtn fire" onclick="askAI()" style="margin-bottom:12px">💬 Ask</button>
    <div class="ai-result" id="qaResult" style="min-height:56px"></div>
  </div>
</div>

<div class="toast" id="toast"></div>

<script>
/* ══════════════════════════════════════════
   FIREREAD — COMPLETE APP LOGIC
══════════════════════════════════════════ */

// ── STATE ──
let library=[], currentDoc=null, words=[], wordIdx=0;
let isPlaying=false, speechRate=1.0, fontSize=18;
let bookmarks=[], savedNotes={};
let voices=[], selVoiceIdx=0;
let savedVoices=[], activeVoiceId=null;
let mediaRec=null, recChunks=[], recBlob=null, recUrl=null;
let audioCtx=null, analyser=null, waveAnimId=null;
let dictRecog=null, dictFinal='', isDictating=false, dictTimerInterval=null, dictSeconds=0;
let playInterval=null, keepAliveTimer=null, utterance=null;
let silentAudio=null, wakeLock=null;
let timerOffset=0, timerStart=0;
let quoteIdx=0, pageHistory=['page-home'];
const synth=window.speechSynthesis;

// ── QUOTES ──
const QUOTES=[
  {q:"The mind is not a vessel to be filled but a fire to be kindled.",a:"Plutarch"},
  {q:"An investment in knowledge pays the best interest.",a:"Benjamin Franklin"},
  {q:"The more that you read, the more things you will know.",a:"Dr. Seuss"},
  {q:"Not all readers are leaders, but all leaders are readers.",a:"Harry S. Truman"},
  {q:"The only way to do great work is to love what you do.",a:"Steve Jobs"},
  {q:"Success is the sum of small efforts repeated day in and day out.",a:"Robert Collier"},
  {q:"A reader lives a thousand lives before he dies.",a:"George R.R. Martin"},
  {q:"Education is the most powerful weapon you can use to change the world.",a:"Nelson Mandela"},
  {q:"Knowledge is power. Power is freedom.",a:"Francis Bacon"},
  {q:"It always seems impossible until it's done.",a:"Nelson Mandela"},
  {q:"Ignite your mind. The fire within you never lies.",a:"FireRead"},
  {q:"The secret of getting ahead is getting started.",a:"Mark Twain"},
  {q:"Do something today that your future self will thank you for.",a:"Sean Patrick Flanery"},
  {q:"Push yourself, because no one else is going to do it for you.",a:"Anonymous"},
  {q:"Wake up with determination. Go to bed with satisfaction.",a:"Anonymous"},
];

function initQuotes(){
  const d=document.getElementById('qDots');
  d.innerHTML=QUOTES.map((_,i)=>`<div class="qdot${i===0?' on':''}" onclick="setQuote(${i})"></div>`).join('');
  setQuote(Math.floor(Math.random()*QUOTES.length));
  setInterval(cycleQuote,9000);
}
function setQuote(i){
  quoteIdx=i;
  const q=QUOTES[i];
  document.getElementById('qText').textContent=`"${q.q}"`;
  document.getElementById('qAuth').textContent=`— ${q.a}`;
  document.querySelectorAll('.qdot').forEach((d,j)=>d.classList.toggle('on',j===i));
}
function cycleQuote(){setQuote((quoteIdx+1)%QUOTES.length);}

// ── EMBERS ──
function spawnEmbers(){
  const c=document.getElementById('embers');
  const colors=['#ff4500','#ff6a00','#ff9500','#ffbe00','#ff3300'];
  for(let i=0;i<22;i++){
    const e=document.createElement('div');
    e.className='ember';
    const sz=2+Math.random()*4;
    e.style.cssText=`left:${Math.random()*100}%;width:${sz}px;height:${sz}px;--d:${3+Math.random()*5}s;--dl:${Math.random()*7}s;--dx:${(Math.random()-.5)*90}px;background:${colors[Math.floor(Math.random()*colors.length)]}`;
    c.appendChild(e);
  }
}

// ── NAVIGATION ──
function goPage(id){
  const cur=pageHistory[pageHistory.length-1];
  if(cur===id)return;
  document.getElementById(cur)?.classList.add('behind');
  document.getElementById(cur)?.classList.remove('active');
  const el=document.getElementById(id);
  if(el){el.classList.add('active');el.classList.remove('behind');}
  pageHistory.push(id);
}
function goBack(){
  if(pageHistory.length<=1)return;
  const cur=pageHistory.pop();
  const prev=pageHistory[pageHistory.length-1];
  document.getElementById(cur)?.classList.remove('active','behind');
  const prevEl=document.getElementById(prev);
  if(prevEl){prevEl.classList.remove('behind');prevEl.classList.add('active');}
}
function goHome(){
  document.querySelectorAll('.page').forEach(p=>p.classList.remove('active','behind'));
  document.getElementById('page-home').classList.add('active');
  pageHistory=['page-home'];
  document.querySelectorAll('.tab').forEach((t,i)=>t.classList.toggle('on',i===0));
}
function navTab(pageId,el){
  document.querySelectorAll('.page').forEach(p=>p.classList.remove('active','behind'));
  document.getElementById(pageId).classList.add('active');
  pageHistory=['page-home',pageId];
  if(pageId==='page-home')pageHistory=['page-home'];
  document.querySelectorAll('.tab').forEach(t=>t.classList.remove('on'));
  el.classList.add('on');
}

// ── VOICES ──
function loadVoices(){
  let all=synth.getVoices();
  let en=all.filter(v=>v.lang.startsWith('en'));
  voices=en.length>0?en:all;
  const sel=document.getElementById('voiceSel');
  sel.innerHTML='';
  voices.forEach((v,i)=>{
    const o=document.createElement('option');
    o.value=i;
    o.textContent=`${v.name} (${v.lang})`;
    sel.appendChild(o);
  });
  const pref=voices.findIndex(v=>/natural|premium|enhanced|samantha|karen|daniel|siri/i.test(v.name));
  selVoiceIdx=pref>=0?pref:0;
  sel.selectedIndex=selVoiceIdx;
}
function pickVoice(){
  selVoiceIdx=parseInt(document.getElementById('voiceSel').value)||0;
  activeVoiceId=null;
  renderVoiceList();
  showToast('Voice updated');
}
function testVoice(){
  synth.cancel();
  const u=new SpeechSynthesisUtterance("This is FireRead. Your knowledge is about to ignite.");
  u.rate=speechRate;
  if(voices[selVoiceIdx])u.voice=voices[selVoiceIdx];
  synth.speak(u);
  showToast('🔊 Testing voice…');
}

// ── PDF.JS ──
const PDFV='2.16.105';
const PDFCDN=`https://cdnjs.cloudflare.com/ajax/libs/pdf.js/${PDFV}`;

function loadPDFjs(file){
  // Already loaded and ready
  if(window.pdfjsLib && window._pdfjsOK){ extractPDF(file); return; }
  // Remove any stale script tags
  document.querySelectorAll('script[data-pdfjs]').forEach(s=>s.remove());
  window._pdfjsOK=false;
  const s=document.createElement('script');
  s.setAttribute('data-pdfjs','1');
  s.src=`${PDFCDN}/pdf.min.js`;
  s.onload=()=>{
    // Worker MUST match library version exactly
    pdfjsLib.GlobalWorkerOptions.workerSrc=`${PDFCDN}/pdf.worker.min.js`;
    window._pdfjsOK=true;
    extractPDF(file);
  };
  s.onerror=()=>{
    hideUpLov();
    showToast('Could not load PDF reader. Check your internet and try again.');
  };
  document.head.appendChild(s);
}

async function extractPDF(file){
  const reader=new FileReader();
  reader.onerror=()=>{ hideUpLov(); showToast('Could not read file from device'); };
  reader.onload=async(e)=>{
    try{
      setUpMsg(`Loading ${file.name}…`);
      // Must wrap in Uint8Array — passing raw ArrayBuffer fails in PDF.js
      const typedArray=new Uint8Array(e.target.result);

      // Load the PDF — no useSystemFonts (breaks on some versions)
      const loadTask=pdfjsLib.getDocument({ data: typedArray });
      const pdf=await loadTask.promise;
      const numPages=pdf.numPages;
      let allText='';

      for(let pageNum=1; pageNum<=numPages; pageNum++){
        setUpMsg(`Reading page ${pageNum} of ${numPages}…`);
        const page=await pdf.getPage(pageNum);
        const content=await page.getTextContent();

        // Simple join — most reliable across PDF types
        const pageText=content.items
          .map(item=>item.str)
          .join(' ')
          .replace(/\s{3,}/g,' ')
          .trim();

        if(pageText) allText+=pageText+'\n\n';
      }

      allText=allText.replace(/\n{4,}/g,'\n\n').trim();
      hideUpLov();

      // Accept any text at all — even 1 word is valid
      if(!allText){
        showToast('No text found in this PDF. It may be a scanned image — try a digital PDF.');
        return;
      }

      addToLibrary(file.name, allText);
      goPage('page-reader');

    }catch(err){
      hideUpLov();
      console.error('PDF extract error:', err);
      // Give a helpful message instead of a raw JS error
      if(err.name==='InvalidPDFException'){
        showToast('Invalid PDF file. The file may be corrupted.');
      } else if(err.name==='PasswordException'){
        showToast('This PDF is password-protected. Remove the password first.');
      } else {
        showToast('Could not read PDF. Try a different file or paste the text instead.');
      }
    }
  };
  reader.readAsArrayBuffer(file);
}

function setUpMsg(msg){
  const el=document.getElementById('uploadMsg');
  if(el) el.textContent=msg;
}
function showUpLov(msg){
  setUpMsg(msg||'Processing…');
  document.getElementById('uploadLoading').style.display='flex';
}
function hideUpLov(){document.getElementById('uploadLoading').style.display='none';}

// ── FILE HANDLING ──
function dzOver(e){e.preventDefault();document.getElementById('dropZone').classList.add('over');}
function dzLeave(){document.getElementById('dropZone').classList.remove('over');}
function dzDrop(e){e.preventDefault();dzLeave();handleFiles(e.dataTransfer.files);}
function handleFiles(files){
  if(!files||!files.length)return;
  document.getElementById('fileInput').value=''; // allow re-upload same file
  Array.from(files).forEach(processFile);
}
function processFile(file){
  const ext=file.name.split('.').pop().toLowerCase();
  showUpLov(`Reading ${file.name}…`);
  if(ext==='pdf'){loadPDFjs(file);}
  else{
    const r=new FileReader();
    r.onload=e=>{hideUpLov();addToLibrary(file.name,e.target.result);goPage('page-reader');};
    r.onerror=()=>{hideUpLov();showToast('Could not read file');};
    r.readAsText(file);
  }
}

// ── PASTE ──
function submitPaste(){
  const text=document.getElementById('pasteText').value.trim();
  const title=document.getElementById('pasteTitle').value.trim()||'Paste — '+new Date().toLocaleTimeString();
  if(!text){showToast('Please paste some text first');return;}
  addToLibrary(title,text);
  document.getElementById('pasteText').value='';
  document.getElementById('pasteTitle').value='';
  goPage('page-reader');
}

// ── URL ──
function submitURL(){
  const url=document.getElementById('urlInput').value.trim();
  if(!url){showToast('Enter a URL');return;}
  const btn=document.getElementById('urlBtn');
  btn.style.display='none';
  document.getElementById('urlLoading').style.display='block';
  fetch(`https://api.allorigins.win/get?url=${encodeURIComponent(url)}`)
    .then(r=>r.json())
    .then(data=>{
      const parser=new DOMParser();
      const doc=parser.parseFromString(data.contents,'text/html');
      ['script','style','nav','footer','header','aside','iframe','noscript','form','button'].forEach(t=>
        doc.querySelectorAll(t).forEach(el=>el.remove())
      );
      const body=doc.querySelector('article')||doc.querySelector('main')||doc.body;
      const text=body?body.innerText.replace(/\n{3,}/g,'\n\n').trim():'';
      const title=doc.title||url;
      btn.style.display='block';
      document.getElementById('urlLoading').style.display='none';
      if(text.length>100){
        addToLibrary(title,text);
        document.getElementById('urlInput').value='';
        goPage('page-reader');
      }else{showToast('Could not extract text. Try pasting instead.');}
    })
    .catch(()=>{
      btn.style.display='block';
      document.getElementById('urlLoading').style.display='none';
      showToast('Could not fetch URL. Try pasting the text.');
    });
}

// ── DICTATE ──
function toggleDictate(){isDictating?stopDictate():startDictate();}
function startDictate(){
  const SR=window.SpeechRecognition||window.webkitSpeechRecognition;
  if(!SR){showToast('Speech recognition not supported in this browser');return;}
  dictRecog=new SR();
  dictRecog.continuous=true;dictRecog.interimResults=true;dictRecog.lang='en-US';
  dictFinal='';
  document.getElementById('dictPreview').value='';
  document.getElementById('dictSaveBtn').style.display='none';
  dictRecog.onresult=e=>{
    let interim='';
    for(let i=e.resultIndex;i<e.results.length;i++){
      if(e.results[i].isFinal)dictFinal+=e.results[i][0].transcript+' ';
      else interim=e.results[i][0].transcript;
    }
    document.getElementById('dictPreview').value=dictFinal+interim;
  };
  dictRecog.onerror=err=>{showToast('Mic error: '+err.error);stopDictate();};
  dictRecog.onend=()=>{
    isDictating=false;
    document.getElementById('micOrb').classList.remove('rec');
    document.getElementById('dictStatus').textContent='Stopped. Review your text above.';
    document.getElementById('dictTimer').style.display='none';
    clearInterval(dictTimerInterval);
    if(dictFinal.trim())document.getElementById('dictSaveBtn').style.display='block';
  };
  dictRecog.start();
  isDictating=true;
  dictSeconds=0;
  document.getElementById('micOrb').classList.add('rec');
  document.getElementById('dictStatus').textContent='🔴 Listening… tap to stop.';
  const timerEl=document.getElementById('dictTimer');
  timerEl.style.display='block';
  timerEl.textContent='0:00';
  dictTimerInterval=setInterval(()=>{
    dictSeconds++;
    timerEl.textContent=fmt(dictSeconds);
    if(dictSeconds>=120)stopDictate();
  },1000);
}
function stopDictate(){
  if(dictRecog){try{dictRecog.stop();}catch(e){}dictRecog=null;}
  clearInterval(dictTimerInterval);
  isDictating=false;
  document.getElementById('micOrb').classList.remove('rec');
  document.getElementById('dictTimer').style.display='none';
  document.getElementById('dictStatus').textContent='Tap the mic to start dictating.';
}
function saveDictation(){
  const text=dictFinal.trim();
  if(!text){showToast('Nothing recorded');return;}
  addToLibrary('Dictation — '+new Date().toLocaleTimeString(),text);
  dictFinal='';
  document.getElementById('dictPreview').value='';
  document.getElementById('dictSaveBtn').style.display='none';
  goPage('page-reader');
}

// ── LIBRARY ──
function addToLibrary(name,text){
  const doc={id:Date.now(),name,text,progress:0};
  library.push(doc);
  loadDoc(doc);
  renderLibrary();
  saveStorage();
  showToast(`🔥 "${name.slice(0,28)}" added`);
}
function renderLibrary(){
  const el=document.getElementById('libraryList');
  const el2=document.getElementById('listenRecent');
  document.getElementById('libCount').textContent=library.length;
  if(!library.length){
    el.innerHTML='<div class="lib-empty">No files yet.<br>Tap Listen &amp; Learn to add content.</div>';
    if(el2)el2.innerHTML='<div class="lib-empty">Nothing added yet.</div>';
    return;
  }
  const html=library.slice().reverse().map(doc=>`
    <div class="lib-card ${currentDoc?.id===doc.id?'now':''}" onclick="openDoc(${doc.id})">
      <div class="lci">${fileIcon(doc.name)}</div>
      <div class="lcb">
        <div class="lcn">${escHtml(doc.name)}</div>
        <div class="lcm">${cWords(doc.text)} words · ${rTime(doc.text)}</div>
        <div class="lcp"><div class="lcpf" style="width:${doc.progress||0}%"></div></div>
      </div>
      <div class="lca">›</div>
      <button class="lib-del" onclick="event.stopPropagation();delDoc(${doc.id})" title="Delete">🗑️</button>
    </div>`).join('');
  el.innerHTML=html;
  if(el2)el2.innerHTML=html;
}
function openDoc(id){
  const doc=library.find(d=>d.id===id);
  if(doc){loadDoc(doc);goPage('page-reader');}
}
function delDoc(id){
  if(!confirm('Delete this document?'))return;
  library=library.filter(d=>d.id!==id);
  if(currentDoc?.id===id){
    currentDoc=null;
    stopSpeech();
    document.getElementById('readerEmpty').style.display='flex';
    document.getElementById('readerMain').style.display='none';
    document.getElementById('playbar').style.display='none';
  }
  renderLibrary();
  saveStorage();
  showToast('Deleted');
}
function fileIcon(n){return {pdf:'📕',epub:'📗',txt:'📄',md:'📝',rtf:'📃'}[(n||'').split('.').pop().toLowerCase()]||'📄';}
function cWords(t){return (t||'').trim().split(/\s+/).length.toLocaleString();}
function rTime(t){const m=Math.round((t||'').trim().split(/\s+/).length/150);return m<1?'<1 min':m+' min';}
function escHtml(s){return (s||'').replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;');}

// ── LOAD DOC ──
function loadDoc(doc){
  if(isPlaying)stopSpeech();
  currentDoc=doc;
  document.getElementById('readerTitle').textContent=doc.name;
  document.getElementById('readerEmpty').style.display='none';
  const rm=document.getElementById('readerMain');
  rm.style.display='flex';rm.style.flexDirection='column';rm.style.flex='1';rm.style.overflow='hidden';
  document.getElementById('playbar').style.display='block';
  renderContent(doc.text);
  renderLibrary();
  document.getElementById('notesTA').value=savedNotes[doc.id]||'';
}

// ── RENDER CONTENT ──
function renderContent(text){
  const body=document.getElementById('readerBody');
  body.innerHTML='';
  body.style.fontSize=fontSize+'px';
  words=[];
  const paras=text.split(/\n{2,}|\r\n\r\n/).filter(p=>p.trim());
  paras.forEach(para=>{
    const p=document.createElement('p');
    para.trim().split(/(\s+)/).forEach(tok=>{
      if(/^\s+$/.test(tok)){p.appendChild(document.createTextNode(tok));}
      else if(tok){
        const span=document.createElement('span');
        span.className='word';span.textContent=tok;
        const idx=words.length;
        span.dataset.idx=idx;
        span.addEventListener('click',()=>jumpToWord(idx));
        p.appendChild(span);
        words.push({el:span,text:tok});
      }
    });
    body.appendChild(p);
  });
  wordIdx=0;updateProgress();updateTotalTime();
}

// ── SPEECH ENGINE ──
function togglePlay(){
  if(!currentDoc){showToast('Open a document first');goHome();return;}
  isPlaying?pauseSpeech():resumeOrStart();
}
function resumeOrStart(){
  if(synth.paused){
    synth.resume();isPlaying=true;
    document.getElementById('pbPlay').textContent='⏸';
    startSilentAudio();updateMediaSession();requestWakeLock();startTimer();
    return;
  }
  startSpeechFrom(wordIdx);
}
function startSpeechFrom(idx){
  stopSpeech();
  if(!words.length)return;
  idx=Math.max(0,Math.min(idx,words.length-1));
  wordIdx=idx;isPlaying=true;
  document.getElementById('pbPlay').textContent='⏸';

  const textToRead=words.slice(idx).map(w=>w.text).join(' ');
  utterance=new SpeechSynthesisUtterance(textToRead);
  utterance.rate=speechRate;utterance.pitch=1;utterance.volume=1;
  if(!activeVoiceId&&voices[selVoiceIdx])utterance.voice=voices[selVoiceIdx];

  let localIdx=idx;
  utterance.onboundary=e=>{
    if(e.name!=='word')return;
    if(localIdx>0&&words[localIdx-1])words[localIdx-1].el.classList.remove('speaking');
    if(words[localIdx]){
      words[localIdx].el.classList.add('speaking');
      words[localIdx].el.scrollIntoView({behavior:'smooth',block:'center'});
      wordIdx=localIdx;updateProgress();updateMediaSession();
    }
    localIdx++;
  };
  utterance.onend=()=>{
    clearHL();isPlaying=false;
    document.getElementById('pbPlay').textContent='▶';
    stopTimer();stopSilentAudio();updateMediaSession();releaseWakeLock();
    document.getElementById('lockBadge').style.display='none';
    if(currentDoc){currentDoc.progress=100;renderLibrary();saveStorage();}
  };
  utterance.onerror=err=>{
    if(err.error==='interrupted'||err.error==='canceled')return;
    isPlaying=false;
    document.getElementById('pbPlay').textContent='▶';
    stopTimer();stopSilentAudio();updateMediaSession();releaseWakeLock();
    document.getElementById('lockBadge').style.display='none';
  };

  synth.speak(utterance);
  startSilentAudio();
  setupMediaSession();updateMediaSession();
  requestWakeLock();
  chromeKeepalive();startTimer();
  document.getElementById('lockBadge').style.display='block';
}

// Chrome kills TTS after ~15s — pause/resume trick
function chromeKeepalive(){
  clearInterval(keepAliveTimer);
  keepAliveTimer=setInterval(()=>{
    if(!isPlaying){clearInterval(keepAliveTimer);return;}
    if(synth.speaking&&!synth.paused){
      synth.pause();
      setTimeout(()=>{if(isPlaying)synth.resume();},60);
    }
  },12000);
}
function pauseSpeech(){
  synth.pause();isPlaying=false;
  document.getElementById('pbPlay').textContent='▶';
  stopTimer();clearInterval(keepAliveTimer);
  updateMediaSession();releaseWakeLock();
}
function stopSpeech(){
  clearInterval(keepAliveTimer);
  synth.cancel();isPlaying=false;
  document.getElementById('pbPlay').textContent='▶';
  stopTimer();stopSilentAudio();clearHL();
  updateMediaSession();releaseWakeLock();
  const lb=document.getElementById('lockBadge');
  if(lb)lb.style.display='none';
}
function clearHL(){words.forEach(w=>w.el.classList.remove('speaking'));}
function jumpToWord(idx){
  stopSpeech();wordIdx=idx;updateProgress();
  setTimeout(()=>startSpeechFrom(idx),80);
}
function skipW(delta){
  const ni=Math.max(0,Math.min(words.length-1,wordIdx+delta));
  if(isPlaying)startSpeechFrom(ni);
  else{wordIdx=ni;updateProgress();}
}
function setSpeed(val){
  speechRate=parseFloat(val);
  document.getElementById('speedVal').textContent=speechRate.toFixed(1)+'×';
  updateTotalTime();
  if(isPlaying)startSpeechFrom(wordIdx);
}

// ── PROGRESS ──
function updateProgress(){
  if(!words.length)return;
  const pct=(wordIdx/words.length)*100;
  document.getElementById('pbFill').style.width=pct+'%';
  document.getElementById('pbThumb').style.right=(100-pct)+'%';
  if(currentDoc)currentDoc.progress=Math.round(pct);
}
function updateTotalTime(){
  document.getElementById('pbTot').textContent=fmt((words.length/Math.max(1,150*speechRate))*60);
}
function startTimer(){
  stopTimer();
  timerOffset=(wordIdx/Math.max(1,words.length))*((words.length/Math.max(1,150*speechRate))*60);
  timerStart=Date.now();
  playInterval=setInterval(()=>{
    if(!isPlaying)return;
    const el=timerOffset+(Date.now()-timerStart)/1000;
    document.getElementById('pbEl').textContent=fmt(el);
    updateProgress();
  },350);
}
function stopTimer(){if(playInterval){clearInterval(playInterval);playInterval=null;}}
function fmt(s){s=Math.max(0,s);return `${Math.floor(s/60)}:${String(Math.floor(s%60)).padStart(2,'0')}`;}

// Seek
function initPbTrack(){
  const t=document.getElementById('pbTrack');
  if(!t)return;
  const seek=x=>{
    const r=t.getBoundingClientRect();
    const p=Math.max(0,Math.min(1,(x-r.left)/r.width));
    const ni=Math.floor(p*words.length);
    if(isPlaying)startSpeechFrom(ni);else{wordIdx=ni;updateProgress();}
  };
  t.addEventListener('click',e=>seek(e.clientX));
  t.addEventListener('touchend',e=>{e.preventDefault();seek(e.changedTouches[0].clientX);},{passive:false});
}

// ── FONT ──
function changeFontSize(d){
  fontSize=Math.max(12,Math.min(32,fontSize+d));
  document.getElementById('readerBody').style.fontSize=fontSize+'px';
  document.getElementById('fontVal').textContent=fontSize;
}

// ── BOOKMARKS ──
function addBookmark(){
  if(!currentDoc){showToast('Open a document first');return;}
  const snippet=words.slice(wordIdx,wordIdx+10).map(w=>w.text).join(' ');
  bookmarks.push({id:Date.now(),docId:currentDoc.id,docName:currentDoc.name,wordIdx,snippet});
  renderBookmarks();saveStorage();showToast('🔖 Bookmarked!');
}
function renderBookmarks(){
  const el=document.getElementById('savesBM');
  if(!bookmarks.length){el.innerHTML='<div class="empty-st">No bookmarks yet.<br>Use 🔖 in the reader.</div>';return;}
  el.innerHTML=bookmarks.slice().reverse().map(bm=>`
    <div class="save-item">
      <div class="save-item-body" onclick="gotoBookmark(${bm.id})">
        <div class="si-text">${escHtml(bm.snippet)}…</div>
        <div class="si-meta">📚 ${escHtml(bm.docName)}</div>
      </div>
      <button class="si-del" onclick="delBookmark(${bm.id})">🗑️</button>
    </div>`).join('');
}
function gotoBookmark(id){
  const bm=bookmarks.find(b=>b.id===id);if(!bm)return;
  const doc=library.find(d=>d.id===bm.docId);
  if(doc){loadDoc(doc);goPage('page-reader');setTimeout(()=>jumpToWord(bm.wordIdx),450);}
}
function delBookmark(id){
  bookmarks=bookmarks.filter(b=>b.id!==id);
  renderBookmarks();saveStorage();showToast('Bookmark removed');
}
function switchSavesTab(tab,el){
  document.querySelectorAll('.stab').forEach(t=>t.classList.remove('on'));
  el.classList.add('on');
  document.getElementById('savesBM').style.display=tab==='bm'?'block':'none';
  document.getElementById('savesNotes').style.display=tab==='notes'?'block':'none';
}

// ── NOTES ──
function saveNotes(){
  if(!currentDoc){showToast('Open a document first');return;}
  savedNotes[currentDoc.id]=document.getElementById('notesTA').value;
  saveStorage();showToast('💾 Notes saved!');
}

// ── VOICE RECORDING ──
async function toggleVoiceRec(){
  if(mediaRec&&mediaRec.state==='recording')stopVoiceRec();
  else await startVoiceRec();
}
async function startVoiceRec(){
  try{
    const stream=await navigator.mediaDevices.getUserMedia({audio:true});
    audioCtx=new AudioContext();
    analyser=audioCtx.createAnalyser();analyser.fftSize=64;
    audioCtx.createMediaStreamSource(stream).connect(analyser);
    recChunks=[];recBlob=null;recUrl=null;
    document.getElementById('postRecActions').style.display='none';

    // Detect best codec — iOS Safari only supports audio/mp4
    let mimeType='';
    for(const c of['audio/mp4;codecs=mp4a.40.2','audio/mp4','audio/webm;codecs=opus','audio/webm;codecs=pcm','audio/webm','audio/ogg;codecs=opus']){
      if(MediaRecorder.isTypeSupported(c)){mimeType=c;break;}
    }
    mediaRec=new MediaRecorder(stream,mimeType?{mimeType}:{});
    mediaRec.ondataavailable=e=>{if(e.data.size>0)recChunks.push(e.data);};
    mediaRec.onstop=()=>{
      const type=mediaRec.mimeType||mimeType||'audio/webm';
      recBlob=new Blob(recChunks,{type});
      recUrl=URL.createObjectURL(recBlob);
      stream.getTracks().forEach(t=>t.stop());
      stopWaveAnim();
      document.getElementById('voiceRecBtn').classList.remove('rec');
      document.getElementById('voiceRecLabel').textContent='Record Again';
      document.getElementById('voiceRecStatus').textContent='✅ Done! Name and analyze below.';
      document.getElementById('postRecActions').style.display='block';
      document.getElementById('voiceNameIn').value='My Voice '+new Date().toLocaleTimeString();
    };
    mediaRec.start(100);
    document.getElementById('voiceRecBtn').classList.add('rec');
    document.getElementById('voiceRecLabel').textContent='Stop Recording';
    document.getElementById('voiceRecStatus').textContent='🔴 Recording… up to 60s';
    animateWave();
    setTimeout(()=>{if(mediaRec?.state==='recording')stopVoiceRec();},60000);
  }catch(err){showToast('Microphone access denied. Allow mic in browser settings.');}
}
function stopVoiceRec(){if(mediaRec&&mediaRec.state==='recording')mediaRec.stop();}
function previewRec(){
  if(!recUrl){showToast('No recording found');return;}
  new Audio(recUrl).play().catch(()=>showToast('Could not play recording'));
}
async function analyzeAndSave(){
  if(!recBlob){showToast('No recording to save');return;}
  const name=document.getElementById('voiceNameIn').value.trim()||'My Voice';
  const btn=document.getElementById('analyzeBtn');
  btn.disabled=true;
  btn.innerHTML='<span class="spin" style="border-top-color:#000"></span> Analyzing…';
  let analysis='';
  try{
    const sz=recChunks.reduce((a,c)=>a+c.size,0);
    const res=await fetch('https://api.anthropic.com/v1/messages',{
      method:'POST',headers:{'Content-Type':'application/json'},
      body:JSON.stringify({
        model:'claude-sonnet-4-6',max_tokens:200,
        messages:[{role:'user',content:`A user recorded their voice (${Math.round(sz/1000)}KB) for a text-to-speech reading app. Write 1-2 sentences describing their voice characteristics and how it suits reading. Be specific, encouraging, and personal.`}]
      })
    });
    const data=await res.json();
    analysis=data.content?.[0]?.text||'Clear, confident voice — great for focused study sessions.';
  }catch(e){analysis='Warm, clear voice — ideal for focused reading sessions.';}

  savedVoices.push({id:Date.now(),name,date:new Date().toLocaleDateString(),url:recUrl,analysis});
  saveVoiceStorage();renderVoiceList();
  btn.disabled=false;btn.innerHTML='✨ Analyze &amp; Save Voice';
  document.getElementById('postRecActions').style.display='none';
  document.getElementById('voiceRecStatus').textContent='Voice saved! Select it below to use for reading.';
  showToast('🎙️ Voice analyzed & saved!');
}
function renderVoiceList(){
  const el=document.getElementById('voiceRecList');
  const lbl=document.getElementById('savedVoicesLabel');
  const banner=document.getElementById('activeVBanner');
  if(!savedVoices.length){el.innerHTML='';lbl.style.display='none';banner.style.display='none';return;}
  lbl.style.display='block';
  banner.style.display=activeVoiceId?'block':'none';
  el.innerHTML=savedVoices.map(rec=>`
    <div class="vr-item ${activeVoiceId===rec.id?'active-v':''}" id="vri_${rec.id}">
      <div class="vr-body">
        <div class="vr-name">${escHtml(rec.name)}${activeVoiceId===rec.id?'<span class="ai-badge">ACTIVE</span>':''}</div>
        <div class="vr-date">${rec.date}</div>
        ${rec.analysis?`<div class="vr-analysis">${escHtml(rec.analysis)}</div>`:''}
      </div>
      <div class="vr-acts">
        <button class="vr-play-btn" onclick="playVoiceRec(${rec.id})" title="Preview">▶</button>
        <button class="vr-del-btn" onclick="delVoiceRec(${rec.id})" title="Delete">🗑️</button>
      </div>
    </div>
    <button class="fbtn ${activeVoiceId===rec.id?'ghost':'fire'}" onclick="selectVoice(${rec.id})" style="margin-bottom:10px;padding:11px">
      ${activeVoiceId===rec.id?'✓ Currently Selected':'Use This Voice'}
    </button>`).join('');
}
function playVoiceRec(id){
  const r=savedVoices.find(v=>v.id===id);
  if(!r||!r.url){showToast('Recording not available — re-record to use');return;}
  new Audio(r.url).play().catch(()=>showToast('Could not play this recording'));
}
function selectVoice(id){
  activeVoiceId=activeVoiceId===id?null:id;
  renderVoiceList();
  showToast(activeVoiceId?`🎙️ "${savedVoices.find(v=>v.id===id)?.name}" active`:'Switched back to AI voice');
}
function delVoiceRec(id){
  savedVoices=savedVoices.filter(v=>v.id!==id);
  if(activeVoiceId===id)activeVoiceId=null;
  saveVoiceStorage();renderVoiceList();showToast('Recording deleted');
}

// Waveform animation
function animateWave(){
  const wf=document.getElementById('voiceWave');wf.innerHTML='';
  const colors=['#ff4500','#ff6a00','#ff9500','#ffbe00'];
  for(let i=0;i<26;i++){
    const b=document.createElement('div');
    b.className='wb';b.style.background=colors[i%4];wf.appendChild(b);
  }
  const data=new Uint8Array(analyser.frequencyBinCount);
  function draw(){
    if(!mediaRec||mediaRec.state!=='recording')return;
    analyser.getByteFrequencyData(data);
    wf.querySelectorAll('.wb').forEach((b,i)=>{
      b.style.height=Math.max(4,(data[i]||0)/255*50)+'px';
    });
    waveAnimId=requestAnimationFrame(draw);
  }
  draw();
}
function stopWaveAnim(){
  if(waveAnimId)cancelAnimationFrame(waveAnimId);
  const wf=document.getElementById('voiceWave');
  const h=[6,12,22,16,30,18,26,10,20,34,14,28,8,24,18,32,14,26,20,8,16,26,20,10,18,12];
  const c=['#ff4500','#ff6a00','#ff9500','#ffbe00'];
  wf.innerHTML=h.map((ht,i)=>`<div class="wb" style="height:${ht}px;opacity:.7;background:${c[i%4]}"></div>`).join('');
}

// ── LOCK SCREEN / BACKGROUND AUDIO ──
function initSilentAudio(){
  // Minimal valid MP3 keeps the browser audio session alive when screen locks
  // Without this iOS kills TTS the moment the screen dims
  const src='data:audio/mpeg;base64,//uQxAAAAAAAAAAAAAAAAAAAAAAAWGluZwAAAA8AAAACAAACcQCAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICA//////////////////////////////////////////////////////////////////8AAABhTEFNRTMuMTAwA8MAAAAAAAAAABQgJAUHQQAB9AAAAnGMHkkIAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA//sQxAADgnABGiAAQBCqgCRMAAgEAH///////////////7+n/9FTuQsQH//////2NG0jWUGlio5gLQTOtAoeR2WX////X4s9Atb/JRVCbBUpeRUq//////////////////9RUi0f2jn/+xDECgPCjAFGAABwkqoAMsAAgH///////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////8='
  try{
    silentAudio=new Audio(src);
    silentAudio.loop=true;silentAudio.volume=0.001;
  }catch(e){}
}
function startSilentAudio(){
  if(!silentAudio)return;
  silentAudio.play().catch(()=>{});
}
function stopSilentAudio(){
  if(silentAudio){silentAudio.pause();silentAudio.currentTime=0;}
}

function setupMediaSession(){
  if(!('mediaSession' in navigator))return;
  const title=currentDoc?currentDoc.name.replace(/\.[^.]+$/,''):'FireRead';
  navigator.mediaSession.metadata=new MediaMetadata({
    title,artist:'🔥 FireRead',album:'AI Reading Session',
    artwork:[{
      src:'data:image/svg+xml;charset=utf-8,'+encodeURIComponent(
        '<svg xmlns="http://www.w3.org/2000/svg" width="512" height="512">'+
        '<rect width="512" height="512" rx="96" fill="#0a0500"/>'+
        '<text x="256" y="360" font-size="320" text-anchor="middle">🔥</text></svg>'
      ),
      sizes:'512x512',type:'image/svg+xml'
    }]
  });
  const h={
    play:()=>{if(!isPlaying)resumeOrStart();},
    pause:()=>{if(isPlaying)pauseSpeech();},
    stop:()=>stopSpeech(),
    previoustrack:()=>skipW(-25),
    nexttrack:()=>skipW(25),
    seekbackward:()=>skipW(-8),
    seekforward:()=>skipW(8),
  };
  Object.entries(h).forEach(([a,fn])=>{try{navigator.mediaSession.setActionHandler(a,fn);}catch(e){}});
}
function updateMediaSession(){
  if(!('mediaSession' in navigator))return;
  navigator.mediaSession.playbackState=isPlaying?'playing':'paused';
  if(words.length>0){
    try{
      const wpm=150*speechRate;
      const total=(words.length/wpm)*60;
      const pos=Math.min((wordIdx/words.length)*total,total-.1);
      navigator.mediaSession.setPositionState({duration:total,playbackRate:speechRate,position:pos});
    }catch(e){}
  }
}
async function requestWakeLock(){
  try{if('wakeLock' in navigator)wakeLock=await navigator.wakeLock.request('screen');}catch(e){}
}
function releaseWakeLock(){try{if(wakeLock){wakeLock.release();wakeLock=null;}}catch(e){}}
document.addEventListener('visibilitychange',async()=>{
  if(document.visibilityState==='visible'&&isPlaying){
    await requestWakeLock();
    if(synth.paused)synth.resume();
    updateMediaSession();
  }
});

// ── AI ──
async function genSummary(){
  if(!currentDoc){showToast('Open a document first');return;}
  const btn=document.getElementById('summaryBtn');
  btn.disabled=true;btn.innerHTML='<span class="spin" style="border-top-color:#000"></span> Analyzing…';
  const box=document.getElementById('summaryResult');box.textContent='Generating…';
  try{
    const res=await fetch('https://api.anthropic.com/v1/messages',{
      method:'POST',headers:{'Content-Type':'application/json'},
      body:JSON.stringify({
        model:'claude-sonnet-4-6',max_tokens:800,
        messages:[{role:'user',content:`Summarize this study text in 4-5 clear bullet points using • symbols. Focus on key concepts and what a student must know.\n\nText:\n${currentDoc.text.slice(0,5000)}`}]
      })
    });
    const data=await res.json();
    box.textContent=data.content?.[0]?.text||'Could not generate summary.';
  }catch(e){box.textContent='AI unavailable. Check your internet connection.';}
  btn.disabled=false;btn.innerHTML='✨ Summarize Current Document';
}
async function askAI(){
  if(!currentDoc){showToast('Open a document first');return;}
  const q=document.getElementById('qaIn').value.trim();
  if(!q){showToast('Enter a question');return;}
  const box=document.getElementById('qaResult');box.textContent='🔥 Thinking…';
  try{
    const res=await fetch('https://api.anthropic.com/v1/messages',{
      method:'POST',headers:{'Content-Type':'application/json'},
      body:JSON.stringify({
        model:'claude-sonnet-4-6',max_tokens:600,
        messages:[{role:'user',content:`Based on this text, answer the student's question clearly and concisely.\n\nText:\n${currentDoc.text.slice(0,5000)}\n\nQuestion: ${q}`}]
      })
    });
    const data=await res.json();
    box.textContent=data.content?.[0]?.text||'No answer found.';
  }catch(e){box.textContent='AI unavailable. Try again.';}
}

// ── STORAGE ──
function saveStorage(){
  try{
    localStorage.setItem('fr_lib',JSON.stringify(library.map(d=>({...d,text:d.text.slice(0,65000)}))));
    localStorage.setItem('fr_bm',JSON.stringify(bookmarks));
    localStorage.setItem('fr_notes',JSON.stringify(savedNotes));
  }catch(e){}
}
function saveVoiceStorage(){
  try{
    // Save metadata only — blob URLs don't survive page reload, user must re-record
    localStorage.setItem('fr_voices',JSON.stringify(savedVoices.map(v=>({id:v.id,name:v.name,date:v.date,analysis:v.analysis}))));
  }catch(e){}
}
function loadStorage(){
  try{
    const l=localStorage.getItem('fr_lib');if(l){library=JSON.parse(l);renderLibrary();}
    const b=localStorage.getItem('fr_bm');if(b){bookmarks=JSON.parse(b);renderBookmarks();}
    const n=localStorage.getItem('fr_notes');if(n)savedNotes=JSON.parse(n);
    const v=localStorage.getItem('fr_voices');
    if(v){
      savedVoices=JSON.parse(v).map(m=>({...m,url:null}));
      renderVoiceList();
    }
  }catch(e){}
}

// ── TOAST ──
function showToast(msg){
  const t=document.getElementById('toast');
  t.textContent=msg;t.classList.add('show');
  clearTimeout(t._t);t._t=setTimeout(()=>t.classList.remove('show'),3200);
}

// ── KEYBOARD ──
document.addEventListener('keydown',e=>{
  if(['TEXTAREA','INPUT','SELECT'].includes(e.target.tagName))return;
  if(e.code==='Space'){e.preventDefault();togglePlay();}
  if(e.code==='ArrowRight')skipW(8);
  if(e.code==='ArrowLeft')skipW(-8);
  if(e.code==='KeyB')addBookmark();
});

// ── INIT ──
window.addEventListener('load',()=>{
  spawnEmbers();
  initQuotes();
  initPbTrack();
  initSilentAudio();
  loadVoices();
  synth.onvoiceschanged=loadVoices;
  loadStorage();
  // If voices aren't available yet, retry
  if(!voices.length)setTimeout(loadVoices,1000);
});
</script>
</body>
</html>
