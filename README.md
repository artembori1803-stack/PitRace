# PitRace
PitRace game my
{
  "BRPXMR2026": {
    "max": 1,
    "name": "BRP 1000 XMR",
    "reward": {
      "type": "bike",
      "id": "atv"
    },
    "used": []
  },
  "KAWASAKI2026": {
    "max": 2,
    "name": "Kawasaki Ninja 300",
    "reward": {
      "type": "bike",
      "id": "n300"
    },
    "used": []
  },
  "VIVIMUMU": {
    "max": 1000000,
    "name": "Бонус",
    "reward": {
      "type": "coins",
      "amount": 100000000
    },
    "used": []
  }
}
{
  "name": "moto3d-promo-server",
  "version": "1.0.0",
  "main": "server.js",
  "scripts": {
    "start": "node server.js"
  },
  "engines": {
    "node": ">=16"
  }
}
// РЎРµСЂРІРµСЂ РїСЂРѕРјРѕРєРѕРґРѕРІ РґР»СЏ РёРіСЂС‹ В«РњРѕС‚Рѕ 3D ProВ». Р‘РµР· Р·Р°РІРёСЃРёРјРѕСЃС‚РµР№: Node.js 16+
const http = require('http');
const fs = require('fs');
const path = require('path');

const PORT = process.env.PORT || 3000;
const DATA_FILE = process.env.DATA_FILE || path.join(__dirname, 'codes.json');
const ADMIN_KEY = process.env.ADMIN_KEY || '';

function load() {
  try { return JSON.parse(fs.readFileSync(DATA_FILE, 'utf8')); }
  catch (e) { return {}; }
}
function save(db) {
  const tmp = DATA_FILE + '.tmp';
  fs.writeFileSync(tmp, JSON.stringify(db, null, 2));
  fs.renameSync(tmp, DATA_FILE);
}
let db = load();
if (!Object.keys(db).length) {
  db = JSON.parse(fs.readFileSync(path.join(__dirname, 'codes.default.json'), 'utf8'));
  save(db);
}

const hits = new Map();
function limited(ip) {
  const now = Date.now(), arr = (hits.get(ip) || []).filter(t => now - t < 60000);
  arr.push(now); hits.set(ip, arr);
  return arr.length > 20;
}

function send(res, code, obj) {
  res.writeHead(code, {
    'Content-Type': 'application/json; charset=utf-8',
    'Access-Control-Allow-Origin': '*',
    'Access-Control-Allow-Methods': 'POST, GET, OPTIONS',
    'Access-Control-Allow-Headers': 'Content-Type, X-Admin-Key'
  });
  res.end(JSON.stringify(obj));
}

function body(req) {
  return new Promise((resolve) => {
    let s = '';
    req.on('data', c => { s += c; if (s.length > 5000) req.destroy(); });
    req.on('end', () => { try { resolve(JSON.parse(s || '{}')); } catch (e) { resolve({}); } });
  });
}

const server = http.createServer(async (req, res) => {
  if (req.method === 'OPTIONS') return send(res, 204, {});
  const ip = req.headers['x-forwarded-for'] || req.socket.remoteAddress || '';
  if (req.url === '/health') return send(res, 200, { ok: true });

  if (req.method === 'POST' && req.url === '/redeem') {
    if (limited(ip)) return send(res, 429, { ok: false, error: 'rate' });
    const b = await body(req);
    const code = String(b.code || '').trim().toUpperCase();
    const dev = String(b.deviceId || '').slice(0, 64);
    if (!code || !dev) return send(res, 400, { ok: false, error: 'bad_request' });
    const c = db[code];
    if (!c) return send(res, 200, { ok: false, error: 'invalid' });
    c.used = c.used || [];
    if (c.used.some(u => u.dev === dev)) return send(res, 200, { ok: false, error: 'already' });
    if (c.used.length >= c.max) return send(res, 200, { ok: false, error: 'used_up' });
    c.used.push({ dev, ip: String(ip).slice(0, 60), at: new Date().toISOString() });
    save(db);
    return send(res, 200, { ok: true, reward: c.reward, name: c.name || code });
  }

  if (req.method === 'POST' && req.url === '/admin/add') {
    if (!ADMIN_KEY || req.headers['x-admin-key'] !== ADMIN_KEY) return send(res, 403, { ok: false });
    const b = await body(req);
    const code = String(b.code || '').trim().toUpperCase();
    if (!code || !b.reward) return send(res, 400, { ok: false });
    db[code] = { max: +b.max || 1, name: b.name || code, reward: b.reward, used: [] };
    save(db);
    return send(res, 200, { ok: true });
  }

  send(res, 404, { ok: false });
});

server.listen(PORT, () => console.log('Promo server on :' + PORT));
