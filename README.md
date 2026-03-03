<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>POV: Immersive Experience</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,400;0,600;1,400&family=Inter:wght@300;400;500&display=swap" rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: 'Inter', sans-serif;
            background: #0a0a0a;
            color: #e5e5e5;
            overflow-x: hidden;
        }
        
        .serif {
            font-family: 'Cormorant Garamond', serif;
        }
        
        /* Grain overlay */
        .grain {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 50;
            opacity: 0.03;
            background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 200 200' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noiseFilter'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noiseFilter)'/%3E%3C/svg%3E");
        }
        
        /* Vignette */
        .vignette {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 40;
            background: radial-gradient(circle, transparent 50%, rgba(0,0,0,0.8) 100%);
        }
        
        /* Smooth transitions */
        .fade-enter {
            opacity: 0;
            transform: scale(1.1);
        }
        .fade-enter-active {
            opacity: 1;
            transform: scale(1);
            transition: opacity 1.2s ease-out, transform 1.5s ease-out;
        }
        .fade-exit {
            opacity: 1;
            transform: scale(1);
        }
        .fade-exit-active {
            opacity: 0;
            transform: scale(0.95);
            transition: opacity 0.8s ease-in, transform 1s ease-in;
        }
        
        /* Breathing animation for immersion */
        @keyframes breathe {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.02); }
        }
        .breathing {
            animation: breathe 8s ease-in-out infinite;
        }
        
        /* Floating particles */
        .particle {
            position: absolute;
            background: rgba(255,255,255,0.3);
            border-radius: 50%;
            pointer-events: none;
            animation: float 20s infinite linear;
        }
        @keyframes float {
            0% { transform: translateY(100vh) translateX(0); opacity: 0; }
            10% { opacity: 1; }
            90% { opacity: 1; }
            100% { transform: translateY(-100vh) translateX(100px); opacity: 0; }
        }
        
        /* Custom scrollbar */
        ::-webkit-scrollbar {
            width: 6px;
        }
        ::-webkit-scrollbar-track {
            background: #0a0a0a;
        }
        ::-webkit-scrollbar-thumb {
            background: #333;
            border-radius: 3px;
        }
        
        /* Glassmorphism */
        .glass {
            background: rgba(255, 255, 255, 0.03);
            backdrop-filter: blur(10px);
            border: 1px solid rgba(255, 255, 255, 0.1);
        }
        
        /* Text reveal */
        .reveal-text {
            clip-path: polygon(0 0, 100% 0, 100% 100%, 0% 100%);
        }
        
        /* Scenario cards hover */
        .scenario-card {
            transition: all 0.5s cubic-bezier(0.4, 0, 0.2, 1);
        }
        .scenario-card:hover {
            transform: translateY(-8px);
        }
        .scenario-card:hover .card-overlay {
            opacity: 0.4;
        }
        
        /* Audio visualizer bars */
        .audio-bar {
            width: 3px;
            background: linear-gradient(to top, rgba(255,255,255,0.8), transparent);
            animation: audioWave 1.2s ease-in-out infinite;
        }
        @keyframes audioWave {
            0%, 100% { height: 10px; opacity: 0.3; }
            50% { height: 40px; opacity: 1; }
        }
        
        /* Typewriter cursor */
        .cursor {
            display: inline-block;
            width: 2px;
            height: 1.2em;
            background: currentColor;
            margin-left: 2px;
            animation: blink 1s infinite;
        }
        @keyframes blink {
            0%, 50% { opacity: 1; }
            51%, 100% { opacity: 0; }
        }
    </style>
