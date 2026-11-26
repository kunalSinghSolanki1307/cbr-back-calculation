<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CBR Back-Calculation Program — IS 2720 (Part 16)</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Inter & JetBrains Mono -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500;600;700&display=swap" rel="stylesheet">
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        mono: ['JetBrains Mono', 'monospace'],
                    }
                }
            }
        }
    </script>
    <style>
        ::-webkit-scrollbar {
            width: 6px;
            height: 6px;
        }
        ::-webkit-scrollbar-track {
            background: #f1f5f9;
        }
        ::-webkit-scrollbar-thumb {
            background: #cbd5e1;
            border-radius: 9999px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #94a3b8;
        }
        @media print {
            .no-print {
                display: none !important;
            }
            body {
                background: #ffffff !important;
                color: #0f172a !important;
            }
            .print-shadow-none {
                box-shadow: none !important;
                border: 1px solid #cbd5e1 !important;
            }
            .print-break-inside-avoid {
                break-inside: avoid;
            }
        }
    </style>
</head>
<body class="bg-slate-50 text-slate-800 font-sans antialiased min-h-screen flex flex-col">

    <!-- Toast Notification Container -->
    <div id="toast-container" class="fixed bottom-4 right-4 z-50 flex flex-col gap-2 pointer-events-none"></div>

    <!-- Header -->
    <header class="bg-slate-900 text-white border-b border-slate-800 sticky top-0 z-30 shadow-sm">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-3.5 flex flex-wrap items-center justify-between gap-3">
            <div class="flex items-center gap-3">
                <div class="w-10 h-10 rounded-xl bg-indigo-600 flex items-center justify-center shadow-inner shrink-0">
                    <svg class="w-6 h-6 text-white" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M12 3v12m0 0l-3.5-3.5M12 15l3.5-3.5M5 19h14M7 15h10v4H7z"/>
                    </svg>
                </div>
                <div>
                    <div class="flex items-center gap-2 flex-wrap">
                        <h1 class="text-base sm:text-lg font-bold tracking-tight text-white">CBR Back-Calculation Program</h1>
                        <span class="px-2 py-0.5 text-[11px] font-semibold uppercase tracking-wider bg-indigo-500/20 text-indigo-300 border border-indigo-500/30 rounded-full">
                            IS:2720 (Part 16)
                        </span>
                    </div>
                    <p class="text-xs text-slate-400">Deformation Dial Gauge vs. Proving Ring Reading Generator</p>
                </div>
            </div>

            <!-- Action Buttons -->
            <div class="flex items-center gap-2 no-print">
                <button id="btn-regenerate" type="button" class="px-3 py-2 text-xs sm:text-sm font-medium rounded-lg bg-slate-800 hover:bg-slate-700 text-slate-200 border border-slate-700 transition flex items-center gap-1.5" title="Generate a fresh realistic reading variation">
                    <svg class="w-4 h-4 text-indigo-400" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15"/>
                    </svg>
                    <span>New Curve</span>
                </button>
                <button id="btn-copy" type="button" class="px-3 py-2 text-xs sm:text-sm font-medium rounded-lg bg-emerald-600 hover:bg-emerald-500 text-white shadow-sm transition flex items-center gap-1.5">
                    <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M8 5H6a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2v-1M8 5a2 2 0 002 2h2a2 2 0 002-2M8 5a2 2 0 012-2h2a2 2 0 012 2m0 0h2a2 2 0 012 2v3m2 4H10m0 0l3-3m-3 3l3 3"/>
                    </svg>
                    <span class="hidden sm:inline">Copy for Excel</span>
                    <span class="sm:hidden">Copy</span>
                </button>
                <button id="btn-csv" type="button" class="px-3 py-2 text-xs sm:text-sm font-medium rounded-lg bg-indigo-600 hover:bg-indigo-500 text-white shadow-sm transition flex items-center gap-1.5">
                    <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-4l-4 4m0 0l-4-4m4 4V4"/>
                    </svg>
                    <span class="hidden sm:inline">Export CSV</span>
                    <span class="sm:hidden">CSV</span>
                </button>
                <button id="btn-print" type="button" class="p-2 text-slate-300 hover:text-white bg-slate-800 hover:bg-slate-700 border border-slate-700 rounded-lg transition" title="Print Report">
                    <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M17 17h2a2 2 0 002-2v-4a2 2 0 00-2-2H5a2 2 0 00-2 2v4a2 2 0 002 2h2m2 4h6a2 2 0 002-2v-4a2 2 0 00-2-2H9a2 2 0 00-2 2v4a2 2 0 002 2zm8-12V5a2 2 0 00-2-2H9a2 2 0 00-2 2v4h10z"/>
                    </svg>
                </button>
            </div>
        </div>
    </header>

    <!-- Main Content -->
    <main class="flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-6 space-y-6">

        <!-- Top Grid: Inputs + KPI Cards & Graph -->
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">

            <!-- Left Control Panel -->
            <section class="lg:col-span-5 bg-white rounded-2xl border border-slate-200/90 shadow-sm p-5 space-y-5 print-shadow-none">
                <div class="flex items-center justify-between border-b border-slate-100 pb-3">
                    <div>
                        <h2 class="text-sm font-bold text-slate-900 uppercase tracking-wider">1. Back-Calculation Inputs</h2>
                        <p class="text-xs text-slate-500 mt-0.5">Enter target CBR % &amp; proving ring calibration factor</p>
                    </div>
                    <span class="px-2.5 py-1 text-xs font-mono font-semibold bg-indigo-50 text-indigo-700 rounded-lg border border-indigo-100">
                        Std: 1370 / 2055 kg
                    </span>
                </div>

                <!-- Target CBR & Proving Ring Factor -->
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                    <div>
                        <label for="input-target-cbr" class="block text-xs font-semibold text-slate-700 mb-1.5">
                            Target CBR at 2.5 mm (%)
                        </label>
                        <div class="relative">
                            <input type="number" id="input-target-cbr" value="8.50" step="0.1" min="0.5" max="150"
                                class="w-full font-mono text-base font-bold text-indigo-700 bg-indigo-50/50 border border-indigo-200 rounded-xl px-3.5 py-2.5 pr-9 focus:outline-none focus:ring-2 focus:ring-indigo-500 focus:bg-white transition">
                            <span class="absolute right-3 top-1/2 -translate-y-1/2 text-xs font-bold text-indigo-500">%</span>
                        </div>
                        <p class="text-[11px] text-slate-500 mt-1">Governing 2.5 mm penetration value</p>
                    </div>

                    <div>
                        <label for="input-prf" class="block text-xs font-semibold text-slate-700 mb-1.5">
                            Proving Ring Factor
                        </label>
                        <div class="relative flex">
                            <input type="number" id="input-prf" value="2.50" step="0.01" min="0.001" max="1000"
                                class="w-full font-mono text-base font-bold text-slate-900 bg-slate-50 border border-slate-300 rounded-l-xl px-3.5 py-2.5 focus:outline-none focus:ring-2 focus:ring-indigo-500 focus:bg-white transition">
                            <select id="select-prf-unit" aria-label="Proving Ring Factor Unit"
                                class="font-mono text-xs font-semibold bg-slate-100 text-slate-700 border border-l-0 border-slate-300 rounded-r-xl px-2.5 focus:outline-none focus:ring-2 focus:ring-indigo-500">
                                <option value="kg" selected>kg/div</option>
                                <option value="N">N/div</option>
                                <option value="kN">kN/div</option>
                            </select>
                        </div>
                        <p id="prf-equiv-note" class="text-[11px] text-slate-500 mt-1">= 2.500 kg per division</p>
                    </div>
                </div>

                <!-- 5.0 mm Ratio Slider -->
                <div class="bg-slate-50 rounded-xl p-3.5 border border-slate-200/80 space-y-2">
                    <div class="flex items-center justify-between">
                        <label for="input-ratio-5mm" class="text-xs font-semibold text-slate-700">
                            5.0 mm CBR Drop Ratio (<span class="font-mono text-indigo-600">CBR₅.₀ / CBR₂.₅</span>)
                        </label>
                        <span id="ratio-display" class="font-mono text-xs font-bold px-2 py-0.5 rounded bg-emerald-100 text-emerald-800">
                            92% (CBR₅.₀ &lt; CBR₂.₅)
                        </span>
                    </div>
                    <input type="range" id="input-ratio-5mm" min="0.78" max="0.97" step="0.01" value="0.92"
                        class="w-full accent-indigo-600 cursor-pointer h-1.5 bg-slate-200 rounded-lg">
                    <div class="flex justify-between text-[11px] text-slate-500">
                        <span>0.78 (Steeper drop)</span>
                        <span>0.92 (Typical soil)</span>
                        <span>0.97 (Close)</span>
                    </div>
                </div>

                <!-- Deformation Interval -->
                <div class="pt-1">
                    <label for="select-step-mode" class="block text-xs font-semibold text-slate-700 mb-1.5">
                        Deformation Interval
                    </label>
                    <select id="select-step-mode"
                        class="w-full text-xs font-medium bg-white border border-slate-300 rounded-xl px-3 py-2.5 text-slate-800 focus:outline-none focus:ring-2 focus:ring-indigo-500">
                        <option value="0.5" selected>Every 0.5 mm (0.0 to 12.5 mm — 26 pts)</option>
                        <option value="IS">IS 2720 Std Steps (12 pts)</option>
                    </select>
                </div>

                <!-- Rounding & Curve Style Toggles -->
                <div class="flex flex-wrap items-center justify-between gap-3 pt-2 border-t border-slate-100 text-xs">
                    <label class="inline-flex items-center gap-2 cursor-pointer select-none">
                        <input type="checkbox" id="chk-round-div" checked class="w-4 h-4 rounded text-indigo-600 focus:ring-indigo-500 border-slate-300">
                        <span class="font-medium text-slate-700">Whole Proving Ring Divisions</span>
                    </label>

                    <label class="inline-flex items-center gap-2 cursor-pointer select-none">
                        <input type="checkbox" id="chk-natural-jitter" checked class="w-4 h-4 rounded text-indigo-600 focus:ring-indigo-500 border-slate-300">
                        <span class="font-medium text-slate-700">Realistic Lab Variation</span>
                    </label>
                </div>
            </section>

            <!-- Right Panel: KPI Cards & Load-Penetration Graph -->
            <div class="lg:col-span-7 flex flex-col gap-5">

                <!-- 4 KPI Summary Cards -->
                <div class="grid grid-cols-2 sm:grid-cols-4 gap-3.5">
                    <!-- 2.5 mm CBR -->
                    <div class="bg-white rounded-2xl border-2 border-indigo-500/30 shadow-sm p-3.5 relative overflow-hidden print-shadow-none">
                        <div class="text-[11px] font-bold uppercase tracking-wider text-indigo-600">CBR at 2.5 mm</div>
                        <div id="kpi-cbr-25" class="text-2xl font-mono font-bold text-slate-900 mt-1">8.58%</div>
                        <div id="kpi-load-25" class="text-[11px] font-mono text-slate-500 mt-1">117.5 kg / 1370 kg</div>
                        <span class="mt-2 inline-flex items-center px-2 py-0.5 rounded text-[10px] font-semibold bg-indigo-50 text-indigo-700">
                            Governing Value
                        </span>
                    </div>

                    <!-- 5.0 mm CBR -->
                    <div class="bg-white rounded-2xl border border-slate-200 shadow-sm p-3.5 print-shadow-none">
                        <div class="text-[11px] font-bold uppercase tracking-wider text-slate-500">CBR at 5.0 mm</div>
                        <div id="kpi-cbr-50" class="text-2xl font-mono font-bold text-slate-800 mt-1">7.79%</div>
                        <div id="kpi-load-50" class="text-[11px] font-mono text-slate-500 mt-1">160.0 kg / 2055 kg</div>
                        <span id="kpi-status-badge" class="mt-2 inline-flex items-center px-2 py-0.5 rounded text-[10px] font-semibold bg-emerald-50 text-emerald-700">
                            CBR₂.₅ &gt; CBR₅.₀ ✓
                        </span>
                    </div>

                    <!-- Proving Ring at 2.5 mm -->
                    <div class="bg-white rounded-2xl border border-slate-200 shadow-sm p-3.5 print-shadow-none">
                        <div class="text-[11px] font-bold uppercase tracking-wider text-slate-500">PR @ 2.5 mm</div>
                        <div id="kpi-pr-25" class="text-2xl font-mono font-bold text-slate-800 mt-1">47 div</div>
                        <div id="kpi-dg-25" class="text-[11px] font-mono text-slate-500 mt-1">DG: 250 div (2.5 mm)</div>
                        <span class="mt-2 inline-flex items-center px-2 py-0.5 rounded text-[10px] font-medium bg-slate-100 text-slate-600">
                            Proving Ring Reading
                        </span>
                    </div>

                    <!-- Proving Ring at 5.0 mm -->
                    <div class="bg-white rounded-2xl border border-slate-200 shadow-sm p-3.5 print-shadow-none">
                        <div class="text-[11px] font-bold uppercase tracking-wider text-slate-500">PR @ 5.0 mm</div>
                        <div id="kpi-pr-50" class="text-2xl font-mono font-bold text-slate-800 mt-1">64 div</div>
                        <div id="kpi-dg-50" class="text-[11px] font-mono text-slate-500 mt-1">DG: 500 div (5.0 mm)</div>
                        <span class="mt-2 inline-flex items-center px-2 py-0.5 rounded text-[10px] font-medium bg-slate-100 text-slate-600">
                            Proving Ring Reading
                        </span>
                    </div>
                </div>

                <!-- Interactive Load-Penetration Curve Card -->
                <div class="bg-white rounded-2xl border border-slate-200/90 shadow-sm p-4 sm:p-5 flex-1 flex flex-col print-shadow-none print-break-inside-avoid">
                    <div class="flex flex-wrap items-center justify-between gap-2 mb-3">
                        <div>
                            <h3 class="text-sm font-bold text-slate-900">Load vs. Penetration Curve</h3>
                            <p class="text-xs text-slate-500">Concave-down IS 2720 profile (0.0 mm to 12.5 mm)</p>
                        </div>
                        <div class="flex items-center gap-4 text-xs">
                            <span class="inline-flex items-center gap-1.5 font-medium text-slate-600">
                                <span class="w-2.5 h-2.5 rounded-full bg-indigo-600"></span> Test Curve
                            </span>
                            <span class="inline-flex items-center gap-1.5 font-medium text-slate-600">
                                <span class="w-2.5 h-2.5 rounded-full bg-emerald-500"></span> 2.5 &amp; 5.0 mm Points
                            </span>
                        </div>
                    </div>

                    <!-- Responsive Canvas Wrapper -->
                    <div id="chart-wrapper" class="relative w-full h-64 select-none">
                        <canvas id="cbr-chart" class="w-full h-full block rounded-xl bg-slate-50/60 border border-slate-100"></canvas>
                        <div id="chart-tooltip" class="hidden pointer-events-none absolute z-20 bg-slate-900/95 text-white text-xs rounded-lg px-3 py-2 shadow-lg border border-slate-700 font-mono"></div>
                    </div>
                </div>
            </div>
        </div>

        <!-- Sample / Report Metadata Bar -->
        <section class="bg-white rounded-2xl border border-slate-200/90 shadow-sm p-4 sm:p-5 print-shadow-none print-break-inside-avoid">
            <div class="flex flex-wrap items-center justify-between gap-2 mb-3">
                <h2 class="text-xs font-bold text-slate-700 uppercase tracking-wider">2. Test &amp; Sample Metadata (Included in Print / CSV Export)</h2>
                <span class="text-[11px] text-slate-400">Standard Plunger Area = 19.635 cm² (Dia 50 mm)</span>
            </div>
            <div class="grid grid-cols-1 sm:grid-cols-3 gap-3.5 text-xs">
                <div>
                    <label for="meta-sample-id" class="block font-semibold text-slate-600 mb-1">Sample / Pit / Chainage ID</label>
                    <input type="text" id="meta-sample-id" value="BH-01 / Subgrade Sample"
                        class="w-full bg-slate-50 border border-slate-200 rounded-lg px-3 py-2 text-slate-800 focus:outline-none focus:ring-2 focus:ring-indigo-500 focus:bg-white">
                </div>
                <div>
                    <label for="meta-surcharge" class="block font-semibold text-slate-600 mb-1">Annular Surcharge Weight</label>
                    <input type="text" id="meta-surcharge" value="5.0 kg (2 × 2.5 kg)"
                        class="w-full bg-slate-50 border border-slate-200 rounded-lg px-3 py-2 text-slate-800 focus:outline-none focus:ring-2 focus:ring-indigo-500 focus:bg-white">
                </div>
                <div>
                    <label for="meta-ring-no" class="block font-semibold text-slate-600 mb-1">Proving Ring Capacity / No.</label>
                    <input type="text" id="meta-ring-no" value="PR-25kN / Calibrated"
                        class="w-full bg-slate-50 border border-slate-200 rounded-lg px-3 py-2 text-slate-800 focus:outline-none focus:ring-2 focus:ring-indigo-500 focus:bg-white">
                </div>
            </div>
        </section>

        <!-- Observation Data Table -->
        <section class="bg-white rounded-2xl border border-slate-200/90 shadow-sm overflow-hidden print-shadow-none">
            <div class="px-5 py-4 border-b border-slate-100 flex flex-wrap items-center justify-between gap-2">
                <div>
                    <h2 class="text-sm font-bold text-slate-900 uppercase tracking-wider">3. Back-Calculated Observation Sheet</h2>
                    <p class="text-xs text-slate-500 mt-0.5">
                        Deformation dial gauge vs. proving ring readings. You can also edit any <span class="font-semibold text-indigo-600">Proving Ring Reading</span> cell directly to fine-tune.
                    </p>
                </div>
                <div class="flex items-center gap-2 text-xs">
                    <span id="table-row-count" class="px-2.5 py-1 rounded-lg bg-slate-100 text-slate-700 font-mono font-medium">26 Readings</span>
                </div>
            </div>

            <div class="overflow-x-auto">
                <table class="w-full text-left border-collapse">
                    <thead>
                        <tr class="bg-slate-50 border-b border-slate-200 text-[11px] font-bold uppercase tracking-wider text-slate-600">
                            <th class="py-3 px-4 w-12 text-center">#</th>
                            <th class="py-3 px-4">Deformation Dial Gauge<br><span class="font-normal text-slate-400 normal-case">(Divisions)</span></th>
                            <th class="py-3 px-4">Penetration<br><span class="font-normal text-slate-400 normal-case">(mm)</span></th>
                            <th class="py-3 px-4">Proving Ring Reading<br><span class="font-normal text-indigo-500 normal-case">(Editable Div)</span></th>
                            <th class="py-3 px-4">Load on Plunger<br><span class="font-normal text-slate-400 normal-case">(kg)</span></th>
                            <th class="py-3 px-4">Load on Plunger<br><span class="font-normal text-slate-400 normal-case">(kN)</span></th>
                            <th class="py-3 px-4">IS 2720 Reference</th>
                        </tr>
                    </thead>
                    <tbody id="cbr-table-body" class="divide-y divide-slate-100 text-sm font-mono">
                        <!-- Dynamically populated rows -->
                    </tbody>
                </table>
            </div>

            <!-- Formula Footer inside Table Card -->
            <div class="bg-slate-50 px-5 py-3.5 border-t border-slate-200 text-xs text-slate-600 flex flex-wrap items-center justify-between gap-3">
                <div class="space-y-0.5">
                    <p><strong class="text-slate-800">IS:2720 (Part 16) Formula:</strong> <span class="font-mono">CBR (%) = (Test Load / Standard Load) × 100</span></p>
                    <p class="text-[11px] text-slate-500">Standard Load at 2.5 mm = <strong>1370 kg</strong> (70 kg/cm²) &nbsp;|&nbsp; Standard Load at 5.0 mm = <strong>2055 kg</strong> (105 kg/cm²)</p>
                </div>
                <div id="final-governing-summary" class="font-mono text-xs font-bold text-indigo-700 bg-indigo-50 border border-indigo-200 px-3 py-1.5 rounded-lg">
                    Design CBR = 8.58% (at 2.5 mm)
                </div>
            </div>
        </section>

    </main>

    <!-- Footer -->
    <footer class="max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-4 text-center text-xs text-slate-400 no-print">
        Geotechnical Laboratory Backup Utility • Conforms to IS:2720 (Part 16) Standard Penetration Schedule
    </footer>

    <!-- Application Logic -->
    <script>
        (function () {
            'use strict';

            // IS 2720 (Part 16) Constants
            const STD_LOAD_25_KG = 1370; // kg at 2.5 mm penetration
            const STD_LOAD_50_KG = 2055; // kg at 5.0 mm penetration
            const KG_TO_KN = 0.00980665;
            const DG_LEAST_COUNT_MM = 0.01; // Standard 0.01 mm per division

            // Penetration schedules
            const STEPS_05_MM = [
                0.0, 0.5, 1.0, 1.5, 2.0, 2.5, 3.0, 3.5, 4.0, 4.5, 5.0, 5.5, 6.0,
                6.5, 7.0, 7.5, 8.0, 8.5, 9.0, 9.5, 10.0, 10.5, 11.0, 11.5, 12.0, 12.5
            ];
            const STEPS_IS_STD = [
                0.0, 0.5, 1.0, 1.5, 2.0, 2.5, 3.0, 4.0, 5.0, 7.5, 10.0, 12.5
            ];

            // Application State
            const state = {
                targetCbr: 8.50,
                prfRaw: 2.50,
                prfUnit: 'kg', // 'kg', 'N', 'kN'
                ratio5mm: 0.92,
                stepMode: '0.5', // '0.5' or 'IS'
                roundDiv: true,
                naturalJitter: true,
                jitterSeed: 1,
                rows: [] // Array of { penetration, dgDiv, prDiv, loadKg, loadKn }
            };

            // Cache DOM elements safely
            const els = {
                targetCbr: document.getElementById('input-target-cbr'),
                prf: document.getElementById('input-prf'),
                prfUnit: document.getElementById('select-prf-unit'),
                prfEquivNote: document.getElementById('prf-equiv-note'),
                ratio5mm: document.getElementById('input-ratio-5mm'),
                ratioDisplay: document.getElementById('ratio-display'),
                stepMode: document.getElementById('select-step-mode'),
                roundDiv: document.getElementById('chk-round-div'),
                naturalJitter: document.getElementById('chk-natural-jitter'),
                kpiCbr25: document.getElementById('kpi-cbr-25'),
                kpiLoad25: document.getElementById('kpi-load-25'),
                kpiCbr50: document.getElementById('kpi-cbr-50'),
                kpiLoad50: document.getElementById('kpi-load-50'),
                kpiStatusBadge: document.getElementById('kpi-status-badge'),
                kpiPr25: document.getElementById('kpi-pr-25'),
                kpiDg25: document.getElementById('kpi-dg-25'),
                kpiPr50: document.getElementById('kpi-pr-50'),
                kpiDg50: document.getElementById('kpi-dg-50'),
                tableBody: document.getElementById('cbr-table-body'),
                tableRowCount: document.getElementById('table-row-count'),
                finalGoverningSummary: document.getElementById('final-governing-summary'),
                chartWrapper: document.getElementById('chart-wrapper'),
                canvas: document.getElementById('cbr-chart'),
                chartTooltip: document.getElementById('chart-tooltip'),
                toastContainer: document.getElementById('toast-container'),
                metaSampleId: document.getElementById('meta-sample-id'),
                metaSurcharge: document.getElementById('meta-surcharge'),
                metaRingNo: document.getElementById('meta-ring-no'),
                btnRegenerate: document.getElementById('btn-regenerate'),
                btnCopy: document.getElementById('btn-copy'),
                btnCsv: document.getElementById('btn-csv'),
                btnPrint: document.getElementById('btn-print')
            };

            // Stores plotted pixel coordinates for hover inspection
            let plottedPoints = [];

            /**
             * Display non-blocking toast notification
             */
            function showToast(message, type = 'success') {
                if (!els.toastContainer) return;
                const toast = document.createElement('div');
                const bgClass = type === 'error'
                    ? 'bg-rose-600 text-white'
                    : 'bg-slate-900 text-white border border-slate-700';
                toast.className = `${bgClass} px-4 py-2.5 rounded-xl shadow-lg text-xs font-medium flex items-center gap-2 transition-all duration-300 transform translate-y-2 opacity-0`;
                toast.textContent = message;
                els.toastContainer.appendChild(toast);

                requestAnimationFrame(() => {
                    toast.classList.remove('translate-y-2', 'opacity-0');
                });

                setTimeout(() => {
                    toast.classList.add('opacity-0', 'translate-y-2');
                    setTimeout(() => toast.remove(), 300);
                }, 2600);
            }

            /**
             * Convert Proving Ring Factor to kg/div regardless of selected unit
             */
            function getPrfInKg() {
                const val = Math.max(0.0001, parseFloat(state.prfRaw) || 2.5);
                if (state.prfUnit === 'N') {
                    return val / 9.80665;
                }
                if (state.prfUnit === 'kN') {
                    return (val * 1000) / 9.80665;
                }
                return val; // 'kg'
            }

            /**
             * Deterministic pseudo-random helper for repeatable lab jitter
             */
            function seededNoise(index, seed) {
                const x = Math.sin((index + 1) * 12.9898 + seed * 78.233) * 43758.5453;
                return (x - Math.floor(x)) * 2 - 1; // [-1, 1]
            }

            /**
             * Core Back-Calculation Engine using Kondner's Hyperbolic Model:
             * P(s) = s / (a + b * s)
             * Guarantees:
             *  1) P(0) = 0
             *  2) Strictly monotonically increasing & concave-down curve
             *  3) CBR at 2.5 mm > CBR at 5.0 mm
             */
            function generateBackCalculatedData() {
                try {
                    const cbr25Target = Math.max(0.1, Math.min(200, parseFloat(state.targetCbr) || 8.5));
                    const ratio5 = Math.max(0.5, Math.min(0.98, parseFloat(state.ratio5mm) || 0.92));
                    const cbr50Target = cbr25Target * ratio5;
                    const prfKg = getPrfInKg();

                    // Update PRF note and ratio badge
                    if (els.prfEquivNote) {
                        els.prfEquivNote.textContent = `= ${prfKg.toFixed(3)} kg per division`;
                    }
                    if (els.ratioDisplay) {
                        els.ratioDisplay.textContent = `${Math.round(ratio5 * 100)}% (CBR₅.₀ < CBR₂.₅)`;
                    }

                    // Target loads in kg at 2.5 mm and 5.0 mm
                    const p25 = (cbr25Target / 100) * STD_LOAD_25_KG;
                    const p50 = (cbr50Target / 100) * STD_LOAD_50_KG;

                    // Hyperbolic curve parameters solved through (2.5, p25) and (5.0, p50)
                    const s1 = 2.5;
                    const s2 = 5.0;
                    const y1 = s1 / p25;
                    const y2 = s2 / p50;
                    const b = Math.max(1e-7, (y2 - y1) / (s2 - s1));
                    const a = Math.max(1e-7, y1 - b * s1);

                    const steps = state.stepMode === 'IS' ? STEPS_IS_STD : STEPS_05_MM;
                    const generatedRows = [];
                    let prevPrDiv = 0;

                    for (let i = 0; i < steps.length; i++) {
                        const s = steps[i];
                        const dgDiv = Math.round(s / DG_LEAST_COUNT_MM);

                        if (s === 0) {
                            generatedRows.push({
                                penetration: 0.0,
                                dgDiv: 0,
                                prDiv: 0,
                                loadKg: 0,
                                loadKn: 0
                            });
                            continue;
                        }

                        // Theoretical load from hyperbolic curve
                        let loadKg = s / (a + b * s);

                        // Apply tiny realistic lab variation on non-governing points if enabled
                        const isKeyPoint = Math.abs(s - 2.5) < 1e-6 || Math.abs(s - 5.0) < 1e-6;
                        if (state.naturalJitter && !isKeyPoint) {
                            const noise = seededNoise(i, state.jitterSeed);
                            loadKg = loadKg * (1 + noise * 0.012); // +/- 1.2% subtle variation
                        }

                        // Convert load to proving ring divisions
                        let prDiv = loadKg / prfKg;
                        if (state.roundDiv) {
                            prDiv = Math.round(prDiv);
                        } else {
                            prDiv = Math.round(prDiv * 10) / 10;
                        }

                        // Enforce non-decreasing monotonic readings
                        if (prDiv < prevPrDiv) {
                            prDiv = prevPrDiv;
                        }
                        prevPrDiv = prDiv;

                        const actualLoadKg = prDiv * prfKg;
                        const actualLoadKn = actualLoadKg * KG_TO_KN;

                        generatedRows.push({
                            penetration: s,
                            dgDiv: dgDiv,
                            prDiv: prDiv,
                            loadKg: actualLoadKg,
                            loadKn: actualLoadKn
                        });
                    }

                    // Ensure CBR at 2.5 mm remains strictly greater than CBR at 5.0 mm after rounding
                    const row25 = generatedRows.find(r => Math.abs(r.penetration - 2.5) < 1e-6);
                    const row50 = generatedRows.find(r => Math.abs(r.penetration - 5.0) < 1e-6);
                    if (row25 && row50 && row25.prDiv > 0) {
                        const cbr25Check = (row25.loadKg / STD_LOAD_25_KG) * 100;
                        const cbr50Check = (row50.loadKg / STD_LOAD_50_KG) * 100;
                        if (cbr50Check >= cbr25Check && row50.prDiv > 1) {
                            const stepDown = state.roundDiv ? 1 : 0.1;
                            row50.prDiv = Math.max(0, Number((row50.prDiv - stepDown).toFixed(1)));
                            row50.loadKg = row50.prDiv * prfKg;
                            row50.loadKn = row50.loadKg * KG_TO_KN;
                        }
                    }

                    state.rows = generatedRows;
                    renderTable();
                    updateSummaryMetrics();
                    drawChart();
                } catch (err) {
                    console.error('Error generating CBR back-calculation:', err);
                    showToast('Calculation warning — check input values', 'error');
                }
            }

            /**
             * Recalculate loads and KPIs when user manually edits a Proving Ring cell
             */
            function handleManualCellEdit(rowIndex, newPrValue) {
                try {
                    const prfKg = getPrfInKg();
                    const parsed = Math.max(0, parseFloat(newPrValue) || 0);
                    const row = state.rows[rowIndex];
                    if (!row) return;

                    row.prDiv = parsed;
                    row.loadKg = parsed * prfKg;
                    row.loadKn = row.loadKg * KG_TO_KN;

                    // Update row's load cells in DOM without losing input focus
                    const tr = els.tableBody.querySelector(`tr[data-row-index="${rowIndex}"]`);
                    if (tr) {
                        const kgCell = tr.querySelector('.cell-load-kg');
                        const knCell = tr.querySelector('.cell-load-kn');
                        if (kgCell) kgCell.textContent = row.loadKg.toFixed(2);
                        if (knCell) knCell.textContent = row.loadKn.toFixed(3);
                    }

                    updateSummaryMetrics();
                    drawChart();
                } catch (err) {
                    console.error('Error updating edited cell:', err);
                }
            }

            /**
             * Render the Observation Data Table
             */
            function renderTable() {
                if (!els.tableBody) return;
                els.tableBody.innerHTML = '';

                state.rows.forEach((row, idx) => {
                    const is25 = Math.abs(row.penetration - 2.5) < 1e-6;
                    const is50 = Math.abs(row.penetration - 5.0) < 1e-6;

                    const tr = document.createElement('tr');
                    tr.setAttribute('data-row-index', String(idx));

                    if (is25) {
                        tr.className = 'bg-indigo-50/80 hover:bg-indigo-100/70 transition font-semibold';
                    } else if (is50) {
                        tr.className = 'bg-emerald-50/70 hover:bg-emerald-100/60 transition font-semibold';
                    } else {
                        tr.className = 'hover:bg-slate-50 transition';
                    }

                    let refBadge = '<span class="text-slate-400 text-xs">—</span>';
                    if (is25) {
                        refBadge = '<span class="inline-flex items-center px-2 py-0.5 rounded-md text-[11px] font-sans font-semibold bg-indigo-600 text-white">Std 1370 kg (2.5 mm)</span>';
                    } else if (is50) {
                        refBadge = '<span class="inline-flex items-center px-2 py-0.5 rounded-md text-[11px] font-sans font-semibold bg-emerald-600 text-white">Std 2055 kg (5.0 mm)</span>';
                    }

                    tr.innerHTML = `
                        <td class="py-2.5 px-4 text-center text-xs text-slate-400">${idx + 1}</td>
                        <td class="py-2.5 px-4 text-slate-800">${row.dgDiv}</td>
                        <td class="py-2.5 px-4 text-slate-900 font-semibold">${row.penetration.toFixed(1)}</td>
                        <td class="py-2.5 px-4">
                            <input type="number" step="${state.roundDiv ? '1' : '0.1'}" min="0"
                                value="${row.prDiv}"
                                aria-label="Proving ring reading at ${row.penetration.toFixed(1)} mm"
                                class="pr-input w-24 font-mono text-sm font-bold text-indigo-700 bg-white border border-slate-300 rounded-lg px-2.5 py-1 focus:outline-none focus:ring-2 focus:ring-indigo-500">
                        </td>
                        <td class="py-2.5 px-4 text-slate-800 cell-load-kg">${row.loadKg.toFixed(2)}</td>
                        <td class="py-2.5 px-4 text-slate-600 cell-load-kn">${row.loadKn.toFixed(3)}</td>
                        <td class="py-2.5 px-4">${refBadge}</td>
                    `;

                    const inputEl = tr.querySelector('.pr-input');
                    if (inputEl) {
                        inputEl.addEventListener('input', (e) => {
                            handleManualCellEdit(idx, e.target.value);
                        });
                    }

                    els.tableBody.appendChild(tr);
                });

                if (els.tableRowCount) {
                    els.tableRowCount.textContent = `${state.rows.length} Readings`;
                }
            }

            /**
             * Update KPI Cards and Governing CBR Summary
             */
            function updateSummaryMetrics() {
                const row25 = state.rows.find(r => Math.abs(r.penetration - 2.5) < 1e-6);
                const row50 = state.rows.find(r => Math.abs(r.penetration - 5.0) < 1e-6);

                const load25 = row25 ? row25.loadKg : 0;
                const load50 = row50 ? row50.loadKg : 0;
                const cbr25 = (load25 / STD_LOAD_25_KG) * 100;
                const cbr50 = (load50 / STD_LOAD_50_KG) * 100;

                if (els.kpiCbr25) els.kpiCbr25.textContent = `${cbr25.toFixed(2)}%`;
                if (els.kpiLoad25) els.kpiLoad25.textContent = `${load25.toFixed(1)} kg / ${STD_LOAD_25_KG} kg`;

                if (els.kpiCbr50) els.kpiCbr50.textContent = `${cbr50.toFixed(2)}%`;
                if (els.kpiLoad50) els.kpiLoad50.textContent = `${load50.toFixed(1)} kg / ${STD_LOAD_50_KG} kg`;

                if (els.kpiPr25 && row25) {
                    els.kpiPr25.textContent = `${row25.prDiv} div`;
                    els.kpiDg25.textContent = `DG: ${row25.dgDiv} div (2.5 mm)`;
                }
                if (els.kpiPr50 && row50) {
                    els.kpiPr50.textContent = `${row50.prDiv} div`;
                    els.kpiDg50.textContent = `DG: ${row50.dgDiv} div (5.0 mm)`;
                }

                if (els.kpiStatusBadge) {
                    if (cbr25 > cbr50) {
                        els.kpiStatusBadge.textContent = 'CBR₂.₅ > CBR₅.₀ ✓';
                        els.kpiStatusBadge.className = 'mt-2 inline-flex items-center px-2 py-0.5 rounded text-[10px] font-semibold bg-emerald-50 text-emerald-700';
                    } else {
                        els.kpiStatusBadge.textContent = 'CBR₅.₀ ≥ CBR₂.₅ (Retest)';
                        els.kpiStatusBadge.className = 'mt-2 inline-flex items-center px-2 py-0.5 rounded text-[10px] font-semibold bg-amber-50 text-amber-700';
                    }
                }

                const governingCbr = Math.max(cbr25, cbr50);
                const governingAt = cbr25 >= cbr50 ? '2.5 mm' : '5.0 mm';
                if (els.finalGoverningSummary) {
                    els.finalGoverningSummary.textContent = `Design CBR = ${governingCbr.toFixed(2)}% (at ${governingAt})`;
                }
            }

            /**
             * Draw Responsive High-DPI Load vs. Penetration Curve on Canvas
             */
            function drawChart() {
                try {
                    const canvas = els.canvas;
                    const wrapper = els.chartWrapper;
                    if (!canvas || !wrapper) return;

                    const rect = wrapper.getBoundingClientRect();
                    const width = Math.max(300, rect.width || 600);
                    const height = Math.max(220, rect.height || 256);
                    const dpr = window.devicePixelRatio || 1;

                    canvas.width = Math.floor(width * dpr);
                    canvas.height = Math.floor(height * dpr);

                    const ctx = canvas.getContext('2d');
                    if (!ctx) return;
                    ctx.setTransform(dpr, 0, 0, dpr, 0, 0);

                    // Clear background
                    ctx.clearRect(0, 0, width, height);

                    if (!state.rows || state.rows.length === 0) return;

                    const pad = { top: 22, right: 24, bottom: 38, left: 56 };
                    const plotW = Math.max(100, width - pad.left - pad.right);
                    const plotH = Math.max(100, height - pad.top - pad.bottom);

                    const maxX = 12.5;
                    const rawMaxLoad = Math.max(...state.rows.map(r => r.loadKg), 10);
                    const maxY = Math.ceil((rawMaxLoad * 1.15) / 10) * 10;

                    const toX = (pen) => pad.left + (pen / maxX) * plotW;
                    const toY = (load) => pad.top + plotH - (load / maxY) * plotH;

                    // Horizontal gridlines & Y-axis labels
                    ctx.font = '11px "JetBrains Mono", monospace';
                    ctx.textAlign = 'right';
                    ctx.textBaseline = 'middle';
                    const yTicks = 5;
                    for (let i = 0; i <= yTicks; i++) {
                        const val = (maxY / yTicks) * i;
                        const y = toY(val);

                        ctx.strokeStyle = i === 0 ? '#cbd5e1' : '#e2e8f0';
                        ctx.lineWidth = 1;
                        ctx.beginPath();
                        ctx.moveTo(pad.left, y);
                        ctx.lineTo(pad.left + plotW, y);
                        ctx.stroke();

                        ctx.fillStyle = '#64748b';
                        ctx.fillText(Math.round(val).toString(), pad.left - 8, y);
                    }

                    // Vertical gridlines & X-axis labels
                    ctx.textAlign = 'center';
                    ctx.textBaseline = 'top';
                    const xLabels = [0, 2.5, 5.0, 7.5, 10.0, 12.5];
                    xLabels.forEach((pen) => {
                        const x = toX(pen);
                        const isKey = pen === 2.5 || pen === 5.0;

                        ctx.strokeStyle = isKey ? 'rgba(16, 185, 129, 0.35)' : (pen === 0 ? '#cbd5e1' : '#e2e8f0');
                        ctx.setLineDash(isKey ? [4, 4] : []);
                        ctx.lineWidth = isKey ? 1.2 : 1;
                        ctx.beginPath();
                        ctx.moveTo(x, pad.top);
                        ctx.lineTo(x, pad.top + plotH);
                        ctx.stroke();
                        ctx.setLineDash([]);

                        ctx.fillStyle = isKey ? '#047857' : '#64748b';
                        ctx.font = isKey ? 'bold 11px "JetBrains Mono", monospace' : '11px "JetBrains Mono", monospace';
                        ctx.fillText(pen.toFixed(1), x, pad.top + plotH + 8);
                    });

                    // Axis titles
                    ctx.fillStyle = '#475569';
                    ctx.font = '600 11px "Inter", sans-serif';
                    ctx.textAlign = 'center';
                    ctx.fillText('Penetration (mm)', pad.left + plotW / 2, height - 13);

                    ctx.save();
                    ctx.translate(15, pad.top + plotH / 2);
                    ctx.rotate(-Math.PI / 2);
                    ctx.fillText('Load (kg)', 0, 0);
                    ctx.restore();

                    // Build plotted points
                    plottedPoints = state.rows.map(r => ({
                        x: toX(r.penetration),
                        y: toY(r.loadKg),
                        row: r
                    }));

                    // Area gradient under curve
                    const grad = ctx.createLinearGradient(0, pad.top, 0, pad.top + plotH);
                    grad.addColorStop(0, 'rgba(79, 70, 229, 0.18)');
                    grad.addColorStop(1, 'rgba(79, 70, 229, 0.01)');

                    ctx.beginPath();
                    ctx.moveTo(plottedPoints[0].x, pad.top + plotH);
                    plottedPoints.forEach(pt => ctx.lineTo(pt.x, pt.y));
                    ctx.lineTo(plottedPoints[plottedPoints.length - 1].x, pad.top + plotH);
                    ctx.closePath();
                    ctx.fillStyle = grad;
                    ctx.fill();

                    // Main Load-Penetration Line
                    ctx.beginPath();
                    plottedPoints.forEach((pt, i) => {
                        if (i === 0) ctx.moveTo(pt.x, pt.y);
                        else ctx.lineTo(pt.x, pt.y);
                    });
                    ctx.strokeStyle = '#4f46e5';
                    ctx.lineWidth = 2.5;
                    ctx.lineJoin = 'round';
                    ctx.stroke();

                    // Plot individual data markers
                    plottedPoints.forEach(pt => {
                        const is25 = Math.abs(pt.row.penetration - 2.5) < 1e-6;
                        const is50 = Math.abs(pt.row.penetration - 5.0) < 1e-6;

                        ctx.beginPath();
                        ctx.arc(pt.x, pt.y, (is25 || is50) ? 5.5 : 3.2, 0, Math.PI * 2);
                        ctx.fillStyle = (is25 || is50) ? '#10b981' : '#4f46e5';
                        ctx.fill();
                        ctx.lineWidth = 1.5;
                        ctx.strokeStyle = '#ffffff';
                        ctx.stroke();

                        if (is25 || is50) {
                            ctx.fillStyle = '#065f46';
                            ctx.font = 'bold 10px "JetBrains Mono", monospace';
                            ctx.textAlign = 'left';
                            ctx.textBaseline = 'bottom';
                            ctx.fillText(`${pt.row.loadKg.toFixed(0)} kg`, pt.x + 7, pt.y - 4);
                        }
                    });
                } catch (err) {
                    console.error('Error rendering CBR chart:', err);
                }
            }

            /**
             * Interactive Canvas Hover / Touch Inspection
             */
            function handleChartPointer(clientX, clientY) {
                if (!els.canvas || !els.chartTooltip || plottedPoints.length === 0) return;
                const rect = els.canvas.getBoundingClientRect();
                const mx = clientX - rect.left;
                const my = clientY - rect.top;

                let nearest = null;
                let minDist = 28;
                for (const pt of plottedPoints) {
                    const d = Math.hypot(pt.x - mx, pt.y - my);
                    if (d < minDist) {
                        minDist = d;
                        nearest = pt;
                    }
                }

                if (!nearest) {
                    els.chartTooltip.classList.add('hidden');
                    return;
                }

                const r = nearest.row;
                let extraCbr = '';
                if (Math.abs(r.penetration - 2.5) < 1e-6) {
                    extraCbr = `<div class="text-emerald-300 mt-0.5">CBR @ 2.5 mm: ${((r.loadKg / STD_LOAD_25_KG) * 100).toFixed(2)}%</div>`;
                } else if (Math.abs(r.penetration - 5.0) < 1e-6) {
                    extraCbr = `<div class="text-emerald-300 mt-0.5">CBR @ 5.0 mm: ${((r.loadKg / STD_LOAD_50_KG) * 100).toFixed(2)}%</div>`;
                }

                els.chartTooltip.innerHTML = `
                    <div class="font-bold text-indigo-300">Penetration: ${r.penetration.toFixed(1)} mm (DG: ${r.dgDiv})</div>
                    <div>Proving Ring: <span class="font-bold text-white">${r.prDiv} div</span></div>
                    <div>Load: <span class="font-bold text-white">${r.loadKg.toFixed(2)} kg</span> (${r.loadKn.toFixed(3)} kN)</div>
                    ${extraCbr}
                `;
                els.chartTooltip.classList.remove('hidden');

                const tipW = els.chartTooltip.offsetWidth || 180;
                const leftPos = Math.min(rect.width - tipW - 8, Math.max(8, nearest.x - tipW / 2));
                const topPos = Math.max(8, nearest.y - 74);
                els.chartTooltip.style.left = `${leftPos}px`;
                els.chartTooltip.style.top = `${topPos}px`;
            }

            /**
             * Build Tabular Data for Excel Copy or CSV Export
             */
            function buildTabularText(delimiter = '\t') {
                const row25 = state.rows.find(r => Math.abs(r.penetration - 2.5) < 1e-6);
                const row50 = state.rows.find(r => Math.abs(r.penetration - 5.0) < 1e-6);
                const cbr25 = row25 ? ((row25.loadKg / STD_LOAD_25_KG) * 100).toFixed(2) : '0.00';
                const cbr50 = row50 ? ((row50.loadKg / STD_LOAD_50_KG) * 100).toFixed(2) : '0.00';

                const lines = [
                    ['CALIFORNIA BEARING RATIO (CBR) TEST BACKUP SHEET - IS:2720 (PART 16)'].join(delimiter),
                    ['Sample ID', els.metaSampleId ? els.metaSampleId.value : '', 'Surcharge Weight', els.metaSurcharge ? els.metaSurcharge.value : ''].join(delimiter),
                    ['Proving Ring No.', els.metaRingNo ? els.metaRingNo.value : '', 'Proving Ring Factor', `${state.prfRaw} ${state.prfUnit}/div (${getPrfInKg().toFixed(4)} kg/div)`].join(delimiter),
                    ['CBR at 2.5 mm (%)', `${cbr25}%`, 'CBR at 5.0 mm (%)', `${cbr50}%`].join(delimiter),
                    [],
                    ['S.No', 'Deformation Dial Gauge (Div)', 'Penetration (mm)', 'Proving Ring Reading (Div)', 'Load on Plunger (kg)', 'Load on Plunger (kN)'].join(delimiter)
                ];

                state.rows.forEach((r, idx) => {
                    lines.push([
                        idx + 1,
                        r.dgDiv,
                        r.penetration.toFixed(1),
                        r.prDiv,
                        r.loadKg.toFixed(2),
                        r.loadKn.toFixed(3)
                    ].join(delimiter));
                });

                return lines.join('\n');
            }

            /**
             * Copy Table to Clipboard using execCommand fallback
             */
            function copyForExcel() {
                try {
                    const text = buildTabularText('\t');
                    const ta = document.createElement('textarea');
                    ta.value = text;
                    ta.style.position = 'fixed';
                    ta.style.left = '-9999px';
                    document.body.appendChild(ta);
                    ta.select();
                    const ok = document.execCommand('copy');
                    document.body.removeChild(ta);
                    if (ok) {
                        showToast('Copied observation table — paste directly into Excel!');
                    } else {
                        showToast('Unable to copy automatically — try Export CSV.', 'error');
                    }
                } catch (err) {
                    console.error('Copy error:', err);
                    showToast('Copy failed — please use Export CSV.', 'error');
                }
            }

            /**
             * Download CSV File
             */
            function exportCsv() {
                try {
                    const csv = buildTabularText(',');
                    const blob = new Blob([csv], { type: 'text/csv;charset=utf-8;' });
                    const url = URL.createObjectURL(blob);
                    const a = document.createElement('a');
                    a.href = url;
                    a.download = `CBR_Backup_${state.targetCbr.toFixed(1)}pct.csv`;
                    document.body.appendChild(a);
                    a.click();
                    document.body.removeChild(a);
                    URL.revokeObjectURL(url);
                    showToast('CSV file downloaded!');
                } catch (err) {
                    console.error('CSV export error:', err);
                    showToast('CSV export failed.', 'error');
                }
            }

            // Event Listeners
            if (els.targetCbr) {
                els.targetCbr.addEventListener('input', (e) => {
                    state.targetCbr = parseFloat(e.target.value) || 0.5;
                    generateBackCalculatedData();
                });
            }

            if (els.prf) {
                els.prf.addEventListener('input', (e) => {
                    state.prfRaw = parseFloat(e.target.value) || 0.01;
                    generateBackCalculatedData();
                });
            }

            if (els.prfUnit) {
                els.prfUnit.addEventListener('change', (e) => {
                    state.prfUnit = e.target.value;
                    generateBackCalculatedData();
                });
            }

            if (els.ratio5mm) {
                els.ratio5mm.addEventListener('input', (e) => {
                    state.ratio5mm = parseFloat(e.target.value) || 0.92;
                    generateBackCalculatedData();
                });
            }

            if (els.stepMode) {
                els.stepMode.addEventListener('change', (e) => {
                    state.stepMode = e.target.value;
                    generateBackCalculatedData();
                });
            }

            if (els.roundDiv) {
                els.roundDiv.addEventListener('change', (e) => {
                    state.roundDiv = e.target.checked;
                    generateBackCalculatedData();
                });
            }

            if (els.naturalJitter) {
                els.naturalJitter.addEventListener('change', (e) => {
                    state.naturalJitter = e.target.checked;
                    generateBackCalculatedData();
                });
            }

            if (els.btnRegenerate) {
                els.btnRegenerate.addEventListener('click', () => {
                    state.jitterSeed += 1;
                    generateBackCalculatedData();
                    showToast('Generated fresh realistic lab curve');
                });
            }

            if (els.btnCopy) {
                els.btnCopy.addEventListener('click', copyForExcel);
            }

            if (els.btnCsv) {
                els.btnCsv.addEventListener('click', exportCsv);
            }

            if (els.btnPrint) {
                els.btnPrint.addEventListener('click', () => window.print());
            }

            if (els.canvas) {
                els.canvas.addEventListener('mousemove', (e) => handleChartPointer(e.clientX, e.clientY));
                els.canvas.addEventListener('mouseleave', () => {
                    if (els.chartTooltip) els.chartTooltip.classList.add('hidden');
                });
                els.canvas.addEventListener('touchstart', (e) => {
                    if (e.touches && e.touches[0]) {
                        handleChartPointer(e.touches[0].clientX, e.touches[0].clientY);
                    }
                }, { passive: true });
                els.canvas.addEventListener('touchmove', (e) => {
                    if (e.touches && e.touches[0]) {
                        handleChartPointer(e.touches[0].clientX, e.touches[0].clientY);
                    }
                }, { passive: true });
            }

            window.addEventListener('resize', drawChart);

            // Initial render immediately & on window load
            generateBackCalculatedData();
            window.addEventListener('load', () => {
                generateBackCalculatedData();
            });
        })();
    </script>
</body>
</html>
