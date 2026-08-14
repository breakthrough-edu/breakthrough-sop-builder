# The swimlane picture

Loaded at **stage 3 (Map)** and **stage 4 (Revise)**. One picture, drawn once at stage 3 and then edited in place for every round of stage 4. It lives at `flow.html` in the working folder. At stage 6 the finished copy goes into the wardrobe folder next to the canonical md, with its status line flipped.

Three anchors, in order of authority: the invariants govern what the picture **means**, the reference implementation governs what it **looks like**, the redraw rules govern how it **survives iteration**.

---

## 1. Invariants

These are not style preferences. Break one and the picture stops being the thing both sides can point at.

**A row is a person.** One row per named human or role that touches the flow. Not a department, not a system, not "the office". If the owner says "the office handles it", ask once for the name. A row nobody owns is one of the things this picture exists to expose.

**A column is a stage.** A stage is a chunk of the flow with a name the owner already uses out loud (Enquiry, Quote, Build, Handover). Four to six columns is the working range. Past seven, the picture can no longer be read in one look, and one look was its only advantage over prose.

**An arrow that crosses rows is a handoff.** Inside one row, consecutive steps are just sequence and carry little information. The moment a line leaves one row and lands in another, work changed hands, and that is where things get dropped. Handoffs are the load bearing content of the whole picture.

**Every arrow says which system the work lands in.** Order book, job card, a chat thread, a spreadsheet, somebody's memory. Put it on the source step as `data-system`. "Nowhere" is a legal and valuable answer: write `data-system="nowhere written down"` rather than leaving it blank, because that is exactly what stage 5 is built to bite.

**Exceptions never go on the main line.** "If Ben is on leave the owner does it himself" is a branch, not the flow. Draw the branches and the picture turns to spaghetti, and a spaghetti picture has lost the only thing it had. Keep a running list of exceptions as they come up, park it in `draft.md` in the working folder under a heading of its own, tell the owner where they went, and hand the list to stage 6 where it becomes `## Special cases`. ⛔ Do not open a sixth file for them: the working folder has exactly five, and `draft.md` is the one that already holds everything waiting to be written up.

> The one backward line allowed on the main picture is a **rework loop** that is part of the normal flow (a check that sends the job back a step, every time it fails, for everyone). Draw it dashed. Anything conditional on a particular person, a mood, or a rare customer is an exception, not a loop.

**The status line has exactly two legal values.** One element, `id="flow-status"`, and no third wording:

- `DRAFT · <date>` for stages 3 through 5
- `Final · the canonical SOP is the md next door: <process-name>.md` once stage 6 has written the md

**Empty cells are information.** Never compress the grid to squeeze them out. A person who is empty in three stages out of four, or a stage where every box sits in one row, is precisely what the owner is meant to see.

**A picture wider than the screen has to say it is wider than the screen.** The board scrolls sideways on purpose, but a column sliced off at the right edge reads exactly like the end of the process, and a scrollbar that only appears while the mouse moves says nothing at all. So the right edge of the board carries a fade that shows only while there is more content to the right of it, and clears once the board is scrolled to the end. Without it the owner approves a flow he has seen two thirds of, and stage 5 gets handed a picture nobody actually read.

**The frame is English, the words in the boxes are the owner's.** The frame is what the file is made of: ids, class names, attribute names, the status line, and the legend sentence at the bottom. It stays English whatever language the room is speaking. The content is what the boxes say, step text and stage headers, and it goes down exactly as the owner says it, in his language. This picture ends up in front of the person who does the work, and a step tidied into better English is a step they have to translate back before they can follow it. (Lane labels are people's names, so they are simply whatever those people are called.)

**Do not annotate the picture with your own conclusions.** The layout surfaces things on its own: three unrelated jobs all recorded in one order book, or a whole stage where nobody but the owner appears. Note what you notice and keep it to yourself. Stage 5 reads the picture with fresh eyes, and a finding the owner hears from an independent reader lands far harder than one you wrote onto the drawing yourself.

