
<meta name="viewport" content="width=device-width, initial-scale=1">
<style>
  :root{
    --ground:#FDF2EF;
    --paper:#FFFFFF;
    --ink:#17110F;
    --soft:#7A6764;
    --signal:#F23B44;
    --deep:#B81C26;
    --blush:#FFE3DF;
    --gold:#FFD24D;
    --r:20px;
    --font:"Noto Sans TC","PingFang TC","Microsoft JhengHei",ui-sans-serif,system-ui,-apple-system,sans-serif;
  }
  *{box-sizing:border-box;margin:0;padding:0}
  .jz{
    font-family:var(--font); color:var(--ink); background:var(--ground);
    padding:20px 16px 40px; border-radius:8px;
    -webkit-font-smoothing:antialiased;
  }
  .jz .inner{max-width:960px;margin:0 auto}

  /* ---------- header ---------- */
  .jz .top{display:flex;align-items:flex-end;justify-content:space-between;gap:16px;flex-wrap:wrap;margin-bottom:22px}
  .jz .eyebrow{font-size:13px;font-weight:800;letter-spacing:.1em;color:var(--signal);margin-bottom:6px}
  .jz h1{font-size:clamp(26px,5.4vw,38px);font-weight:900;letter-spacing:-.03em;line-height:1}
  .jz .tabs{display:flex;border:2.5px solid var(--ink);border-radius:999px;overflow:hidden;background:var(--paper)}
  .jz .tabs button{
    font-family:inherit;font-size:14px;font-weight:800;padding:9px 20px;border:0;background:transparent;
    color:var(--ink);cursor:pointer;letter-spacing:.02em;
  }
  .jz .tabs button[aria-selected="true"]{background:var(--ink);color:#fff}
  .jz .tabs button:focus-visible{outline:3px solid var(--signal);outline-offset:-3px}

  /* ---------- shared bits ---------- */
  .jz .panel{display:none}
  .jz .panel.on{display:block}
  .jz .note{font-size:12.5px;color:var(--soft);line-height:1.7}
  .jz .btn{
    font-family:inherit;font-weight:800;font-size:14px;padding:11px 22px;border-radius:999px;
    border:2.5px solid var(--ink);background:var(--paper);color:var(--ink);cursor:pointer;
    box-shadow:3px 3px 0 var(--ink);transition:transform .12s, box-shadow .12s;
  }
  .jz .btn:hover{transform:translate(-1px,-1px);box-shadow:5px 5px 0 var(--ink)}
  .jz .btn:active{transform:translate(2px,2px);box-shadow:1px 1px 0 var(--ink)}
  .jz .btn.solid{background:var(--signal);color:#fff}
  .jz .btn.ghost{box-shadow:none;border-color:#DCC9C5;color:var(--soft);font-weight:700}
  .jz .btn.ghost:hover{box-shadow:none;transform:none;border-color:var(--ink);color:var(--ink)}
  .jz .btn:focus-visible{outline:3px solid var(--signal);outline-offset:3px}

  /* ---------- gate ---------- */
  .jz .gate{
    background:var(--paper);border:3px solid var(--ink);border-radius:var(--r);
    box-shadow:7px 7px 0 var(--ink);padding:30px 26px;max-width:520px;margin:8px auto 0;
  }
  .jz .gate h2{font-size:21px;font-weight:900;letter-spacing:-.01em;margin-bottom:8px}
  .jz .gate p{font-size:13.5px;color:var(--soft);line-height:1.8;margin-bottom:20px}
  .jz .gate label{display:block;font-size:11px;font-weight:800;letter-spacing:.16em;margin-bottom:8px}
  .jz .gate input{
    width:100%;font-family:inherit;font-size:16px;font-weight:700;padding:12px 14px;
    border:2.5px solid var(--ink);border-radius:12px;background:var(--ground);color:var(--ink);
  }
  .jz .gate input:focus{outline:3px solid var(--signal);outline-offset:2px}
  .jz .privacy{display:flex;gap:8px;align-items:flex-start;margin-top:10px;font-size:12px;font-weight:700;color:var(--soft);line-height:1.7}
  .jz .privacy svg{flex:0 0 auto;margin-top:2px}
  .jz .locked{display:flex;gap:9px;align-items:center;font-size:13px;font-weight:700;color:var(--soft);
    background:var(--paper);border:2.5px dashed #D9C4C0;border-radius:12px;padding:13px 16px}
  .jz .gate .acts{display:flex;gap:10px;margin-top:18px;flex-wrap:wrap}
  .jz .gerr{display:none;margin-top:14px;background:var(--blush);border:2.5px solid var(--signal);border-radius:12px;padding:10px 14px;font-size:13px;font-weight:800;color:var(--deep);line-height:1.6}
  .jz .gerr.on{display:block}
  .jz .mysum{display:flex;flex-wrap:wrap;gap:8px;margin-top:2px}
  .jz .mysum img{width:44px;height:44px;object-fit:contain;background:var(--ground);border:2px solid var(--ink);border-radius:11px;padding:2px}
  /* 玩法說明 */
  .jz .how{background:var(--paper);border:3px solid var(--ink);border-radius:var(--r);
    box-shadow:7px 7px 0 var(--ink);padding:22px 22px 24px;max-width:820px;margin:0 auto 22px}
  .jz .howhead{display:flex;align-items:center;gap:10px;flex-wrap:wrap;margin-bottom:18px}
  .jz .howhead .badge{background:var(--signal);color:#fff;font-size:12px;font-weight:900;
    letter-spacing:.1em;padding:5px 12px;border-radius:999px}
  .jz .howhead .sub{font-size:13px;font-weight:800;color:var(--soft)}
  .jz .steps{display:grid;grid-template-columns:repeat(3,1fr);gap:16px}
  .jz .step{position:relative;background:var(--ground);border:2.5px solid var(--ink);border-radius:15px;padding:14px}
  .jz .step .sn{position:absolute;top:-13px;left:12px;width:28px;height:28px;border-radius:50%;
    background:var(--ink);color:#fff;font-size:14px;font-weight:900;display:grid;place-items:center}
  .jz .step .sv{height:92px;display:flex;align-items:center;justify-content:center;gap:8px;margin:8px 0 12px}
  .jz .step .sv img{width:54px;height:54px;object-fit:contain}
  .jz .step .st{font-size:15.5px;font-weight:900;letter-spacing:-.01em;margin-bottom:5px}
  .jz .step .sd{font-size:12.5px;font-weight:600;color:var(--soft);line-height:1.75}
  .jz .minivs{background:var(--ink);color:#fff;font-size:10px;font-weight:900;border-radius:999px;padding:4px 7px}
  .jz .tapwrap{position:relative;display:grid;place-items:center}
  .jz .tapwrap .ring{position:absolute;width:76px;height:76px;border-radius:50%;border:3px solid var(--signal);
    animation:ping 1.8s ease-out infinite}
  @keyframes ping{0%{transform:scale(.7);opacity:1}100%{transform:scale(1.25);opacity:0}}
  .jz .tapwrap .tag2{position:absolute;bottom:-6px;background:var(--signal);color:#fff;font-size:10.5px;
    font-weight:900;border-radius:999px;padding:3px 9px;white-space:nowrap}
  .jz .dots{display:flex;gap:5px;flex-wrap:wrap;justify-content:center;max-width:130px}
  .jz .dots i{width:19px;height:19px;border-radius:6px;border:2.5px solid var(--ink);background:var(--paper)}
  .jz .dots i.f{background:var(--signal);border-color:var(--signal)}
  .jz .roster{max-width:820px;margin:26px auto 0;text-align:center}
  .jz .roster .rt{font-size:11px;font-weight:800;letter-spacing:.2em;color:var(--soft);margin-bottom:8px}
  .jz .strip{display:flex;gap:0;justify-content:center;flex-wrap:wrap}
  .jz .strip img{width:46px;height:46px;margin:-4px}

  /* ---------- vote ---------- */
  .jz .meta{
    display:flex;gap:8px 18px;flex-wrap:wrap;align-items:baseline;
    font-size:12.5px;font-weight:700;color:var(--soft);margin-bottom:14px
  }
  .jz .meta b{color:var(--ink);font-size:15px;font-variant-numeric:tabular-nums}
  .jz .arena{display:grid;grid-template-columns:1fr auto 1fr;gap:14px;align-items:center}
  .jz .vs{
    font-size:15px;font-weight:900;letter-spacing:.06em;color:#fff;background:var(--ink);
    border-radius:999px;padding:10px 12px;line-height:1;
  }
  .jz .card{
    position:relative;background:var(--paper);border:3px solid var(--ink);border-radius:var(--r);
    box-shadow:7px 7px 0 var(--ink);padding:22px 16px 18px;cursor:pointer;width:100%;
    font-family:inherit;text-align:center;transition:transform .14s, box-shadow .14s, background .14s;
    display:flex;flex-direction:column;align-items:center;gap:12px;overflow:hidden;
  }
  .jz .card:hover{transform:translate(-3px,-3px);box-shadow:10px 10px 0 var(--signal);background:#FFFCFB}
  .jz .card:focus-visible{outline:4px solid var(--signal);outline-offset:4px}
  .jz .card img{width:min(48vw,190px);height:min(48vw,190px);object-fit:contain;pointer-events:none}
  .jz .card .nm{font-size:20px;font-weight:900;letter-spacing:-.01em}
  .jz .card .gen{font-size:10.5px;font-weight:800;letter-spacing:.16em;color:var(--soft)}
  .jz .card .key{
    position:absolute;top:12px;left:14px;font-size:11px;font-weight:800;color:var(--soft);
    border:2px solid #E4D3CF;border-radius:7px;padding:2px 7px;line-height:1.4
  }
  .jz .seal{
    position:absolute;inset:0;display:grid;place-items:center;pointer-events:none;opacity:0;
  }
  .jz .seal span{
    display:grid;place-items:center;width:130px;height:130px;border-radius:50%;
    border:7px solid var(--signal);color:var(--signal);font-size:26px;font-weight:900;
    letter-spacing:.06em;background:rgba(255,255,255,.72);transform:rotate(-14deg) scale(2.4);
  }
  .jz .card.picked .seal{animation:stamp .5s cubic-bezier(.2,1.4,.4,1) forwards}
  .jz .card.dropped{opacity:.32;filter:grayscale(1);transform:scale(.94)}
  @keyframes stamp{0%{opacity:0}35%{opacity:1}100%{opacity:1}}
  .jz .card.picked .seal span{animation:seal .5s cubic-bezier(.2,1.4,.4,1) forwards}
  @keyframes seal{0%{transform:rotate(-30deg) scale(2.6)}100%{transform:rotate(-11deg) scale(1)}}
  .jz .under{display:flex;gap:10px;justify-content:center;flex-wrap:wrap;margin-top:22px}
  .jz .hint{text-align:center;font-size:12px;color:var(--soft);margin-top:14px;font-weight:600}

  /* ---------- board ---------- */
  .jz .stats{display:grid;grid-template-columns:repeat(auto-fit,minmax(130px,1fr));gap:12px;margin-bottom:18px}
  .jz .stat{background:var(--paper);border:2.5px solid var(--ink);border-radius:14px;padding:13px 15px}
  .jz .stat .n{font-size:29px;font-weight:900;letter-spacing:-.04em;font-variant-numeric:tabular-nums;line-height:1.1}
  .jz .stat .l{font-size:11px;font-weight:800;letter-spacing:.13em;color:var(--soft);margin-top:5px}
  .jz .sect{font-size:11px;font-weight:800;letter-spacing:.2em;color:var(--signal);margin:26px 0 11px}
  .jz .board{background:var(--paper);border:3px solid var(--ink);border-radius:var(--r);box-shadow:7px 7px 0 var(--ink);overflow:hidden}
  .jz .row{display:grid;grid-template-columns:42px 56px 1fr auto;gap:12px;align-items:center;padding:12px 16px;border-bottom:1.5px solid #F0DFDB}
  .jz .row:last-child{border-bottom:0}
  .jz .row .rk{font-size:20px;font-weight:900;font-variant-numeric:tabular-nums;letter-spacing:-.05em;color:#D9C4C0}
  .jz .row.top1 .rk{color:var(--signal)}
  .jz .row .av{width:56px;height:56px;object-fit:contain}
  .jz .row .nm{font-size:16px;font-weight:900;letter-spacing:-.01em;display:flex;align-items:center;gap:7px}
  .jz .row .tag{font-size:9.5px;font-weight:800;letter-spacing:.1em;color:var(--soft);border:1.5px solid #E4D3CF;border-radius:5px;padding:1px 5px}
  .jz .track{height:9px;background:var(--blush);border-radius:99px;margin-top:7px;overflow:hidden}
  .jz .fill{height:100%;background:var(--signal);border-radius:99px;transition:width .5s ease}
  .jz .row .sc{text-align:right;min-width:74px}
  .jz .row .sc .v{font-size:19px;font-weight:900;font-variant-numeric:tabular-nums;letter-spacing:-.03em}
  .jz .row .sc .w{font-size:11px;font-weight:700;color:var(--soft);font-variant-numeric:tabular-nums;margin-top:2px}
  .jz .vsrow{display:flex;align-items:center;gap:10px;padding:10px 16px;border-bottom:1.5px solid #F0DFDB;font-size:13.5px;font-weight:700}
  .jz .vsrow:last-child{border-bottom:0}
  .jz .vsrow img{width:36px;height:36px;object-fit:contain}
  .jz .vsrow .sco{font-weight:900;font-variant-numeric:tabular-nums;color:var(--signal);min-width:52px;text-align:center}
  .jz .who{display:flex;flex-wrap:wrap;gap:7px}
  .jz .chip{font-size:12px;font-weight:700;background:var(--paper);border:2px solid var(--ink);border-radius:999px;padding:5px 12px}
  .jz .chip b{font-variant-numeric:tabular-nums;color:var(--signal)}
  .jz .empty{padding:34px 20px;text-align:center;color:var(--soft);font-size:13.5px;font-weight:600;line-height:1.8}
  .jz .foot{display:flex;gap:10px;flex-wrap:wrap;margin-top:22px;align-items:center}
  .jz .admin{display:none;margin-top:14px;background:var(--paper);border:2.5px dashed #D9C4C0;border-radius:14px;padding:16px 18px;max-width:460px}
  .jz .admin.on{display:block}
  .jz .admin label{display:block;font-size:11px;font-weight:800;letter-spacing:.16em;margin-bottom:8px;color:var(--soft)}
  .jz .arow{display:flex;gap:8px;flex-wrap:wrap;align-items:center}
  .jz .admin input{
    flex:1 1 180px;font-family:inherit;font-size:15px;font-weight:700;padding:10px 12px;
    border:2.5px solid var(--ink);border-radius:11px;background:var(--ground);color:var(--ink);
  }
  .jz .admin input:focus{outline:3px solid var(--signal);outline-offset:2px}
  .jz .admin .gerr{margin-top:12px}
  .jz .admin .okmsg{margin-top:12px;font-size:12.5px;font-weight:800;color:var(--deep)}
  .jz .btn.danger{border-color:var(--signal);color:var(--deep);box-shadow:3px 3px 0 var(--signal);font-weight:800}
  .jz .warn{background:#FFF6E5;border:2px solid #E8C36A;border-radius:12px;padding:10px 14px;font-size:12.5px;font-weight:700;margin-bottom:16px}

  @media (max-width:640px){
    .jz .arena{grid-template-columns:1fr;gap:10px}
    .jz .vs{justify-self:center;padding:7px 16px}
    .jz .card{box-shadow:5px 5px 0 var(--ink);padding:16px 12px 14px}
    .jz .card img{width:min(52vw,150px);height:min(52vw,150px)}
    .jz .steps{grid-template-columns:1fr;gap:22px}
    .jz .step .sv{height:78px}
    .jz .how{padding:18px 16px 20px;box-shadow:5px 5px 0 var(--ink)}
    .jz .row{grid-template-columns:32px 44px 1fr auto;gap:9px;padding:11px 12px}
    .jz .row .av{width:44px;height:44px}
    .jz .card .key{display:none}
  }
  @media (prefers-reduced-motion:reduce){
    .jz *{animation-duration:.01ms !important;transition-duration:.01ms !important}
  }
</style>

<div class="jz">
<div class="inner">

  <div class="top">
    <div>
      <div class="eyebrow">JSCenter 精靈AI 吉祥物投票</div>
      <h1>大對決</h1>
    </div>
    <div class="tabs" role="tablist">
      <button id="tabVote" role="tab" aria-selected="true">對決</button>
      <button id="tabBoard" role="tab" aria-selected="false">戰績板</button>
    </div>
  </div>

  <!-- GATE -->
  <div class="panel on" id="pGate">

    <div class="how">
      <div class="howhead">
        <span class="badge">怎麼玩</span>
        <span class="sub">三步驟，不用學，看完就會</span>
      </div>
      <div class="steps">
        <div class="step">
          <div class="sn">1</div>
          <div class="sv" id="demo1"></div>
          <div class="st">畫面出現兩隻角色</div>
          <div class="sd">系統從 16 隻參賽角色裡隨機抽兩隻，一左一右放給你看。</div>
        </div>
        <div class="step">
          <div class="sn">2</div>
          <div class="sv" id="demo2"></div>
          <div class="st">點你比較喜歡的那隻</div>
          <div class="sd">直覺選就好，沒有標準答案。兩隻都無感的話，按「換一組」再抽。</div>
        </div>
        <div class="step">
          <div class="sn">3</div>
          <div class="sv" id="demo3"></div>
          <div class="st">選滿 10 次就完成</div>
          <div class="sd">系統自動換下一組，投滿 10 場結束，接著把畫面交給下一位同事。</div>
        </div>
      </div>
    </div>

    <div class="gate">
      <h2>先留個名字</h2>
      <p>每個人投 <b>10 場</b>，每輪隨機抽兩隻角色，選比較喜歡的那一隻就好。<b>同一個名字只能投一次</b>，所有人的票會合併統計。</p>
      <label for="who">你的英文名</label>
      <input id="who" maxlength="12" placeholder="請輸入英文名" autocomplete="off">
      <div class="privacy">
        <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.6" stroke-linecap="round" stroke-linejoin="round"><rect x="4" y="10" width="16" height="11" rx="2"/><path d="M8 10V7a4 4 0 0 1 8 0v3"/></svg>
        <span>名字只用來避免重複投票，<b>其他人看不到你投給誰</b>，名單僅管理員可查。放心選你真正喜歡的。</span>
      </div>
      <div class="acts">
        <button class="btn solid" id="go">開始投票</button>
      </div>
      <div class="gerr" id="gateErr"></div>
    </div>
    <div class="roster">
      <div class="rt">參賽角色 16 隻</div>
      <div class="strip" id="strip"></div>
    </div>
  </div>

  <!-- VOTE -->
  <div class="panel" id="pVote">
    <div class="meta">
      <span>第 <b id="mRound">1</b> / <b id="mRounds">10</b> 場</span>
      <span>全體 <b id="mAll">0</b> 票</span>
      <span>已完成 <b id="mVoters">0</b> 人</span>
    </div>
    <div class="arena">
      <button class="card" id="cardL"></button>
      <div class="vs">VS</div>
      <button class="card" id="cardR"></button>
    </div>
    <div class="under">
      <button class="btn ghost" id="skip">兩個都普通，換一組</button>
      <button class="btn ghost" id="undo">收回上一票</button>
    </div>
    <div class="hint">鍵盤：按 <b>1</b> 選左邊 · 按 <b>2</b> 選右邊 · 按 <b>0</b> 換一組（換組不佔場次）</div>
  </div>

  <!-- DONE -->
  <div class="panel" id="pDone">
    <div class="gate">
      <h2>10 場投完了，謝謝</h2>
      <p>你的選擇已經記進共用結果。同一個名字不能再投第二次，把工具傳給下一位吧。</p>
      <div class="mysum" id="mySum"></div>
      <div class="acts">
        <button class="btn solid" id="toBoard">看戰績板</button>
        <button class="btn ghost" id="handOff">換下一個人投</button>
      </div>
    </div>
  </div>

  <!-- BOARD -->
  <div class="panel" id="pBoard">
    <div id="warn"></div>
    <div class="stats" id="stats"></div>
    <div class="sect">排行榜</div>
    <div class="board" id="rank"></div>
    <div class="sect">難分高下</div>
    <div class="board" id="close"></div>
    <div id="votersWrap" style="display:none">
      <div class="sect">誰投了票（僅管理員可見）</div>
      <div class="who" id="voters"></div>
    </div>
    <div class="foot">
      <button class="btn" id="refresh">重新整理數據</button>
      <button class="btn ghost" id="adminToggle">管理</button>
    </div>
    <div class="admin" id="admin">
      <div id="lockRow">
        <label for="pw">管理密碼</label>
        <div class="arow">
          <input id="pw" type="password" autocomplete="off" placeholder="輸入密碼才能清除紀錄">
          <button class="btn" id="pwGo">解鎖</button>
        </div>
        <div class="gerr" id="pwErr"></div>
      </div>
      <div id="dangerRow" style="display:none">
        <div class="okmsg" style="margin:0 0 12px">已解鎖，以下動作無法復原。</div>
        <div class="arow">
          <button class="btn danger" id="clearMine">清除我的票</button>
          <button class="btn danger" id="clearAll">清除全部紀錄</button>
        </div>
      </div>
    </div>
    <p class="note" style="margin-top:14px">評分採用 Elo 制（起始 1500）：贏過排名高的角色加分較多，所以就算場次不一樣多也能公平比較。</p>
  </div>

</div>
</div>

<script>
const IMAGES = {"a01":"data:image/png;base64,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","a02":"data:image/png;base64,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","a03":"data:image/png;base64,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","a04":"data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAALAAAACwCAMAAACYaRRsAAAA/1BMVEX34eFdXV2ioqL5q6vc1dUtJyf0mpz67e345ebzb3HmPEKhJShfGhvyoKLvY2aura3yoqTeJCrynh31fYB1dXX9BAToUy72cpvoZGekpKToYWWucHCvAACnp6ftfoH8pMj8vsAA//9yGRl///+9wMA/Pz95eXmQZmaq////AP/tf4L3v8L/vsD//7/jMTUAAAD+/v4JCQnhKjD+/v7qRkv15+fwZ2vxdXjsVVn2h4r71tfVKS74p6kVFRX5yMn5trgAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAACg+oyJAAAAQHRSTlMY/vwJ7f7xXqMJ/v7/oO8MYfv/+wUC/waknF4EBV+ZF5EBAwL/CKD/AwFkaf8E/gD+/vwF/vz9/f79/fz9/vz8Z0TBIgAAD+9JREFUeNrNXQt3o7gOdgKxIW0evWmnM7OPu3f3vh84tXlD4P//qysZaIFAMCHToLNntklr/CHLsixLMuEjiXDimeayItP0jpb6xbPc9bWRkhAp+U2IjG3wzHeLJi2Xf/9mWYh6J5/Pni93u2d+QxoN+G/8efHWpBWCNn9h+KwGl59l8XjCgOBHeQ/AO75brt5Ob21aLT0LBr4OCn8EYSA762jCb+8GmJiLtw46rRZLj9Qf+AwATcAKYrM6Lb6hON0BsPxdksXqrRPyYmkykNryD3ec4excrFY4HncDzH/ifNnJYoSMiItnwlRDvO+vtrwbYJj35vKtjxbLYnLB5CM1uADYuhtgEExz1Y/YJKiQQdSb47C816TjoGuJ1c/i08JkoHtBlyxO8wCM3ZJvq1MvYpx4nLXk/OTdD3Cli3tZ/I205QF0nsme7wdY7pi56BUKGP0zVX1a/MJvs0JfCViS5eLCvPPaA7BaMr67H2Ds27sw75bH9tssjkzeE7CU0upnMax4q/Y3FnkuJNiQxjvJK2zO6wAji63+ebdor92LpWryAtR60MvLSNDk6rGRv/QiXrWUHsiIMuOQu+2FfiybRwCWBG1FMCGJrRqyY69J0VLSSxOb2tiMWw1i6sm2QcgtAUNnhm3btdGET4DcuqTb3sGj1mD8Z2zG2H6fZ2lKFaVpHtM92vZKtg15I8D2u/4kFVVfmEsdxAtK1FsbdhbTwBU1csJDmh9Ngyib1Ja3FAncfB5jIO9YmunP3LbM/iX6Q2UQNUezaOs6HbR2t1F61F64LwI2gCsodqYJI7jdBkHg+0FwiLZb+GyaFpcgFafLcE0TpB3a+75bMLcOtuSzGwYRNSUK824CYKJmNLE2aR4d/G34MZju1g+iKE83e+v410WvdoM90/IbbD5Zlke+08Lagu0e6K9qChoDSqMPsETeSpglmyyqkLYYI9ZBmoNYwh6oOcnKHd5i8c0EtpF9GvWDfX9kIsI83zNA+yKv5LCUzEuD8FIvzjoMaArbtlNJAPNUyoJ3VNt+Kw5cR5PcKGZDWpn0f22Zke+unX7mFFx3Q5/CVhP4jP6J923R8qhmvpWiKGnBRWHeBqb5B7+klUmn3rU5sza0kIWhXlA5BVta+a0q3bz0fsaHBGEidBmMD3Oj1CIoySMA41xjVhw5T5pdgfyt/TTzjkheKRMLE+ZrHIjEGUXiyU03jPXLKunYAUlpUOqIcR05YaQgV6YwqF8rX497SPmoMIvJX/pk+QywbYCRQMNLsts9mDABowwQl4BXyyxYO1cBhsmXEVgEpA5gaaOa34oregI959PsWLoAVv+I3MS5iuBBBwpS8ZMcBgwfWRZdA7foyfVTWsy6x4fkyqeoBwHibkEmbflluZ8415MIg0fF4IcpT3GcxE09JjvsC9JSECwLhTONkscV4H2a+BRYR70Pz2I3YNDXwF9nGmCYfsnD40T+FstI5FnnCpk09C9Lg2Qqg5HH0/EqyDRmXbOsLr/BkzMjEhHIcUsqSM2NykxfOLOidXBkLRaTd/4S5h2cmQEWbr7nRidgg8AmRswMLy56G2Dx/84Bowt1488OMIoxrnlGG7CEjQkscM4MSUQxkaQNGL7yqDtPwC5FVdECbHAS+4kzS0pCNN2agKVBrGCeDMaJ51uwgZc1wGArW+Zc8SLirOZmIYUNvKfOfAGL4FfYWHwANviLRd35AgaKrPd4C6JUhJknM4brJFH6rosVh/kmmDN/QbVtiXy1K8DwwzacNWDYx+SVaiMYkDM7K+2cxZHNX0vABjcy/8mZObkWK/yaBMwIFrkz5zCoMNh8lIA5O85dIhDwYUPUkQJuPOPZMxgpL5Y7WKVZeoULrPJxCzHs4Ww3GtXmXRenpkSjjRhyH411/KH33Q3xvANPPULX0ei/OMso2gT+VjmeR3nvDhu1ZACH/x044/x+ePBzoHkWm54Xx1lOg9AdlEHl+E6zOPZUozTyXdcZ0bHwKSwesPW0+feRvpN1GOVx4QwuyYvTQziglnyatdrk1HfHTLtIHbfB5p6O8YoKJ2z1XPaf0f6jAeEGrVes3nMEr5IgxkVj3GYZj6fyDriq+zTohKy8sHF3m2MWbXUhi20KiwYCpvqz3AnTHrhIcZeRiu+Y9bc55r6mJIsQlmcEvNHfLa/9/HiJvHTbIb297C2ZfNCTZOH6NhhqRN+0BMs/Ow4Q8qvFl0tj8j4wWhSazJZEftVcmIUzjFchFtoyVA1MpLVyJS46jAn/utUTIcfXwAuIwxpidCpotIkDHcTCzRn/M3DY1ZT5XAcvyPHH88Q68rQaxYEOgnW6B8Cmpgi79KhH9QH2Y81Geai1dOy5QY6RnvEe6PZ9zKpJARNOt42nMfFAKPfEJp4Oh8FuyY/alFadawpE8ZaD2lg42+/cJrEe4CjWBxwrawo0xIiXPA7buMC170QXcJgdx3YuHOqNaJNpSDEa8VqAQQWP6fuYKQPBHfWSGu5eITIAnOkAdjtnD6b4YIhEZ+eia5r2tkBBCocBp7oc7pIITyVoYBCK1zG+YKOdSYS37G8BNAxEH7B/3oP5HuizWizPuOXjutT6cllrYXYABrt8CAfVA9y1YNVD8k9niD3QE2FLIparSy1wqoaD4Tr0Nz3A5yKsIntOaoBXKvyk9fvIbY+KinpcqRYnFYB3vtptBwFHGz3AZwrVW55U7pEJk2iBnFu0hgAWrqZigTc81Vusll7vCjkd8JmdhmEyVZde8eFssYvaLU5VCxD/LhYPIpkAeFFnKrK7zWIwZqImg+tM9RYqCPpM8Af12rWAUYJrPMUonxbD8nDdsO5af7I8b6EN+BglVwGu9Vew7yJglIjaILQeoAm4EAnvMJ7D2H1t0qAUtwCnTZFAqan/hbc4F3tdGSbDO44zLaEANz+3Zj1MukMdMIxBQ/UtrwfMvw6v4W1DvM1R/NycdbSph1FoGiLQBVhTrRENwO3tURuweQYYtkn1le4c8OkccB5qclhjm9+yLgc57KEtkY0EPGhfwtK80XOkiNZmsgtwQ4bBVIT13Lsgwx2Ao2FPDho/Oq6qtuXVCbg550TDYkItMcRhz9czL/mGjjbXTLBgzKap2fiMmzrY0jVkYtEYgvYTUIRdTcBWqrGpa8kE7Buan/9qNvsu/B71v2gZ7e0nlDvXAZHIFeDc0TEwR2zqPFrsmoMRO20dBjslYE8DsKZjrTJsy105HfGSWidDMQC22SbU8GE4dEzffVaepg+x1y+xYTYeymidIvnaXhFUEcUBnqvt+tHxBsIwo+dH+5xOVyJj9Gl/+fJljHPNi1wdwMFeviJgqued1WNXHKydL38CAsjaop/quH3QeykN/aNbPed0DFaEwouQ4bFaiHWcrUpP/odj5h2LNdMBNBCj27QBWOecQTMqXHngAfALi3UDaFxqDvEXj2MbgNdDiDuPnroBx+qMw5aGrxt/4F6eeZlfOG8KxF+qw598qiu7Mss9xiXhr9yOQt18rHXQv+S9H8QKVBJqzpUnSVEvk738oJ0Mtt4yYgNgQ5J8q3/YXKYcdXbdDIyoHwmmnSPjZVT75BYPrH9WB4tEzyFYg0zPTrq9OI/Cy7KUtt/TMzPqr/W7FSE11FkzptOOi3VeN2MJikCCoa7d8JDW3tPL0iBcj+lV+Hlxmm+/SDIq0K6MLQkizKWmNApUTEqSDLVZV21SGkXB1h0ZkpJgvIRRhTL644NogGmKqk/t57fe4OHxAdNR1qrN2hkd9QMizKRtFMGi0qTXBIvWo42Sh2Z2TDu95+FR5VNdGaGkJOKrirok6j+tXcdFenhs5HdhAtXb40cGVYIpYI/JhJhfEVCpgpQ4ly820bCJLwsYAFo9Jg28KqdO9QXsXk3NWBORJUv2YoT294lJMskD+tdLgAW+t/KbBKRFpdg9TopRTnKTfwCWOhu7AZEoWKqoSAFcFZCBSnZPiEjF/Zb1UooEBmGybD0NcFKgRICrMsXysZ4Bv5qWYiccui/KORR5HLbch9MRr5r46t9MzQgUTlZFtxaAwQCaHDHaEl1UxQ8oD8D0h8l43T0pkher1B52i0wZBRAI4RXKNlEyPT3f0vVfuF3PRXoZaQB10pPzlCiCH4oJpv4nHPxmIuD0z/K1np5mj7QnPpkSP/4I2q8SWOl8UyOEuwU7QtYBgz3hpbNNPhE+rSeelNkRVj7b9B5BY4wTbeSEwhTcRGKuQpGb8oO170mhVjZPDgsn2JBKhGuADbaZp0wI9LI28ukqRWGkc8yPEI5v1uogNDLH4zmqYlg09u2c0LJ2hyT+DFmc+F493b1Z/WBmxQRKdwSr15WrAzaItZ0dg5+iuCNz/EMXBzPTxSDBRUpPF2ADt88zkwmRWlIaPSVHJH8l89LFwgk3rdrbzWoTr3w/K12crP+77ymIUc07Zs5IF6s1g1wCjO74aD6IhZ8SaVyspGRwGc9GF2M680eOew9gQ7LZFJpIUsolGSiudRPP4G34K/zMOi95SM6rrVmZOw+ByBnfycHyZZJMd7TdRB7AhiCDxbUKRxv5barf6gb8XW/3nBtaNQMJN/LtvTVFEsGEM/SKHEqDeNGd+euEXROuF7CU5p2L/rixJfnzXzTrXu44x7iaOzJ4m1lkRKFOVCb33PMLP7fIpZqnHffGGMwL7oQYk66sMYU6y+LnLL5XEYdQye/IYrM7Lll6j7oesCB7IA/2WMCqACbdJp/NZOHS2JJ8ZHXcqkTj/rPLFWGdXdO6XCf7wu9gv/TZxVNCsHd+urqGtsF3+890BWFmOpN8oFz5Je4b/I/s03zGQoRpxtRZwNVl1YlBrDhyPwMy9OEfLIu/GNPqwMP2I/Y/YeIJxw1ywrnGPQwXAb/gCH33f7hxLFRRZ65VbJ8M3tAjvfzHzjyRuLQom32LuwwkIZZFffHDlhCAG6QWXtZh3+4+Dpb7P2gJEcINg8zU5K4uYLSE6I8RZOEcYoZgtW890QAMW6t/sj2Nbi4WwF5K1fUFI25p0RKJnSplnwZOcjudLMSTe/j6GysK3d76ThlJDE5MvFPjuqCzc7QCaytRYOwr+VG39khpWHF0M6eQTz1TXnfbnPadaWBy7uM8CCdyGVpjTK9y/BryhwFWYoGivP8VK3mJp/egxBHBifiHiRvlmz1j8hq4Iy9ykgSvGpKmudkGeGcLhn2qamauOwy7vD3GjyJqkuLo9TPu9pJSLUjEy1IViAvkhurf/ghiUVWjcl0/yvGCHsOW114lOxrwy7/KFZvgdWL23jtaNtDew0JxYCd18Lm8mieg8cYur0C6Gu9VVxaS+rKv7oRV9+Ww/f57mlEUcPGEhP8KZelSdcnUnpXlmcmEqwCvvIxMKgYDZ38vLs6q3oBZ1maDslJRcIjoZrOprvGyDWPitcKETyMY213pCIdXKHBbxzjLcqAMSwQejyXCV4MYfDL9H9o8IqrbWQn8AAAAAElFTkSuQmCC","a05":"data:image/png;base64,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","a06":"data:image/png;base64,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","a07":"data:image/png;base64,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","a08":"data:image/png;base64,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","a09":"data:image/png;base64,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","a10":"data:image/png;base64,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","b01":"data:image/png;base64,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","b02":"data:image/png;base64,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","b03":"data:image/png;base64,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","b04":"data:image/png;base64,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","b05":"data:image/png;base64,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","b06":"data:image/png;base64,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"};
const CHARS = [
  {id:'a01', name:'小鳥',       gen:'第一版'},
  {id:'a02', name:'泡泡',       gen:'第一版'},
  {id:'a03', name:'狐狸',       gen:'第一版'},
  {id:'a04', name:'蘋果',       gen:'第一版'},
  {id:'a05', name:'客服對話框', gen:'第一版'},
  {id:'a06', name:'熊貓',       gen:'第一版'},
  {id:'a07', name:'綿羊',       gen:'第一版'},
  {id:'a08', name:'螃蟹',       gen:'第一版'},
  {id:'a09', name:'水母',       gen:'第一版'},
  {id:'a10', name:'毛帽小子',   gen:'第一版'},
  {id:'b01', name:'番茄',       gen:'第二版'},
  {id:'b02', name:'狐蒙',       gen:'第二版'},
  {id:'b03', name:'雲朵章魚',   gen:'第二版'},
  {id:'b04', name:'燈泡',       gen:'第二版'},
  {id:'b05', name:'星星',       gen:'第二版'},
  {id:'b06', name:'黑貓',       gen:'第二版'}
];
const BY = Object.fromEntries(CHARS.map(c => [c.id, c]));
const TOTAL_PAIRS = CHARS.length * (CHARS.length - 1) / 2;
const PREFIX = 'jzmascot1:';
const ROUNDS = 10;
const ADMIN_PW = 'shane_chen_jinz';
let unlocked = false;

let me = { key:null, name:'', votes:[] };
let all = [];              // {voter, name, a, b, w, t}
let current = null;        // {l, r}
let busy = false;
let storageOK = true;

const $ = id => document.getElementById(id);

/* ---------------- storage ---------------- */
function safeKey(raw){
  const s = raw.trim().toLowerCase();
  let h = 5381;
  for (let i=0;i<s.length;i++) h = ((h*33) ^ s.charCodeAt(i)) >>> 0;
  return PREFIX + h.toString(36) + s.replace(/[^a-z0-9]/g,'').slice(0,6);
}
let saveTimer = null;
async function saveMine(){
  if (!storageOK || !me.key) return;
  try {
    await window.storage.set(me.key, JSON.stringify({name:me.name, votes:me.votes}), true);
  } catch(e){ storageOK = false; }
}
function queueSave(){
  if (saveTimer) clearTimeout(saveTimer);
  saveTimer = setTimeout(saveMine, 700);
}
async function loadAll(){
  all = [];
  if (!storageOK) { all = me.votes.map(v => ({...v, voter:me.key, name:me.name})); return; }
  try {
    const res = await window.storage.list(PREFIX, true);
    const keys = (res && res.keys) || [];
    for (const k of keys){
      try {
        const r = await window.storage.get(k, true);
        if (!r) continue;
        const rec = JSON.parse(r.value);
        (rec.votes||[]).forEach(v => all.push({...v, voter:k, name:rec.name||'匿名'}));
      } catch(e){}
    }
  } catch(e){ storageOK = false; all = me.votes.map(v => ({...v, voter:me.key, name:me.name})); }
}

/* ---------------- pairing ---------------- */
function allPairs(){
  const out = [];
  for (let i=0;i<CHARS.length;i++)
    for (let j=i+1;j<CHARS.length;j++) out.push([CHARS[i].id, CHARS[j].id]);
  return out;
}
const PAIRS = allPairs();
const pkey = (a,b) => [a,b].sort().join('|');

const skipped = new Set();
function nextPair(){
  const seen = new Set(me.votes.map(v => pkey(v.a, v.b)));
  const mine = {};
  me.votes.forEach(v => { mine[v.a]=(mine[v.a]||0)+1; mine[v.b]=(mine[v.b]||0)+1; });
  const gp = {};
  all.forEach(v => { const k = pkey(v.a, v.b); gp[k] = (gp[k]||0)+1; });
  let pool = PAIRS.filter(p => { const k = pkey(p[0],p[1]); return !seen.has(k) && !skipped.has(k); });
  if (!pool.length) pool = PAIRS.filter(p => !seen.has(pkey(p[0],p[1])));
  if (!pool.length) pool = PAIRS.slice();
  let best = null, bestScore = Infinity;
  for (const p of pool){
    // 先補全體最少人比過的配對，再讓自己這 10 場的角色出場平均
    const s = (gp[pkey(p[0],p[1])]||0) * 4 + (mine[p[0]]||0) + (mine[p[1]]||0) + Math.random() * 0.9;
    if (s < bestScore){ bestScore = s; best = p; }
  }
  const flip = Math.random() < 0.5;
  current = flip ? {l:best[0], r:best[1]} : {l:best[1], r:best[0]};
}

/* ---------------- render vote ---------------- */
function cardHTML(id, k){
  const c = BY[id];
  return `<span class="key">${k}</span>
    <img src="${IMAGES[id]}" alt="${c.name}">
    <span class="nm">${c.name}</span>
    <span class="gen">${c.gen}</span>
    <span class="seal"><span>選它</span></span>`;
}
function renderVote(){
  if (!current) nextPair();
  $('cardL').className = 'card'; $('cardR').className = 'card';
  $('cardL').innerHTML = cardHTML(current.l, '1');
  $('cardR').innerHTML = cardHTML(current.r, '2');
  const n = me.votes.length;
  $('mRound').textContent = Math.min(n + 1, ROUNDS);
  $('mRounds').textContent = ROUNDS;
  $('mAll').textContent = all.length;
  $('mVoters').textContent = new Set(all.map(v => v.voter)).size;
  $('undo').style.display = n ? '' : 'none';
}

async function vote(side){
  if (busy || !current) return;
  busy = true;
  const win = side === 'l' ? current.l : current.r;
  (side === 'l' ? $('cardL') : $('cardR')).classList.add('picked');
  (side === 'l' ? $('cardR') : $('cardL')).classList.add('dropped');
  const rec = { a:current.l, b:current.r, w:win, t:Date.now() };
  me.votes.push(rec);
  all.push({...rec, voter:me.key, name:me.name});
  queueSave();
  setTimeout(() => {
    busy = false;
    if (me.votes.length >= ROUNDS){ finish(); return; }
    nextPair(); renderVote();
  }, 520);
}
function skipPair(){
  if (busy || !current) return;
  skipped.add(pkey(current.l, current.r));
  nextPair(); renderVote();
}
function finish(){
  if (saveTimer) clearTimeout(saveTimer);
  saveMine();
  $('mySum').innerHTML = me.votes
    .map(v => `<img src="${IMAGES[v.w]}" alt="${BY[v.w].name}" title="${BY[v.w].name}">`).join('');
  show('done');
}
function undo(){
  if (busy || !me.votes.length) return;
  const gone = me.votes.pop();
  const i = all.findIndex(v => v.voter === me.key && v.t === gone.t);
  if (i > -1) all.splice(i, 1);
  queueSave();
  skipped.delete(pkey(gone.a, gone.b));
  current = {l:gone.a, r:gone.b};
  renderVote();
}

/* ---------------- scoring ---------------- */
function compute(){
  const s = {};
  CHARS.forEach(c => s[c.id] = {elo:1500, w:0, l:0, n:0});
  const sorted = all.slice().sort((x,y) => (x.t||0) - (y.t||0));
  for (const v of sorted){
    const win = v.w, lose = (v.w === v.a) ? v.b : v.a;
    if (!s[win] || !s[lose]) continue;
    const ew = 1 / (1 + Math.pow(10, (s[lose].elo - s[win].elo) / 400));
    s[win].elo  += 32 * (1 - ew);
    s[lose].elo += 32 * (0 - (1 - ew));
    s[win].w++; s[lose].l++; s[win].n++; s[lose].n++;
  }
  return s;
}

/* ---------------- render board ---------------- */
function renderBoard(){
  const s = compute();
  const voters = {};
  all.forEach(v => { voters[v.voter] = voters[v.voter] || {name:v.name, n:0}; voters[v.voter].n++; });
  const seenPairs = new Set(all.map(v => pkey(v.a, v.b)));

  const avg = g => {
    const list = CHARS.filter(c => c.gen === g);
    return Math.round(list.reduce((a,c) => a + s[c.id].elo, 0) / list.length);
  };

  $('warn').innerHTML = storageOK ? '' :
    `<div class="warn">目前無法連上共用儲存空間，只會顯示你這一次的投票結果。</div>`;

  $('stats').innerHTML = [
    ['總票數', all.length],
    ['投票人數', Object.keys(voters).length],
    ['配對覆蓋', all.length ? seenPairs.size + '/' + TOTAL_PAIRS : '0/' + TOTAL_PAIRS],
    ['第一版 均分', all.length ? avg('第一版') : '—'],
    ['第二版 均分', all.length ? avg('第二版') : '—']
  ].map(([l,n]) => `<div class="stat"><div class="n">${n}</div><div class="l">${l}</div></div>`).join('');

  const ranked = CHARS.slice().sort((a,b) => s[b.id].elo - s[a.id].elo || s[b.id].w - s[a.id].w);
  $('rank').innerHTML = all.length ? ranked.map((c, i) => {
    const d = s[c.id];
    const rate = d.n ? Math.round(d.w / d.n * 100) : 0;
    return `<div class="row${i === 0 ? ' top1' : ''}">
      <div class="rk">${String(i+1).padStart(2,'0')}</div>
      <img class="av" src="${IMAGES[c.id]}" alt="">
      <div>
        <div class="nm">${c.name}<span class="tag">${c.gen}</span></div>
        <div class="track"><div class="fill" style="width:${d.n ? rate : 0}%"></div></div>
      </div>
      <div class="sc"><div class="v">${Math.round(d.elo)}</div>
      <div class="w">${d.w}勝 ${d.l}敗 · ${d.n ? rate + '%' : '未上場'}</div></div>
    </div>`;
  }).join('') : `<div class="empty">還沒有人投票。<br>切到「對決」開始第一場。</div>`;

  // closest matchups
  const pm = {};
  all.forEach(v => {
    const k = pkey(v.a, v.b);
    pm[k] = pm[k] || {n:0, c:{}};
    pm[k].n++; pm[k].c[v.w] = (pm[k].c[v.w] || 0) + 1;
  });
  const close = Object.entries(pm)
    .filter(([,d]) => d.n >= 2)
    .map(([k,d]) => {
      const [x,y] = k.split('|');
      const cx = d.c[x] || 0, cy = d.c[y] || 0;
      return {x, y, cx, cy, n:d.n, gap:Math.abs(cx - cy) / d.n};
    })
    .sort((a,b) => a.gap - b.gap || b.n - a.n)
    .slice(0, 5);
  $('close').innerHTML = close.length ? close.map(m => `
    <div class="vsrow">
      <img src="${IMAGES[m.x]}" alt=""><span>${BY[m.x].name}</span>
      <span class="sco">${m.cx} – ${m.cy}</span>
      <span>${BY[m.y].name}</span><img src="${IMAGES[m.y]}" alt="">
    </div>`).join('')
    : `<div class="empty">同一組配對被投過 2 次以上，才會出現在這裡。</div>`;

  const vlist = Object.values(voters);
  $('votersWrap').style.display = unlocked ? '' : 'none';
  if (unlocked){
    $('voters').innerHTML = vlist.length
      ? vlist.sort((a,b) => b.n - a.n)
          .map(v => `<span class="chip">${v.name} <b>${v.n}</b></span>`).join('')
      : `<span class="note">還沒有人投票。</span>`;
  }
}

/* ---------------- tabs ---------------- */
function show(which){
  $('pGate').classList.toggle('on', which === 'gate');
  $('pVote').classList.toggle('on', which === 'vote');
  $('pDone').classList.toggle('on', which === 'done');
  $('pBoard').classList.toggle('on', which === 'board');
  $('tabVote').setAttribute('aria-selected', which !== 'board');
  $('tabBoard').setAttribute('aria-selected', which === 'board');
}

/* ---------------- boot ---------------- */
function gateError(msg){
  const el = $('gateErr');
  el.innerHTML = msg;
  el.classList.toggle('on', !!msg);
}
async function start(name){
  if (!name){ gateError('請輸入英文名，戰績板要靠它分辨是誰投的。'); $('who').focus(); return; }
  gateError('');
  const key = safeKey(name);
  let existing = null;
  try {
    const r = await window.storage.get(key, true);
    if (r) existing = JSON.parse(r.value);
  } catch(e){ /* 查不到就是還沒投過 */ }
  if (existing && (existing.votes||[]).length){
    gateError('「' + (existing.name || name) + '」已經投過 ' + existing.votes.length +
              ' 場了，一個名字只能投一次。<br>換個名字，或到戰績板看結果。');
    return;
  }
  me = { key, name, votes: [] };
  skipped.clear();
  await loadAll();
  nextPair(); renderVote(); show('vote');
}
function handOff(){
  me = { key:null, name:'', votes:[] };
  skipped.clear();
  $('who').value = ''; gateError('');
  show('gate'); $('who').focus();
}

$('strip').innerHTML = CHARS.map(c => `<img src="${IMAGES[c.id]}" alt="${c.name}">`).join('');
$('demo1').innerHTML =
  `<img src="${IMAGES.a04}" alt=""><span class="minivs">VS</span><img src="${IMAGES.b02}" alt="">`;
$('demo2').innerHTML =
  `<span class="tapwrap"><span class="ring"></span><img src="${IMAGES.b02}" alt=""><span class="tag2">選它</span></span>`;
$('demo3').innerHTML =
  `<span class="dots">${[...Array(10)].map((_, i) => `<i class="${i < 4 ? 'f' : ''}"></i>`).join('')}</span>`;
$('go').onclick = () => start($('who').value.trim());
$('who').addEventListener('keydown', e => { if (e.key === 'Enter') start($('who').value.trim()); });
$('handOff').onclick = handOff;
$('toBoard').onclick = async () => { show('board'); await loadAll(); renderBoard(); };
$('cardL').onclick = () => vote('l');
$('cardR').onclick = () => vote('r');
$('skip').onclick = skipPair;
$('undo').onclick = undo;
$('tabVote').onclick = () => show(!me.key ? 'gate' : (me.votes.length >= ROUNDS ? 'done' : 'vote'));
$('tabBoard').onclick = async () => { show('board'); await loadAll(); renderBoard(); };
$('refresh').onclick = async () => { await loadAll(); renderBoard(); };
$('adminToggle').onclick = () => {
  const el = $('admin');
  el.classList.toggle('on');
  if (el.classList.contains('on') && !unlocked) $('pw').focus();
};
function pwCheck(){
  if ($('pw').value === ADMIN_PW){
    unlocked = true;
    $('lockRow').style.display = 'none';
    $('dangerRow').style.display = '';
    renderBoard();
  } else {
    $('pwErr').innerHTML = '密碼不對，紀錄不會被清掉。';
    $('pwErr').classList.add('on');
    $('pw').select();
  }
}
$('pwGo').onclick = pwCheck;
$('pw').addEventListener('keydown', e => { if (e.key === 'Enter') pwCheck(); });

// 兩段式確認：第一次點變成「再按一次」，4 秒沒動作就還原
function arm(btn, label, run){
  let armed = false, timer = null;
  btn.onclick = async () => {
    if (!unlocked) return;
    if (!armed){
      armed = true; btn.textContent = '再按一次確認';
      timer = setTimeout(() => { armed = false; btn.textContent = label; }, 4000);
      return;
    }
    clearTimeout(timer); armed = false; btn.textContent = label;
    await run();
  };
}
arm($('clearMine'), '清除我的票', async () => {
  if (!me.key) return;
  if (storageOK){ try { await window.storage.delete(me.key, true); } catch(e){} }
  me = { key:null, name:'', votes:[] };
  await loadAll(); renderBoard();
});
arm($('clearAll'), '清除全部紀錄', async () => {
  if (storageOK){
    try {
      const res = await window.storage.list(PREFIX, true);
      for (const k of ((res && res.keys) || [])){ try { await window.storage.delete(k, true); } catch(e){} }
    } catch(e){}
  }
  me = { key:null, name:'', votes:[] }; all = [];
  renderBoard();
});
document.addEventListener('keydown', e => {
  if (!$('pVote').classList.contains('on')) return;
  if (e.key === '1') vote('l');
  if (e.key === '2') vote('r');
  if (e.key === '0') skipPair();
});
</script>
