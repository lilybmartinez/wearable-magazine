<script>
  import { onMount } from 'svelte';
  import { browser } from '$app/environment';
  import FittingRoom from '$lib/FittingRoom.svelte';

  let currentMood = $state('Minimal');
  const moods = ['Minimal', 'Bold', 'Dreamy', 'Power'];
  let scrollY = $state(0);
  let scrollVelocity = $state(0);
  let lastScrollY = 0;
  let scrollMode = $state('calm');
  let heroOpacity = $state(1);
  let cameraAllowed = $state(false);

  function setMood(mood) {
    currentMood = mood;
  }

  onMount(() => {
    // Scroll velocity tracker
    window.addEventListener('scroll', () => {
      scrollY = window.scrollY;
      scrollVelocity = Math.abs(scrollY - lastScrollY);
      lastScrollY = scrollY;
      scrollMode = scrollVelocity > 8 ? 'fast' : 'calm';
      heroOpacity = Math.max(0, 1 - scrollY / 400);
    });

    // Mood audio system
    if (browser) {
      let currentAudio = null;
      let audioUnlocked = false;

      function playMoodAudio(mood) {
        if (!audioUnlocked) return;
        if (currentAudio) {
          currentAudio.pause();
          currentAudio.currentTime = 0;
        }
        const tracks = {
          'Minimal': '/audio-minimal.mp3',
          'Bold': '/audio-bold.mp3',
          'Dreamy': '/audio-dreamy.mp3',
          'Power': '/audio-power.mp3'
        };
        const track = tracks[mood];
        if (track) {
          currentAudio = new Audio(track);
          currentAudio.loop = true;
          currentAudio.volume = 0.4;
          currentAudio.play();
        }
      }

      document.addEventListener('click', () => {
        if (!audioUnlocked) {
          audioUnlocked = true;
          playMoodAudio(currentMood);
        }
      }, { once: true });

      let lastMood = currentMood;
      setInterval(() => {
        if (currentMood !== lastMood) {
          lastMood = currentMood;
          playMoodAudio(currentMood);
        }
      }, 200);
    }
  });
</script>

<svelte:head>
  <title>Wearable — Wear the Moment</title>
</svelte:head>

<main
  class:fast={scrollMode === 'fast'} 
  class:calm={scrollMode === 'calm'}
  data-mood={currentMood}
>
  <nav>
    <div class="nav-links">
      <span>Editorial</span>
      <span>Campaigns</span>
      <span>Looks</span>
      <span>Mood</span>
    </div>
    <div class="issue">Issue 02 — Spring</div>
  </nav>

  <section class="hero" style="opacity: {heroOpacity};">
    <div class="masthead">
      <span class="wear">Wear</span><span class="able">able.</span>
    </div>
    <div class="tagrow">
      <span class="tag">Wear the moment</span>
      <div class="divider"></div>
      <span class="scroll-hint">Scroll to enter ↓</span>
    </div>
  </section>

  <div class="meta-strip">
    <div class="meta-cell">
      <div class="meta-label">This issue</div>
      <div class="meta-val">The Carolyn<br/>Bessette Effect</div>
    </div>
    <div class="meta-cell">
      <div class="meta-label">Gesture mode</div>
      <div class="meta-val">Active — move<br/>to shift mood</div>
    </div>
    <div class="meta-cell">
      <div class="meta-label">Current mood</div>
      <div class="meta-val">{currentMood}</div>
    </div>
  </div>

  <div class="live-bar">
  <div class="live-dot"></div>
  <span>MediaPipe face mesh</span>
  <em>Active in The Fitting Room below ↓</em>