---

## 2. Reference implementation

This is a **reference implementation, not a fill-in-the-blanks template.** Extend its classes and its layout to fit the real flow. Do not treat the seven steps below as slots to overwrite, and do not ship a picture that still says "Aisha".

### How the wiring works

- **Cells are positional.** After each `.lane` label come exactly N `.cell` siblings, one per column, in order, **including the empty ones**. Never delete an empty `.cell`; the grid counts on it.
- **Add a step**: a `<div class="step" id="sN">` inside the cell for that (person, stage) pair. Two steps in the same cell stack and get a short vertical wire between them.
- **Add a handoff**: put `data-to="<target id>"` and `data-system="..."` on the **source** step. There are no coordinates anywhere. The inline script measures the live boxes and routes the wire, so adding a step never breaks the arrows around it.
- **Add a person**: one `.lane` plus N `.cell` siblings. **Add a stage**: one `.head`, one `.cell` in every lane row, and bump the `repeat(N, ...)` count in `grid-template-columns`.
- Four routes are handled automatically: forward across rows, forward within a row, vertical within one column (either direction), and the dashed backward loop routed through the gutter.

### Hard requirements (a later edit must not break these)

- **No network.** No CDN, no linked webfont, no remote image. The page must render identically with the machine offline.
- **Opens by double clicking.** A plain `file://` load: one inline `<style>`, one inline `<script>`, no modules, no fetch.
- **Wide content scrolls inside `.board`, never the page.** `.canvas` is `width:max-content`, `.board` is `overflow-x:auto`. **And while there is more to the right, the fade on `.boardwrap` has to be showing it**: the class is toggled from the same script that draws the wires, on draw and on scroll, so a picture that grows past the viewport announces itself without anyone touching the CSS.
- **Readable in light and dark.** Every colour comes from a custom property on `:root`, redefined under `prefers-color-scheme: dark`. Never hardcode a hex in the markup.

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Order to handover · flow</title>
<style>
:root{--bg:#fbfbfa;--bg0:#fbfbfa00;--ink:#1c1c1a;--muted:#6d6c66;--line:#d9d7d1;--card:#fff;--edge:#c7c4bc;--wire:#87837a;--tag:#a4531f;--lane:#f2f1ed;--head:#eceae5}
@media (prefers-color-scheme:dark){:root{--bg:#15171a;--bg0:#15171a00;--ink:#e8e7e3;--muted:#9a998f;--line:#32353b;--card:#202227;--edge:#3d4047;--wire:#8e9199;--tag:#e0904f;--lane:#1b1d21;--head:#1e2025}}
*{box-sizing:border-box}
body{margin:0;padding:22px;background:var(--bg);color:var(--ink);font:15px/1.45 system-ui,-apple-system,"Segoe UI",sans-serif}
h1{font-size:18px;margin:0 0 4px}
.meta{color:var(--muted);font-size:12.5px;margin:0 0 12px;display:flex;gap:10px;align-items:center;flex-wrap:wrap}
#flow-status{border:1px solid var(--line);border-radius:999px;padding:2px 10px}
.legend{color:var(--muted);font-size:12.5px;margin:10px 0 0}
.boardwrap{position:relative}
.boardwrap::after{content:"";position:absolute;top:1px;right:1px;bottom:1px;width:64px;z-index:3;border-radius:0 9px 9px 0;pointer-events:none;background:linear-gradient(to right,var(--bg0),var(--bg));display:none}
.boardwrap.more::after{display:block}
.board{overflow-x:auto;border:1px solid var(--line);border-radius:10px}
.canvas{position:relative;width:max-content;min-width:100%;padding-bottom:16px}
.grid{display:grid;grid-template-columns:140px repeat(4,minmax(196px,1fr));position:relative;z-index:1}
.head,.lane,.cell{border-bottom:1px solid var(--line)}
.head{background:var(--head);padding:9px 12px;font-size:11px;text-transform:uppercase;letter-spacing:.09em;color:var(--muted)}
.lane{background:var(--lane);border-right:1px solid var(--line);padding:16px 12px;font-weight:600;font-size:13.5px}
.lane span{display:block;font-weight:400;font-size:11.5px;color:var(--muted)}
.cell{border-right:1px solid var(--line);padding:16px 15px;display:flex;flex-direction:column;gap:24px;min-height:108px}
.step{background:var(--card);border:1px solid var(--edge);border-radius:8px;padding:9px 11px;font-size:13.5px}
.step b{display:block;font-size:10.5px;color:var(--tag);letter-spacing:.07em;margin-bottom:3px;font-weight:600}
#wires{position:absolute;left:0;top:0;z-index:2;pointer-events:none;overflow:visible}
#wires text{font:11px system-ui,sans-serif;fill:var(--muted);stroke:var(--bg);stroke-width:3;paint-order:stroke;text-anchor:middle}
#wires .head{fill:var(--wire)}
</style>
</head>
<body>

<h1>Order to handover</h1>
<div class="meta"><span id="flow-status">DRAFT · 2026-08-14</span><span id="flow-version">v3</span></div>

<div class="boardwrap"><div class="board"><div class="canvas">
<svg id="wires" aria-hidden="true"></svg>
<div class="grid">

  <div class="head"></div>
  <div class="head">Enquiry</div>
  <div class="head">Quote</div>
  <div class="head">Build</div>
  <div class="head">Handover</div>

  <div class="lane">Owner<span>you</span></div>
  <div class="cell"></div>
  <div class="cell">
    <div class="step" id="s2" data-to="s3" data-system="Order book"><b>STEP 2</b>Price the job off the material list</div>
  </div>
  <div class="cell"></div>
  <div class="cell">
    <div class="step" id="s7"><b>STEP 7</b>Take payment, tick the job off in the order book</div>
  </div>

  <div class="lane">Front desk<span>Aisha</span></div>
  <div class="cell">
    <div class="step" id="s1" data-to="s2" data-system="Order book"><b>STEP 1</b>Take the enquiry, write name, job and deadline in the order book</div>
  </div>
  <div class="cell">
    <div class="step" id="s3" data-to="s4" data-system="Customer chat"><b>STEP 3</b>Send the quote, chase until yes or no</div>
  </div>
  <div class="cell"></div>
  <div class="cell">
    <div class="step" id="s6" data-to="s7" data-system="Order book"><b>STEP 6</b>Call the customer, book a collection slot</div>
  </div>

  <div class="lane">Workshop<span>Ben</span></div>
  <div class="cell"></div>
  <div class="cell"></div>
  <div class="cell">
    <div class="step" id="s4" data-to="s5" data-system="Job card"><b>STEP 4</b>Cut and assemble against the job card</div>
    <div class="step" id="s5" data-to="s6" data-system="Job card"><b>STEP 5</b>Check the finished piece, tick the card</div>
  </div>
  <div class="cell"></div>

</div></div></div></div>

<p class="legend">Row is a person. Column is a stage. An arrow that crosses rows is a handoff. The small text beside an arrow is the system the work lands in.</p>

<script>
(function(){
  var canvas=document.querySelector('.canvas'), svg=document.getElementById('wires');
  var board=document.querySelector('.board'), wrap=document.querySelector('.boardwrap');
  function hint(){wrap.classList.toggle('more',board.scrollWidth-board.scrollLeft-board.clientWidth>2);}
  function box(el,c){var r=el.getBoundingClientRect();return{l:r.left-c.left,r:r.right-c.left,t:r.top-c.top,b:r.bottom-c.top,cx:r.left-c.left+r.width/2,cy:r.top-c.top+r.height/2};}
  function esc(s){return s.replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;');}
  function draw(){
    var c=canvas.getBoundingClientRect(), w=canvas.offsetWidth, h=canvas.offsetHeight;
    svg.setAttribute('width',w); svg.setAttribute('height',h); svg.setAttribute('viewBox','0 0 '+w+' '+h);
    var out=['<defs><marker id="ah" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path class="head" d="M0 0L10 5L0 10z"/></marker></defs>'];
    document.querySelectorAll('.step[data-to]').forEach(function(a){
      var t=document.getElementById(a.getAttribute('data-to')); if(!t) return;
      var A=box(a,c), B=box(t,c), d, lx, ly, dash='';
      if(B.l>=A.r-4){                                   // forward: exit right, enter left
        if(Math.abs(A.cy-B.cy)<6){ d='M'+A.r+' '+A.cy+'H'+(B.l-7); lx=(A.r+B.l)/2; ly=A.cy-8; }
        else{ var mx=(A.r+B.l)/2; d='M'+A.r+' '+A.cy+'H'+mx+'V'+B.cy+'H'+(B.l-7); lx=mx; ly=(A.cy+B.cy)/2-4; }
      } else if(Math.abs(A.l-B.l)<6 && B.t>A.b-4){      // same column, downward
        d='M'+A.cx+' '+A.b+'V'+(B.t-7); lx=A.cx+34; ly=(A.b+B.t)/2-4;
      } else if(Math.abs(A.l-B.l)<6 && B.b<A.t+4){      // same column, upward
        d='M'+A.cx+' '+A.t+'V'+(B.b+7); lx=A.cx+34; ly=(A.t+B.b)/2-4;
      } else {                                          // backward rework loop, routed in the gutter
        var gy=Math.max(A.b,B.b)+16; dash=' stroke-dasharray="5 4"';
        d='M'+A.cx+' '+A.b+'V'+gy+'H'+B.cx+'V'+(B.b+7); lx=(A.cx+B.cx)/2; ly=gy-6;
      }
      out.push('<path d="'+d+'" fill="none" stroke="var(--wire)" stroke-width="1.5"'+dash+' marker-end="url(#ah)"/>');
      var sys=a.getAttribute('data-system');
      if(sys) out.push('<text x="'+lx+'" y="'+(ly+13)+'">'+esc(sys)+'</text>');
    });
    svg.innerHTML=out.join('');
    hint();
  }
  draw();
  board.addEventListener('scroll',hint);
  addEventListener('resize',draw);
  addEventListener('load',draw);
  if(window.ResizeObserver) new ResizeObserver(draw).observe(document.querySelector('.grid'));
})();
</script>
</body>
</html>
```

---

## 3. Redraw rules

Stage 4 can run many rounds. These rules are what keep the picture trustworthy across all of them.

**Edit `flow.html` in place. Never regenerate the whole file.** A regenerated file quietly loses the small corrections the owner accumulated and reshuffles things he had already accepted. He notices, and after that he stops believing the picture reflects what he said.

**Row order and column order are frozen** unless the flow itself changed. Do not reorder because a new step would make it tidier. The owner navigates the picture by where things sit, and rearranging costs him that for nothing.

**Ids are permanent, display numbers are cosmetic.** If a step is deleted, leave the surviving ids alone; reusing or renumbering them means rechecking every `data-to` in the file. The visible `STEP n` labels get renumbered once, at stage 6, when the RACI table is built.

**Bump the version every round.** `id="flow-version"` goes v1, v2, v3. It is how both sides refer to a round out loud ("in v2 you had Ben checking it himself").

**The owner refreshes the browser himself.** No `<meta http-equiv="refresh">`, no auto reload, no polling. A forced refresh resets his scroll position and flashes the page, and both are an interruption in the middle of a conversation being had over that picture. Say "saved, refresh when you want to look" and keep talking.

**Match a picture that already exists.** Before drawing v1, check the SOP folder for a finished `<name>/flow.html` from an earlier run. If one is there, take its palette, class names, and layout. This costs nothing, and the second SOP looking like the first is most of what makes the folder feel like one system instead of a pile.
