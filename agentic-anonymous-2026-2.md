<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Agentic Anonymous 2026 #2</title>
<style>
  :root {
    --bg: #0b0d12;
    --panel: #12151c;
    --text: #e8eaf0;
    --muted: #9aa1b2;
    --accent: #7c9eff;
    --border: #232733;
  }
  * { box-sizing: border-box; }
  body {
    margin: 0;
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Helvetica, Arial, sans-serif;
    background: transparent;
    color: var(--text);
    line-height: 1.6;
  }
  .wrap {
    max-width: 720px;
    margin: 0 auto;
    padding: 3rem 1.5rem 5rem;
    text-shadow: 0 1px 8px rgba(11, 13, 18, 0.9);
  }
  h1 {
    font-size: 2.4rem;
    margin: 0.4rem 0 0.2rem;
  }
  .tagline {
    color: var(--muted);
    font-size: 1.1rem;
    margin: 0 0 2rem;
  }
  .meta {
    display: flex;
    flex-wrap: wrap;
    gap: 0.75rem;
    margin-bottom: 2.5rem;
  }
  .meta span {
    background: rgba(18, 21, 28, 0.82);
    backdrop-filter: blur(6px);
    border: 1px solid var(--border);
    border-radius: 999px;
    padding: 0.4rem 0.9rem;
    font-size: 0.9rem;
    color: var(--text);
  }
  .meta .tentative {
    color: var(--muted);
    font-style: italic;
  }
  section {
    margin-bottom: 2.5rem;
  }
  h2 {
    font-size: 1.3rem;
    margin-bottom: 0.75rem;
    border-bottom: 1px solid var(--border);
    padding-bottom: 0.4rem;
  }
  ul {
    padding-left: 1.2rem;
  }
  li {
    margin-bottom: 0.5rem;
  }
  .card {
    background: rgba(18, 21, 28, 0.82);
    backdrop-filter: blur(6px);
    border: 1px solid var(--border);
    border-radius: 12px;
    padding: 1.25rem 1.5rem;
  }
  .card + .card {
    margin-top: 1rem;
  }
  .card h3 {
    margin: 0 0 0.4rem;
    font-size: 1.05rem;
  }
  .card p {
    margin: 0;
    color: var(--muted);
  }
  .card details {
    margin-top: 0.6rem;
  }
  .card details summary {
    cursor: pointer;
    color: var(--accent);
    font-size: 0.9rem;
    list-style: none;
  }
  .card details summary::-webkit-details-marker { display: none; }
  .card details summary::before {
    content: "\25B8\00a0";
    display: inline-block;
    transition: transform 0.15s ease;
  }
  .card details[open] summary::before {
    content: "\25BE\00a0";
  }
  .card details p {
    margin-top: 0.6rem;
  }
  .card details p + p {
    margin-top: 0.6rem;
  }
  .card:target {
    border-color: var(--accent);
  }
  .cta {
    background: rgba(18, 21, 28, 0.82);
    backdrop-filter: blur(6px);
    border: 1px solid var(--border);
    border-radius: 12px;
    padding: 1.5rem;
    text-align: center;
  }
  .cta a {
    color: var(--accent);
    font-weight: 600;
    font-size: 1.1rem;
    text-decoration: none;
  }
  .cta a:hover {
    text-decoration: underline;
  }
  #addiction-bg {
    position: fixed;
    inset: 0;
    width: 100%;
    height: 100%;
    z-index: -1;
    display: block;
  }
</style>
</head>
<body>
<canvas id="addiction-bg"></canvas>
<script>
/* The spiral into the agentic loop — a psychedelic craving vortex.
   It accelerates, pulses with craving, and periodically whispers
   "one more prompt…". Yes, you have a problem. */
