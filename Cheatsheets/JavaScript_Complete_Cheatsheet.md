# JavaScript --- Basic to Advanced Cheatsheet

Modern JavaScript (ES modules), Node.js and browser APIs. Examples are independent unless stated otherwise. Run Node examples in `.mjs` files or a project with `"type": "module"` in package.json.

## 1. Variables, types and operators

``` js
const name = 'Virat'; // cannot reassign
let score = 0; // can reassign
var legacy = 1; // function scoped; prefer let/const
const values = [undefined, null, true, 42, 42n, 'hello', Symbol('id'), {}];
typeof 42; // number
typeof null; // object (historical quirk)
Array.isArray([]); // true
Number('42'); // 42
Number('abc'); // NaN
Number.isNaN(NaN); // true
Number.isFinite(42); // true
parseInt('42px', 10); // 42
parseFloat('3.14');
String(42); Boolean(1);
5 ** 2; 10 % 3;
1 === '1'; // false: strict equality
1 == '1'; // true: coercion; generally avoid
Object.is(NaN, NaN); // true
const result = score > 0 ? 'yes' : 'no';
const fallback = null ?? 0; // only null/undefined
const other = '' || 'default'; // any falsy value
```

Falsy values: false, 0, -0, 0n, empty string, null, undefined, NaN. Arrays and objects are truthy. `&&` and `||` short-circuit and return operands, not necessarily booleans.

## 2. Conditions and loops

``` js
if (score > 50) console.log('high');
else if (score > 0) console.log('positive');
else console.log('zero');
switch (score) { case 0: console.log('zero'); break; default: break; }
for (let i = 0; i < 5; i++) console.log(i);
for (const value of [1, 2, 3]) console.log(value);
for (const key of Object.keys({a: 1})) console.log(key);
let i = 0;
while (i < 3) i++;
do { i--; } while (i > 0);
```

`break` exits a loop; `continue` skips an iteration. `for...in` iterates enumerable string keys including inherited keys; prefer `Object.keys` for own keys.

## 3. Functions, scope and closures

``` js
function add(a, b = 0) { return a + b; }
const multiply = (a, b) => a * b;
const makeObject = x => ({x});
function sum(...nums) { return nums.reduce((a, b) => a + b, 0); }
function counter() {
  let count = 0;
  return () => ++count;
}
const next = counter(); next(); next(); // 1, 2
function apply(fn, x) { return fn(x); } // higher-order function
apply(x => x * 2, 4);
const obj = {x: 10, getX() { return this.x; }};
obj.getX.call({x: 20});
obj.getX.apply({x: 30}, []);
const bound = obj.getX.bind(obj);
```

Function declarations are hoisted. `let` and `const` have a temporal dead zone before initialization. Closures retain lexical bindings. Arrow functions have lexical `this`, no own `arguments`, and cannot be constructors. A regular function's `this` depends on how it is called.

## 4. Arrays --- complete everyday operations

``` js
const a = [10, 20, 30];
a[0]; a.at(-1); a.length;
a.push(40); a.pop(); a.unshift(0); a.shift();
a.slice(0, 2); // copy range, end exclusive
a.splice(1, 1, 99); // mutate: remove one, insert 99
a.includes(99); a.indexOf(99); a.lastIndexOf(99);
a.concat([50]); [...a, 50];
a.join(',');
a.fill(0); // mutate
Array.from({length: 5}, (_, i) => i);
Array.of(1, 2);
[1, [2, [3]]].flat(Infinity);
[1, 2].flatMap(x => [x, x * 2]);
[10, 2, 5].sort((a, b) => a - b); // mutates
[10, 2, 5].toSorted((a, b) => b - a); // copy
[1, 2].toReversed(); [1, 2].with(0, 9);
[1, 2, 3].toSpliced(1, 1);
```

Mutating methods: push, pop, shift, unshift, splice, sort, reverse, fill, copyWithin. Copying methods are shallow. Default sort compares strings.

## 5. Objects, destructuring and collections