</div>

  <div class="hci-overlay" class:visible={scrollVelocity > 3 || cameraAllowed}>
    <div class="hci-panel">
      <div class="hci-row">
        <div class="hci-label">Scroll velocity</div>
        <div class="hci-bar-wrap">
          <div class="hci-bar-fill" style="width: {Math.min(scrollVelocity * 4, 100)}%"></div>
        </div>
        <div class="hci-val">{Math.round(scrollVelocity)}px</div>
      </div>
      <div class="hci-row">
        <div class="hci-label">Scroll mode</div>
        <div class="hci-mode" class:fast-mode={scrollMode === 'fast'}>
          {scrollMode === 'fast' ? 'FAST — layout compressing' : 'CALM — layout expanding'}
        </div>
      </div>
      <div class="hci-row">
        <div class="hci-label">Face mesh</div>
        <div class="hci-mode" style="color: #1D9E75;">
            Active — scroll down to The Fitting Room
        </div>
    </div>
      <div class="hci-row">
        <div class="hci-label">Current mood</div>
        <div class="hci-mood-pills">
          {#each moods as mood}
            <div class="hci-pill" class:hci-active={currentMood === mood}>{mood}</div>
          {/each}
        </div>
      </div>
      <div class="hci-row">
        <div class="hci-label">Audio</div>
        <div class="hci-mode">Ambient tone — synced to scroll</div>
      </div>
    </div>
  </div>

  <section class="editorial">
    <div class="editorial-header">
      <div class="ed-kicker">Editorial — Issue 02</div>
      <div class="ed-title">The Carolyn<br/>Bessette Effect</div>
      <div class="ed-sub">On precision, restraint, and the art of saying everything with nothing.</div>
    </div>

    <div class="ed-photo-strip">
      <img src="/Carolyn.avif" alt="Carolyn Bessette-Kennedy editorial looks" class="ed-main-photo"/>
    </div>

    <div class="ed-body-wrap">
      <div class="ed-body-col">
        <p>Carolyn Bessette-Kennedy remains the blueprint for effortless style, defined not by excess, but by precision. Her wardrobe was built on clean lines, neutral tones, and impeccable tailoring, pulling from designers like Calvin Klein, Prada, and Yohji Yamamoto while pairing them with everyday staples like Levi's and simple headbands.</p>
        <p>She understood something that most people still struggle to articulate: that restraint is its own form of power. Every outfit was considered. Nothing was accidental. The effect was not minimalism for minimalism's sake... it was an expression of complete self-possession.</p>
      </div>
      <div class="ed-body-col">
        <p>What made her style so enduring was its refusal to chase trends. She wore what suited her, what communicated exactly who she was, and that clarity resonated in a way that louder fashion rarely does. Decades later, her looks still feel current because they were never really about the moment. They were about the person.</p>
        <p>Today, her influence runs through every "quiet luxury" mood board, every monochrome editorial, every designer who chooses a perfect seam over a statement embellishment. She didn't just dress well. She set a standard.</p>
      </div>
    </div>
  </section>

  <FittingRoom />
  <section class="cbk-edit">
  <div class="cbk-intro">
    <div>
      <div class="cbk-kicker">The CBK Edit — Accessories</div>
      <div class="cbk-title">Two pieces.<br/>An entire era.</div>
      <div class="cbk-sub">The shades and the headband. Together they defined what it meant to dress with intention — not for attention, but for yourself.</div>
    </div>
    <div class="cbk-pull">"She never tried to be noticed. That was precisely why everyone noticed her."</div>
  </div>

  <div class="cbk-items">
    <div class="cbk-item">
      <div class="cbk-item-num">No. 01 — The Shades</div>
      <img src="/cbk-shades.webp" alt="Carolyn Bessette-Kennedy wearing oval sunglasses" class="cbk-item-photo"/>
      <div class="cbk-item-name">The oval sunglasses</div>
      <div class="cbk-item-body">CBK wore small oval sunglasses as a way to move through the world with a private interior life intact. In an era obsessed with celebrity exposure, she used them to say: this much, and no more. Today they remain one of the most copied silhouettes in fashion, with the oval sunglasses trend resurging as CBK's rapid rise as a fashion icon continues. </div>
      <div class="cbk-why">
        <div class="cbk-why-label">Why this matters in media</div>
        <div class="cbk-why-text">The sunglasses became a visual shorthand for a new kind of celebrity, one who controlled their own narrative. In today's attention economy, that restraint reads as radical. Oval sunglasses continue to dominate in 2025, offering a refreshing take on 90s fashion with their soft curves and understated charm. </div>
      </div>
      <div class="cbk-links-label">Shop the look</div>
      <div class="cbk-links">
        <a href="https://mmemink.com/products/mme-cbk-sunglasses-tortoise" target="_blank" class="cbk-link">
          <span class="cbk-link-name">MME. CBK Sunglasses</span>
          <span class="cbk-link-detail">Directly inspired by CBK — mmemink.com →</span>
        </a>
        <a href="https://www.coveteur.com/carolyn-bessette-kennedy-sunglasses" target="_blank" class="cbk-link">
          <span class="cbk-link-name">Coveteur CBK Edit</span>
          <span class="cbk-link-detail">Full oval sunglasses roundup →</span>
        </a>
        <a href="https://www.warbyparker.com" target="_blank" class="cbk-link">
          <span class="cbk-link-name">Warby Parker oval frames</span>
          <span class="cbk-link-detail">From $95 — warbyparker.com →</span>
        </a>
      </div>
    </div>

    <div class="cbk-item">
      <div class="cbk-item-num">No. 02 — The Headband</div>
      <img src="/cbk-headband.avif" alt="Carolyn Bessette-Kennedy wearing tortoiseshell headband" class="cbk-item-photo"/>
      <div class="cbk-item-name">The tortoiseshell headband</div>
      <div class="cbk-item-body">Worn to pull hair back with zero fuss and maximum effect. CBK was a frequent shopper at C.O. Bigelow in Greenwich Village, which carries her favorite wide tortoiseshell headbands from Charles Wahba, a detail that sent New York's "it girls" racing to the store after the Love Story show debuted.</div>
      <div class="cbk-why">
        <div class="cbk-why-label">Why this matters in media</div>
        <div class="cbk-why-text">The headband reappears every few years in fashion media because it resists trend cycles. It adds structure without overpowering the face, the warm brown tones soften an all black outfit, it feels vintage but not costume, and it works in every season.  It is an object with no ambition, which is exactly what makes it aspirational.</div>
      </div>
      <div class="cbk-links-label">Shop the look</div>
      <div class="cbk-links">
        <a href="https://www.etsy.com/listing/1440596959/the-carolyn-headband-original-carolyn" target="_blank" class="cbk-link">
          <span class="cbk-link-name">The Carolyn Headband</span>
          <span class="cbk-link-detail">Handcrafted in France, exact CBK silhouette — Etsy →</span>
        </a>
        <a href="https://www.evitaperoni-store.com/products/cbk-style-chaelotte-wide-headbands" target="_blank" class="cbk-link">
          <span class="cbk-link-name">Evita Peroni CBK Style</span>
          <span class="cbk-link-detail">From $38 — evitaperoni-store.com →</span>
        </a>
        <a href="https://heirloomedblog.com/cbk-inspired-tortoise-headband/" target="_blank" class="cbk-link">
          <span class="cbk-link-name">The full CBK headband guide</span>
          <span class="cbk-link-detail">Best tortoise picks right now →</span>
        </a>
      </div>
    </div>
  </div>

  <div class="cbk-quote">
    <div class="cbk-quote-text">"The most powerful thing in fashion is knowing what to leave out."</div>
    <div class="cbk-quote-attr">— Wearable editorial, Issue 02</div>
  </div>
</section>
  <div class="more-coming">
    <div class="more-inner">
      <div class="more-label">Next in this issue</div>
      <div class="more-title">More campaigns coming soon.</div>
      <div class="more-sub">Alo Yoga · Lululemon · Zara x Ludovic de Saint Sernin</div>
    </div>
  </div>

  <div class="mood-strip">
    <span class="mood-label">Mood</span>
    {#each moods as mood}
      <!-- svelte-ignore event_directive_deprecated -->
      <button
        class="mood-btn"
        class:active={currentMood === mood}
        on:click={() => setMood(mood)}
      >{mood}</button>
    {/each}
  </div>

  <div class="sound-bar">
    <div class="bars">
      <div class="bar"></div>
      <div class="bar"></div>
      <div class="bar"></div>
      <div class="bar"></div>
      <div class="bar"></div>
    </div>
    <span>Ambient audio</span>
    <em>— editorial score, synced to scroll</em>
  </div>
</main>
<style>
  main 
  
  { background: var(--cream); min-height: 100vh; transition: background 0.6s ease, color 0.6s ease;
  }

  nav { display: flex; align-items: center; justify-content: space-between; padding: 20px 48px; }
  .nav-links { display: flex; gap: 32px; }
  .nav-links span { font-size: 10px; letter-spacing: 0.22em; text-transform: uppercase; color: var(--muted); cursor: pointer; transition: color 0.2s; }
  .nav-links span:hover { color: var(--ink); }
  .issue { font-size: 10px; letter-spacing: 0.16em; color: var(--faint); text-transform: uppercase; }

  .hero { padding: 20px 48px 40px; transition: opacity 0.1s ease; }
  .masthead { display: flex; flex-direction: row; align-items: baseline; }
  .wear { font-family: var(--font-display); font-size: clamp(60px, 11vw, 140px); font-weight: 200; font-style: italic; line-height: 1; letter-spacing: -0.02em; color: var(--ink); }
  .able { font-family: var(--font-display); font-size: clamp(60px, 11vw, 140px); font-weight: 200; font-style: normal; line-height: 1; letter-spacing: -0.02em; color: transparent; -webkit-text-stroke: 1.5px var(--ink); }
  .tagrow { display: flex; align-items: center; margin-top: 28px; }
  .tag { font-size: 10px; letter-spacing: 0.22em; text-transform: uppercase; color: var(--muted); }
  .divider { flex: 1; height: 0.5px; background: var(--border); margin: 0 24px; }
  .scroll-hint { font-size: 10px; letter-spacing: 0.16em; text-transform: uppercase; color: var(--faint); }

  .meta-strip { display: grid; grid-template-columns: 1fr 1fr 1fr; border-top: 0.5px solid var(--border); border-bottom: 0.5px solid var(--border); }
  .meta-cell { padding: 18px 28px; border-right: 0.5px solid var(--border); }
  .meta-cell:last-child { border-right: none; }
  .meta-label { font-size: 9px; letter-spacing: 0.2em; text-transform: uppercase; color: var(--faint); margin-bottom: 6px; }
  .meta-val { font-family: var(--font-display); font-size: 17px; font-weight: 300; line-height: 1.3; }

  .live-bar { display: flex; align-items: center; gap: 12px; padding: 10px 28px; background: var(--ink); }
  .live-dot { width: 5px; height: 5px; border-radius: 50%; background: #1D9E75; animation: pulse 2s ease-in-out infinite; }
  @keyframes pulse { 0%,100%{opacity:1} 50%{opacity:0.2} }
  .live-bar span { font-size: 10px; letter-spacing: 0.18em; text-transform: uppercase; color: #378ADD; }
  .live-bar em { font-size: 10px; color: #5F5E5A; font-style: normal; margin-left: auto; letter-spacing: 0.08em; }

  .editorial { padding: 72px 48px; }
  .editorial-header { margin-bottom: 48px; max-width: 600px; }
  .ed-kicker { font-size: 9px; letter-spacing: 0.22em; text-transform: uppercase; color: var(--faint); margin-bottom: 16px; }
  .ed-title { font-family: var(--font-display); font-size: clamp(42px, 6vw, 80px); font-weight: 200; font-style: italic; line-height: 1.05; color: var(--ink); margin-bottom: 20px; }
  .ed-sub { font-size: 13px; color: var(--muted); letter-spacing: 0.06em; line-height: 1.7; font-style: italic; font-family: var(--font-display); }

  .ed-photo-strip { width: 100%; margin-bottom: 52px; }
  .ed-main-photo { width: 100%; height: 520px; object-fit: cover; object-position: top; border-radius: 4px; display: block; }

  .ed-body-wrap { display: grid; grid-template-columns: 1fr 1fr; gap: 48px; }
  .ed-body-col p { font-size: 13px; color: var(--muted); line-height: 1.9; margin-bottom: 20px; letter-spacing: 0.02em; }

  .more-coming { padding: 60px 48px; background: var(--cream-dark); border-top: 0.5px solid var(--border); }
  .more-label { font-size: 9px; letter-spacing: 0.22em; text-transform: uppercase; color: var(--faint); margin-bottom: 12px; }
  .more-title { font-family: var(--font-display); font-size: 36px; font-weight: 300; font-style: italic; color: var(--ink); margin-bottom: 10px; }
  .more-sub { font-size: 11px; letter-spacing: 0.12em; color: var(--muted); text-transform: uppercase; }

  .mood-strip { display: flex; align-items: center; gap: 12px; padding: 14px 28px; background: var(--ink); }
  .mood-label { font-size: 9px; letter-spacing: 0.2em; text-transform: uppercase; color: #5F5E5A; }
  .mood-btn { padding: 5px 18px; border-radius: 20px; border: 0.5px solid #444441; background: transparent; font-size: 10px; letter-spacing: 0.12em; color: #888780; cursor: pointer; font-family: var(--font-body); text-transform: uppercase; transition: all 0.2s; }
  .mood-btn:hover, .mood-btn.active { background: var(--cream); color: var(--ink); border-color: var(--cream); }

  .sound-bar { display: flex; align-items: center; gap: 12px; padding: 12px 28px; border-top: 0.5px solid var(--border); }
  .bars { display: flex; align-items: flex-end; gap: 3px; height: 14px; }
  .bar { width: 2px; border-radius: 1px; background: var(--faint); }
  .bar:nth-child(1){height:5px;animation:ba 1.1s ease-in-out infinite}
  .bar:nth-child(2){height:11px;animation:ba 0.8s ease-in-out infinite 0.1s}
  .bar:nth-child(3){height:7px;animation:ba 1.3s ease-in-out infinite 0.2s}
  .bar:nth-child(4){height:13px;animation:ba 0.9s ease-in-out infinite 0.05s}
  .bar:nth-child(5){height:4px;animation:ba 1.2s ease-in-out infinite 0.15s}
  @keyframes ba{0%,100%{transform:scaleY(0.4)}50%{transform:scaleY(1)}}
  .sound-bar span { font-size: 10px; letter-spacing: 0.14em; text-transform: uppercase; color: var(--faint); }
  .sound-bar em { font-size: 12px; color: var(--muted); font-family: var(--font-display); font-style: italic; }
  .hci-overlay {
    position: fixed;
    bottom: 24px;
    right: 24px;
    z-index: 9999;
    opacity: 1;
    pointer-events: none;
  }
  .hci-panel {
    background: rgba(26, 26, 24, 0.95);
    border: 0.5px solid #444441;
    border-radius: 8px;
    padding: 16px 20px;
    min-width: 280px;
  }
  .hci-row {
    display: flex;
    align-items: center;
    gap: 10px;
    margin-bottom: 10px;
    font-size: 10px;
  }
  .hci-row:last-child { margin-bottom: 0; }
  .hci-label {
    font-size: 9px;
    letter-spacing: 0.16em;
    text-transform: uppercase;
    color: #5F5E5A;
    min-width: 90px;
  }
  .hci-bar-wrap {
    flex: 1;
    height: 2px;
    background: #2C2C2A;
    border-radius: 1px;
    overflow: hidden;
  }
  .hci-bar-fill {
    height: 100%;
    background: #1D9E75;
    border-radius: 1px;
    transition: width 0.1s ease;
  }
  .hci-val {
    font-size: 9px;
    color: #1D9E75;
    min-width: 32px;
    text-align: right;
    font-family: monospace;
  }
  .hci-mode {
    font-size: 9px;
    letter-spacing: 0.1em;
    color: #5F5E5A;
    text-transform: uppercase;
  }
  .hci-mode.fast-mode { color: #EF9F27; }
  .hci-mood-pills { display: flex; gap: 6px; }
  .hci-pill {
    font-size: 8px;
    letter-spacing: 0.14em;
    text-transform: uppercase;
    color: #444441;
    border: 0.5px solid #444441;
    padding: 2px 8px;
    border-radius: 10px;
    transition: all 0.3s ease;
  }
  .hci-pill.hci-active {
    color: var(--cream);
    border-color: var(--cream);
    background: #2C2C2A;
  }
  .cbk-edit { background: #F7F5F0; border-top: 0.5px solid #e8e6e0; }

  .cbk-intro {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 48px;
    padding: 72px 48px 52px;
    border-bottom: 0.5px solid #e8e6e0;
    align-items: end;
  }

  .cbk-kicker { font-size: 9px; letter-spacing: 0.22em; text-transform: uppercase; color: #B4B2A9; margin-bottom: 14px; }
  .cbk-title { font-family: var(--font-display); font-size: clamp(36px, 5vw, 56px); font-weight: 200; font-style: italic; line-height: 1.05; color: #1a1a18; margin-bottom: 16px; }
  .cbk-sub { font-size: 14px; color: #888780; line-height: 1.9; font-family: var(--font-display); font-style: italic; }
  .cbk-pull { font-family: var(--font-display); font-size: 22px; font-weight: 200; font-style: italic; color: #1a1a18; line-height: 1.6; border-left: 0.5px solid #1a1a18; padding-left: 24px; }

  .cbk-items { display: grid; grid-template-columns: 1fr 1fr; gap: 1px; background: #e8e6e0; }
  .cbk-item { background: #F7F5F0; padding: 56px 48px; }
  .cbk-item-num { font-size: 9px; letter-spacing: 0.2em; text-transform: uppercase; color: #B4B2A9; margin-bottom: 20px; }
  .cbk-item-photo { width: 100%; height: 480px; object-fit: cover; object-position: top; border-radius: 4px; margin-bottom: 32px; display: block;}
  .cbk-item-name { font-family: var(--font-display); font-size: 36px; font-weight: 200; font-style: italic; color: #1a1a18; margin-bottom: 16px; }
  .cbk-item-body { font-size: 14px; color: #5F5E5A; line-height: 2; margin-bottom: 28px; }

  .cbk-why { background: #1a1a18; border-radius: 4px; padding: 16px 18px; margin-bottom: 24px; }
  .cbk-why-label { font-size: 10px; letter-spacing: 0.18em; text-transform: uppercase; color: #5F5E5A; margin-bottom: 10px; }
  .cbk-why-text { font-size: 12px; color: #888780; line-height: 1.9; }

  .cbk-links-label { font-size: 9px; letter-spacing: 0.2em; text-transform: uppercase; color: #B4B2A9; margin-bottom: 10px; }
  .cbk-links { display: flex; flex-direction: column; gap: 6px; }
  .cbk-link {
    display: flex; align-items: center; justify-content: space-between;
    padding: 12px 16px; border: 0.5px solid #e8e6e0; border-radius: 3px;
    cursor: pointer; transition: all 0.2s; background: #fff; text-decoration: none;
  }
  .cbk-link:hover { border-color: #1a1a18; background: #F0EDE6; }
  .cbk-link-name { font-size: 14px; color: #1a1a18; font-family: var(--font-display); font-style: italic; }
  .cbk-link-detail { font-size: 11px; color: #888780; letter-spacing: 0.06em; }

  .cbk-quote { padding: 60px 48px; background: #1a1a18; }
  .cbk-quote-text { font-family: var(--font-display); font-size: 38px; font-weight: 200; font-style: italic; color: #F7F5F0; line-height: 1.4; max-width: 700px; margin-bottom: 20px; }
  .cbk-quote-attr { font-size: 10px; letter-spacing: 0.2em; text-transform: uppercase; color: #5F5E5A; }

</style>