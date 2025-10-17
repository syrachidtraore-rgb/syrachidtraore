<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Portfolio Juridique - TRAORÉ Sy Rachid</title>
    <!-- Chargement de Tailwind CSS pour un style moderne et responsive -->
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700;800&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f0f4f8; /* Gris très clair et légèrement bleuté */
        }
        .header-bg {
            background-color: #0d2a4e; /* Bleu nuit foncé */
        }
        .section-title {
            position: relative;
            padding-bottom: 0.75rem; /* Augmenté */
            font-weight: 800; /* Extra gras */
        }
        .section-title::after {
            content: '';
            position: absolute;
            left: 0;
            bottom: 0;
            width: 75px; /* Ligne plus longue */
            height: 4px;
            background-color: #3b82f6; /* Bleu ciel pour le contraste */
            border-radius: 9999px;
        }
        .icon-box {
            display: flex;
            align-items: center;
            justify-content: center;
            width: 56px; /* Plus grand */
            height: 56px; /* Plus grand */
            background-color: #cbe7ff; /* Bleu très clair */
            color: #1c4e80; /* Bleu marine pour le contraste */
            border-radius: 0.75rem;
            flex-shrink: 0;
            box-shadow: 0 4px 6px rgba(0,0,0,0.05);
        }
        /* Style pour les fonctionnalités Gemini - Couleur plus marquante */
        .gemini-feature-box {
            background-color: #f0fff4; /* Vert très pâle */
            border: 1px solid #34d399; /* Vert moyen-clair */
            transition: transform 0.3s ease;
        }
        .gemini-feature-box:hover {
            transform: translateY(-4px);
            box-shadow: 0 10px 15px rgba(52, 211, 153, 0.3);
        }
        /* Style pour les sections d'expertise */
        .expertise-card {
            transition: all 0.3s ease;
            cursor: pointer;
        }
        .expertise-card:hover {
            box-shadow: 0 15px 30px rgba(0, 0, 0, 0.1);
            border-left: 4px solid #10b981; /* Vert Thématique */
            transform: translateY(-5px);
        }
        /* Style pour la nouvelle section CIFRE */
        .cifre-detail {
            background-color: #e5f6ff;
            border-left: 8px solid #3b82f6;
            padding: 24px;
            border-radius: 8px;
            margin-top: 32px;
            margin-bottom: 32px;
        }
        .cifre-detail h4 {
            color: #1e40af;
            font-weight: 700;
            font-size: 1.5rem;
            margin-bottom: 12px;
        }
        .cifre-detail ul, .cifre-detail table {
            margin-top: 10px;
            background-color: #ffffff;
            padding: 15px;
            border-radius: 6px;
        }
        .cifre-detail table {
            width: 100%;
            border-collapse: collapse;
            font-size: 0.9rem;
        }
        .cifre-detail th, .cifre-detail td {
            border: 1px solid #cbe7ff;
            padding: 8px;
            text-align: left;
        }
        .cifre-detail th {
            background-color: #3b82f6;
            color: white;
        }
        .tts-button {
            background: none;
            border: none;
            cursor: pointer;
            padding: 4px;
            margin-left: 8px;
            color: #10b981;
            transition: color 0.2s;
            display: inline-flex;
            align-items: center;
            justify-content: center;
        }
        .tts-button:hover {
            color: #059669;
        }
        .tts-button.loading svg {
            animation: spin 1s linear infinite;
        }
        @keyframes spin {
            from { transform: rotate(0deg); }
            to { transform: rotate(360deg); }
        }
        /* Amélioration de la présentation des résultats Gemini */
        .gemini-output {
            text-align: left;
            line-height: 1.6;
            font-size: 0.9rem;
            color: #374151; /* gray-700 */
        }
        .gemini-output strong {
            font-weight: 700; /* Bolder for titles */
            color: #1e3a8a; /* blue-900 */
            display: block; /* Make titles appear on their own line with space */
            margin-top: 0.75rem;
            margin-bottom: 0.25rem;
        }
        .gemini-output strong:first-child {
            margin-top: 0;
        }
    </style>
