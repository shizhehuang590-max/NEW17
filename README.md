[index (29).html](https://github.com/user-attachments/files/27487271/index.29.html)
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>IC Design Benchmark Pro - 8D Differential Physics Engine</title>

    <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/controls/OrbitControls.js"></script>
    <script src="https://cdn.plot.ly/plotly-2.24.1.min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>

    <style>
        /* ==========================================================================
           1. 核心變數與 Apple Pro 級暗黑模式 UI 
           ========================================================================== */
        :root {
            --bg-base: #0a0a0f;
            --bg-panel: #131318;
            --bg-card: #1c1c22;
            --text-primary: #ffffff;
            --text-secondary: #9ca3af;
            --text-muted: #6b7280;
            --accent-blue: #3b82f6;
            --accent-green: #10b981;
            --accent-orange: #f59e0b;
            --accent-red: #ef4444;
            --accent-pink: #ec4899;
            --accent-purple: #8b5cf6;
            --border-color: #2d2d3a;
            --font-mono: "SF Mono", Consolas, "Courier New", monospace;
            --radius-md: 8px;
            --radius-lg: 12px;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;
            background-color: var(--bg-base);
            color: var(--text-primary);
            margin: 0; 
            padding: 25px 40px; 
            line-height: 1.6;
            -webkit-font-smoothing: antialiased;
        }

        h1, h2, h3, h4 { margin-top: 0; color: var(--text-primary); font-weight: 600; }
        h1 { text-align: center; font-size: 32px; margin-bottom: 5px; letter-spacing: 1px; }
        .subtitle { text-align: center; color: var(--text-secondary); margin-bottom: 35px; font-size: 15px; }
        h2 { 
            font-size: 20px; 
            border-left: 4px solid var(--accent-blue); 
            padding-left: 12px; 
            margin-bottom: 20px; 
            display: flex;
            align-items: center;
        }

        /* 佈局網格 */
        .container { max-width: 1600px; margin: 0 auto; display: flex; flex-direction: column; gap: 30px; }
        .grid-2 { display: grid; grid-template-columns: 1fr 1fr; gap: 25px; }
        .grid-3 { display: grid; grid-template-columns: 1.2fr 1fr; gap: 20px; } 
        
        .card {
            background: var(--bg-card); 
            border: 1px solid var(--border-color);
            border-radius: var(--radius-lg); 
            padding: 30px; 
            box-shadow: 0 10px 40px rgba(0,0,0,0.6);
        }

        /* 控制面板與按鈕 */
        button {
            background: #27272a; color: white; border: 1px solid #3f3f46;
            padding: 12px 24px; border-radius: var(--radius-md); font-size: 14px; font-weight: bold;
            cursor: pointer; transition: all 0.2s ease;
        }
        button:hover { background: #3f3f46; transform: translateY(-1px); box-shadow: 0 4px 12px rgba(0,0,0,0.4); }
        .btn-run { background: rgba(59, 130, 246, 0.15); color: var(--accent-blue); border-color: var(--accent-blue); }
        .btn-run:hover { background: rgba(59, 130, 246, 0.3); }
        .btn-sa { background: rgba(236, 72, 153, 0.15); color: var(--accent-pink); border-color: var(--accent-pink); }
        .btn-sa:hover { background: rgba(236, 72, 153, 0.3); }

        .terminal {
            background: #000; border: 1px solid var(--border-color); border-radius: var(--radius-md);
            padding: 16px; font-family: var(--font-mono); font-size: 13px; color: #4ade80;
            height: 180px; overflow-y: auto; line-height: 1.6; margin-top: 15px;
            box-shadow: inset 0 0 15px rgba(0,0,0,0.8);
        }
        .term-time { color: var(--text-muted); margin-right: 10px; }
        .term-err { color: var(--accent-red); }
        .term-warn { color: var(--accent-orange); }
        .term-good { color: var(--accent-blue); }

        /* SVG 電路圖樣式 */
        .svg-container {
            background: #0d0d12; border: 1px solid var(--border-color); border-radius: var(--radius-md);
            display: flex; justify-content: center; align-items: center; padding: 20px; min-height: 400px;
        }
        svg text { font-family: var(--font-mono); font-size: 12px; fill: var(--text-primary); font-weight: bold; }
        .wire { stroke: #52525b; stroke-width: 2; fill: none; }
        .wire-active { stroke: var(--accent-green); stroke-width: 2.5; fill: none; }
        .wire-vcc { stroke: var(--accent-red); stroke-width: 2.5; fill: none; }
        .comp { stroke: var(--text-primary); stroke-width: 2; fill: none; }

        /* Canvas 與 3D */
        .canvas-box { 
            width: 100%; height: 500px; background: #050508; 
            border-radius: var(--radius-md); border: 1px solid var(--border-color); 
            position: relative; overflow: hidden;
        }
        
        /* 表格容器防破版 */
        .table-wrapper {
            width: 100%; max-height: 380px; overflow-y: auto; overflow-x: hidden; 
            background: var(--bg-panel); border: 1px solid var(--border-color);
            border-radius: var(--radius-md); margin-top: 15px;
        }
        .table-wrapper::-webkit-scrollbar { width: 8px; }
        .table-wrapper::-webkit-scrollbar-track { background: var(--bg-base); }
        .table-wrapper::-webkit-scrollbar-thumb { background: #3f3f46; border-radius: 4px; }
        .table-wrapper::-webkit-scrollbar-thumb:hover { background: #52525b; }

        table { 
            width: 100%; table-layout: fixed; border-collapse: collapse; 
            font-size: 12px; font-family: var(--font-mono); color: #fff; 
        }
        thead th { position: sticky; top: 0; background: #27272a; z-index: 10; border-bottom: 2px solid var(--border-color); }
        th, td { padding: 10px 8px; border-bottom: 1px solid #2d2d3a; text-align: right; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
        
        th:nth-child(1), td:nth-child(1) { width: 15%; text-align: center; } 
        th:nth-child(2), td:nth-child(2) { width: 20%; } 
        th:nth-child(3), td:nth-child(3) { width: 20%; } 
        th:nth-child(4), td:nth-child(4) { width: 22%; } 
        th:nth-child(5), td:nth-child(5) { width: 23%; } 

        tr:nth-child(even) { background-color: rgba(255, 255, 255, 0.02); }
        tr:hover { background: rgba(236,72,153,0.15); } 
        
        .val-good { color: var(--accent-green); font-weight: bold; }
        .val-bad { color: var(--accent-red); font-weight: bold; }

        /* 滑桿控制面板 - 新增網格排版 */
        .control-panel { background: #18181b; padding: 20px; border-radius: var(--radius-md); border: 1px solid #27272a;}
        .ind-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 15px; margin-top: 15px; border-top: 1px solid var(--border-color); padding-top: 15px;}
        input[type="range"] { 
            width: 100%; height: 6px; background: #3f3f46; 
            border-radius: 3px; outline: none; -webkit-appearance: none; margin-top: 8px;
        }
        input[type="range"]::-webkit-slider-thumb {
            -webkit-appearance: none; width: 16px; height: 16px; 
            background: var(--accent-blue); border-radius: 50%; cursor: pointer;
        }
        .control-label { display: flex; justify-content: space-between; font-size: 12px; color: var(--text-primary); font-weight: bold;}
        .val-badge { background: rgba(59, 130, 246, 0.2); color: var(--accent-blue); padding: 2px 6px; border-radius: 4px; font-family: var(--font-mono);}
        
        /* 各電感特定顏色標籤 */
        .badge-in { color: #3b82f6; background: rgba(59, 130, 246, 0.15); }
        .badge-int { color: #10b981; background: rgba(16, 185, 129, 0.15); }
        .badge-out { color: #ef4444; background: rgba(239, 68, 68, 0.15); }
    </style>
</head>
<body>

<div class="container">
    <header>
        <h1>IC Design Benchmark Studio</h1>
        <div class="subtitle">BJT 真實物理退火引擎 & TSMC 28nm 8維差動 PA Driver (全電感獨立控制)</div>
    </header>

    <div class="card">
        <h2 style="color: var(--accent-pink);">
            <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" style="margin-right: 10px;">
                <path d="M22 12h-4l-3 9L9 3l-3 9H2"></path>
            </svg>
            Part 1: BJT Differential Pair Benchmark (30 Seeds)
        </h2>
        
        <div class="grid-3">
            <div>
                <div class="svg-container">
                    <svg width="450" height="380" viewBox="0 0 450 380">
                        <defs><pattern id="grid" width="20" height="20" patternUnits="userSpaceOnUse"><path d="M 20 0 L 0 0 0 20" fill="none" stroke="#222" stroke-width="0.5"/></pattern></defs>
                        <rect width="450" height="380" fill="url(#grid)" />
                        <line x1="50" y1="30" x2="400" y2="30" class="wire-vcc"/><text x="210" y="20" fill="#ef4444" font-weight="bold">+VCC = 24V</text>
                        <text x="175" y="55" fill="#a1a1aa">PNP Active Current Mirror</text>
                        <circle cx="150" cy="80" r="16" class="comp" stroke="#f59e0b"/>
                        <line x1="150" y1="30" x2="150" y2="64" class="wire"/>
                        <polygon points="145,55 155,55 150,64" fill="#f59e0b"/>
                        <line x1="134" y1="80" x2="140" y2="80" class="wire"/>
                        <line x1="150" y1="96" x2="150" y2="140" class="wire-active"/> 
                        <line x1="140" y1="68" x2="140" y2="92" class="comp" stroke-width="3"/>
                        <circle cx="300" cy="80" r="16" class="comp" stroke="#f59e0b"/>
                        <line x1="300" y1="30" x2="300" y2="64" class="wire"/>
                        <polygon points="295,55 305,55 300,64" fill="#f59e0b"/>
                        <line x1="316" y1="80" x2="310" y2="80" class="wire"/>
                        <line x1="300" y1="96" x2="300" y2="140" class="wire-active"/>
                        <line x1="310" y1="68" x2="310" y2="92" class="comp" stroke-width="3"/>
                        <line x1="150" y1="120" x2="125" y2="120" class="wire"/><line x1="125" y1="120" x2="125" y2="80" class="wire"/><line x1="125" y1="80" x2="134" y2="80" class="wire"/>
                        <line x1="125" y1="80" x2="90" y2="80" class="wire"/><line x1="90" y1="80" x2="90" y2="48" class="wire"/><line x1="90" y1="48" x2="345" y2="48" class="wire"/><line x1="345" y1="48" x2="345" y2="80" class="wire"/><line x1="345" y1="80" x2="316" y2="80" class="wire"/>
                        <circle cx="150" cy="170" r="16" class="comp" stroke="#10b981"/>
                        <line x1="150" y1="140" x2="150" y2="154" class="wire-active"/><line x1="134" y1="170" x2="140" y2="170" class="wire"/><line x1="150" y1="186" x2="150" y2="220" class="wire"/>
                        <polygon points="145,195 155,195 150,186" fill="#10b981"/><line x1="140" y1="158" x2="140" y2="182" class="comp" stroke-width="3"/>
                        <circle cx="110" cy="170" r="4" fill="#3b82f6"/><text x="70" y="175">Vin+</text><line x1="110" y1="170" x2="134" y2="170" class="wire"/>
                        <circle cx="300" cy="170" r="16" class="comp" stroke="#10b981"/>
                        <line x1="300" y1="140" x2="300" y2="154" class="wire-active"/><line x1="316" y1="170" x2="310" y2="170" class="wire"/><line x1="300" y1="186" x2="300" y2="220" class="wire"/>
                        <polygon points="295,195 305,195 300,186" fill="#10b981"/><line x1="310" y1="158" x2="310" y2="182" class="comp" stroke-width="3"/>
                        <circle cx="340" cy="170" r="4" fill="#3b82f6"/><text x="350" y="175">Vin-</text><line x1="340" y1="170" x2="316" y2="170" class="wire"/>
                        <circle cx="300" cy="140" r="5" fill="#f59e0b"/><line x1="300" y1="140" x2="360" y2="140" class="wire-active" stroke-width="3"/><text x="370" y="145" fill="#f59e0b" font-size="14px">Vout</text>
                        <line x1="150" y1="220" x2="225" y2="220" class="wire"/><line x1="300" y1="220" x2="225" y2="220" class="wire"/><line x1="225" y1="220" x2="225" y2="240" class="wire"/>
                        <circle cx="225" cy="255" r="16" class="comp" stroke="#8b5cf6"/>
                        <line x1="225" y1="240" x2="225" y2="271" class="wire"/><line x1="241" y1="255" x2="230" y2="255" class="wire"/>
                        <polygon points="220,277 230,277 225,268" fill="#8b5cf6"/><line x1="230" y1="243" x2="230" y2="267" class="comp" stroke-width="3"/>
                        <rect x="215" y="285" width="20" height="35" fill="none" stroke="#ec4899" stroke-width="2"/><text x="245" y="305" fill="#ec4899" id="txt-re">RE (待優化)</text>
                        <line x1="225" y1="271" x2="225" y2="285" class="wire"/><line x1="225" y1="320" x2="225" y2="350" class="wire"/>
                        <circle cx="380" cy="255" r="16" class="comp" stroke="#8b5cf6"/>
                        <line x1="380" y1="190" x2="380" y2="239" class="wire"/><line x1="364" y1="255" x2="370" y2="255" class="wire"/>
                        <polygon points="375,277 385,277 380,268" fill="#8b5cf6"/><line x1="370" y1="243" x2="370" y2="267" class="comp" stroke-width="3"/>
                        <rect x="370" y="155" width="20" height="35" fill="none" stroke="#ec4899" stroke-width="2"/><text x="400" y="175" fill="#ec4899" id="txt-rref">Rref (待優化)</text>
                        <line x1="380" y1="30" x2="380" y2="155" class="wire"/><line x1="380" y1="271" x2="380" y2="350" class="wire"/>
                        <line x1="380" y1="220" x2="345" y2="220" class="wire"/><line x1="345" y1="220" x2="345" y2="255" class="wire"/><line x1="345" y1="255" x2="364" y2="255" class="wire"/><line x1="345" y1="255" x2="241" y2="255" class="wire"/>
                        <line x1="50" y1="350" x2="400" y2="350" class="wire" stroke-width="4"/>
                    </svg>
                </div>
                <button class="btn-sa" onclick="runBJT_30Seeds()" style="width: 100%; margin-top: 15px;">
                    🔥 執行 30 Seeds 真實物理 SA 退火最佳化
                </button>
            </div>

            <div style="display: flex; flex-direction: column;">
                <div class="terminal" id="bjt-term" style="height: 120px; margin-top: 0;">
                    [系統] BJT 牛頓-拉弗森求解器就緒。<br>
                    [目標] 針對 30 個製程變異種子，優化 Rref 與 RE。
                </div>
                <div class="table-wrapper" style="flex-grow: 1;">
                    <table>
                        <thead>
                            <tr><th>Seed</th><th>Rref (kΩ)</th><th>RE (Ω)</th><th>Gain (dB)</th><th>CMRR (dB)</th></tr>
                        </thead>
                        <tbody id="bjt-tbody">
                            <tr><td colspan="5" style="text-align: center; color: var(--text-muted); padding: 40px 0;">尚未執行測試</td></tr>
                        </tbody>
                    </table>
                </div>
            </div>
        </div>
        
        <div style="margin-top: 30px; border-top: 1px solid var(--border-color); padding-top: 20px;">
            <h3 style="font-size: 16px; color: var(--text-secondary); margin-bottom: 15px;">📊 30 Seeds 最佳化效能分佈 (線性圖表)</h3>
            <div class="canvas-box" style="height: 250px; padding: 15px; box-sizing: border-box;">
                <canvas id="bjt-line-chart"></canvas>
            </div>
        </div>
    </div>

    <div class="card">
        <h2 style="color: var(--accent-blue);">
            Part 2: 5G n78 TSMC 28nm Differential PA (全獨立電感控制)
        </h2>
        
        <div class="grid-2">
            <div>
                <h3 style="font-size: 14px; color: var(--text-secondary); margin-bottom: 10px;">3D Die Synced (即時連動渲染)</h3>
                <div class="canvas-box" id="pa-3d-canvas" style="height: 400px;"></div>
                
                <div class="control-panel" style="margin-top: 15px; padding: 15px;">
                    <div class="control-row" style="margin-bottom: 10px;">
                        <div class="control-label"><span>Stage 1 (W1) - 輸入級寬度</span><span class="val-badge" id="v-w1">100 μm</span></div>
                        <input type="range" id="sl-w1" min="20" max="400" value="100" oninput="updatePADie()">
                    </div>
                    <div class="control-row" style="margin-bottom: 0;">
                        <div class="control-label"><span>Stage 2 (W2) - 功率級寬度</span><span class="val-badge" id="v-w2">300 μm</span></div>
                        <input type="range" id="sl-w2" min="100" max="800" value="300" oninput="updatePADie()">
                    </div>
                </div>
            </div>
            
            <div style="display: flex; flex-direction: column;">
                <h3 style="font-size: 14px; color: var(--text-secondary); margin-bottom: 10px;">Inductors Setup (失配將導致效能下降)</h3>
                
                <div class="control-panel" style="flex-grow: 1;">
                    <div class="ind-grid" style="border-top: none; padding-top: 0; margin-top: 0;">
                        <div>
                            <div class="control-label"><span>Lin_p (正半波)</span><span class="val-badge badge-in" id="v-lin-p">1.2 nH</span></div>
                            <input type="range" id="sl-lin-p" min="0.3" max="3.0" step="0.1" value="1.2" oninput="updatePADie()">
                        </div>
                        <div>
                            <div class="control-label"><span>Lin_n (負半波)</span><span class="val-badge badge-in" id="v-lin-n">1.2 nH</span></div>
                            <input type="range" id="sl-lin-n" min="0.3" max="3.0" step="0.1" value="1.2" oninput="updatePADie()">
                        </div>
                    </div>
                    
                    <div class="ind-grid">
                        <div>
                            <div class="control-label"><span>Linter_p</span><span class="val-badge badge-int" id="v-lint-p">1.5 nH</span></div>
                            <input type="range" id="sl-lint-p" min="0.3" max="3.0" step="0.1" value="1.5" oninput="updatePADie()">
                        </div>
                        <div>
                            <div class="control-label"><span>Linter_n</span><span class="val-badge badge-int" id="v-lint-n">1.5 nH</span></div>
                            <input type="range" id="sl-lint-n" min="0.3" max="3.0" step="0.1" value="1.5" oninput="updatePADie()">
                        </div>
                    </div>

                    <div class="ind-grid">
                        <div>
                            <div class="control-label"><span>Lout_p</span><span class="val-badge badge-out" id="v-lout-p">0.8 nH</span></div>
                            <input type="range" id="sl-lout-p" min="0.3" max="3.0" step="0.1" value="0.8" oninput="updatePADie()">
                        </div>
                        <div>
                            <div class="control-label"><span>Lout_n</span><span class="val-badge badge-out" id="v-lout-n">0.8 nH</span></div>
                            <input type="range" id="sl-lout-n" min="0.3" max="3.0" step="0.1" value="0.8" oninput="updatePADie()">
                        </div>
                    </div>
                    
                    <div style="font-size: 11px; color: var(--accent-orange); margin-top: 15px; text-align: center;">
                        ⚠️ 警告：P 側與 N 側電感感值不一致 (Mismatch) 將導致差動訊號衰減與 S11 惡化。
                    </div>
                </div>
            </div>
        </div>

        <div style="margin-top: 25px; border-top: 1px solid var(--border-color); padding-top: 25px;">
            <div style="display: flex; gap: 10px; margin-bottom: 15px;">
                <button class="btn-run" onclick="runPABenchmark()" style="flex:1;">⚙️ 執行 8D 演算法跑分 (10 Seeds)</button>
                <button onclick="plotPAData()" style="flex:1;">📊 產生 Plotly 3D 空間圖</button>
            </div>
            
            <div class="grid-2">
                <div class="canvas-box" id="plotly-pa-canvas" style="background: transparent; border: none; height: 350px;"></div>
                <div class="terminal" id="pa-term" style="height: 350px; margin-top: 0;">
                    [系統] 差動 PA 8維物理引擎就緒。<br>
                    [限制] Mismatch 將引入嚴格的 Cost 懲罰。
                </div>
            </div>
        </div>

        <div id="pa-tables" style="margin-top: 25px;"></div>
    </div>
</div>

<script>
document.addEventListener('DOMContentLoaded', () => {

    // --- Math & Utility ---
    function mulberry32(a) {
        return function() {
            var t = a += 0x6D2B79F5;
            t = Math.imul(t ^ t >>> 15, t | 1);
            t ^= t + Math.imul(t ^ t >>> 7, t | 61);
            return ((t ^ t >>> 14) >>> 0) / 4294967296;
        }
    }

    function logMsg(termId, msg, type="info") {
        const d = new Date();
        const time = `[${d.getSeconds().toString().padStart(2,'0')}.${d.getMilliseconds().toString().padStart(3,'0')}]`;
        const term = document.getElementById(termId);
        let color = "#e5e7eb";
        if(type==="err") color = "var(--accent-red)";
        if(type==="warn") color = "var(--accent-orange)";
        if(type==="good") color = "var(--accent-green)";
        term.innerHTML += `<div><span class="term-time">${time}</span><span style="color:${color};">${msg}</span></div>`;
        term.scrollTop = term.scrollHeight;
    }

    // =======================================================================
    // PART 1: BJT Physics Engine & 30 Seeds Optimization
    // =======================================================================
    
    function solveWidlar(Rref_k, RE_ohm) {
        const VCC = 24.0, VBE_on = 0.7, VT = 0.0258; 
        const Iref = (VCC - VBE_on) / (Rref_k * 1000); 
        let Itail = Iref / 10; 
        for(let i=0; i<30; i++) {
            let f = VT * Math.log(Iref / Itail) - Itail * RE_ohm;
            let df_dItail = -VT / Itail - RE_ohm; 
            let dI = f / df_dItail;
            Itail = Itail - dI;
            if(Math.abs(dI) < 1e-10) break; 
        }
        return { Iref: Iref, Itail: Itail };
    }

    function evalBJTPhysics(seed, Rref_k, RE_ohm) {
        const rand = mulberry32(seed);
        const mismatch_is = 1 + (rand() - 0.5) * 0.05; 
        const va_var = 1 + (rand() - 0.5) * 0.10; 

        const curr = solveWidlar(Rref_k, RE_ohm);
        const Itail = curr.Itail * mismatch_is; 
        const Ic = Itail / 2; 

        const VT = 0.0258;
        const VA_NPN = 100 * va_var; 
        const VA_PNP = 50 * va_var;  
        
        const gm = Ic / VT; 
        const ro_npn = VA_NPN / Ic;
        const ro_pnp = VA_PNP / Ic;
        const Rout = (ro_npn * ro_pnp) / (ro_npn + ro_pnp);
        
        const Ad_linear = gm * Rout;
        const Gain_dB = 20 * Math.log10(Math.max(1e-3, Ad_linear));
        
        const ro_tail = VA_NPN / Itail;
        const gm_tail = Itail / VT;
        const R_tail_eff = ro_tail * (1 + gm_tail * RE_ohm);
        const CMRR_dB = 20 * Math.log10(Math.max(1e-3, gm * R_tail_eff));

        let cost = -Gain_dB*1.5 - CMRR_dB*1.0;
        if(Itail < 50e-6) cost += 1000; 
        if(Itail > 5e-3) cost += 1000;  
        if(Rref_k < 0.5 || RE_ohm < 10) cost += 5000; 

        return { Gain: Gain_dB, CMRR: CMRR_dB, Itail_mA: Itail * 1000, cost: cost };
    }
    
    let bjtLineChart = null;

    window.runBJT_30Seeds = async function() {
        logMsg('bjt-term', '啟動 30 Seeds SA 退火最佳化程序...', 'info');
        const tbody = document.getElementById('bjt-tbody');
        tbody.innerHTML = ''; 

        const seeds = Array.from({length: 30}, (_, i) => 5000 + i);
        const chartLabels = [];
        const chartDataGain = [];

        for(let i=0; i<seeds.length; i++) {
            const seed = seeds[i];
            let T = 1000; 
            const coolingRate = 0.90;
            let current = { Rref: 5.0, RE: 500 }; 
            let best = { params: {...current}, specs: evalBJTPhysics(seed, current.Rref, current.RE) };
            let currRes = best.specs;

            for(let iter=0; iter<100; iter++) {
                let next = {
                    Rref: Math.max(0.5, current.Rref + (Math.random()-0.5)*2 * (T/1000)),
                    RE: Math.max(10, current.RE + (Math.random()-0.5)*200 * (T/1000))
                };
                
                let nextRes = evalBJTPhysics(seed, next.Rref, next.RE);
                let dE = nextRes.cost - currRes.cost;

                if(dE < 0 || Math.exp(-dE / (T * 0.1)) > Math.random()) {
                    current = next;
                    currRes = nextRes;
                    if(currRes.cost < best.specs.cost) {
                        best = { params: {...current}, specs: currRes };
                    }
                }
                T *= coolingRate;
            }

            const s = best.specs;
            const p = best.params;
            
            let gainCls = s.Gain > 65 ? 'val-good' : (s.Gain < 55 ? 'val-bad' : '');
            let cmrrCls = s.CMRR > 130 ? 'val-good' : '';

            const row = `<tr>
                <td style="text-align:center;">${seed}</td>
                <td>${p.Rref.toFixed(2)}</td>
                <td>${p.RE.toFixed(1)}</td>
                <td class="${gainCls}">${s.Gain.toFixed(2)}</td>
                <td class="${cmrrCls}">${s.CMRR.toFixed(1)}</td>
            </tr>`;
            tbody.innerHTML += row;

            chartLabels.push(`S${seed}`);
            chartDataGain.push(s.Gain.toFixed(2));

            if(i % 5 === 0) {
                logMsg('bjt-term', `已處理 Seed [${seed}] -> 最佳 Gain: ${s.Gain.toFixed(1)}dB`);
                await new Promise(r => setTimeout(r, 10)); 
            }
        }
        logMsg('bjt-term', '✅ 30 Seeds BJT 物理最佳化完成！準備繪製折線圖。', 'good');
        renderBJTLineChart(chartLabels, chartDataGain);
    }

    function renderBJTLineChart(labels, dataGain) {
        const ctx = document.getElementById('bjt-line-chart').getContext('2d');
        if (bjtLineChart) bjtLineChart.destroy();

        Chart.defaults.color = '#9ca3af';
        Chart.defaults.font.family = '"SF Mono", monospace';

        bjtLineChart = new Chart(ctx, {
            type: 'line',
            data: {
                labels: labels,
                datasets: [{
                    label: '最佳化後 Gain (dB)',
                    data: dataGain,
                    borderColor: '#ec4899', 
                    backgroundColor: 'rgba(236, 72, 153, 0.1)',
                    borderWidth: 2,
                    pointBackgroundColor: '#ffffff',
                    pointBorderColor: '#ec4899',
                    pointRadius: 4,
                    pointHoverRadius: 6,
                    fill: true,
                    tension: 0.3 
                }]
            },
            options: {
                responsive: true,
                maintainAspectRatio: false,
                scales: {
                    x: { grid: { color: '#2d2d3a' }, ticks: { maxRotation: 45, minRotation: 45 } },
                    y: { grid: { color: '#2d2d3a' }, title: { display: true, text: 'Voltage Gain (dB)', color: '#9ca3af' } }
                },
                plugins: {
                    legend: { labels: { color: '#ffffff' } },
                    tooltip: { backgroundColor: 'rgba(0, 0, 0, 0.8)', titleColor: '#ffffff', bodyColor: '#10b981', borderColor: '#3f3f46', borderWidth: 1 }
                }
            }
        });
    }

    // =======================================================================
    // PART 2: TSMC 28nm PA Driver Physics & Algorithms (8D Engine)
    // =======================================================================

    function evalPABenchmark(seed, p) {
        // p 包含 8 個維度: w1, w2, lin_p, lin_n, lint_p, lint_n, lout_p, lout_n
        const f = 3.5; 
        const w0 = 2 * Math.PI * f * 1e9;
        const rand = mulberry32(seed);
        
        const vth_shift = (rand() - 0.5) * 0.05; 
        const l_var = 1 + (rand() - 0.5) * 0.08; 

        // 差動電感等效值 (取平均)
        const L_in_eff = ((p.lin_p + p.lin_n) / 2) * 1e-9 * l_var;
        const L_inter_eff = ((p.lint_p + p.lint_n) / 2) * 1e-9 * l_var;
        const L_out_eff = ((p.lout_p + p.lout_n) / 2) * 1e-9 * l_var;

        // 計算失配率 Mismatch Ratio
        const mis_in = Math.abs(p.lin_p - p.lin_n) / ((p.lin_p + p.lin_n)/2 || 1);
        const mis_int = Math.abs(p.lint_p - p.lint_n) / ((p.lint_p + p.lint_n)/2 || 1);
        const mis_out = Math.abs(p.lout_p - p.lout_n) / ((p.lout_p + p.lout_n)/2 || 1);
        
        // 失配導致的信號衰減係數 (0 ~ 1)
        const mismatch_penalty = Math.max(0.1, 1 - (mis_in + mis_int + mis_out) * 1.5);

        const gm1 = p.w1 * 1e-3 * 0.9 * (1 - vth_shift); 
        const gm2 = p.w2 * 1e-3 * 0.9 * (1 - vth_shift);
        const Q = 14; 

        const R_in = Q * w0 * L_in_eff;
        const R_inter = Q * w0 * L_inter_eff;
        const R_out = Q * w0 * L_out_eff;

        const Av1 = gm1 * R_inter;
        const Av2 = gm2 * R_out;
        
        // 增益被失配嚴重影響
        const Gain_total_linear = Av1 * Av2 * mismatch_penalty;
        let Gain_dB = 20 * Math.log10(Math.max(1e-3, Gain_total_linear));

        const Imax_half = p.w2 * 1.5e-3; 
        const Vdd = 1.0; 
        
        const Pout_half_W = 0.5 * Math.min(Imax_half, Vdd / R_out) * Vdd;
        const Pout_total_mW = Pout_half_W * 2 * 1000 * mismatch_penalty; 
        let Pout_dBm = 10 * Math.log10(Math.max(1e-3, Pout_total_mW));

        const Pdc_total_mW = (p.w1 + p.w2) * 2 * 0.6 * Vdd; 
        let PAE = ((Pout_total_mW - Pout_total_mW/Math.pow(10, Gain_dB/10)) / Pdc_total_mW) * 100;

        const Z_source = 50;
        let gamma = Math.abs((R_in - Z_source)/(R_in + Z_source));
        gamma += mis_in * 0.5; // 失配會嚴重惡化 S11
        const S11 = 20 * Math.log10(Math.max(1e-4, Math.min(0.99, gamma)));

        // Cost
        let cost = -Gain_dB*1.5 - Pout_dBm*2.5 - PAE*1.2 + S11*2.0;
        if (Gain_dB > 35) cost += 1000; 
        if (PAE > 70) cost += 1000;
        cost += (mis_in + mis_int + mis_out) * 500; // 強制演算法收斂至對稱

        return { Gain: Gain_dB, Pout: Pout_dBm, PAE: PAE, OP1dB: Pout_dBm - 1.5, S11: S11, cost: cost };
    }

    // 取得當前 UI 的 8D 狀態
    function getUIParams() {
        return {
            w1: parseFloat(document.getElementById('sl-w1').value),
            w2: parseFloat(document.getElementById('sl-w2').value),
            lin_p: parseFloat(document.getElementById('sl-lin-p').value),
            lin_n: parseFloat(document.getElementById('sl-lin-n').value),
            lint_p: parseFloat(document.getElementById('sl-lint-p').value),
            lint_n: parseFloat(document.getElementById('sl-lint-n').value),
            lout_p: parseFloat(document.getElementById('sl-lout-p').value),
            lout_n: parseFloat(document.getElementById('sl-lout-n').value)
        };
    }

    const algorithms = [
        {
            name: 'GD (Gradient Descent 8D)',
            func: (seed) => {
                let p = getUIParams(); // 以目前 UI 狀態為起點
                const lr = { w: 1.5, l: 0.02 }, delta = 0.05;
                for(let i=0; i<35; i++) {
                    let base = evalPABenchmark(seed, p).cost;
                    let grad = {};
                    for(let k in p) {
                        let pt = {...p}; pt[k] += delta;
                        grad[k] = (evalPABenchmark(seed, pt).cost - base)/delta;
                    }
                    p.w1 = Math.max(20, Math.min(400, p.w1 - lr.w*grad.w1));
                    p.w2 = Math.max(100, Math.min(1000, p.w2 - lr.w*grad.w2));
                    p.lin_p = Math.max(0.3, Math.min(3.0, p.lin_p - lr.l*grad.lin_p));
                    p.lin_n = Math.max(0.3, Math.min(3.0, p.lin_n - lr.l*grad.lin_n));
                    p.lint_p = Math.max(0.3, Math.min(3.0, p.lint_p - lr.l*grad.lint_p));
                    p.lint_n = Math.max(0.3, Math.min(3.0, p.lint_n - lr.l*grad.lint_n));
                    p.lout_p = Math.max(0.3, Math.min(3.0, p.lout_p - lr.l*grad.lout_p));
                    p.lout_n = Math.max(0.3, Math.min(3.0, p.lout_n - lr.l*grad.lout_n));
                }
                return { params: p, specs: evalPABenchmark(seed, p) };
            }
        },
        {
            name: 'NM (Nelder-Mead 8D)',
            func: (seed) => {
                let p = getUIParams();
                let bestCost = evalPABenchmark(seed, p).cost;
                const rand = mulberry32(seed);
                let step = 0.4;
                for(let i=0; i<45; i++) {
                    let pt = {
                        w1: Math.max(20, Math.min(400, p.w1*(1+(rand()-0.5)*step))),
                        w2: Math.max(100, Math.min(1000, p.w2*(1+(rand()-0.5)*step))),
                        lin_p: Math.max(0.3, Math.min(3.0, p.lin_p*(1+(rand()-0.5)*step))),
                        lin_n: Math.max(0.3, Math.min(3.0, p.lin_n*(1+(rand()-0.5)*step))),
                        lint_p: Math.max(0.3, Math.min(3.0, p.lint_p*(1+(rand()-0.5)*step))),
                        lint_n: Math.max(0.3, Math.min(3.0, p.lint_n*(1+(rand()-0.5)*step))),
                        lout_p: Math.max(0.3, Math.min(3.0, p.lout_p*(1+(rand()-0.5)*step))),
                        lout_n: Math.max(0.3, Math.min(3.0, p.lout_n*(1+(rand()-0.5)*step)))
                    };
                    let cost = evalPABenchmark(seed, pt).cost;
                    if(cost < bestCost) { bestCost = cost; p = pt; step *= 1.1; }
                    else { step *= 0.8; }
                }
                return { params: p, specs: evalPABenchmark(seed, p) };
            }
        },
        {
            name: 'A* (Symmetric Heuristic Search)',
            func: (seed) => {
                let best = { specs: { cost: Infinity } };
                // A* 在 8D 空間會爆炸，所以工程師啟發式搜索通常假設電感對稱
                for(let w1 of [80, 160]) {
                    for(let w2 of [300, 600]) {
                        for(let l of [0.8, 1.4, 2.0]) {
                            let p = { w1: w1, w2: w2, lin_p: l, lin_n: l, lint_p: l, lint_n: l, lout_p: l, lout_n: l };
                            let s = evalPABenchmark(seed, p);
                            if(s.cost < best.specs.cost) best = { params: p, specs: s };
                        }
                    }
                }
                return best;
            }
        },
        {
            name: 'Cascade 1 (User: A* -> Tune)',
            func: (seed) => {
                let p = algorithms[2].func(seed).params; 
                for(let i=0; i<12; i++) {
                    let pt = {...p, lout_p: p.lout_p*0.96, lout_n: p.lout_n*0.96, w2: p.w2*1.04 }; 
                    pt.w2 = Math.min(1000, pt.w2); pt.lout_p = Math.max(0.3, pt.lout_p); pt.lout_n = Math.max(0.3, pt.lout_n);
                    if(evalPABenchmark(seed, pt).cost < evalPABenchmark(seed, p).cost) p = pt;
                }
                return { params: p, specs: evalPABenchmark(seed, p) };
            }
        },
        {
            name: 'Cascade 2 (AI: NM -> GD Tune)',
            func: (seed) => {
                let p = algorithms[1].func(seed).params; 
                const delta = 0.05;
                for(let i=0; i<15; i++) { 
                    let base = evalPABenchmark(seed, p).cost;
                    let grad = (evalPABenchmark(seed, {...p, w2: p.w2+delta}).cost - base)/delta;
                    p.w2 = Math.max(100, Math.min(1000, p.w2 - 1.0 * grad));
                }
                return { params: p, specs: evalPABenchmark(seed, p) };
            }
        }
    ];

    let paResultsData = [];

    window.runPABenchmark = async function() {
        logMsg('pa-term', '啟動 Differential 8D PA 跑分 (5 演算法 x 10 Seeds)...');
        document.getElementById('plotly-pa-canvas').innerHTML = '<div class="terminal" id="pa-term" style="height: 100%; margin-top:0;"></div>'; 
        
        const tableBox = document.getElementById('pa-tables');
        tableBox.innerHTML = '';
        paResultsData = [];

        const seeds = Array.from({length: 10}, (_, i) => 8800 + i);

        for(let m=0; m<algorithms.length; m++) {
            let html = `
                <div class="table-wrapper" style="margin-bottom: 25px;">
                    <div style="padding: 10px 15px; background: #1c1c22; color: var(--accent-blue); font-weight: bold; border-bottom: 1px solid var(--border-color);">
                        [Method ${m+1}] ${algorithms[m].name}
                    </div>
                    <table>
                        <thead>
                            <tr>
                                <th>Seed</th>
                                <th>Gain (dB)</th>
                                <th>Pout (dBm)</th>
                                <th>PAE (%)</th>
                                <th>S11 (dB)</th>
                            </tr>
                        </thead>
                        <tbody>
            `;
            let resList = [];
            for(let s=0; s<seeds.length; s++) {
                if(s%2===0) await new Promise(r=>setTimeout(r, 2)); 
                
                let res = algorithms[m].func(seeds[s]);
                resList.push(res);
                
                let clsGain = res.specs.Gain > 20 ? 'val-good' : '';
                let clsPout = res.specs.Pout > 18 ? 'val-good' : '';
                let clsPAE = res.specs.PAE > 40 ? 'val-good' : '';
                let clsS11 = res.specs.S11 < -15 ? 'val-good' : (res.specs.S11 > -10 ? 'val-bad' : '');
                
                html += `<tr>
                    <td style="text-align:center;">${seeds[s]}</td>
                    <td class="${clsGain}">${res.specs.Gain.toFixed(2)}</td>
                    <td class="${clsPout}">${res.specs.Pout.toFixed(2)}</td>
                    <td class="${clsPAE}">${res.specs.PAE.toFixed(1)}</td>
                    <td class="${clsS11}">${res.specs.S11.toFixed(2)}</td>
                </tr>`;
            }
            html += `</tbody></table></div>`;
            tableBox.innerHTML += html;
            paResultsData.push({ name: algorithms[m].name, data: resList });
            logMsg('pa-term', `✔ ${algorithms[m].name} 執行完成。`, 'good');
        }
        logMsg('pa-term', '✅ 所有測試完成！請點擊右上方按鈕繪製 3D 空間圖。', 'good');
    }

    window.plotPAData = function() {
        if(paResultsData.length === 0) return alert('請先點擊「執行跑分」產生資料！');
        
        const colors = ['#3b82f6', '#10b981', '#f59e0b', '#ef4444', '#8b5cf6'];
        const traces = paResultsData.map((d, i) => ({
            x: d.data.map(r => r.specs.PAE),
            y: d.data.map(r => r.specs.Gain),
            z: d.data.map(r => r.specs.Pout),
            mode: 'markers', type: 'scatter3d', name: d.name,
            marker: { size: 6, color: colors[i], opacity: 0.9, line: {color: '#ffffff', width: 0.5} }
        }));

        const layout = {
            paper_bgcolor: 'transparent', plot_bgcolor: 'transparent', 
            margin: {l:0, r:0, b:0, t:0},
            font: { color: '#ffffff', family: '"SF Mono", monospace' },
            scene: {
                xaxis: { title: 'PAE (%)', backgroundcolor: '#0d0d12', gridcolor: '#2d2d3a' },
                yaxis: { title: 'Gain (dB)', backgroundcolor: '#0d0d12', gridcolor: '#2d2d3a' },
                zaxis: { title: 'Pout (dBm)', backgroundcolor: '#0d0d12', gridcolor: '#2d2d3a' },
                camera: { eye: {x: 1.6, y: 1.6, z: 0.6} }
            },
            legend: { x:0, y:1, bgcolor: 'rgba(0,0,0,0.6)', bordercolor: '#3f3f46', borderwidth: 1 }
        };

        Plotly.newPlot('plotly-pa-canvas', traces, layout);
    }

    // =======================================================================
    // PART 2: Three.js 3D 6-Inductor Differential Layout (8D Control)
    // =======================================================================
    let scene, camera, renderer, controls;
    let meshesPA = {};

    function init3D() {
        const container = document.getElementById('pa-3d-canvas');
        scene = new THREE.Scene();
        scene.background = new THREE.Color(0x0a0a0f); 

        camera = new THREE.PerspectiveCamera(40, container.clientWidth/container.clientHeight, 0.1, 1000);
        camera.position.set(0, 55, 45);

        renderer = new THREE.WebGLRenderer({ antialias: true });
        renderer.setSize(container.clientWidth, container.clientHeight);
        renderer.setPixelRatio(window.devicePixelRatio);
        container.appendChild(renderer.domElement);

        controls = new THREE.OrbitControls(camera, renderer.domElement);
        controls.autoRotate = true; 
        controls.autoRotateSpeed = 0.5; 
        controls.enableDamping = true;

        scene.add(new THREE.AmbientLight(0x555566, 2.0));
        const hemiLight = new THREE.HemisphereLight(0xffffff, 0x444444, 1.0);
        hemiLight.position.set(0, 50, 0);
        scene.add(hemiLight);
        const dirLight = new THREE.DirectionalLight(0xffffff, 2.5);
        dirLight.position.set(20, 50, -20);
        scene.add(dirLight);

        const subGeo = new THREE.BoxGeometry(40, 1, 30);
        const subMat = new THREE.MeshStandardMaterial({ color: 0x181820, roughness: 0.8, metalness: 0.2 });
        const sub = new THREE.Mesh(subGeo, subMat);
        sub.position.y = -1;
        scene.add(sub);

        function createSpiral(turns, radius, colorHex) {
            const pts = [];
            let r = radius;
            for(let i=0; i<=turns*8; i++) {
                const a = (Math.PI*2/8)*i;
                pts.push(new THREE.Vector3(Math.cos(a)*r, 0, Math.sin(a)*r));
                r += 0.12; 
            }
            const curve = new THREE.CatmullRomCurve3(pts, false, 'chordal', 0);
            const geo = new THREE.TubeGeometry(curve, turns*32, 0.35, 6, false);
            const mat = new THREE.MeshStandardMaterial({ color: colorHex, metalness: 0.8, roughness: 0.3 });
            return new THREE.Mesh(geo, mat);
        }

        // 1. Input Matching (L_in_p, L_in_n)
        meshesPA.lin_p = createSpiral(3, 1.5, 0x3b82f6); meshesPA.lin_p.position.set(12, 1, 7); scene.add(meshesPA.lin_p);
        meshesPA.lin_n = createSpiral(3, 1.5, 0x3b82f6); meshesPA.lin_n.position.set(12, 1, -7); scene.add(meshesPA.lin_n);
        
        // 2. Interstage Matching (L_inter_p, L_inter_n)
        meshesPA.lint_p = createSpiral(3.5, 2.0, 0x10b981); meshesPA.lint_p.position.set(0, 1, 8); scene.add(meshesPA.lint_p);
        meshesPA.lint_n = createSpiral(3.5, 2.0, 0x10b981); meshesPA.lint_n.position.set(0, 1, -8); scene.add(meshesPA.lint_n);

        // 3. Output Matching (L_out_p, L_out_n)
        meshesPA.lout_p = createSpiral(4, 2.5, 0xef4444); meshesPA.lout_p.position.set(-12, 1, 8); scene.add(meshesPA.lout_p);
        meshesPA.lout_n = createSpiral(4, 2.5, 0xef4444); meshesPA.lout_n.position.set(-12, 1, -8); scene.add(meshesPA.lout_n);

        // Transistor Arrays (Cascode)
        const trMat = new THREE.MeshStandardMaterial({ color: 0xffd700, emissive: 0xa67c00, emissiveIntensity: 0.5 });
        meshesPA.w1_p = new THREE.Mesh(new THREE.BoxGeometry(4, 0.5, 2.5), trMat); meshesPA.w1_p.position.set(6, 0.5, 4); scene.add(meshesPA.w1_p);
        meshesPA.w1_n = new THREE.Mesh(new THREE.BoxGeometry(4, 0.5, 2.5), trMat); meshesPA.w1_n.position.set(6, 0.5, -4); scene.add(meshesPA.w1_n);
        
        meshesPA.w2_p = new THREE.Mesh(new THREE.BoxGeometry(7, 0.5, 4), trMat); meshesPA.w2_p.position.set(-6, 0.5, 4); scene.add(meshesPA.w2_p);
        meshesPA.w2_n = new THREE.Mesh(new THREE.BoxGeometry(7, 0.5, 4), trMat); meshesPA.w2_n.position.set(-6, 0.5, -4); scene.add(meshesPA.w2_n);

        // Routing
        const metMat = new THREE.MeshStandardMaterial({ color: 0xaaaaaa, metalness: 1 });
        const route1 = new THREE.Mesh(new THREE.BoxGeometry(24, 0.2, 0.5), metMat); route1.position.set(0, 0.5, 4); scene.add(route1);
        const route2 = new THREE.Mesh(new THREE.BoxGeometry(24, 0.2, 0.5), metMat); route2.position.set(0, 0.5, -4); scene.add(route2);

        animate3D();
    }

    function animate3D() {
        requestAnimationFrame(animate3D);
        if(controls) controls.update();
        if(renderer && scene && camera) renderer.render(scene, camera);
    }

    // 更新 3D Die 的幾何比例 (依據 UI 控制項)
    window.updatePADie = function() {
        const p = getUIParams();
        
        document.getElementById('v-w1').innerText = p.w1 + " μm";
        document.getElementById('v-w2').innerText = p.w2 + " μm";
        document.getElementById('v-lin-p').innerText = p.lin_p.toFixed(1) + " nH";
        document.getElementById('v-lin-n').innerText = p.lin_n.toFixed(1) + " nH";
        document.getElementById('v-lint-p').innerText = p.lint_p.toFixed(1) + " nH";
        document.getElementById('v-lint-n').innerText = p.lint_n.toFixed(1) + " nH";
        document.getElementById('v-lout-p').innerText = p.lout_p.toFixed(1) + " nH";
        document.getElementById('v-lout-n').innerText = p.lout_n.toFixed(1) + " nH";

        if(meshesPA.w1_p) meshesPA.w1_p.scale.set(p.w1/100, 1, 1);
        if(meshesPA.w1_n) meshesPA.w1_n.scale.set(p.w1/100, 1, 1);
        if(meshesPA.w2_p) meshesPA.w2_p.scale.set(p.w2/300, 1, 1);
        if(meshesPA.w2_n) meshesPA.w2_n.scale.set(p.w2/300, 1, 1);

        if(meshesPA.lin_p) meshesPA.lin_p.scale.set(Math.sqrt(p.lin_p/1.2), 1, Math.sqrt(p.lin_p/1.2));
        if(meshesPA.lin_n) meshesPA.lin_n.scale.set(Math.sqrt(p.lin_n/1.2), 1, Math.sqrt(p.lin_n/1.2));
        if(meshesPA.lint_p) meshesPA.lint_p.scale.set(Math.sqrt(p.lint_p/1.5), 1, Math.sqrt(p.lint_p/1.5));
        if(meshesPA.lint_n) meshesPA.lint_n.scale.set(Math.sqrt(p.lint_n/1.5), 1, Math.sqrt(p.lint_n/1.5));
        if(meshesPA.lout_p) meshesPA.lout_p.scale.set(Math.sqrt(p.lout_p/0.8), 1, Math.sqrt(p.lout_p/0.8));
        if(meshesPA.lout_n) meshesPA.lout_n.scale.set(Math.sqrt(p.lout_n/0.8), 1, Math.sqrt(p.lout_n/0.8));
    }

    init3D();
    updatePADie();

    window.addEventListener('resize', () => {
        if(camera && renderer) {
            const container = document.getElementById('pa-3d-canvas');
            camera.aspect = container.clientWidth/container.clientHeight;
            camera.updateProjectionMatrix();
            renderer.setSize(container.clientWidth, container.clientHeight);
        }
        const plotlyBox = document.getElementById('plotly-pa-canvas');
        if(plotlyBox && plotlyBox.data) {
            Plotly.Plots.resize(plotlyBox);
        }
    });
});
</script>
</body>
</html>
