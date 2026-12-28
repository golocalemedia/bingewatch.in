// BingeWatch build: TVmaze schedules + official YouTube trailer feeds + publisher RSS headlines + our own summaries
// -> a static multi-page site in dist/. Run: node build.mjs (Node 18+, no packages). GitHub Actions runs it every 5 minutes.
import fs from 'node:fs';
const read = f => JSON.parse(fs.readFileSync(new URL('./' + f, import.meta.url)));
const cfg = read('feeds.json'), content = read('content.json');
const S = cfg.site, base = S.url.replace(/\/$/, ''), SAFE = cfg.safety || {};
const F = cfg.features || {}, on = k => F[k] !== false;
const FB = cfg.firebase && cfg.firebase.projectId && cfg.firebase.apiKey ? cfg.firebase : null;
const UA = { 'user-agent': 'BingeWatchBot/1.0 (+' + base + ')' };
const sleep = ms => new Promise(r => setTimeout(r, ms));
const get = async (url, tries = 2) => {
  for (let i = 0; ; i++) {
    try { const r = await fetch(url, { headers: UA, signal: AbortSignal.timeout(15000) }); if (r.status === 429 && i < tries) { await sleep(2000); continue; } if (!r.ok) throw new Error('HTTP ' + r.status); return r; }
    catch (e) { if (i >= tries) throw e; await sleep(800); }
  }
};
const getJSON = async u => (await get(u)).json();
const getText = async u => (await get(u)).text();
const esc = s => String(s == null ? '' : s).replace(/[&<>"']/g, c => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;' }[c]));
const strip = h => String(h || '').replace(/<[^>]*>/g, ' ').replace(/&amp;/g, '&').replace(/&quot;/g, '"').replace(/&#0?39;|&apos;/g, "'").replace(/&nbsp;/g, ' ').replace(/&[a-z#0-9]+;/gi, ' ').replace(/\s+/g, ' ').trim();
const slugify = s => String(s).toLowerCase().normalize('NFKD').replace(/[\u0300-\u036f]/g, '').replace(/&/g, ' and ').replace(/[^a-z0-9]+/g, '-').replace(/^-|-$/g, '').slice(0, 70) || 'show';
const norm = t => ' ' + String(t).toLowerCase().replace(/[’']/g, "'").replace(/[^\p{L}\p{N}'+]+/gu, ' ') + ' ';
const has = (text, words) => { const s = norm(text); return (words || []).some(w => s.includes(' ' + norm(w).trim() + ' ')); };
const okUrl = u => /^https:\/\//.test(u || '');
const host = u => { try { return new URL(u).hostname.replace(/^www\./, ''); } catch (e) { return ''; } };
const BET = /\b(bet|bets|betting|odds|wager\w*|gambl\w*|casino\w*|sportsbook\w*|satta|matka|lotter(y|ies)|jackpot|poker|roulette)\b/i;
const unsafeText = t => has(t, SAFE.blockWords) || BET.test(t);
const istNow = new Date(Date.now() + 5.5 * 36e5);
const ymd = d => d.toISOString().slice(0, 10);
const dayOffset = n => { const d = new Date(istNow); d.setUTCDate(d.getUTCDate() + n); return ymd(d); };
const TODAY = dayOffset(0);
const fmtDay = iso => new Date(iso + 'T00:00:00Z').toLocaleDateString('en-IN', { weekday: 'short', day: 'numeric', month: 'short', timeZone: 'UTC' });
const CATS = {
  ott: { name: 'OTT originals', short: 'OTT', blurb: 'New seasons and series from Netflix, Prime Video, Disney+, Apple TV+ and other streaming platforms.' },
  series: { name: 'TV series', short: 'Series', blurb: 'The drama, crime, fantasy and sci-fi series people are talking about this week, from TV channels around the world.' },
  sitcoms: { name: 'Sitcoms & comedy', short: 'Sitcoms', blurb: 'Comfort comedies, new sitcom episodes and the funniest shows to binge.' },
  anime: { name: 'Anime', short: 'Anime', blurb: 'This season\'s anime, airing this week, with where to stream each show.' },
  kdrama: { name: 'K-Drama', short: 'K-Drama', blurb: 'Korean dramas airing now, with episode progress and where to watch.' }
};

// 0. Last good state from the live site: past days' schedules and last week's ranks
let prev = null;
try { prev = await getJSON(base + '/data/state.json'); console.log('previous state loaded'); } catch (e) { console.log('no previous state (first run?)', e.message); }
const prevSched = (prev && prev.sched) || {};

// 1. TVmaze schedules: today and yesterday every run; other days refreshed hourly
const T = cfg.tvmaze || {};
const sources = [...(T.web ? [['web', 'https://api.tvmaze.com/schedule/web?country=&date=']] : []), ...(T.countries || []).map(c => [c, `https://api.tvmaze.com/schedule?country=${c}&date=`])];
const sched = {}; const shows = new Map(); let tvOk = 0, tvFail = 0;
const keepShow = s => {
  if (!s || !s.id) return;
  const ch = s.webChannel || s.network || {};
  shows.set(s.id, {
    id: s.id, name: s.name, type: s.type, lang: s.language, genres: s.genres || [], weight: s.weight || 0, runtime: s.averageRuntime || s.runtime || 0,
    days: (s.schedule && s.schedule.days) || [], ch: ch.name || '', chSite: ch.officialSite || '', chCountry: (ch.country && ch.country.code) || '', web: !!s.webChannel,
    site: s.officialSite || '', img: s.image ? (s.image.original || s.image.medium) : '', imgM: s.image ? (s.image.medium || s.image.original) : '',
    summary: strip(s.summary), premiered: s.premiered || '', status: s.status || '', url: s.url || '', rating: (s.rating && s.rating.average) || null
  });
};
for (let n = -(T.pastDays || 6); n <= (T.futureDays || 7); n++) {
  const day = dayOffset(n);
  for (const [src, u] of sources) {
    const key = src + ':' + day, old = prevSched[key];
    const fresh = old && (n < -1 || (n > 0 && Date.now() - old.at < 36e5));
    if (fresh) { sched[key] = old; for (const s of old.shows || []) keepShow(s); continue; }
    try {
      const arr = await getJSON(u + day);
      const eps = [], showList = new Map();
      for (const e of arr) {
        const s = (e._embedded && e._embedded.show) || e.show; if (!s) continue;
        if (!(cfg.languages || []).includes(s.language)) continue;
        eps.push({ sid: s.id, se: e.season, n: e.number, title: e.name || '', date: e.airdate || day, at: e.airstamp || '' });
        showList.set(s.id, s);
      }
      sched[key] = { at: Date.now(), eps, shows: [...showList.values()] };
      for (const s of showList.values()) keepShow(s);
      tvOk++; await sleep(250);
    } catch (e) { tvFail++; console.error('tvmaze failed', key, e.message); if (old) { sched[key] = old; for (const s of old.shows || []) keepShow(s); } }
  }
}
console.log(`tvmaze: ${tvOk} fetched, ${tvFail} failed, ${shows.size} shows`);

// 2. Brand safety and sections
const blockedShows = new Set((SAFE.blockShows || []).map(x => x.toLowerCase()));
const safeShow = s => !(s.type !== 'Scripted' && s.type !== 'Animation')
  && !s.genres.some(g => (SAFE.blockGenres || []).includes(g))
  && !blockedShows.has(s.name.toLowerCase())
  && !has(s.name + ' ' + s.summary, SAFE.blockShowWords)
  && !BET.test(s.name)
  && !(SAFE.skipDailyShows && s.days.length >= 5)
  && !(SAFE.skipSoaps && s.days.length >= 4)
  && !(SAFE.blockChannels || []).some(ch => ch.toLowerCase() === String(s.ch).toLowerCase())
  && !(s.type === 'Animation' && s.lang !== 'Japanese' && !s.genres.includes('Family'));
const catOf = s => {
  if (s.lang === 'Japanese') return s.type === 'Animation' || s.genres.includes('Anime') ? 'anime' : null;
  if (s.lang === 'Korean') return s.type === 'Scripted' ? 'kdrama' : null;
  if (s.type !== 'Scripted') return null;
  if (s.genres.includes('Comedy') && s.runtime && s.runtime <= 35) return 'sitcoms';
  return s.web ? 'ott' : 'series';
};
const allEps = Object.values(sched).flatMap(x => x.eps || []);
const epsBy = new Map(); for (const e of allEps) { if (!epsBy.has(e.sid)) epsBy.set(e.sid, []); epsBy.get(e.sid).push(e); }
for (const l of epsBy.values()) l.sort((a, b) => (a.at || a.date).localeCompare(b.at || b.date));
const used = new Set(); const slugOf = new Map();
const mkSlug = (key, name) => { if (slugOf.has(key)) return slugOf.get(key); let s = slugify(name), i = 2; while (used.has(s)) s = slugify(name) + '-' + i++; used.add(s); slugOf.set(key, s); return s; };
const sums = content.summaries || [];
const sumFor = name => sums.find(x => x.name.toLowerCase() === String(name).toLowerCase());
const live = [];
for (const s of shows.values()) {
  if (!safeShow(s)) continue;
  const c = catOf(s); if (!c) continue;
  const eps = epsBy.get(s.id) || [];
  if (SAFE.skipSoaps && eps.some(e => e.se >= 1900)) continue; // seasons numbered by year: daily soaps
  const past = eps.filter(e => e.date <= TODAY && e.date >= dayOffset(-6)), next = eps.find(e => e.date > TODAY || (e.date === TODAY && e.at && new Date(e.at) > new Date()));
  s.cat = c; s.slug = mkSlug('tv' + s.id, s.name); s.last = past[past.length - 1] || null; s.next = next || null; s.eps = eps; s.sum = sumFor(s.name);
  live.push(s);
}
// watch link: the show's own page on the platform's domain, else the platform's home page
const platformUrl = s => {
  const home = (cfg.platforms || {})[s.ch] || (okUrl(s.chSite) ? s.chSite : '');
  if (okUrl(s.site) && home && host(s.site).endsWith(host(home).split('.').slice(-2).join('.'))) return s.site;
  return home || (okUrl(s.site) ? s.site : '');
};
for (const s of live) s.watch = platformUrl(s);

// 3. Top 10s: shows with an episode in the last 7 days or tomorrow, by TVmaze popularity; fan favourites fill the gaps
const score = s => s.weight + (s.last ? 5 : 0) + (s.last && s.last.n === 1 ? 4 : 0);
const curated = sums.map(x => ({ curated: true, name: x.name, cat: x.cat, slug: mkSlug('c:' + x.name, x.name), sum: x, ch: x.where, img: '', weight: 0 }));
for (const c of curated) { const m = live.find(s => s.name.toLowerCase() === c.name.toLowerCase()); if (m) { c.dup = true; slugOf.set('c:' + c.name, m.slug); c.slug = m.slug; } }
const fans = curated.filter(c => !c.dup);
const top = {};
for (const c of Object.keys(CATS)) {
  const hot = live.filter(s => s.cat === c && (s.last || (s.next && s.next.date <= dayOffset(1)))).sort((a, b) => score(b) - score(a)).slice(0, 10);
  const fill = fans.filter(f => f.cat === c).slice(0, 10 - hot.length);
  top[c] = [...hot, ...fill];
}
const overall = live.filter(s => s.last).sort((a, b) => score(b) - score(a)).slice(0, 10);
// movement against last week's final ranks (ISO week in IST)
const isoWeek = d => { const t = new Date(Date.UTC(d.getUTCFullYear(), d.getUTCMonth(), d.getUTCDate())); const day = t.getUTCDay() || 7; t.setUTCDate(t.getUTCDate() + 4 - day); const y0 = new Date(Date.UTC(t.getUTCFullYear(), 0, 1)); return t.getUTCFullYear() + '-W' + Math.ceil(((t - y0) / 864e5 + 1) / 7); };
const week = isoWeek(istNow);
const ranksNow = Object.fromEntries([['all', overall.map(s => s.slug)], ...Object.entries(top).map(([c, l]) => [c, l.map(s => s.slug)])]);
const lastWeek = prev && prev.week === week ? prev.last : (prev && prev.ranks) || null;
const move = (c, slug, i) => {
  if (!lastWeek || !lastWeek[c]) return '';
  const j = lastWeek[c].indexOf(slug);
  if (j < 0) return '<span class="mv n">New</span>';
  if (j === i) return '';
  return j > i ? `<span class="mv u" title="Up from ${j + 1}">&#9650; ${j - i}</span>` : `<span class="mv d" title="Down from ${j + 1}">&#9660; ${i - j}</span>`;
};

// 4. Official trailers from YouTube channel feeds
const trailers = [];
for (const ch of cfg.trailerChannels || []) {
  try {
    const xml = await getText('https://www.youtube.com/feeds/videos.xml?channel_id=' + encodeURIComponent(ch.id));
    const author = strip((xml.match(/<author>\s*<name>([\s\S]*?)<\/name>/) || [])[1]);
    if (!author.toLowerCase().includes(ch.name.toLowerCase())) { console.error('trailer channel name mismatch, skipped', ch.id, author); continue; }
    let n = 0;
    for (const e of xml.match(/<entry>[\s\S]*?<\/entry>/g) || []) {
      const id = (e.match(/<yt:videoId>([\w-]{11})<\/yt:videoId>/) || [])[1];
      const title = strip((e.match(/<title>([\s\S]*?)<\/title>/) || [])[1]);
      const pub = new Date((e.match(/<published>([^<]+)<\/published>/) || [])[1] || 0);
      if (!id || !/\b(trailer|teaser)\b/i.test(title) || unsafeText(title) || Date.now() - pub > 45 * 864e5) continue;
      trailers.push({ id, title, ch: author, cat: ch.cat, d: pub }); n++;
    }
    console.log('trailers ok', author, n);
  } catch (e) { console.error('trailer feed failed', ch.name, e.message); }
}
trailers.sort((a, b) => b.d - a.d);
const trailerFor = name => { const k = norm(name).trim(); if (k.length < 4) return null; return trailers.find(t => norm(t.title).includes(' ' + k + ' ')) || null; };

// 5. Publisher headlines (headline + link only)
const tag = (x, n) => { const m = x.match(new RegExp(`<${n}[^>]*>([\\s\\S]*?)</${n}>`, 'i')); return m ? strip(m[1].replace(/<!\[CDATA\[([\s\S]*?)\]\]>/g, '$1')) : ''; };
const heads = []; let feedsOk = 0;
for (const f of cfg.feeds || []) {
  if (!okUrl(f.url)) continue;
  try {
    const xml = await getText(f.url); let n = 0;
    for (const it of [...(xml.match(/<item[\s>][\s\S]*?<\/item>/gi) || []), ...(xml.match(/<entry[\s>][\s\S]*?<\/entry>/gi) || [])]) {
      const t = tag(it, 'title'); const u = (tag(it, 'link') || (it.match(/<link[^>]*href="([^"]+)"/i) || [])[1] || '').replace(/&amp;/g, '&');
      const d = new Date(tag(it, 'pubDate') || tag(it, 'published') || tag(it, 'updated') || tag(it, 'dc:date') || Date.now());
      if (!t || !okUrl(u) || unsafeText(t + ' ' + u)) continue;
      if (f.onlyIf && !has(t, cfg[f.onlyIf])) continue;
      if (Date.now() - d > 14 * 864e5) continue;
      let c = f.cat; for (const [k, w] of Object.entries(cfg.routeWords || {})) if (has(t, w)) { c = k; break; }
      heads.push({ c, t, s: f.source, u, d: isNaN(d) ? new Date() : d, review: /\breview\b/i.test(t) }); n++;
    }
    feedsOk++; console.log('feed ok', f.source, n);
  } catch (e) { console.error('feed failed', f.source, e.message); }
}
const seenH = new Set(); const perC = {};
const news = heads.sort((a, b) => b.d - a.d).filter(h => { const k = h.t.toLowerCase().replace(/\W/g, '').slice(0, 60); if (seenH.has(k)) return false; seenH.add(k); perC[h.c] = (perC[h.c] || 0) + 1; return perC[h.c] <= (cfg.perCategory || 24); });
const newsFor = name => { const k = norm(name).trim(); if (k.length < 4) return []; return news.filter(h => norm(h.t).includes(' ' + k + ' ')).slice(0, 8); };

if (!live.length && !news.length && !trailers.length) { console.error('nothing fetched; keeping the live site as it is'); process.exit(1); }

// 6. Page parts
const heart = '<svg viewBox="0 0 24 24" aria-hidden="true"><path d="M12 21s-7.5-4.6-9.5-9.3C1 8.2 3.4 4.5 7 4.5c2 0 3.6 1.1 5 3 1.4-1.9 3-3 5-3 3.6 0 6 3.7 4.5 7.2C19.5 16.4 12 21 12 21z" fill="currentColor"/></svg>';
const playSvg = '<svg width="20" height="20" viewBox="0 0 16 16" aria-hidden="true"><path d="M4 2.5v11l9-5.5z" fill="#1a0f1f"/></svg>';
const pal = [['#ff6b4a', '#a8244f'], ['#ffd45c', '#e0703a'], ['#6bc4ff', '#3a4fd1'], ['#c98bff', '#6b2fb3'], ['#7be0a6', '#1d8a7a'], ['#ff8ab8', '#c2366e']];
const ph = (name, i = name.length) => `<div class="ph" style="background:linear-gradient(150deg,${pal[i % pal.length][0]},${pal[i % pal.length][1]})">${esc(name)}</div>`;
const pic = (s, big) => s.img ? `<img src="${esc(big ? s.img : (s.imgM || s.img))}" alt="${esc(s.name)} poster" loading="lazy" decoding="async">` : ph(s.name);
const credit = s => s.img ? `<div class="cr">Image courtesy: <a href="${esc(s.url)}" rel="nofollow">TVmaze</a></div>` : '';
const showHref = s => `/show/${s.slug}.html`;
const heartBtn = s => `<button class="icon" type="button" data-heart="${esc(s.slug)}" data-name="${esc(s.name)}" aria-label="Save ${esc(s.name)} to My list">${heart}</button>`;
const epLabel = e => e ? `S${e.se || '?'} E${e.n || '?'}` : '';
const subLine = s => s.curated ? `Fan favourite · ${esc(s.sum.where)}` : `${esc(s.genres.slice(0, 2).join(', ') || CATS[s.cat].short)} · ${esc(s.ch)}${s.last ? ' · ' + epLabel(s.last) + ' out' : (s.next ? ' · ' + epLabel(s.next) + ' ' + fmtDay(s.next.date) : '')}`;
const watchBtn = (s, cls = 'b1') => s.watch ? `<a class="${cls}" href="${esc(s.watch)}" rel="nofollow noopener" target="_blank">Watch on ${esc(s.ch || 'the platform')}</a>` : '';
const t10 = (list, c) => `<ol class="t10">${list.map((s, i) => `<li><div class="rk">${i + 1}</div><a href="${showHref(s)}" tabindex="-1">${pic(s)}</a><div><h3><a href="${showHref(s)}">${esc(s.name)}</a>${move(c, s.slug, i)}</h3><div class="sub">${subLine(s)}</div>${credit(s)}</div><div class="acts">${s.watch ? `<a class="icon" href="${esc(s.watch)}" rel="nofollow noopener" target="_blank" aria-label="Watch ${esc(s.name)} on ${esc(s.ch)}">${playSvg.replace('#1a0f1f', 'currentColor')}</a>` : ''}${heartBtn(s)}</div></li>`).join('')}</ol>`;
const trCard = t => `<button class="tr" type="button" data-yt="${esc(t.id)}" data-title="${esc(t.title)}"><div class="th"><img src="https://i.ytimg.com/vi/${esc(t.id)}/hqdefault.jpg" alt="" loading="lazy"><span class="play">${playSvg}</span></div><h3>${esc(t.title)}</h3><div class="cr">Thumbnail courtesy: ${esc(t.ch)} on YouTube</div></button>`;
const reel = (list, id) => list.length ? `<div class="reel" id="${id}">${list.map(trCard).join('')}</div>` : '<p class="note">New official trailers appear here as studios post them.</p>';
const reelHead = (title, id, more) => `<div class="sh"><h2>${title}</h2><div class="arr">${more ? `<a href="${more}" style="align-self:center;margin-right:8px">All trailers</a>` : ''}<button type="button" data-reel="-1" data-for="${id}" aria-label="Previous">&#8592;</button><button type="button" data-reel="1" data-for="${id}" aria-label="Next">&#8594;</button></div></div>`;
const newsList = list => list.length ? `<ul class="news">${list.map(h => `<li><a href="${esc(h.u)}" rel="nofollow noopener" target="_blank"><h3>${esc(h.t)}</h3><small>${esc(h.s)} · ${h.d.toLocaleDateString('en-IN', { day: 'numeric', month: 'short', timeZone: 'Asia/Kolkata' })}</small></a></li>`).join('')}</ul>` : '<p class="note">Fresh headlines load with the next update.</p>';
const sumCard = (x, s) => `<article class="sum"><h3><a href="/show/${esc(s.slug)}.html">${esc(x.name)}</a></h3><div class="chips"><span class="chip">${esc(x.eps)}</span><span class="chip">${esc(x.where)}</span></div><p>${esc(x.premise)}</p><p class="verdict">${esc(x.verdict)}</p><button class="spoil" type="button" data-sp="${esc(x.spoiler)}">Tap to show spoilers</button><button class="share" type="button" data-share="/show/${esc(s.slug)}.html" data-title="${esc(x.name)} in 60 seconds">Share</button></article>`;
const slugFor = x => ({ slug: slugOf.get('c:' + x.name) || mkSlug('c:' + x.name, x.name) });
const days = [...Array(7)].map((_, i) => dayOffset(i));
const dropsFor = filter => days.map(d => [d, live.filter(s => filter(s)).flatMap(s => s.eps.filter(e => e.date === d).slice(0, 1).map(e => [s, e])).sort((a, b) => score(b[0]) - score(a[0])).slice(0, 12)]);
const dropsBlock = filter => { const dd = dropsFor(filter); return `<div class="days scroll">${dd.map(([d], i) => `<button type="button" data-d="${d}" aria-pressed="${i === 0}">${i === 0 ? 'Today' : fmtDay(d).split(' ')[0]}<b>${d.slice(8)}</b></button>`).join('')}</div>${dd.map(([d, l], i) => `<div class="drops" data-day="${d}"${i ? ' hidden' : ''}>${l.length ? l.map(([s, e]) => `<a class="drop" href="${showHref(s)}">${pic(s)}<div><h3>${esc(s.name)}${e.n === 1 ? '<span class="tag">Premiere</span>' : ''}</h3><p>${epLabel(e)} · ${esc(s.ch)}</p></div></a>`).join('') : '<p class="note">Nothing big lands this day.</p>'}</div>`).join('')}`; };
const premiere = live.filter(s => s.next && s.next.n === 1 && s.next.at && new Date(s.next.at) > new Date()).sort((a, b) => score(b) - score(a))[0];
const quizCard = `<div class="card" id="quiz"><h3>Quiz of the day</h3><div class="note">Guess the show from three clues</div><ul class="clues" id="clues"></ul><div class="ans" id="ans"></div><div class="streak"><b id="stk">0</b> day streak</div><div class="note" id="qmsg" aria-live="polite"></div></div>`;
const fanCard = `<div class="card"><h3>Your fan level</h3><div class="note">Saved on this device</div><div class="badges" id="badges"></div></div>`;
const cdCard = premiere ? `<div class="card"><h3>Next big premiere</h3><a href="${showHref(premiere)}">${esc(premiere.name)}, season ${premiere.next.se}</a><div class="note">${esc(premiere.ch)}</div><div class="cd" data-cd="${esc(premiere.next.at)}"></div></div>` : '';
const side = `<aside class="side">${on('quiz') ? quizCard : ''}<div class="ad mr" id="ad-mrec-1"></div>${on('countdown') ? cdCard : ''}${on('fanBadges') ? fanCard : ''}<div class="stick"><div class="ad sk" id="ad-sky"></div></div></aside>`;
const videoAd = on('videoAd') && cfg.ads && cfg.ads.videoAdTag ? `<div id="vidad" hidden style="margin-block:28px"><div class="note">Advertisement</div><div class="vid"></div></div>` : '';

// header with a dropdown of each section's Top 10
const ddMenu = (cur) => {
  const item = (k, label, list, href, blurb) => `<details class="dd${cur === k ? ' cur' : ''}"><summary>${label}</summary><div class="panel"><div class="wrap"><div><strong>Top 10 ${esc(label)} this week</strong><ol>${list.map((s, i) => `<li><a href="${s.href || showHref(s)}"><b>${i + 1}</b>${s.img ? `<img src="${esc(s.imgM || s.img)}" alt="" loading="lazy">` : `<span class="ph" style="font-size:0;padding:0"></span>`}<span>${esc(s.name)}<small>${esc(s.small || s.ch || '')}</small></span></a></li>`).join('')}</ol><a class="all" href="${href}">See all ${esc(label)}</a></div><aside><p>${esc(blurb)}</p></aside></div></div></details>`;
  return `<nav class="menu" aria-label="Sections">
${Object.entries(CATS).map(([k, c]) => item(k, c.short, top[k], `/${k}.html`, c.blurb)).join('')}
${item('trailers', 'Trailers', trailers.slice(0, 10).map(t => ({ name: t.title, href: '/trailers.html#t-' + t.id, small: t.ch })), '/trailers.html', 'Official trailers only, straight from studio, streamer and game channels.')}
${item('reviews', 'Reviews', news.filter(h => h.review).slice(0, 10).map(h => ({ name: h.t, href: h.u, small: h.s })), '/reviews.html', 'The latest TV, anime and game reviews from critics, each linked to the full review.')}
${item('games', 'Games', news.filter(h => h.c === 'games').slice(0, 10).map(h => ({ name: h.t, href: h.u, small: h.s })), '/games.html', 'Game reviews, trailers and news.')}
<a class="dd" href="/calendar.html" style="text-decoration:none"><span style="display:flex;padding:8px 14px;color:var(--mut);font-weight:600;min-height:40px;align-items:center">Calendar</span></a>
<a class="dd" href="/fandoms.html" style="text-decoration:none"><span style="display:flex;padding:8px 14px;color:var(--mut);font-weight:600;min-height:40px;align-items:center">Fandoms</span></a>
</nav>`;
};
const ads = cfg.ads && /^\d+$/.test(cfg.ads.network || '') ? cfg.ads : null;
const adsHead = `${cfg.adsense ? `<script async src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js?client=${esc(cfg.adsense)}" crossorigin="anonymous"></script>` : ''}${ads ? '<script async src="https://securepubads.g.doubleclick.net/tag/js/gpt.js" crossorigin="anonymous"></script>' : ''}`;
// Ad Manager: define only the boxes present on the page, plus Google's own full-screen, anchor and side-rail formats
const adsBody = ads ? `<script>window.googletag=window.googletag||{cmd:[]};googletag.cmd.push(function(){var U=${JSON.stringify(Object.fromEntries(Object.entries(ads.units).map(([k, u]) => [k, ['/' + ads.network + '/' + u.unit, u.sizes]])))},O=${JSON.stringify(Object.fromEntries(Object.entries(ads.outOfPage || {}).map(([k, u]) => [k, '/' + ads.network + '/' + u])))},F=googletag.enums.OutOfPageFormat,ids=[];
var lb=googletag.sizeMapping().addSize([761,0],[[728,90]]).addSize([0,0],[[320,50]]).build();
Object.keys(U).forEach(function(id){if(!document.getElementById(id))return;var s=googletag.defineSlot(U[id][0],U[id][1],id);if(!s)return;if(id==='ad-leaderboard')s.defineSizeMapping(lb);s.addService(googletag.pubads());ids.push(id);});
var oop=[];if(O.interstitial&&${on('interstitialAd')})oop.push([O.interstitial,F.INTERSTITIAL]);if(O.anchor&&${on('anchorAd')})oop.push([O.anchor,F.BOTTOM_ANCHOR]);if(innerWidth>=1500&&${on('sideRailAds')}){if(O.leftRail)oop.push([O.leftRail,F.LEFT_SIDE_RAIL]);if(O.rightRail)oop.push([O.rightRail,F.RIGHT_SIDE_RAIL]);}
var shown=[];oop.forEach(function(o){var s=googletag.defineOutOfPageSlot(o[0],o[1]);if(s){s.addService(googletag.pubads());shown.push(s);}});
googletag.pubads().enableSingleRequest();googletag.pubads().collapseEmptyDivs();googletag.enableServices();ids.forEach(function(id){googletag.display(id);});shown.forEach(function(s){googletag.display(s);});});</script>${ads.videoAdTag ? `<script>window.BW_VAST=${JSON.stringify(ads.videoAdTag)};</script>` : ''}` : '';
const year = new Date().getFullYear();
const layout = ({ path, title, desc, cur, body, og, extra = '' }) => `<!doctype html><html lang="en"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width, initial-scale=1">
<title>${esc(title)}</title><meta name="description" content="${esc(desc)}"><link rel="canonical" href="${base}${path}">
<meta property="og:type" content="website"><meta property="og:site_name" content="${esc(S.name)}"><meta property="og:title" content="${esc(title)}"><meta property="og:description" content="${esc(desc)}"><meta property="og:url" content="${base}${path}">${og ? `<meta property="og:image" content="${esc(og)}"><meta name="twitter:card" content="summary_large_image">` : '<meta name="twitter:card" content="summary">'}
<meta name="theme-color" content="#1a0f1f"><link rel="icon" href="/favicon.svg" type="image/svg+xml"><link rel="alternate" type="application/rss+xml" title="${esc(S.name)}" href="${base}/rss.xml">
<link rel="preconnect" href="https://fonts.googleapis.com"><link href="https://fonts.googleapis.com/css2?family=Archivo:wght@600;800;900&family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet"><link rel="stylesheet" href="/site.css?v=${year}">
${on('installApp') ? '<link rel="manifest" href="/manifest.webmanifest">' : ''}${adsHead}${extra}</head><body data-preview="${on('trailerPreview') ? 1 : 0}">
<header class="hd"><div class="wrap"><div class="top"><a class="logo" href="/" aria-label="${esc(S.name)} home"><svg width="34" height="30" viewBox="0 0 34 30" aria-hidden="true"><rect x="1" y="1" width="32" height="22" rx="6" fill="#ff6b4a"/><path d="M14 7.5v9l7.5-4.5z" fill="#1a0f1f"/><rect x="10" y="26" width="14" height="3" rx="1.5" fill="#ffd45c"/></svg><span><b>binge</b>watch</span></a><div class="sp"></div>${on('search') ? '<div class="search"><input id="q" type="search" placeholder="Search shows, anime, K-dramas" aria-label="Search shows" autocomplete="off" autocorrect="off" autocapitalize="off" spellcheck="false" enterkeyhint="search"><div id="qres" class="qres" hidden></div></div>' : ''}${on('surpriseMe') ? '<button class="pill sur" id="surprise" type="button" title="Open a random show">Surprise me</button>' : ''}<button class="pill" id="openList" type="button">${heart.replace('<svg', '<svg width="18" height="18"')}My list <span id="lc">0</span></button></div>${ddMenu(cur)}</div></header>
<div class="wrap"><div class="ad lb" id="ad-leaderboard"></div></div>
<main>${body}</main>
<footer><div class="wrap band fg"><div><a class="logo" href="/"><span><b>binge</b>watch</span></a><p>${esc(S.tagline)}</p><span class="safe"><svg width="16" height="16" viewBox="0 0 24 24" aria-hidden="true"><path d="M12 2l8 3v6c0 5-3.5 9.5-8 11-4.5-1.5-8-6-8-11V5z" fill="#7be0a6"/></svg>Clean and brand-safe</span></div>
<div><h3>Watch</h3><ul>${Object.entries(CATS).map(([k, c]) => `<li><a href="/${k}.html">${esc(c.name)}</a></li>`).join('')}<li><a href="/trailers.html">Trailers</a></li></ul></div>
<div><h3>Play</h3><ul><li><a href="/reviews.html">Reviews</a></li><li><a href="/games.html">Games</a></li><li><a href="/calendar.html">Release calendar</a></li><li><a href="/fandoms.html">Fandoms</a></li></ul></div>
<div><h3>About</h3><ul><li><a href="/about.html">About</a></li><li><a href="/contact.html">Advertise with us</a></li><li><a href="/privacy.html">Privacy</a></li><li><a href="/grievance.html">Grievances</a></li></ul>
<p>Show data and images courtesy of <a href="https://www.tvmaze.com/">TVmaze</a>, used under <a href="https://creativecommons.org/licenses/by-sa/4.0/">CC BY-SA 4.0</a>. Trailers play from the official YouTube channels. Headlines link to the publishers that reported them. Streaming availability differs by country.</p><p>© ${year} ${esc(S.name)}, published by ${esc(S.publisher)}.</p></div></div></footer>
<div class="ov" id="tv" role="dialog" aria-modal="true" aria-labelledby="tvh"><div class="box"><button class="x" type="button" data-close aria-label="Close">&#10005;</button><h3 id="tvh">Trailer</h3><div id="tvBody" style="margin-top:12px"></div></div></div>
<div class="ov" id="lst" role="dialog" aria-modal="true" aria-labelledby="lsth"><div class="box" style="max-width:560px"><button class="x" type="button" data-close aria-label="Close">&#10005;</button><h3 id="lsth">My list</h3><p class="note">Saved on this device only.</p><ul class="mlist" id="ml"></ul></div></div>
<div class="toast" id="toast" role="status"></div>
<script type="application/json" id="bw-data">${JSON.stringify({ sums: sums.map(x => ({ n: x.name, slug: slugFor(x).slug, w: x.where, eps: x.eps, why: x.verdict, moods: x.moods, time: x.time })), quizzes: content.quizzes || [] }).replace(/</g, '\\u003c')}</script>
${FB && on('ratings') ? `<script>window.BW_FB=${JSON.stringify({ apiKey: FB.apiKey, authDomain: FB.authDomain, projectId: FB.projectId, appId: FB.appId })};window.BW_RX=${JSON.stringify(cfg.reactions || [])};</script>` : ''}<script src="/site.js?v=${year}" defer></script>${adsBody}</body></html>`;
const out = (f, html) => { fs.mkdirSync(('dist/' + f).replace(/\/[^/]+$/, ''), { recursive: true }); fs.writeFileSync('dist/' + f, html); };

// 7. Home page
const hero = overall[0] || top.ott[0] || top.sitcoms[0];
const heroTr = hero && trailerFor(hero.name);
const heroText = hero ? (hero.sum ? hero.sum.premise : (hero.summary || '').slice(0, 240) + ((hero.summary || '').length > 240 ? '…' : '')) : '';
const heroCredit = hero && !hero.sum && hero.summary ? '<div class="cr">Summary: TVmaze</div>' : '';
const moods = [['laugh', 'Laugh'], ['thrill', 'Edge of my seat'], ['cry', 'Feel everything'], ['cozy', 'Cozy'], ['action', 'Big action'], ['mind', 'Mind-bending']];
const times = [['short', '20 minutes'], ['night', 'One night'], ['weekend', 'A whole weekend']];
const homeBody = `${hero ? `<div class="hero band"><div class="wrap hg"><div><span class="kick">#1 binge this week</span><h1>${esc(hero.name)}</h1><p class="lead">${esc(heroText)}</p>${heroCredit}<div class="chips">${(hero.genres || []).slice(0, 3).map(g => `<span class="chip">${esc(g)}</span>`).join('')}${hero.ch ? `<span class="chip">${esc(hero.ch)}</span>` : ''}${hero.last ? `<span class="chip">${epLabel(hero.last)} out now</span>` : ''}</div><div class="btns">${heroTr ? `<button class="b1" type="button" data-yt="${esc(heroTr.id)}" data-title="${esc(heroTr.title)}">Watch trailer</button>` : ''}${watchBtn(hero, heroTr ? 'b2' : 'b1')}<a class="b2" href="${showHref(hero)}">Fan hub</a>${heartBtn(hero)}</div></div><div class="poster">${pic(hero, true)}${credit(hero)}</div></div></div>` : ''}
<div class="wrap band"><div class="cols"><div>
${on('tonightsPick') ? `<section class="picker" aria-labelledby="pk"><h2 id="pk">Tonight's pick</h2><div class="q">What are you in the mood for?</div><div class="opts">${moods.map(([k, l]) => `<button type="button" data-m="${k}">${l}</button>`).join('')}</div><div class="q">How much time have you got?</div><div class="opts">${times.map(([k, l]) => `<button type="button" data-t="${k}">${l}</button>`).join('')}</div><div class="pick" id="pick" aria-live="polite"></div></section>` : ''}
<section><div class="sh"><h2>Trending Top 10</h2><span class="note">Updated ${esc(istNow.toISOString().slice(11, 16))} IST · arrows show the move since last week</span></div>${t10(overall.length ? overall : top.ott, 'all')}</section>
<section>${reelHead('Trailer reel', 'reel-home', '/trailers.html')}${reel(trailers.slice(0, 16), 'reel-home')}<p class="note">Hover for a quick preview, tap to play. Official channels only.</p></section>
${videoAd}
${on('dropsCalendar') ? `<section><div class="sh"><h2>Drops this week</h2><a href="/calendar.html">Full calendar</a></div>${dropsBlock(() => true)}</section>` : ''}
${on('summaries') ? `<section><div class="sh"><h2>Binge it in 60 seconds</h2><span class="note">Spoilers stay hidden until you tap</span></div><div class="sums">${sums.slice().sort((a, b) => (a.name.length * 7 + +TODAY.slice(8)) % 5 - (b.name.length * 7 + +TODAY.slice(8)) % 5).slice(0, 6).map(x => sumCard(x, slugFor(x))).join('')}</div></section>` : ''}
<div class="ad inf" id="ad-infeed"></div>
${Object.entries(CATS).map(([k, c]) => `<section><div class="sh"><h2>${esc(c.name)}</h2><a href="/${k}.html">See all</a></div><div class="grid">${top[k].slice(0, 6).map(s => `<a class="tile" href="${showHref(s)}">${pic(s)}<h3>${esc(s.name)}</h3><p>${esc(s.curated ? 'Fan favourite' : s.ch)}</p></a>`).join('')}</div></section>`).join('')}
<section><div class="ncols"><div><div class="sh"><h2>Latest reviews</h2><a href="/reviews.html">More</a></div>${newsList(news.filter(h => h.review).slice(0, 8))}</div><div><div class="sh"><h2>Games</h2><a href="/games.html">More</a></div>${newsList(news.filter(h => h.c === 'games').slice(0, 8))}</div></div></section>
</div>${side}</div></div>`;
out('index.html', layout({ path: '/', title: `${S.name}: What to Binge Next, Trailers, Anime, K-Drama and Reviews`, desc: S.tagline, body: homeBody, og: hero && hero.img }));

// 8. Section pages
for (const [k, c] of Object.entries(CATS)) {
  const list = top[k], tr = trailers.filter(t => t.cat === (k === 'anime' ? 'anime' : 'ott')).slice(0, 12);
  const body = `<div class="wrap band"><h1>${esc(c.name)}</h1><p class="lead" style="color:var(--mut);max-width:60ch">${esc(c.blurb)}</p><div class="cols"><div>
<section><div class="sh"><h2>Top 10 this week</h2><span class="note">Updated ${esc(istNow.toISOString().slice(11, 16))} IST</span></div>${t10(list, k)}</section>
${on('dropsCalendar') ? `<section><div class="sh"><h2>Airing this week</h2></div>${dropsBlock(s => s.cat === k)}</section>` : ''}
${tr.length ? `<section>${reelHead('Trailers', 'reel-' + k, '/trailers.html')}${reel(tr, 'reel-' + k)}</section>` : ''}
<div class="ad inf" id="ad-infeed"></div>
<section><div class="sh"><h2>Binge it in 60 seconds</h2></div><div class="sums">${sums.filter(x => x.cat === k).map(x => sumCard(x, slugFor(x))).join('') || '<p class="note">Summaries for this section are on the way.</p>'}</div></section>
<section><div class="sh"><h2>Latest news</h2></div>${newsList(news.filter(h => h.c === k).slice(0, 12))}</section>
</div>${side}</div></div>`;
  out(`${k}.html`, layout({ path: `/${k}.html`, title: `Top 10 ${c.name} This Week | ${S.name}`, desc: c.blurb, cur: k, body, og: list[0] && list[0].img }));
}

// 9. Trailers, reviews, games, calendar, fandoms
out('trailers.html', layout({ path: '/trailers.html', title: `Latest Official Trailers | ${S.name}`, desc: 'The newest official trailers for series, anime and games, straight from the studios and streamers.', cur: 'trailers', body: `<div class="wrap band"><h1>Official trailers</h1><p class="note">Hover for a quick preview, tap to watch. Only trailers from official studio, streamer and game channels.</p>${[['ott', 'Series & OTT'], ['anime', 'Anime'], ['games', 'Games']].map(([k, l]) => `<section><div class="sh"><h2>${l}</h2></div><div class="tgrid">${trailers.filter(t => t.cat === k).slice(0, 24).map(t => `<div id="t-${esc(t.id)}">${trCard(t)}</div>`).join('') || '<p class="note">New trailers appear here as studios post them.</p>'}</div></section>`).join('')}<div class="ad inf" id="ad-infeed"></div></div>` }));
out('reviews.html', layout({ path: '/reviews.html', title: `Latest TV, Anime and Game Reviews | ${S.name}`, desc: 'The latest reviews from critics for series, anime, K-dramas and games, each linked to the full review.', cur: 'reviews', body: `<div class="wrap band"><h1>Reviews</h1><div class="cols"><div><section><div class="sh"><h2>Shows</h2></div>${newsList(news.filter(h => h.review && h.c !== 'games').slice(0, 30))}</section><section><div class="sh"><h2>Games</h2></div>${newsList(news.filter(h => h.review && h.c === 'games').slice(0, 30))}</section></div>${side}</div></div>` }));
out('games.html', layout({ path: '/games.html', title: `Game Reviews, Trailers and News | ${S.name}`, desc: 'Game reviews, official game trailers and gaming news.', cur: 'games', body: `<div class="wrap band"><h1>Games</h1><div class="cols"><div><section>${reelHead('Game trailers', 'reel-games', '/trailers.html')}${reel(trailers.filter(t => t.cat === 'games').slice(0, 16), 'reel-games')}</section><section><div class="sh"><h2>Reviews</h2></div>${newsList(news.filter(h => h.c === 'games' && h.review).slice(0, 15))}</section><div class="ad inf" id="ad-infeed"></div><section><div class="sh"><h2>News</h2></div>${newsList(news.filter(h => h.c === 'games' && !h.review).slice(0, 20))}</section></div>${side}</div></div>` }));
out('calendar.html', layout({ path: '/calendar.html', title: `Release Calendar: New Episodes This Week | ${S.name}`, desc: 'New episodes and season premieres for series, sitcoms, anime and K-dramas, day by day.', cur: 'cal', body: `<div class="wrap band"><h1>Release calendar</h1><p class="note">Dates are in India time and can differ by country and platform.</p>${days.map(d => { const l = live.flatMap(s => s.eps.filter(e => e.date === d).slice(0, 1).map(e => [s, e])).sort((a, b) => score(b[0]) - score(a[0])); return `<section><div class="sh"><h2>${d === TODAY ? 'Today' : fmtDay(d)}</h2></div><div class="drops">${l.map(([s, e]) => `<a class="drop" href="${showHref(s)}">${pic(s)}<div><h3>${esc(s.name)}${e.n === 1 ? '<span class="tag">Premiere</span>' : ''}</h3><p>${epLabel(e)} · ${esc(s.ch)} · ${esc(CATS[s.cat].short)}</p></div></a>`).join('') || '<p class="note">Nothing big lands this day.</p>'}</div></section>`; }).join('')}</div>` }));
const hubs = [...new Map([...Object.values(top).flat(), ...overall].map(s => [s.slug, s])).values()];
out('fandoms.html', layout({ path: '/fandoms.html', title: `Fandoms: Fan Hubs for Every Show | ${S.name}`, desc: 'Fan hubs for the most popular series, anime, K-dramas and sitcoms: trailers, news, summaries and episode tracking.', cur: 'fandoms', body: `<div class="wrap band"><h1>Fandoms</h1><p class="lead" style="color:var(--mut);max-width:60ch">Pick your fandom. Every hub has the trailer, where to watch, the next episode, news and an episode tracker.</p>${Object.entries(CATS).map(([k, c]) => `<section><div class="sh"><h2>${esc(c.name)}</h2></div><div class="grid">${hubs.filter(s => s.cat === k).map(s => `<a class="tile" href="${showHref(s)}">${pic(s)}<h3>${esc(s.name)}</h3><p>${esc(s.curated ? 'Fan favourite' : s.ch)}</p></a>`).join('')}</div></section>`).join('')}</div>` }));

// 10. Fan hub for every listed show
for (const s of hubs) {
  const tr = trailerFor(s.name), hn = newsFor(s.name), x = s.sum;
  const facts = s.curated ? [['Where to watch', x.where], ['Episodes', x.eps], ['Section', CATS[s.cat].name]] : [['Where to watch', s.ch || 'Not listed'], ['Latest', s.last ? `${epLabel(s.last)}, ${fmtDay(s.last.date)}` : 'None this week'], ['Next', s.next ? `${epLabel(s.next)}, ${fmtDay(s.next.date)}` : 'Not announced'], ['Genres', s.genres.join(', ') || CATS[s.cat].short], ['Premiered', s.premiered ? s.premiered.slice(0, 4) : 'Unknown'], ['Status', s.status || 'Unknown']];
  const body = `<div class="wrap band"><div class="hub"><div class="poster">${pic(s, true)}${credit(s)}</div><div>
<span class="kick">${esc(CATS[s.cat].name)} fan hub</span><h1>${esc(s.name)}</h1>
<div class="facts">${facts.map(([a, b]) => `<div><span>${esc(a)}</span>${esc(b)}</div>`).join('')}</div>
<div class="btns">${tr ? `<button class="b1" type="button" data-yt="${esc(tr.id)}" data-title="${esc(tr.title)}">Watch trailer</button>` : ''}${watchBtn(s, tr ? 'b2' : 'b1')}${heartBtn(s)}<button class="icon" type="button" data-share="${showHref(s)}" data-title="${esc(s.name)} on ${esc(S.name)}" aria-label="Share"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M18 8a3 3 0 1 0-2.8-4l-7 3.9a3 3 0 1 0 0 4.2l7 3.9A3 3 0 1 0 16 14l-7-3.9a3 3 0 0 0 0-.2l7-3.9A3 3 0 0 0 18 8z" fill="currentColor"/></svg></button></div>
${s.watch ? '<p class="note">Availability differs by country.</p>' : ''}
${FB && on('ratings') ? `<div class="card rate" style="margin-top:18px" data-rate="${esc(s.slug)}"><h3>Rate it</h3><div class="stars" role="group" aria-label="Your rating">${[1, 2, 3, 4, 5].map(n => `<button type="button" data-star="${n}" aria-label="${n} star${n > 1 ? 's' : ''}">&#9733;</button>`).join('')}</div><div class="note" data-avg>Be the first fan to rate it</div><div class="rx">${(cfg.reactions || []).map(([k, e, l]) => `<button type="button" data-rx="${esc(k)}" aria-label="${esc(l)}">${e} <span>0</span></button>`).join('')}</div></div>` : ''}
${on('episodeTracker') ? `<div class="card" style="margin-top:18px"><h3>My episode tracker</h3><div class="note">Saved on this device</div><div class="track" data-track="${esc(s.slug)}"><button type="button" data-step="-1" aria-label="One episode back">&minus;</button><span>Watched up to episode <b>0</b></span><button type="button" data-step="1" aria-label="One more episode">+</button></div></div>` : ''}
${on('countdown') && s.next && s.next.at ? `<div class="card" style="margin-top:14px"><h3>Next episode in</h3><div class="cd" data-cd="${esc(s.next.at)}"></div></div>` : ''}
</div></div>
<div class="cols" style="margin-top:32px"><div>
${x ? `<section class="summary"><h2>Binge it in 60 seconds</h2><p>${esc(x.premise)}</p><p class="verdict">${esc(x.verdict)}</p><button class="spoil" type="button" data-sp="${esc(x.spoiler)}">Tap to show spoilers</button></section>` : (s.summary ? `<section class="summary"><h2>What it's about</h2><p>${esc(s.summary)}</p><div class="cr">Summary courtesy: <a href="${esc(s.url)}" rel="nofollow">TVmaze</a>, CC BY-SA 4.0</div></section>` : '')}
${tr ? `<section><h2>Official trailer</h2><div style="margin-top:12px">${trCard(tr)}</div></section>` : ''}
<div class="ad inf" id="ad-infeed"></div>
<section><h2>Latest news</h2><div style="margin-top:12px">${newsList(hn)}</div></section>
<section><div class="sh"><h2>More ${esc(CATS[s.cat].name)}</h2></div><div class="grid">${top[s.cat].filter(o => o.slug !== s.slug).slice(0, 6).map(o => `<a class="tile" href="${showHref(o)}">${pic(o)}<h3>${esc(o.name)}</h3></a>`).join('')}</div></section>
</div>${side}</div></div>`;
  const desc = (x ? x.premise : s.summary || `${s.name}: where to watch, trailer, next episode and news.`).slice(0, 155);
  out(`show/${s.slug}.html`, layout({ path: showHref(s), title: `${s.name}: Trailer, Where to Watch, Next Episode | ${S.name}`, desc, cur: s.cat, body, og: s.img }));
}

// 11. About, contact, privacy, grievances, plus robots, sitemap, ads.txt, RSS, icon and state
const text = (f, t, b) => out(`${f}.html`, layout({ path: `/${f}.html`, title: `${t} | ${S.name}`, desc: `${t}: ${S.name}`, body: `<div class="wrap band" style="max-width:780px"><h1>${t}</h1>${b}</div>` }));
text('about', 'About', `<p>${esc(S.name)} is published by ${esc(S.publisher)}, ${esc(S.city)}. It is a clean, brand-safe guide to what to binge next: trending series, OTT originals, sitcoms, anime, K-dramas, official trailers and game reviews, updated every few minutes.</p><p>Show schedules and images come from TVmaze under CC BY-SA 4.0. Trailers play from the official YouTube channels of studios, streamers and game publishers. Headlines link to the publishers that reported them. Summaries and quizzes are written by our team.</p><p>We never list adult or explicit titles, and we filter graphic violence, gambling and other unsafe topics from every feed.</p>`);
text('contact', 'Contact and advertising', `<p>For advertising, brand partnerships or corrections, write to <a href="mailto:${esc(S.contactEmail)}">${esc(S.contactEmail)}</a>.</p>`);
text('privacy', 'Privacy', `<p>${esc(S.name)} needs no account. Your list, episode tracker, quiz streak and badges are saved in your browser on your device only. We use advertising partners, including Google, who may set cookies to show and measure ads; their own privacy policies apply. Trailers play through YouTube's privacy-enhanced mode. Questions: <a href="mailto:${esc(S.contactEmail)}">${esc(S.contactEmail)}</a>.</p>`);
text('grievance', 'Grievances', `<p>Under the Information Technology (Intermediary Guidelines and Digital Media Ethics Code) Rules, 2021, you can raise a complaint about content on ${esc(S.name)} by writing to us.</p><p>${S.grievanceOfficer ? `<b>Name:</b> ${esc(S.grievanceOfficer)}<br>` : ''}<b>Email:</b> <a href="mailto:${esc(S.contactEmail)}">${esc(S.contactEmail)}</a><br><b>Address:</b> ${esc(S.publisher)}, ${esc(S.city)}</p><p>We acknowledge complaints within 24 hours and resolve them within 15 days.</p>`);
fs.writeFileSync('dist/site.css', fs.readFileSync(new URL('./site.css', import.meta.url)));
fs.writeFileSync('dist/site.js', fs.readFileSync(new URL('./site.js', import.meta.url)));
fs.writeFileSync('dist/favicon.svg', '<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 34 30"><rect x="1" y="1" width="32" height="22" rx="6" fill="#ff6b4a"/><path d="M14 7.5v9l7.5-4.5z" fill="#1a0f1f"/><rect x="10" y="26" width="14" height="3" rx="1.5" fill="#ffd45c"/></svg>');
fs.writeFileSync('dist/robots.txt', `User-agent: *\nAllow: /\nDisallow: /data/\nSitemap: ${base}/sitemap.xml\n`);
const pagesList = ['', ...Object.keys(CATS).map(k => k + '.html'), 'trailers.html', 'reviews.html', 'games.html', 'calendar.html', 'fandoms.html', 'about.html', 'contact.html', 'privacy.html', 'grievance.html', ...hubs.map(s => 'show/' + s.slug + '.html')];
fs.writeFileSync('dist/sitemap.xml', `<?xml version="1.0" encoding="UTF-8"?><urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">${pagesList.map(u => `<url><loc>${base}/${u}</loc><lastmod>${TODAY}</lastmod></url>`).join('')}</urlset>`);
fs.writeFileSync('dist/ads.txt', (cfg.adsTxt || []).join('\n') + '\n');
fs.writeFileSync('dist/rss.xml', `<?xml version="1.0" encoding="UTF-8"?><rss version="2.0"><channel><title>${esc(S.name)}</title><link>${base}/</link><description>${esc(S.tagline)}</description>${hubs.slice(0, 30).map(s => `<item><title>${esc(s.name)}</title><link>${base}${showHref(s)}</link><description>${esc((s.sum ? s.sum.premise : s.summary || '').slice(0, 300))}</description></item>`).join('')}</channel></rss>`);
fs.mkdirSync('dist/data', { recursive: true });
fs.writeFileSync('dist/data/search.json', JSON.stringify(hubs.map(s => [s.name, s.slug, CATS[s.cat].short])));
if (on('installApp')) fs.writeFileSync('dist/manifest.webmanifest', JSON.stringify({ name: S.name, short_name: S.name, start_url: '/', display: 'standalone', background_color: '#1a0f1f', theme_color: '#1a0f1f', icons: [{ src: '/favicon.svg', sizes: 'any', type: 'image/svg+xml', purpose: 'any' }] }));
fs.writeFileSync('dist/data/state.json', JSON.stringify({ week, ranks: ranksNow, last: lastWeek, sched, built: new Date().toISOString() }));
console.log(`built: ${live.length} safe shows, ${hubs.length} fan hubs, ${trailers.length} trailers, ${news.length} headlines from ${feedsOk} feeds`);