</head>
<body class="antialiased selection:bg-white selection:text-black">

    <!-- Atmospheric overlays -->
    <div class="grain"></div>
    <div class="vignette"></div>
    
    <!-- Ambient particles container -->
    <div id="particles" class="fixed inset-0 pointer-events-none z-30"></div>

    <!-- Navigation -->
    <nav class="fixed top-0 w-full z-50 px-6 py-6 flex justify-between items-center mix-blend-difference">
        <div class="text-sm tracking-[0.3em] uppercase font-light opacity-80 hover:opacity-100 transition-opacity cursor-pointer">
            POV: Experience
        </div>
        <div class="flex gap-6 text-xs tracking-widest uppercase">
            <button onclick="toggleAudio()" class="hover:text-white/60 transition-colors flex items-center gap-2">
                <span id="audio-indicator">Sound Off</span>
                <div class="flex gap-0.5 h-4 items-end" id="visualizer" style="opacity: 0.3;">
                    <div class="audio-bar" style="animation-delay: 0s;"></div>
                    <div class="audio-bar" style="animation-delay: 0.1s;"></div>
                    <div class="audio-bar" style="animation-delay: 0.2s;"></div>
                    <div class="audio-bar" style="animation-delay: 0.3s;"></div>
                </div>
            </button>
        </div>
    </nav>

    <!-- Main Content -->
    <main class="relative z-10">
        
        <!-- Hero Section -->
        <section id="hero" class="h-screen flex flex-col justify-center items-center relative overflow-hidden">
            <div class="absolute inset-0 z-0">
                <div class="absolute inset-0 bg-gradient-to-b from-transparent via-transparent to-[#0a0a0a]"></div>
                <img src="https://images.unsplash.com/photo-1519681393784-d120267933ba?q=80&w=2070&auto=format&fit=crop" 
                     class="w-full h-full object-cover opacity-40 breathing" 
                     alt="Atmospheric background">
            </div>
            
            <div class="relative z-10 text-center px-6 max-w-4xl mx-auto">
                <p class="text-xs tracking-[0.4em] uppercase mb-6 opacity-60">Immersive Storytelling</p>
                <h1 class="serif text-6xl md:text-8xl lg:text-9xl leading-none mb-8 italic font-light">
                    You are here
                </h1>
                <p class="text-sm md:text-base opacity-70 max-w-lg mx-auto leading-relaxed font-light mb-12">
                    Step into moments. Experience perspectives. Feel the atmosphere without a word spoken.
                </p>
                <button onclick="scrollToScenarios()" 
                        class="group relative px-8 py-4 border border-white/20 rounded-full overflow-hidden transition-all hover:border-white/50">
                    <span class="relative z-10 text-xs tracking-[0.3em] uppercase">Enter Experience</span>
                    <div class="absolute inset-0 bg-white/5 transform scale-x-0 group-hover:scale-x-100 transition-transform origin-left duration-500"></div>
                </button>
            </div>
            
            <div class="absolute bottom-10 left-1/2 transform -translate-x-1/2 animate-bounce opacity-30">
                <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1">
                    <path d="M12 5v14M19 12l-7 7-7-7"/>
                </svg>
            </div>
        </section>

        <!-- Scenarios Grid -->
        <section id="scenarios" class="min-h-screen py-24 px-6 relative">
            <div class="max-w-7xl mx-auto">
                <div class="mb-20 text-center">
                    <h2 class="serif text-4xl md:text-5xl italic mb-4">Choose your perspective</h2>
                    <p class="text-sm opacity-50 tracking-widest uppercase">Select an immersive scenario</p>
                </div>

                <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
                    
                    <!-- Scenario 1: Rainy Cafe -->
                    <div class="scenario-card group relative h-[500px] rounded-2xl overflow-hidden cursor-pointer" onclick="enterScenario('cafe')">
                        <img src="https://images.unsplash.com/photo-1509042239860-f550ce710b93?q=80&w=1000&auto=format&fit=crop" 
                             class="absolute inset-0 w-full h-full object-cover transition-transform duration-700 group-hover:scale-110" 
                             alt="Rainy Cafe">
                        <div class="card-overlay absolute inset-0 bg-black/60 transition-opacity duration-500"></div>
                        <div class="absolute inset-0 p-8 flex flex-col justify-end z-10">
                            <span class="text-xs tracking-[0.3em] uppercase mb-2 opacity-60">Urban</span>
                            <h3 class="serif text-3xl italic mb-2">The Rainy Cafe</h3>
                            <p class="text-sm opacity-70 font-light">You're a barista on a Sunday morning. Steam. Steam rises. Rain hits the window. The world slows down.</p>
                            <div class="mt-6 flex items-center gap-2 text-xs tracking-widest uppercase opacity-0 group-hover:opacity-100 transition-opacity transform translate-y-4 group-hover:translate-y-0 duration-500">
                                <span>Enter POV</span>
                                <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
                                    <path d="M5 12h14M12 5l7 7-7 7"/>
                                </svg>
                            </div>
                        </div>
                    </div>

                    <!-- Scenario 2: Cabin Morning -->
                    <div class="scenario-card group relative h-[500px] rounded-2xl overflow-hidden cursor-pointer" onclick="enterScenario('cabin')">
                        <img src="https://images.unsplash.com/photo-1449156493391-d2cfa28e468b?q=80&w=1000&auto=format&fit=crop" 
                             class="absolute inset-0 w-full h-full object-cover transition-transform duration-700 group-hover:scale-110" 
                             alt="Cabin Morning">
                        <div class="card-overlay absolute inset-0 bg-black/60 transition-opacity duration-500"></div>
                        <div class="absolute inset-0 p-8 flex flex-col justify-end z-10">
                            <span class="text-xs tracking-[0.3em] uppercase mb-2 opacity-60">Nature</span>
                            <h3 class="serif text-3xl italic mb-2">Cabin in the Woods</h3>
                            <p class="text-sm opacity-70 font-light">Wake up to frost on the windows. Coffee brewing. A fire crackling. Silence surrounds you.</p>
                            <div class="mt-6 flex items-center gap-2 text-xs tracking-widest uppercase opacity-0 group-hover:opacity-100 transition-opacity transform translate-y-4 group-hover:translate-y-0 duration-500">
                                <span>Enter POV</span>
                                <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
                                    <path d="M5 12h14M12 5l7 7-7 7"/>
                                </svg>
                            </div>
                        </div>
                    </div>

                    <!-- Scenario 3: Night Drive -->
                    <div class="scenario-card group relative h-[500px] rounded-2xl overflow-hidden cursor-pointer" onclick="enterScenario('drive')">
                        <img src="https://images.unsplash.com/photo-1492144534655-ae79c964c9d7?q=80&w=1000&auto=format&fit=crop" 
                             class="absolute inset-0 w-full h-full object-cover transition-transform duration-700 group-hover:scale-110" 
                             alt="Night Drive">
                        <div class="card-overlay absolute inset-0 bg-black/60 transition-opacity duration-500"></div>
                        <div class="absolute inset-0 p-8 flex flex-col justify-end z-10">
                            <span class="text-xs tracking-[0.3em] uppercase mb-2 opacity-60">Motion</span>
                            <h3 class="serif text-3xl italic mb-2">Midnight Drive</h3>
                            <p class="text-sm opacity-70 font-light">City lights blur past. Synthwave on the stereo. The open road at 2 AM. Just you and the night.</p>
                            <div class="mt-6 flex items-center gap-2 text-xs tracking-widest uppercase opacity-0 group-hover:opacity-100 transition-opacity transform translate-y-4 group-hover:translate-y-0 duration-500">
                                <span>Enter POV</span>
                                <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
                                    <path d="M5 12h14M12 5l7 7-7 7"/>
                                </svg>
                            </div>
                        </div>
                    </div>

                    <!-- Scenario 4: Library -->
                    <div class="scenario-card group relative h-[500px] rounded-2xl overflow-hidden cursor-pointer" onclick="enterScenario('library')">
                        <img src="https://images.unsplash.com/photo-1507842217343-583bb7270b66?q=80&w=1000&auto=format&fit=crop" 
                             class="absolute inset-0 w-full h-full object-cover transition-transform duration-700 group-hover:scale-110" 
                             alt="Library">
                        <div class="card-overlay absolute inset-0 bg-black/60 transition-opacity duration-500"></div>
                        <div class="absolute inset-0 p-8 flex flex-col justify-end z-10">
                            <span class="text-xs tracking-[0.3em] uppercase mb-2 opacity-60">Study</span>
                            <h3 class="serif text-3xl italic mb-2">Ancient Library</h3>
                            <p class="text-sm opacity-70 font-light">Dust motes in sunbeams. Pages turning. The weight of centuries in leather and paper.</p>
                            <div class="mt-6 flex items-center gap-2 text-xs tracking-widest uppercase opacity-0 group-hover:opacity-100 transition-opacity transform translate-y-4 group-hover:translate-y-0 duration-500">
                                <span>Enter POV</span>
                                <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
                                    <path d="M5 12h14M12 5l7 7-7 7"/>
                                </svg>
                            </div>
                        </div>
                    </div>

                    <!-- Scenario 5: Beach Dawn -->
                    <div class="scenario-card group relative h-[500px] rounded-2xl overflow-hidden cursor-pointer" onclick="enterScenario('beach')">
                        <img src="https://images.unsplash.com/photo-1507525428034-b723cf961d3e?q=80&w=1000&auto=format&fit=crop" 
                             class="absolute inset-0 w-full h-full object-cover transition-transform duration-700 group-hover:scale-110" 
                             alt="Beach">
                        <div class="card-overlay absolute inset-0 bg-black/60 transition-opacity duration-500"></div>
                        <div class="absolute inset-0 p-8 flex flex-col justify-end z-10">
                            <span class="text-xs tracking-[0.3em] uppercase mb-2 opacity-60">Coastal</span>
                            <h3 class="serif text-3xl italic mb-2">Solitude at Dawn</h3>
                            <p class="text-sm opacity-70 font-light">Waves rhythmically breaking. Sand between your toes. The horizon blurs sea and sky.</p>
                            <div class="mt-6 flex items-center gap-2 text-xs tracking-widest uppercase opacity-0 group-hover:opacity-100 transition-opacity transform translate-y-4 group-hover:translate-y-0 duration-500">
                                <span>Enter POV</span>
                                <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
                                    <path d="M5 12h14M12 5l7 7-7 7"/>
                                </svg>
                            </div>
                        </div>
                    </div>

                    <!-- Scenario 6: Tokyo Night -->
                    <div class="scenario-card group relative h-[500px] rounded-2xl overflow-hidden cursor-pointer" onclick="enterScenario('tokyo')">
                        <img src="https://images.unsplash.com/photo-1540959733332-eab4deabeeaf?q=80&w=1000&auto=format&fit=crop" 
                             class="absolute inset-0 w-full h-full object-cover transition-transform duration-700 group-hover:scale-110" 
                             alt="Tokyo">
                        <div class="card-overlay absolute inset-0 bg-black/60 transition-opacity duration-500"></div>
                        <div class="absolute inset-0 p-8 flex flex-col justify-end z-10">
                            <span class="text-xs tracking-[0.3em] uppercase mb-2 opacity-60">Urban</span>
                            <h3 class="serif text-3xl italic mb-2">Neon Tokyo</h3>
                            <p class="text-sm opacity-70 font-light">Rain-slicked streets reflecting neon. The hum of a convenience store. A million stories passing by.</p>
                            <div class="mt-6 flex items-center gap-2 text-xs tracking-widest uppercase opacity-0 group-hover:opacity-100 transition-opacity transform translate-y-4 group-hover:translate-y-0 duration-500">
                                <span>Enter POV</span>
                                <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
                                    <path d="M5 12h14M12 5l7 7-7 7"/>
                                </svg>
                            </div>
                        </div>
                    </div>

                </div>
            </div>
        </section>

        <!-- Immersive Viewer Modal -->
        <div id="viewer" class="fixed inset-0 z-[100] bg-black hidden opacity-0 transition-opacity duration-1000">
            <!-- Dynamic Background -->
            <div id="viewer-bg" class="absolute inset-0">
                <img id="viewer-image" src="" class="w-full h-full object-cover opacity-60 breathing" alt="">
                <div class="absolute inset-0 bg-gradient-to-t from-black via-transparent to-black/50"></div>
            </div>

            <!-- Content Overlay -->
            <div class="relative z-10 h-full flex flex-col justify-between p-8 md:p-16">
                
                <!-- Header -->
                <div class="flex justify-between items-start">
                    <div>
                        <span id="viewer-category" class="text-xs tracking-[0.4em] uppercase opacity-60 block mb-2"></span>
                        <h2 id="viewer-title" class="serif text-4xl md:text-6xl italic"></h2>
                    </div>
                    <button onclick="exitScenario()" class="group p-4 rounded-full border border-white/20 hover:bg-white/10 transition-all">
                        <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" class="group-hover:rotate-90 transition-transform duration-500">
                            <path d="M18 6L6 18M6 6l12 12"/>
                        </svg>
                    </button>
                </div>

                <!-- Center Experience -->
                <div class="flex-1 flex items-center justify-center">
                    <div class="text-center max-w-2xl">
                        <div id="typewriter" class="serif text-2xl md:text-4xl italic leading-relaxed opacity-90 min-h-[120px]"></div>
                        <span class="cursor"></span>
                    </div>
                </div>

                <!-- Controls & Atmosphere -->
                <div class="glass rounded-2xl p-6 md:p-8 max-w-2xl mx-auto w-full">
                    <div class="flex flex-col md:flex-row items-center justify-between gap-6">
                        
                        <!-- Atmosphere Controls -->
                        <div class="flex items-center gap-4">
                            <span class="text-xs tracking-widest uppercase opacity-60">Atmosphere</span>
                            <div class="flex gap-2">
                                <button onclick="setMood('calm')" class="px-4 py-2 rounded-full border border-white/20 text-xs hover:bg-white/10 transition-all">Calm</button>
                                <button onclick="setMood('intense')" class="px-4 py-2 rounded-full border border-white/20 text-xs hover:bg-white/10 transition-all">Intense</button>
                                <button onclick="setMood('mysterious')" class="px-4 py-2 rounded-full border border-white/20 text-xs hover:bg-white/10 transition-all">Mysterious</button>
                            </div>
                        </div>

                        <!-- Playback -->
                        <div class="flex items-center gap-4">
                            <button onclick="togglePlayback()" id="play-btn" class="w-12 h-12 rounded-full bg-white text-black flex items-center justify-center hover:scale-110 transition-transform">
                                <svg width="20" height="20" viewBox="0 0 24 24" fill="currentColor">
                                    <path d="M8 5v14l11-7z"/>
                                </svg>
                            </button>
                            <div class="h-1 w-32 bg-white/20 rounded-full overflow-hidden">
                                <div id="progress" class="h-full bg-white/60 w-0 transition-all duration-[10000ms] ease-linear"></div>
                            </div>
                        </div>
                    </div>

                    <!-- Sensory Details -->
                    <div class="mt-6 pt-6 border-t border-white/10 grid grid-cols-3 gap-4 text-center">
                        <div>
                            <span class="block text-xs opacity-40 uppercase tracking-widest mb-1">Sound</span>
                            <span id="detail-sound" class="text-sm font-light"></span>
                        </div>
                        <div>
                            <span class="block text-xs opacity-40 uppercase tracking-widest mb-1">Temperature</span>
                            <span id="detail-temp" class="text-sm font-light"></span>
                        </div>
                        <div>
                            <span class="block text-xs opacity-40 uppercase tracking-widest mb-1">Time</span>
                            <span id="detail-time" class="text-sm font-light"></span>
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <!-- Footer -->
        <footer class="py-12 px-6 border-t border-white/10 mt-24">
            <div class="max-w-7xl mx-auto flex flex-col md:flex-row justify-between items-center gap-6">
                <div class="text-xs opacity-40 tracking-widest uppercase">
                    POV: Immersive Experience © 2025
                </div>
                <div class="flex gap-8 text-xs opacity-60">
                    <span class="hover:text-white transition-colors cursor-pointer">About</span>
                    <span class="hover:text-white transition-colors cursor-pointer">Soundscapes</span>
                    <span class="hover:text-white transition-colors cursor-pointer">Create</span>
                </div>
            </div>
        </footer>

    </main>

    <script>
        // Scenario Data
        const scenarios = {
            cafe: {
                title: "The Rainy Cafe",
                category: "Urban Solitude",
                image: "https://images.unsplash.com/photo-1509042239860-f550ce710b93?q=80&w=2070&auto=format&fit=crop",
                text: "The espresso machine hisses. Rain creates rivulets on the glass. You wipe the steam from your glasses and watch the world blur into watercolor...",
                sound: "Rain & Steam",
                temp: "Warm 72°F",
                time: "7:00 AM",
                mood: "calm"
            },
            cabin: {
                title: "Cabin in the Woods",
                category: "Winter Morning",
                image: "https://images.unsplash.com/photo-1449156493391-d2cfa28e468b?q=80&w=2070&auto=format&fit=crop",
                text: "Frost feathers the windowpane. The fire pops. Your coffee tastes like pine and smoke. Outside, snow buries the pines in silence...",
                sound: "Crackling Fire",
                temp: "Cold 34°F",
                time: "6:30 AM",
                mood: "calm"
            },
            drive: {
                title: "Midnight Drive",
                category: "Urban Motion",
                image: "https://images.unsplash.com/photo-1492144534655-ae79c964c9d7?q=80&w=2070&auto=format&fit=crop",
                text: "Streetlights strobe across the dashboard. The engine hums a low frequency. You don't know where you're going, and for the first time, that's perfect...",
                sound: "Engine & Synth",
                temp: "Cool 58°F",
                time: "2:15 AM",
                mood: "intense"
            },
            library: {
                title: "Ancient Library",
                category: "Timeless Quiet",
                image: "https://images.unsplash.com/photo-1507842217343-583bb7270b66?q=80&w=2070&auto=format&fit=crop",
                text: "Dust motes dance in the sunbeam. The smell of vanilla and decay. A page turns somewhere in the stacks, sounding like a sigh...",
                sound: "Pages & Silence",
                temp: "Cool 65°F",
                time: "3:00 PM",
                mood: "mysterious"
            },
            beach: {
                title: "Solitude at Dawn",
                category: "Coastal Peace",
                image: "https://images.unsplash.com/photo-1507525428034-b723cf961d3e?q=80&w=2070&auto=format&fit=crop",
                text: "The tide erases your footprints. Salt on your lips. The horizon bleeds pink and gold. You are temporary, and that feels like freedom...",
                sound: "Waves & Wind",
                temp: "Mild 68°F",
                time: "5:45 AM",
                mood: "calm"
            },
            tokyo: {
                title: "Neon Tokyo",
                category: "Cyberpunk Night",
                image: "https://images.unsplash.com/photo-1540959733332-eab4deabeeaf?q=80&w=2070&auto=format&fit=crop",
                text: "Neon reflects in puddles. Vending machines hum. The smell of ramen and rain. You are alone in a crowd of a million stories...",
                sound: "City Hum & Rain",
                temp: "Mild 64°F",
                time: "11:30 PM",
                mood: "intense"
            }
        };

        let currentScenario = null;
        let isPlaying = false;
        let audioEnabled = false;
        let typewriterInterval;

        // Initialize particles
        function createParticles() {
            const container = document.getElementById('particles');
            for (let i = 0; i < 20; i++) {
                const particle = document.createElement('div');
                particle.className = 'particle';
                particle.style.width = Math.random() * 4 + 'px';
                particle.style.height = particle.style.width;
                particle.style.left = Math.random() * 100 + '%';
                particle.style.animationDelay = Math.random() * 20 + 's';
                particle.style.animationDuration = (Math.random() * 20 + 20) + 's';
                container.appendChild(particle);
            }
        }

        // Scroll to scenarios
        function scrollToScenarios() {
            document.getElementById('scenarios').scrollIntoView({ behavior: 'smooth' });
        }

        // Enter Scenario
        function enterScenario(id) {
            currentScenario = scenarios[id];
            const viewer = document.getElementById('viewer');
            const img = document.getElementById('viewer-image');
            
            // Set content
            document.getElementById('viewer-title').textContent = currentScenario.title;
            document.getElementById('viewer-category').textContent = currentScenario.category;
            img.src = currentScenario.image;
            document.getElementById('detail-sound').textContent = currentScenario.sound;
            document.getElementById('detail-temp').textContent = currentScenario.temp;
            document.getElementById('detail-time').textContent = currentScenario.time;
            
            // Show viewer
            viewer.classList.remove('hidden');
            setTimeout(() => {
                viewer.classList.remove('opacity-0');
                startTypewriter(currentScenario.text);
                if (audioEnabled) simulateAudio();
            }, 100);
            
            // Start progress
            setTimeout(() => {
                document.getElementById('progress').style.width = '100%';
            }, 500);
        }

        // Exit Scenario
        function exitScenario() {
            const viewer = document.getElementById('viewer');
            viewer.classList.add('opacity-0');
            setTimeout(() => {
                viewer.classList.add('hidden');
                document.getElementById('progress').style.width = '0';
                clearInterval(typewriterInterval);
                document.getElementById('typewriter').textContent = '';
            }, 1000);
        }

        // Typewriter Effect
        function startTypewriter(text) {
            const element = document.getElementById('typewriter');
            element.textContent = '';
            let i = 0;
            
            clearInterval(typewriterInterval);
            typewriterInterval = setInterval(() => {
                if (i < text.length) {
                    element.textContent += text.charAt(i);
                    i++;
                } else {
                    clearInterval(typewriterInterval);
                }
            }, 50);
        }

        // Toggle Audio
        function toggleAudio() {
            audioEnabled = !audioEnabled;
            const indicator = document.getElementById('audio-indicator');
            const visualizer = document.getElementById('visualizer');
            
            if (audioEnabled) {
                indicator.textContent = 'Sound On';
                visualizer.style.opacity = '1';
                if (currentScenario) simulateAudio();
            } else {
                indicator.textContent = 'Sound Off';
                visualizer.style.opacity = '0.3';
            }
        }

        // Simulate Audio Visualizer
        function simulateAudio() {
            const bars = document.querySelectorAll('.audio-bar');
            bars.forEach((bar, index) => {
                bar.style.animationDuration = (0.8 + Math.random() * 0.5) + 's';
            });
        }

        // Toggle Playback
        function togglePlayback() {
            isPlaying = !isPlaying;
            const btn = document.getElementById('play-btn');
            if (isPlaying) {
                btn.innerHTML = `<svg width="20" height="20" viewBox="0 0 24 24" fill="currentColor"><rect x="6" y="4" width="4" height="16"/><rect x="14" y="4" width="4" height="16"/></svg>`;
            } else {
                btn.innerHTML = `<svg width="20" height="20" viewBox="0 0 24 24" fill="currentColor"><path d="M8 5v14l11-7z"/></svg>`;
            }
        }

        // Set Mood
        function setMood(mood) {
            const img = document.getElementById('viewer-image');
            const filters = {
                calm: 'brightness(0.8) saturate(0.9)',
                intense: 'contrast(1.2) brightness(0.7) saturate(1.3)',
                mysterious: 'brightness(0.6) contrast(1.1) sepia(0.3)'
            };
            img.style.filter = filters[mood];
            img.style.transition = 'filter 1s ease';
        }

        // Initialize
        window.addEventListener('load', () => {
            createParticles();
        });

        // Keyboard shortcuts
        document.addEventListener('keydown', (e) => {
            if (e.key === 'Escape') exitScenario();
            if (e.key === ' ') {
                e.preventDefault();
                togglePlayback();
            }
        });
    </script>
</body>
</html>
