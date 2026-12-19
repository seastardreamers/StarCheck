<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<title>StarCheck</title>
<meta name="claude:search" content="A student prototype app that checks sea star photos for wasting disease using a Teachable Machine image model the user loads. It keeps a field log, measures model accuracy with a confusion matrix, and maps outbreak history from iNaturalist photos against ocean temperature. Teal and ochre field-tool look with tabs, charts and a disease guide with drawn sea stars.">
<meta name="claude:viewport-fit-sides" content="cover">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@500;600;700&family=Inter:wght@400;500;600&family=JetBrains+Mono:wght@400;500&display=swap">
<style>
/* Layout: field-tool app — header + model strip, tabbed panels, two-column check view that stacks on phones */
:root{
  --bg:#f3f6f6; --surface:#ffffff; --sunk:#e7eeee; --line:#d3dddd;
  --fg:#14272a; --muted:#56696c;
  --accent:#2f6f73; --accent-ink:#ffffff; --ochre:#c8642a;
  --good:#2e7d4f; --warn:#b7791f; --bad:#b3372f;
  --good-bg:#e3f2e8; --warn-bg:#fbf0dc; --bad-bg:#f8e2df;
  --display:"Space Grotesk", "Segoe UI", system-ui, sans-serif;
  --body:"Inter", system-ui, -apple-system, "Segoe UI", sans-serif;
  --mono:"JetBrains Mono", ui-monospace, Menlo, monospace;
  color-scheme:light;
  padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px);
}
@media (prefers-color-scheme: dark){:root:not([data-theme="light"]){
  --bg:#0d1a1c; --surface:#142427; --sunk:#1b3033; --line:#2a4245;
  --fg:#e4eeee; --muted:#9db1b3; --accent:#6fb6b9; --accent-ink:#0d1a1c; --ochre:#e58a52;
  --good:#6cc48f; --warn:#e3b05a; --bad:#ef7d72;
  --good-bg:#16332a; --warn-bg:#352a14; --bad-bg:#3a1d1a; color-scheme:dark}}
:root[data-theme="dark"]{
  --bg:#0d1a1c; --surface:#142427; --sunk:#1b3033; --line:#2a4245;
  --fg:#e4eeee; --muted:#9db1b3; --accent:#6fb6b9; --accent-ink:#0d1a1c; --ochre:#e58a52;
  --good:#6cc48f; --warn:#e3b05a; --bad:#ef7d72;
  --good-bg:#16332a; --warn-bg:#352a14; --bad-bg:#3a1d1a; color-scheme:dark}
[hidden]{display:none!important}
*{box-sizing:border-box}
body{background:var(--bg);color:var(--fg);font-family:var(--body);font-size:15px;line-height:1.5;margin:0;overflow-x:clip}
img{max-width:100%}
.wrap{max-width:1080px;margin:0 auto;padding-left:max(16px,env(safe-area-inset-left,0px));padding-right:max(16px,env(safe-area-inset-right,0px));padding-block:20px 48px;display:flex;flex-direction:column;gap:18px}
h1,h2,h3{font-family:var(--display);margin:0;text-wrap:balance;letter-spacing:-0.01em}
h1{font-size:26px}
h2{font-size:19px}
h3{font-size:15px}
p{margin:0}
.muted{color:var(--muted)}
.mono{font-family:var(--mono);font-variant-numeric:tabular-nums}
.label{font-size:11.5px;text-transform:uppercase;letter-spacing:.08em;color:var(--muted);font-weight:600}
header.top{display:flex;align-items:center;gap:14px;flex-wrap:wrap}
header.top .brand{display:flex;align-items:center;gap:10px}
header.top svg{width:36px;height:36px;flex:none}
header.top .tag{font-size:13px;color:var(--muted)}
.strip{background:var(--surface);border:1px solid var(--line);border-radius:12px;padding:14px 16px;display:flex;flex-wrap:wrap;gap:12px 18px;align-items:center}
.pill{display:inline-flex;align-items:center;gap:6px;font-size:12.5px;font-weight:600;padding:3px 10px;border-radius:999px;background:var(--sunk);color:var(--muted)}
.pill.on{background:var(--good-bg);color:var(--good)}
.pill .dot{width:7px;height:7px;border-radius:50%;background:currentColor}
.strip .help{font-size:13px;color:var(--muted);flex:1 1 280px;min-width:0}
button,.btn{font:inherit;font-weight:600;font-size:14px;border-radius:8px;padding:8px 14px;border:1px solid var(--line);background:var(--surface);color:var(--fg);cursor:pointer;display:inline-flex;align-items:center;gap:6px;min-height:40px}
button:hover,.btn:hover{border-color:var(--accent)}
button.primary,.btn.primary{background:var(--accent);color:var(--accent-ink);border-color:var(--accent)}
button:disabled{opacity:.5;cursor:not-allowed}
button:focus-visible,.btn:focus-within,input:focus-visible,select:focus-visible,textarea:focus-visible{outline:2px solid var(--ochre);outline-offset:2px}
.btn input[type=file]{position:absolute;width:1px;height:1px;opacity:0;pointer-events:none}
.btn{position:relative}
nav.tabs{display:flex;gap:4px;border-bottom:1px solid var(--line);overflow-x:auto}
nav.tabs button{border:none;border-bottom:2px solid transparent;border-radius:0;background:none;color:var(--muted);padding:10px 12px;white-space:nowrap}
nav.tabs button[aria-selected=true]{color:var(--fg);border-bottom-color:var(--ochre)}
.grid2{display:grid;grid-template-columns:minmax(0,1.05fr) minmax(0,1fr);gap:18px;align-items:start}
@media (max-width:760px){.grid2{grid-template-columns:minmax(0,1fr)}}
.card{background:var(--surface);border:1px solid var(--line);border-radius:12px;padding:16px;display:flex;flex-direction:column;gap:12px;min-width:0}
.photo{aspect-ratio:4/3;max-width:100%;background:var(--sunk);border:1px dashed var(--line);border-radius:10px;display:grid;place-items:center;overflow:hidden;position:relative}
.photo img{width:100%;height:100%;object-fit:cover}
.photo .empty{text-align:center;color:var(--muted);font-size:14px;padding:16px}
.photo.drag{border-color:var(--accent);background:var(--good-bg)}
.row{display:flex;gap:8px;flex-wrap:wrap;align-items:center}
.verdict{border-radius:10px;padding:14px;display:flex;flex-direction:column;gap:4px;border-left:4px solid var(--line);background:var(--sunk)}
.verdict.healthy{border-left-color:var(--good);background:var(--good-bg)}
.verdict.early{border-left-color:var(--warn);background:var(--warn-bg)}
.verdict.late{border-left-color:var(--bad);background:var(--bad-bg)}
.verdict .big{font-family:var(--display);font-size:24px;font-weight:700}
.badge{font-size:11.5px;font-weight:600;padding:2px 8px;border-radius:999px;background:var(--ochre);color:#fff;align-self:flex-start}
.bars{display:flex;flex-direction:column;gap:8px}
.bar{display:grid;grid-template-columns:minmax(0,9.5em) minmax(0,1fr) 3.6em;gap:8px;align-items:center;font-size:13.5px}
.bar .track{height:10px;background:var(--sunk);border-radius:99px;overflow:hidden}
.bar .fill{height:100%;border-radius:99px;background:var(--accent)}
.bar .fill.healthy{background:var(--good)}.bar .fill.early{background:var(--warn)}.bar .fill.late{background:var(--bad)}
.bar .pct{text-align:right}
.advice{font-size:14px}
.warnbox{font-size:13.5px;padding:10px 12px;border-radius:8px;background:var(--warn-bg);color:var(--fg);border:1px solid var(--warn)}
form.fields{display:grid;grid-template-columns:1fr 1fr;gap:10px}
form.fields .full{grid-column:1/-1}
@media (max-width:480px){form.fields{grid-template-columns:1fr}}
label.f{display:flex;flex-direction:column;gap:4px;font-size:13px;font-weight:600;color:var(--muted)}
input[type=text],input[type=date],select,textarea{font:inherit;font-size:16px;color:var(--fg);background:var(--bg);border:1px solid var(--line);border-radius:8px;padding:8px 10px;width:100%;min-width:0}
textarea{min-height:60px;resize:vertical}
.tablewrap{overflow-x:auto;border:1px solid var(--line);border-radius:10px;background:var(--surface)}
table{border-collapse:collapse;width:100%;font-size:14px}
th,td{padding:9px 12px;text-align:left;border-bottom:1px solid var(--line);white-space:nowrap}
th{font-size:11.5px;text-transform:uppercase;letter-spacing:.07em;color:var(--muted);background:var(--sunk)}
tr:last-child td{border-bottom:none}
.chip{display:inline-flex;align-items:center;gap:6px;font-size:12.5px;font-weight:600;padding:2px 9px;border-radius:999px}
.chip.healthy{background:var(--good-bg);color:var(--good)}.chip.early{background:var(--warn-bg);color:var(--warn)}.chip.late{background:var(--bad-bg);color:var(--bad)}.chip.other{background:var(--sunk);color:var(--muted)}
.ex{font-size:11px;font-weight:600;color:var(--ochre);border:1px solid var(--ochre);border-radius:4px;padding:0 5px;margin-left:6px}
.stats{display:flex;flex-wrap:wrap;gap:10px}
.stat{flex:1 1 150px;background:var(--surface);border:1px solid var(--line);border-radius:10px;padding:12px 14px;min-width:0}
.stat .n{font-family:var(--display);font-size:26px;font-weight:700;font-variant-numeric:tabular-nums}
.stat .d{font-size:12.5px;color:var(--muted)}
.cm td.cell{text-align:center;font-family:var(--mono);font-variant-numeric:tabular-nums;min-width:4.5em}
.cm td.diag{font-weight:700}
.progress{height:8px;background:var(--sunk);border-radius:99px;overflow:hidden}
.progress>div{height:100%;width:0;background:var(--accent);transition:width .2s}
.misses{display:grid;grid-template-columns:repeat(auto-fill,minmax(130px,1fr));gap:10px}
.misses figure{margin:0;background:var(--sunk);border-radius:8px;overflow:hidden;font-size:12px}
.misses img{width:100%;aspect-ratio:1;object-fit:cover;display:block}
.misses figcaption{padding:6px 8px;display:flex;flex-direction:column;gap:2px;min-width:0}
.guide{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:14px}
@media (max-width:760px){.guide{grid-template-columns:minmax(0,1fr)}}
.guide canvas{width:100%;aspect-ratio:4/3;border-radius:8px;display:block;max-width:100%}
.guide ul{margin:0;padding-left:18px;font-size:14px;display:flex;flex-direction:column;gap:3px}
.steps{margin:0;padding-left:20px;font-size:14px;display:flex;flex-direction:column;gap:6px}
code{font-family:var(--mono);font-size:13px;background:var(--sunk);padding:1px 5px;border-radius:4px;overflow-wrap:anywhere}
pre{font-family:var(--mono);font-size:12.5px;line-height:1.5;background:var(--sunk);border-radius:8px;padding:12px;margin:0;overflow-x:auto;max-height:320px}
footer{font-size:12.5px;color:var(--muted);border-top:1px solid var(--line);padding-top:14px}
.toast{position:fixed;left:50%;transform:translateX(-50%);bottom:calc(20px + env(safe-area-inset-bottom,0px));background:var(--fg);color:var(--bg);padding:9px 16px;border-radius:8px;font-size:14px;font-weight:600;z-index:20}
/* outbreak history */
.hsteps{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:12px}
@media (max-width:760px){.hsteps{grid-template-columns:minmax(0,1fr)}}
.hstep{background:var(--sunk);border-radius:10px;padding:12px;display:flex;flex-direction:column;gap:8px;min-width:0}
.hstep .num{font-family:var(--display);font-weight:700;color:var(--ochre)}
.legend{display:flex;gap:14px;flex-wrap:wrap;font-size:13px;color:var(--muted)}
.legend span{display:inline-flex;align-items:center;gap:6px}
.legend i{width:10px;height:10px;border-radius:50%;display:inline-block}
#hMap{width:100%;height:340px;display:block}
.yrs{display:flex;flex-direction:column;gap:5px}
.yr{display:grid;grid-template-columns:3.2em minmax(0,1fr) 7.5em;gap:10px;align-items:center;font-size:13px}
.yr .track{height:14px;background:var(--sunk);border-radius:4px;overflow:hidden}
.yr .fill{height:100%;background:var(--ochre);border-radius:0 4px 4px 0}
.yr .v{font-family:var(--mono);font-variant-numeric:tabular-nums;color:var(--muted);text-align:right}
.yr.peak .v{color:var(--fg);font-weight:600}
.tb{grid-template-columns:minmax(0,13em) minmax(0,1fr) 7.5em}
.tip{position:fixed;pointer-events:none;background:var(--fg);color:var(--bg);font-size:12.5px;padding:6px 9px;border-radius:6px;z-index:25;max-width:260px}
@media (prefers-reduced-motion:reduce){*{transition:none!important}}
</style>
</head>
<body>
<div class="wrap">
  <header class="top">
    <div class="brand">
      <svg viewBox="0 0 40 40" aria-hidden="true"><path d="M20 3 L24.2 15.2 L37 15.6 L26.8 23.4 L30.5 35.8 L20 28.4 L9.5 35.8 L13.2 23.4 L3 15.6 L15.8 15.2 Z" fill="var(--ochre)" stroke="var(--fg)" stroke-width="1.2" stroke-linejoin="round"/><circle cx="17" cy="14" r="1.4" fill="var(--bg)"/><circle cx="23" cy="19" r="1.2" fill="var(--bg)"/><circle cx="16" cy="22" r="1.1" fill="var(--bg)"/></svg>
      <div>
        <h1>StarCheck</h1>
        <div class="tag">Sea star wasting screener · student prototype</div>
      </div>
    </div>
  </header>

  <section class="strip" aria-label="AI model">
    <span id="modelPill" class="pill"><span class="dot"></span><span id="modelPillText">No model loaded</span></span>
    <p class="help" id="modelHelp">Train an image model in Teachable Machine, choose <b>Export Model → TensorFlow.js → Download</b>, unzip it, then load all three files here: <code>model.json</code>, <code>weights.bin</code>, <code>metadata.json</code>.</p>
    <label class="btn primary">Load model files<input id="modelFiles" type="file" multiple accept=".json,.bin"></label>
  </section>

  <nav class="tabs" role="tablist">
    <button role="tab" id="tab-check" aria-selected="true" data-tab="check">Check a photo</button>
    <button role="tab" id="tab-log" aria-selected="false" data-tab="log">Field log</button>
    <button role="tab" id="tab-test" aria-selected="false" data-tab="test">Test accuracy</button>
    <button role="tab" id="tab-history" aria-selected="false" data-tab="history">Outbreak history</button>
    <button role="tab" id="tab-guide" aria-selected="false" data-tab="guide">Disease guide</button>
  </nav>

  <!-- CHECK -->
  <section id="panel-check" class="grid2" role="tabpanel">
    <div class="card">
      <div class="label">Photo</div>
      <div id="drop" class="photo"><div class="empty" id="photoEmpty">Drop a sea star photo here, or choose one below.<br>Fill the frame with one sea star, in even light.</div><img id="photo" alt="Sea star photo being checked" hidden></div>
      <div class="row">
        <label class="btn primary">Choose or take photo<input id="photoInput" type="file" accept="image/*"></label>
        <button id="exampleBtn" type="button">Show an example result</button>
      </div>
      <p class="muted" style="font-size:13px">Photos stay on this device. Nothing is uploaded.</p>
    </div>

    <div class="card" aria-live="polite">
      <div class="label">Result</div>
      <div id="resultEmpty" class="muted">Load your model and choose a photo to see the AI's result here. Use <b>Show an example result</b> to preview how a result looks.</div>
      <div id="result" hidden>
        <div style="display:flex;flex-direction:column;gap:12px">
          <span id="exampleBadge" class="badge" hidden>Example only · simulated, not a real model</span>
          <div id="verdict" class="verdict"><span class="label">Most likely</span><span class="big" id="verdictLabel">—</span><span class="mono" id="verdictConf"></span></div>
          <div id="lowConf" class="warnbox" hidden>The AI is unsure (below 60% confidence). Retake the photo closer, in better light, with the whole sea star in frame.</div>
          <div class="bars" id="bars"></div>
          <p class="advice" id="advice"></p>
        </div>
      </div>
      <form class="fields" id="logForm" autocomplete="off">
        <label class="f">Site<input type="text" id="fSite" placeholder="e.g. Fitzgerald Marine Reserve"></label>
        <label class="f">Date<input type="date" id="fDate"></label>
        <label class="f">Species<select id="fSpecies"><option>Ochre star</option><option>Sunflower star</option><option>Bat star</option><option>Giant pink star</option><option>Leather star</option><option>Other / unsure</option></select></label>
        <label class="f">Observer<input type="text" id="fObserver" placeholder="Your initials"></label>
        <label class="f full">Notes<textarea id="fNotes" placeholder="Lesions, twisted arms, water temperature, tide height"></textarea></label>
        <div class="full row"><button class="primary" type="submit" id="addBtn" disabled>Add to field log</button><span class="muted" id="addHint" style="font-size:13px">Check a photo first.</span></div>
      </form>
    </div>
  </section>

  <!-- LOG -->
  <section id="panel-log" role="tabpanel" hidden style="display:flex;flex-direction:column;gap:14px">
    <div class="stats" id="logStats"></div>
    <div class="row">
      <button id="copyLog" type="button">Copy log as CSV</button>
      <button id="clearExamples" type="button">Remove example rows</button>
      <span class="muted" style="font-size:13px">Saved in this browser only. Copy the CSV into your team spreadsheet regularly.</span>
    </div>
    <div class="tablewrap"><table id="logTable"><thead><tr><th>Date</th><th>Site</th><th>Species</th><th>AI result</th><th>Confidence</th><th>Observer</th><th>Notes</th><th></th></tr></thead><tbody></tbody></table></div>
  </section>

  <!-- TEST -->
  <section id="panel-test" role="tabpanel" hidden style="display:flex;flex-direction:column;gap:14px">
    <div class="card">
      <h2>Test the model on photos it has never seen</h2>
      <ol class="steps">
        <li>Keep about 20% of your labeled photos out of training as a test set.</li>
        <li>Rename each test photo so it starts with its true class, matching your model's class names: <code>healthy_014.jpg</code>, <code>early_007.jpg</code>, <code>late_031.jpg</code>.</li>
        <li>Select all test photos at once. StarCheck runs the model on each and builds your accuracy numbers and confusion matrix.</li>
      </ol>
      <div class="row"><label class="btn primary" id="testBtnLabel">Choose test photos<input id="testFiles" type="file" multiple accept="image/*"></label><span class="muted" id="testStatus" style="font-size:13px">Load a model first.</span></div>
      <div class="progress" aria-hidden="true"><div id="testProg"></div></div>
    </div>
    <div id="testResults" style="display:flex;flex-direction:column;gap:14px">
      <div class="stats" id="testStats"></div>
      <div class="card">
        <div class="row" style="justify-content:space-between"><h3>Confusion matrix</h3><button id="copyTest" type="button" disabled>Copy results as CSV</button></div>
        <p class="muted" style="font-size:13px">Rows are the true class, columns are what the AI said. Numbers on the diagonal are correct answers.</p>
        <div class="tablewrap"><table class="cm" id="cmTable"></table></div>
      </div>
      <div class="card"><h3>Photos the AI got wrong</h3><p class="muted" style="font-size:13px" id="missNote">Look for patterns: lighting, species, underwater color, partly hidden stars. Add more training photos like these, then retrain.</p><div class="misses" id="misses"></div></div>
    </div>
  </section>

  <!-- HISTORY -->
  <section id="panel-history" role="tabpanel" hidden style="display:flex;flex-direction:column;gap:14px">
    <div class="card">
      <h2>Rebuild California's outbreak history from public photos</h2>
      <p class="muted" style="font-size:14px">Run your model on iNaturalist sea star photos, then see where and when wasting appeared and whether it follows warm water. Prototype 2 of the project.</p>
      <div class="hsteps">
        <div class="hstep"><span class="num">Step 1 · Export</span><span style="font-size:14px">On <a href="https://www.inaturalist.org/observations/export" target="_blank" rel="noopener">iNaturalist's export page</a>, filter to sea stars (<i>Asteroidea</i>), California, research grade, with photos. Include the columns <code>id</code>, <code>observed_on</code>, <code>latitude</code>, <code>longitude</code>, <code>image_url</code>, <code>license</code>, <code>common_name</code>, <code>place_guess</code>.</span></div>
        <div class="hstep"><span class="num">Step 2 · Download photos</span><span style="font-size:14px">Paste the script below into Google Colab, upload your CSV and run it. It saves each photo as <code>&lt;id&gt;.jpg</code> in <code>photos.zip</code>. Unzip it on your computer.</span><button id="copyPy" type="button">Copy Colab script</button></div>
        <div class="hstep"><span class="num">Step 3 · Analyze here</span><span style="font-size:14px">Load your model above, then load the CSV and the photos. Optionally add a monthly ocean temperature CSV with columns <code>month</code> (2014-08) and <code>anomaly_c</code> from NOAA sea surface temperature data.</span></div>
      </div>
      <div class="row">
        <label class="btn">iNaturalist CSV<input id="hCsv" type="file" accept=".csv,text/csv"></label>
        <label class="btn">Photos<input id="hPhotos" type="file" multiple accept="image/*"></label>
        <label class="btn">Photo folder<input id="hFolder" type="file" webkitdirectory multiple></label>
        <label class="btn">Ocean temperature CSV (optional)<input id="hTemps" type="file" accept=".csv,text/csv"></label>
      </div>
      <div class="row">
        <label class="f" style="flex-direction:row;align-items:center;gap:8px">Keep results above<select id="hConf" style="width:auto"><option value="0.5">50%</option><option value="0.6">60%</option><option value="0.7" selected>70%</option><option value="0.8">80%</option></select>confidence</label>
        <button class="primary" id="hRun" type="button">Analyze photos</button>
        <span class="muted" id="hStatus" style="font-size:13px">Nothing loaded yet. The charts below show example data.</span>
      </div>
      <div class="progress" aria-hidden="true"><div id="hProg"></div></div>
      <details><summary class="muted" style="cursor:pointer;font-size:13.5px">Show the Colab script</summary><pre id="pyCode"></pre></details>
    </div>

    <span id="hBadge" class="badge">Example data · made up to show the layout, not real results</span>
    <div class="stats" id="hStats"></div>

    <div class="card">
      <div class="row" style="justify-content:space-between"><h3 id="hMapTitle">Where and when sick sea stars were photographed</h3><div class="legend"><span><i style="background:var(--good)"></i>Healthy</span><span><i style="background:var(--warn)"></i>Early wasting</span><span><i style="background:var(--bad)"></i>Late wasting</span></div></div>
      <p class="muted" style="font-size:13px">Each dot is one photo, placed by year and by how far north it was taken. Hover a dot for details.</p>
      <svg id="hMap" role="img" aria-label="Photos by year and latitude, colored by disease stage"></svg>
    </div>

    <div class="grid2">
      <div class="card"><h3>Share of photos showing wasting, by year</h3><div class="yrs" id="hYears"></div></div>
      <div class="card"><h3>Wasting rate by ocean temperature</h3><p class="muted" style="font-size:13px" id="hTempNote">Compared with normal for that month.</p><div class="yrs" id="hTempBars"></div></div>
    </div>
    <div class="row"><button id="hCopy" type="button" disabled>Copy results as CSV</button><span class="muted" style="font-size:13px">Paste into a spreadsheet to make graphs for your write-up. Credit iNaturalist and each photographer.</span></div>
  </section>

  <!-- GUIDE -->
  <section id="panel-guide" role="tabpanel" hidden style="display:flex;flex-direction:column;gap:14px">
    <p class="muted">Use these descriptions when labeling training photos, so every teammate labels the same way. Illustrations are simplified drawings, not real photos.</p>
    <div class="guide">
      <div class="card"><canvas id="g-healthy" width="400" height="300" aria-label="Drawing of a healthy sea star"></canvas><span class="chip healthy">Healthy</span><ul><li>Arms full and firm, holding their shape</li><li>No white spots or open sores</li><li>Body raised, not flattened</li></ul></div>
      <div class="card"><canvas id="g-early" width="400" height="300" aria-label="Drawing of a sea star with early wasting"></canvas><span class="chip early">Early wasting</span><ul><li>Small white lesions on arms or center</li><li>Arms twisting, curling or limp</li><li>Body starting to deflate</li></ul></div>
      <div class="card"><canvas id="g-late" width="400" height="300" aria-label="Drawing of a sea star with late wasting"></canvas><span class="chip late">Late wasting</span><ul><li>Large lesions, tissue breaking down</li><li>One or more arms detached or missing</li><li>Body losing structure</li></ul></div>
    </div>
    <div class="card">
      <h3>In the field</h3>
      <ul class="steps" style="list-style:disc">
        <li>Photograph only. Never touch, move or collect sea stars; many tide pools are protected areas.</li>
        <li>Rinse and dry boots between sites. Wasting is caused by a bacterium and could spread on gear.</li>
        <li>Report suspected outbreaks to MARINe at UC Santa Cruz (marine.ucsc.edu) with photos, place and date.</li>
      </ul>
    </div>
  </section>

  <footer>StarCheck is a student prototype for an eCybermission project. It is not a diagnostic tool; a marine scientist should confirm any suspected case.</footer>
</div>

<script src="https://cdn.jsdelivr.net/npm/@tensorflow/tfjs@4.22.0/dist/tf.min.js"></script>
<script>
(function(){
const $ = s => document.querySelector(s);
const state = { model:null, labels:[], size:224, current:null };
const LS_LOG = 'starcheck-log-v1', LS_TAB = 'starcheck-tab';
const TABS = ['check','log','test','history','guide'];

function toast(msg){ const t=document.createElement('div'); t.className='toast'; t.textContent=msg; document.body.appendChild(t); setTimeout(()=>t.remove(),2200); }
function lsGet(k,d){ try{ const v=localStorage.getItem(k); return v?JSON.parse(v):d; }catch(e){ return d; } }
function lsSet(k,v){ try{ localStorage.setItem(k,JSON.stringify(v)); }catch(e){} }
function esc(s){ return String(s??'').replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c])); }
function stageOf(label){ const l=String(label).toLowerCase(); if(l.includes('healthy')) return 'healthy'; if(l.includes('early')) return 'early'; if(l.includes('late')||l.includes('severe')) return 'late'; return 'other'; }
const ADVICE = {
  healthy:'No signs of wasting detected. Log it: healthy sightings matter as much as sick ones for mapping outbreaks.',
  early:'Possible early wasting. In a lab or aquarium, isolate this animal and tell staff. In the field, log the site and report it to MARINe with this photo.',
  late:'Signs of advanced wasting. Report it to MARINe with the photo, site and date. Do not touch the animal, and rinse your boots before visiting another site.',
  other:'Result recorded. Check this class in your model and the disease guide.'
};

/* ---------- tabs ---------- */
function showTab(name){
  document.querySelectorAll('nav.tabs button').forEach(b=>b.setAttribute('aria-selected', String(b.dataset.tab===name)));
  TABS.forEach(n=>{ const p=$('#panel-'+n); p.hidden = n!==name; });
  lsSet(LS_TAB,name);
  if(name==='guide') drawGuide();
  if(name==='history') renderHistory();
}
document.querySelectorAll('nav.tabs button').forEach(b=>b.addEventListener('click',()=>showTab(b.dataset.tab)));

/* ---------- model loading ---------- */
$('#modelFiles').addEventListener('change', async e=>{
  const files=[...e.target.files]; e.target.value='';
  if(!files.length) return;
  if(typeof tf==='undefined'){ toast('The AI library did not load. Check your connection and reload.'); return; }
  try{
    let modelFile=null, metaFile=null; const weights=[];
    for(const f of files){
      const n=f.name.toLowerCase();
      if(n.endsWith('.bin')) weights.push(f);
      else if(n.endsWith('.json')){
        const txt=await f.text(); let j={}; try{ j=JSON.parse(txt); }catch(_){}
        if(j.modelTopology||j.weightsManifest) modelFile=f; else if(j.labels) metaFile={file:f,json:j};
      }
    }
    if(!modelFile||!weights.length) throw new Error('Select model.json and weights.bin together (plus metadata.json for class names).');
    $('#modelPillText').textContent='Loading model…';
    const model=await tf.loadLayersModel(tf.io.browserFiles([modelFile,...weights]));
    const shape=model.inputs[0].shape; state.size=shape[1]||224;
    const nOut=model.outputs[0].shape.at(-1);
    state.labels = metaFile&&metaFile.json.labels&&metaFile.json.labels.length===nOut ? metaFile.json.labels : Array.from({length:nOut},(_,i)=>'Class '+(i+1));
    tf.tidy(()=>model.predict(tf.zeros([1,state.size,state.size,3])));
    state.model=model;
    $('#modelPill').classList.add('on');
    $('#modelPillText').textContent='Model loaded · '+state.labels.length+' classes';
    $('#modelHelp').innerHTML='Classes: '+state.labels.map(l=>'<span class="chip '+stageOf(l)+'">'+esc(l)+'</span>').join(' ');
    $('#testStatus').textContent='Ready. File names must start with: '+state.labels.map(keyOf).join(', ');
    toast('Model loaded');
    if($('#photo').src && !$('#photo').hidden && !state.current?.example) classify($('#photo'));
  }catch(err){
    $('#modelPill').classList.remove('on'); $('#modelPillText').textContent='No model loaded';
    toast(err.message||'Could not load that model');
  }
});

function toInput(img){
  const s=state.size, c=document.createElement('canvas'); c.width=s; c.height=s;
  const w=img.naturalWidth||img.width, h=img.naturalHeight||img.height, side=Math.min(w,h);
  c.getContext('2d').drawImage(img,(w-side)/2,(h-side)/2,side,side,0,0,s,s);
  return c;
}
async function predict(img){
  const c=toInput(img);
  const out=tf.tidy(()=>state.model.predict(tf.browser.fromPixels(c).toFloat().div(127).sub(1).expandDims(0)));
  const probs=Array.from(await out.data()); out.dispose();
  return state.labels.map((l,i)=>({label:l,p:probs[i]})).sort((a,b)=>b.p-a.p);
}
function loadImg(url){ return new Promise(res=>{ const im=new Image(); im.onload=()=>res(im); im.onerror=()=>res(null); im.src=url; }); }

/* ---------- check a photo ---------- */
function setPhoto(src){ const im=$('#photo'); im.src=src; im.hidden=false; $('#photoEmpty').hidden=true; }
function loadFile(f){
  if(!f||!f.type.startsWith('image/')) return;
  const url=URL.createObjectURL(f); setPhoto(url);
  $('#photo').onload=()=>{ if(state.model) classify($('#photo')); else { showEmpty('Photo ready. Load your model files above to check it.'); } };
}
function showEmpty(msg){ $('#result').hidden=true; $('#resultEmpty').hidden=false; $('#resultEmpty').textContent=msg; $('#addBtn').disabled=true; $('#addHint').textContent='Check a photo first.'; }
async function classify(img){
  try{ const res=await predict(img); renderResult(res,false); }catch(e){ toast('Could not check that photo'); }
}
function renderResult(res, example){
  state.current={res, example};
  const top=res[0], st=stageOf(top.label);
  $('#resultEmpty').hidden=true; $('#result').hidden=false;
  $('#exampleBadge').hidden=!example;
  $('#verdict').className='verdict '+st;
  $('#verdictLabel').textContent=top.label;
  $('#verdictConf').textContent=(top.p*100).toFixed(1)+'% confidence';
  $('#lowConf').hidden = top.p>=0.6;
  $('#bars').innerHTML=res.map(r=>'<div class="bar"><span>'+esc(r.label)+'</span><div class="track"><div class="fill '+stageOf(r.label)+'" style="width:'+(r.p*100).toFixed(1)+'%"></div></div><span class="pct mono">'+(r.p*100).toFixed(0)+'%</span></div>').join('');
  $('#advice').textContent=ADVICE[st];
  $('#addBtn').disabled=false;
  $('#addHint').textContent= example ? 'Example results are saved with an Example tag.' : 'Adds this result to your field log.';
}
$('#photoInput').addEventListener('change',e=>{ loadFile(e.target.files[0]); e.target.value=''; });
const drop=$('#drop');
['dragenter','dragover'].forEach(ev=>drop.addEventListener(ev,e=>{e.preventDefault();drop.classList.add('drag');}));
['dragleave','drop'].forEach(ev=>drop.addEventListener(ev,e=>{e.preventDefault();drop.classList.remove('drag');}));
drop.addEventListener('drop',e=>loadFile(e.dataTransfer.files[0]));
$('#exampleBtn').addEventListener('click',()=>{
  const c=document.createElement('canvas'); c.width=800; c.height=600; drawStar(c,'early',7);
  $('#photo').onload=null; setPhoto(c.toDataURL('image/jpeg',0.9));
  renderResult([{label:'Early wasting',p:0.81},{label:'Late wasting',p:0.12},{label:'Healthy',p:0.07}], true);
  if(!$('#fSite').value) $('#fSite').value='Example site';
});

/* ---------- field log ---------- */
const today=()=>{ const d=new Date(); return d.getFullYear()+'-'+String(d.getMonth()+1).padStart(2,'0')+'-'+String(d.getDate()).padStart(2,'0'); };
$('#fDate').value=today();
const EXAMPLES=[
  {date:'2026-12-06',site:'Fitzgerald Marine Reserve',species:'Ochre star',result:'Healthy',conf:0.94,observer:'SC',notes:'Mid pool, firm arms',example:true},
  {date:'2026-12-06',site:'Fitzgerald Marine Reserve',species:'Ochre star',result:'Early wasting',conf:0.77,observer:'SC',notes:'Two small white lesions on one arm',example:true},
  {date:'2026-12-07',site:'Pescadero State Beach',species:'Bat star',result:'Healthy',conf:0.88,observer:'JL',notes:'',example:true}
];
let log=lsGet(LS_LOG,null); if(!Array.isArray(log)) log=EXAMPLES.slice();
function saveLog(){ lsSet(LS_LOG,log); renderLog(); }
function renderLog(){
  const tb=$('#logTable tbody');
  if(!log.length){ tb.innerHTML='<tr><td colspan="8" class="muted">No entries yet. Check a photo, then use Add to field log.</td></tr>'; }
  else tb.innerHTML=log.map((r,i)=>'<tr><td class="mono">'+esc(r.date)+'</td><td>'+esc(r.site)+(r.example?'<span class="ex">Example</span>':'')+'</td><td>'+esc(r.species)+'</td><td><span class="chip '+stageOf(r.result)+'">'+esc(r.result)+'</span></td><td class="mono">'+(r.conf*100).toFixed(0)+'%</td><td>'+esc(r.observer)+'</td><td style="white-space:normal;min-width:12em">'+esc(r.notes)+'</td><td><button type="button" data-del="'+i+'" aria-label="Delete entry">Delete</button></td></tr>').join('');
  const n=log.length, c=s=>log.filter(r=>stageOf(r.result)===s).length;
  const sites=new Set(log.map(r=>r.site).filter(Boolean)).size;
  $('#logStats').innerHTML=[
    ['Sea stars checked',n,'total entries'],
    ['Healthy',c('healthy'),'no signs of wasting'],
    ['Wasting',c('early')+c('late'),c('early')+' early · '+c('late')+' late'],
    ['Sites',sites,'places surveyed']
  ].map(s=>'<div class="stat"><div class="label">'+s[0]+'</div><div class="n">'+s[1]+'</div><div class="d">'+s[2]+'</div></div>').join('');
}
$('#logTable').addEventListener('click',e=>{ const i=e.target.dataset.del; if(i!==undefined){ log.splice(Number(i),1); saveLog(); } });
$('#logForm').addEventListener('submit',e=>{
  e.preventDefault(); if(!state.current) return;
  const top=state.current.res[0];
  log.unshift({date:$('#fDate').value||today(),site:$('#fSite').value.trim()||'Unnamed site',species:$('#fSpecies').value,result:top.label,conf:top.p,observer:$('#fObserver').value.trim(),notes:$('#fNotes').value.trim(),example:!!state.current.example});
  saveLog(); $('#fNotes').value=''; toast('Added to field log');
});
$('#clearExamples').addEventListener('click',()=>{ log=log.filter(r=>!r.example); saveLog(); toast('Example rows removed'); });
function csvCell(v){ const s=String(v??''); return /[",\n]/.test(s)?'"'+s.replace(/"/g,'""')+'"':s; }
async function copyText(txt,msg){
  try{ await navigator.clipboard.writeText(txt); toast(msg); }
  catch(e){ const ta=document.createElement('textarea'); ta.value=txt; ta.style.cssText='position:fixed;inset:20% 10% auto;height:50%;z-index:30'; document.body.appendChild(ta); ta.select(); toast('Press Ctrl/Cmd+C to copy, then click away'); ta.addEventListener('blur',()=>ta.remove()); ta.focus(); }
}
$('#copyLog').addEventListener('click',()=>{
  const rows=[['date','site','species','ai_result','confidence','observer','notes','example']].concat(log.map(r=>[r.date,r.site,r.species,r.result,r.conf.toFixed(3),r.observer,r.notes,r.example?'yes':'no']));
  copyText(rows.map(r=>r.map(csvCell).join(',')).join('\n'),'Log copied as CSV');
});

/* ---------- test accuracy ---------- */
function keyOf(label){ return String(label).toLowerCase().split(/[\s_\-]+/)[0]; }
let lastTest=null;
$('#testFiles').addEventListener('change', async e=>{
  const files=[...e.target.files]; e.target.value='';
  if(!state.model){ toast('Load your model first'); return; }
  if(!files.length) return;
  const L=state.labels, keys=L.map(keyOf), k=L.length;
  const cm=Array.from({length:k},()=>Array(k).fill(0)); const misses=[]; const rows=[]; let skipped=0;
  const prog=$('#testProg');
  for(let i=0;i<files.length;i++){
    const f=files[i], name=f.name.toLowerCase();
    const t=keys.findIndex(key=>name.startsWith(key));
    if(t<0){ skipped++; continue; }
    const url=URL.createObjectURL(f);
    const img=await loadImg(url);
    if(!img){ skipped++; URL.revokeObjectURL(url); continue; }
    const res=await predict(img); const pIdx=L.indexOf(res[0].label);
    cm[t][pIdx]++; rows.push([f.name,L[t],res[0].label,res[0].p.toFixed(3)]);
    if(pIdx!==t){ const c=document.createElement('canvas'); c.width=160; c.height=160; const s=Math.min(img.width,img.height); c.getContext('2d').drawImage(img,(img.width-s)/2,(img.height-s)/2,s,s,0,0,160,160); misses.push({name:f.name,truth:L[t],pred:res[0].label,p:res[0].p,thumb:c.toDataURL('image/jpeg',0.8)}); }
    URL.revokeObjectURL(url);
    prog.style.width=((i+1)/files.length*100)+'%';
    $('#testStatus').textContent='Checked '+(i+1)+' of '+files.length;
    if(i%5===4) await new Promise(r=>setTimeout(r,0));
  }
  lastTest={cm,rows,L};
  renderTest(cm,L,misses,skipped);
  $('#testStatus').textContent='Done: '+rows.length+' photos tested'+(skipped?', '+skipped+' skipped (name did not match a class)':'');
});
function renderTest(cm,L,misses,skipped){
  const k=L.length, total=cm.flat().reduce((a,b)=>a+b,0), correct=L.reduce((a,_,i)=>a+cm[i][i],0);
  const hi=L.findIndex(l=>stageOf(l)==='healthy'), ei=L.findIndex(l=>stageOf(l)==='early');
  const rowSum=i=>cm[i].reduce((a,b)=>a+b,0);
  const pct=(a,b)=>b?(a/b*100).toFixed(1)+'%':'—';
  const sickCaught = ei>=0 ? cm[ei].reduce((a,v,j)=>a+(j!==hi?v:0),0) : 0;
  const stats=[
    ['Overall accuracy',pct(correct,total),correct+' of '+total+' correct'],
    ['Early cases flagged as sick',ei>=0?pct(sickCaught,rowSum(ei)):'—',ei>=0?'early photos not called healthy':'needs an "early" class'],
    ['False alarms',hi>=0?pct(rowSum(hi)-cm[hi][hi],rowSum(hi)):'—',hi>=0?'healthy stars flagged as sick':'needs a "healthy" class'],
    ['Photos tested',total,skipped?skipped+' skipped':'all matched a class']
  ];
  $('#testStats').innerHTML=stats.map(s=>'<div class="stat"><div class="label">'+s[0]+'</div><div class="n">'+s[1]+'</div><div class="d">'+s[2]+'</div></div>').join('');
  const max=Math.max(1,...cm.flat());
  let h='<thead><tr><th>True ↓ / AI →</th>'+L.map(l=>'<th>'+esc(l)+'</th>').join('')+'<th>Recall</th></tr></thead><tbody>';
  for(let i=0;i<k;i++){
    h+='<tr><th scope="row" style="background:var(--surface);text-transform:none;letter-spacing:0;font-size:13.5px;color:var(--fg)">'+esc(L[i])+'</th>';
    for(let j=0;j<k;j++){ const v=cm[i][j], a=(v/max*0.55).toFixed(2), col=i===j?'var(--good)':'var(--bad)'; h+='<td class="cell'+(i===j?' diag':'')+'" style="background:color-mix(in srgb, '+col+' '+(a*100)+'%, transparent)">'+v+'</td>'; }
    h+='<td class="cell">'+pct(cm[i][i],rowSum(i))+'</td></tr>';
  }
  $('#cmTable').innerHTML=h+'</tbody>';
  $('#misses').innerHTML=misses.length?misses.slice(0,60).map(m=>'<figure><img src="'+m.thumb+'" alt=""><figcaption><b style="overflow:hidden;text-overflow:ellipsis;white-space:nowrap">'+esc(m.name)+'</b><span>True: '+esc(m.truth)+'</span><span>AI: '+esc(m.pred)+' ('+(m.p*100).toFixed(0)+'%)</span></figcaption></figure>').join(''):'<p class="muted">No mistakes on this set.</p>';
  $('#copyTest').disabled=false;
}
function renderTestSample(){
  const L=['Healthy','Early wasting','Late wasting'];
  const cm=[[52,5,1],[7,38,4],[0,3,41]];
  renderTest(cm,L,[],0);
  $('#testStats').insertAdjacentHTML('afterbegin','<div style="flex-basis:100%"><span class="badge">Example numbers · load a model and test photos to see your own</span></div>');
  $('#copyTest').disabled=true;
  $('#misses').innerHTML='<p class="muted">Your misclassified photos will appear here.</p>';
}
$('#copyTest').addEventListener('click',()=>{
  if(!lastTest) return;
  const {cm,rows,L}=lastTest;
  let txt='file,true_class,ai_class,confidence\n'+rows.map(r=>r.map(csvCell).join(',')).join('\n');
  txt+='\n\nconfusion matrix (rows=true; cols=AI)\n,'+L.map(csvCell).join(',')+'\n'+cm.map((r,i)=>csvCell(L[i])+','+r.join(',')).join('\n');
  copyText(txt,'Test results copied as CSV');
});

/* ---------- outbreak history ---------- */
const PY = [
'# StarCheck photo downloader for Google Colab',
'# 1. Click the folder icon on the left and upload your iNaturalist export CSV',
'# 2. Set CSV_NAME to its file name, then run this cell',
'import csv, os, time, zipfile, urllib.request',
'',
'CSV_NAME = "observations.csv"   # your export file',
'MAX_PHOTOS = 2000               # about 35 minutes at one photo per second',
'OK_LICENSES = {"cc0", "cc-by", "cc-by-nc"}',
'',
'os.makedirs("photos", exist_ok=True)',
'rows = list(csv.DictReader(open(CSV_NAME, encoding="utf-8")))',
'done = 0',
'for r in rows:',
'    url = r.get("image_url", "")',
'    if not url or r.get("license", "").lower() not in OK_LICENSES:',
'        continue',
'    path = f"photos/{r[\'id\']}.jpg"',
'    if not os.path.exists(path):',
'        try:',
'            urllib.request.urlretrieve(url, path)',
'        except Exception as e:',
'            print("skipped", r["id"], e)',
'            continue',
'        time.sleep(1)  # be polite to iNaturalist: one photo per second',
'    done += 1',
'    if done % 100 == 0:',
'        print(done, "photos")',
'    if done >= MAX_PHOTOS:',
'        break',
'',
'with zipfile.ZipFile("photos.zip", "w") as z:',
'    for f in os.listdir("photos"):',
'        z.write(os.path.join("photos", f), f)',
'print("Done:", done, "photos. Download photos.zip from the file panel and unzip it.")'
].join('\n');
$('#pyCode').textContent=PY;
$('#copyPy').addEventListener('click',()=>copyText(PY,'Colab script copied'));

function parseCSV(text){
  const rows=[]; let row=[], cell='', q=false;
  for(let i=0;i<text.length;i++){ const ch=text[i];
    if(q){ if(ch==='"'){ if(text[i+1]==='"'){cell+='"';i++;} else q=false; } else cell+=ch; }
    else if(ch==='"') q=true;
    else if(ch===','){ row.push(cell); cell=''; }
    else if(ch==='\n'||ch==='\r'){ if(ch==='\r'&&text[i+1]==='\n') i++; row.push(cell); rows.push(row); row=[]; cell=''; }
    else cell+=ch; }
  if(cell||row.length){ row.push(cell); rows.push(row); }
  const head=(rows.shift()||[]).map(h=>h.trim().toLowerCase().replace(/^\ufeff/,''));
  return rows.filter(r=>r.length>1).map(r=>Object.fromEntries(head.map((h,i)=>[h,(r[i]||'').trim()])));
}
const H={ csv:null, photos:new Map(), temps:null, results:null };
function hNote(){ const p=H.photos.size, c=H.csv?H.csv.length:0, m=H.csv?H.csv.filter(r=>H.photos.has(String(r.id))).length:0;
  $('#hStatus').textContent=(c?c+' observations':'No CSV')+' · '+(p?p+' photos':'no photos')+(c&&p?' · '+m+' matched':'')+(H.temps?' · '+H.temps.size+' months of temperature':'')+(state.model?'':' · load your model to analyze'); }
$('#hCsv').addEventListener('change',async e=>{ const f=e.target.files[0]; e.target.value=''; if(!f) return; try{ H.csv=parseCSV(await f.text()); if(!H.csv.length||!('id' in H.csv[0])) throw 0; hNote(); }catch(_){ H.csv=null; toast('That CSV needs an id column. Use the iNaturalist export.'); } });
function addPhotos(files){ for(const f of files){ if(!/\.(jpe?g|png|webp)$/i.test(f.name)) continue; H.photos.set(f.name.replace(/\.[^.]+$/,''),f); } hNote(); }
$('#hPhotos').addEventListener('change',e=>{ addPhotos([...e.target.files]); e.target.value=''; });
$('#hFolder').addEventListener('change',e=>{ addPhotos([...e.target.files]); e.target.value=''; });
$('#hTemps').addEventListener('change',async e=>{ const f=e.target.files[0]; e.target.value=''; if(!f) return;
  const rows=parseCSV(await f.text()); const m=new Map();
  for(const r of rows){ const mo=(r.month||r.date||'').slice(0,7), v=parseFloat(r.anomaly_c??r.anomaly); if(/^\d{4}-\d{2}$/.test(mo)&&isFinite(v)) m.set(mo,v); }
  if(!m.size){ toast('Temperature CSV needs month and anomaly_c columns'); return; }
  H.temps=m; hNote(); if(H.results) renderHistory(); });
$('#hRun').addEventListener('click',async ()=>{
  if(!state.model){ toast('Load your model first'); return; }
  if(!H.csv){ toast('Load your iNaturalist CSV first'); return; }
  const todo=H.csv.filter(r=>H.photos.has(String(r.id)));
  if(!todo.length){ toast('No photos match the CSV. Photos must be named by observation id.'); return; }
  const min=Number($('#hConf').value), out=[]; let low=0, bad=0;
  $('#hRun').disabled=true;
  for(let i=0;i<todo.length;i++){
    const r=todo[i], url=URL.createObjectURL(H.photos.get(String(r.id))), img=await loadImg(url);
    URL.revokeObjectURL(url);
    const lat=parseFloat(r.latitude), date=(r.observed_on||'').slice(0,10);
    if(img && isFinite(lat) && /^\d{4}-\d{2}-\d{2}$/.test(date)){
      const top=(await predict(img))[0];
      if(top.p>=min) out.push({id:r.id,date,lat,lng:parseFloat(r.longitude),species:r.common_name||r.scientific_name||'',place:r.place_guess||'',label:top.label,stage:stageOf(top.label),conf:top.p});
      else low++;
    } else bad++;
    $('#hProg').style.width=((i+1)/todo.length*100)+'%';
    $('#hStatus').textContent='Checked '+(i+1)+' of '+todo.length;
    if(i%5===4) await new Promise(res=>setTimeout(res,0));
  }
  $('#hRun').disabled=false;
  H.results=out; renderHistory();
  $('#hStatus').textContent='Done: '+out.length+' photos kept'+(low?', '+low+' below '+Math.round(min*100)+'% confidence':'')+(bad?', '+bad+' missing a date or location':'');
});
$('#hCopy').addEventListener('click',()=>{ if(!H.results) return;
  const rows=[['id','date','latitude','longitude','species','place','ai_label','confidence','water_anomaly_c']].concat(H.results.map(r=>[r.id,r.date,r.lat,r.lng,r.species,r.place,r.label,r.conf.toFixed(3),H.temps&&H.temps.has(r.date.slice(0,7))?H.temps.get(r.date.slice(0,7)):'']));
  copyText(rows.map(r=>r.map(csvCell).join(',')).join('\n'),'Results copied as CSV'); });

const EX_SITES=[[32.85,'La Jolla'],[33.54,'Laguna Beach'],[34.40,'Santa Barbara'],[35.45,'Cayucos'],[36.62,'Pacific Grove'],[36.95,'Santa Cruz'],[37.52,'Fitzgerald Marine Reserve'],[38.31,'Bodega Bay'],[39.31,'Mendocino'],[41.75,'Crescent City']];
let EX=null;
function exampleData(){
  if(EX) return EX; const r=rng(42), pts=[], temps=new Map();
  const rate={2013:.2,2014:.46,2015:.33,2016:.15,2017:.08};
  for(let y=2010;y<=2026;y++){
    for(let mo=1;mo<=12;mo++){ let a=(r()-.5)*.6; if(y===2014||y===2015) a+=1.4; if(y===2016&&mo<7) a+=.8; if(y===2026&&mo>=5) a+=.9; temps.set(y+'-'+String(mo).padStart(2,'0'),Math.round(a*100)/100); }
    const n=Math.round(14+(y-2010)*4.5);
    for(let k=0;k<n;k++){ const s=EX_SITES[Math.floor(r()*EX_SITES.length)], mo=1+Math.floor(r()*12), d=1+Math.floor(r()*28);
      const a=temps.get(y+'-'+String(mo).padStart(2,'0')); const p=(rate[y]??.05)+(a>1?.08:0);
      const st=r()<p?(r()<.55?'early':'late'):'healthy';
      pts.push({id:'example-'+pts.length,date:y+'-'+String(mo).padStart(2,'0')+'-'+String(d).padStart(2,'0'),lat:s[0]+(r()-.5)*.35,lng:0,species:r()<.7?'Ochre star':'Bat star',place:s[1],stage:st,label:st==='healthy'?'Healthy':st==='early'?'Early wasting':'Late wasting',conf:.72+r()*.27}); }
  }
  EX={pts,temps}; return EX;
}
const PLACES=[[32.72,'San Diego'],[34.05,'Los Angeles'],[35.37,'Morro Bay'],[36.6,'Monterey'],[37.77,'San Francisco'],[39.31,'Mendocino'],[41.76,'Crescent City']];
const yearOf=d=>Number(d.slice(0,4))+(Number(d.slice(5,7))-1)/12+(Number(d.slice(8,10))-1)/365;
function renderHistory(){
  const real=!!H.results, ex=exampleData(), pts=real?H.results:ex.pts, temps=real?H.temps:ex.temps;
  $('#hBadge').hidden=real; $('#hCopy').disabled=!real;
  const sick=p=>p.stage==='early'||p.stage==='late';
  const years={}; for(const p of pts){ const y=p.date.slice(0,4); (years[y]=years[y]||{n:0,s:0}); years[y].n++; if(sick(p)) years[y].s++; }
  const ys=Object.keys(years).sort(), withN=ys.filter(y=>years[y].n>=10);
  const peak=withN.reduce((b,y)=>!b||years[y].s/years[y].n>years[b].s/years[b].n?y:b,null);
  const total=pts.length, sTot=pts.filter(sick).length;
  const bins=[['Cooler than normal (below 0 °C)',a=>a<0],['Near normal (0 to +0.5 °C)',a=>a>=0&&a<.5],['Warmer (+0.5 to +1 °C)',a=>a>=.5&&a<1],['Much warmer (+1 °C or more)',a=>a>=1]];
  let tb=null; if(temps&&temps.size){ tb=bins.map(([name,f])=>{ let n=0,s=0; for(const p of pts){ const a=temps.get(p.date.slice(0,7)); if(a===undefined||!f(a)) continue; n++; if(sick(p)) s++; } return {name,n,s}; }); }
  const pc=(s,n)=>n?(s/n*100).toFixed(1)+'%':'—';
  const warm=tb&&tb[3].n&&tb[1].n?(tb[3].s/tb[3].n)/((tb[1].s/tb[1].n)||1e-9):null;
  $('#hStats').innerHTML=[
    ['Photos analyzed',total.toLocaleString(),ys.length?ys[0]+' to '+ys.at(-1):'no data'],
    ['Showing wasting',pc(sTot,total),sTot+' photos, early or late'],
    ['Worst year',peak||'—',peak?pc(years[peak].s,years[peak].n)+' of '+years[peak].n+' photos':'needs 10+ photos a year'],
    ['Warm water vs normal',warm?warm.toFixed(1)+'×':'—',warm?'wasting rate at +1 °C or more vs near normal':'add an ocean temperature CSV']
  ].map(s=>'<div class="stat"><div class="label">'+esc(s[0])+'</div><div class="n">'+esc(s[1])+'</div><div class="d">'+esc(s[2])+'</div></div>').join('');
  const maxR=Math.max(.01,...ys.map(y=>years[y].s/years[y].n));
  $('#hYears').innerHTML=ys.length?ys.map(y=>{ const v=years[y], rr=v.s/v.n; return '<div class="yr'+(y===peak?' peak':'')+'"><span class="mono">'+esc(y)+'</span><div class="track"><div class="fill" style="width:'+(rr/maxR*100).toFixed(1)+'%"></div></div><span class="v">'+(rr*100).toFixed(0)+'% of '+v.n+'</span></div>'; }).join(''):'<p class="muted">No results yet.</p>';
  if(tb){ const mx=Math.max(.01,...tb.map(b=>b.n?b.s/b.n:0)); $('#hTempNote').textContent='Each photo is matched to how warm the ocean was that month, compared with normal.';
    $('#hTempBars').innerHTML=tb.map(b=>'<div class="yr tb"><span>'+esc(b.name)+'</span><div class="track"><div class="fill" style="width:'+(b.n?(b.s/b.n/mx*100).toFixed(1):0)+'%"></div></div><span class="v">'+(b.n?(b.s/b.n*100).toFixed(0)+'% of '+b.n:'no photos')+'</span></div>').join(''); }
  else { $('#hTempNote').textContent='Add a monthly ocean temperature CSV (month, anomaly_c) to compare wasting rates in warm and normal water.'; $('#hTempBars').innerHTML=''; }
  drawMap(pts);
}
let mapPts=[];
function drawMap(pts){
  mapPts=pts; const svg=$('#hMap'), W=svg.clientWidth||700, Hh=340, L=W<520?78:104, R=14, T=10, B=30;
  if(!pts.length){ svg.innerHTML=''; return; }
  const y0=Math.floor(Math.min(...pts.map(p=>yearOf(p.date)))), y1=Math.floor(Math.max(...pts.map(p=>yearOf(p.date))))+1;
  const X=v=>L+(v-y0)/(y1-y0)*(W-L-R), Y=lat=>T+(42-lat)/(42-32.4)*(Hh-T-B);
  const step=(y1-y0)>12?(W<520?4:2):1; let g='';
  for(let y=y0;y<=y1;y+=step) g+='<line x1="'+X(y)+'" x2="'+X(y)+'" y1="'+T+'" y2="'+(Hh-B)+'" stroke="var(--line)" stroke-width="1"/><text x="'+X(y)+'" y="'+(Hh-10)+'" text-anchor="middle" font-size="12" fill="var(--muted)">'+y+'</text>';
  for(const [lat,n] of PLACES) g+='<line x1="'+L+'" x2="'+(W-R)+'" y1="'+Y(lat)+'" y2="'+Y(lat)+'" stroke="var(--line)" stroke-dasharray="2 4"/><text x="'+(L-8)+'" y="'+(Y(lat)+4)+'" text-anchor="end" font-size="12" fill="var(--muted)">'+esc(n)+'</text>';
  const col={healthy:'var(--good)',early:'var(--warn)',late:'var(--bad)',other:'var(--muted)'};
  const order=['healthy','other','early','late'];
  const dots=pts.map((p,i)=>({p,i})).sort((a,b)=>order.indexOf(a.p.stage)-order.indexOf(b.p.stage)).map(({p,i})=>'<circle data-i="'+i+'" cx="'+X(yearOf(p.date)).toFixed(1)+'" cy="'+Y(p.lat).toFixed(1)+'" r="'+(p.stage==='healthy'?3.2:4.2)+'" fill="'+col[p.stage]+'" fill-opacity="'+(p.stage==='healthy'?0.45:0.95)+'" stroke="var(--surface)" stroke-width="'+(p.stage==='healthy'?0:1.2)+'"/>').join('');
  svg.setAttribute('viewBox','0 0 '+W+' '+Hh); svg.innerHTML=g+dots;
}
const tip=document.createElement('div'); tip.className='tip'; tip.hidden=true; document.body.appendChild(tip);
$('#hMap').addEventListener('pointermove',e=>{ const c=e.target.closest('circle'); if(!c){ tip.hidden=true; return; } const p=mapPts[Number(c.dataset.i)]; if(!p) return;
  tip.textContent=p.date+' · '+(p.place||'unknown place')+' · '+(p.species||'sea star')+' · '+p.label+' ('+Math.round(p.conf*100)+'%)'; tip.hidden=false;
  tip.style.left=Math.min(e.clientX+12,innerWidth-270)+'px'; tip.style.top=(e.clientY+14)+'px'; });
$('#hMap').addEventListener('pointerleave',()=>{ tip.hidden=true; });
const mapRO=new ResizeObserver(()=>{ if(!$('#panel-history').hidden) drawMap(mapPts.length?mapPts:(H.results||exampleData().pts)); }); mapRO.observe($('#hMap'));

/* ---------- illustrations ---------- */
function rng(seed){ let s=seed>>>0; return ()=>{ s=(s*1664525+1013904223)>>>0; return s/4294967296; }; }
function drawStar(c, kind, seed){
  const x=c.getContext('2d'), W=c.width, H=c.height, r=rng(seed||3);
  const g=x.createLinearGradient(0,0,W,H); g.addColorStop(0,'#3d4a45'); g.addColorStop(1,'#26302d'); x.fillStyle=g; x.fillRect(0,0,W,H);
  for(let i=0;i<260;i++){ x.fillStyle=r()<0.5?'rgba(120,140,120,0.25)':'rgba(20,25,22,0.35)'; x.beginPath(); x.arc(r()*W,r()*H,1+r()*W*0.012,0,Math.PI*2); x.fill(); }
  const cx=W/2, cy=H/2+H*0.02, R=Math.min(W,H)*0.42, ri=R*0.34;
  const lens=[1,1,1,1,1]; const droop=[0,0,0,0,0];
  if(kind==='early'){ droop[1]=0.35; droop[3]=-0.25; lens[1]=0.9; }
  if(kind==='late'){ lens[2]=0.34; lens[4]=0.55; droop[0]=0.3; }
  const pts=[];
  for(let i=0;i<10;i++){
    const arm=Math.floor(i/2), outer=i%2===0;
    const a=-Math.PI/2+i*Math.PI/5+(outer?droop[arm]*0.4:0);
    const rad=outer?Math.max(ri*1.05,R*lens[arm]):ri;
    pts.push([cx+Math.cos(a)*rad, cy+Math.sin(a)*rad]);
  }
  const body = kind==='healthy' ? '#d2622a' : kind==='early' ? '#c25a2c' : '#a5583a';
  x.save(); x.shadowColor='rgba(0,0,0,0.45)'; x.shadowBlur=W*0.03; x.shadowOffsetY=W*0.01;
  x.beginPath();
  for(let i=0;i<10;i++){ const p=pts[i], q=pts[(i+1)%10]; const mx=(p[0]+q[0])/2, my=(p[1]+q[1])/2; if(i===0) x.moveTo(mx,my); else x.quadraticCurveTo(p[0],p[1],mx,my); }
  x.quadraticCurveTo(pts[0][0],pts[0][1],(pts[0][0]+pts[1][0])/2,(pts[0][1]+pts[1][1])/2);
  x.closePath(); x.fillStyle=body; x.fill(); x.restore();
  x.save(); x.clip();
  for(let i=0;i<180;i++){ const a=r()*Math.PI*2, d=r()*R; x.fillStyle='rgba(255,235,210,0.55)'; x.beginPath(); x.arc(cx+Math.cos(a)*d, cy+Math.sin(a)*d, W*0.004+r()*W*0.004, 0, Math.PI*2); x.fill(); }
  if(kind!=='healthy'){
    const n = kind==='early'?4:9;
    for(let i=0;i<n;i++){ const arm=Math.floor(r()*5), a=-Math.PI/2+arm*2*Math.PI/5+(r()-0.5)*0.25, d=ri*0.6+r()*R*0.45*lens[arm]; const sz=(kind==='early'?0.018:0.035)*W*(0.6+r()*0.8);
      x.fillStyle='rgba(245,243,236,0.95)'; x.beginPath(); x.ellipse(cx+Math.cos(a)*d, cy+Math.sin(a)*d, sz, sz*0.7, a, 0, Math.PI*2); x.fill();
      x.fillStyle='rgba(120,60,50,0.5)'; x.beginPath(); x.ellipse(cx+Math.cos(a)*d, cy+Math.sin(a)*d, sz*0.4, sz*0.28, a, 0, Math.PI*2); x.fill(); }
  }
  x.restore();
  if(kind==='late'){ const a=-Math.PI/2+4*Math.PI/5; x.fillStyle='rgba(200,170,150,0.35)'; for(let i=0;i<14;i++){ const d=R*0.5+r()*R*0.5; x.beginPath(); x.arc(cx+Math.cos(a)*d+(r()-0.5)*W*0.04, cy+Math.sin(a)*d+(r()-0.5)*W*0.04, W*0.006+r()*W*0.01,0,Math.PI*2); x.fill(); } }
}
let guideDrawn=false;
function drawGuide(){ if(guideDrawn) return; guideDrawn=true; drawStar($('#g-healthy'),'healthy',11); drawStar($('#g-early'),'early',7); drawStar($('#g-late'),'late',5); }

/* ---------- boot ---------- */
renderLog();
renderTestSample();
const t=lsGet(LS_TAB,'check'); showTab(TABS.includes(t)?t:'check');
})();
</script>
<script type="module">const h=self.claude?.hot,$=i=>document.getElementById(i),v=e=>/checkbox|radio/.test(e.type)?e.checked:e.value,was={},t={},L=new Promise(r=>addEventListener('DOMContentLoaded',r)).then(()=>document.querySelectorAll('input,textarea,select').forEach(e=>{if(/^[cr]|-o/.test(e.type)||!/[^a-z](file|select-m.*|pass(wd|words?|code|phrase|port)?|pwd|[a-z]*(secret|token)|(api|private)[\W_]*keys?|cc(n.*)?|(credit|debit)?card(n.*)?|cv[vc]|security[\W_]*(code|num.*)|ssn|iban|pin(code)?|t?otp|(account|routing)[\W_]*n(um(ber)?|o)|one-time)[^a-z]/i.test(['',e.type,e.id,e.name,e.autocomplete,e.ariaLabel,e.placeholder,e.labels?.[0]?.textContent,''].join().replace(/[A-Z]+/g,c=>' '+c)))was[e.id]=v(e)}));let n=0;for(const x of['keydown','pointerdown'])addEventListener(x,e=>e.isTrusted&&(n=0),true);addEventListener('input',e=>{t[e.target.id]=1;h?.snapshot(()=>({_:Object.keys(t).filter(i=>i in was&&$(i)).map(i=>[i,was[i],v($(i))]),n:n+1}))},true);h?.ready(async d=>{await L;if((n=d.n|0)<9)d._?.forEach(([i,a,b])=>{const e=$(i),c=e&&v(e);if(e&&was[i]===a&&c!==b)if(b===!!b)e.click();else if(e.value=b,e.value!==b)e.value=c;else for(const x of['input','change'])e.dispatchEvent(new Event(x,{bubbles:true}))})})</script>
</body>
</html>
