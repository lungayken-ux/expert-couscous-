<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kenwell-AI Developer Hub</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Fira+Code:wght@400;500&family=Inter:wght@300;400;500;600;700&display=swap');
        
        body {
            font-family: 'Inter', sans-serif;
            background-color: #0b0f19;
            color: #f3f4f6;
        }

        .code-font {
            font-family: 'Fira Code', monospace;
        }

        .glass-panel {
            background: rgba(17, 24, 39, 0.7);
            backdrop-filter: blur(12px);
            border: 1px solid rgba(255, 255, 255, 0.08);
            border-radius: 1rem;
        }

        .glow-accent-green {
            box-shadow: 0 0 15px rgba(16, 185, 129, 0.2);
        }

        .glow-accent-blue {
            box-shadow: 0 0 15px rgba(59, 130, 246, 0.2);
        }

        /* Custom Scrollbar for Playground and code elements */
        ::-webkit-scrollbar {
            width: 6px;
            height: 6px;
        }
        ::-webkit-scrollbar-track {
            background: rgba(11, 15, 25, 0.5);
        }
        ::-webkit-scrollbar-thumb {
            background: rgba(156, 163, 175, 0.3);
            border-radius: 3px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: rgba(156, 163, 175, 0.5);
        }
    </style>
</head>
<body class="antialiased min-h-screen flex flex-col justify-between">

    <nav class="sticky top-0 z-50 glass-panel mx-4 my-3 px-6 py-4 flex justify-between items-center shadow-lg border-b border-gray-800">
        <div class="flex items-center space-x-3">
            <div class="bg-gradient-to-tr from-emerald-500 to-teal-400 p-2.5 rounded-lg text-gray-950 flex items-center justify-center shadow-md">
                <i class="fa-solid fa-microchip text-lg"></i>
            </div>
            <div>
                <span class="text-xl font-extrabold tracking-tight bg-gradient-to-r from-emerald-400 to-teal-300 bg-clip-text text-transparent">KENWELL-AI</span>
                <span class="text-xs block text-gray-400 font-mono">v1.4.2-LTS</span>
            </div>
        </div>
        
        <div class="hidden md:flex space-x-2 text-sm font-medium">
            <button onclick="switchTab('dashboard')" id="nav-dashboard" class="px-4 py-2 rounded-lg bg-gray-800 text-emerald-400 border border-emerald-500/20 transition-all">
                <i class="fa-solid fa-chart-line mr-2"></i>Dashboard
            </button>
            <button onclick="switchTab('playground')" id="nav-playground" class="px-4 py-2 rounded-lg text-gray-400 hover:text-white hover:bg-gray-800/50 transition-all">
                <i class="fa-solid fa-terminal mr-2"></i>Playground
            </button>
            <button onclick="switchTab('keys')" id="nav-keys" class="px-4 py-2 rounded-lg text-gray-400 hover:text-white hover:bg-gray-800/50 transition-all">
                <i class="fa-solid fa-key mr-2"></i>Token Security
            </button>
            <button onclick="switchTab('docs')" id="nav-docs" class="px-4 py-2 rounded-lg text-gray-400 hover:text-white hover:bg-gray-800/50 transition-all">
                <i class="fa-solid fa-book mr-2"></i>API Reference
            </button>
        </div>

        <div class="flex items-center space-x-4">
            <div class="flex items-center space-x-2 bg-emerald-950/40 border border-emerald-800/30 px-3 py-1.5 rounded-full">
                <span class="h-2.5 w-2.5 rounded-full bg-emerald-400 animate-pulse"></span>
                <span class="text-xs text-emerald-400 font-medium font-mono">Operational</span>
            </div>
        </div>
    </nav>

    <div id="toast" class="fixed bottom-6 right-6 z-50 transform translate-y-10 opacity-0 transition-all duration-300 flex items-center p-4 space-x-3 max-w-sm rounded-lg shadow-xl text-white bg-gray-900 border border-emerald-500/30">
        <div class="bg-emerald-500/10 p-2 rounded-md text-emerald-400">
            <i id="toast-icon" class="fa-solid fa-circle-check"></i>
        </div>
        <div>
            <p id="toast-message" class="text-sm font-medium">Action completed successfully.</p>
        </div>
    </div>

    <main class="flex-grow max-w-7xl mx-auto w-full px-4 py-6">

        <section id="view-dashboard" class="tab-view space-y-8">
            <div class="glass-panel p-8 relative overflow-hidden">
                <div class="absolute -right-16 -top-16 w-64 h-64 bg-emerald-500/10 rounded-full blur-3xl pointer-events-none"></div>
                <div class="absolute -left-16 -bottom-16 w-64 h-64 bg-blue-500/10 rounded
