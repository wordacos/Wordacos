<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="theme-color" content="#F7F1E6">
  <meta name="description" content="Turn your words into the English that fits you. Translate and rewrite in six English styles with Wordacos.">
  <title>WORDACOS — English that fits you</title>
  <style>
    :root{color-scheme:light;--navy:#142b52;--red:#c92f3d;--yellow:#f4b928;--cream:#f7f1e6;--white:#fffdfa;--ink:#17243a;--muted:#655f58;--line:#77736d;--shadow:rgba(20,43,82,.22);font-family:"Trebuchet MS",Arial,sans-serif;font-synthesis:none;text-rendering:optimizeLegibility;-webkit-font-smoothing:antialiased}
    *{box-sizing:border-box}html{min-width:320px;background:var(--cream);scroll-behavior:smooth}body{min-width:320px;margin:0;background:var(--cream);color:var(--ink)}button,textarea{font:inherit}button{color:inherit}a{color:inherit}button:focus-visible,a:focus-visible,textarea:focus-visible{outline:3px solid var(--yellow);outline-offset:3px}::selection{background:#f2c7bd;color:var(--navy)}
    .site-frame{min-height:100vh;display:flex;flex-direction:column;overflow:hidden;position:relative;isolation:isolate}.site-frame:before,.site-frame:after{content:"";position:absolute;z-index:-1;width:96px;height:64px;opacity:.13;background-color:var(--navy);background-image:linear-gradient(45deg,var(--cream) 25%,transparent 25%,transparent 75%,var(--cream) 75%,var(--cream)),linear-gradient(45deg,var(--cream) 25%,transparent 25%,transparent 75%,var(--cream) 75%,var(--cream));background-position:0 0,12px 12px;background-size:24px 24px}.site-frame:before{top:132px;left:-18px}.site-frame:after{top:178px;right:-22px}
    .browser-shell{width:min(1120px,calc(100% - 40px));margin:12px auto 0;border:2px solid #101b2d;border-radius:24px;background:var(--cream);box-shadow:2px 4px 0 var(--shadow);overflow:hidden;position:relative;z-index:2}.browser-tabs-row{min-height:43px;display:flex;align-items:stretch;gap:14px;padding:0 11px;background:var(--navy);border-bottom:2px solid #101b2d}.window-dots{display:flex;gap:9px;align-items:center;padding:0 5px;flex:0 0 auto}.dot{display:block;width:20px;height:20px;border:2px solid #101b2d;border-radius:50%;box-shadow:inset 1px 1px 0 #ffffff99}.dot.red,.panel-dots i:first-child{background:var(--red)}.dot.yellow,.panel-dots i:nth-child(2){background:var(--yellow)}.dot.blue,.panel-dots i:nth-child(3){background:#477ba8}.browser-tabs{display:flex;align-items:stretch;gap:5px;min-width:0}.browser-tab{display:inline-flex;align-items:center;gap:9px;padding:0 20px;min-width:125px;border:2px solid #101b2d;border-bottom:0;border-radius:17px 17px 0 0;margin-top:5px;background:var(--cream);text-decoration:none;color:var(--ink);font-size:16px;font-weight:800;transition:background .18s,color .18s,transform .18s}.browser-tab:hover{transform:translateY(-2px)}.browser-tab.active{background:var(--red);color:var(--white)}.browser-tab>span{font-size:20px;line-height:1}.browser-address-row{min-height:49px;display:flex;align-items:center;gap:15px;padding:5px 16px 7px}.browser-controls{display:flex;align-items:center;gap:10px;color:#101b2d;font:700 29px/1 Arial,sans-serif;white-space:nowrap}.browser-controls .refresh{font-size:26px}.browser-address{min-width:0;flex:1;height:36px;display:flex;align-items:center;padding:0 22px;border:2px solid #908b82;border-radius:999px;background:#fffaf1;color:#282522;font-size:15px;font-weight:700}.browser-heart{font:700 31px/1 Arial,sans-serif;color:var(--red)}
    .page{display:none;width:min(1040px,calc(100% - 48px));margin:0 auto;flex:1;position:relative;z-index:1}.page.visible{display:block}.home-hero{text-align:center;padding:29px 10px 20px}.wordmark-wrap{width:fit-content;max-width:100%;position:relative;margin:0 auto;padding:8px 34px 3px}.wordmark-wrap:before{content:"";position:absolute;inset:12px -8px 8px;border:10px solid var(--red);border-right-color:transparent;border-radius:55% 46% 50% 42%;transform:rotate(-5deg);z-index:-1}.wordmark{margin:0;color:var(--navy);font:italic 950 clamp(3.6rem,9.8vw,7rem)/.95 Impact,"Arial Black",sans-serif;letter-spacing:-3px;-webkit-text-stroke:2px var(--white);paint-order:stroke fill;text-shadow:4px 5px 0 var(--red),7px 8px 0 #142b5221;transform:skew(-5deg)}.tagline{width:fit-content;margin:14px auto 0;padding:0 13px 4px;color:var(--navy);font-size:clamp(16px,2.4vw,21px);font-style:italic;font-weight:900;border-bottom:4px solid var(--red);transform:rotate(-1deg)}
    .panel{border:2px solid #101b2d;border-radius:23px;background:#fffdf8b8;box-shadow:3px 4px 0 var(--shadow);overflow:hidden}.input-panel,.style-panel{margin-bottom:18px}.panel-head{min-height:45px;display:flex;align-items:center;gap:13px;padding:7px 18px;background:var(--navy);color:var(--white)}.panel-head h2{margin:0;color:var(--white);font-size:clamp(18px,2.6vw,22px);line-height:1.2;font-weight:900;letter-spacing:-.35px}.star{color:var(--yellow);font-size:25px;line-height:1}.panel-dots{display:flex;gap:7px;align-items:center;margin-left:auto}.panel-dots i{display:block;width:17px;height:17px;border:2px solid #101b2d;border-radius:50%}.panel-body{padding:11px 22px 12px}.field-label{display:block;margin:0 0 8px;color:#111;font-size:16px;line-height:1.5}.source{display:block;width:100%;min-height:98px;resize:vertical;border:2px solid #79756d;border-radius:13px;background:#fffaf1;padding:11px 14px;color:var(--ink);font-size:17px;line-height:1.5}.source::placeholder{color:#918a80}.counter{display:flex;justify-content:space-between;gap:12px;margin-top:6px;color:#1f1d1b;font-size:14px;font-weight:700}.counter.over{color:#a51f2b}
    .style-panel{padding-bottom:11px}.styles{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:10px;padding:12px 15px 0}.style-card{min-height:118px;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:8px;padding:13px 10px;border:2px solid #77736d;border-radius:16px;background:#f7f1e6bf;text-align:center;cursor:pointer;transition:transform .16s,background .16s,color .16s,box-shadow .16s}.style-card:hover{transform:translateY(-2px);box-shadow:0 3px 0 #142b521f}.style-card.selected{border-color:#90232c;background:var(--red);color:var(--white);box-shadow:inset 0 0 0 1px #ffffff33,0 3px 0 #142b5229}.style-name{font-size:18px;font-weight:900;line-height:1.15}.style-desc{max-width:210px;font-size:14px;line-height:1.35}
    .generate-row{display:flex;justify-content:center;padding:0 12px 10px}.generate{min-width:min(390px,100%);min-height:72px;display:inline-flex;align-items:center;justify-content:center;gap:17px;padding:12px 28px;border:3px solid #101b2d;border-radius:999px;background:var(--red);color:var(--white);box-shadow:0 5px 0 var(--yellow),0 8px 0 #101b2d;font-size:clamp(22px,4vw,30px);font-weight:1000;letter-spacing:.3px;cursor:pointer;transition:transform .14s,box-shadow .14s,filter .14s}.generate:hover:not(:disabled){filter:brightness(1.05);transform:translateY(-2px)}.generate:active:not(:disabled){transform:translateY(3px);box-shadow:0 2px 0 var(--yellow),0 4px 0 #101b2d}.generate:disabled{cursor:wait;opacity:.8}.spinner{width:18px;height:18px;border:2px solid #ffffff75;border-top-color:#fff;border-radius:50%;animation:spin .8s linear infinite}@keyframes spin{to{transform:rotate(360deg)}}.message{min-height:19px;margin:3px 0 14px;text-align:center;color:transparent;font-size:14px;font-weight:800}.message.error{color:#a51f2b}
    .result{margin:8px 0 29px;animation:rise .35s ease-out both}.result[hidden]{display:none}@keyframes rise{from{opacity:0;transform:translateY(8px)}to{opacity:1;transform:translateY(0)}}.result-content{display:grid;grid-template-columns:minmax(0,1fr) 205px;gap:19px;padding:15px 18px 17px}.result-meta{display:grid;gap:10px}.meta-line{display:flex;align-items:flex-start;gap:12px;min-width:0}.meta-label{flex:0 0 auto;color:var(--navy);font-size:15px;font-weight:900}.meta-value{white-space:pre-wrap;border-radius:14px!important;min-width:0;display:inline-block;padding:5px 14px;border-radius:999px;background:#f0ded7;color:#1a1a1a;font-size:14px;line-height:1.4;overflow-wrap:anywhere}.pill{padding:5px 14px;border-radius:999px;background:#efcbc4;color:#231d1b;font-size:14px;font-weight:700}.generated{white-space:pre-wrap;margin:7px 0 0;padding:14px 17px;border:1px solid #d6a59d;border-radius:12px;background:#f3d8d2;color:#161616;font-size:17px;line-height:1.55;overflow-wrap:anywhere}.result-actions{display:flex;flex-direction:column;justify-content:center;gap:12px;padding-left:17px;border-left:1px dashed #8f897f}.action{min-height:52px;display:inline-flex;align-items:center;justify-content:center;gap:10px;padding:10px 14px;border:2px solid #101b2d;border-radius:999px;font-weight:900;font-size:15px;cursor:pointer;transition:transform .15s,filter .15s}.copy{background:var(--navy);color:#fff;box-shadow:0 3px 0 #142b5240}.regen{background:var(--yellow);color:#111;box-shadow:0 3px 0 #142b5233}.action:hover{filter:brightness(1.05);transform:translateY(-1px)}.status{color:var(--navy);font-size:12px;text-align:center}
    .about-page{padding:0 0 22px}.about-hero{text-align:center;padding:35px 12px 25px}.kicker{display:inline-block;margin-bottom:9px;color:var(--red);font-size:12px;font-weight:900;letter-spacing:2px}.about-hero h1{margin:0;color:var(--navy);font:italic clamp(37px,7vw,66px)/1 Impact,"Arial Black",sans-serif;letter-spacing:-1px;text-shadow:3px 3px 0 var(--red)}.about-hero h1 span{color:var(--red);text-shadow:2px 2px 0 var(--navy)}.underline{width:min(330px,72%);height:5px;margin:13px auto 0;border-radius:100%;background:var(--red);transform:rotate(-1deg)}.about-panel{margin-bottom:17px}.about-copy{padding:20px clamp(18px,4vw,34px) 22px;color:#292622;font-size:16px;line-height:1.7}.about-copy p{margin:0 0 14px}.about-copy p:last-child{margin-bottom:0}.about-lead{color:var(--navy);font-size:19px;font-weight:900}.identity{display:grid;gap:8px;width:min(560px,100%);margin:17px 0;padding:15px 18px;border:1px solid #d4c7b5;border-radius:14px;background:#f5ead9}.identity-row{display:grid;grid-template-columns:115px minmax(0,1fr);gap:10px}.identity-row span{color:var(--navy);font-weight:900}.identity-row strong{font-weight:700;overflow-wrap:anywhere}.ribbon{margin-top:16px;padding:12px 16px;border-left:5px solid var(--red);border-radius:0 10px 10px 0;background:#f2e7d6;color:var(--navy);font-weight:900}.signoff{margin:0 0 8px;color:var(--red);font:italic 30px Impact,"Arial Black",sans-serif}.about-aside{margin-top:18px!important;color:var(--navy);font-weight:800}.right-guy{color:var(--red);font-size:20px;font-weight:900}.back-row{display:flex;justify-content:center;padding:4px 0 17px}.back-link{display:inline-flex;align-items:center;gap:9px;padding:10px 16px;border:2px solid var(--navy);border-radius:999px;background:var(--cream);color:var(--navy);font-weight:900;text-decoration:none}.back-link:hover{background:var(--navy);color:#fff}
    .footer{width:100%;min-height:91px;display:flex;align-items:center;justify-content:space-between;gap:20px;position:relative;margin-top:auto;padding:18px max(calc((100% - 1040px)/2),24px);border-top:4px solid var(--white);background:var(--navy);color:var(--white);box-shadow:0 -4px 0 var(--navy)}.footer-brand{padding-right:22px;border-right:2px solid #ffffffb3;color:var(--cream);font:italic 900 20px Impact,"Arial Black",sans-serif;white-space:nowrap}.footer p{margin:0;font-size:13px;line-height:1.5}.checker{width:50px;height:32px;flex:0 0 auto;background-color:var(--cream);background-image:linear-gradient(45deg,var(--navy) 25%,transparent 25%,transparent 75%,var(--navy) 75%,var(--navy)),linear-gradient(45deg,var(--navy) 25%,transparent 25%,transparent 75%,var(--navy) 75%,var(--navy));background-position:0 0,12px 12px;background-size:24px 24px}
    @media(max-width:760px){.browser-shell{width:calc(100% - 24px);margin-top:8px;border-radius:18px}.browser-tabs-row{gap:6px;padding:0 8px}.window-dots{gap:5px;padding:0 2px}.dot{width:15px;height:15px}.browser-tab{min-width:auto;padding:0 12px;gap:6px;font-size:14px}.browser-address-row{min-height:42px;gap:8px;padding:5px 10px 6px}.browser-controls{gap:5px;font-size:23px}.browser-controls .refresh{font-size:21px}.browser-address{height:32px;padding:0 12px;font-size:13px}.browser-heart{font-size:26px}.page{width:calc(100% - 28px)}.home-hero{padding-top:24px}.wordmark-wrap{padding-left:20px;padding-right:20px}.wordmark{letter-spacing:-2px;-webkit-text-stroke-width:1.5px}.wordmark-wrap:before{border-width:7px}.panel-head{min-height:42px;padding:7px 13px;gap:9px}.panel-dots{gap:4px}.panel-dots i{width:14px;height:14px}.panel-body{padding:11px 14px 12px}.source{min-height:116px;font-size:16px}.styles{grid-template-columns:repeat(2,minmax(0,1fr));gap:8px;padding:10px 10px 0}.style-card{min-height:112px;padding:11px 8px}.style-name{font-size:16px}.style-desc{font-size:13px}.style-card:nth-child(5),.style-card:nth-child(6),.style-card:nth-child(7){grid-column:auto}.generate{min-height:64px;gap:10px;font-size:23px}.result-content{grid-template-columns:minmax(0,1fr);gap:14px;padding:13px}.result-actions{flex-direction:row;flex-wrap:wrap;justify-content:flex-start;padding:12px 0 0;border-left:0;border-top:1px dashed #8f897f}.action{flex:1 1 142px;min-height:48px}.status{flex-basis:100%}.footer{min-height:0;flex-wrap:wrap;justify-content:center;gap:10px 14px;padding:17px 18px;text-align:center}.footer-brand{padding-right:13px;font-size:18px}.footer p{font-size:12px}.checker{display:none}.about-hero{padding-top:27px}.about-copy{padding:16px 17px 18px;font-size:15px}}
    @media(max-width:420px){.browser-tabs-row{gap:4px;padding:0 6px}.window-dots{gap:4px}.dot{width:13px;height:13px}.browser-tab{padding:0 9px;font-size:13px}.browser-tab>span{font-size:17px}.browser-controls{font-size:20px}.browser-controls .refresh{font-size:18px}.browser-address{font-size:12px}.panel-head h2{font-size:17px}.star{font-size:21px}.styles{gap:7px;padding-left:8px;padding-right:8px}.style-card{min-height:120px}.style-name{font-size:15px}.style-desc{font-size:12px}.meta-line{flex-direction:column;gap:5px}.identity-row{grid-template-columns:92px minmax(0,1fr)}}
    @media(prefers-reduced-motion:reduce){*,*:before,*:after{scroll-behavior:auto!important;animation-duration:.01ms!important;animation-iteration-count:1!important;transition-duration:.01ms!important}}
  </style>
</head>
<body>
<div class="site-frame">
  <header class="browser-shell" aria-label="WORDACOS navigation">
    <div class="browser-tabs-row"><div class="window-dots" aria-hidden="true"><span class="dot red"></span><span class="dot yellow"></span><span class="dot blue"></span></div>
      <nav class="browser-tabs" aria-label="Main navigation"><a class="browser-tab active" id="nav-home" href="#home"><span>⌂</span> Home</a><a class="browser-tab" id="nav-about" href="#about"><span>✦</span> About</a></nav>
    </div>
    <div class="browser-address-row" aria-hidden="true"><div class="browser-controls"><span>‹</span><span>›</span><span class="refresh">↻</span></div><div class="browser-address" id="address">wordacos.com</div><span class="browser-heart">♡</span></div>
  </header>

  <main class="page visible" id="home-page">
    <section class="home-hero" aria-label="WORDACOS"><div class="wordmark-wrap"><h1 class="wordmark">WORDACOS</h1></div><p class="tagline">Turn your words into the English that fits you.</p></section>
    <form id="generator-form" novalidate>
      <section class="panel input-panel" aria-labelledby="input-heading"><div class="panel-head"><span class="star" aria-hidden="true">✦</span><h2 id="input-heading">What do you want to say?</h2><div class="panel-dots" aria-hidden="true"><i></i><i></i><i></i></div></div>
        <div class="panel-body"><label class="field-label" for="source-text">Write it in Indonesian or English. Wordacos will transform it for you.</label><textarea id="source-text" class="source" rows="4" placeholder="Type your sentence here..." aria-describedby="counter input-error"></textarea><div class="counter" id="counter-row"><span id="counter">0 words</span><span id="over-limit"></span></div></div>
      </section>
      <section class="panel style-panel" aria-labelledby="style-heading"><div class="panel-head"><span class="star" aria-hidden="true">✦</span><h2 id="style-heading">Choose your English</h2><div class="panel-dots" aria-hidden="true"><i></i><i></i></div></div><div class="styles" id="styles" role="group" aria-label="Choose an English style"></div></section>
      <div class="generate-row"><button class="generate" id="generate-button" type="submit"><span aria-hidden="true">✦</span><span id="generate-label">GENERATE</span><span aria-hidden="true">✦</span></button></div>
      <p id="input-error" class="message" role="alert"></p>
    </form>
    <section class="panel result" id="result-panel" aria-labelledby="result-heading" aria-live="polite" hidden><div class="panel-head"><span class="star" aria-hidden="true">✦</span><h2 id="result-heading">Your Wordacos Result</h2><div class="panel-dots" aria-hidden="true"><i></i><i></i><i></i></div></div><div class="result-content"><div><div class="result-meta"><div class="meta-line"><span class="meta-label">Original Text:</span><span class="meta-value" id="original-result"></span></div><div class="meta-line"><span class="meta-label">Style:</span><span class="pill" id="style-result"></span></div></div><div style="margin-top:12px"><span class="meta-label">Result:</span><p class="generated" id="generated-result"></p></div></div><div class="result-actions"><button class="action copy" id="copy-button" type="button">▢ &nbsp; COPY</button><button class="action regen" id="regen-button" type="button">↻ &nbsp; REGENERATE</button><span class="status" id="regen-status"></span></div></div></section>
  </main>

  <main class="page about-page" id="about-page" aria-label="About Wordacos">
    <div class="about-hero"><span class="kicker">A LITTLE ABOUT THE WORDS — AND THE GUY</span><h1>ABOUT <span>WORDACOS</span></h1><div class="underline" aria-hidden="true"></div></div>
    <section class="panel about-panel"><div class="panel-head"><span class="star" aria-hidden="true">✦</span><h2>WHO'S BEHIND WORDACOS?</h2><div class="panel-dots" aria-hidden="true"><i></i><i></i><i></i></div></div><div class="about-copy"><p class="about-lead">Dacos — a virtual guy behind the screen, currently roleplaying as Ericson.</p><p>Just another guy who spends too much time playing with words, English, characters, and random ideas that probably should've stayed in the notes app.</p><div class="identity"><div class="identity-row"><span>Name:</span><strong>Dacos procure from Harris Dacostra</strong></div><div class="identity-row"><span>Role:</span><strong>Virtual guy / roleplayer</strong></div><div class="identity-row"><span>Character:</span><strong>Ericson</strong></div><div class="identity-row"><span>Username:</span><strong><a href="https://sochouse.site/u/ejakulasi" target="_blank" rel="noopener noreferrer" style="color:var(--red);text-decoration:underline">@ejakulasi on sochouse</a><br><a href="https://t.me/eyakulasi" target="_blank" rel="noopener noreferrer" style="color:var(--red);text-decoration:underline">@eyakulasi on Telegram</a></strong></div></div><p>No grand introduction. No complicated persona. Just Dacos doing his thing, building Wordacos because apparently turning words into different versions of English is more fun than doing anything normal.</p></div></section>
    <section class="panel about-panel"><div class="panel-head"><span class="star" aria-hidden="true">✦</span><h2>A LITTLE MORE</h2><div class="panel-dots" aria-hidden="true"><i></i><i><i></i></i></div></div><div class="about-copy"><p>Wordacos was made as a simple playground for words.</p><p>Sometimes you want to sound professional.<br>Sometimes smarter.<br>Sometimes unnecessarily fancy.<br>Sometimes like you haven't slept since 3 AM.</p><p>That's what Wordacos is for.</p><div class="ribbon">Formal. Premium. Smart. Slang. Gen Z. Thesaurus. Whatever fits the mood.</div></div></section>
    <section class="panel about-panel"><div class="panel-head"><span class="star" aria-hidden="true">✦</span><h2>THE GUY BEHIND THE SCREEN</h2><div class="panel-dots" aria-hidden="true"><i></i><i><i></i></i></div></div><div class="about-copy"><h3 class="signoff">Dacos as Ericson</h3><p>Virtual by nature, fictional by role, and probably somewhere between “serious character” and “just messing around.”</p><p class="about-aside">If you found Wordacos through @ejakulasi, well...</p><p class="right-guy">you found the right guy.</p></div></section>
    <div class="back-row" style="flex-direction:column;align-items:center;text-align:center;gap:10px"><p style="margin:0;color:var(--navy);font-size:19px;font-weight:900">Got a complaint? Something broken? Results not it?</p><p style="margin:0;max-width:520px;color:#292622;font-size:15px;line-height:1.6">Don't suffer in silence. Tell Dacos directly on Telegram. Complaints, rants, bug reports and honest feedback are all welcome, and every message gets read.</p><a class="back-link" href="https://t.me/eyakulasi" target="_blank" rel="noopener noreferrer">Complain on Telegram &nbsp; ›</a></div>
  </main>

  <footer class="footer"><div class="footer-brand">WORDACOS</div><p>Find the words that fit you.</p><p>hit up dacos for literally anything, no cap i'm lowkey the most chill person fr fr</p><span class="checker" aria-hidden="true"></span></footer>
</div>
<script>
  (() => {
    const styles = [
      {id:"formal",name:"Formal English",description:"Professional, polished, and appropriate."},
      {id:"thesaurus",name:"Thesaurus English",description:"Rare synonyms and Shakespearean words, straight from the thesaurus."},
      {id:"premium",name:"Premium English",description:"Elegant, sophisticated, and refined."},
      {id:"slang",name:"Slang English",description:"Casual, relaxed, and natural."},
      {id:"gen-z",name:"Gen Z English",description:"Modern, internet-friendly expressions."},
      {id:"smart",name:"Smart English",description:"Clear, articulate, intelligent-sounding."}
    ];
    const STYLE_GUIDES = {
      "formal":"Register: formal business or academic writing. Lexicon: Latinate, institutional words such as furthermore, endeavour, commence, ascertain, pursuant to, regarding, subsequently, assistance. No contractions, no slang, no archaic words.",
      "thesaurus":"Register: pure thesaurus English. Replace EVERY noun, verb, adjective and adverb of the text with a rare, uncommon synonym. Deliberately choose the 3rd to 5th synonym a thesaurus would list, never the first or most common one, and blend in Shakespearean / Early Modern English words where they fit (e.g. forsooth, whence, betwixt, anon, mirth, woe, visage, beseech, bestow, behold, fain, wrought, hither, ere, naught, doth, hath, thy, thine). Do not keep any original content word if a synonym exists. Meaning must stay intact and the sentence must still be readable.",
      "premium":"Register: luxury-brand copywriting. Lexicon: exquisite, curated, bespoke, impeccable, refined, timeless, opulent, effortless, considered, distinguished, tailored. Flowing, elegant rhythm.",
      "slang":"Register: casual spoken street English. Lexicon: gonna, wanna, kinda, ain't, dude, legit, totally, hang out, chill, stuff, super, grab, nah, yeah. Use contractions and short common words. No formal or fancy vocabulary.",
      "gen-z":"Register: Gen Z internet speak. Lexicon: no cap, fr, lowkey, highkey, slay, bet, it's giving, rizz, vibe, ate, delulu, mid, bestie, ngl, iykyk, main character. Lowercase is fine, emoji sparingly.",
      "smart":"Register: articulate intellectual prose. Lexicon: precise abstract nouns and analytical connectors such as consequently, notably, inherently, nuance, salient, cogent, paradigm, predicated on, discernible, underlying. Crisp, well-structured sentences."
    };
    let lastResultText = "";
    let selectedStyle = "formal";
    let lastRequest = null;
    let busy = false;
    let copyTimer = null;
    const styleContainer = document.getElementById("styles");
    const input = document.getElementById("source-text");
    const counter = document.getElementById("counter");
    const counterRow = document.getElementById("counter-row");
    const overLimit = document.getElementById("over-limit");
    const errorEl = document.getElementById("input-error");
    const generateButton = document.getElementById("generate-button");
    const generateLabel = document.getElementById("generate-label");
    const resultPanel = document.getElementById("result-panel");
    const copyButton = document.getElementById("copy-button");
    const regenButton = document.getElementById("regen-button");
    const regenStatus = document.getElementById("regen-status");
    const wordCount = value => value.trim() ? value.trim().split(/\s+/u).length : 0;

    function renderStyles(){
      styleContainer.replaceChildren();
      styles.forEach(item => {
        const button = document.createElement("button");
        button.type = "button";
        button.className = "style-card" + (selectedStyle === item.id ? " selected" : "");
        button.setAttribute("aria-pressed", String(selectedStyle === item.id));
        const name = document.createElement("span"); name.className = "style-name"; name.textContent = item.name;
        const desc = document.createElement("span"); desc.className = "style-desc"; desc.textContent = item.description;
        button.append(name, desc);
        button.addEventListener("click", () => { selectedStyle = selectedStyle === item.id ? "" : item.id; errorEl.textContent = ""; errorEl.className = "message"; renderStyles(); });
        styleContainer.append(button);
      });
    }
    function showError(message){ errorEl.textContent = message; errorEl.className = "message error"; }
    function setBusy(value){
      busy = value; generateButton.disabled = value; regenButton.disabled = value;
      generateLabel.textContent = value ? "Wordacos is working..." : "GENERATE";
      if(value){ generateButton.innerHTML = '<span class="spinner" aria-hidden="true"></span><span id="generate-label">Wordacos is working...</span>'; }
      else { generateButton.innerHTML = '<span aria-hidden="true">✦</span><span id="generate-label">GENERATE</span><span aria-hidden="true">✦</span>'; }
    }
    function showResult(request, generated){
      document.getElementById("original-result").textContent = request.text;
      document.getElementById("style-result").textContent = styles.find(s => s.id === request.style)?.name || "";
      document.getElementById("generated-result").textContent = generated;
      resultPanel.hidden = false;
      resultPanel.classList.remove("result"); void resultPanel.offsetWidth; resultPanel.classList.add("result");
    }
    async function generate(request){
      if(busy) return;
      if(!request.text.trim()){ showError("Give Wordacos something to work with first."); return; }
      if(!request.style){ showError("Choose your English style first."); return; }
      setBusy(true); errorEl.textContent = ""; errorEl.className = "message"; regenStatus.textContent = "";
      try{
        const sample = await claude.use("sample");
        if(!sample) throw new Error("AI generation isn't available in this view.");
        const styleInfo = styles.find(s => s.id === request.style);
        const guide = STYLE_GUIDES[request.style] || styleInfo.description;
        const again = (lastRequest && lastResultText && lastRequest.text === request.text && lastRequest.style === request.style) ? "\n\nA previous version was: \"" + lastResultText + "\". Write a clearly different version that does not reuse its distinctive words." : "";
        const prompt = "You are Wordacos, a tool that rewrites text in a chosen style of English. The input may be Indonesian or English. Translate to English if needed, then rewrite it in the style \"" + styleInfo.name + "\".\n\nSTYLE RULES: " + guide + "\n\nEvery style owns a completely separate vocabulary. Use ONLY words that belong to this style and avoid any word typical of the other styles (Formal, Thesaurus, Premium, Slang, Gen Z, Smart), so the same sentence rewritten in two different styles shares as few words as possible. Keep the original meaning. PRESERVE THE LAYOUT EXACTLY: keep the same number of paragraphs and every line break, blank line, list marker, indentation and spacing as the input. Rewrite each line or paragraph in place, without merging, splitting, reordering, adding or removing any. Reply with ONLY the resulting text, no preface, no quotes, no explanation." + again + "\n\nText:\n" + request.text;
        const out = await sample(prompt, {cache:false, modelTier:"quick"});
        const result = (out && out.text || "").trim();
        if(!result) throw new Error("Something went wrong. Try again.");
        lastRequest = request; lastResultText = result; showResult(request, result);
      }catch(error){ const code = error && error.code; showError(code === "rate_limited" ? "Too many requests right now. Wait a moment and try again." : code === "not_granted" ? "Permission was declined. Allow it to use Generate." : (error instanceof Error && error.message ? error.message : "Something went wrong. Try again.")); }
      finally{ setBusy(false); }
    }
    function updateCounter(){
      const count = wordCount(input.value); counter.textContent = count.toLocaleString() + " words";
      const over = false; counterRow.classList.toggle("over", over); overLimit.textContent = over ? "Over the limit" : "";
      generateButton.disabled = busy || over;
      if(errorEl.textContent) { errorEl.textContent = ""; errorEl.className = "message"; }
    }
    document.getElementById("generator-form").addEventListener("submit", event => { event.preventDefault(); generate({text:input.value.trim(),style:selectedStyle}); });
    input.addEventListener("input", updateCounter);
    copyButton.addEventListener("click", async () => {
      const text = document.getElementById("generated-result").textContent;
      if(!text) return;
      try{
        await navigator.clipboard.writeText(text);
      }catch{
        const area = document.createElement("textarea"); area.value = text; area.style.position = "fixed"; area.style.opacity = "0"; document.body.appendChild(area); area.select();
        const ok = document.execCommand("copy"); area.remove(); if(!ok){ showError("Copy isn't available on this browser. Try selecting the result text."); return; }
      }
      copyButton.textContent = "COPIED!"; clearTimeout(copyTimer); copyTimer = setTimeout(() => { copyButton.textContent = "▢   COPY"; }, 1600);
    });
    regenButton.addEventListener("click", () => { if(lastRequest) generate(lastRequest); });
    function route(){
      const about = location.hash === "#about";
      document.getElementById("home-page").classList.toggle("visible", !about);
      document.getElementById("about-page").classList.toggle("visible", about);
      document.getElementById("nav-home").classList.toggle("active", !about);
      document.getElementById("nav-about").classList.toggle("active", about);
      document.getElementById("address").textContent = "wordacos.com" + (about ? "/about" : "");
      window.scrollTo({top:0,behavior:"smooth"});
    }
    window.addEventListener("hashchange", route);
    renderStyles(); updateCounter(); route();
  })();
</script>
</body>
</html>
 
