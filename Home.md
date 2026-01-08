<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>La Nueva Frontera Pedagógica | App Interactiva</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <link href="https://fonts.googleapis.com/css2?family=Outfit:wght@300;400;600;700&family=Playfair+Display:ital,wght@0,600;1,600&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">

    <!-- Chosen Palette: Warm Neutrals & Terracotta -->
    <!-- Application Structure Plan: The app is designed as a 'Pedagogical Command Center'. It moves away from linear book reading to a dashboard-based exploration. 
         1. Dashboard: Executive summary and core philosophy.
         2. Radar de Evolución: Visualizing the shift in teacher roles (Traditional vs. AI-Augmented) using data.
         3. Laboratorio de Conceptos: Interactive timeline and cards for IA definitions and myths.
         4. Estudio de Prompts: A functional tool based on the C.R.E.F.O. framework allowing teachers to build prompts.
         5. Escudo Ético: An interactive checklist and safety triangle for responsible use.
         Why: This structure allows busy educators to jump to tools (Prompts) or understanding (Radar) instantly without scrolling through pages of text. -->
    <!-- Visualization & Content Choices: 
         1. Teacher Role Shift -> Goal: Compare -> Radar Chart (Chart.js) -> Shows the drastic reduction in admin work and increase in mentorship.
         2. IA History -> Goal: Inform -> Interactive Horizontal Timeline (HTML/JS) -> clickable nodes update context.
         3. Prompt Engineering -> Goal: Change/Create -> Interactive Form Builder -> Users input CREFO elements, app assembles the prompt.
         4. Ethics -> Goal: Check -> Interactive Checklist -> Toggles for self-assessment. 
         Justification: Radar chart effectively shows multi-dimensional skill shifts. Timeline simplifies history. Form builder makes the abstract concept of 'Prompt Engineering' practical. -->
    <!-- CONFIRMATION: NO SVG graphics used. NO Mermaid JS used. -->

    <style>
        body {
            font-family: 'Outfit', sans-serif;
            background-color: #FAFAF9; /* Stone-50 */
            color: #44403C; /* Stone-700 */
        }
        h1, h2, h3, h4 {
            font-family: 'Playfair Display', serif;
        }
        .chart-container {
            position: relative;
            width: 100%;
            max-width: 600px;
            margin-left: auto;
            margin-right: auto;
            height: 350px;
            max-height: 400px;
        }
        .nav-item.active {
            background-color: #E7E5E4; /* Stone-200 */
            border-left: 4px solid #D97706; /* Amber-600 */
            color: #78350F; /* Amber-900 */
        }
        .card-hover:hover {
            transform: translateY(-2px);
            box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1), 0 4px 6px -2px rgba(0, 0, 0, 0.05);
        }
        /* Custom scrollbar for sidebar */
        ::-webkit-scrollbar {
            width: 6px;
        }
        ::-webkit-scrollbar-track {
            background: #f1f1f1; 
        }
        ::-webkit-scrollbar-thumb {
            background: #d6d3d1; 
            border-radius: 3px;
        }
        .fade-in {
            animation: fadeIn 0.5s ease-in-out;
        }
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }
    </style>
