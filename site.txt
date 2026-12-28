// BingeWatch: menus, My list, trailer previews, Tonight's pick, quiz and streaks, countdowns, episode tracker, video ad slot.
// Everything personal stays in this browser (localStorage); nothing is sent anywhere.
(function () {
  var $ = function (s, r) { return (r || document).querySelector(s); };
  var $$ = function (s, r) { return Array.prototype.slice.call((r || document).querySelectorAll(s)); };
  var esc = function (s) { return String(s).replace(/[&<>"']/g, function (c) { return { '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;' }[c]; }); };
  var store = {
    get: function (k, d) { try { var v = localStorage.getItem('bw_' + k); return v ? JSON.parse(v) : d; } catch (e) { return d; } },
    set: function (k, v) { try { localStorage.setItem('bw_' + k, JSON.stringify(v)); } catch (e) {} }
  };
  var dkey = function (d) { return d.getFullYear() + '-' + (d.getMonth() + 1) + '-' + d.getDate(); };
  var now = new Date(), today = dkey(now), y = new Date(now); y.setDate(y.getDate() - 1);
  var qs = store.get('quiz', { last: '', streak: 0, best: 0, ans: null, played: 0 });
  if (qs.last !== today && qs.last !== dkey(y)) qs.streak = 0;
  var data = {}; try { data = JSON.parse(($('#bw-data') || {}).textContent || '{}'); } catch (e) {}
  var toastT;
  function toast(m) { var t = $('#toast'); if (!t) return; t.textContent = m; t.style.display = 'block'; clearTimeout(toastT); toastT = setTimeout(function () { t.style.display = 'none'; }, 1800); }

  // dropdown menus: one open at a time, close on outside click or Escape, open on hover with a mouse
  var dds = $$('.dd');
  dds.forEach(function (d) {
    d.addEventListener('toggle', function () { if (d.open) dds.forEach(function (o) { if (o !== d) o.open = false; }); });
    if (matchMedia('(hover:hover) and (pointer:fine)').matches) {
      var t; d.addEventListener('mouseenter', function () { clearTimeout(t); t = setTimeout(function () { d.open = true; }, 120); });
      d.addEventListener('mouseleave', function () { clearTimeout(t); t = setTimeout(function () { d.open = false; }, 200); });
    }
  });
  document.addEventListener('click', function (e) { if (!e.target.closest('.dd')) dds.forEach(function (d) { d.open = false; }); });
  document.addEventListener('keydown', function (e) {
    if (e.key !== 'Escape') return;
    dds.forEach(function (d) { d.open = false; });
    $$('.ov.on').forEach(closeOv);
  });

  // My list
  var list = store.get('list', []);
  function inList(s) { return list.some(function (x) { return x.s === s; }); }
  function syncList() {
    var c = $('#lc'); if (c) c.textContent = list.length;
    $$('[data-heart]').forEach(function (b) { b.setAttribute('aria-pressed', inList(b.dataset.heart)); });
    var ml = $('#ml');
    if (ml) ml.innerHTML = list.length ? list.map(function (x) { return '<li><a href="' + esc(/^\/[a-z0-9\/-]+\.html$/.test(x.p || '') ? x.p : '/show/' + x.s + '.html') + '">' + esc(x.n) + '</a><button type="button" data-rm="' + esc(x.s) + '">Remove</button></li>'; }).join('') : '<li>Nothing saved yet. Tap a heart on any show to save it here.</li>';
    badges();
  }
  function toggleList(s, n, p) {
    if (inList(s)) { list = list.filter(function (x) { return x.s !== s; }); toast('Removed from My list'); }
    else { list.push(p ? { s: s, n: n, p: p } : { s: s, n: n }); toast('Saved to My list'); }
    store.set('list', list); syncList();
  }

  // overlays
  function openOv(o) { o.classList.add('on'); var x = $('.x', o); if (x) x.focus(); }
  function closeOv(o) { o.classList.remove('on'); var v = $('#tvBody'); if (o.id === 'tv' && v) v.innerHTML = ''; }
  $$('.ov').forEach(function (o) { o.addEventListener('click', function (e) { if (e.target === o || e.target.closest('[data-close]')) closeOv(o); }); });

  // trailers: hover for a muted quick preview, click for the full player
  var yt = function (id, auto, mute) { return 'https://www.youtube-nocookie.com/embed/' + encodeURIComponent(id) + '?rel=0&modestbranding=1&playsinline=1' + (auto ? '&autoplay=1' : '') + (mute ? '&mute=1&controls=0' : ''); };
  function openTrailer(id, title) {
    var o = $('#tv'); if (!o) return;
    $('#tvh').textContent = title || 'Official trailer';
    $('#tvBody').innerHTML = '<div class="vid"><iframe src="' + yt(id, true, false) + '" title="' + esc(title || 'Trailer') + '" allow="autoplay; encrypted-media; picture-in-picture; fullscreen" allowfullscreen></iframe></div>';
    openOv(o);
  }
  if (document.body.dataset.preview !== '0' && matchMedia('(hover:hover) and (pointer:fine)').matches) {
    $$('.tr[data-yt]').forEach(function (b) {
      var t;
      b.addEventListener('mouseenter', function () {
        t = setTimeout(function () {
          var th = $('.th', b); if (!th || $('iframe', th)) return;
          th.insertAdjacentHTML('beforeend', '<iframe src="' + yt(b.dataset.yt, true, true) + '" title="Preview" allow="autoplay; encrypted-media" tabindex="-1"></iframe>');
          b.classList.add('on');
        }, 600);
      });
      b.addEventListener('mouseleave', function () { clearTimeout(t); var f = $('.th iframe', b); if (f) f.remove(); b.classList.remove('on'); });
    });
  }

  // reel arrows
  $$('[data-reel]').forEach(function (b) {
    b.addEventListener('click', function () { var r = document.getElementById(b.dataset.for); if (r) r.scrollBy({ left: (+b.dataset.reel) * r.clientWidth * 0.8, behavior: 'smooth' }); });
  });

  // drops calendar day tabs
  $$('.days').forEach(function (bar) {
    bar.addEventListener('click', function (e) {
      var b = e.target.closest('[data-d]'); if (!b) return;
      $$('[data-d]', bar).forEach(function (x) { x.setAttribute('aria-pressed', x === b); });
      $$('.drops[data-day]', bar.parentNode).forEach(function (p) { p.hidden = p.dataset.day !== b.dataset.d; });
    });
  });

  // one click handler for the rest
  document.addEventListener('click', function (e) {
    var h = e.target.closest('[data-heart]'); if (h) { e.preventDefault(); toggleList(h.dataset.heart, h.dataset.name || h.dataset.heart, h.dataset.path); return; }
    var r = e.target.closest('[data-rm]'); if (r) { toggleList(r.dataset.rm, ''); return; }
    var t = e.target.closest('[data-yt]'); if (t) { e.preventDefault(); openTrailer(t.dataset.yt, t.dataset.title); return; }
    var s = e.target.closest('.spoil'); if (s) { var open = s.classList.toggle('open'); s.textContent = open ? s.dataset.sp : 'Tap to show spoilers'; return; }
    var sh = e.target.closest('[data-share]');
    if (sh) {
      var url = location.origin + sh.dataset.share, title = sh.dataset.title || document.title;
      if (navigator.share) navigator.share({ title: title, url: url }).catch(function () {});
      else if (navigator.clipboard) navigator.clipboard.writeText(url).then(function () { toast('Link copied'); }, function () {});
      return;
    }
    if (e.target.closest('#openList')) { var o = $('#lst'); if (o) openOv(o); }
  });

  // Tonight's pick
  var P = $('#pick');
  if (P && data.sums && data.sums.length) {
    var mood = store.get('mood', 'laugh'), time = store.get('time', 'night');
    var pickFor = function () {
      var pool = data.sums.filter(function (x) { return x.moods.indexOf(mood) >= 0; });
      var exact = pool.filter(function (x) { return x.time === time; });
      var arr = exact.length ? exact : (pool.length ? pool : data.sums);
      var day = Math.floor(Date.now() / 864e5);
      return arr[day % arr.length];
    };
    var render = function () {
      $$('[data-m]').forEach(function (b) { b.setAttribute('aria-pressed', b.dataset.m === mood); });
      $$('[data-t]').forEach(function (b) { b.setAttribute('aria-pressed', b.dataset.t === time); });
      var x = pickFor();
      P.innerHTML = '<h3><a href="/show/' + esc(x.slug) + '.html">' + esc(x.n) + '</a></h3><p>' + esc(x.why) + '</p><p>' + esc(x.w) + ' · ' + esc(x.eps) + '</p><div class="btns" style="margin-top:10px"><a class="b1" href="/show/' + esc(x.slug) + '.html">Open fan hub</a><button class="icon" type="button" data-heart="' + esc(x.slug) + '" data-name="' + esc(x.n) + '" aria-label="Save to My list"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M12 21s-7.5-4.6-9.5-9.3C1 8.2 3.4 4.5 7 4.5c2 0 3.6 1.1 5 3 1.4-1.9 3-3 5-3 3.6 0 6 3.7 4.5 7.2C19.5 16.4 12 21 12 21z" fill="currentColor"/></svg></button></div>';
      syncList();
    };
    document.addEventListener('click', function (e) {
      var m = e.target.closest('[data-m]'); if (m) { mood = m.dataset.m; store.set('mood', mood); render(); }
      var t = e.target.closest('[data-t]'); if (t) { time = t.dataset.t; store.set('time', time); render(); }
    });
    render();
  }

  // quiz of the day, daily streak and fan badges
  var Q = $('#quiz');
  if (Q && data.quizzes && data.quizzes.length) {
    var start = new Date(now.getFullYear(), 0, 0), doy = Math.floor((now - start) / 864e5);
    var q = data.quizzes[(doy + now.getFullYear()) % data.quizzes.length];
    $('#clues').innerHTML = q.clues.map(function (c, i) { return '<li>Clue ' + (i + 1) + ': ' + esc(c) + '</li>'; }).join('');
    var rq = function () {
      var done = qs.last === today;
      $('#ans').innerHTML = q.options.map(function (o, i) { return '<button type="button" data-q="' + i + '"' + (done ? ' disabled' : '') + ' class="' + (done ? (i === q.a ? 'ok' : (i === qs.ans ? 'no' : '')) : '') + '">' + esc(o) + '</button>'; }).join('');
      $('#stk').textContent = qs.streak;
      $('#qmsg').textContent = done ? (qs.ans === q.a ? 'Correct. A new quiz lands tomorrow.' : 'Not this time. A new quiz lands tomorrow.') : '';
    };
    $('#ans').addEventListener('click', function (e) {
      var b = e.target.closest('[data-q]'); if (!b || qs.last === today) return;
      var i = +b.dataset.q;
      qs.streak = i === q.a ? qs.streak + 1 : 0; qs.best = Math.max(qs.best || 0, qs.streak); qs.last = today; qs.ans = i; qs.played = (qs.played || 0) + 1;
      store.set('quiz', qs); rq(); badges();
    });
    rq();
  }
  function badges() {
    var B = $('#badges'); if (!B) return;
    var tracked = Object.keys(store.get('track', {})).length;
    var all = [
      ['First save', list.length >= 1], ['Collector: 10 saved', list.length >= 10],
      ['Quiz rookie', (qs.played || 0) >= 1], ['3-day streak', (qs.best || 0) >= 3], ['Superfan: 7-day streak', (qs.best || 0) >= 7], ['Legend: 30-day streak', (qs.best || 0) >= 30],
      ['Tracker: 3 shows', tracked >= 3]
    ];
    B.innerHTML = all.map(function (b) { return '<span class="badge' + (b[1] ? ' got' : '') + '">' + esc(b[0]) + '</span>'; }).join('');
  }

  // countdowns
  $$('[data-cd]').forEach(function (el) {
    var target = new Date(el.dataset.cd);
    var tick = function () {
      var ms = Math.max(0, target - new Date());
      var d = Math.floor(ms / 864e5); ms -= d * 864e5; var h = Math.floor(ms / 36e5); ms -= h * 36e5; var m = Math.floor(ms / 6e4); var s = Math.floor((ms - m * 6e4) / 1e3);
      el.innerHTML = [[d, 'days'], [h, 'hours'], [m, 'min'], [s, 'sec']].map(function (p) { return '<div><b>' + p[0] + '</b><span>' + p[1] + '</span></div>'; }).join('');
    };
    tick(); setInterval(tick, 1000);
  });

  // episode tracker on fan hubs
  $$('[data-track]').forEach(function (el) {
    var k = el.dataset.track, tr = store.get('track', {}), n = tr[k] || 0;
    var out = $('b', el);
    var set = function (v) { n = Math.max(0, v); tr = store.get('track', {}); if (n) tr[k] = n; else delete tr[k]; store.set('track', tr); out.textContent = n; badges(); };
    out.textContent = n;
    el.addEventListener('click', function (e) { var b = e.target.closest('[data-step]'); if (b) set(n + (+b.dataset.step)); });
  });

  // in-article video ad: only when a VAST tag from an Ad Manager video unit is set; plays muted once half on screen, then folds away
  var V = $('#vidad');
  if (V && window.BW_VAST) {
    var started = false;
    var go = function () {
      if (started) return; started = true;
      var s = document.createElement('script'); s.src = 'https://imasdk.googleapis.com/js/sdkloader/ima3.js';
      s.onload = function () {
        try {
          var ima = google.ima; V.hidden = false;
          var box = $('.vid', V), video = document.createElement('video'); video.muted = true; video.playsInline = true; box.appendChild(video);
          var adc = new ima.AdDisplayContainer(box, video); adc.initialize();
          var loader = new ima.AdsLoader(adc);
          var fold = function () { V.hidden = true; };
          loader.addEventListener(ima.AdsManagerLoadedEvent.Type.ADS_MANAGER_LOADED, function (ev) {
            var mgr = ev.getAdsManager(video);
            mgr.addEventListener(ima.AdEvent.Type.ALL_ADS_COMPLETED, fold);
            mgr.addEventListener(ima.AdErrorEvent.Type.AD_ERROR, fold);
            mgr.init(box.clientWidth, box.clientHeight, ima.ViewMode.NORMAL); mgr.setVolume(0); mgr.start();
          });
          loader.addEventListener(ima.AdErrorEvent.Type.AD_ERROR, fold);
          var req = new ima.AdsRequest(); req.adTagUrl = window.BW_VAST; req.setAdWillAutoPlay(true); req.setAdWillPlayMuted(true);
          req.linearAdSlotWidth = box.clientWidth; req.linearAdSlotHeight = box.clientHeight;
          loader.requestAds(req);
        } catch (err) { V.hidden = true; }
      };
      document.head.appendChild(s);
    };
    if ('IntersectionObserver' in window) {
      var io = new IntersectionObserver(function (es) { es.forEach(function (en) { if (en.intersectionRatio >= 0.5) { io.disconnect(); go(); } }); }, { threshold: [0.5] });
      io.observe(V);
    }
  }

  // search: show names from data/search.json, loaded on first focus
  var qi = $('#q'), qr = $('#qres'), idx = null;
  function loadIdx(cb) { if (idx) return cb(); fetch('/data/search.json').then(function (r) { return r.json(); }).then(function (d) { idx = d; cb(); }).catch(function () { idx = []; cb(); }); }
  if (qi && qr) {
    var runQ = function () {
      var norm = function (t) { return String(t).toLowerCase().replace(/[^a-z0-9]+/g, ''); };
      var v = norm(qi.value);
      if (v.length < 2) { qr.hidden = true; return; }
      loadIdx(function () {
        var hits = idx.filter(function (x) { return norm(x[0]).indexOf(v) >= 0; });
        hits.sort(function (a, b) { return (norm(a[0]).indexOf(v) === 0 ? 0 : 1) - (norm(b[0]).indexOf(v) === 0 ? 0 : 1); });
        hits = hits.slice(0, 8);
        qr.innerHTML = hits.length ? hits.map(function (x) { return '<a href="' + esc(x[3] || '/show/' + x[1] + '.html') + '">' + esc(x[0]) + '<small>' + esc(x[2]) + '</small></a>'; }).join('') : '<div class="note" style="padding:10px">Nothing found yet. New shows and movies join as they come out.</div>';
        qr.hidden = false;
      });
    };
    qi.addEventListener('input', runQ); qi.addEventListener('focus', function () { loadIdx(function () {}); });
    qi.addEventListener('keydown', function (e) { if (e.key === 'Enter') { var f = $('a', qr); if (f) location.href = f.getAttribute('href'); } });
    document.addEventListener('click', function (e) { if (!e.target.closest('.search')) qr.hidden = true; });
    qi.addEventListener('keydown', function (e) { if (e.key === 'Escape') { qr.hidden = true; qi.blur(); } });
  }
  var sur = $('#surprise');
  if (sur) sur.addEventListener('click', function () { loadIdx(function () { if (idx.length) { var x = idx[Math.floor(Math.random() * idx.length)]; location.href = x[3] || '/show/' + x[1] + '.html'; } }); });

  // star ratings and emoji reactions, counted in Firestore (one vote per device per show)
  var R = $('[data-rate]');
  if (R && window.BW_FB) {
    var fb = window.BW_FB, slug = R.dataset.rate;
    var docUrl = 'https://firestore.googleapis.com/v1/projects/' + encodeURIComponent(fb.projectId) + '/databases/(default)/documents';
    var votes = store.get('votes', {}), mine = votes[slug] || {};
    var num = function (f) { return f ? +(f.integerValue || f.doubleValue || 0) : 0; };
    var paint = function (d) {
      var f = (d && d.fields) || {}, total = 0, sum = 0;
      for (var i = 1; i <= 5; i++) { var c = num(f['r' + i]); total += c; sum += c * i; }
      $('[data-avg]', R).textContent = total ? (sum / total).toFixed(1) + ' out of 5 from ' + total + ' fan' + (total > 1 ? 's' : '') : 'Be the first fan to rate it';
      $$('[data-rx]', R).forEach(function (b) { $('span', b).textContent = num(f[b.dataset.rx]); b.setAttribute('aria-pressed', !!mine[b.dataset.rx]); });
      $$('[data-star]', R).forEach(function (b) { b.setAttribute('aria-pressed', mine.star >= +b.dataset.star); b.disabled = !!mine.star; });
    };
    var load = function () { fetch(docUrl + '/shows/' + encodeURIComponent(slug) + '?key=' + encodeURIComponent(fb.apiKey)).then(function (r) { return r.ok ? r.json() : null; }).then(paint).catch(function () { paint(null); }); };
    var bump = function (field) {
      return fetch(docUrl + ':commit?key=' + encodeURIComponent(fb.apiKey), { method: 'POST', headers: { 'content-type': 'application/json' }, body: JSON.stringify({ writes: [{ transform: { document: 'projects/' + fb.projectId + '/databases/(default)/documents/shows/' + slug, fieldTransforms: [{ fieldPath: field, increment: { integerValue: '1' } }] } }] }) })
        .then(function (r) { if (!r.ok) throw new Error(r.status); });
    };
    R.addEventListener('click', function (e) {
      var st = e.target.closest('[data-star]'), rx = e.target.closest('[data-rx]');
      if (st && !mine.star) { mine.star = +st.dataset.star; votes[slug] = mine; store.set('votes', votes); bump('r' + mine.star).then(load, function () { toast('Could not save your rating. Try again later.'); }); paint(null); }
      if (rx && !mine[rx.dataset.rx]) { mine[rx.dataset.rx] = 1; votes[slug] = mine; store.set('votes', votes); bump(rx.dataset.rx).then(load, function () { toast('Could not save your reaction. Try again later.'); }); }
    });
    load();
  }

  syncList();
})();
