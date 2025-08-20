```
(() => {
/*************************************************************************
 * Discord Daily Logger (JST, near-realtime append, resume, safe)
 * - Web Discord + File System Access API
 * - GUI（ドラッグ可）
 * - ファイル名: <server>-<channel>-YYYYMMDD.html（例: soneians-general-20250818.html）
 * - 高頻度フラッシュ：最短 ~250ms バッチで安全追記
 *************************************************************************/

  /* ====================== Safe storage (fallbacks) ====================== */
  const storage = (() => {
    try { const s=localStorage; const k='__ok__'; s.setItem(k,'1'); s.removeItem(k); return s; }
    catch {
      try { const s=sessionStorage; const k='__ok__'; s.setItem(k,'1'); s.removeItem(k);
        console.warn('[Logger] localStorage blocked → sessionStorage'); return s; }
      catch { console.warn('[Logger] Storage blocked → memory only (no persistence)');
        const mem={}; return {getItem:k=>k in mem?mem[k]:null,setItem:(k,v)=>{mem[k]=String(v);},removeItem:k=>{delete mem[k];}}; }
    }
  })();

  /* =============================== Utils =============================== */
  const esc = s => (s||'').replace(/[&<>]/g, m => ({'&':'&amp;','<':'&lt;','>':'&gt;'}[m]));
  const txt = el => (el ? (el.innerText || el.textContent || '').trim() : '');
  const sleep = ms => new Promise(r=>setTimeout(r,ms));
  const toAbs = src => { try { return new URL(src, location.origin).href; } catch { return src; } };
  const slug = (s) => (s||'')
    .normalize('NFKD').replace(/[\u0300-\u036f]/g,'')
    .replace(/[\s\u3000]+/g,'-').replace(/[^a-zA-Z0-9\-_.]+/g,'-')
    .replace(/\-+/g,'-').replace(/^\-+|\-+$/g,'').toLowerCase() || 'unknown';
  const ymdJST = (dateIso) => {
    const d = dateIso ? new Date(dateIso) : new Date();
    const fmt = new Intl.DateTimeFormat('ja-JP', { timeZone:'Asia/Tokyo', year:'numeric', month:'2-digit', day:'2-digit' });
    const [y,m,d2] = fmt.formatToParts(d).reduce((o,p)=>{ if(p.type==='year')o[0]=p.value; if(p.type==='month')o[1]=p.value; if(p.type==='day')o[2]=p.value; return o;},['','','']);
    return `${y}${m}${d2}`;
  };

  /* =========================== Channel context ========================= */
  const getContext = () => {
    const parts = location.pathname.split('/').filter(Boolean); // ["channels","<guild>","<channel>"]
    const guildPart = parts[1] || '@me';
    const channelId = parts[2] || '';
    const baseUrl = `${location.origin}/channels/${guildPart}/${channelId}`;

    // server name
    let guildName = '';
    try {
      const sel = document.querySelector('[class*="guilds"] [class*="selected"] [aria-label]');
      guildName = sel?.getAttribute('aria-label') || '';
      guildName = guildName.replace(/,.*$/, '');
    } catch {}

    // channel name
    let channelName = '';
    try {
      const cand = document.querySelector('h1,[role="heading"][aria-level="1"]');
      if (cand) channelName = txt(cand);
      if (!channelName) {
        const title = document.querySelector('[class*="titleText"], [class*="channelName"], [class*="container"] [class*="title"]');
        channelName = txt(title);
      }
      channelName = channelName.replace(/^[#\s]+/,'');
    } catch {}

    if (!guildName) guildName = (guildPart === '@me') ? 'dm' : guildPart;

    const fileStem = `${slug(guildName)}-${(channelName?slug(channelName):(channelId||'unknown'))}`;
    return { guildPart, channelId, baseUrl, guildName, channelName, fileStem };
  };

  let lastHref = location.href;
  const onUrlChange = (cb) => {
    new MutationObserver(() => {
      if (location.href !== lastHref) { lastHref = location.href; cb(); }
    }).observe(document, {subtree:true, childList:true});
    window.addEventListener('popstate', cb, true);
    window.addEventListener('hashchange', cb, true);
  };

  /* ============================ Renderers ============================== */
  const renderMediaTag = (el) => {
    if (el.closest('[class*="reactions"]')) return '';
    const tag = el.tagName.toLowerCase();

    if (tag === 'video') {
      const src = el.getAttribute('src') || el.querySelector('source')?.getAttribute('src') || '';
      if (!src) return '';
      const abs = /^https?:|^data:/.test(src) ? src : toAbs(src);
      return `<div class="media-wrap"><video class="gif-video" src="${abs}" loop autoplay muted playsinline controls></video></div>`;
    }
    if (tag === 'img') {
      const cls = (el.getAttribute('class') || '').toLowerCase();
      const isEmoji   = cls.includes('emoji');
      const isSticker = !!el.closest('[class*="sticker"], [class*="Sticker"]');
      let src = el.getAttribute('src') || el.src || '';
      if (isEmoji && (!src || src.startsWith('/assets/'))) {
        const ch = el.getAttribute('alt') || el.getAttribute('aria-label') || '';
        return ch ? `<span class="emoji-fallback">${esc(ch)}</span>` : '';
      }
      if (!src) return '';
      if (!/^https?:|^data:|^\/\//.test(src)) src = toAbs(src);
      const isGifLike = /\.gif($|\?)/i.test(src) || /format=gif/i.test(src);
      const useClass = isSticker ? 'sticker-img' : (isEmoji ? 'emoji-img' : (isGifLike ? 'gif-img' : 'msg-img'));
      const alt = esc(el.getAttribute('alt') || '');
      return `<a href="${src}" target="_blank" rel="noopener" class="media-wrap"><img src="${src}" alt="${alt}" class="${useClass}"></a>`;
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

  const nodeToRow = (node, ctx) => {
    // 現在チャンネルの message のみ
    const rawId = node.getAttribute('data-list-item-id') || '';
    if (!rawId.includes(`chat-messages-${ctx.channelId}-`)) return null;

    // messageId
    let messageId = rawId.match(/-(\d+)$/)?.[1] || '';
    if (!messageId) {
      const idCand =
        node.querySelector('[id^="message-content-"]') ||
        node.querySelector('[id*="message-timestamp-"]') ||
        node.querySelector('[id*="message-username"]');
      messageId = idCand?.id?.match(/(\d{16,})$/)?.[1] || '';
    }
    if (!messageId) return null;

    const messageUrl = `${ctx.baseUrl}/${messageId}`;

    // author
    const h3 = node.querySelector('h3');
    const author =
      h3?.querySelector('[class*="username_"]')?.innerText ||
      h3?.querySelector('.username_c19a55')?.innerText || '';

    // time JST + ISO
    const t = node.querySelector('time');
    let timeJST = '', dateIso = '';
    if (t) {
      const iso = t.getAttribute('datetime');
      dateIso = iso || '';
      timeJST = iso ? new Date(iso).toLocaleString('ja-JP',{timeZone:'Asia/Tokyo'}) : (t.innerText || '');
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

    // attachments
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

    // de-dup reply preview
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
            ${timeJST ? ` · <span class="time"><a href="${messageUrl}" target="_blank" rel="noopener">${esc(timeJST)}</a></span>` : ``}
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

  /* ============================= CSS & HTML ============================ */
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
.gif-video{max-width:460px;max-height:340px;display:block;background:#000;border-radius:6px}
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

  /* ======================= File System Access ========================== */
  let dirHandle = null;
  const ensureFsApi = () => {
    if (!('showDirectoryPicker' in window)) throw new Error('Chrome/Brave の File System Access API が必要です。');
  };
  const pickDir = async () => {
    ensureFsApi();
    dirHandle = await window.showDirectoryPicker({ mode:'readwrite' });
    storage.setItem(`discLogger:granted`, '1');
  };
  const ensureDir = async () => {
    if (dirHandle) return;
    if (!storage.getItem('discLogger:granted')) throw new Error('最初に「フォルダ選択」を押してください。');
  };
  const getHandle = async (name) => dirHandle.getFileHandle(name, { create:true });

  // 堅牢 read（失敗時は null）
  const readText = async (fh, {retries=2} = {}) => {
    for (let i = 0; i <= retries; i++) {
      try { const f = await fh.getFile(); return await f.text(); }
      catch { if (i === retries) return null; await sleep(150*(i+1)); }
    }
    return null;
  };

  // 書き込みキュー + 検証 + 縮小検知 + ロールバック
  const writeQueues = new Map();
  const safeWrite = async (fileName, nextText, {retries=3} = {}) => {
    const prev = writeQueues.get(fileName) || Promise.resolve();
    const job = prev.then(async () => {
      const fh = await getHandle(fileName);

      let backup = '';
      try { const f = await fh.getFile(); backup = await f.text(); } catch {}

      for (let i=0; i<=retries; i++) {
        try {
          const w = await fh.createWritable({ keepExistingData: false });
          await w.write(nextText);
          await w.close();

          const check = await (await getHandle(fileName)).getFile();
          if (check.size === 0) throw new Error('zero-byte after write');
          const body = await check.text();
          const okMarker = body.includes('<!--LOG-APPEND-POINT-->') || body.includes('<div class="msg"');
          if (!okMarker) throw new Error('verification failed: marker/body missing');

          if (backup && backup.length > 500 && body.length < Math.min(backup.length * 0.5, backup.length - 1024)) {
            throw new Error('verification failed: suspicious shrink');
          }
          return;
        } catch (e) {
          if (i === retries) {
            try {
              const fh2 = await getHandle(fileName);
              const w2 = await fh2.createWritable({ keepExistingData: false });
              await w2.write(backup);
              await w2.close();
            } catch {}
            throw e;
          }
          await sleep(200*(i+1));
        }
      }
    });
    writeQueues.set(fileName, job.catch(()=>{}));
    return job;
  };

  /* ============================ Per-channel ============================ */
  let ctx = getContext();
  const dailyFileName = (ymd) => `${ctx.fileStem}-${ymd}.html`; // e.g., soneians-general-20250818.html (JST)
  let CH_KEY = () => `discLogger:${ctx.guildPart}:${ctx.channelId}`;

  // 既存本文へ安全追記
  const appendRowsToDaily = async (rows) => {
    if (!rows.length) return;
    await ensureDir();

    const byDay = new Map();
    for (const r of rows) {
      const ymd = ymdJST(r.dateIso);
      if (!byDay.has(ymd)) byDay.set(ymd, []);
      byDay.get(ymd).push(r.html);
    }

    const marker = '<!--LOG-APPEND-POINT-->';
    for (const [ymd, list] of byDay.entries()) {
      const name = dailyFileName(ymd);
      const fh = await getHandle(name);

      let cur = await readText(fh);
      if (cur === null) {
        try { const f2 = await fh.getFile(); cur = await f2.text(); } catch { cur = ''; }
      }
      if (!cur) {
        const title = `${ctx.guildName || ctx.guildPart} / ${ctx.channelName || ctx.channelId} ${ymd} (JST)`;
        cur = skeleton(title, ctx.baseUrl);
      }

      // 重複除去（data-id）
      const existingIds = new Set((cur.match(/data-id="(\d+)"/g) || []).map(s => s.match(/"(\d+)"/)[1]));
      const toAdd = list.filter(html => {
        const m = html.match(/data-id="(\d+)"/);
        return !m || !existingIds.has(m[1]);
      });
      if (!toAdd.length) continue;

      const next = cur.includes(marker)
        ? cur.replace(marker, `${toAdd.join('\n')}\n${marker}`)
        : (cur + '\n' + toAdd.join('\n'));

      await safeWrite(name, next);
    }
  };

  /* ====================== Near-Realtime Flush Queue ===================== */
  const FLUSH_MIN_INTERVAL = 250;   // 最短フラッシュ間隔（ms）
  const FLUSH_MAX_LATENCY  = 1000;  // 最大遅延（ms）

  let pendingRows = new Map();      // messageId -> row
  let lastFlushAt = 0;
  let flushTimer = null, hardDeadlineTimer = null;
  let flushing = false;

  const scheduleFlush = () => {
    const now = performance.now();
    const since = now - lastFlushAt;
    if (flushTimer) clearTimeout(flushTimer);
    if (!hardDeadlineTimer) {
      hardDeadlineTimer = setTimeout(() => { hardDeadlineTimer = null; flushNow(); }, FLUSH_MAX_LATENCY);
    }
    if (since >= FLUSH_MIN_INTERVAL) {
      if ('requestIdleCallback' in window) {
        requestIdleCallback(() => flushNow(), { timeout: FLUSH_MIN_INTERVAL });
      } else {
        Promise.resolve().then(() => flushNow());
      }
    } else {
      flushTimer = setTimeout(() => { flushTimer = null; flushNow(); }, FLUSH_MIN_INTERVAL - since);
    }
  };

  const flushNow = async () => {
    if (flushing) return;
    const rows = Array.from(pendingRows.values());
    if (!rows.length) { if (hardDeadlineTimer){clearTimeout(hardDeadlineTimer); hardDeadlineTimer=null;} return; }
    flushing = true;
    try {
      // ★ BigInt 比較は数値(-1/0/1)を返す
      rows.sort((a,b)=> {
        try {
          const A = BigInt(a.messageId), B = BigInt(b.messageId);
          return A < B ? -1 : A > B ? 1 : 0;
        } catch { return 0; }
      });
      await appendRowsToDaily(rows);
      remember(rows);
      setStatus(`記録中… lastId: ${state.lastId}`);
    } catch (e) {
      console.warn('[Logger] flush error', e);
    } finally {
      pendingRows.clear();
      lastFlushAt = performance.now();
      flushing = false;
      if (hardDeadlineTimer){clearTimeout(hardDeadlineTimer); hardDeadlineTimer=null;}
    }
  };

  const enqueueRows = (rows) => {
    if (!rows || !rows.length) return;
    for (const r of rows) {
      if (!r.messageId) continue;
      if (state.seen.has(r.messageId)) continue;
      pendingRows.set(r.messageId, r);
    }
    if (pendingRows.size) scheduleFlush();
  };

  /* ============================ State / dedup =========================== */
  const state = {
    lastId: storage.getItem(`${CH_KEY()}:lastId`) || '',
    seen: (()=>{ try{ return new Set(JSON.parse(storage.getItem(`${CH_KEY()}:seen`)||'[]')); }catch{ return new Set(); } })()
  };
  const remember = (rows) => {
    let maxId = state.lastId;
    for (const r of rows) {
      if (!r.messageId) continue;
      state.seen.add(r.messageId);
      try {
        if (!maxId || BigInt(r.messageId) > BigInt(maxId)) maxId = r.messageId;
      } catch {}
    }
    if (state.seen.size > 30000) state.seen = new Set(Array.from(state.seen).slice(-20000));
    storage.setItem(`${CH_KEY()}:lastId`, maxId || '');
    storage.setItem(`${CH_KEY()}:seen`, JSON.stringify(Array.from(state.seen)));
    state.lastId = maxId || state.lastId;
  };
  const clearStateForNewChannel = () => {
    state.lastId = storage.getItem(`${CH_KEY()}:lastId`) || '';
    try { state.seen = new Set(JSON.parse(storage.getItem(`${CH_KEY()}:seen`)||'[]')); }
    catch { state.seen = new Set(); }
    pendingRows.clear();
  };

  /* =========================== Collect/Observe ========================== */
  const qMsg = 'div[role="article"][class*="message_"], div[role="article"].message__5126c';

  const collectVisible = () => {
    const nodes = document.querySelectorAll(qMsg);
    const out = [];
    nodes.forEach(n => {
      const row = nodeToRow(n, ctx);
      if (!row) return;
      if (state.seen.has(row.messageId)) return;
      out.push(row);
    });
    out.sort((a,b) => {
      try {
        const A = BigInt(a.messageId), B = BigInt(b.messageId);
        return A < B ? -1 : A > B ? 1 : 0;
      } catch { return 0; }
    });
    return out;
  };

  // 監視対象をチャットリストに限定して高速化
  const chatListContainer = () =>
    document.querySelector('[data-list-id="chat-messages"]')?.parentElement ||
    document.querySelector('[class*="scrollerBase"]') || document.body;

  let observer = null, running = false;

  const startLive = () => {
    if (running) return;
    running = true;

    // 初期表示の拾い上げ
    const initial = collectVisible();
    enqueueRows(initial);

    // 高頻度監視
    const target = chatListContainer();
    observer = new MutationObserver(() => {
      const nodes = document.querySelectorAll(qMsg);
      const inc = [];
      nodes.forEach(n => {
        const row = nodeToRow(n, ctx);
        if (!row) return;
        if (state.seen.has(row.messageId)) return;
        inc.push(row);
      });
      enqueueRows(inc);
    });
    observer.observe(target, {
      childList: true,
      subtree: true,
      characterData: true,
      attributes: true
    });

    // タブ復帰/ページ復帰/終了前は強制フラッシュ
    document.addEventListener('visibilitychange', () => { if (document.visibilityState==='visible') scheduleFlush(); else flushNow(); });
    window.addEventListener('pageshow', () => scheduleFlush());
    window.addEventListener('beforeunload', (e) => { if (pendingRows.size){ e.preventDefault(); flushNow(); } });

    console.log('🔴 Logger: live started for', ctx.fileStem);
  };
  const stopLive = () => { running=false; if (observer){observer.disconnect(); observer=null;} console.log('⏸️ Logger: stopped'); };

  /* ================================= UI ================================ */
  const panel = document.createElement('div');
  panel.style.cssText='position:fixed;right:12px;bottom:12px;z-index:999999;background:#0e1319;border:1px solid #263043;border-radius:10px;padding:10px;color:#e6edf3;font:12px/1.3 system-ui;box-shadow:0 6px 20px rgba(0,0,0,.4);cursor:grab';
  panel.innerHTML = `
    <div style="font-weight:700;margin-bottom:6px;user-select:none">Discord Logger</div>
    <div style="display:flex;gap:6px;flex-wrap:wrap;margin-bottom:6px">
      <button id="dl-pick"  style="padding:4px 8px;border-radius:6px;border:1px solid #334155;background:#111827;color:#e6edf3;cursor:pointer">フォルダ選択</button>
      <button id="dl-start" style="padding:4px 8px;border-radius:6px;border:1px solid #334155;background:#0b5;color:#fff;cursor:pointer">記録開始</button>
      <button id="dl-stop"  style="padding:4px 8px;border-radius:6px;border:1px solid #334155;background:#555;color:#fff;cursor:pointer">停止</button>
    </div>
    <div id="dl-ctx" style="opacity:.85;margin-bottom:4px"></div>
    <div id="dl-status" style="opacity:.85">lastId: -</div>`;
  document.body.appendChild(panel);

  // draggable
  (() => {
    let dx=0, dy=0, dragging=false;
    panel.addEventListener('mousedown', (e)=>{ if (e.target.tagName==='BUTTON') return;
      dragging=true; panel.style.cursor='grabbing'; dx=e.clientX - panel.offsetLeft; dy=e.clientY - panel.offsetTop; e.preventDefault();});
    window.addEventListener('mousemove', (e)=>{ if(!dragging) return; panel.style.left=(e.clientX-dx)+'px'; panel.style.top=(e.clientY-dy)+'px'; panel.style.right=''; panel.style.bottom='';});
    window.addEventListener('mouseup', ()=>{ dragging=false; panel.style.cursor='grab';});
  })();

  const setStatus = (m) => panel.querySelector('#dl-status').textContent = m;
  const ctxDiv = panel.querySelector('#dl-ctx');
  const setCtxInfo = () => {
    ctxDiv.textContent = `server: ${ctx.guildName||ctx.guildPart} / channel: ${ctx.channelName||ctx.channelId} → ${ctx.fileStem}-YYYYMMDD.html (JST)`;
  };

  panel.querySelector('#dl-pick').onclick = async ()=>{ try{ await pickDir(); setStatus('保存フォルダ OK'); }catch(e){ alert(e.message||e); } };
  panel.querySelector('#dl-start').onclick = async ()=>{
    try{
      if(!dirHandle) await pickDir();
      await sleep(100);
      startLive();
      setStatus(`記録中… lastId: ${state.lastId||'-'}`);
    }catch(e){ alert(e.message||e); }
  };
  panel.querySelector('#dl-stop').onclick = ()=>{ stopLive(); setStatus(`停止中。lastId: ${state.lastId||'-'}`); };

  // 初期表示
  setCtxInfo();
  setStatus(`lastId: ${storage.getItem(`${CH_KEY()}:lastId`)||'-'}`);

  // URL/チャンネル切り替えに追随（自動で出力先切替＆再開）
  onUrlChange(() => {
    const old = ctx;
    ctx = getContext();
    if (old.channelId === ctx.channelId && old.guildPart === ctx.guildPart) return;
    stopLive();
    CH_KEY = () => `discLogger:${ctx.guildPart}:${ctx.channelId}`;
    clearStateForNewChannel();
    setCtxInfo();
    setStatus(`チャンネル切替: ${ctx.fileStem} / lastId: ${state.lastId||'-'}`);
    startLive();
  });

  console.log('✅ 準備完了: 「フォルダ選択」→「記録開始」。JST日次で“ほぼリアルタイム”に安全追記します。');
})();

```