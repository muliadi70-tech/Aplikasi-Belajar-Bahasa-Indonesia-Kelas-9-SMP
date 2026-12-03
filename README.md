<!DOCTYPE html>
<html lang="id" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Ruang Belajar Bahasa Indonesia — Kelas 9 (Revisi 2026)</title>
    <!-- Tailwind CSS CDN untuk tata letak responsif dan modern -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Inter & Plus Jakarta Sans untuk kenyamanan membaca -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Plus+Jakarta+Sans:wght@600;700;800&display=swap" rel="stylesheet">
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        heading: ['Plus Jakarta Sans', 'sans-serif'],
                    },
                    colors: {
                        brand: {
                            50: '#f0f9ff',
                            100: '#e0f2fe',
                            200: '#bae6fd',
                            500: '#0284c7',
                            600: '#0369a1',
                            700: '#0c4a6e',
                            800: '#082f49',
                        },
                        tealacc: {
                            50: '#f0fdfa',
                            100: '#ccfbf1',
                            500: '#14b8a6',
                            600: '#0d9488',
                            700: '#0f766e',
                        }
                    }
                }
            }
        }
    </script>
    <style>
        /* Kustomisasi scrollbar & transisi halus */
        ::-webkit-scrollbar {
            width: 8px;
            height: 8px;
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
        .fade-in {
            animation: fadeIn 0.35s ease-out forwards;
        }
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(8px); }
            to { opacity: 1; transform: translateY(0); }
        }
        .pantun-box {
            border-left: 4px solid #0d9488;
            background: linear-gradient(to right, #f0fdfa, #ffffff);
        }
    </style>
</head>
<body class="bg-slate-50 text-slate-800 antialiased min-h-screen flex flex-col selection:bg-brand-200 selection:text-brand-800">

    <!-- Toast Notification Custom (Pengganti alert) -->
    <div id="toast-container" class="fixed bottom-5 right-5 z-50 flex flex-col gap-2 pointer-events-none"></div>

    <!-- Modal Konfirmasi Custom (Pengganti confirm) -->
    <div id="confirm-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/60 backdrop-blur-sm p-4">
        <div class="bg-white rounded-2xl max-w-md w-full p-6 shadow-2xl border border-slate-100 fade-in">
            <div class="flex items-center gap-3 text-amber-600 mb-3">
                <div class="w-10 h-10 rounded-full bg-amber-100 flex items-center justify-center shrink-0">
                    <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 9v2m0 4h.01m-6.938 4h13.856c1.54 0 2.502-1.667 1.732-3L13.732 4c-.77-1.333-2.694-1.333-3.464 0L3.34 16c-.77 1.333.192 3 1.732 3z"/></svg>
                </div>
                <h3 id="modal-title" class="font-heading font-bold text-lg text-slate-900">Konfirmasi</h3>
            </div>
            <p id="modal-message" class="text-slate-600 text-sm leading-relaxed mb-6">Apakah Anda yakin ingin melanjutkan tindakan ini?</p>
            <div class="flex justify-end gap-3">
                <button id="modal-cancel-btn" class="px-4 py-2.5 rounded-xl text-sm font-semibold text-slate-600 bg-slate-100 hover:bg-slate-200 transition">Batal</button>
                <button id="modal-confirm-btn" class="px-4 py-2.5 rounded-xl text-sm font-semibold text-white bg-rose-600 hover:bg-rose-700 shadow-sm transition">Ya, Lanjutkan</button>
            </div>
        </div>
    </div>

    <!-- Header & Dashboard Progres Belajar -->
    <header class="bg-gradient-to-br from-brand-800 via-brand-700 to-tealacc-700 text-white shadow-lg">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 pt-6 pb-8">
            <!-- Baris Atas: Judul & Badge -->
            <div class="flex flex-col md:flex-row md:items-center md:justify-between gap-4 pb-6 border-b border-white/15">
                <div class="flex items-start sm:items-center gap-3.5">
                    <div class="w-12 h-12 rounded-2xl bg-white/15 backdrop-blur-md border border-white/25 flex items-center justify-center shrink-0 shadow-inner">
                        <svg class="w-7 h-7 text-amber-300" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 6.253v13m0-13C10.832 5.477 9.246 5 7.5 5S4.168 5.477 3 6.253v13C4.168 18.477 5.754 18 7.5 18s3.332.477 4.5 1.253m0-13C13.168 5.477 14.754 5 16.5 5c1.747 0 3.332.477 4.5 1.253v13C19.832 18.477 18.247 18 16.5 18c-1.746 0-3.332.477-4.5 1.253"/>
                        </svg>
                    </div>
                    <div>
                        <div class="flex flex-wrap items-center gap-2 mb-1">
                            <span class="px-2.5 py-0.5 text-xs font-bold uppercase tracking-wider rounded-full bg-amber-400/20 text-amber-200 border border-amber-300/30">SMP/MTs Kelas 9</span>
                            <span class="px-2.5 py-0.5 text-xs font-semibold rounded-full bg-tealacc-500/30 text-teal-100 border border-teal-300/30">Kurikulum Revisi 2026</span>
                        </div>
                        <h1 class="font-heading text-xl sm:text-2xl lg:text-3xl font-extrabold tracking-tight text-white">
                            Ruang Belajar Bahasa Indonesia — Kelas 9 (Revisi 2026)
                        </h1>
                        <p class="text-brand-100 text-xs sm:text-sm mt-1">Platform Belajar Mandiri Interaktif, Bank Soal Adaptif & Evaluasi Otomatis</p>
                    </div>
                </div>

                <!-- Tombol Reset Progres -->
                <div class="self-start md:self-center">
                    <button onclick="requestResetProgress()" class="inline-flex items-center gap-2 px-3.5 py-2 rounded-xl text-xs font-semibold bg-white/10 hover:bg-rose-500/80 text-white border border-white/20 transition shadow-sm">
                        <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15"/></svg>
                        Reset Progres
                    </button>
                </div>
            </div>

            <!-- Dashboard Progres Belajar (Tersimpan Otomatis di localStorage) -->
            <div class="grid grid-cols-1 sm:grid-cols-3 gap-3.5 pt-5">
                <!-- Kartu 1: Persentase Materi Dibaca -->
                <div class="bg-white/10 backdrop-blur-md rounded-2xl p-4 border border-white/15 flex items-center justify-between">
                    <div>
                        <p class="text-xs font-medium text-brand-100 uppercase tracking-wider">Progres Materi</p>
                        <div class="flex items-baseline gap-2 mt-1">
                            <span id="stat-materi-percent" class="font-heading text-2xl font-extrabold text-white">0%</span>
                            <span id="stat-materi-detail" class="text-xs text-brand-200">(0/4 Bab selesai)</span>
                        </div>
                        <div class="w-36 sm:w-40 h-2 bg-brand-900/50 rounded-full mt-2 overflow-hidden">
                            <div id="stat-materi-bar" class="h-full bg-amber-400 rounded-full transition-all duration-500" style="width: 0%"></div>
                        </div>
                    </div>
                    <div class="w-11 h-11 rounded-xl bg-amber-400/20 text-amber-300 flex items-center justify-center shrink-0">
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"/></svg>
                    </div>
                </div>

                <!-- Kartu 2: Nilai Terbaik Ujian -->
                <div class="bg-white/10 backdrop-blur-md rounded-2xl p-4 border border-white/15 flex items-center justify-between">
                    <div>
                        <p class="text-xs font-medium text-brand-100 uppercase tracking-wider">Nilai Terbaik Ujian</p>
                        <div class="flex items-baseline gap-2 mt-1">
                            <span id="stat-best-score" class="font-heading text-2xl font-extrabold text-white">—</span>
                            <span id="stat-best-predicate" class="text-xs text-teal-200 font-medium">Belum ada ujian</span>
                        </div>
                        <p class="text-[11px] text-brand-200 mt-1.5">Skala penilaian 0 – 100</p>
                    </div>
                    <div class="w-11 h-11 rounded-xl bg-tealacc-400/20 text-teal-200 flex items-center justify-center shrink-0">
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 3v4M3 5h4M6 17v4m-2-2h4m5-16l2.286 6.857L21 12l-5.714 2.143L13 21l-2.286-6.857L5 12l5.714-2.143L13 3z"/></svg>
                    </div>
                </div>

                <!-- Kartu 3: Total Latihan Dikerjakan -->
                <div class="bg-white/10 backdrop-blur-md rounded-2xl p-4 border border-white/15 flex items-center justify-between">
                    <div>
                        <p class="text-xs font-medium text-brand-100 uppercase tracking-wider">Total Latihan Dikerjakan</p>
                        <div class="flex items-baseline gap-2 mt-1">
                            <span id="stat-total-attempts" class="font-heading text-2xl font-extrabold text-white">0</span>
                            <span class="text-xs text-brand-200">Sesi Evaluasi</span>
                        </div>
                        <p id="stat-total-questions" class="text-[11px] text-brand-200 mt-1.5">0 butir soal telah dijawab</p>
                    </div>
                    <div class="w-11 h-11 rounded-xl bg-sky-400/20 text-sky-200 flex items-center justify-center shrink-0">
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5H7a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2V7a2 2 0 00-2-2h-2M9 5a2 2 0 002 2h2a2 2 0 002-2M9 5a2 2 0 012-2h2a2 2 0 012 2m-3 7h3m-3 4h3m-6-4h.01M9 16h.01"/></svg>
                    </div>
                </div>
            </div>
        </div>
    </header>

    <!-- Menu Navigasi Tab Utama (Sticky) -->
    <nav class="sticky top-0 z-30 bg-white/95 backdrop-blur-md border-b border-slate-200 shadow-sm">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex overflow-x-auto no-scrollbar gap-2 py-2.5" role="tablist">
                <button onclick="switchMainTab('materi')" id="tab-btn-materi" role="tab" class="main-tab-btn flex items-center gap-2 px-4 py-2.5 rounded-xl text-sm font-bold whitespace-nowrap transition bg-brand-600 text-white shadow-sm">
                    <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 6.253v13m0-13C10.832 5.477 9.246 5 7.5 5S4.168 5.477 3 6.253v13C4.168 18.477 5.754 18 7.5 18s3.332.477 4.5 1.253m0-13C13.168 5.477 14.754 5 16.5 5c1.747 0 3.332.477 4.5 1.253v13C19.832 18.477 18.247 18 16.5 18c-1.746 0-3.332.477-4.5 1.253"/></svg>
                    Materi Pembelajaran
                </button>
                <button onclick="switchMainTab('contoh')" id="tab-btn-contoh" role="tab" class="main-tab-btn flex items-center gap-2 px-4 py-2.5 rounded-xl text-sm font-bold whitespace-nowrap transition text-slate-600 hover:bg-slate-100">
                    <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9.663 17h4.673M12 3v1m6.364 1.636l-.707.707M21 12h-1M4 12H3m3.343-5.657l-.707-.707m2.828 9.9a5 5 0 117.072 0l-.548.547A3.374 3.374 0 0014 18.469V19a2 2 0 11-4 0v-.531c0-.895-.356-1.754-.988-2.386l-.548-.547z"/></svg>
                    Contoh Soal & Pembahasan
                </button>
                <button onclick="switchMainTab('evaluasi')" id="tab-btn-evaluasi" role="tab" class="main-tab-btn flex items-center gap-2 px-4 py-2.5 rounded-xl text-sm font-bold whitespace-nowrap transition text-slate-600 hover:bg-slate-100">
                    <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"/></svg>
                    Bank Soal & Evaluasi
                    <span class="px-2 py-0.5 text-[11px] rounded-full bg-amber-100 text-amber-800 font-extrabold">60 Soal</span>
                </button>
            </div>
        </div>
    </nav>

    <!-- Konten Utama -->
    <main class="flex-grow max-w-6xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-6 sm:py-8">

        <!-- =====================================================================
             SECTION 1: MATERI PEMBELAJARAN (4 BAB REVISI 2026)
             ===================================================================== -->
        <section id="section-materi" class="fade-in">
            <!-- Navigasi Sub-Bab -->
            <div class="mb-6">
                <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-2 mb-4">
                    <div>
                        <h2 class="font-heading text-xl sm:text-2xl font-bold text-slate-900">Modul Materi Pembelajaran Lengkap</h2>
                        <p class="text-sm text-slate-600">Pilih bab di bawah untuk mempelajari konsep, struktur, kaidah kebahasaan, dan contoh penerapannya.</p>
                    </div>
                </div>

                <!-- Tombol Pemilih Bab 1 - 4 -->
                <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3" id="chapter-selector-grid">
                    <!-- Diisi oleh JavaScript -->
                </div>
            </div>

            <!-- Kontainer Isi Materi Bab Aktif -->
            <div id="chapter-content-container" class="bg-white rounded-3xl shadow-sm border border-slate-200/80 overflow-hidden">
                <!-- Diisi oleh JavaScript -->
            </div>
        </section>

        <!-- =====================================================================
             SECTION 2: CONTOH SOAL & PEMBAHASAN BERTAHAP
