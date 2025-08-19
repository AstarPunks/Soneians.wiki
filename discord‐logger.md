# 完成版

```
(() => {
  /******************************************************************
   * Discord Logger (Daily HTML append, safe + draggable GUI)
   * - File System Access API (Chrome/Edge/Braveの設定次第)
   * - ゼロバイト対策・直列化・検証/ロールバック
   * - GUIドラッグ移動/位置保存
   * - 取りこぼし回収・再起動後の継続
   ******************************************************************/

  /* -------------------- Safe Storage Wrappers -------------------- */
  const safeLocal = (typeof window !== 'undefined' && window.localStorage) ? window.localStorage : {
    getItem: () => null, setItem: () => {}, removeItem: () => {}
  };
  const safeSession = (typeof window !== 'undefined' && window.sessionStorage) ? window.sessionStorage : {
    getItem: () => null, setItem: () => {}, removeItem: () => {}
  };

  /* -------------------- Channel / URL basics --------------------- */
  const parts = location.pathname.split('/').filter(Boolean);   // ["channels", "<guild>", "<channel>", ...]
  const guildPart  = parts[1] || '@me';
  const channelId  = parts[2] || '';
  const baseUrl    = `${location.origin}/channels/${guildPart}/${channelId}`;
  const CH_KEY     = `discLogger:${guildPart}:${channelId}`;

  /* --------------------------- Utils ----------------------------- */
  const esc = s => (s||'').replace(/[&<>]/g, m => ({'&':'&amp;','<':'&lt;','>':'&gt;'}[m]));
  const txt = el => (el ? (el.innerText || el.textContent || '').trim() : '');
  const sleep = ms => new Promise(r=>setTimeout(r,ms));
  const toAbs = src => { try { return new URL(src, location.origin).href; } catch { return src; } };

  const dateJST = (iso) => {
    const d = iso ? new Date(iso) : new Date();
    // YYYY-MM-DD
    const y = d.toLocaleString('ja-JP', { timeZone:'Asia/Tokyo', year:'numeric' });
    const m = d.toLocaleString('ja-JP', { timeZone:'Asia/Tokyo', month:'2-digit' });
    const day = d.toLocaleString('ja-JP', { timeZone:'Asia/Tokyo', day:'2-digit' });
    return `${y}-${m}-${day}`;
  };
  const yyyymmdd = (iso) => dateJST(iso).replace(/-/g, '');

  // 比較用 BigInt セーフ関数
  const cmpId = (a, b) => {
    if (!a || !b) return 0;
    try { const A=BigInt(a), B=BigInt(b); return A < B ? -1 : A > B ? 1 : 0; }
    catch {
      // フォールバック: 桁→文字列比較
      if (a.length !== b.length) return a.length < b.length ? -1 : 1;
      return a < b ? -1 : a > b ? 1 : 0;
    }
  };

  /* --------- Filename rule (special mapping for your channel) ---- */
  const niceNameForChannel = () => {
    if (channelId === '1260952178604904522') return 'soneians-general';
    return `discord_${guildPart}_${channelId}`;
  };
  const fileNameFor = (ymd) => `${niceNameForChannel()}-${ymd}.html`;

  /* ---------------------- Renderers (HTML) ----------------------- */
  const renderMediaTag = (el) => {
    if (el.closest('[class*="reactions"]')) return ''; // exclude reactions strip
    const tag = el.tagName.toLowerCase();

    if (tag === 'video') {
      const src = el.getAttribute('src') || el.querySelector('source')?.getAttribute('src') || '';
      if (!src) return '';
      const abs = /^https?:|^data:/.test(src) ? src : toAbs(src);
      return `<div class="media-wrap">
        <video class="gif-video" src="${abs}" loop autoplay muted playsinline controls></video>
      </div>`;
    }

    if (tag === 'img') {
      const cls = (el.getAttribute('class') || '').toLowerCase();
      const isEmoji   = cls.includes('emoji');
      const isSticker = !!el.closest('[class*="sticker"], [class*="Sticker"]');

      let src = el.getAttribute('src') || el.src || '';
      const isRelative = !!src && !/^https?:|^data:|^\/\//.test(src);

      // App内資産の絵文字は文字にフォールバック
      if (isEmoji && (!src || src.startsWith('/assets/'))) {
        const ch = el.getAttribute('alt') || el.getAttribute('aria-label') || '';
        return ch ? `<span class="emoji-fallback">${esc(ch)}</span>` : '';
      }
      if (!src) return '';
      if (isRelative) src = toAbs(src);

      const isGifLike = /\.gif($|\?)/i.test(src) || /format=gif/i.test(src);
      const useClass = isSticker ? 'sticker-img' : (isEmoji ? 'emoji-img' : (isGifLike ? 'gif-img' : 'msg-img'));
      const alt = esc(el.getAttribute('alt') || '');

      return `<a href="${src}" target="_blank" rel="noopener" class="media-wrap">
        <img src="${src}" alt="${alt}" class="${useClass}">
      </a>`;
    }
    return '';
  };

  const renderNode = (node) => {
    if (!node) return '';
    if (node.nodeType === Node.TEXT_NODE) return esc(node.textContent || '');
    if (node.nodeType !== Node.ELEMENT_NODE) return '';
    const tag = node.tagName.toLowerCase();

    if (tag === 'pre') {
      const code = node.querySelector('code');
      const body = code ? code.innerText : node.innerText;
      return `<pre class="code-block"><code>${esc(body)}</code></pre>`;
    }
    if (tag === 'code' && node.parentElement?.tagName.toLowerCase() !== 'pre') {
      return `<code class="inline-code">${esc(node.innerText)}</code>`;
    }
    if (tag === 'blockquote') {
      const inner = Array.from(node.childNodes).map(renderNode).join('');
      return `<blockquote>${inner}</blockquote>`;
    }
    if (tag === 'a') {
      const href = node.getAttribute('href') || '#';
      const label = node.innerText?.trim() || href;
      return `<a href="${href}" target="_blank" rel="noopener">${esc(label)}</a>`;
    }
    if (tag === 'br') return '<br>';
    if (tag === 'img' || tag === 'video') return renderMediaTag(node);

    const blockTags = new Set(['p','div','ul','ol','li']);
    const rendered = Array.from(node.childNodes).map(renderNode).join('');
    return blockTags.has(tag) ? `<div>${rendered}</div>` : rendered;
  };

  const nodeToRow = (node) => {
    let messageId = node.getAttribute('data-list-item-id')?.match(/-(\d+)$/)?.[1] || '';
    if (!messageId) {
      const idCand =
        node.querySelector('[id^="message-content-"]') ||
        node.querySelector('[id*="message-timestamp-"]') ||
        node.querySelector('[id*="message-username"]');
      messageId = idCand?.id?.match(/(\d{16,})$/)?.[1] || '';
    }
    const messageUrl = messageId ? `${baseUrl}/${messageId}` : '';

    // author
    const h3 = node.querySelector('h3');
    const author =
      h3?.querySelector('[class*="username_"]')?.innerText ||
      h3?.querySelector('.username_c19a55')?.innerText || '';

    // time
    const t = node.querySelector('time');
    let timeJST = '', dateIso = '';
    if (t) {
      const iso = t.getAttribute('datetime');
      dateIso = iso || '';
      timeJST = iso ? new Date(iso).toLocaleString('ja-JP', { timeZone:'Asia/Tokyo' }) : (t.innerText || '');
    }

    // avatar
    const avatar = node.querySelector('img[class*="avatar_"], img.avatar_c19a55')?.src || '';

    // reply preview
    const replyWrap = node.querySelector('[class*="repliedMessage"], .repliedMessage_c19a55');
    let replyAuthor = '', replyPreview = '';
    if (replyWrap) {
      replyAuthor =
        replyWrap.querySelector('[class*="username_"]')?.innerText ||
        replyWrap.querySelector('.username_c19a55')?.innerText ||
        replyWrap.querySelector('[data-text]')?.getAttribute('data-text') || '';
      const replyContentEl = replyWrap.querySelector('[class*="repliedTextContent"], .repliedTextContent_c19a55');
      replyPreview = txt(replyContentEl);
      if (replyAuthor && !/^@/.test(replyAuthor)) replyAuthor = '@' + replyAuthor;
    }

    // main content
    let contentEl = node.querySelector('[id^="message-content-"]:not([class*="repliedTextContent"])')
                   || node.querySelector('[class*="messageContent"]:not([class*="repliedTextContent"])');
    if (replyWrap && contentEl && replyWrap.contains(contentEl)) contentEl = null;

    let contentHTML = contentEl ? Array.from(contentEl.childNodes).map(renderNode).join('') : esc(txt(node));

    // 添付メディア（本文外）
    const accessories =
      node.querySelector('[id^="message-accessories-"]') ||
      node.querySelector('[class*="container_"][class*="accessor"], [class*="attachment"]');
    let mediaHTML = '';
    const mediaCandidates = [
      ...node.querySelectorAll('video'),
      ...node.querySelectorAll('img')
    ].filter(el => {
      const cls = (el.getAttribute('class') || '') + '';
      if (/avatar_|roleIcon|emojiSprite/.test(cls)) return false;
      if (el.closest('[class*="reactions"]')) return false;
      if (replyWrap && replyWrap.contains(el)) return false;
      if (contentEl && contentEl.contains(el)) return false;
      return accessories ? accessories.contains(el) : true;
    });
    mediaCandidates.forEach(el => { mediaHTML += renderMediaTag(el); });

    // 重複除去
    if (replyPreview) {
      const plain = (contentEl ? contentEl.innerText : '') || '';
      if (plain.trim().startsWith(replyPreview.trim())) {
        const rest = plain.replace(replyPreview, '').trim();
        contentHTML = `<div>${esc(rest)}</div>`;
      }
    }

    const html = `
      <div class="msg" data-id="${esc(messageId)}">
        ${avatar ? `<img class="avatar" src="${avatar}" alt="">` : `<div class="avatar"></div>`}
        <div style="flex:1">
          <div class="meta">
            <span class="author">${esc(author || '')}</span>
            ${timeJST ? ` · <span class="time">${messageId ? `<a href="${baseUrl}/${messageId}" target="_blank" rel="noopener">${esc(timeJST)}</a>` : esc(timeJST)}</span>` : ``}
          </div>
          ${replyPreview ? `<div class="reply">↩︎ <strong>${esc(replyAuthor||'@unknown')}</strong>: ${esc(replyPreview)}</div>` : ``}
          <div class="content">
            ${contentHTML || ''}
            ${mediaHTML || ''}
          </div>
        </div>
      </div>`;
    return { messageId, messageUrl, author, timeJST, dateIso, html };
  };

  /* ------------------- File System Access helpers ---------------- */
  let dirHandle = null;

  const pickDir = async () => {
    if (!('showDirectoryPicker' in window)) {
      throw new Error('File System Access API が利用できません。Chrome系ブラウザでお試しください。Braveは設定で有効化が必要です。');
    }
    dirHandle = await window.showDirectoryPicker({ mode:'readwrite' });
    safeLocal.setItem(`${CH_KEY}:granted`, '1');
    return dirHandle;
  };
  const ensureDir = async () => {
    if (dirHandle) return;
    if (!safeLocal.getItem(`${CH_KEY}:granted`)) throw new Error('まず「フォルダ選択」を押してください。');
  };
  const freshHandle = async (name) => (await dirHandle.getFileHandle(name, { create:true }));
  const readFileText = async (fh) => { try { const f=await fh.getFile(); return await f.text(); } catch { return ''; } };

  // ゼロバイト・競合対策：直列化キュー＋検証＋ロールバック
  const writeQueues = new Map(); // name -> Promise
  const writeFileText = async (name, text, {retries=3} = {}) => {
    const prev = writeQueues.get(name) || Promise.resolve();
    const job = prev.then(async () => {
      const fh = await freshHandle(name);
      // backup
      let backup = '';
      try { const f = await fh.getFile(); backup = await f.text(); } catch {}

      for (let i=0; i<=retries; i++) {
        try {
          const w = await fh.createWritable({ keepExistingData:false });
          await w.write(text);
          await w.close();

          // verify
          const verifyFile = await (await freshHandle(name)).getFile();
          if (verifyFile.size === 0) throw new Error('zero-byte after write');
          return;
        } catch (e) {
          if (i === retries) {
            // rollback
            try {
              const fh2 = await freshHandle(name);
              const w2 = await fh2.createWritable({ keepExistingData:false });
              await w2.write(backup);
              await w2.close();
            } catch {}
            throw e;
          }
          await sleep(200*(i+1));
        }
      }
    });
    writeQueues.set(name, job.catch(()=>{}));
    return job;
  };

  /* ------------------------ HTML Skeleton ------------------------ */
  const CSS = `