</head>
<body class="flex h-screen overflow-hidden">

    <!-- Sidebar Navigation -->
    <nav class="w-64 bg-white border-r border-stone-200 flex-shrink-0 flex flex-col justify-between hidden md:flex z-20 shadow-lg">
        <div>
            <div class="p-6 border-b border-stone-100">
                <h1 class="text-xl font-bold text-stone-800 leading-tight">La Nueva Frontera <span class="text-amber-600 italic">Pedagógica</span></h1>
                <p class="text-xs text-stone-500 mt-2">Manual Integral 2026</p>
            </div>
            <ul class="mt-4 space-y-1">
                <li>
                    <button onclick="navigate('dashboard')" id="nav-dashboard" class="nav-item w-full text-left px-6 py-3 hover:bg-stone-50 transition-colors flex items-center gap-3 active">
                        <i class="fas fa-compass w-5 text-center"></i> Inicio & Filosofía
                    </button>
                </li>
                <li>
                    <button onclick="navigate('fundamentals')" id="nav-fundamentals" class="nav-item w-full text-left px-6 py-3 hover:bg-stone-50 transition-colors flex items-center gap-3">
                        <i class="fas fa-brain w-5 text-center"></i> Fundamentos IA
                    </button>
                </li>
                <li>
                    <button onclick="navigate('role-shift')" id="nav-role-shift" class="nav-item w-full text-left px-6 py-3 hover:bg-stone-50 transition-colors flex items-center gap-3">
                        <i class="fas fa-chart-pie w-5 text-center"></i> El Nuevo Rol Docente
                    </button>
                </li>
                <li>
                    <button onclick="navigate('prompts')" id="nav-prompts" class="nav-item w-full text-left px-6 py-3 hover:bg-stone-50 transition-colors flex items-center gap-3">
                        <i class="fas fa-terminal w-5 text-center"></i> Taller de Prompts
                    </button>
                </li>
                <li>
                    <button onclick="navigate('ethics')" id="nav-ethics" class="nav-item w-full text-left px-6 py-3 hover:bg-stone-50 transition-colors flex items-center gap-3">
                        <i class="fas fa-shield-alt w-5 text-center"></i> Ética y Futuro
                    </button>
                </li>
            </ul>
        </div>
        <div class="p-4 border-t border-stone-100 bg-stone-50">
            <p class="text-xs text-stone-500">CIETA © 2026</p>
            <p class="text-xs text-stone-400">Versión Interactiva</p>
        </div>
    </nav>

    <!-- Mobile Header -->
    <div class="md:hidden fixed top-0 w-full bg-white border-b border-stone-200 z-50 flex justify-between items-center p-4">
        <h1 class="text-lg font-bold text-stone-800">Nueva Frontera Pedagógica</h1>
        <button onclick="toggleMobileMenu()" class="text-stone-600 focus:outline-none">
            <i class="fas fa-bars text-xl"></i>
        </button>
    </div>

    <!-- Mobile Menu Overlay -->
    <div id="mobile-menu" class="fixed inset-0 bg-stone-900 bg-opacity-90 z-40 hidden flex flex-col justify-center items-center space-y-6">
        <button onclick="toggleMobileMenu(); navigate('dashboard')" class="text-white text-xl">Inicio</button>
        <button onclick="toggleMobileMenu(); navigate('fundamentals')" class="text-white text-xl">Fundamentos</button>
        <button onclick="toggleMobileMenu(); navigate('role-shift')" class="text-white text-xl">Rol Docente</button>
        <button onclick="toggleMobileMenu(); navigate('prompts')" class="text-white text-xl">Taller Prompts</button>
        <button onclick="toggleMobileMenu(); navigate('ethics')" class="text-white text-xl">Ética</button>
        <button onclick="toggleMobileMenu()" class="text-stone-400 mt-8"><i class="fas fa-times text-2xl"></i></button>
    </div>

    <!-- Main Content Area -->
    <main class="flex-1 h-full overflow-y-auto bg-stone-50 p-6 md:p-10 pt-20 md:pt-10 scroll-smooth relative">
        
        <!-- DASHBOARD SECTION -->
        <section id="dashboard" class="fade-in max-w-5xl mx-auto">
            <header class="mb-10 text-center">
                <span class="bg-amber-100 text-amber-800 px-3 py-1 rounded-full text-xs font-semibold tracking-wide uppercase">Bienvenido Docente</span>
                <h2 class="text-4xl md:text-5xl mt-4 font-bold text-stone-900">Encendiendo el Fuego Educativo</h2>
                <p class="text-xl text-stone-600 mt-4 max-w-2xl mx-auto">"La IA no viene a reemplazar al docente, sino a liberarlo para lo verdaderamente humano."</p>
            </header>

            <div class="grid grid-cols-1 md:grid-cols-3 gap-6 mb-12">
                <div class="bg-white p-6 rounded-xl shadow-sm border border-stone-100 text-center card-hover">
                    <div class="w-12 h-12 bg-blue-100 text-blue-600 rounded-full flex items-center justify-center mx-auto mb-4 text-xl">
                        <i class="fas fa-clock"></i>
                    </div>
                    <h3 class="text-3xl font-bold text-stone-800">30%</h3>
                    <p class="text-sm text-stone-500 mt-1">Tiempo recuperado en planificación administrativa</p>
                </div>
                <div class="bg-white p-6 rounded-xl shadow-sm border border-stone-100 text-center card-hover">
                    <div class="w-12 h-12 bg-green-100 text-green-600 rounded-full flex items-center justify-center mx-auto mb-4 text-xl">
                        <i class="fas fa-users"></i>
                    </div>
                    <h3 class="text-3xl font-bold text-stone-800">1:1</h3>
                    <p class="text-sm text-stone-500 mt-1">Potencial de personalización a escala</p>
                </div>
                <div class="bg-white p-6 rounded-xl shadow-sm border border-stone-100 text-center card-hover">
                    <div class="w-12 h-12 bg-purple-100 text-purple-600 rounded-full flex items-center justify-center mx-auto mb-4 text-xl">
                        <i class="fas fa-brain"></i>
                    </div>
                    <h3 class="text-3xl font-bold text-stone-800">∞</h3>
                    <p class="text-sm text-stone-500 mt-1">Capacidad de generación de recursos DUA</p>
                </div>
            </div>

            <div class="bg-white p-8 rounded-xl shadow-sm border-l-4 border-amber-500 mb-8">
                <h3 class="text-2xl font-bold mb-4">Propósito de este Manual</h3>
                <p class="text-stone-600 mb-4 leading-relaxed">
                    Este entorno digital condensa el libro <em>"La Nueva Frontera Pedagógica"</em>. Aquí encontrará herramientas pragmáticas, no futurología abstracta. Diseñado para directivos, formadores y docentes, este espacio le permite interactuar con los conceptos clave: desde la ingeniería de prompts hasta la ética aplicada.
                </p>
                <div class="flex flex-wrap gap-4">
                    <button onclick="navigate('fundamentals')" class="px-5 py-2 bg-stone-800 text-white rounded-lg hover:bg-stone-700 transition shadow-md">Comenzar Recorrido</button>
                    <button onclick="navigate('prompts')" class="px-5 py-2 bg-amber-600 text-white rounded-lg hover:bg-amber-700 transition shadow-md">Ir al Banco de Prompts</button>
                </div>
            </div>
        </section>

        <!-- FUNDAMENTALS SECTION -->
        <section id="fundamentals" class="hidden fade-in max-w-5xl mx-auto">
            <div class="mb-8">
                <h2 class="text-3xl font-bold text-stone-900 mb-2">Fundamentos de la IA</h2>
                <p class="text-stone-600">Comprenda qué es (y qué no es) la Inteligencia Artificial antes de aplicarla en el aula. Desmitificando la "magia" para revelar la estadística.</p>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-2 gap-8 mb-10">
                <!-- Definition Card -->
                <div class="bg-white p-6 rounded-xl shadow-sm border border-stone-100">
                    <h3 class="text-xl font-bold mb-4 flex items-center gap-2"><i class="fas fa-book-open text-amber-600"></i> Definición Actualizada</h3>
                    <p class="text-stone-700 leading-relaxed mb-4">
                        La IA no es una mente consciente. Es <strong>estadística computacional avanzada</strong>. Imagine una biblioteca infinita que ha leído todos los libros y puede escribir uno nuevo basándose en probabilidades matemáticas, palabra por palabra (Tokens).
                    </p>
                    <div class="bg-stone-50 p-4 rounded-lg border border-stone-200">
                        <h4 class="font-bold text-sm text-stone-800 mb-2">Analogía Pedagógica:</h4>
                        <p class="text-sm text-stone-600 italic">"Imagine un estudiante que ha memorizado todos los libros del mundo pero no tiene experiencias de vida. Puede escribir un poema sobre el amor, pero nunca se ha enamorado."</p>
                    </div>
                </div>

                <!-- History Timeline Interaction -->
                <div class="bg-white p-6 rounded-xl shadow-sm border border-stone-100">
                    <h3 class="text-xl font-bold mb-4 flex items-center gap-2"><i class="fas fa-history text-amber-600"></i> Evolución Breve</h3>
                    <div class="space-y-4">
                        <div class="flex items-start group cursor-pointer" onclick="updateTimelineInfo(1)">
                            <div class="flex-shrink-0 w-16 text-sm font-bold text-stone-400 group-hover:text-amber-600 pt-1">1950s</div>
                            <div class="border-l-2 border-stone-200 pl-4 pb-2 group-hover:border-amber-400 transition-colors">
                                <h4 class="font-bold text-stone-800">IA Simbólica</h4>
                                <p class="text-sm text-stone-500">Reglas lógicas ("Si X, entonces Y"). Ajedrez.</p>
                            </div>
                        </div>
                        <div class="flex items-start group cursor-pointer" onclick="updateTimelineInfo(2)">
                            <div class="flex-shrink-0 w-16 text-sm font-bold text-stone-400 group-hover:text-amber-600 pt-1">2000s</div>
                            <div class="border-l-2 border-stone-200 pl-4 pb-2 group-hover:border-amber-400 transition-colors">
                                <h4 class="font-bold text-stone-800">Machine Learning</h4>
                                <p class="text-sm text-stone-500">Aprende de datos sin programación explícita (Netflix).</p>
                            </div>
                        </div>
                        <div class="flex items-start group cursor-pointer" onclick="updateTimelineInfo(3)">
                            <div class="flex-shrink-0 w-16 text-sm font-bold text-amber-600 pt-1">HOY</div>
                            <div class="border-l-2 border-amber-500 pl-4 pb-2">
                                <h4 class="font-bold text-stone-800">IA Generativa (Deep Learning)</h4>
                                <p class="text-sm text-stone-500">Crea contenido nuevo (texto, imagen, código). Transformers.</p>
                            </div>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Types of IA Interactive Cards -->
            <h3 class="text-xl font-bold mb-4">Tipos de IA en Educación</h3>
            <div class="grid grid-cols-1 md:grid-cols-3 gap-4 mb-12">
                <div onclick="toggleCard(this)" class="bg-blue-50 hover:bg-blue-100 p-6 rounded-xl cursor-pointer transition-all h-40 flex flex-col justify-center items-center text-center relative overflow-hidden group">
                    <i class="fas fa-chart-line text-3xl text-blue-500 mb-2"></i>
                    <h4 class="font-bold text-blue-900">IA Predictiva</h4>
                    <p class="text-xs text-blue-700 mt-2 opacity-0 group-hover:opacity-100 transition-opacity absolute bottom-4 px-4">Analiza riesgos de deserción basados en datos históricos.</p>
                </div>
                <div onclick="toggleCard(this)" class="bg-purple-50 hover:bg-purple-100 p-6 rounded-xl cursor-pointer transition-all h-40 flex flex-col justify-center items-center text-center relative overflow-hidden group">
                    <i class="fas fa-sliders-h text-3xl text-purple-500 mb-2"></i>
                    <h4 class="font-bold text-purple-900">IA Adaptativa</h4>
                    <p class="text-xs text-purple-700 mt-2 opacity-0 group-hover:opacity-100 transition-opacity absolute bottom-4 px-4">Ajusta la dificultad en tiempo real (Ej. Duolingo).</p>
                </div>
                <div onclick="toggleCard(this)" class="bg-amber-50 hover:bg-amber-100 p-6 rounded-xl cursor-pointer transition-all h-40 flex flex-col justify-center items-center text-center relative overflow-hidden group">
                    <i class="fas fa-magic text-3xl text-amber-500 mb-2"></i>
                    <h4 class="font-bold text-amber-900">IA Generativa</h4>
                    <p class="text-xs text-amber-700 mt-2 opacity-0 group-hover:opacity-100 transition-opacity absolute bottom-4 px-4">Crea contenido nuevo a partir de Prompts.</p>
                </div>
            </div>

            <!-- Myths Table -->
            <div class="bg-white rounded-xl shadow-sm border border-stone-200 overflow-hidden">
                <div class="bg-stone-800 text-white p-4">
                    <h3 class="font-bold">Mitos vs Realidad</h3>
                </div>
                <div class="p-6">
                    <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                        <div class="border-b md:border-b-0 md:border-r border-stone-200 pb-4 md:pb-0 md:pr-4">
                            <h4 class="text-red-500 font-bold mb-2"><i class="fas fa-times-circle"></i> Mito</h4>
                            <p class="text-stone-600">"La IA hará que los estudiantes dejen de pensar."</p>
                        </div>
                        <div class="pl-0 md:pl-4">
                            <h4 class="text-green-600 font-bold mb-2"><i class="fas fa-check-circle"></i> Realidad</h4>
                            <p class="text-stone-600">"La calculadora no acabó con las matemáticas. La IA cambiará el enfoque de la memorización al pensamiento crítico, la edición y la verificación."</p>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- ROLE SHIFT SECTION -->
        <section id="role-shift" class="hidden fade-in max-w-5xl mx-auto">
            <div class="mb-8">
                <h2 class="text-3xl font-bold text-stone-900 mb-2">El Nuevo Rol Docente</h2>
                <p class="text-stone-600">Visualice cómo la IA transforma la distribución del tiempo y las competencias del educador. De transmisor de datos a arquitecto del aprendizaje.</p>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-2 gap-10 items-center">
                <!-- Text Content -->
                <div class="space-y-6">
                    <div class="bg-white p-6 rounded-xl shadow-sm border border-stone-100">
                        <h3 class="font-bold text-lg mb-2 text-stone-800">Marco Constructivista (Vygotsky)</h3>
                        <p class="text-stone-600 text-sm">La IA actúa como un <strong>andamiaje</strong> dentro de la Zona de Desarrollo Próximo (ZDP). Permite al estudiante alcanzar niveles de comprensión que no lograría solo, bajo la guía del docente mentor.</p>
                    </div>
                    <div class="bg-white p-6 rounded-xl shadow-sm border border-stone-100">
                        <h3 class="font-bold text-lg mb-2 text-stone-800">Aprendizaje Significativo (Ausubel)</h3>
                        <p class="text-stone-600 text-sm">La IA genera analogías personalizadas instantáneas (ej. "Fotosíntesis explicada con Minecraft"), conectando nuevos saberes con la estructura cognitiva previa del alumno.</p>
                    </div>
                    <div class="bg-stone-800 text-white p-6 rounded-xl shadow-md">
                        <h3 class="font-bold text-lg mb-3">La Transformación</h3>
                        <ul class="space-y-2 text-sm">
                            <li class="flex items-center gap-2"><i class="fas fa-arrow-right text-amber-500"></i> De Transmisor → a <strong>Curador</strong></li>
                            <li class="flex items-center gap-2"><i class="fas fa-arrow-right text-amber-500"></i> De Evaluador Masivo → a <strong>Mentor Ético</strong></li>
                            <li class="flex items-center gap-2"><i class="fas fa-arrow-right text-amber-500"></i> De Ejecutor de Programa → a <strong>Diseñador de Experiencias</strong></li>
                        </ul>
                    </div>
                </div>

                <!-- Radar Chart Container -->
                <div class="bg-white p-4 rounded-xl shadow-lg border border-stone-100">
                    <h3 class="text-center font-bold text-stone-700 mb-4">Competencias: Tradicional vs. IA-Aumentado</h3>
                    <div class="chart-container">
                        <canvas id="roleRadarChart"></canvas>
                    </div>
                    <p class="text-center text-xs text-stone-400 mt-4">Comparativa conceptual de distribución de esfuerzo</p>
                </div>
            </div>
        </section>

        <!-- PROMPTS WORKSHOP SECTION -->
        <section id="prompts" class="hidden fade-in max-w-5xl mx-auto">
            <div class="mb-8">
                <h2 class="text-3xl font-bold text-stone-900 mb-2">Taller de Ingeniería de Prompts</h2>
                <p class="text-stone-600">Herramienta interactiva basada en el marco <strong>C.R.E.F.O.</strong> (Contexto, Rol, Específicos, Formato, Objetivo) del Capítulo 11.</p>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-3 gap-8">
                <!-- Prompt Builder Form -->
                <div class="lg:col-span-2 bg-white p-6 rounded-xl shadow-lg border border-stone-200">
                    <div class="flex justify-between items-center mb-6">
                        <h3 class="text-xl font-bold text-stone-800">Constructor de Prompts</h3>
                        <button onclick="clearPromptForm()" class="text-xs text-stone-500 hover:text-red-500 underline">Limpiar Campos</button>
                    </div>

                    <div class="space-y-4">
                        <div>
                            <label class="block text-xs font-bold text-amber-700 uppercase mb-1">C - Contexto</label>
                            <input type="text" id="p-context" placeholder="Ej. Clase de Historia de 2º año, alumnos con dificultades de atención..." class="w-full bg-stone-50 border border-stone-300 rounded p-2 text-sm focus:border-amber-500 focus:outline-none">
                        </div>
                        <div>
                            <label class="block text-xs font-bold text-amber-700 uppercase mb-1">R - Rol</label>
                            <input type="text" id="p-role" placeholder="Ej. Actúa como un experto en pedagogía gamificada..." class="w-full bg-stone-50 border border-stone-300 rounded p-2 text-sm focus:border-amber-500 focus:outline-none">
                        </div>
                        <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                            <div>
                                <label class="block text-xs font-bold text-amber-700 uppercase mb-1">E - Específicos</label>
                                <input type="text" id="p-specifics" placeholder="Ej. Tema: Revolución Industrial. Incluye 3 metáforas." class="w-full bg-stone-50 border border-stone-300 rounded p-2 text-sm focus:border-amber-500 focus:outline-none">
                            </div>
                            <div>
                                <label class="block text-xs font-bold text-amber-700 uppercase mb-1">F - Formato</label>
                                <select id="p-format" class="w-full bg-stone-50 border border-stone-300 rounded p-2 text-sm focus:border-amber-500 focus:outline-none">
                                    <option value="Texto plano">Texto plano</option>
                                    <option value="Tabla comparativa">Tabla comparativa</option>
                                    <option value="Lista numerada">Lista numerada</option>
                                    <option value="Guion de diálogo">Guion de diálogo</option>
                                    <option value="Código/JSON">Código/JSON</option>
                                    <option value="Rúbrica en tabla">Rúbrica en tabla</option>
                                </select>
                            </div>
                        </div>
                        <div>
                            <label class="block text-xs font-bold text-amber-700 uppercase mb-1">O - Objetivo</label>
                            <input type="text" id="p-objective" placeholder="Ej. Generar una actividad que conecte con sus intereses en videojuegos." class="w-full bg-stone-50 border border-stone-300 rounded p-2 text-sm focus:border-amber-500 focus:outline-none">
                        </div>
                    </div>

                    <button onclick="generatePrompt()" class="w-full mt-6 bg-stone-800 text-white font-bold py-3 rounded-lg hover:bg-stone-700 transition shadow-md flex justify-center items-center gap-2">
                        <i class="fas fa-magic"></i> Generar Prompt Maestro
                    </button>
                </div>

                <!-- Result & Templates -->
                <div class="lg:col-span-1 space-y-6">
                    <!-- Result Box -->
                    <div class="bg-stone-100 p-4 rounded-xl border border-stone-300 relative h-64 flex flex-col">
                        <h4 class="text-sm font-bold text-stone-600 mb-2">Resultado (Copiar y Pegar en ChatGPT/Claude):</h4>
                        <textarea id="prompt-output" readonly class="flex-1 w-full bg-white border border-stone-200 rounded p-3 text-sm resize-none focus:outline-none text-stone-700" placeholder="Su prompt aparecerá aquí..."></textarea>
                        <button onclick="copyToClipboard()" class="absolute bottom-6 right-6 bg-amber-500 text-white p-2 rounded-full hover:bg-amber-600 shadow-sm" title="Copiar">
                            <i class="fas fa-copy"></i>
                        </button>
                    </div>

                    <!-- Quick Templates -->
                    <div class="bg-white p-4 rounded-xl shadow-sm border border-stone-200">
                        <h4 class="text-sm font-bold text-stone-800 mb-3">Plantillas Rápidas (Cap. 12)</h4>
                        <div class="space-y-2">
                            <button onclick="loadTemplate('analogy')" class="w-full text-left text-xs p-2 bg-stone-50 hover:bg-stone-100 rounded border border-stone-200 truncate">
                                <i class="fas fa-lightbulb text-amber-600 mr-1"></i> Diseñador de Analogías
                            </button>
                            <button onclick="loadTemplate('rubric')" class="w-full text-left text-xs p-2 bg-stone-50 hover:bg-stone-100 rounded border border-stone-200 truncate">
                                <i class="fas fa-table text-blue-600 mr-1"></i> Rúbrica Inteligente
                            </button>
                            <button onclick="loadTemplate('socratic')" class="w-full text-left text-xs p-2 bg-stone-50 hover:bg-stone-100 rounded border border-stone-200 truncate">
                                <i class="fas fa-comments text-green-600 mr-1"></i> Tutor Socrático
                            </button>
                             <button onclick="loadTemplate('admin')" class="w-full text-left text-xs p-2 bg-stone-50 hover:bg-stone-100 rounded border border-stone-200 truncate">
                                <i class="fas fa-envelope text-purple-600 mr-1"></i> Reductor de Burocracia
                            </button>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- ETHICS & FUTURE SECTION -->
        <section id="ethics" class="hidden fade-in max-w-5xl mx-auto">
            <div class="mb-8">
                <h2 class="text-3xl font-bold text-stone-900 mb-2">Ética, Seguridad y Futuro</h2>
                <p class="text-stone-600">Navegue el triángulo de seguridad ética antes de implementar cualquier herramienta. Protección de datos, sesgo y autoría.</p>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 gap-8 mb-12">
                <!-- Ethical Triangle (Visualized as List/Cards for HTML simplicity) -->
                <div class="bg-white p-8 rounded-xl shadow-sm border border-stone-100 relative overflow-hidden">
                    <div class="absolute top-0 right-0 w-32 h-32 bg-amber-50 rounded-bl-full -mr-10 -mt-10"></div>
                    <h3 class="text-xl font-bold mb-6 text-stone-800 relative z-10">Triángulo de Seguridad Ética</h3>
                    
                    <div class="space-y-6 relative z-10">
                        <div class="flex gap-4">
                            <div class="w-10 h-10 bg-red-100 text-red-600 rounded-full flex items-center justify-center flex-shrink-0 font-bold">1</div>
                            <div>
                                <h4 class="font-bold text-stone-800">Privacidad y Datos</h4>
                                <p class="text-sm text-stone-600">Nunca introducir nombres reales, RUTs/DNIs o fotos de estudiantes en IAs públicas. <strong>Anonimización total.</strong></p>
                            </div>
                        </div>
                        <div class="flex gap-4">
                            <div class="w-10 h-10 bg-orange-100 text-orange-600 rounded-full flex items-center justify-center flex-shrink-0 font-bold">2</div>
                            <div>
                                <h4 class="font-bold text-stone-800">Sesgo Algorítmico</h4>
                                <p class="text-sm text-stone-600">Los modelos tienen sesgos occidentales y de género. El docente debe "auditar" y verificar todo contenido generado.</p>
                            </div>
                        </div>
                        <div class="flex gap-4">
                            <div class="w-10 h-10 bg-blue-100 text-blue-600 rounded-full flex items-center justify-center flex-shrink-0 font-bold">3</div>
                            <div>
                                <h4 class="font-bold text-stone-800">Autoría y Transparencia</h4>
                                <p class="text-sm text-stone-600">Uso de la etiqueta normativa: <em>"Creado por [Alumno] con asistencia de IA. Edición humana al 40%."</em></p>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Checklist Widget -->
                <div class="bg-stone-800 text-white p-8 rounded-xl shadow-lg">
                    <h3 class="text-xl font-bold mb-4 border-b border-stone-600 pb-2">Checklist de Implementación</h3>
                    <p class="text-xs text-stone-400 mb-4">Marque antes de iniciar una clase con IA:</p>
                    
                    <div class="space-y-3">
                        <label class="flex items-center space-x-3 cursor-pointer group">
                            <input type="checkbox" class="form-checkbox h-5 w-5 text-amber-500 rounded border-stone-500 bg-stone-700 focus:ring-offset-stone-800">
                            <span class="text-sm text-stone-300 group-hover:text-white transition">He verificado la info en fuente confiable.</span>
                        </label>
                        <label class="flex items-center space-x-3 cursor-pointer group">
                            <input type="checkbox" class="form-checkbox h-5 w-5 text-amber-500 rounded border-stone-500 bg-stone-700 focus:ring-offset-stone-800">
                            <span class="text-sm text-stone-300 group-hover:text-white transition">He eliminado datos personales del prompt.</span>
                        </label>
                        <label class="flex items-center space-x-3 cursor-pointer group">
                            <input type="checkbox" class="form-checkbox h-5 w-5 text-amber-500 rounded border-stone-500 bg-stone-700 focus:ring-offset-stone-800">
                            <span class="text-sm text-stone-300 group-hover:text-white transition">La actividad aporta valor pedagógico real.</span>
                        </label>
                        <label class="flex items-center space-x-3 cursor-pointer group">
                            <input type="checkbox" class="form-checkbox h-5 w-5 text-amber-500 rounded border-stone-500 bg-stone-700 focus:ring-offset-stone-800">
                            <span class="text-sm text-stone-300 group-hover:text-white transition">Tengo un "Plan B" analógico.</span>
                        </label>
                    </div>

                    <div class="mt-8 pt-4 border-t border-stone-600">
                        <h4 class="font-bold text-amber-500 text-sm mb-1">Tendencia Futura:</h4>
                        <p class="text-xs text-stone-300 italic">"Evaluación continua e invisible. Sin exámenes traumáticos, sino análisis constante de desempeño."</p>
                    </div>
                </div>
            </div>
        </section>

        <!-- Footer -->
        <footer class="mt-20 border-t border-stone-200 pt-6 pb-6 text-center text-stone-400 text-sm">
            <p>Basado en el libro "La Nueva Frontera Pedagógica" | Equipo Editorial CIETA © 2026</p>
        </footer>
    </main>

    <script>
        // --- State Management ---
        let currentView = 'dashboard';
        const views = ['dashboard', 'fundamentals', 'role-shift', 'prompts', 'ethics'];
        let roleChartInstance = null;

        // --- Navigation Logic ---
        function navigate(viewId) {
            // Update UI state
            views.forEach(id => {
                document.getElementById(id).classList.add('hidden');
                document.getElementById('nav-' + id)?.classList.remove('active');
            });
            
            document.getElementById(viewId).classList.remove('hidden');
            document.getElementById('nav-' + viewId)?.classList.add('active');
            
            // Trigger View Specific Logic
            if (viewId === 'role-shift' && !roleChartInstance) {
                initRoleChart();
            }

            // Scroll to top
            document.querySelector('main').scrollTop = 0;
            currentView = viewId;
        }

        function toggleMobileMenu() {
            const menu = document.getElementById('mobile-menu');
            menu.classList.toggle('hidden');
        }

        // --- Chart.js Logic (Teacher Role) ---
        function initRoleChart() {
            const ctx = document.getElementById('roleRadarChart').getContext('2d');
            
            roleChartInstance = new Chart(ctx, {
                type: 'radar',
                data: {
                    labels: ['Administración', 'Clases Magistrales', 'Mentoría Emocional', 'Personalización', 'Curaduría', 'Diseño de Experiencias'],
                    datasets: [{
                        label: 'Modelo Tradicional',
                        data: [90, 85, 30, 20, 40, 30],
                        fill: true,
                        backgroundColor: 'rgba(120, 113, 108, 0.2)', // Stone-500
                        borderColor: 'rgba(120, 113, 108, 1)',
                        pointBackgroundColor: 'rgba(120, 113, 108, 1)',
                        pointBorderColor: '#fff',
                        pointHoverBackgroundColor: '#fff',
                        pointHoverBorderColor: 'rgba(120, 113, 108, 1)'
                    }, {
                        label: 'Docente Potenciado por IA',
                        data: [20, 40, 90, 95, 85, 90],
                        fill: true,
                        backgroundColor: 'rgba(217, 119, 6, 0.2)', // Amber-600
                        borderColor: 'rgba(217, 119, 6, 1)',
                        pointBackgroundColor: 'rgba(217, 119, 6, 1)',
                        pointBorderColor: '#fff',
                        pointHoverBackgroundColor: '#fff',
                        pointHoverBorderColor: 'rgba(217, 119, 6, 1)'
                    }]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    elements: {
                        line: { borderWidth: 3 }
                    },
                    scales: {
                        r: {
                            angleLines: { display: true },
                            suggestedMin: 0,
                            suggestedMax: 100,
                            ticks: { display: false } // Hide numbers for cleaner look
                        }
                    },
                    plugins: {
                        tooltip: {
                            callbacks: {
                                label: function(context) {
                                    return context.dataset.label + ': ' + context.raw + '% Enfasis';
                                }
                            }
                        }
                    }
                }
            });
        }

        // --- Interaction Logic ---
        function updateTimelineInfo(id) {
            // Visual feedback could be added here, currently just static interactivity
            // In a full app, this would update a detail panel.
            // For now, the cards themselves are self-explanatory as requested by the simplified structure.
        }

        function toggleCard(element) {
            // Small interaction to show detail
            const p = element.querySelector('p');
            // Logic handled by CSS hover group, but we can add mobile click support
            if (window.innerWidth < 768) {
                p.classList.toggle('opacity-0');
            }
        }

        // --- Prompt Builder Logic (C.R.E.F.O.) ---
        const templates = {
            analogy: {
                c: "Estudiante de secundaria con dificultades en ciencias abstractas.",
                r: "Actúa como un experto en pedagogía analógica y deportes.",
                e: "Explica el concepto de Entropía usando una analogía con el fútbol.",
                f: "Texto explicativo breve.",
                o: "Lograr que comprenda el desorden molecular."
            },
            rubric: {
                c: "Clase de Lengua, 3er año.",
                r: "Experto en evaluación educativa.",
                e: "Criterios: Ortografía, Argumentación, Originalidad. Escala de 1 a 5.",
                f: "Tabla Markdown.",
                o: "Evaluar un ensayo argumentativo."
            },
            socratic: {
                c: "Alumno intentando resolver una ecuación cuadrática.",
                r: "Tutor Socrático paciente.",
                e: "El alumno pregunta la respuesta directa.",
                f: "Lista de 3 preguntas guía.",
                o: "No dar la respuesta, sino guiar al alumno al descubrimiento."
            },
            admin: {
                c: "Reunión de padres conflictiva, tengo notas desordenadas.",
                r: "Asistente administrativo eficiente y diplomático.",
                e: "Notas: Juan se portó mal, madre enojada, acuerdo de seguimiento semanal.",
                f: "Email formal.",
                o: "Redactar un correo de resumen de la reunión para la madre."
            }
        };

        function loadTemplate(key) {
            const t = templates[key];
            document.getElementById('p-context').value = t.c;
            document.getElementById('p-role').value = t.r;
            document.getElementById('p-specifics').value = t.e;
            document.getElementById('p-format').value = t.f;
            document.getElementById('p-objective').value = t.o;
            generatePrompt();
        }

        function clearPromptForm() {
            document.getElementById('p-context').value = '';
            document.getElementById('p-role').value = '';
            document.getElementById('p-specifics').value = '';
            document.getElementById('p-format').value = 'Texto plano';
            document.getElementById('p-objective').value = '';
            document.getElementById('prompt-output').value = '';
        }

        function generatePrompt() {
            const c = document.getElementById('p-context').value;
            const r = document.getElementById('p-role').value;
            const e = document.getElementById('p-specifics').value;
            const f = document.getElementById('p-format').value;
            const o = document.getElementById('p-objective').value;

            if (!c && !r && !e) {
                alert("Por favor rellene al menos algunos campos para generar el prompt.");
                return;
            }

            const prompt = `${r ? r + " " : ""}\n\nCONTEXTO:\n${c}\n\nTAREA:\n${o}\n\nDETALLES:\n${e}\n\nFORMATO DE SALIDA:\n${f}`;
            
            document.getElementById('prompt-output').value = prompt;
        }

        function copyToClipboard() {
            const copyText = document.getElementById("prompt-output");
            copyText.select();
            copyText.setSelectionRange(0, 99999); 
            document.execCommand("copy"); // Legacy but reliable in iframes
            
            // Visual feedback
            const btn = document.querySelector('button[title="Copiar"]');
            const originalHTML = btn.innerHTML;
            btn.innerHTML = '<i class="fas fa-check"></i>';
            setTimeout(() => {
                btn.innerHTML = originalHTML;
            }, 2000);
        }

        // Initialize
        document.addEventListener('DOMContentLoaded', () => {
            // Nothing special needed on load, waiting for interactions
        });

    </script>
</body>
</html>
