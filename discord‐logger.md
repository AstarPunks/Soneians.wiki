# 完成版

```
(() => {
  /******************************************************************
   * Discord Logger (fixed channel, JST daily append, safe write)
   * - Target channel: 1260952178604904522
   * - Filename: soneians-general-YYYYMMDD.html (JST)
   * - File System Access API (choose folder once)
   * - Robust append (write queue / verify / rollback)
   * - Backfill after restart, dedup by messageId (BigInt-safe)
   * - Draggable GUI, optional “auto tiny scroll to bottom”
   ******************************************************************/

  /* =============== Config =============== */
  const TARGET_CHANNEL_ID = '1260952178604904522';
  const FILE_PREFIX = 'soneians-general';
  const KEY_NS = `DiscLog:${TARGET_CHANNEL_ID}`;

  /* =============== Safe storage (no-degrade) =============== */
  const storage = (() => {
    try {
      const s = window.localStorage;
      const k = '__disc_test__'; s.setItem(k,'1'); s.removeItem(k);
      return s;
    } catch {
      try {
        const s = window.sessionStorage;
        const k = '__disc_test__'; s.setItem(k,'1'); s.removeItem(k);
        console.warn('[DiscordLogger] localStorage不可 → sessionStorage使用');
        return s;
      } catch {
        console.warn('[DiscordLogger] Storage不可 → メモリのみ（永続なし）');
        const mem = {};
        return {
          getItem: k => (k in mem ? mem[k] : null),
          setItem: (k,v) => { mem[k] = String(v); },
          removeItem: k => { delete mem[k]; }
        };
      }
    }
  })();

  /* =============== Helpers =============== */
  const esc = s => (s||'').replace(/[&<>]/g, m => ({'&':'&amp;','<':'&lt;','>':'&gt;'}[m]));
  const txt = el => (el ? (el.innerText || el.textContent || '').trim() : '');
  const sleep = ms => new Promise(r => setTimeout(r, ms));
  const toAbs = src => { try { return new URL(src, location.origin).href; } catch { return src; } };
  const safeBig = v => { try { return BigInt(String(v)); } catch { return null; } };

  // JST -> yyyymmdd
  const ymdJST = (dateLike) => {
    const d = dateLike ? new Date(dateLike) : new Date();
    const parts = new Intl.DateTimeFormat('ja-JP', {
      timeZone: 'Asia/Tokyo', year: 'numeric', month: '2-digit', day: '2-digit'
    }).formatToParts(d);
    const y = parts.find(p=>p.type==='year').value;
    const m = parts.find(p=>p.type==='month').value;
    const da = parts.find(p=>p.type==='day').value;
    return `${y}${m}${da}`;
  };
  const fileNameFor = iso => `${FILE_PREFIX}-${ymdJST(iso)}.html`;

  // 現在のチャンネルIDをパスから
  const parts = location.pathname.split('/').filter(Boolean); // ["channels","<guild>","<channel>",...]
  const currentChannelId = parts[2] || '';

  /* =============== Content renderers (media/code/links/quotes) =============== */
  const renderMediaTag = (el) => {
    if (el.closest('[class*="reactions"]')) return ''; // reactionの絵文字は除外
    const tag = el.tagName.toLowerCase();

    if (tag === 'video') {
      const src = el.getAttribute('src') || el.querySelector('source')?.getAttribute('src') || '';
      if (!src) return '';
      const abs = /^https?:|^data:/.test(src) ? src : toAbs(src);
      return `<div class="media-wrap"><video class="gif-video" src="${abs}" loop autoplay muted playsinline controls></video></div>`;
    }
    if (tag === 'img') {
      const cls = (el.getAttribute('class') || '').toLowerCase();
      const isEmoji = cls.includes('emoji');
      const isSticker = !!el.closest('[class*="sticker"], [class*="Sticker"]');

      let src = el.getAttribute('src') || el.src || '';
      if (isEmoji && (!src || src.startsWith('/assets/'))) {
        const ch = el.getAttribute('alt') || el.getAttribute('aria-label') || '';
        return ch ? `<span class="emoji-fallback">${esc(ch)}</span>` : '';
      }
      if (!src) return '';
      if (!/^https?:|^data:|^\/\//.test(src)) src = toAbs(src);

      const isGif = /\.gif($|\?)/i.test(src) || /format=gif/i.test(src);
      const klass = isSticker ? 'sticker-img' : (isEmoji ? 'emoji-img' : (isGif ? 'gif-img' : 'msg-img'));
      const alt = esc(el.getAttribute('alt') || '');
      return `<a href="${src}" target="_blank" rel="noopener" class="media-wrap"><img src="${src}" alt="${alt}" class="${klass}"></a>`;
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
      return `<blockquote>${Array.from(node.childNodes).map(renderNode).join('')}</blockquote>`;
    }
    if (tag === 'a') {
      const href = node.getAttribute('href') || '#';
      const label = node.innerText?.trim() || href;
      return `<a href="${href}" target="_blank" rel="noopener">${esc(label)}</a>`;
    }
    if (tag === 'br') return '<br>';
    if (tag === 'img' || tag === 'video') return renderMediaTag(node);

    const blockTags = new Set(['p','div','ul','ol','li']);
    const inner = Array.from(node.childNodes).map(renderNode).join('');
    return blockTags.has(tag) ? `<div>${inner}</div>` : inner;
  };

  const nodeToRow = (node, baseUrl) => {
    // messageId
    let messageId = node.getAttribute('data-list-item-id')?.match(/-(\d+)$/)?.[1] || '';
    if (!messageId) {
      const idCand =
        node.querySelector('[id^="message-content-"]') ||
        node.querySelector('[id*="message-timestamp-"]') ||
        node.querySelector('[id*="message-username"]');
      messageId = idCand?.id?.match(/(\d{16,})$/)?.[1] || '';
    }
    const msgUrl = messageId ? `${baseUrl}/${messageId}` : '';

    // author
    const h3 = node.querySelector('h3');
    const author =
      h3?.querySelector('[class*="username_"]')?.innerText ||
      h3?.querySelector('.username_c19a55')?.innerText || '';

    // time
    const t = node.querySelector('time');
    let iso = '', timeJST = '';
    if (t) {
      iso = t.getAttribute('datetime') || '';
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

    // body
    let contentEl = node.querySelector('[id^="message-content-"]:not([class*="repliedTextContent"])')
                 || node.querySelector('[class*="messageContent"]:not([class*="repliedTextContent"])');
    if (replyWrap && contentEl && replyWrap.contains(contentEl)) contentEl = null;

    let contentHTML = contentEl ? Array.from(contentEl.childNodes).map(renderNode).join('') : esc(txt(node));

    // attachments (outside)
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

    if (replyPreview) {
      const plain = (contentEl ? contentEl.innerText : '') || '';
      if (plain.trim().startsWith(replyPreview.trim())) {
        const rest = plain.replace(replyPreview,'').trim();
        contentHTML = `<div>${esc(rest)}</div>`;
      }
    }

    const html = `
      <div class="msg" data-id="${esc(messageId)}">
        ${avatar ? `<img class="avatar" src="${avatar}" alt="">` : `<div class="avatar"></div>`}
        <div style="flex:1">
          <div class="meta">
            <span class="author">${esc(author||'')}</span>
            ${timeJST ? ` · <span class="time">${msgUrl ? `<a href="${msgUrl}" target="_blank" rel="noopener">${esc(timeJST)}</a>` : esc(timeJST)}</span>` : ``}
          </div>
          ${replyPreview ? `<div class="reply">↩︎ <strong>${esc(replyAuthor||'@unknown')}</strong>: ${esc(replyPreview)}</div>` : ``}
          <div class="content">
            ${contentHTML || ''}
            ${mediaHTML || ''}
          </div>
        </div>
      </div>`;
    return { messageId, iso, html };
  };

  /* =============== HTML skeleton / CSS =============== */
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

  /* =============== File System Access (safe append) =============== */
  let dirHandle = null;
  const ensureFS = async () => {
    if (!('showDirectoryPicker' in window)) throw new Error('File System Access API が必要です（Chrome/Brave）。');
    if (!dirHandle) dirHandle = await window.showDirectoryPicker({ mode: 'readwrite' });
  };
  const getFileHandle = async (name) => dirHandle.getFileHandle(name, { create: true });
  const readText = async fh => { try { const f = await fh.getFile(); return await f.text(); } catch { return ''; } };

  const writeQueues = new Map(); // name -> promise
  const safeWrite = async (name, text) => {
    const prev = writeQueues.get(name) || Promise.resolve();
    const job = prev.then(async () => {
      const fh = await getFileHandle(name);

      // backup
      let backup = '';
      try { const f = await fh.getFile(); backup = await f.text(); } catch {}

      // write & verify
      for (let i=0;i<3;i++) {
        try {
          const w = await fh.createWritable({ keepExistingData: false });
          await w.write(text);
          await w.close();

          const vfh = await getFileHandle(name);
          const vf = await vfh.getFile();
          if (vf.size === 0) throw new Error('zero-byte after write');

          // quick verify marker if skeleton expected
          if (text.includes('<!--LOG-APPEND-POINT-->')) {
            const vt = await vf.text();
            if (!vt.includes('<!--LOG-APPEND-POINT-->')) throw new Error('marker lost');
          }
          return;
        } catch (e) {
          if (i === 2) {
            // rollback
            try {
              const rfh = await getFileHandle(name);
              const w2 = await rfh.createWritable({ keepExistingData: false });
              await w2.write(backup);
              await w2.close();
            } catch {}
            throw e;
          }
          await sleep(200 * (i+1));
        }
      }
    });
    writeQueues.set(name, job.catch(()=>{}));
    return job;
  };

  const appendRowsByDay = async (rows, baseUrl) => {
    if (!rows.length) return;
    await ensureFS();

    const byDay = new Map(); // ymd -> html[]
    for (const r of rows) {
      const ymd = ymdJST(r.iso || Date.now());
      if (!byDay.has(ymd)) byDay.set(ymd, []);
      byDay.get(ymd).push(r.html);
    }

    const marker = '<!--LOG-APPEND-POINT-->';
    for (const [ymd, list] of byDay.entries()) {
      const name = `${FILE_PREFIX}-${ymd}.html`;
      const fh = await getFileHandle(name);
      let cur = await readText(fh);
      if (!cur) cur = skeleton(`Discord Channel Snapshot ${ymd} (JST)`, baseUrl);
      const next = cur.includes(marker) ? cur.replace(marker, `${list.join('\n')}\n${marker}`) : (cur + list.join('\n'));
      await safeWrite(name, next);
    }
  };

  /* =============== State & dedup =============== */
  const state = {
    lastId: storage.getItem(`${KEY_NS}:lastId`) || '',
    seen: (()=>{ try { return new Set(JSON.parse(storage.getItem(`${KEY_NS}:seen`)||'[]')); } catch { return new Set(); } })()
  };
  const remember = (rows) => {
    let maxId = state.lastId;
    for (const r of rows) {
      if (!r.messageId) continue;
      state.seen.add(r.messageId);
      if (!maxId) { maxId = r.messageId; continue; }
      const A = safeBig(r.messageId), B = safeBig(maxId);
      if (A!==null && B!==null && A > B) maxId = r.messageId;
    }
    // trim
    if (state.seen.size > 25000) state.seen = new Set(Array.from(state.seen).slice(-18000));
    storage.setItem(`${KEY_NS}:lastId`, maxId || '');
    storage.setItem(`${KEY_NS}:seen`, JSON.stringify(Array.from(state.seen)));
    state.lastId = maxId || state.lastId;
  };

  /* =============== Collect / Observe =============== */
  const baseUrl = `${location.origin}/channels/${parts[1] || '@me'}/${currentChannelId}`;
  const qMessages = () => document.querySelectorAll('div[role="article"][class*="message_"], div[role="article"].message__5126c');

  const collectNewVisible = () => {
    const out = [];
    qMessages().forEach(n => {
      const row = nodeToRow(n, baseUrl);
      if (!row.messageId) return;
      if (state.seen.has(row.messageId)) return;
      out.push(row);
    });
    out.sort((a,b) => {
      const A = safeBig(a.messageId), B = safeBig(b.messageId);
      if (A===null || B===null) return 0;
      return A < B ? -1 : A > B ? 1 : 0;
    });
    return out;
  };

  const scrollerEl = () => document.querySelector('[class*="scrollerBase"]') || document.querySelector('[data-list-id="chat-messages"]')?.parentElement;

  let observer = null, running = false, autoBottom = true;
  const startLive = () => {
    if (running) return;
    running = true;
    observer = new MutationObserver(async () => {
      const rows = collectNewVisible();
      if (!rows.length) return;
      try {
        await appendRowsByDay(rows, baseUrl);
        remember(rows);
        setStatus(`記録中… lastId: ${state.lastId}`);
        if (autoBottom) {
          const sc = scrollerEl(); if (sc) sc.scrollBy({ top: 40, behavior: 'smooth' });
        }
      } catch (e) {
        console.warn('[DiscordLogger] write error:', e);
      }
    });
    observer.observe(document.body, { childList: true, subtree: true });
    console.log('🔴 Discord Logger: live started');
  };
  const stopLive = () => { running = false; if (observer){observer.disconnect(); observer=null;} console.log('⏸️ Discord Logger: stopped'); };

  const backfillSinceLast = async (maxSteps=600) => {
    let steps=0;
    while (steps++ < maxSteps) {
      const rows = collectNewVisible().filter(r => {
        if (!state.lastId) return true;
        const A = safeBig(r.messageId), B = safeBig(state.lastId);
        return (A!==null && B!==null) ? A > B : true;
      });
      if (rows.length) { await appendRowsByDay(rows, baseUrl); remember(rows); }

      const sc = scrollerEl(); if (!sc) break;
      sc.scrollTo({ top: 0, behavior: 'auto' });
      await sleep(800);

      // 充分戻ったら終了判定
      let minId = null;
      qMessages().forEach(n=>{
        const id = n.getAttribute('data-list-item-id')?.match(/-(\d+)$/)?.[1];
        if (id) minId = !minId ? id : ((safeBig(id) < safeBig(minId)) ? id : minId);
      });
      if (state.lastId && minId && safeBig(minId) <= safeBig(state.lastId)) break;
    }
    // 最後にもう一度
    const last = collectNewVisible().filter(r => {
      if (!state.lastId) return true;
      const A = safeBig(r.messageId), B = safeBig(state.lastId);
      return (A!==null && B!==null) ? A > B : true;
    });
    if (last.length) { await appendRowsByDay(last, baseUrl); remember(last); }
    setStatus(`回収完了。lastId: ${state.lastId||'-'}`);
  };

  /* =============== GUI (draggable) =============== */
  const panel = document.createElement('div');
  panel.style.cssText='position:fixed;left:20px;top:80px;z-index:999999;background:#0e1319;border:1px solid #263043;border-radius:10px;padding:10px;color:#e6edf3;font:12px/1.3 system-ui;box-shadow:0 6px 20px rgba(0,0,0,.4)';
  panel.innerHTML = `
    <div style="display:flex;align-items:center;gap:8px;cursor:move" id="dl-drag">
      <div style="font-weight:700">Discord Logger</div>
      <div style="opacity:.7">(channel: ${TARGET_CHANNEL_ID})</div>
    </div>
    <div style="display:flex;gap:6px;flex-wrap:wrap;margin-top:6px">
      <button id="dl-pick"  style="padding:4px 8px;border-radius:6px;border:1px solid #334155;background:#111827;color:#e6edf3;cursor:pointer">フォルダ選択</button>
      <button id="dl-start" style="padding:4px 8px;border-radius:6px;border:1px solid #334155;background:#0b5;color:#fff;cursor:pointer">記録開始</button>
      <button id="dl-stop"  style="padding:4px 8px;border-radius:6px;border:1px solid #334155;background:#555;color:#fff;cursor:pointer">停止</button>
    </div>
    <div style="display:flex;gap:8px;margin-top:6px;align-items:center">
      <button id="dl-backfill" style="padding:4px 8px;border-radius:6px;border:1px solid #334155;background:#1f2937;color:#e6edf3;cursor:pointer">取りこぼし回収</button>
      <label style="display:flex;gap:6px;align-items:center;user-select:none">
        <input type="checkbox" id="dl-autoscroll" checked>
        <span>新着読み込みのため最下端へ軽スクロール</span>
      </label>
    </div>
    <div id="dl-status" style="opacity:.85;margin-top:6px">待機中… lastId: ${esc(storage.getItem(`${KEY_NS}:lastId`)||'-')}</div>`;
  document.body.appendChild(panel);
  const setStatus = m => panel.querySelector('#dl-status').textContent = m;

  // Drag
  (() => {
    const header = panel.querySelector('#dl-drag');
    let sx=0, sy=0, ox=0, oy=0, dragging=false;
    const onDown = e => { dragging=true; sx=e.clientX; sy=e.clientY; const r=panel.getBoundingClientRect(); ox=r.left; oy=r.top; e.preventDefault(); };
    const onMove = e => { if(!dragging) return; const nx=ox+(e.clientX-sx), ny=oy+(e.clientY-sy); panel.style.left=nx+'px'; panel.style.top=ny+'px'; };
    const onUp = () => { dragging=false; };
    header.addEventListener('mousedown', onDown);
    window.addEventListener('mousemove', onMove);
    window.addEventListener('mouseup', onUp);
  })();

  // Buttons
  panel.querySelector('#dl-autoscroll').onchange = e => { autoBottom = !!e.target.checked; };
  panel.querySelector('#dl-pick').onclick = async () => {
    try {
      await ensureFS();
      setStatus('保存フォルダ OK');
    } catch (e) { alert(e.message || e); }
  };
  panel.querySelector('#dl-start').onclick = async () => {
    try {
      if (currentChannelId !== TARGET_CHANNEL_ID) {
        alert(`このタブは channel ${currentChannelId} です。ターゲット(${TARGET_CHANNEL_ID})を開いてから実行してください。`);
        return;
      }
      if (!dirHandle) await ensureFS();
      // 初期一括
      const initial = collectNewVisible();
      if (initial.length) { await appendRowsByDay(initial, baseUrl); remember(initial); }
      startLive();
      setStatus(`記録中… lastId: ${state.lastId || '-'}`);
    } catch (e) { alert(e.message || e); }
  };
  panel.querySelector('#dl-stop').onclick = () => { stopLive(); setStatus(`停止中。lastId: ${state.lastId||'-'}`); };
  panel.querySelector('#dl-backfill').onclick = async () => {
    try {
      stopLive();
      setStatus('回収中…');
      await backfillSinceLast(600);
      startLive();
    } catch (e) { alert(e.message || e); }
  };

  // FYI
  console.log('✅ 準備完了: フォルダ選択 → 記録開始。JSTで日次ファイルに安全追記します。');
})();

```