body{font-family:system-ui,-apple-system,"Segoe UI",Roboto,"Noto Sans JP",sans-serif;background:#0b0f14;color:#e6edf3;margin:0}
.wrap{max-width:960px;margin:0 auto;padding:24px}
.hdr{margin-bottom:16px;border-bottom:1px solid #1f242b;padding-bottom:8px}
.msg{padding:12px;border-bottom:1px solid #1f242b;display:flex;gap:10px}
.avatar{width:40px;height:40px;border-radius:50%;flex-shrink:0;background:#111}
.meta{font-size:12px;color:#9aa7b2;margin-bottom:6px}
.author{font-weight:600}
.time a{color:#9aa7b2;text-decoration:none}
.time a:hover{text-decoration:underline}
.reply{font-size:12px;color:#9aa7b2;background:#0e1319;border-left:3px solid #334155;padding:6px 8px;margin:6px 0}
.content{line-height:1.5}
.content blockquote{margin:6px 0;padding-left:10px;border-left:3px solid #334155;color:#9aa7b2}
.code-block{font-family:ui-monospace,SFMono-Regular,Menlo,Consolas,monospace;background:#0e1116;border:1px solid #30363d;border-radius:8px;padding:10px;overflow:auto}
.inline-code{font-family:ui-monospace,SFMono-Regular,Menlo,Consolas,monospace;background:#0e1116;border:1px solid #30363d;border-radius:4px;padding:0 .3em}
.media-wrap{margin-top:6px;display:block}
.msg-img,.gif-img{max-width:460px;max-height:340px;border-radius:6px;display:block}
.emoji-img{height:22px;vertical-align:-4px}
.emoji-fallback{font-size:20px;line-height:1;vertical-align:-4px}
.sticker-img{max-width:256px;max-height:256px;border-radius:8px}
.gif-video{max-width:460px;max-height:340px;border-radius:6px;display:block;background:#000}
a{color:#7aa2f7;text-decoration:none}
`;
  const skeleton = (title, channelUrl) => `<!doctype html><meta charset="utf-8">
<title>${esc(title)}</title>
<style>${CSS}</style>
<div class="wrap">
  <div class="hdr">
    <h2>${esc(title)}</h2>
    <div style="font-size:12px;color:#9aa7b2">channel: ${esc(channelUrl)}</div>
  </div>
  <!--LOG-APPEND-POINT-->
</div>`;

  const appendRowsToDaily = async (rows) => {
    if (!rows.length) return;
    await ensureDir();

    // 日毎にバケット
    const byDay = new Map();
    for (const r of rows) {
      const ymd = yyyymmdd(r.dateIso);
      (byDay.get(ymd) || byDay.set(ymd, []).get(ymd)).push(r.html);
    }

    const marker = '<!--LOG-APPEND-POINT-->';
    for (const [ymd, list] of byDay.entries()) {
      const name = fileNameFor(ymd);
      const fh = await freshHandle(name);
      let cur = await readFileText(fh);
      if (!cur) cur = skeleton(`${niceNameForChannel()} ${ymd} (JST)`, baseUrl);
      const next = cur.includes(marker) ? cur.replace(marker, `${list.join('\n')}\n${marker}`) : (cur + list.join('\n'));
      await writeFileText(name, next);
    }
  };

  /* ---------------------- State / Deduplication ------------------ */
  const state = {
    lastId: safeLocal.getItem(`${CH_KEY}:lastId`) || '',
    seen: (()=>{ try{ return new Set(JSON.parse(safeSession.getItem(`${CH_KEY}:seen`)||'[]')); }catch{ return new Set(); } })()
  };
  const remember = (rows) => {
    let maxId = state.lastId;
    for (const r of rows) {
      if (!r.messageId) continue;
      state.seen.add(r.messageId);
      if (!maxId || cmpId(r.messageId, maxId) > 0) maxId = r.messageId;
    }
    // リングバッファ
    if (state.seen.size > 20000) state.seen = new Set(Array.from(state.seen).slice(-15000));
    safeLocal.setItem(`${CH_KEY}:lastId`, maxId || '');
    try { safeSession.setItem(`${CH_KEY}:seen`, JSON.stringify(Array.from(state.seen))); } catch {}
    state.lastId = maxId || state.lastId;
  };

  /* ---------------------- Collect / Observe ---------------------- */
  const queryMessageNodes = () =>
    document.querySelectorAll('div[role="article"][class*="message_"], div[role="article"].message__5126c');

  const collectVisible = () => {
    const out = [];
    queryMessageNodes().forEach(n => {
      const row = nodeToRow(n);
      if (!row.messageId) return;
      if (state.seen.has(row.messageId)) return;
      out.push(row);
    });
    out.sort((a,b) => cmpId(a.messageId, b.messageId));
    return out;
  };

  let observer = null, running = false;
  const startLive = () => {
    if (running) return;
    running = true;
    observer = new MutationObserver(async () => {
      const rows = collectVisible();
      if (!rows.length) return;
      try {
        await appendRowsToDaily(rows);
        remember(rows);
        setStatus(`記録中… lastId: ${state.lastId}`);
      } catch(e){ console.warn(e); }
    });
    observer.observe(document.body, { childList:true, subtree:true });
    console.log('🔴 Discord Logger: live started');
  };
  const stopLive = () => { running=false; if (observer){observer.disconnect(); observer=null;} console.log('⏸️ stopped'); };

  const scrollerEl = () => document.querySelector('[class*="scrollerBase"]') || document.querySelector('[data-list-id="chat-messages"]')?.parentElement;

  // 取りこぼし回収（lastIdより新しいものを可視範囲で全部拾い、上にスクロールしつつロード）
  const backfillSinceLast = async (maxSteps=600, autoBtm=false) => {
    let steps=0;
    while (steps++ < maxSteps) {
      const rows = collectVisible().filter(r => !state.lastId || cmpId(r.messageId, state.lastId) > 0);
      if (rows.length) { await appendRowsToDaily(rows); remember(rows); }
      const sc = scrollerEl(); if (!sc) break;
      // 上へスクロールで古いメッセージ読み込み
      sc.scrollTo({ top: 0, behavior: 'auto' });
      await sleep(800);

      // 打ち切り条件：現在表示の最小IDが lastId 以下なら終了
      let minId=null;
      queryMessageNodes().forEach(n=>{
        const id = n.getAttribute('data-list-item-id')?.match(/-(\d+)$/)?.[1];
        if (id) minId = !minId ? id : (cmpId(id, minId) < 0 ? id : minId);
      });
      if (state.lastId && minId && cmpId(minId, state.lastId) <= 0) break;
    }
    const last = collectVisible().filter(r => !state.lastId || cmpId(r.messageId, state.lastId) > 0);
    if (last.length) { await appendRowsToDaily(last); remember(last); }
    if (autoBtm) {
      // 下端へ軽くスクロール（最新追従）
      const sc = scrollerEl();
      if (sc) sc.scrollTo({ top: sc.scrollHeight, behavior: 'auto' });
    }
    setStatus(`回収完了。lastId: ${state.lastId || '-'}`);
  };

  /* ----------------------------- GUI ----------------------------- */
  const panel = document.createElement('div');
  panel.style.cssText='position:fixed;right:12px;bottom:12px;z-index:2147483647;background:#0e1319;border:1px solid #263043;border-radius:10px;padding:10px;color:#e6edf3;font:12px/1.3 system-ui;box-shadow:0 6px 20px rgba(0,0,0,.4);min-width:260px';
  panel.innerHTML = `
    <div id="dl-header" style="font-weight:700;margin-bottom:6px;cursor:move">Discord Logger (channel: ${esc(channelId)})</div>
    <div style="display:flex;gap:6px;flex-wrap:wrap;margin-bottom:6px">
      <button id="dl-pick"  style="padding:4px 8px;border-radius:6px;border:1px solid #334155;background:#111827;color:#e6edf3;cursor:pointer">フォルダ選択</button>
      <button id="dl-start" style="padding:4px 8px;border-radius:6px;border:1px solid #334155;background:#0b5;color:#fff;cursor:pointer">記録開始</button>
      <button id="dl-stop"  style="padding:4px 8px;border-radius:6px;border:1px solid #334155;background:#555;color:#fff;cursor:pointer">停止</button>
    </div>
    <div style="display:flex;gap:6px;align-items:center;flex-wrap:wrap;margin-bottom:6px">
      <button id="dl-backfill" style="padding:4px 8px;border-radius:6px;border:1px solid #334155;background:#1f2937;color:#e6edf3;cursor:pointer">取りこぼし回収</button>
      <label style="display:flex;align-items:center;gap:6px;user-select:none">
        <input id="dl-autobtm" type="checkbox" ${safeLocal.getItem(`${CH_KEY}:autobtm`) === '1' ? 'checked' : ''}>
        <span>新着読み込みのため最下端へ軽くスクロール</span>
      </label>
    </div>
    <div id="dl-status" style="opacity:.85">準備中… lastId: ${esc(safeLocal.getItem(`${CH_KEY}:lastId`)||'-')}</div>`;
  document.body.appendChild(panel);

  const setStatus = m => panel.querySelector('#dl-status').textContent = m;

  // ドラッグ移動
  (() => {
    const keyPos = `${CH_KEY}:panelPos`;
    const saved = (()=>{ try { return JSON.parse(safeLocal.getItem(keyPos)||''); } catch { return null; } })();
    if (saved && typeof saved.x==='number' && typeof saved.y==='number') {
      panel.style.left = `${saved.x}px`;
      panel.style.top  = `${saved.y}px`;
      panel.style.right = 'unset';
      panel.style.bottom = 'unset';
    }
    let dragging=false, sx=0, sy=0, px=0, py=0;
    const header = panel.querySelector('#dl-header');
    header.addEventListener('mousedown', (e)=>{
      dragging=true; sx=e.clientX; sy=e.clientY;
      const rect = panel.getBoundingClientRect(); px=rect.left; py=rect.top;
      document.body.style.userSelect='none';
    });
    window.addEventListener('mousemove', (e)=>{
      if(!dragging) return;
      const nx = px + (e.clientX - sx);
      const ny = py + (e.clientY - sy);
      panel.style.left = `${nx}px`; panel.style.top = `${ny}px`;
      panel.style.right = 'unset'; panel.style.bottom = 'unset';
    });
    window.addEventListener('mouseup', ()=>{
      if(!dragging) return;
      dragging=false; document.body.style.userSelect='';
      const rect = panel.getBoundingClientRect();
      try { safeLocal.setItem(keyPos, JSON.stringify({x: rect.left, y: rect.top})); } catch {}
    });
  })();

  // GUI handlers
  panel.querySelector('#dl-pick').onclick = async ()=>{ try{ await pickDir(); setStatus('保存フォルダ OK'); }catch(e){ alert(e.message||e); } };
  panel.querySelector('#dl-start').onclick = async ()=>{
    try{
      if(!dirHandle) await pickDir();
      await sleep(200);
      const initial = collectVisible(); if(initial.length){ await appendRowsToDaily(initial); remember(initial); }
      startLive(); setStatus(`記録中… lastId: ${state.lastId || '-'}`);
    }catch(e){ alert(e.message||e); }
  };
  panel.querySelector('#dl-stop').onclick = ()=>{ stopLive(); setStatus(`停止中。lastId: ${state.lastId || '-'}`); };
  panel.querySelector('#dl-backfill').onclick = async ()=>{
    try{
      stopLive(); setStatus('回収中…');
      const autoBtm = panel.querySelector('#dl-autobtm').checked;
      safeLocal.setItem(`${CH_KEY}:autobtm`, autoBtm ? '1':'0');
      await backfillSinceLast(600, autoBtm);
      startLive();
    }catch(e){ alert(e.message||e); }
  };

  console.log('✅ 準備完了: 「フォルダ選択」→「記録開始」でライブ追記。日付が変わると自動で新ファイルへ切替。');
})();
```

# baee

```
(() => {
  const parts = location.pathname.split('/').filter(Boolean);
  const guildPart = parts[1] || '@me';
  const channelId = parts[2] || '';
  const baseUrl = `${location.origin}/channels/${guildPart}/${channelId}`;

  const nodes = document.querySelectorAll(
    'div[role="article"][class*="message_"], div[role="article"].message__5126c'
  );
  if (!nodes.length) {
    console.warn('メッセージが見つかりません。十分にスクロールしてから再実行してください。');
    return;
  }

  const esc = s => (s||'').replace(/[&<>]/g, m => ({'&':'&amp;','<':'&lt;','>':'&gt;'}[m]));
  const txt = el => (el ? (el.innerText || el.textContent || '').trim() : '');
  const toAbs = src => {
    try { return new URL(src, location.origin).href; } catch { return src; }
  };

  // --- 画像/動画（絵文字フォールバック + 相対→絶対） ---
  const renderMediaTag = (el) => {
    if (el.closest('[class*="reactions"]')) return ''; // リアクション除外
    const tag = el.tagName.toLowerCase();

    if (tag === 'video') {
      const src = el.getAttribute('src') || el.querySelector('source')?.getAttribute('src') || '';
      if (!src) return '';
      const abs = /^https?:|^data:/.test(src) ? src : toAbs(src);
      return `<div class="media-wrap">
        <video class="gif-video" src="${abs}" loop autoplay muted playsinline controls></video>
      </div>`;
    }

    if (tag === 'img') {
      const cls = (el.getAttribute('class') || '').toLowerCase();
      const isEmoji   = cls.includes('emoji');
      const isSticker = !!el.closest('[class*="sticker"], [class*="Sticker"]');

      let src = el.getAttribute('src') || el.src || '';
      const isRelative = !!src && !/^https?:|^data:|^\/\//.test(src);

      // ★ 絵文字フォールバック：src空 or /assets/... のアプリ内相対パスはテキストに置換
      if (isEmoji && (!src || src.startsWith('/assets/'))) {
        const ch = el.getAttribute('alt') || el.getAttribute('aria-label') || '';
        return ch ? `<span class="emoji-fallback">${esc(ch)}</span>` : '';
      }

      if (!src) return '';
      if (isRelative) src = toAbs(src);

      const isGifLike = /\.gif($|\?)/i.test(src) || /format=gif/i.test(src);
      const useClass = isSticker ? 'sticker-img' : (isEmoji ? 'emoji-img' : (isGifLike ? 'gif-img' : 'msg-img'));
      const alt = esc(el.getAttribute('alt') || '');

      return `<a href="${src}" target="_blank" rel="noopener" class="media-wrap">
        <img src="${src}" alt="${alt}" class="${useClass}">
      </a>`;
    }
    return '';
  };

  // --- 本文レンダラ ---
  const renderNode = (node) => {
    if (!node) return '';
    if (node.nodeType === Node.TEXT_NODE) return esc(node.textContent || '');
    if (node.nodeType !== Node.ELEMENT_NODE) return '';

    const tag = node.tagName.toLowerCase();

    if (tag === 'pre') {
      const code = node.querySelector('code');
      const body = code ? code.innerText : node.innerText;
      return `<pre class="code-block"><code>${esc(body)}</code></pre>`;
    }
    if (tag === 'code' && node.parentElement?.tagName.toLowerCase() !== 'pre') {
      return `<code class="inline-code">${esc(node.innerText)}</code>`;
    }
    if (tag === 'blockquote') {
      const inner = Array.from(node.childNodes).map(renderNode).join('');
      return `<blockquote>${inner}</blockquote>`;
    }
    if (tag === 'a') {
      const href = node.getAttribute('href') || '#';
      const label = node.innerText?.trim() || href;
      return `<a href="${href}" target="_blank" rel="noopener">${esc(label)}</a>`;
    }
    if (tag === 'br') return '<br>';
    if (tag === 'img' || tag === 'video') {
      return renderMediaTag(node);
    }
    const blockTags = new Set(['p','div','ul','ol','li']);
    const rendered = Array.from(node.childNodes).map(renderNode).join('');
    return blockTags.has(tag) ? `<div>${rendered}</div>` : rendered;
  };

  const rows = [];
  nodes.forEach(node => {
    // messageId
    let messageId = '';
    const raw = node.getAttribute('data-list-item-id') || '';
    const m = raw.match(/-(\d+)$/);
    if (m) messageId = m[1];
    if (!messageId) {
      const idCand =
        node.querySelector('[id^="message-content-"]') ||
        node.querySelector('[id*="message-timestamp-"]') ||
        node.querySelector('[id*="message-username"]');
      messageId = idCand?.id?.match(/(\d{16,})$/)?.[1] || '';
    }
    const messageUrl = messageId ? `${baseUrl}/${messageId}` : '';

    // author
    const h3 = node.querySelector('h3');
    const author =
      h3?.querySelector('[class*="username_"]')?.innerText ||
      h3?.querySelector('.username_c19a55')?.innerText || '';

    // time → JST
    const t = node.querySelector('time');
    let timeJST = '';
    if (t) {
      const iso = t.getAttribute('datetime');
      timeJST = iso
        ? new Date(iso).toLocaleString('ja-JP', { timeZone: 'Asia/Tokyo' })
        : (t.innerText || '');
    }

    // avatar
    let avatar = '';
    const avImg = node.querySelector('img[class*="avatar_"], img.avatar_c19a55');
    if (avImg?.src) avatar = avImg.src;

    // reply preview
    const replyWrap = node.querySelector('[class*="repliedMessage"], .repliedMessage_c19a55');
    let replyAuthor = '', replyPreview = '';
    if (replyWrap) {
      replyAuthor =
        replyWrap.querySelector('[class*="username_"]')?.innerText ||
        replyWrap.querySelector('.username_c19a55')?.innerText ||
        replyWrap.querySelector('[data-text]')?.getAttribute('data-text') || '';
      const replyContentEl = replyWrap.querySelector('[class*="repliedTextContent"], .repliedTextContent_c19a55');
      replyPreview = txt(replyContentEl);
      if (replyAuthor && !/^@/.test(replyAuthor)) replyAuthor = '@' + replyAuthor;
    }

    // main content
    let contentEl = node.querySelector('[id^="message-content-"]:not([class*="repliedTextContent"])')
                   || node.querySelector('[class*="messageContent"]:not([class*="repliedTextContent"])');
    if (replyWrap && contentEl && replyWrap.contains(contentEl)) contentEl = null;

    let contentHTML = contentEl ? Array.from(contentEl.childNodes).map(renderNode).join('') : esc(txt(node));

    // 添付メディア（本文外）
    const accessories =
      node.querySelector('[id^="message-accessories-"]') ||
      node.querySelector('[class*="container_"][class*="accessor"], [class*="attachment"]');

    let mediaHTML = '';
    const mediaCandidates = [
      ...node.querySelectorAll('video'),
      ...node.querySelectorAll('img')
    ].filter(el => {
      const cls = (el.getAttribute('class') || '') + '';
      if (/avatar_|roleIcon|emojiSprite/.test(cls)) return false;
      if (el.closest('[class*="reactions"]')) return false;
      if (replyWrap && replyWrap.contains(el)) return false;
      if (contentEl && contentEl.contains(el)) return false;
      return accessories ? accessories.contains(el) : true;
    });
    mediaCandidates.forEach(el => { mediaHTML += renderMediaTag(el); });

    // 重複除去
    if (replyPreview) {
      const plain = (contentEl ? contentEl.innerText : '') || '';
      if (plain.trim().startsWith(replyPreview.trim())) {
        const rest = plain.replace(replyPreview, '').trim();
        contentHTML = `<div>${esc(rest)}</div>`;
      }
    }

    if (author || contentHTML || replyPreview || mediaHTML) {
      rows.push({ author, timeJST, contentHTML, mediaHTML, replyAuthor, replyPreview, avatar, messageUrl });
    }
  });

  const CSS = `
body{font-family:system-ui,-apple-system,"Segoe UI",Roboto,"Noto Sans JP",sans-serif;background:#0b0f14;color:#e6edf3;margin:0}
.wrap{max-width:960px;margin:0 auto;padding:24px}
.hdr{margin-bottom:16px;border-bottom:1px solid #1f242b;padding-bottom:8px}
.msg{padding:12px;border-bottom:1px solid #1f242b;display:flex;gap:10px}
.avatar{width:40px;height:40px;border-radius:50%;flex-shrink:0;background:#111}
.meta{font-size:12px;color:#9aa7b2;margin-bottom:6px}
.author{font-weight:600}
.time a{color:#9aa7b2;text-decoration:none}
.time a:hover{text-decoration:underline}
.reply{font-size:12px;color:#9aa7b2;background:#0e1319;border-left:3px solid #334155;padding:6px 8px;margin:6px 0}
.content{line-height:1.5}
.content blockquote{margin:6px 0;padding-left:10px;border-left:3px solid #334155;color:#9aa7b2}
.code-block{font-family:ui-monospace,SFMono-Regular,Menlo,Consolas,monospace;background:#0e1116;border:1px solid #30363d;border-radius:8px;padding:10px;overflow:auto}
.inline-code{font-family:ui-monospace,SFMono-Regular,Menlo,Consolas,monospace;background:#0e1116;border:1px solid #30363d;border-radius:4px;padding:0 .3em}
.media-wrap{margin-top:6px;display:block}
.msg-img,.gif-img{max-width:460px;max-height:340px;border-radius:6px;display:block}
.emoji-img{height:22px;vertical-align:-4px}
.emoji-fallback{font-size:20px;line-height:1;vertical-align:-4px}
.sticker-img{max-width:256px;max-height:256px;border-radius:8px}
.gif-video{max-width:460px;max-height:340px;border-radius:6px;display:block;background:#000}
a{color:#7aa2f7;text-decoration:none}
`;

  const html = `<!doctype html><meta charset="utf-8">
<title>Discord Channel Snapshot (JST, Code+Media)</title>
<style>${CSS}</style>
<div class="wrap">
  <div class="hdr">
    <h2>Discord Channel Snapshot (JST, with Message Links / Code / Media)</h2>
    <div>Total messages: ${rows.length}</div>
    <div style="font-size:12px;color:#9aa7b2">channel: ${esc(baseUrl)}</div>
  </div>
  ${rows.map(r => `
    <div class="msg">
      ${r.avatar ? `<img class="avatar" src="${r.avatar}" alt="">` : `<div class="avatar"></div>`}
      <div style="flex:1">
        <div class="meta">
          <span class="author">${esc(r.author || '')}</span>
          ${r.timeJST ? ` · <span class="time">${r.messageUrl ? `<a href="${r.messageUrl}" target="_blank" rel="noopener">${esc(r.timeJST)}</a>` : esc(r.timeJST)}</span>` : ``}
        </div>
        ${r.replyPreview ? `<div class="reply">↩︎ <strong>${esc(r.replyAuthor||'@unknown')}</strong>: ${esc(r.replyPreview)}</div>` : ``}
        <div class="content">
          ${r.contentHTML || ''}
          ${r.mediaHTML || ''}
        </div>
      </div>
    </div>
  `).join('\n')}
</div>`;

  const blob = new Blob([html], {type:'text/html'});
  const a = document.createElement('a');
  a.href = URL.createObjectURL(blob);
  a.download = 'discord_channel_snapshot.html';
  a.click();

  console.log('✅ Exported messages (emoji relative /assets handled):', rows.length);
})();
```
