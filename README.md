# KelleyRL22.github.io
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>AI Overviews: What It Means for PracticeBeat Clients and Reporting</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700;800&family=JetBrains+Mono:wght@500;700&display=swap">
<style>
:root{
  --primary:#5FAF8E; --primary-dark:#3D8A6C; --secondary:#2F3B45;
  --ink:#24303A; --muted:#5E6B76; --line:#DFE6E2; --bg-alt:#F3F7F5; --tint:#EAF6F0;
  --amber:#E0A526; --amber-tint:#FDF3DC;
  --font:'Plus Jakarta Sans',-apple-system,'Segoe UI',Roboto,Helvetica,Arial,sans-serif;
  --mono:'JetBrains Mono',ui-monospace,Menlo,Consolas,monospace;
}
*{box-sizing:border-box}
body{margin:0;background:#fff;color:var(--ink);font-family:var(--font);font-size:16px;line-height:1.55;-webkit-font-smoothing:antialiased}
.wrap{max-width:900px;margin:0 auto;padding:0 clamp(18px,4vw,36px)}
.mast{background:#fff;border-bottom:3px solid var(--primary);padding:14px 0}
.mast .row{display:flex;align-items:center;justify-content:space-between;gap:12px}
.mast img{height:40px;width:auto;display:block}
.tag{font-family:var(--mono);font-size:.7rem;font-weight:700;letter-spacing:.1em;text-transform:uppercase;color:var(--primary-dark);border:1px solid var(--primary);border-radius:999px;padding:5px 11px}
.dateline{font-family:var(--mono);font-size:.78rem;font-weight:700;letter-spacing:.06em;color:var(--primary-dark);text-transform:uppercase;margin:30px 0 8px}
h1{font-size:clamp(1.9rem,1.2rem + 2.6vw,2.8rem);line-height:1.1;letter-spacing:-.025em;font-weight:800;margin:0 0 12px;max-width:22ch;color:var(--secondary)}
.dek{font-size:1.08rem;color:var(--muted);margin:0 0 22px;max-width:56ch}
h2{font-size:1.35rem;letter-spacing:-.015em;font-weight:800;margin:38px 0 14px;color:var(--secondary)}
p{margin:0}
.stats{display:grid;grid-template-columns:repeat(3,1fr);gap:12px}
@media(max-width:640px){.stats{grid-template-columns:1fr}}
.stat{background:var(--bg-alt);border-top:4px solid var(--primary);border-radius:14px;padding:16px}
.stat .n{font-family:var(--mono);font-weight:700;font-size:2.1rem;letter-spacing:-.03em;color:var(--secondary);line-height:1}
.stat .l{font-size:.85rem;color:var(--muted);margin-top:8px;line-height:1.4}
.stat .l a{color:var(--primary-dark);font-weight:600}
.card{border:1px solid var(--line);border-radius:16px;padding:18px 20px}
.bars{display:flex;flex-direction:column;gap:9px}
.brow{display:grid;grid-template-columns:58px 1fr 60px;gap:12px;align-items:center;font-size:.9rem}
.brow .p{font-weight:700}
.brow .t{background:var(--bg-alt);height:18px;border-radius:0 6px 6px 0;overflow:hidden}
.brow .b{height:100%;background:var(--primary);border-radius:0 6px 6px 0}
.brow .v{font-family:var(--mono);font-weight:700;text-align:right}
.src{font-size:.8rem;color:var(--muted);margin-top:12px}
.src a{color:var(--primary-dark);font-weight:600}
.tiles{display:grid;grid-template-columns:repeat(3,1fr);gap:12px}
@media(max-width:640px){.tiles{grid-template-columns:1fr}}
.tile{border:1px solid var(--line);border-left:5px solid var(--primary);border-radius:14px;padding:16px}
.tile b{display:block;font-size:1rem;margin-bottom:4px;color:var(--secondary)}
.tile span{font-size:.88rem;color:var(--muted)}
.pair{display:grid;grid-template-columns:1fr 1fr;gap:12px}
@media(max-width:640px){.pair{grid-template-columns:1fr}}
.pair .card svg{width:100%;height:auto;display:block}
.cap{font-size:.82rem;color:var(--muted);margin-top:8px}
.tag-ill{display:inline-block;font-family:var(--mono);font-size:.65rem;font-weight:700;letter-spacing:.08em;text-transform:uppercase;background:var(--amber-tint);color:#8A5E00;border-radius:999px;padding:2px 9px;margin-bottom:8px}
.legend{display:flex;gap:14px;font-size:.78rem;color:var(--muted);margin-bottom:6px;flex-wrap:wrap}
.legend i{display:inline-block;width:11px;height:11px;border-radius:3px;margin-right:5px;vertical-align:-1px}
.steps{counter-reset:s;display:grid;gap:10px;margin:0;padding:0;list-style:none}
.steps li{counter-increment:s;display:grid;grid-template-columns:36px 1fr;gap:12px;align-items:start;background:var(--bg-alt);border-radius:12px;padding:12px 14px}
.steps li::before{content:counter(s);font-family:var(--mono);font-weight:700;background:var(--primary);color:#fff;width:30px;height:30px;border-radius:50%;display:grid;place-items:center;font-size:.9rem}
.steps b{display:block}
.steps span{font-size:.9rem;color:var(--muted)}
.qa{display:grid;gap:10px}
.qa div{border-bottom:1px solid var(--line);padding:10px 0}
.qa b{display:block;margin-bottom:2px}
.qa span{font-size:.92rem;color:var(--muted)}
.sources{font-size:.85rem;color:var(--muted);padding-left:1.1em;margin:0}
.sources li{margin-bottom:5px}
.sources a{color:var(--primary-dark);font-weight:600;word-break:break-word}
.foot{margin:34px 0 50px;font-size:.8rem;color:var(--muted);border-top:1px solid var(--line);padding-top:14px}
</style>
</head>
<body>

<header class="mast">
  <div class="wrap row">
    <svg role="img" aria-label="PracticeBeat" viewBox="0 0 300 60" height="44" width="220"><g fill="none" stroke="#5FAF8E" stroke-width="4" stroke-linecap="round" stroke-linejoin="round"><circle cx="30" cy="30" r="25"/><polyline points="12,31 20,31 24,22 29,42 34,18 39,31 48,31"/></g><text x="66" y="42" font-family="Plus Jakarta Sans, Arial, sans-serif" font-style="italic" font-weight="800" font-size="38" fill="#5FAF8E" letter-spacing="-1">PracticeBeat</text></svg>
    <div class="tag">Internal · Client-shareable</div>
  </div>
</header>

<main class="wrap">

  <div class="dateline">Digital Client Solutions Team · December 11, 2026</div>
  <h1>AI Overviews are cutting clicks. We report on whether patients still book.</h1>
  <p class="dek">Clicks are falling in many places. Calls, forms, and bookings are what matter, so that is what our reporting leads with.</p>

  <div class="stats">
    <div class="stat"><div class="n">58%</div><div class="l">Lower CTR for top-ranking pages with an AI Overview. <a href="#s1">Ahrefs</a></div></div>
    <div class="stat"><div class="n">38%</div><div class="l">Fewer organic clicks on queries where AI Overviews appear. <a href="#s3">Field study</a></div></div>
    <div class="stat"><div class="n">8%</div><div class="l">Of visits with an AI summary included a click to a traditional result. <a href="#s4">Pew</a></div></div>
  </div>

  <h2>The drop is biggest at the top</h2>
  <div class="card">
    <div class="bars" role="img" aria-label="CTR change with an AI Overview by position: 1 minus 58.0 percent, 2 minus 50.8, 3 minus 46.4, 5 minus 32.6, 10 minus 19.4">
      <div class="brow"><span class="p">Pos 1</span><div class="t"><div class="b" style="width:100%"></div></div><span class="v">-58%</span></div>
      <div class="brow"><span class="p">Pos 2</span><div class="t"><div class="b" style="width:88%"></div></div><span class="v">-51%</span></div>
      <div class="brow"><span class="p">Pos 3</span><div class="t"><div class="b" style="width:80%"></div></div><span class="v">-46%</span></div>
      <div class="brow"><span class="p">Pos 5</span><div class="t"><div class="b" style="width:56%"></div></div><span class="v">-33%</span></div>
      <div class="brow"><span class="p">Pos 10</span><div class="t"><div class="b" style="width:33%"></div></div><span class="v">-19%</span></div>
    </div>
    <p class="src">Ahrefs, December 2025 data. A correlation, not proven cause. <a href="#s1">Source</a></p>
  </div>
  <p class="cap" style="margin-top:10px">Not every study agrees. Seer Interactive reports CTR on AI Overview queries recovering slightly in early 2026. <a href="#s2">Source</a></p>

  <h2>What we do about it</h2>
  <div class="tiles">
    <div class="tile"><b>GEO reporting</b><span>Tracks whether clients are mentioned and cited in AI answers.</span></div>
    <div class="tile"><b>Google Business Profile</b><span>Reports calls, direction requests, and website clicks for each location.</span></div>
    <div class="tile"><b>Conversion-led reports</b><span>Leads with appointments and calls. Traffic and rankings support the story.</span></div>
  </div>

  <h2>How to read the reports</h2>
  <div class="pair">
    <div class="card">
      <span class="tag-ill">Illustrative</span>
      <div class="legend"><span><i style="background:#5FAF8E"></i>Impressions</span><span><i style="background:#2F3B45"></i>Clicks</span></div>
      <svg viewBox="0 0 400 180" role="img" aria-label="Illustrative: impressions rise while clicks stay flat or fall">
        <g stroke="#DFE6E2"><line x1="20" y1="30" x2="390" y2="30"/><line x1="20" y1="100" x2="390" y2="100"/><line x1="20" y1="160" x2="390" y2="160"/></g>
        <polyline fill="none" stroke="#5FAF8E" stroke-width="3" points="40,100 110,80 180,72 250,55 320,40 380,28"/>
        <polyline fill="none" stroke="#2F3B45" stroke-width="3" points="40,100 110,98 180,101 250,106 320,112 380,116"/>
      </svg>
      <p class="cap"><b>Watch for:</b> impressions up, clicks flat, position steady. Often a results-page change, not a ranking loss.</p>
    </div>
    <div class="card">
      <span class="tag-ill">Illustrative</span>
      <div class="legend"><span><i style="background:#2F3B45"></i>Before</span><span><i style="background:#5FAF8E"></i>After</span></div>
      <svg viewBox="0 0 400 180" role="img" aria-label="Illustrative: organic sessions drop while key events hold steady">
        <line x1="20" y1="160" x2="390" y2="160" stroke="#C9D1CD" stroke-width="2"/>
        <rect x="40" y="30" width="54" height="130" fill="#2F3B45" rx="4"/>
        <rect x="104" y="56" width="54" height="104" fill="#5FAF8E" rx="4"/>
        <rect x="222" y="30" width="54" height="130" fill="#2F3B45" rx="4"/>
        <rect x="286" y="34" width="54" height="126" fill="#5FAF8E" rx="4"/>
        <g font-family="JetBrains Mono, monospace" font-size="11" fill="#5E6B76" text-anchor="middle"><text x="67" y="176">Sessions</text><text x="249" y="176">Key events</text></g>
      </svg>
      <p class="cap"><b>Watch for:</b> sessions down, key events steady. Patients are still acting. If key events fall, dig in.</p>
    </div>
  </div>

  <h2>Are we still getting appointments?</h2>
  <ol class="steps">
    <li><div><b>GA4 key events</b><span>Form fills, click-to-call, and booking actions.</span></div></li>
    <li><div><b>Google Business Profile</b><span>Calls and direction requests for each location.</span></div></li>
    <li><div><b>Practice data</b><span>Booked appointments, where the client shares them.</span></div></li>
  </ol>

  <h2>Client talking points</h2>
  <div class="qa">
    <div><b>Is our work the cause of lower traffic?</b><span>Check position first. If position holds and clicks fall, that matches AI Overviews. Then check conversions.</span></div>
    <div><b>Are we losing patients?</b><span>Look at key events and GBP calls first. Clicks are one signal, not the outcome.</span></div>
    <div><b>Should we stop investing in SEO?</b><span>No. AI summaries cut clicks, but rankings and AI visibility still shape what patients see.</span></div>
    <div><b>Does this hit our local pages?</b><span>The largest study measured informational queries. We are checking our clients' local queries account by account.</span></div>
  </div>

  <h2>Sources</h2>
  <ol class="sources">
    <li id="s1"><a href="https://ahrefs.com/blog/ai-overviews-reduce-clicks-update">Ahrefs: AI Overviews Reduce Clicks by 58%</a></li>
    <li id="s2"><a href="https://seerinteractive.com/insights/aio-impact-on-google-ctr-2026-update">Seer Interactive: AIO Impact on Google CTR, 2026 Update</a></li>
    <li id="s3"><a href="https://www.searchenginejournal.com/ai-overviews-cut-organic-clicks-38-field-study-finds/573145/">Search Engine Journal: AI Overviews Cut Organic Clicks 38%</a></li>
    <li id="s4"><a href="https://www.pewresearch.org/short-reads/2025/07/22/google-users-are-less-likely-to-click-on-links-when-an-ai-summary-appears-in-the-results/">Pew Research Center: Google users and AI summaries (July 2025)</a></li>
  </ol>

  <div class="foot">Digital Client Solutions Team, PracticeBeat. Draft. Third-party figures as published. Charts marked illustrative are examples, not client results.</div>

</main>
</body>
</html>