``` js
const player = {name: 'Virat', runs: 80};
player.name; player['runs'];
const key = 'runs'; player[key];
player.team = 'RCB'; delete player.team;
Object.keys(player); Object.values(player); Object.entries(player);
Object.fromEntries([['a', 1], ['b', 2]]);
Object.hasOwn(player, 'runs');
const {name, runs: total, team = 'Unknown'} = player;
const [first, ...rest] = [1, 2, 3];
const copy = {...player, runs: 100};
const deep = structuredClone(player);
Object.assign({}, player);
Object.freeze(copy); // shallow: no additions/deletions/changes
Object.seal(player); // no additions/deletions; writable values can change
const map = new Map(); map.set('a', 1); map.get('a'); map.has('a');
map.size; map.delete('a');
const set = new Set([1, 1, 2]); set.add(3); set.has(2); set.delete(1);
const unique = [...new Set([1, 1, 2])];
```

Map supports arbitrary key types. Set stores unique values. WeakMap and WeakSet support weakly held object keys (and eligible symbols), and are not enumerable.

## 6. Strings, regex, numbers and dates

``` js
const s = '  Hello World  ';
s.trim(); s.toLowerCase(); s.toUpperCase();
s.includes('World'); s.startsWith(' '); s.endsWith(' ');
s.slice(2, 7); s.substring(2, 7); s.at(-1);
s.trim().split(/\s+/); s.replace('Hello', 'Hi'); s.replaceAll('l', 'L');
'7'.padStart(3, '0'); 'ha'.repeat(3);
/^[0-9]+$/.test('123');
'a12 b34'.match(/\d+/g); [...'a12 b34'.matchAll(/(\d+)/g)];
Math.round(3.5); Math.floor(3.9); Math.ceil(3.1); Math.trunc(-3.9);
Math.min(1, 2); Math.max(1, 2); Math.abs(-5); Math.sqrt(9);
Math.floor(Math.random() * 10); // 0–9, not cryptographic
(3.14159).toFixed(2); // string
const now = new Date(); now.toISOString(); now.getUTCFullYear();
Date.now(); new Date('2026-01-01T00:00:00Z').getTime();
new Intl.NumberFormat('en-IN', {style:'currency', currency:'INR'}).format(1000);
```

Floating point is approximate: `0.1 + 0.2 !== 0.3`. Use integer minor units for simple monetary calculations. Prefer explicit ISO dates and time zones.

## 7. CSV and JSON --- Node.js setup

``` bash
npm init -y
npm install csv-parse csv-stringify
```

Example `deliveries.csv`:

``` csv
match_id,batting_team,batsman,batsman_runs,wide_runs,noball_runs
1,RCB,Virat Kohli,4,0,0
1,RCB,Virat Kohli,6,0,0
1,RCB,AB de Villiers,2,0,0
2,MI,Rohit Sharma,6,0,0
2,MI,Rohit Sharma,0,1,0
```

Read and convert CSV to JSON (`convert.mjs`):

``` js
import {readFile, writeFile} from 'node:fs/promises';
import {parse} from 'csv-parse/sync';
const csv = await readFile('deliveries.csv', 'utf8');
const raw = parse(csv, {columns: true, skip_empty_lines: true, bom: true, trim: true});
function numberOrNull(value) {
  if (value == null || String(value).trim() === '') return null;
  const n = Number(value);
  return Number.isFinite(n) ? n : null;
}
const data = raw.map(row => ({...row,
  match_id: numberOrNull(row.match_id),
  batsman_runs: numberOrNull(row.batsman_runs),
  wide_runs: numberOrNull(row.wide_runs),
  noball_runs: numberOrNull(row.noball_runs)
}));
await writeFile('deliveries.json', JSON.stringify(data, null, 2));
console.log(data);
```

Run `node convert.mjs`. Do not split real CSV by commas: quoted commas, escaped quotes and multiline fields require a proper parser.

## 8. Read JSON and retrieve data