</head>
<body class="text-gray-800">
    <!-- Variables globales pour l'API Gemini -->
    <script>
        const apiKey = ""; 
        const GEMINI_API_URL = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-09-2025:generateContent?key=${apiKey}`;
        const GEMINI_TTS_API_URL = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-tts:generateContent?key=${apiKey}`;
        const IMAGEN_API_URL = `https://generativelanguage.googleapis.com/v1beta/models/imagen-3.0-generate-002:predict?key=${apiKey}`;

        const portfolioContext = "Profil de Sy Rachid TRAORÉ: Juriste spécialisé en Propriété Intellectuelle, Droit du Numérique & Conformité. Recherche un stage ou une alternance de 6-24 mois à partir de Janvier 2026. Compétences clés: Sécurisation des actifs immatériels, conformité RGPD, droit de l'IA. Projets majeurs: Dossier doctoral CIFRE sur l'encadrement juridique des données d'entraînement pour l'IA générative; Mémoire M2 sur l'IA et la Propriété Littéraire et Artistique; Mémoire sur la responsabilité des plateformes numériques.";

    </script>

    <!-- Navbar/Header (À simuler avec les pages sur Google Sites) -->
    <header class="header-bg text-white shadow-lg sticky top-0 z-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-4 flex justify-between items-center">
            <h1 class="text-xl font-bold">Portfolio Juridique de TRAORÉ Sy Rachid</h1>
            <nav class="hidden md:flex space-x-6" role="navigation" aria-label="Menu principal">
                <a href="#accueil" class="hover:text-blue-300 transition duration-150">Accueil</a>
                <a href="#expertise" class="hover:text-blue-300 transition duration-150">Expertise</a>
                <a href="#travaux" class="hover:text-blue-300 transition duration-150">Travaux</a>
                <a href="#formation" class="hover:text-blue-300 transition duration-150">Formation</a>
                <a href="#contact" class="px-3 py-1 bg-blue-600 rounded-lg hover:bg-blue-700 transition duration-150">Contact</a>
            </nav>
        </div>
    </header>

    <main>
    <!-- 1. Section Accueil et Pitch -->
    <section id="accueil" class="py-20 bg-white" aria-labelledby="main-title">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col md:flex-row items-center gap-12">
            <div class="md:w-full text-center">
                <p class="text-lg text-gray-500 mb-2">TRAORÉ Sy Rachid Salif Dieudonné</p>
                <h2 id="main-title" class="text-4xl sm:text-5xl font-extrabold text-gray-900 leading-tight mb-4">
                    Juriste Spécialisé en <span class="text-blue-600">Propriété Intellectuelle, Droit du Numérique & Conformité</span>
                </h2>
                <p class="text-xl text-gray-600 mb-6">
                    Maîtrise de la sécurisation des actifs immatériels et de l'application des normes RGPD.
                </p>
                <p class="text-gray-700 mb-8 max-w-4xl mx-auto">
                    Fort d'un Master 2 et d'une expérience en cabinet IP/IT, je recherche un **Stage ou une Alternance (6 à 24 mois)** à compter de **Janvier 2026** pour un poste de Juriste ou Compliance Officer. Mon profil est axé sur la gestion des actifs immatériels et la sécurisation des flux de données dans le contexte des technologies émergentes et de l'Intelligence Artificielle.
                </p>
                <div class="flex flex-col sm:flex-row gap-4 justify-center">
                    <a href="#contact" class="px-6 py-3 bg-blue-600 text-white font-semibold rounded-xl hover:bg-blue-700 transition duration-300 shadow-md">
                        Contacter pour Alternance 2026
                    </a>
                    <a href="https://www.linkedin.com/in/sy-rachid-salif-dieudonné-traoré" target="_blank" class="px-6 py-3 bg-gray-200 text-gray-800 font-semibold rounded-xl hover:bg-gray-300 transition duration-300 shadow-md">
                        Voir mon Profil LinkedIn
                    </a>
                </div>

                <div class="gemini-feature-box p-4 rounded-xl shadow-md mt-10 max-w-4xl mx-auto">
                    <h4 class="text-xl font-semibold text-green-700 mb-3 flex items-center justify-center">
                        <span class="text-2xl mr-2" aria-hidden="true">✨</span> Générateur de Lettre de Motivation Personnalisée
                    </h4>
                    <p class="text-sm text-gray-700 mb-3">
                        Recruteurs, testez la synergie ! Entrez le nom de votre entreprise et le poste visé pour générer une ébauche de lettre de motivation démontrant l'adéquation de mon profil.
                    </p>
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 mb-3">
                        <div>
                            <label for="company-name-input" class="sr-only">Nom de l'entreprise</label>
                            <input type="text" id="company-name-input" placeholder="Nom de votre entreprise..." class="w-full p-2 border border-green-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-green-500">
                        </div>
                        <div>
                            <label for="job-title-input" class="sr-only">Poste visé</label>
                            <input type="text" id="job-title-input" placeholder="Poste visé..." class="w-full p-2 border border-green-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-green-500">
                        </div>
                    </div>
                    <button onclick="generateCoverLetter()" class="px-4 py-2 bg-green-600 text-white font-semibold rounded-lg hover:bg-green-700 transition duration-300">
                        Générer l'ébauche
                    </button>
                    <div id="cover-letter-output-wrapper" class="gemini-output mt-3 p-4 bg-white border border-green-200 rounded-lg hidden" aria-live="polite">
                        <div id="cover-letter-output" class="inline"></div>
                        <button class="tts-button" onclick="playGeneratedAudio('cover-letter-output', this)" aria-label="Écouter le texte de la lettre de motivation">
                            <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 20 20" xmlns="http://www.w3.org/2000/svg"><path fill-rule="evenodd" d="M9.383 3.076A1 1 0 0110 4v12a1 1 0 01-1.707.707L4.586 13H2a1 1 0 01-1-1V8a1 1 0 011-1h2.586l3.707-3.707a1 1 0 011.09-.217zM14.657 2.929a1 1 0 011.414 0A9.972 9.972 0 0119 10a9.972 9.972 0 01-2.929 7.071 1 1 0 01-1.414-1.414A7.971 7.971 0 0017 10c0-2.21-.894-4.208-2.343-5.657a1 1 0 010-1.414zm-2.829 2.828a1 1 0 011.415 0A5.983 5.983 0 0115 10a5.984 5.984 0 01-1.757 4.243 1 1 0 01-1.415-1.415A3.984 3.984 0 0013 10a3.983 3.983 0 00-1.172-2.828 1 1 0 010-1.415z" clip-rule="evenodd"></path></svg>
                        </button>
                    </div>
                    <div id="cover-letter-loader" class="mt-3 hidden text-green-600 font-medium" aria-live="polite">Génération de la lettre en cours...</div>
                </div>

            </div>
        </div>
    </section>

    <!-- 2. Section Expertise et Compétences -->
    <section id="expertise" class="py-20 bg-gray-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <h3 class="section-title text-3xl font-bold mb-10 text-gray-900">Expertise Juridique</h3>
            
            <div class="grid grid-cols-1 md:grid-cols-3 gap-8 mb-16">
                 <!-- Cartes d'expertise statiques -->
                 <div class="expertise-card bg-white p-6 rounded-xl shadow-lg border-l-4 border-blue-600">
                    <div class="icon-box mb-4">
                        <svg class="w-7 h-7" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg" role="img" aria-labelledby="pi-icon-title"><title id="pi-icon-title">Icône Propriété Intellectuelle</title><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m5.618-4.275a1.875 1.875 0 011.238 2.222A6.5 6.5 0 0018 9v-1l1.45-1.45a.75.75 0 000-1.06l-1.45-1.45a.75.75 0 00-1.06 0L17 5.75V4a.75.75 0 00-.75-.75h-1.5A.75.75 0 0014 4v1.75l-1.45-1.45a.75.75 0 00-1.06 0L10 5.75V4a.75.75 0 00-.75-.75h-1.5A.75.75 0 007 4v1.75L5.55 4.3a.75.75 0 00-1.06 0l-1.45 1.45a.75.75 0 000 1.06L3.75 8h1.75V9a6.5 6.5 0 002.344 4.844c.427.382.72.76.993 1.144C10.02 16.592 11.2 18 13.5 18c2.404 0 3.585-1.408 4.413-2.928.273-.383.566-.762.993-1.144A6.5 6.5 0 0022.5 9v-1l1.45-1.45a.75.75 0 000-1.06l-1.45-1.45a.75.75 0 00-1.06 0L22 5.75V4a.75.75 0 00-.75-.75h-1.5A.75.75 0 0019 4v1.75zM13.5 16.5c-1.5 0-2.5.8-3.2 1.9-.3.4-.6.8-.9 1.2h4.8c-.3-.4-.6-.8-.9-1.2-.7-1.1-1.7-1.9-3.2-1.9z"></path></svg>
                    </div>
                    <h4 class="text-xl font-semibold mb-2">PI & Droit d'Auteur (IA Focus)</h4>
                    <p class="text-gray-600">Maîtrise de la protection des actifs immatériels, des contrats de cession/licence et de la gestion des litiges de contrefaçon.</p>
                </div>
                <div class="expertise-card bg-white p-6 rounded-xl shadow-lg border-l-4 border-orange-500">
                    <div class="icon-box mb-4">
                        <svg class="w-7 h-7" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg" role="img" aria-labelledby="data-icon-title"><title id="data-icon-title">Icône Données et Numérique</title><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 20l4-16m4 4l4 4-4 4M6 16l-4-4 4-4"></path></svg>
                    </div>
                    <h4 class="text-xl font-semibold mb-2">RGPD, Cybersécurité & Données</h4>
                    <p class="text-gray-600">Conformité RGPD (Certifié CNIL), gestion des données sensibles (Cybersécurité ANSSI) et expertise en OSINT pour la veille numérique.</p>
                </div>
                <div class="expertise-card bg-white p-6 rounded-xl shadow-lg border-l-4 border-green-600">
                    <div class="icon-box mb-4">
                        <svg class="w-7 h-7" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg" role="img" aria-labelledby="compliance-icon-title"><title id="compliance-icon-title">Icône Conformité et Contrats</title><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z"></path></svg>
                    </div>
                    <h4 class="text-xl font-semibold mb-2">Compliance, Éthique & Contrats</h4>
                    <p class="text-gray-600">Formation en cours LCB-FT / Sapin II et Éthique des Affaires (DESU). Compétences solides en rédaction contractuelle et résolution alternative des litiges.</p>
                </div>
            </div>

            <!-- Grid de fonctionnalités Gemini -->
            <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
                <!-- Nouvelle fonctionnalité Gemini 25: Analyseur de Clause NDA -->
                <div class="gemini-feature-box p-4 rounded-xl shadow-md">
                    <h4 class="text-xl font-semibold text-green-700 mb-3 flex items-center">
                        <span class="text-2xl mr-2" aria-hidden="true">✨</span> Analyseur de Clause de Non-Divulgation (NDA)
                    </h4>
                    <p class="text-sm text-gray-700 mb-3">
                        Collez une clause de confidentialité pour obtenir une analyse de ses points forts, faiblesses et des suggestions d'amélioration.
                    </p>
                    <label for="nda-clause-input" class="sr-only">Clause de NDA</label>
                    <textarea id="nda-clause-input" rows="4" placeholder="Ex: 'La Partie Réceptrice s'engage à ne pas divulguer les Informations Confidentielles...'" class="w-full p-2 border border-green-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-green-500 mb-3"></textarea>
                    <button onclick="analyzeNDAClause()" class="px-4 py-2 bg-green-600 text-white font-semibold rounded-lg hover:bg-green-700 transition duration-300">
                        Analyser la Clause
                    </button>
                    <div id="nda-clause-output-wrapper" class="gemini-output mt-3 p-4 bg-white border border-green-200 rounded-lg hidden" aria-live="polite">
                        <div id="nda-clause-output" class="inline"></div>
                        <button class="tts-button" onclick="playGeneratedAudio('nda-clause-output', this)" aria-label="Écouter l'analyse de la clause">
                             <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 20 20" xmlns="http://www.w3.org/2000/svg"><path fill-rule="evenodd" d="M9.383 3.076A1 1 0 0110 4v12a1 1 0 01-1.707.707L4.586 13H2a1 1 0 01-1-1V8a1 1 0 011-1h2.586l3.707-3.707a1 1 0 011.09-.217zM14.657 2.929a1 1 0 011.414 0A9.972 9.972 0 0119 10a9.972 9.972 0 01-2.929 7.071 1 1 0 01-1.414-1.414A7.971 7.971 0 0017 10c0-2.21-.894-4.208-2.343-5.657a1 1 0 010-1.414zm-2.829 2.828a1 1 0 011.415 0A5.983 5.983 0 0115 10a5.984 5.984 0 01-1.757 4.243 1 1 0 01-1.415-1.415A3.984 3.984 0 0013 10a3.983 3.983 0 00-1.172-2.828 1 1 0 010-1.415z" clip-rule="evenodd"></path></svg>
                        </button>
                    </div>
                    <div id="nda-clause-loader" class="mt-3 hidden text-green-600 font-medium" aria-live="polite">Analyse de la clause en cours...</div>
                </div>

                <!-- Nouvelle fonctionnalité Gemini 28: Comparateur de Clauses -->
                <div class="gemini-feature-box p-4 rounded-xl shadow-md">
                    <h4 class="text-xl font-semibold text-green-700 mb-3 flex items-center">
                        <span class="text-2xl mr-2" aria-hidden="true">✨</span> Comparateur de Clauses Contractuelles
                    </h4>
                    <p class="text-sm text-gray-700 mb-3">
                        Collez deux versions d'une clause pour obtenir une analyse comparative des changements et de leurs implications juridiques.
                    </p>
                    <div class="grid grid-cols-1 md:grid-cols-2 gap-4 mb-3">
                        <div>
                           <label for="clause-a-input" class="block text-sm font-medium text-gray-700 mb-1">Clause A (Originale)</label>
                           <textarea id="clause-a-input" rows="4" class="w-full p-2 border border-green-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-green-500"></textarea>
                        </div>
                        <div>
                           <label for="clause-b-input" class="block text-sm font-medium text-gray-700 mb-1">Clause B (Modifiée)</label>
                           <textarea id="clause-b-input" rows="4" class="w-full p-2 border border-green-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-green-500"></textarea>
                        </div>
                    </div>
                    <button onclick="compareClauses()" class="px-4 py-2 bg-green-600 text-white font-semibold rounded-lg hover:bg-green-700 transition duration-300">
                        Comparer les Clauses
                    </button>
                    <div id="compare-clauses-output-wrapper" class="gemini-output mt-3 p-4 bg-white border border-green-200 rounded-lg hidden" aria-live="polite">
                        <div id="compare-clauses-output" class="inline"></div>
                        <button class="tts-button" onclick="playGeneratedAudio('compare-clauses-output', this)" aria-label="Écouter l'analyse comparative">
                             <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 20 20" xmlns="http://www.w3.org/2000/svg"><path fill-rule="evenodd" d="M9.383 3.076A1 1 0 0110 4v12a1 1 0 01-1.707.707L4.586 13H2a1 1 0 01-1-1V8a1 1 0 011-1h2.586l3.707-3.707a1 1 0 011.09-.217zM14.657 2.929a1 1 0 011.414 0A9.972 9.972 0 0119 10a9.972 9.972 0 01-2.929 7.071 1 1 0 01-1.414-1.414A7.971 7.971 0 0017 10c0-2.21-.894-4.208-2.343-5.657a1 1 0 010-1.414zm-2.829 2.828a1 1 0 011.415 0A5.983 5.983 0 0115 10a5.984 5.984 0 01-1.757 4.243 1 1 0 01-1.415-1.415A3.984 3.984 0 0013 10a3.983 3.983 0 00-1.172-2.828 1 1 0 010-1.415z" clip-rule="evenodd"></path></svg>
                        </button>
                    </div>
                    <div id="compare-clauses-loader" class="mt-3 hidden text-green-600 font-medium" aria-live="polite">Analyse comparative en cours...</div>
                </div>
            </div>
        </div>
    </section>

    <!-- 3. Section Travaux & Réalisations -->
    <section id="travaux" class="py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <h3 class="section-title text-3xl font-bold mb-10 text-gray-900">Travaux de Recherche & Analyse (PI/IA)</h3>
            
            <div class="cifre-detail shadow-xl">
                <h4 class="text-3xl font-extrabold mb-4">Dossier Doctoral CIFRE : L'IA Générative et les Données d'Entraînement</h4>
                <p class="text-gray-700 mb-6 text-lg font-medium">
                    Ce projet de thèse illustre ma capacité à mener une recherche de pointe, directement applicable en entreprise (CIFRE), sur la régulation de l'Intelligence Artificielle.
                </p>
                <h5 class="text-xl font-bold text-gray-700 mt-6 mb-3">Objectifs Opérationnels (CIFRE)</h5>
                <ul class="list-disc list-inside text-gray-700 space-y-1 bg-white p-4 rounded-lg shadow-sm">
                    <li>**Sécurisation et Conformité :** Développer des mécanismes contractuels et des chartes internes (politiques de *data governance*) permettant à l'entreprise partenaire de collecter, traiter et utiliser des données d'entraînement en toute conformité avec le **RGPD** et le **droit d'auteur**.</li>
                    <li>**Gestion des Risques :** Identifier et évaluer les risques juridiques liés à l'output des modèles (contenu illicite, contrefaisant) et définir des stratégies d'atténuation.</li>
                    <li>**Innovation et Valorisation :** Contribuer à la valorisation des modèles d'IA développés par l'entreprise en assurant la traçabilité des données (provenance, licence) pour garantir l'exploitabilité commerciale des créations générées.</li>
                </ul>
            </div>
            
            <div class="grid grid-cols-1 md:grid-cols-2 gap-8 my-10">
                <!-- Nouvelle fonctionnalité Gemini 26: Veille Juridique Automatisée -->
                <div class="gemini-feature-box p-4 rounded-xl shadow-md">
                    <h4 class="text-xl font-semibold text-green-700 mb-3 flex items-center">
                        <span class="text-2xl mr-2" aria-hidden="true">✨</span> Bulletin de Veille Juridique Automatisé
                    </h4>
                    <p class="text-sm text-gray-700 mb-3">
                        Générez un résumé des dernières actualités sur le droit de l'IA, de la PI et du RGPD, basé sur les résultats de recherche Google.
                    </p>
                    <button onclick="generateLegalWatch()" class="px-4 py-2 bg-green-600 text-white font-semibold rounded-lg hover:bg-green-700 transition duration-300">
                        Générer la Veille du Jour
                    </button>
                    <div id="legal-watch-output-wrapper" class="gemini-output mt-3 p-4 bg-white border border-green-200 rounded-lg hidden" aria-live="polite">
                        <div id="legal-watch-output" class="inline"></div>
                        <button class="tts-button" onclick="playGeneratedAudio('legal-watch-output', this)" aria-label="Écouter la veille juridique">
                            <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 20 20" xmlns="http://www.w3.org/2000/svg"><path fill-rule="evenodd" d="M9.383 3.076A1 1 0 0110 4v12a1 1 0 01-1.707.707L4.586 13H2a1 1 0 01-1-1V8a1 1 0 011-1h2.586l3.707-3.707a1 1 0 011.09-.217zM14.657 2.929a1 1 0 011.414 0A9.972 9.972 0 0119 10a9.972 9.972 0 01-2.929 7.071 1 1 0 01-1.414-1.414A7.971 7.971 0 0017 10c0-2.21-.894-4.208-2.343-5.657a1 1 0 010-1.414zm-2.829 2.828a1 1 0 011.415 0A5.983 5.983 0 0115 10a5.984 5.984 0 01-1.757 4.243 1 1 0 01-1.415-1.415A3.984 3.984 0 0013 10a3.983 3.983 0 00-1.172-2.828 1 1 0 010-1.415z" clip-rule="evenodd"></path></svg>
                        </button>
                        <div id="legal-watch-sources" class="mt-4 pt-2 border-t border-gray-200 text-xs text-gray-500"></div>
                    </div>
                    <div id="legal-watch-loader" class="mt-3 hidden text-green-600 font-medium" aria-live="polite">Recherche des actualités en cours...</div>
                </div>

                <!-- Nouvelle fonctionnalité Gemini 27: Simulateur de Recherche Juridique -->
                <div class="gemini-feature-box p-4 rounded-xl shadow-md">
                    <h4 class="text-xl font-semibold text-green-700 mb-3 flex items-center">
                        <span class="text-2xl mr-2" aria-hidden="true">✨</span> Simulateur de Recherche Juridique
                    </h4>
                    <p class="text-sm text-gray-700 mb-3">
                        Entrez un sujet pour simuler les résultats des grandes bases de données juridiques (Dalloz, LexisNexis, etc.).
                    </p>
                    <label for="legal-search-input" class="sr-only">Sujet de recherche</label>
                    <input type="text" id="legal-search-input" placeholder="Ex: 'Contrefaçon de logiciel', 'Données de santé et IA'..." class="w-full p-2 border border-green-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-green-500 mb-3">
                    <button onclick="simulateLegalSearch()" class="px-4 py-2 bg-green-600 text-white font-semibold rounded-lg hover:bg-green-700 transition duration-300">
                        Simuler la Recherche
                    </button>
                    <div id="legal-search-output-wrapper" class="gemini-output mt-3 p-4 bg-white border border-green-200 rounded-lg hidden" aria-live="polite">
                        <div id="legal-search-output" class="inline"></div>
                        <button class="tts-button" onclick="playGeneratedAudio('legal-search-output', this)" aria-label="Écouter les résultats de la recherche">
                            <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 20 20" xmlns="http://www.w3.org/2000/svg"><path fill-rule="evenodd" d="M9.383 3.076A1 1 0 0110 4v12a1 1 0 01-1.707.707L4.586 13H2a1 1 0 01-1-1V8a1 1 0 011-1h2.586l3.707-3.707a1 1 0 011.09-.217zM14.657 2.929a1 1 0 011.414 0A9.972 9.972 0 0119 10a9.972 9.972 0 01-2.929 7.071 1 1 0 01-1.414-1.414A7.971 7.971 0 0017 10c0-2.21-.894-4.208-2.343-5.657a1 1 0 010-1.414zm-2.829 2.828a1 1 0 011.415 0A5.983 5.983 0 0115 10a5.984 5.984 0 01-1.757 4.243 1 1 0 01-1.415-1.415A3.984 3.984 0 0013 10a3.983 3.983 0 00-1.172-2.828 1 1 0 010-1.415z" clip-rule="evenodd"></path></svg>
                        </button>
                    </div>
                    <div id="legal-search-loader" class="mt-3 hidden text-green-600 font-medium" aria-live="polite">Simulation de la recherche en cours...</div>
                </div>
            </div>
            
            <h5 class="section-title text-2xl font-bold mt-10 mb-8 text-gray-900">Mémoires et Publications Antérieures</h5>
            <div class="space-y-12">
                <!-- Contenu statique des mémoires -->
                <div class="p-6 border-l-4 border-blue-600 bg-gray-50 rounded-lg shadow-sm"><h4 class="text-2xl font-semibold mb-3 text-gray-900">Mémoire M2 : L’encadrement de l’IA par la Propriété Littéraire et Artistique</h4><p class="text-gray-600 mb-4">**Sujet central de ma spécialisation.** Analyse des mécanismes juridiques existants (droit d'auteur et droits voisins) face aux œuvres générées ou utilisées par l'Intelligence Artificielle.</p><ul class="list-disc list-inside text-gray-700 space-y-1"><li>Évaluation de la notion d'auteur humain et des défis de la protection des données d'entraînement.</li><li>Propositions de régulation pour les contenus de l'IA dans le cadre de la directive européenne.</li></ul></div>
                <div class="p-6 border-l-4 border-green-600 bg-gray-50 rounded-lg shadow-sm"><h4 class="text-2xl font-semibold mb-3 text-gray-900">Mémoire DESU Brevet : L’encadrement de l’IA par la Propriété Industrielle</h4><p class="text-gray-600 mb-4">Étude des possibilités de protection des innovations IA par les marques, dessins et modèles, et brevets.</p><ul class="list-disc list-inside text-gray-700 space-y-1"><li>Analyse de la brevetabilité des algorithmes et des inventions assistées par l'IA.</li><li>Démonstration de l'interdisciplinarité entre les différentes branches de la PI.</li></ul></div>
                <div class="p-6 border-l-4 border-yellow-600 bg-gray-50 rounded-lg shadow-sm"><h4 class="text-2xl font-semibold mb-3 text-gray-900">Mémoire M1 : La Responsabilité des Plateformes Numériques (Droit d’Auteur)</h4><p class="text-gray-600 mb-4">Analyse approfondie du régime de responsabilité civile et pénale des hébergeurs et plateformes de partage de contenu (UGC) en lien avec le droit d’auteur, avant et après la directive DSM.</p><ul class="list-disc list-inside text-gray-700 space-y-1"><li>Évaluation des obligations de modération et des mesures techniques de protection (MTP).</li><li>Travail fondamental sur la jurisprudence en matière de contrefaçon et de responsabilité.</li></ul></div>
                <div class="p-6 border-l-4 border-red-600 bg-gray-50 rounded-lg shadow-sm"><h4 class="text-2xl font-semibold mb-3 text-gray-900">Analyse du Contentieux et Sensibilisation Juridique</h4><p class="text-gray-600 mb-4">Synthèse de travaux démontrant la capacité à mobiliser le droit dans un contexte pratique et de sensibilisation.</p><ul class="list-disc list-inside text-gray-700 space-y-1"><li>**Table Ronde :** Moyens de lutte contre les discriminations dans les secteurs de la culture et de la création artistique.</li><li>**Note de jurisprudence :** Cour de cassation (2022) sur un point clé du droit civil.</li></ul><div class="mt-4 flex flex-wrap gap-x-4 gap-y-2"><a href="https://iredic.fr/2023/07/06/la-lutte-contre-les-contenus-haineux-et-les-discriminations-dans-les-domaines-de-la-culture-et-de-la-communication-table-ronde-de-liredic-2022-2023/" target="_blank" class="text-blue-600 font-medium hover:underline">Consulter la Table Ronde →</a><a href="https://iredic.fr/2023/05/23/cour-de-cassation-1ere-chambre-civile-5-octobre-2022-pourvoi-n-21-15-386/" target="_blank" class="text-blue-600 font-medium hover:underline">Consulter la Note de Jurisprudence (C. Cass. 2022) →</a></div></div>
            </div>
        </div>
    </section>

    <!-- 4. Section Formation & Certifications -->
    <section id="formation" class="py-20 bg-gray-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <h3 class="section-title text-3xl font-bold mb-10 text-gray-900">Parcours Académique & Professionnel</h3>
            <div class="grid grid-cols-1 lg:grid-cols-2 gap-10">
                <div>
                    <h4 class="text-2xl font-bold mb-6 text-gray-800">Diplômes & Spécialisations</h4>
                    <ul class="space-y-4">
                        <li class="p-4 bg-white rounded-lg shadow-md border-l-4 border-blue-500"><p class="font-semibold">Master 2 Droit du Numérique, parcours Droit de la Création Artistique et Numérique</p><p class="text-sm text-gray-500">Aix-Marseille Université (Diplômé)</p></li>
                        <li class="p-4 bg-white rounded-lg shadow-md border-l-4 border-blue-500"><p class="font-semibold">DU Fondamentaux du Droit de la Compliance (Juriste conformité anti-blanchiment et anticorruption)</p><p class="text-sm text-red-500">Université Toulouse 1 Capitole (En cours)</p></li>
                        <li class="p-4 bg-white rounded-lg shadow-md border-l-4 border-blue-500"><p class="font-semibold">DESU Éthique Économique et des Affaires</p><p class="text-sm text-red-500">Aix-Marseille Université (En cours)</p></li>
                        <li class="p-4 bg-white rounded-lg shadow-md border-l-4 border-blue-500"><p class="font-semibold">DESU Brevet, Recherche et Innovation</p><p class="text-sm text-gray-500">Aix-Marseille Université (Diplômé)</p></li>
                    </ul>
                </div>
                <div>
                    <h4 class="text-2xl font-bold mb-6 text-gray-800">Expérience & Certifications</h4>
                    <div class="p-4 bg-white rounded-lg shadow-md mb-6 border-l-4 border-gray-500">
                        <p class="font-semibold">Juriste Stagiaire IP/IT (Juin - Septembre 2023)</p><p class="text-sm text-gray-700">Hw&h Avocats, Paris</p>
                        <ul class="list-disc list-inside text-sm text-gray-600 mt-2"><li>Gestion de dossiers contentieux PI/IT.</li><li>Rédaction et analyse de contrats complexes (licences, cessions de droits).</li></ul>
                    </div>
                    <h5 class="text-xl font-semibold mt-8 mb-4 text-gray-800">Certifications Professionnelles</h5>
                    <div class="flex flex-wrap gap-3">
                        <span class="px-3 py-1 bg-blue-100 text-blue-800 rounded-full text-sm font-medium">CNIL (RGPD)</span>
                        <span class="px-3 py-1 bg-blue-100 text-blue-800 rounded-full text-sm font-medium">ANSSI (Cybersécurité)</span>
                        <span class="px-3 py-1 bg-blue-100 text-blue-800 rounded-full text-sm font-medium">INPI (Propriété industrielle)</span>
                        <span class="px-3 py-1 bg-blue-100 text-blue-800 rounded-full text-sm font-medium">PIX (Compétences numériques)</span>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- 5. Section Contact -->
    <section id="contact" class="py-20 header-bg text-white">
        <div class="max-w-2xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
            <h3 class="text-4xl font-extrabold mb-4">Prêt pour une collaboration en 2026 ?</h3>
            <p class="text-lg mb-8 text-gray-300">
                Je suis à la recherche d'une opportunité en Stage ou en Alternance (Juriste, Compliance Officer) à partir de janvier 2026. Contactez-moi directement.
            </p>
            <div class="space-y-4">
                <p class="text-2xl font-bold">Email : syrachidtraore@hotmail.com</p>
                <p class="text-2xl font-bold">Téléphone : 0758587177</p>
                <a href="https://www.linkedin.com/in/sy-rachid-salif-dieudonné-traoré" target="_blank" class="inline-flex items-center px-6 py-3 bg-blue-600 text-white font-semibold rounded-xl hover:bg-blue-700 transition duration-300 shadow-lg">
                    <svg class="w-5 h-5 mr-2" fill="currentColor" viewBox="0 0 20 20" xmlns="http://www.w3.org/2000/svg" role="img" aria-labelledby="linkedin-icon-title"><title id="linkedin-icon-title">Icône LinkedIn</title><path d="M20 7.35v10.3h-4.2V8.34c0-1.85-.66-3.1-2.28-3.1-1.24 0-1.98.83-2.31 1.64h-.03V7.35h-4.2V17.65h-4.2V7.35H5.06v1.98h.03c.27-.47.78-.83 1.94-.83 1.15 0 2.22.78 2.22 2.68v7.62h4.2v-8.2c0-1.2.82-2.1 2.2-2.1 1.3 0 2.2.9 2.2 2.1v8.2h4.2V7.35zM.44 2.82C.44 1.28 1.72 0 3.32 0s2.88 1.28 2.88 2.82c0 1.54-1.28 2.82-2.88 2.82S.44 4.36.44 2.82z"></path></svg>
                    Voir le Profil LinkedIn
                </a>
            </div>
        </div>
    </section>
    </main>

    <footer class="bg-gray-900 text-center text-gray-500 p-4 text-sm">
        <p>© 2025 TRAORÉ Sy Rachid. Portfolio Juridique PI/IT.</p>
    </footer>

    <script>
        // --- UTILS & HELPERS ---
        async function fetchWithRetry(url, options, maxRetries = 5) {
            for (let i = 0; i < maxRetries; i++) {
                try {
                    const response = await fetch(url, options);
                    if (response.ok) return response;
                    const delay = Math.pow(2, i) * 1000;
                    await new Promise(resolve => setTimeout(resolve, delay));
                } catch (error) {
                    console.error(`Fetch failed (retry attempt ${i + 1}):`, error);
                    const delay = Math.pow(2, i) * 1000;
                    await new Promise(resolve => setTimeout(resolve, delay));
                }
            }
            throw new Error(`API request failed after ${maxRetries} retries.`);
        }
        function base64ToArrayBuffer(base64) {
            const binaryString = window.atob(base64);
            const len = binaryString.length;
            const bytes = new Uint8Array(len);
            for (let i = 0; i < len; i++) {
                bytes[i] = binaryString.charCodeAt(i);
            }
            return bytes.buffer;
        }
        function pcmToWav(pcmData, sampleRate) {
            const numChannels = 1;
            const bitsPerSample = 16;
            const byteRate = sampleRate * numChannels * (bitsPerSample / 8);
            const blockAlign = numChannels * (bitsPerSample / 8);
            const dataSize = pcmData.byteLength;
            const buffer = new ArrayBuffer(44 + dataSize);
            const view = new DataView(buffer);
            view.setUint32(0, 0x52494646, false); // "RIFF"
            view.setUint32(4, 36 + dataSize, true);
            view.setUint32(8, 0x57415645, false); // "WAVE"
            view.setUint32(12, 0x666d7420, false); // "fmt "
            view.setUint32(16, 16, true);
            view.setUint16(20, 1, true);
            view.setUint16(22, numChannels, true);
            view.setUint32(24, sampleRate, true);
            view.setUint32(28, byteRate, true);
            view.setUint16(32, blockAlign, true);
            view.setUint16(34, bitsPerSample, true);
            view.setUint32(36, 0x64617461, false); // "data"
            view.setUint32(40, dataSize, true);
            const pcm16 = new Int16Array(pcmData);
            for (let i = 0; i < pcm16.length; i++) {
                view.setInt16(44 + i * 2, pcm16[i], true);
            }
            return new Blob([view], { type: 'audio/wav' });
        }

        // --- GEMINI TEXT GENERATION FEATURES ---
        async function generateCoverLetter() {
            const companyName = document.getElementById('company-name-input').value.trim();
            const jobTitle = document.getElementById('job-title-input').value.trim();
            const outputWrapper = document.getElementById('cover-letter-output-wrapper');
            const outputDiv = document.getElementById('cover-letter-output');
            const loader = document.getElementById('cover-letter-loader');
            if (!companyName || !jobTitle) {
                outputDiv.innerHTML = '<p class="text-red-600">Veuillez renseigner le nom de l\'entreprise et le poste visé.</p>';
                outputWrapper.style.display = 'block';
                return;
            }
            outputWrapper.style.display = 'none';
            loader.style.display = 'block';
            const systemPrompt = "Vous êtes un coach de carrière expert assistant un juriste spécialisé, Sy Rachid TRAORÉ, à rédiger une lettre de motivation percutante. Utilisez le contexte fourni sur son profil pour rédiger une lettre formelle, professionnelle et personnalisée en français. La lettre doit démontrer clairement l'adéquation de son profil avec le poste et l'entreprise ciblés.";
            const userQuery = `Rédigez une lettre de motivation pour Sy Rachid TRAORÉ. Entreprise destinataire : ${companyName}. Poste visé : ${jobTitle}. Contexte du profil de Sy Rachid : ${portfolioContext}`;
            const payload = { contents: [{ parts: [{ text: userQuery }] }], systemInstruction: { parts: [{ text: systemPrompt }] } };
            try {
                const response = await fetchWithRetry(GEMINI_API_URL, { method: 'POST', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify(payload) });
                const result = await response.json();
                const text = result.candidates?.[0]?.content?.parts?.[0]?.text || "Erreur lors de la génération.";
                const formattedHtml = text.replace(/\*\*(.*?)\*\*/g, '<strong>$1</strong>').replace(/\n/g, '<br>');
                outputDiv.innerHTML = formattedHtml;
                outputWrapper.style.display = 'block';
            } catch (error) {
                console.error("Erreur API:", error);
                outputDiv.innerHTML = `<p class="text-red-600">Une erreur technique est survenue.</p>`;
                outputWrapper.style.display = 'block';
            } finally {
                loader.style.display = 'none';
            }
        }
        
        async function analyzeNDAClause() {
            const clause = document.getElementById('nda-clause-input').value.trim();
            const outputWrapper = document.getElementById('nda-clause-output-wrapper');
            const outputDiv = document.getElementById('nda-clause-output');
            const loader = document.getElementById('nda-clause-loader');
            if (!clause) {
                outputDiv.innerHTML = '<p class="text-red-600">Veuillez coller une clause à analyser.</p>';
                outputWrapper.style.display = 'block';
                return;
            }
            outputWrapper.style.display = 'none';
            loader.style.display = 'block';
            const systemPrompt = "Vous êtes un avocat senior spécialisé en droit des contrats et PI. Un juriste junior vous soumet une clause de Non-Disclosure Agreement (NDA) pour relecture. Votre analyse, en français, doit être constructive et pédagogique. Structurez votre réponse avec les titres en gras suivants : '**Points Forts**', '**Points de Vigilance**', et '**Suggestions d'Amélioration**'. Sous chaque titre, utilisez des tirets pour lister les points.";
            const userQuery = `Veuillez analyser la clause de NDA suivante : "${clause}"`;
            const payload = { contents: [{ parts: [{ text: userQuery }] }], systemInstruction: { parts: [{ text: systemPrompt }] } };
            try {
                const response = await fetchWithRetry(GEMINI_API_URL, { method: 'POST', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify(payload) });
                const result = await response.json();
                const text = result.candidates?.[0]?.content?.parts?.[0]?.text || "Erreur lors de l'analyse.";
                const formattedHtml = text.replace(/\*\*(.*?)\*\*/g, '<strong>$1</strong>').replace(/\n/g, '<br>');
                outputDiv.innerHTML = formattedHtml;
                outputWrapper.style.display = 'block';
            } catch (error) {
                console.error("Erreur API:", error);
                outputDiv.innerHTML = `<p class="text-red-600">Une erreur technique est survenue.</p>`;
                outputWrapper.style.display = 'block';
            } finally {
                loader.style.display = 'none';
            }
        }

        async function compareClauses() {
            const clauseA = document.getElementById('clause-a-input').value.trim();
            const clauseB = document.getElementById('clause-b-input').value.trim();
            const outputWrapper = document.getElementById('compare-clauses-output-wrapper');
            const outputDiv = document.getElementById('compare-clauses-output');
            const loader = document.getElementById('compare-clauses-loader');

            if (!clauseA || !clauseB) {
                outputDiv.innerHTML = '<p class="text-red-600">Veuillez fournir les deux clauses à comparer.</p>';
                outputWrapper.style.display = 'block';
                return;
            }
            outputWrapper.style.display = 'none';
            loader.style.display = 'block';
            
            const systemPrompt = "Vous êtes un expert en négociation de contrats. Comparez les deux clauses juridiques fournies (Clause A et Clause B). Fournissez une analyse claire et structurée en français, avec les titres en gras suivants : '**Ajouts (de A à B)**', '**Suppressions (de A à B)**', et '**Analyse des Implications Juridiques**'. Expliquez l'impact concret des changements.";
            const userQuery = `Comparez ces deux clauses.\n\n**Clause A (Originale) :**\n"${clauseA}"\n\n**Clause B (Modifiée) :**\n"${clauseB}"`;

            const payload = { contents: [{ parts: [{ text: userQuery }] }], systemInstruction: { parts: [{ text: systemPrompt }] } };
            try {
                const response = await fetchWithRetry(GEMINI_API_URL, { method: 'POST', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify(payload) });
                const result = await response.json();
                const text = result.candidates?.[0]?.content?.parts?.[0]?.text || "Erreur lors de la comparaison.";
                const formattedHtml = text.replace(/\*\*(.*?)\*\*/g, '<strong>$1</strong>').replace(/\n/g, '<br>');
                outputDiv.innerHTML = formattedHtml;
                outputWrapper.style.display = 'block';
            } catch (error) {
                console.error("Erreur API:", error);
                outputDiv.innerHTML = `<p class="text-red-600">Une erreur technique est survenue.</p>`;
                outputWrapper.style.display = 'block';
            } finally {
                loader.style.display = 'none';
            }
        }

        async function generateLegalWatch() {
            const outputWrapper = document.getElementById('legal-watch-output-wrapper');
            const outputDiv = document.getElementById('legal-watch-output');
            const sourcesDiv = document.getElementById('legal-watch-sources');
            const loader = document.getElementById('legal-watch-loader');
            outputWrapper.style.display = 'none';
            outputDiv.innerHTML = '';
            sourcesDiv.innerHTML = '';
            loader.style.display = 'block';
            const systemPrompt = "Vous êtes un juriste expert en veille stratégique. Synthétisez les résultats de recherche pour rédiger un bulletin de veille juridique concis en français. Le bulletin doit couvrir les 3 actualités les plus pertinentes et récentes (moins d'un mois si possible) sur les thèmes combinés du droit de l'Intelligence Artificielle (notamment l'AI Act), de la Propriété Intellectuelle, et du RGPD. Pour chaque actualité, créez un titre en gras, suivi d'un résumé de 2-3 phrases. Terminez chaque résumé par le numéro de la source entre crochets, comme [1].";
            const userQuery = "Quelles sont les dernières actualités juridiques en IA, PI et RGPD ?";
            const payload = { contents: [{ parts: [{ text: userQuery }] }], systemInstruction: { parts: [{ text: systemPrompt }] }, tools: [{ "google_search": {} }] };
            try {
                const response = await fetchWithRetry(GEMINI_API_URL, { method: 'POST', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify(payload) });
                const result = await response.json();
                const candidate = result.candidates?.[0];
                const text = candidate?.content?.parts?.[0]?.text || "Aucune actualité pertinente trouvée récemment.";
                const formattedHtml = text.replace(/\*\*(.*?)\*\*/g, '<strong>$1</strong>').replace(/\n/g, '<br>');
                outputDiv.innerHTML = formattedHtml;
                let sourcesHtml = '<strong>Sources :</strong><ul class="list-disc list-inside pl-2 mt-1">';
                const groundingMetadata = candidate?.groundingMetadata;
                if (groundingMetadata && groundingMetadata.groundingAttributions) {
                    groundingMetadata.groundingAttributions.forEach((attribution, index) => {
                        const uri = attribution.web?.uri;
                        const title = attribution.web?.title;
                        if(uri && title) {
                            sourcesHtml += `<li>[${index + 1}] <a href="${uri}" target="_blank" class="text-blue-600 hover:underline">${title}</a></li>`;
                        }
                    });
                }
                sourcesHtml += '</ul>';
                sourcesDiv.innerHTML = sourcesHtml;
                outputWrapper.style.display = 'block';
            } catch (error) {
                console.error("Erreur API:", error);
                outputDiv.innerHTML = `<p class="text-red-600">Une erreur technique est survenue lors de la recherche.</p>`;
                outputWrapper.style.display = 'block';
            } finally {
                loader.style.display = 'none';
            }
        }

        async function simulateLegalSearch() {
            const topic = document.getElementById('legal-search-input').value.trim();
            const outputWrapper = document.getElementById('legal-search-output-wrapper');
            const outputDiv = document.getElementById('legal-search-output');
            const loader = document.getElementById('legal-search-loader');
            if (!topic) {
                outputDiv.innerHTML = '<p class="text-red-600">Veuillez entrer un sujet de recherche.</p>';
                outputWrapper.style.display = 'block';
                return;
            }
            outputWrapper.style.display = 'none';
            loader.style.display = 'block';
            const systemPrompt = "Vous êtes un juriste expert, familier avec les bases de données juridiques françaises (LexisNexis, Lamyline, Dalloz, Lexbase, Doctrine, Doctrinal). Pour le sujet de recherche donné, simulez les types de résultats que vous vous attendriez à trouver. Votre réponse doit être structurée avec des titres clairs et en gras pour chaque type de source : '**Jurisprudence Clé**', '**Doctrine de Référence**' (articles, thèses), et '**Sources Pratiques**' (fiches pratiques, modèles d'actes). Sous chaque titre, donnez 2-3 exemples spécifiques et réalistes de ce que l'on pourrait trouver, en mentionnant la source probable (ex: 'un fascicule LexisNexis', 'un article dans la revue Dalloz IP/IT', 'une décision de la Cour de cassation disponible sur Légifrance').";
            const userQuery = `Simulez une recherche juridique sur le thème : "${topic}"`;
            const payload = { contents: [{ parts: [{ text: userQuery }] }], systemInstruction: { parts: [{ text: systemPrompt }] } };
            try {
                const response = await fetchWithRetry(GEMINI_API_URL, { method: 'POST', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify(payload) });
                const result = await response.json();
                const text = result.candidates?.[0]?.content?.parts?.[0]?.text || "Erreur lors de la simulation.";
                const formattedHtml = text.replace(/\*\*(.*?)\*\*/g, '<strong>$1</strong>').replace(/\n/g, '<br>');
                outputDiv.innerHTML = formattedHtml;
                outputWrapper.style.display = 'block';
            } catch (error) {
                console.error("Erreur API:", error);
                outputDiv.innerHTML = `<p class="text-red-600">Une erreur technique est survenue.</p>`;
                outputWrapper.style.display = 'block';
            } finally {
                loader.style.display = 'none';
            }
        }


        // --- GEMINI TEXT-TO-SPEECH (TTS) ---
        async function playGeneratedAudio(elementId, buttonElement) {
            const contentElement = document.getElementById(elementId);
            if (!contentElement || !contentElement.innerText) return;
            const textToSpeak = contentElement.innerText;
            const originalIcon = buttonElement.innerHTML;
            buttonElement.innerHTML = `<svg class="w-5 h-5 animate-spin" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24"><circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle><path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z"></path></svg>`;
            buttonElement.disabled = true;
            const payload = {
                contents: [{ parts: [{ text: `Dites de manière professionnelle et claire : ${textToSpeak}` }] }],
                generationConfig: { responseModalities: ["AUDIO"], speechConfig: { voiceConfig: { prebuiltVoiceConfig: { voiceName: "Charon" } } } },
                model: "gemini-2.5-flash-preview-tts"
            };
            try {
                const response = await fetchWithRetry(GEMINI_TTS_API_URL, { method: 'POST', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify(payload) });
                const result = await response.json();
                const part = result?.candidates?.[0]?.content?.parts?.[0];
                const audioData = part?.inlineData?.data;
                const mimeType = part?.inlineData?.mimeType;
                if (audioData && mimeType?.startsWith("audio/")) {
                    const sampleRate = parseInt(mimeType.match(/rate=(\d+)/)[1], 10);
                    const pcmData = base64ToArrayBuffer(audioData);
                    const wavBlob = pcmToWav(pcmData, sampleRate);
                    const audioUrl = URL.createObjectURL(wavBlob);
                    const audio = new Audio(audioUrl);
                    audio.play();
                    audio.onended = () => {
                        buttonElement.innerHTML = originalIcon;
                        buttonElement.disabled = false;
                        URL.revokeObjectURL(audioUrl);
                    };
                } else {
                    throw new Error("Données audio non valides.");
                }
            } catch (error) {
                console.error("Erreur API TTS:", error);
                buttonElement.innerHTML = originalIcon;
                buttonElement.disabled = false;
            }
        }
    </script>
</body>
</html>