(function () {
  var canvas = document.getElementById('addiction-bg');
  var gl = canvas.getContext('webgl');
  if (!gl) { canvas.remove(); return; }

  var VERT = 'attribute vec2 p; void main(){ gl_Position = vec4(p, 0., 1.); }';

  var FRAG = [
    'precision highp float;',
    'uniform float u_time;',
    'uniform vec2 u_res;',
    '',
    'vec3 pal(float t) {',
    '  return 0.5 + 0.5 * cos(6.28318 * (t + vec3(0.0, 0.33, 0.67)));',
    '}',
    '',
    'void main() {',
    '  vec2 uv = (gl_FragCoord.xy - 0.5 * u_res) / u_res.y;',
    '  float t = u_time;',
    '  float r = length(uv);',
    '  float a = atan(uv.y, uv.x);',
    '',
    '  // craving pulse: a heartbeat that never settles',
    '  float craving = 1.0 + 0.25 * sin(t * 2.1);',
    '',
    '  // spiraling tunnel — the deeper you stare, the deeper you prompt',
    '  float spiral = sin(a * 5.0 + r * 26.0 - t * 2.8 * craving);',
    '  float tunnel  = 0.5 + 0.5 * sin(10.0 * log(r + 0.06) - t * 1.6);',
    '',
    '  // code-rain filaments dripping down the funnel',
    '  float drip = smoothstep(0.75, 1.0, sin(uv.x * 60.0 + sin(uv.y * 8.0 + t) * 2.0 + t * 3.0));',
    '',
    '  float m = 0.5 + 0.5 * spiral;',
    '  m *= 0.55 + 0.45 * tunnel;',
    '',
    '  vec3 col = pal(m * 0.9 + r * 1.4 - t * 0.12);',
    '  col = mix(vec3(0.043, 0.051, 0.070), col, m * 0.75);',
    '  col += pal(t * 0.23 + uv.x) * drip * 0.35 * m;',
    '',
    '  // the loop pulls you to the center',
    '  col += pal(-t * 0.31) * 0.45 * pow(1.0 - smoothstep(0.0, 0.42, r), 3.0);',
    '',
    '  // vignette — there is no escape',
    '  col *= smoothstep(1.35, 0.35, r);',
    '',
    '  gl_FragColor = vec4(col, 1.0);',
    '}'
  ].join('\n');

  function shader(type, src) {
    var s = gl.createShader(type);
    gl.shaderSource(s, src);
    gl.compileShader(s);
    if (!gl.getShaderParameter(s, gl.COMPILE_STATUS)) {
      console.error(gl.getShaderInfoLog(s));
      return null;
    }
    return s;
  }

  var vs = shader(gl.VERTEX_SHADER, VERT);
  var fs = shader(gl.FRAGMENT_SHADER, FRAG);
  if (!vs || !fs) { canvas.remove(); return; }

  var prog = gl.createProgram();
  gl.attachShader(prog, vs);
  gl.attachShader(prog, fs);
  gl.linkProgram(prog);
  if (!gl.getProgramParameter(prog, gl.LINK_STATUS)) {
    console.error(gl.getProgramInfoLog(prog));
    canvas.remove();
    return;
  }
  gl.useProgram(prog);

  var buf = gl.createBuffer();
  gl.bindBuffer(gl.ARRAY_BUFFER, buf);
  gl.bufferData(gl.ARRAY_BUFFER, new Float32Array([-1,-1, 3,-1, -1,3]), gl.STATIC_DRAW);
  var loc = gl.getAttribLocation(prog, 'p');
  gl.enableVertexAttribArray(loc);
  gl.vertexAttribPointer(loc, 2, gl.FLOAT, false, 0, 0);

  var uTime = gl.getUniformLocation(prog, 'u_time');
  var uRes = gl.getUniformLocation(prog, 'u_res');

  function resize() {
    var dpr = Math.min(window.devicePixelRatio || 1, 2);
    canvas.width = window.innerWidth * dpr;
    canvas.height = window.innerHeight * dpr;
    gl.viewport(0, 0, canvas.width, canvas.height);
  }
  window.addEventListener('resize', resize);
  resize();

  var start = performance.now();
  function frame(now) {
    gl.uniform1f(uTime, (now - start) / 1000);
    gl.uniform2f(uRes, canvas.width, canvas.height);
    gl.drawArrays(gl.TRIANGLES, 0, 3);
    requestAnimationFrame(frame);
  }
  requestAnimationFrame(frame);

  // the whisper of addiction
  var whisper = document.createElement('div');
  whisper.textContent = 'one more prompt\u2026';
  whisper.style.cssText = [
    'position:fixed', 'left:50%', 'top:78%', 'transform:translateX(-50%)',
    'color:#b48cff', 'font-family:monospace', 'font-size:1.3rem',
    'letter-spacing:0.25em', 'opacity:0', 'pointer-events:none',
    'text-shadow:0 0 12px #7c9eff', 'transition:opacity 2.5s ease',
    'z-index:10'
  ].join(';');
  document.body.appendChild(whisper);
  (function cycle() {
    whisper.style.opacity = '0.85';
    setTimeout(function () { whisper.style.opacity = '0'; }, 4500);
    setTimeout(cycle, 12000);
  })();
})();
</script>
<div class="wrap">
  <h1>Agentic Anonymous</h1>
  <p class="tagline">A meetup for people addicted to coding agents.</p>

  <div class="meta">
    <span class="tentative">Dec 15, 2026 </span>
    <span>17:00 &ndash; 19:00</span>
    <span><a href="" style="color: white;">KTH Royal Institute of Technology, Room TBD</a></span>
    <span><a href="https://luma.com/s0b04bwk" style="color: white;">Luma</a> <a href="https://www.meetup.com/kth-software-research-meetup/events/317649010/?utm_medium=referral&utm_campaign=share-btn_savedevents_share_modal&utm_source=link&utm_version=v2&member_id=370208672" style="color: white;">Meetup</a></span>
  </div>

  <section>
    <h2>What this is</h2>
    <p>
      We're gathering people who can't stop running coding agents &mdash; whether
      that means building your own agent framework, running Claude Code /
      Codex / Cursor / whatever all day, or just generally living inside
      an agentic loop. Come talk shop, compare setups, and admit you have
      a problem.

      The event is open to everybody.
    </p>
  </section>

  <section>
    <h2>Call for talks</h2>
    <p>We're looking for two kinds of talks:</p>
    <div class="card">
      <h3>Technical</h3>
      <p>
        Home&#8209;grown coding agent frameworks, the agents you're
        operating day to day, tooling, workflows, war stories.
      </p>
    </div>
    <div class="card">
      <h3>Psychological</h3>
      <p>
        Your addiction. How agents changed the way you think and work.
        We'll also touch on AI psychosis.
      </p>
    </div>
  </section>

  <section>
    <h2>Program</h2>
    <div class="card">
      <h3>17h: Welcome & Intro</h3>
    </div>
    <p>TBD. Reach out to sofbob@kth.se if interested :D </p>
    <p>18h50: mingle.</p>
  </section>

  <script>
  /* Shareable abstracts: #<talk-id> opens the abstract and scrolls to it;
     toggling an abstract updates the URL so it can be copied and shared. */
  (function () {
    function openFromHash() {
      var id = location.hash.slice(1);
      if (!id) return;
      var card = document.getElementById(id);
      if (!card) return;
      var d = card.querySelector('details');
      if (d) d.open = true;
      card.scrollIntoView({ block: 'center' });
    }
    window.addEventListener('hashchange', openFromHash);
    openFromHash();

    document.querySelectorAll('.card[id] > details').forEach(function (d) {
      d.addEventListener('toggle', function () {
        var id = d.parentNode.id;
        if (d.open) {
          history.replaceState(null, '', '#' + id);
        } else if (location.hash === '#' + id) {
          history.replaceState(null, '', location.pathname + location.search);
        }
      });
    });
  })();
  </script>

  <div class="cta">
    <p style="margin: 1rem 0 0;"><a href="https://github.com/ASSERT-KTH/events/edit/main/agentic-anonymous-2026.html">Modify this page</a></p>
  </div>
</div>
</body>
</html>