``` js
import {readFile, writeFile} from 'node:fs/promises';
const data = JSON.parse(await readFile('deliveries.json', 'utf8'));
console.log(data[0]);
console.log(data[0]?.batsman);
console.log(data.at(-1));
console.log(data.length);
console.log(data.map(row => row.batsman));
console.log(data.filter(row => row.batsman === 'Virat Kohli'));
const nested = JSON.parse('{"user":{"orders":[{"id":1}]}}');
console.log(nested.user?.orders?.[0]?.id);
await writeFile('output.json', JSON.stringify(data, null, 2));
```

JSON.parse converts text to JS values; JSON.stringify converts JS values to JSON text. Undefined/function/symbol object properties are omitted; in arrays they become null. BigInt and circular references throw by default. Dates stringify to ISO strings. Map/Set need explicit conversion.

## 9. JSON to CSV

``` js
import {stringify} from 'csv-stringify/sync';
import {writeFile} from 'node:fs/promises';
const csv = stringify(data, {header: true, columns: ['match_id','batting_team','batsman','batsman_runs','wide_runs','noball_runs']});
await writeFile('output.csv', csv);
```

When exporting untrusted text for spreadsheets, guard against formula injection (for example csv-stringify's `escape_formulas: true` option).

## 10. Higher-order functions and data retrieval

The following data examples use the parsed `data` array from section 8.

``` js
data.forEach(row => console.log(row.batsman)); // side effects; returns undefined
data.map(row => row.batsman); // transform all rows
data.filter(row => row.batsman_runs === 6); // all matches
data.find(row => row.batsman_runs === 6); // first match or undefined
data.findIndex(row => row.batsman_runs === 6); // index or -1
data.findLast(row => row.batsman_runs === 6);
data.findLastIndex(row => row.batsman_runs === 6);
data.some(row => row.wide_runs > 0 || row.noball_runs > 0);
data.every(row => Boolean(row.batsman?.trim()));
data.reduce((sum, row) => sum + (row.batsman_runs ?? 0), 0);
data.reduceRight((acc, row) => [...acc, row.batsman], []);
data.flatMap(row => [row.batsman, row.batting_team]);
data.entries(); // iterator of [index, value]
data.keys(); data.values();
data.map((row, index) => ({index, ...row}));
```

`some` on empty arrays is false; `every` is true. `find` stops at first match. Always supply an initial accumulator to reduce when empty input is possible.

## 11. Null handling and data cleaning

``` js
const clean = data.filter(row => row.batsman?.trim() && Number.isFinite(row.batsman_runs));
const missing = data.filter(row => row.batsman_runs == null); // null or undefined
const invalid = data.filter(row => !Number.isFinite(row.batsman_runs));
const normalized = data.map(row => ({...row,
  batsman: row.batsman?.trim() || 'Unknown',
  batsman_runs: row.batsman_runs ?? 0
}));
const nonNull = [0, false, '', null, undefined].filter(x => x != null);
```

Do not use `filter(Boolean)` if zero, false or empty strings are valid. `Number(null)` and `Number('')` return zero; check missing values before converting. Only impute zero when it is semantically correct.

## 12. Aggregations --- count, sum, average, min, max

``` js
const count = data.length;
const sixes = data.filter(r => r.batsman_runs === 6).length;
const nums = data.map(r => r.batsman_runs).filter(Number.isFinite);
const sum = nums.reduce((a, b) => a + b, 0);
const avg = nums.length ? sum / nums.length : null;
const min = nums.reduce((a,b) => a === null ? b : Math.min(a,b), null);
const max = nums.reduce((a,b) => a === null ? b : Math.max(a,b), null);
const sorted = nums.toSorted((a,b) => a-b);
const mid = Math.floor(sorted.length / 2);
const median = !sorted.length ? null : sorted.length % 2 ? sorted[mid] : (sorted[mid-1]+sorted[mid])/2;
const distinct = new Set(data.map(r => r.batsman)).size;
const percentage = count ? sixes / count * 100 : 0;
const frequencies = new Map();
for (const r of data) frequencies.set(r.batsman, (frequencies.get(r.batsman) ?? 0) + 1);
```

Count rows vs count valid values vs count distinct values are different. Example dataset: 5 rows, 18 batsman runs, 2 sixes, 3 distinct batsmen.

## 13. Group by, multiple aggregates and ranking

``` js
const groups = Map.groupBy(data, r => r.batsman);
const totals = [...groups].map(([batsman, rows]) => ({
  batsman, deliveries: rows.length,
  runs: rows.reduce((s,r) => s + (r.batsman_runs ?? 0), 0),
  sixes: rows.filter(r => r.batsman_runs === 6).length
}));
const top3 = totals.toSorted((a,b) => b.runs-a.runs || a.batsman.localeCompare(b.batsman)).slice(0,3);
// Single-pass grouping (works without Map.groupBy)
const stats = new Map();
for (const r of data) {
  const v = stats.get(r.batsman) ?? {runs:0, deliveries:0, sixes:0};
  v.runs += r.batsman_runs ?? 0;
  v.deliveries++;
  v.sixes += Number(r.batsman_runs === 6);
  stats.set(r.batsman, v);
}
const byTeamAndPlayer = Map.groupBy(data, r => JSON.stringify([r.batting_team,r.batsman]));
const having = totals.filter(r => r.runs >= 6);
const objectGroups = Object.groupBy(data, r => r.batting_team);
```

`Map.groupBy` and `Object.groupBy` require modern runtimes. Composite keys encoded as JSON arrays avoid separator collisions for these string fields.

## 14. Indexing, lookup, joins and deduplication

``` js
const byPlayer = new Map();
for (const row of data) {
  if (!byPlayer.has(row.batsman)) byPlayer.set(row.batsman, []);
  byPlayer.get(row.batsman).push(row);
}
const virat = byPlayer.get('Virat Kohli') ?? [];
const matches = [{id:1, season:2024}, {id:2, season:2025}];
const matchIndex = new Map(matches.map(m => [m.id,m]));
const leftJoin = data.map(r => ({...r, season:matchIndex.get(r.match_id)?.season ?? null}));
const innerJoin = data.filter(r => matchIndex.has(r.match_id)).map(r => ({...r, season:matchIndex.get(r.match_id).season}));
const distinctPlayers = [...new Set(data.map(r => r.batsman))];
const lastRowPerPlayer = [...new Map(data.map(r => [r.batsman,r])).values()];
const page = data.slice(0, 10); // limit/offset
```

Map index creation O(n), typical lookup near O(1); repeated find is O(n) each. A unique-key Map overwrites duplicate keys; use arrays of rows for one-to-many joins. Keep indexes updated when data changes.

## 15. Errors and debugging

``` js
try { JSON.parse('invalid'); }
catch (error) { console.error(error.message, error.stack); }
finally { console.log('finished'); }
function validate(n) { if (!Number.isFinite(n)) throw new TypeError('Expected number'); }
console.table(data.slice(0,5));
console.time('work'); data.map(r => r.batsman); console.timeEnd('work');
console.assert(data.length > 0, 'Empty data');
```

Throw Error objects rather than strings. Read stack traces from the error message and first relevant application frame. `finally` executes on normal and exceptional exits; avoid returning from it because that can override results/errors.

## 16. Synchronous vs asynchronous, event loop and callbacks

``` js
console.log('A');
setTimeout(() => console.log('D'), 0);
Promise.resolve().then(() => console.log('C'));
console.log('B'); // A B C D
```

Synchronous code runs on the current stack. Host APIs handle timers/I/O; callbacks are scheduled later. Promise reactions and queueMicrotask run as microtasks after the current stack, before the next timer task in this example. Node also has event-loop phases and process.nextTick; exact ordering can depend on context. Async does not make CPU-heavy JS automatically parallel.

``` js
import {readFile} from 'node:fs';
readFile('deliveries.json', 'utf8', (err, text) => {
  if (err) return console.error(err);
  console.log(text);
});
```

Callback hell is deeply nested dependent callbacks. Promises and async/await flatten control flow. Inversion of control means another function controls when/how your callback runs.

## 17. Promises --- all important methods

``` js
const delay = ms => new Promise(resolve => setTimeout(resolve, ms));
const p = new Promise((resolve, reject) => {
  const ok = true;
  if (ok) resolve(42); else reject(new Error('failed'));
});
p.then(x => x * 2).then(console.log).catch(console.error).finally(() => console.log('done'));
Promise.resolve(1); Promise.reject(new Error('failure')).catch(console.error);
await Promise.all([delay(10), delay(20)]);
await Promise.allSettled([Promise.resolve(1), Promise.reject('bad')]);
await Promise.any([Promise.reject('bad'), Promise.resolve(2)]);
await Promise.race([delay(10), delay(20)]);
```

Promise states: pending, fulfilled, rejected. Settled means fulfilled or rejected. Executor runs synchronously. `then` returns a new promise; return values fulfill it, throws reject it, returned promises are adopted. `all` preserves input order and rejects on first rejection; `allSettled` reports every outcome; `any` fulfills on first success or rejects with AggregateError; `race` settles on first settlement. None automatically cancels remaining work. Empty all/allSettled fulfill, any rejects, race remains pending.

## 18. Async/await --- sequential, parallel, errors and concurrency

``` js
import {readFile} from 'node:fs/promises';
async function load(path) {
  try { return JSON.parse(await readFile(path, 'utf8')); }
  catch (err) { throw new Error(`Cannot load ${path}`, {cause:err}); }
}
const a = await load('deliveries.json');
const b = await load('deliveries.json'); // sequential
const [x,y] = await Promise.all([load('deliveries.json'),load('deliveries.json')]);
const paths = ['deliveries.json','deliveries.json'];
for (const path of paths) await load(path); // sequential
const results = await Promise.all(paths.map(load)); // concurrent
async function batches(items, limit, fn) {
  if (!Number.isInteger(limit) || limit < 1) throw new RangeError('Invalid limit');
  const out = [];
  for (let i=0;i<items.length;i+=limit) out.push(...await Promise.all(items.slice(i,i+limit).map(fn)));
  return out;
}
```

Async functions always return promises. Await suspends that function, not the entire JS thread. Avoid `forEach(async ...)` when you need to await completion. Use for...of or Promise.all. Batching bounds concurrency but waits for the slowest item in each batch.

## 19. Fetch, APIs, timeout, retry and cancellation

``` js
async function getJSON(url, signal) {
  const response = await fetch(url, {signal});
  if (!response.ok) throw new Error(`HTTP ${response.status}`);
  return response.json();
}
const controller = new AbortController();
const timer = setTimeout(() => controller.abort(), 5000);
try { console.log(await getJSON('https://example.com/api',controller.signal)); }
catch (e) { console.error(e.message); }
finally { clearTimeout(timer); }
async function postJSON(url, payload) {
  const r = await fetch(url,{method:'POST',headers:{'Content-Type':'application/json'},body:JSON.stringify(payload)});
  if (!r.ok) throw new Error(`HTTP ${r.status}`);
  return r.json();
}
async function retry(fn, shouldRetry, attempts=3) {
  for(let i=0;;i++) {
    try { return await fn(); }
    catch(e) {
      if(i+1>=attempts || !shouldRetry(e)) throw e;
      await new Promise(r=>setTimeout(r, 200*2**i + Math.random()*100));
    }
  }
}
```

Fetch does not reject merely because of HTTP 404/500. Retry transient failures only, respecting Retry-After and idempotency. Example URL is a placeholder. Modern Node and browsers support fetch and AbortController.

## 20. Node.js files, paths, streams and events

``` js
import * as fs from 'node:fs/promises';
import path from 'node:path';
await fs.mkdir('output',{recursive:true});
await fs.writeFile('output/a.txt','hello');
await fs.appendFile('output/a.txt','\nworld');
console.log(await fs.readdir('output'));
console.log((await fs.stat('output/a.txt')).size);
await fs.copyFile('output/a.txt','output/b.txt');
await fs.rename('output/b.txt','output/c.txt');
await fs.unlink('output/c.txt');
path.join('output','a.txt'); path.resolve('output'); path.extname('a.txt');
```

Large CSV: stream rows instead of loading everything into memory.

``` js
import {createReadStream} from 'node:fs';
import {parse} from 'csv-parse';
const source = createReadStream('deliveries.csv');
const parser = parse({columns:true,bom:true,skip_empty_lines:true});
source.on('error', err => parser.destroy(err));
source.pipe(parser);
let count = 0;
for await (const row of parser) { count++; }
console.log(count);
```

``` js
import {pipeline} from 'node:stream/promises';
import {createReadStream,createWriteStream} from 'node:fs';
await pipeline(createReadStream('deliveries.csv'),createWriteStream('copy.csv'));
import {EventEmitter} from 'node:events';
const bus = new EventEmitter();
bus.on('data', console.log); bus.once('ready', () => console.log('ready'));
bus.emit('data', 42); bus.emit('ready');
```

Streams support backpressure; pipeline propagates errors and manages cleanup. EventEmitter listeners normally run synchronously. An unhandled error event can terminate Node.

## 21. HTTP server --- native Node.js

``` js
import http from 'node:http';
const server = http.createServer((req,res) => {
  const url = new URL(req.url, 'http://localhost');
  if(req.method === 'GET' && url.pathname === '/html') {
    res.writeHead(200,{'Content-Type':'text/html; charset=utf-8'});
    return res.end('<h1>Hello</h1>');
  }
  if(req.method === 'GET' && url.pathname === '/json') {
    res.writeHead(200,{'Content-Type':'application/json'});
    return res.end(JSON.stringify({ok:true, name:url.searchParams.get('name')}));
  }
  res.writeHead(404); res.end('Not found');
});
server.listen(3000);
```

GET reads; POST creates/actions; PUT replaces; PATCH partially updates; DELETE removes. Common statuses: 200, 201, 204, 400, 401, 403, 404, 409, 429, 500. Validate request bodies, bound their size, authenticate protected routes, and avoid exposing secrets.

## 22. Classes, prototypes and OOP

``` js
class Player {
  #runs = 0;
  constructor(name) { this.name = name; }
  addRuns(n) { this.#runs += n; }
  get runs() { return this.#runs; }
  static create(name) { return new Player(name); }
}
class Captain extends Player {
  constructor(name,team) { super(name); this.team=team; }
}
const p = new Captain('Virat','RCB'); p.addRuns(6);
Object.getPrototypeOf(p); p instanceof Player;
const parent = {greet(){return 'hello';}};
const child = Object.create(parent); child.greet();
```

Classes use prototype-based inheritance. Encapsulation hides implementation; polymorphism allows common interfaces; abstraction exposes necessary behavior. Prefer composition when inheritance is unnecessary. SOLID: single responsibility, open/closed, Liskov substitution, interface segregation, dependency inversion.

## 23. Modules, iterators, generators and advanced patterns

``` js
// math.mjs
export const add = (a,b) => a+b;
export default function square(x){return x*x;}
// main.mjs
// import square, {add} from './math.mjs';
// const mod = await import('./math.mjs');
function* range(n){for(let i=0;i<n;i++) yield i;}
console.log([...range(3)]);
async function* pages(){yield await Promise.resolve([1,2]);yield [3];}
for await(const page of pages()) console.log(page);
const memo = new Map();
function squareCached(x){if(!memo.has(x)) memo.set(x,x*x);return memo.get(x);}
function debounce(fn,ms){let t;return function(...args){clearTimeout(t);t=setTimeout(()=>fn.apply(this,args),ms);};}
function throttle(fn,ms){let last=-Infinity;return function(...args){const now=performance.now();if(now-last>=ms){last=now;return fn.apply(this,args);}};}
const proxy = new Proxy({}, {get(target,key,receiver){return Reflect.get(target,key,receiver);}});
```

CommonJS uses require/module.exports; ES modules use import/export. Generators are lazy. Debounce waits for inactivity; this throttle runs at most once per interval without a trailing call. Memoization needs eviction for unbounded inputs.

## 24. Browser JavaScript

``` js
const button = document.querySelector('button');
button?.addEventListener('click', event => console.log(event.target));
const div = document.createElement('div');
div.textContent = 'Safe text'; document.body.append(div);
div.classList.add('active'); div.classList.toggle('active');
localStorage.setItem('prefs',JSON.stringify({theme:'dark'}));
const prefs = JSON.parse(localStorage.getItem('prefs') ?? '{}');
localStorage.removeItem('prefs');
```

DOM events capture, target and bubble. preventDefault prevents default action; stopPropagation stops propagation. Event delegation attaches a listener to a parent and uses event.target.closest. Avoid inserting untrusted HTML or storing sensitive tokens in localStorage. Browser APIs are not generally available in Node.

## 25. Testing, performance and security

``` js
import test from 'node:test';
import assert from 'node:assert/strict';
test('sum',()=>assert.equal([1,2].reduce((a,b)=>a+b,0),3));
test('async',async()=>assert.equal(await Promise.resolve(42),42));
```

Run `node --test`. Test empty arrays, nulls, malformed CSV/JSON, duplicates, missing keys, numeric strings, failures and concurrency. Use Map/Set instead of repeated scans; avoid spreading huge arrays into Math.max; stream large files; use worker_threads or Web Workers for CPU-heavy tasks. Avoid eval, validate external inputs, use parameterized database queries, and never commit secrets.

## 26. SQL-style operations in JavaScript

  SQL concept                         JavaScript equivalent
  ----------------------------------- --------------------------------
  SELECT                              map
  WHERE                               filter
  LIMIT / OFFSET                      slice
  COUNT(\*)                           length
  COUNT(column)                       filter non-null then length
  DISTINCT                            Set
  SUM                                 reduce
  AVG                                 sum / valid count
  GROUP BY                            Map.groupBy / reduce
  HAVING                              filter aggregated results
  ORDER BY                            toSorted / sort
  JOIN                                Map index + map/filter/flatMap
  COALESCE                            ??
  EXISTS                              some
  ALL                                 every
  UNION ALL                           concat
  UNION distinct (primitive values)   Set + concat

## 27. Complexity quick reference

  ----------------------------------------------------------------------------------------------------------
  Operation                           Typical complexity
  ----------------------------------- ----------------------------------------------------------------------
  Array index access                  O(1)

  find/filter/map/reduce              O(n)

  push/pop                            amortized O(1)

  shift/unshift                       O(n)

  sorting                             commonly O(n log n), engine dependent

  Map/Set lookup                      typically near O(1), specification requires average sublinear access

  Nested scan join                    O(n\*m)

  Indexed unique-key join             typically O(n+m)
  ----------------------------------------------------------------------------------------------------------

## 28. IPL practice patterns

``` js
// Runs per team
const teamRuns = new Map();
for(const r of data) teamRuns.set(r.batting_team,(teamRuns.get(r.batting_team)??0)+(r.batsman_runs??0));
// First boundary index
const boundary = data.findIndex(r=>[4,6].includes(r.batsman_runs));
// Extras from wides and no-balls only
const extras = data.reduce((s,r)=>s+(r.wide_runs??0)+(r.noball_runs??0),0);
// Count distinct matches per team
const teamMatches = new Map();
for(const r of data){if(!teamMatches.has(r.batting_team))teamMatches.set(r.batting_team,new Set());teamMatches.get(r.batting_team).add(r.match_id);}
const matchCounts = [...teamMatches].map(([team,ids])=>({team,matches:ids.size}));
```

For real cricket statistics, distinguish deliveries from legal balls and batsman balls faced; use the dataset's dismissal/extras rules. Batsman runs are not total team runs. Include all extras fields when calculating team totals.

## 29. Quick revision checklist

-   Variables, coercion, equality, scope, hoisting, closures, this.
-   Arrays, objects, Map, Set, shallow/deep copy, destructuring.
-   CSV parsing, JSON serialization, null handling, validation.
-   Filtering, mapping, reduction, grouping, sorting, joining, indexing.
-   Callbacks, event loop, microtasks, promises, async/await, concurrency.
-   Fetch, HTTP, files, streams, modules, errors, debugging and testing.
-   Classes, prototypes, generators, browser events and performance.

This is a practical reference, not an exhaustive ECMAScript or browser API specification. Examples have not been executed as a complete test suite; sections are designed as independent snippets.
