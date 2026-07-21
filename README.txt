BAPUJI GLASS & ALUMINIUM — BILLING APP (PWA)
==============================================

Ha folder tumcha billing app la "installable app" (PWA) banवतो —
phone chya home screen var icon yeईल, offline pan chalel, Play Store
chi garaj nahi.

MAHATVACHE (IMPORTANT):
------------------------
"Add to Home Screen" / install icon dakhavnyasathi ha app
HTTPS var host kelela asava lागto. Nusta ha file phone madhe
double-click karun ughadla tar install prompt yenar nahi
(browser security rule ahe, tyat badal karta yet nahi).

Free madhe host karnyacha sopa mार्ग: GITHUB PAGES
----------------------------------------------------
1. github.com var free account banwa (nasel tar).
2. Navीn repository banwa, nav dya jase: bapuji-billing
3. Ya folder madhle sagle files (index.html, manifest.json,
   sw.js, icons/ folder) tya repository madhe upload kara.
4. Repository Settings -> Pages madhe jaun, "Deploy from branch"
   nivडa, branch = main, folder = / (root), Save kara.
5. 1-2 minitanni tumhala ek link milel, jasa:
   https://tumcha-username.github.io/bapuji-billing/
6. Ha link phone chya Chrome madhe ughada.
7. Chrome madhla menu (3 dots) -> "Add to Home screen" / "Install app"
   dabla, ki app icon phone var yeईl.

Doosra pryaya: Netlify / Vercel (drag & drop)
------------------------------------------------
1. netlify.com var jaun free account banwa.
2. "Add new site" -> "Deploy manually" nivडa.
3. ha pura folder (index.html sakat) tyat drag-drop kara.
4. link milel, to phone var Chrome madhe ughadun
   "Add to Home screen" kara.

DATA KUTHE SAVE HOTO?
-----------------------
Tumche saglে estimates/invoices/company profile phone chya
browser madhech (localStorage) save hotat — kuthlyahi server var
jat nahi. Mhanje ekach phone/browser var data disel; doosऱ्या
device var tach data automatically yenar nahi. Regular backup
ghenyasathi app madhla "Backup & restore" (JSON download) feature
vaparat ja — mahinyatun ekda tari backup ghya.

FILES YA FOLDER MADHYE:
-------------------------
index.html              -> pura billing app (mukhya file)
manifest.json            -> app cha naav, icon, colors sangणara file
sw.js                     -> offline kaam karnyasathi service worker
icons/icon-192.png        -> chota app icon
icons/icon-512.png        -> mota app icon
icons/icon-512-maskable.png -> Android round/squircle icon sathi
