<!DOCTYPE html>  
<html lang="en">  
<head>  
    <meta charset="UTF-8">  
    <meta name="viewport" content="width=device-width, initial-scale=1.0">  
    <title>Cookie-Licious | Master Hub</title>  
    <style>  
        :root {  
            --primary: #4a2c2a;  
            --accent: #d97706;  
            --bg: #fffbeb;  
            --surface: #ffffff;  
            --text: #1f2937;  
            --text-light: #4b5563;  
            --border: #e5e7eb;  
            --danger: #dc2626;  
            --success: #16a34a;  
        }  
        * { box-sizing: border-box; margin: 0; padding: 0; font-family: 'Segoe UI', sans-serif; }  
        body { background-color: var(--bg); color: var(--text); padding-bottom: 3rem; }  
        .hidden { display: none !important; }  
  
        /* LOGIN & POPUP */  
        .login-wrapper { min-height: 100vh; display: flex; align-items: center; justify-content: center; padding: 1.5rem; background: linear-gradient(135deg, var(--primary), #2d1615); border-bottom: 6px solid var(--accent); }  
        .login-card { background: var(--surface); border-radius: 16px; padding: 2.5rem; width: 100%; max-width: 400px; box-shadow: 0 10px 25px rgba(0,0,0,0.3); }  
        .form-group { display: flex; flex-direction: column; gap: 0.35rem; margin-bottom: 1.5rem; }  
        .form-input, .form-select { padding: 0.75rem; border: 1px solid var(--border); border-radius: 12px; outline: none; background-color: #f9fafb; width: 100%; }  
        .btn-submit { background-color: var(--primary); color: white; border: none; padding: 0.75rem; border-radius: 12px; font-weight: 600; cursor: pointer; width: 100%; }  
        .popup-card { background: var(--surface); border: 2px solid var(--primary); border-radius: 16px; padding: 3rem; width: 100%; max-width: 500px; margin: 10vh auto; text-align: center; box-shadow: 0 10px 30px rgba(74,44,42,0.15); }  
        .btn-route { padding: 1rem; border-radius: 12px; font-size: 1rem; font-weight: 700; cursor: pointer; width: 100%; margin-top: 1rem; }  
        .btn-route-primary { background-color: var(--accent); color: white; border: none; }  
        .btn-route-secondary { background: none; border: 2px solid var(--primary); color: var(--primary); }  
  
        /* NAVBAR */  
        .top-navbar { background: linear-gradient(135deg, var(--primary), #2d1615); border-bottom: 4px solid var(--accent); padding: 1rem 2rem; display: flex; justify-content: space-between; align-items: center; position: sticky; top: 0; z-index: 100; color: white; }  
        .nav-links { display: flex; gap: 0.5rem; }  
        .nav-btn { background: none; border: none; color: #fef3c7; padding: 0.5rem 0.85rem; border-radius: 8px; cursor: pointer; font-weight: 600; font-size: 0.85rem; }  
        .nav-btn.active, .nav-btn:hover { background-color: var(--accent); color: white; }  
        .btn-back-hub { border: 1px dashed #fef3c7; }  
  
        /* CONTAINER & CARDS */  
        .main-container { max-width: 1100px; margin: 2rem auto; padding: 0 1.5rem; }  
        .page-card { background: var(--surface); border: 1px solid var(--border); border-radius: 16px; padding: 2.5rem; box-shadow: 0 4px 12px rgba(0,0,0,0.03); margin-bottom: 2rem; }  
        .page-card h3 { font-size: 1.5rem; color: var(--primary); margin-bottom: 1.5rem; border-bottom: 3px solid var(--bg); padding-bottom: 0.5rem; }  
        .grid-3 { display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 1.25rem; margin-bottom: 1.5rem; }  
        .data-block { background-color: var(--bg); border: 1px solid #fbd38d; border-radius: 12px; padding: 1.25rem; }  
        .data-table { width: 100%; border-collapse: collapse; background: white; border-radius: 8px; overflow: hidden; }  
        .data-table th, .data-table td { padding: 0.85rem 1.15rem; text-align: left; border-bottom: 1px solid var(--border); font-size: 0.95rem; }  
        .data-table th { background-color: var(--primary); color: white; }  
  
        /* VIP LIST ENGINE */  
        .vip-input-row { display: flex; gap: 0.75rem; margin-bottom: 1.5rem; }  
        .vip-search-bar { width: 100%; padding: 0.75rem 1rem; border: 2px solid var(--border); border-radius: 12px; outline: none; margin-bottom: 1.5rem; font-size: 1rem; }  
        .vip-search-bar:focus { border-color: var(--accent); }  
        .vip-list-container { background-color: var(--bg); border: 1px dashed var(--accent); border-radius: 12px; padding: 1.5rem; max-height: 300px; overflow-y: auto; }  
        .vip-bullet-item { display: flex; justify-content: space-between; align-items: center; padding: 0.5rem 0.75rem; background: white; border-radius: 8px; margin-bottom: 0.5rem; border: 1px solid var(--border); font-weight: 600; }  
        .btn-delete-vip { background: none; border: none; color: var(--danger); font-weight: bold; cursor: pointer; font-size: 1rem; padding: 0 0.5rem; }  
    </style>  
</head>  
<body>  
  
    <!-- STAGE 1: LOGIN GATEWAY -->  
    <div id="login-screen" class="login-wrapper">  
        <div class="login-card">  
            <div class="login-header">  
                <h1 style="color: var(--primary); text-align: center; margin-bottom: 0.5rem;">Cookie-Licious</h1>  
                <p style="color: var(--text-light); text-align: center; font-style: italic; margin-bottom: 1.5rem;">Operations Ledger</p>  
            </div>  
            <form onsubmit="verifyToken(event)">  
                <div class="form-group">  
                    <label style="font-weight: 600; color: var(--text-light);">Authorized User</label>  
                    <select class="form-select" id="username" required>  
                        <option value="" disabled selected>Select your username</option>  
                        <option value="Luca">Luca</option>  
                        <option value="Jishnu">Jishnu</option>  
                        <option value="Gurshaan">Gurshaan</option>  
                        <option value="Sai">Sai</option>  
                    </select>  
                </div>  
                <div class="form-group">  
                    <label style="font-weight: 600; color: var(--text-light);">Security Credentials</label>  
                    <input class="form-input" type="password" id="password" placeholder="Enter password" required autocomplete="off">  
                </div>  
                <button class="btn-submit" type="submit">Unlock System</button>  
                <p id="error-box" class="error-msg hidden" style="color: var(--danger); text-align: center; font-weight: bold; margin-top: 1rem;">Access Denied.</p>  
            </form>  
        </div>  
    </div>  
  
    <!-- STAGE 2: ROUTING POPUP -->  
    <div id="popup-screen" class="hidden">  
        <div class="popup-card">  
            <h2 style="color: var(--primary); font-weight: 800; margin-bottom: 0.5rem;">Operations Gatekeeper</h2>  
            <p id="popup-greeting" style="color: var(--text-light); margin-bottom: 2rem;"></p>  
            <div class="popup-btn-stack">  
                <button id="btn-popup-direct" class="btn-route btn-route-primary" onclick="routeToAssignedSection()">Go To Your Deployment Section</button>  
                <button id="btn-popup-all" class="btn-route btn-route-secondary" onclick="routeToMasterSuite()">View Full Master Suite</button>  
            </div>  
        </div>  
    </div>  
  
    <!-- STAGE 3: WORKSPACE DASHBOARD -->  
    <div id="dashboard-screen" class="hidden">  
        <nav class="top-navbar">  
            <div class="nav-logo"><h2>Cookie-Licious <span id="welcome-text"></span></h2></div>  
            <div class="nav-links">  
                <button id="nav-tab-1" class="nav-btn active" onclick="showPage('team-page', this)">1. Team Roles</button>  
                <button id="nav-tab-vip" class="nav-btn hidden" onclick="showPage('vip-page', this)">👑 CEO VIP List</button>  
                <button id="nav-tab-2" class="nav-btn" onclick="showPage('recipe-page', this)">2. XXL Recipes</button>  
                <button id="nav-tab-3" class="nav-btn" onclick="showPage('method-page', this)">3. Baking Method</button>  
                <button id="nav-tab-4" class="nav-btn" onclick="showPage('math-page', this)">4. Financial Ledger</button>  
                <button id="nav-tab-5" class="nav-btn" onclick="showPage('stealth-page', this)">5. Stealth Logistics</button>  
                <button class="nav-btn btn-back-hub" onclick="returnToHub()">← Hub</button>  
                <button class="nav-btn btn-logout" style="border: 1px solid white;" onclick="terminateSession()">Log Out</button>  
            </div>  
        </nav>  
  
        <div class="main-container">  
            <!-- PAGE 1: TEAM ROLES & CEO COUNTER -->  
            <div id="team-page" class="page-card">  
                <h3>1. Team Roles Distribution</h3>  
                <div id="ceo-tracker-block" class="hidden" style="margin-bottom: 2rem; border: 2px solid var(--accent); padding: 1.5rem; border-radius: 12px; background-color: #fff9db;">  
                    <h4 style="color: var(--primary); margin-bottom: 1rem; font-weight: 800;">📊 System Attendance Logs (CEO Matrix View)</h4>  
                    <div class="grid-3">  
                        <div class="data-block" style="background: white;"><div style="font-size: 0.8rem; color: var(--accent); font-weight: 700;">Sai Logins</div><div id="count-sai" style="font-size: 1.5rem; font-weight: bold;">0</div></div>  
                        <div class="data-block" style="background: white;"><div style="font-size: 0.8rem; color: var(--accent); font-weight: 700;">Jishnu Logins</div><div id="count-jishnu" style="font-size: 1.5rem; font-weight: bold;">0</div></div>  
                        <div class="data-block" style="background: white;"><div style="font-size: 0.8rem; color: var(--accent); font-weight: 700;">Gurshaan Logins</div><div id="count-gurshaan" style="font-size: 1.5rem; font-weight: bold;">0</div></div>  
                    </div>  
                </div>  
                <table class="data-table">  
                    <thead><tr><th>Executive Position</th><th>Assignee</th><th>Responsibilities</th></tr></thead>  
                    <tbody>  
                        <tr><td><b>CEO (Chief Executive)</b></td><td><span class="badge-role">Luca</span></td><td>Ledger tracking, pricing approval matrix, master schedule deployment.</td></tr>  
                        <tr><td><b>Production Cooks</b></td><td><span class="badge-role">Luca & Jishnu</span></td><td>Dough prep processing on Friday, baking on Saturday, kitchen cleanup.</td></tr>  
                        <tr><td><b>Lead Designer</b></td><td><span class="badge-role">Gurshaan</span></td><td>Brand artwork creation, visual asset generation, packaging label layout designs.</td></tr>  
                        <tr><td><b>Sales/Ad Agent</b></td><td><span class="badge-role">Sai</span></td><td>Cash ledger clearance, peer pitching networks, secure product hands-offs.</td></tr>  
                    </tbody>  
                </table>  
            </div>  
  
            <!-- EXCLUSIVE PAGE: VIP USERS MANAGEMENT (LUCA DEPLOYMENT ONLY) -->  
            <div id="vip-page" class="page-card hidden">  
                <h3>👑 VIP Pass Registry Management (Alphabetical Order)</h3>  
                <input type="text" id="vip-search" class="vip-search-bar" placeholder="🔍 Search database for a VIP member name..." oninput="filterVIPList()">  
                <div class="vip-input-row">  
                    <input type="text" id="vip-name-input" class="form-input" style="background: white;" placeholder="Enter new VIP first name...">  
                    <button class="btn-submit" style="width: auto; padding: 0 2rem; background-color: var(--accent);" onclick="addNewVIPUser()">Add To Registry</button>  
                </div>  
                <div class="vip-list-container">  
                    <div id="vip-bullet-list" style="list-style-type: none;"></div>  
                </div>  
            </div>  
  
            <!-- PAGE 2: RECIPES -->  
            <div id="recipe-page" class="page-card hidden">  
                <h3>2. Master XXL Formulations (5 x 200g Mounds)</h3>  
                <table class="data-table">  
                    <thead><tr><th>Variant</th><th>Wet Ingredients</th><th>Dry Ingredients</th><th>Mix-ins & Additions</th></tr></thead>  
                    <tbody>  
                        <tr><td><b>Signature Smartie</b></td><td>125g butter, 175g sugar, 1 egg, 1 tsp vanilla</td><td>275g flour, 1.5 tsp baking powder, 0.5 bicarb, 0.5 salt</td><td>200g internal Smarties / 50g pressed on top post-bake</td></tr>  
                        <tr><td><b>Triple Chocolate</b></td><td>125g butter, 175g sugar, 1 egg, 1 tsp vanilla</td><td>250g flour, 25g cocoa, 1.5 powder, 0.5 bicarb, 0.5 salt</td><td>200g mixed chips inside / 50g pressed on top post-bake</td></tr>  
                        <tr><td><b>Cookies & Cream</b></td><td>125g butter, 175g sugar, 1 egg, 1 tsp vanilla</td><td>275g flour, 1.5 powder, 0.5 bicarb, 0.5 salt</td><td>150g crushed Oreos + 100g white chips / Oreo top shards</td></tr>  
                        <tr><td><b>Biscoff Volcano</b></td><td>125g butter, 175g sugar, 1 egg, 1 tsp vanilla</td><td>275g flour, 1 tsp cinnamon, 1.5 powder, 0.5 bicarb, 0.5 salt</td><td>150g white chips inside / Core: 5 tbsp frozen Biscoff spread</td></tr>  
                    </tbody>  
                </table>  
            </div>  
  
            <!-- PAGE 3: METHOD -->  
            <div id="method-page" class="page-card hidden">  
                <h3>3. Standard Baking Method & Kitchen Gear</h3>  
                <table class="data-table">  
                    <thead><tr><th>Step</th><th>Directives</th><th>Gear Allocation</th></tr></thead>  
                    <tbody>  
                        <tr><td><b>1. Wet Mix</b></td><td>Cream butter and sugar. Whisk in egg and vanilla extract until fluid emulsion forms.</td><td>Large bowl, wooden spoon, measuring spoons</td></tr>  
                        <tr><td><b>2. Dry & Mix-ins</b></td><td>Sift dry components. Fold mix-ins continuously until a thick dough canvas forms.</td><td>Digital metric scales</td></tr>  
                        <tr><td><b>3. Shape</b></td><td>Weigh out into 5 equal 200g portions. Shape upward into tall pyramids (do not flatten).</td><td>Digital kitchen scales, flat trays</td></tr>  
                        <tr><td><b>4. Freeze</b></td><td>Freeze mounds on a plate for 45-60 minutes to lock dimensions and stop flatness runout.</td><td>Parchment paper lines</td></tr>  
                        <tr><td><b>5. Bake</b></td><td>Place 2-3 per tray. Fire at 180°C Fan (200°C regular) for 14-16 minutes until edges are golden.</td><td>2 large trays, parchment, oven gloves</td></tr>  
                        <tr><td><b>6. Finish</b></td><td>Press top additions immediately. Cool completely on the tray framework for 30 minutes.</td><td>Cooling wire racks</td></tr>  
                    </tbody>  
                </table>  
            </div>  
  
            <!-- PAGE 4: LEDGER -->  
            <div id="math-page" class="page-card hidden">  
                <h3>4. Product Cost Sheets & Launch Projections (20 Volume)</h3>  
                <table class="data-table">  
                    <thead><tr><th>Variant Line Item</th><th>Unit Cost</th><th>Normal Price</th><th>VIP Rate</th><th>Net Unit Profit</th></tr></thead>  
                    <tbody>  
                        <tr><td>Smartie</td><td>£1.10</td><td>£3.50</td><td>£3.00</td><td class="text-success">£2.40 clear</td></tr>  
                        <tr><td>Triple Chocolate</td><td>£0.95</td><td>£3.50</td><td>£3.00</td><td class="text-success">£2.55 clear</td></tr>  
                        <tr><td>Cookies & Cream</td><td>£1.05</td><td>£3.50</td><td>£3.00</td><td class="text-success">£2.45 clear</td></tr>  
                        <tr><td>Biscoff Volcano</td><td>£1.20</td><td>£3.50</td><td>£3.00</td><td class="text-success">£2.30 clear</td></tr>  
                    </tbody>  
                </table>  
                <div class="grid-3" style="margin-top: 2rem;">  
                    <div class="data-block"><div style="font-size:0.8rem; color:var(--accent); font-weight:700;">Launch Cash (Revenue)</div><div style="font-size:1.5rem; font-weight:bold; color:var(--success);">£70.00</div></div>  
                    <div class="data-block"><div style="font-size:0.8rem; color:var(--accent); font-weight:700;">Ingredient Replenishment</div><div style="font-size:1.5rem; font-weight:bold; color:var(--danger);">-£21.50</div><div style="font-size:0.8rem; color:var(--text-light);">"Business Box" savings</div></div>  
                    <div class="data-block"><div style="font-size:0.8rem; color:var(--accent); font-weight:700;">Take-Home Dividends</div><div style="font-size:1.5rem; font-weight:bold;">£16.16 <span style="font-size:0.8rem; font-weight:normal; color:var(--text-light);">each</span></div><div style="font-size:0.8rem; color:var(--text-light);">Split for Luca, Jishnu, Sai</div></div>  
                </div>  
            </div>  
  
            <!-- PAGE 5: LOGISTICS -->  
            <div id="stealth-page" class="page-card hidden">  
                <h3>5. VIP Schemes & Covert Sales Tactics</h3>  
                <div class="grid-3">  
                    <div class="data-block"><div style="font-size:0.8rem; color:var(--accent); font-weight:700;">🎟️ VIP Scheme Rules</div><div style="font-size:1.1rem; font-weight:bold; margin:0.25rem 0;">£2.00 Monday Fee</div><div style="font-size:0.85rem; color:var(--text-light);">Passholders get 50p off every cookie. Sai signs with a specific coloured gel pen to stop counterfeits.</div></div>  
                    <div class="data-block"><div style="font-size:0.8rem; color:var(--accent); font-weight:700;">📦 Stealth Packing</div><div style="font-size:1.1rem; font-weight:bold; margin:0.25rem 0;">Aluminium Foil Pack</div><div style="font-size:0.85rem; color:var(--text-light);">Wrap cookies tightly. Stick label on top. Pack in Tupperware. Deliver upside down so label faces down in bag.</div></div>  
                    <div class="data-block"><div style="font-size:0.8rem; color:var(--accent); font-weight:700;">🤫 Covert Deliveries</div><div style="font-size:1.1rem; font-weight:bold; margin:0.25rem 0;">Locker & Bike Rack Handover</div><div style="font-size:0.85rem; color:var(--text-light);">Sai collects cash at morning break. Bring one test unit on Friday to show off. Emergency Alibi: "Friend's birthday gift."</div></div>  
                </div>  
            </div>  
        </div>  
    </div>  
  
    <!-- ENGINE CONTROLLER -->  
    <script>  
        const USER_KEYS = { "Luca": "cookieceo", "Sai": "cookieseller", "Gurshaan": "cookieae", "Jishnu": "cookiecook" };  
  
        if(!localStorage.getItem('logins_sai')) localStorage.setItem('logins_sai', '0');  
        if(!localStorage.getItem('logins_jishnu')) localStorage.setItem('logins_jishnu', '0');  
        if(!localStorage.getItem('logins_gurshaan')) localStorage.setItem('logins_gurshaan', '0');  
          
        // FIXED DATABASE CHECK: Only creates the core items if it's completely empty so it never erases new user inputs  
        if(!localStorage.getItem('vip_database')) {  
            localStorage.setItem('vip_database', JSON.stringify(["Alex", "Ben", "Charlie"]));  
        }  
  
        let currentActiveUser = "";  
        let isMasterViewMode = false;  
  
        function verifyToken(event) {  
            event.preventDefault();  
            const user = document.getElementById('username').value;  
            const pass = document.getElementById('password').value;  
            const errBox = document.getElementById('error-box');  
  
            if (user !== "" && pass === USER_KEYS[user]) {  
                currentActiveUser = user;  
                errBox.classList.add('hidden');  
                document.getElementById('password').value = '';  
                  
                if(user !== "Luca") {  
                    let logVal = parseInt(localStorage.getItem('logins_' + user.toLowerCase()));  
                    localStorage.setItem('logins_' + user.toLowerCase(), (logVal + 1).toString());  
                }  
  
                document.getElementById('login-screen').classList.add('hidden');  
                document.getElementById('popup-screen').classList.remove('hidden');  
                document.getElementById('popup-greeting').innerText = "Identify flight path, " + user + ". Ready to route deployment sectors.";  
            } else {  
                errBox.classList.remove('hidden');  
                document.getElementById('password').value = '';  
            }  
        }  
  
        function routeToAssignedSection() {  
            isMasterViewMode = false;  
            document.getElementById('popup-screen').classList.add('hidden');  
            document.getElementById('dashboard-screen').classList.remove('hidden');  
            document.getElementById('welcome-text').innerText = "| Welcome " + currentActiveUser;  
  
            resetNavTabsVisibility();  
  
            if (currentActiveUser === "Luca") {  
                document.getElementById('ceo-tracker-block').classList.remove('hidden');  
                document.getElementById('nav-tab-vip').classList.remove('hidden');  
                updateCeoLiveCountersDisplay();  
                renderVIPList();  
                showPage('team-page', document.getElementById('nav-tab-1'));  
            } else if (currentActiveUser === "Sai") {  
                showPage('math-page', document.getElementById('nav-tab-4'));  
                hideRestrictedTabs(['nav-tab-1', 'nav-tab-2', 'nav-tab-3', 'nav-tab-5']);  
            } else if (currentActiveUser === "Gurshaan") {  
                showPage('stealth-page', document.getElementById('nav-tab-5'));  
                hideRestrictedTabs(['nav-tab-1', 'nav-tab-2', 'nav-tab-3', 'nav-tab-4']);  
            } else if (currentActiveUser === "Jishnu") {  
                showPage('method-page', document.getElementById('nav-tab-3'));  
                hideRestrictedTabs(['nav-tab-1', 'nav-tab-4', 'nav-tab-5']);  
            }  
        }  
  
        function routeToMasterSuite() {  
            isMasterViewMode = true;  
            document.getElementById('popup-screen').classList.add('hidden');  
            document.getElementById('dashboard-screen').classList.remove('hidden');  
            document.getElementById('welcome-text').innerText = "| Welcome " + currentActiveUser + " (Master View)";  
              
            document.getElementById('ceo-tracker-block').classList.add('hidden');  
            document.getElementById('nav-tab-vip').classList.add('hidden');  
              
            resetNavTabsVisibility();  
            showPage('team-page', document.getElementById('nav-tab-1'));  
        }  
  
        /* VIP LIST FUNCTIONS */  
        function renderVIPList(filterKeyword = "") {  
            let vips = JSON.parse(localStorage.getItem('vip_database'));  
            vips.sort((a, b) => a.localeCompare(b, undefined, { sensitivity: 'base' }));  
              
            const container = document.getElementById('vip-bullet-list');  
            container.innerHTML = "";  
  
            vips.forEach((name) => {  
                if(filterKeyword !== "" && !name.toLowerCase().includes(filterKeyword.toLowerCase())) {  
                    return;   
                }  
                  
                let item = document.createElement('div');  
                item.className = "vip-bullet-item";  
                item.innerHTML = "• " + name + " <button class='btn-delete-vip' onclick='deleteVIPUser(\"" + name + "\")'>×</button>";  
                container.appendChild(item);  
            });  
        }  
  
        function addNewVIPUser() {  
            const input = document.getElementById('vip-name-input');  
            let name = input.value.trim();  
            if(name === "") return;  
  
            let vips = JSON.parse(localStorage.getItem('vip_database'));  
            vips.push(name);  
            localStorage.setItem('vip_database', JSON.stringify(vips));  
              
            input.value = "";  
            document.getElementById('vip-search').value = "";  
            renderVIPList();  
        }  
  
        function deleteVIPUser(nameToDelete) {  
            let vips = JSON.parse(localStorage.getItem('vip_database'));  
            vips = vips.filter(n => n !== nameToDelete);  
            localStorage.setItem('vip_database', JSON.stringify(vips));  
            renderVIPList(document.getElementById('vip-search').value);  
        }  
  
        function filterVIPList() {  
            const searchKeyword = document.getElementById('vip-search').value;  
            renderVIPList(searchKeyword);  
        }  
  
        function updateCeoLiveCountersDisplay() {  
            document.getElementById('count-sai').innerText = localStorage.getItem('logins_sai');  
            document.getElementById('count-jishnu').innerText = localStorage.getItem('logins_jishnu');  
            document.getElementById('count-gurshaan').innerText = localStorage.getItem('logins_gurshaan');  
        }  
  
        function returnToHub() {  
            document.getElementById('dashboard-screen').classList.add('hidden');  
            document.getElementById('popup-screen').classList.remove('hidden');  
        }  
  
        function terminateSession() {  
            currentActiveUser = "";  
            document.getElementById('password').value = '';  
            document.getElementById('username').selectedIndex = 0;  
            document.getElementById('dashboard-screen').classList.add('hidden');  
            document.getElementById('popup-screen').classList.add('hidden');  
            document.getElementById('login-screen').classList.remove('hidden');  
        }  
  
        function showPage(pageId, btnElement) {  
            const navButtons = document.querySelectorAll('.nav-btn');  
            navButtons.forEach(btn => btn.classList.remove('active'));  
            if(btnElement) btnElement.classList.add('active');  
  
            const allPages = document.querySelectorAll('.page-card');  
            allPages.forEach(page => page.classList.add('hidden'));  
  
            document.getElementById(pageId).classList.remove('hidden');  
  
            if(pageId === 'team-page' && currentActiveUser === 'Luca' && !isMasterViewMode) {  
                document.getElementById('ceo-tracker-block').classList.remove('hidden');  
            } else {  
                document.getElementById('ceo-tracker-block').classList.add('hidden');  
            }  
            window.scrollTo({ top: 0 });  
        }  
  
        function resetNavTabsVisibility() {  
            const tabs = ['nav-tab-1', 'nav-tab-2', 'nav-tab-3', 'nav-tab-4', 'nav-tab-5', 'nav-tab-vip'];  
            tabs.forEach(t => document.getElementById(t).classList.add('hidden'));  
            ['nav-tab-1', 'nav-tab-2', 'nav-tab-3', 'nav-tab-4', 'nav-tab-5'].forEach(t => document.getElementById(t).classList.remove('hidden'));  
        }  
  
        function hideRestrictedTabs(tabIdsArray) {  
            tabIdsArray.forEach(id => document.getElementById(id).classList.add('hidden'));  
        }  
    </script>  
</body>  
</html>  
  
