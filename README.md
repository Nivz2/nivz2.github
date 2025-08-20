# nivz2.github
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CodeMasters Academy - Escola de Programação para Jovens</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Fredoka+One&family=Nunito:wght@400;600;700&display=swap');
        
        :root {
            --primary: #5F46F8;
            --secondary: #FF6B6B;
            --accent: #4FD1C5;
            --dark: #2D3748;
            --light: #F7FAFC;
        }
        
        body {
            font-family: 'Nunito', sans-serif;
            background-color: #F7FAFC;
            color: #2D3748;
        }
        
        .title-font {
            font-family: 'Fredoka One', cursive;
        }
        
        .gradient-bg {
            background: linear-gradient(135deg, #5F46F8 0%, #4FD1C5 100%);
        }
        
        .card-hover {
            transition: all 0.3s ease;
        }
        
        .card-hover:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.1);
        }
        
        .pulse {
            animation: pulse 2s infinite;
        }
        
        @keyframes pulse {
            0% {
                transform: scale(1);
            }
            50% {
                transform: scale(1.05);
            }
            100% {
                transform: scale(1);
            }
        }
        
        .hero-img {
            clip-path: polygon(0 0, 100% 0, 100% 90%, 0 100%);
        }
    </style>
</head>
<body>
    <!-- Navigation -->
    <nav class="bg-white shadow-lg">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex justify-between h-16">
                <div class="flex items-center">
                    <div class="flex-shrink-0 flex items-center">
                        <img src="https://placehold.co/50x50" alt="Logo CodeMasters: círculo azul com um robô amarelo sorrindo no centro" class="h-8 w-8 rounded-full">
                        <span class="title-font text-xl ml-2 text-purple-600">CodeMasters</span>
                    </div>
                </div>
                <div class="hidden md:ml-6 md:flex md:items-center md:space-x-8">
                    <a href="#cursos" class="text-gray-700 hover:text-purple-600 px-3 py-2 text-sm font-medium">Cursos</a>
                    <a href="#beneficios" class="text-gray-700 hover:text-purple-600 px-3 py-2 text-sm font-medium">Benefícios</a>
                    <a href="#metodologia" class="text-gray-700 hover:text-purple-600 px-3 py-2 text-sm font-medium">Metodologia</a>
                    <a href="#depoimentos" class="text-gray-700 hover:text-purple-600 px-3 py-2 text-sm font-medium">Depoimentos</a>
                    <a href="#contato" class="text-gray-700 hover:text-purple-600 px-3 py-2 text-sm font-medium">Contato</a>
                </div>
                <div class="flex items-center">
                    <a href="#inscreva-se" class="ml-8 inline-flex items-center px-4 py-2 border border-transparent text-sm font-medium rounded-md shadow-sm text-white bg-purple-600 hover:bg-purple-700 focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-purple-500">
                        Comece Agora
                    </a>
                </div>
            </div>
        </div>
    </nav>

    <!-- Hero Section -->
    <div class="gradient-bg hero-img">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-16 md:py-24">
            <div class="md:flex md:items-center md:justify-between">
                <div class="md:w-1/2 text-white">
                    <h1 class="title-font text-4xl md:text-5xl lg:text-6xl mb-4">
                        Aprenda Programação <br> Divertindo-se!
                    </h1>
                    <p class="text-lg md:text-xl mb-8">
                        Transforme a paixão por tecnologia em habilidades reais com nossos cursos projetados especialmente para crianças e adolescentes.
                    </p>
                    <div class="flex flex-col sm:flex-row space-y-4 sm:space-y-0 sm:space-x-4">
                        <a href="#inscreva-se" class="bg-white text-purple-600 px-6 py-3 rounded-lg font-bold text-center hover:bg-gray-100 transition duration-300">
                            Comece Agora - Grátis
                        </a>
                        <a href="#cursos" class="bg-transparent border-2 border-white text-white px-6 py-3 rounded-lg font-bold text-center hover:bg-white hover:text-purple-600 transition duration-300">
                            Conheça os Cursos
                        </a>
                    </div>
                </div>
                <div class="md:w-1/2 mt-8 md:mt-0 flex justify-center">
                    <img src="https://placehold.co/600x400" alt="Grupo diversificado de crianças de 8-15 anos programando em computadores, sorrindo e colaborando em um ambiente moderno de aprendizado" class="rounded-xl shadow-2xl pulse">
                </div>
            </div>
        </div>
    </div>

    <!-- Stats Section -->
    <div class="bg-white py-12">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid grid-cols-1 gap-8 sm:grid-cols-2 lg:grid-cols-4">
                <div class="text-center">
                    <div class="text-4xl font-bold text-purple-600 mb-2">10+</div>
                    <div class="text-gray-600">Cursos Disponíveis</div>
                </div>
                <div class="text-center">
                    <div class="text-4xl font-bold text-purple-600 mb-2">5.000+</div>
                    <div class="text-gray-600">Alunos Ativos</div>
                </div>
                <div class="text-center">
                    <div class="text-4xl font-bold text-purple-600 mb-2">97%</div>
                    <div class="text-gray-600">Satisfação dos Alunos</div>
                </div>
                <div class="text-center">
                    <div class="text-4xl font-bold text-purple-600 mb-2">12-17</div>
                    <div class="text-gray-600">Idade Média dos Alunos</div>
                </div>
            </div>
        </div>
    </div>

    <!-- Cursos Section -->
    <section id="cursos" class="py-16 bg-gray-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center mb-12">
                <h2 class="title-font text-3xl md:text-4xl font-bold text-gray-900 mb-4">
                    Nossos Cursos
                </h2>
                <p class="max-w-2xl mx-auto text-gray-600">
                    Programas cuidadosamente projetados para diferentes níveis de conhecimento e idade.
                </p>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
                <!-- Curso 1 -->
                <div class="bg-white rounded-xl shadow-md overflow-hidden card-hover">
                    <div class="bg-purple-100 h-48 flex items-center justify-center">
                        <img src="https://placehold.co/400x300" alt="Children learning Scratch programming with colorful blocks on a computer screen" class="h-full w-full object-cover">
                    </div>
                    <div class="p-6">
                        <div class="flex items-center mb-2">
                            <span class="inline-block px-3 py-1 text-xs font-semibold text-purple-600 bg-purple-100 rounded-full">Iniciante</span>
                        </div>
                        <h3 class="text-xl font-bold text-gray-900 mb-2">Introdução à Programação com Scratch</h3>
                        <p class="text-gray-600 mb-4">Aprenda conceitos fundamentais de programação criando jogos e animações.</p>
                        <div class="flex justify-between items-center">
                            <span class="text-sm text-gray-500">8-12 anos</span>
                            <a href="#" class="text-purple-600 hover:text-purple-800 font-medium">Saiba mais →</a>
                        </div>
                    </div>
                </div>

                <!-- Curso 2 -->
                <div class="bg-white rounded-xl shadow-md overflow-hidden card-hover">
                    <div class="bg-teal-100 h-48 flex items-center justify-center">
                        <img src="https://placehold.co/400x300" alt="Teenage students working with Python code on laptops in a classroom" class="h-full w-full object-cover">
                    </div>
                    <div class="p-6">
                        <div class="flex items-center mb-2">
                            <span class="inline-block px-3 py-1 text-xs font-semibold text-teal-600 bg-teal-100 rounded-full">Intermediário</span>
                        </div>
                        <h3 class="text-xl font-bold text-gray-900 mb-2">Python para Jovens Criadores</h3>
                        <p class="text-gray-600 mb-4">Domine Python criando projetos reais como jogos, aplicativos e automações.</p>
                        <div class="flex justify-between items-center">
                            <span class="text-sm text-gray-500">12-16 anos</span>
                            <a href="#" class="text-purple-600 hover:text-purple-800 font-medium">Saiba mais →</a>
                        </div>
                    </div>
                </div>

                <!-- Curso 3 -->
                <div class="bg-white rounded-xl shadow-md overflow-hidden card-hover">
                    <div class="bg-indigo-100 h-48 flex items-center justify-center">
                        <img src="https://placehold.co/400x300" alt="Advanced students developing a website with HTML, CSS and JavaScript in a coding academy" class="h-full w-full object-cover">
                    </div>
                    <div class="p-6">
                        <div class="flex items-center mb-2">
                            <span class="inline-block px-3 py-1 text-xs font-semibold text-indigo-600 bg-indigo-100 rounded-full">Avançado</span>
                        </div>
                        <h3 class="text-xl font-bold text-gray-900 mb-2">Desenvolvimento Web para Adolescentes</h3>
                        <p class="text-gray-600 mb-4">Crie websites impressionantes com HTML, CSS e JavaScript.</p>
                        <div class="flex justify-between items-center">
                            <span class="text-sm text-gray-500">14-18 anos</span>
                            <a href="#" class="text-purple-600 hover:text-purple-800 font-medium">Saiba mais →</a>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Benefícios Section -->
    <section id="beneficios" class="py-16 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center mb-12">
                <h2 class="title-font text-3xl md:text-4xl font-bold text-gray-900 mb-4">
                    Por que escolher a CodeMasters?
                </h2>
                <p class="max-w-2xl mx-auto text-gray-600">
                    Nossa abordagem única prepara os jovens para o futuro da tecnologia.
                </p>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
                <div class="text-center">
                    <div class="bg-purple-100 w-20 h-20 mx-auto rounded-full flex items-center justify-center mb-4">
                        <svg xmlns="http://www.w3.org/2000/svg" class="h-10 w-10 text-purple-600" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z" />
                        </svg>
                    </div>
                    <h3 class="text-xl font-bold text-gray-900 mb-2">Aprendizado Acelerado</h3>
                    <p class="text-gray-600">Metodologia que acelera o aprendizado com projetos práticos desde o primeiro dia.</p>
                </div>
                <div class="text-center">
                    <div class="bg-teal-100 w-20 h-20 mx-auto rounded-full flex items-center justify-center mb-4">
                        <svg xmlns="http://www.w3.org/2000/svg" class="h-10 w-10 text-teal-600" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 15v2m-6 4h12a2 2 0 002-2v-6a2 2 0 00-2-2H6a2 2 0 00-2 2v6a2 2 0 002 2zm10-10V7a4 4 0 00-8 0v4h8z" />
                        </svg>
                    </div>
                    <h3 class="text-xl font-bold text-gray-900 mb-2">Segurança Digital</h3>
                    <p class="text-gray-600">Ambiente seguro e supervisionado para crianças e adolescentes aprenderem online.</p>
                </div>
                <div class="text-center">
                    <div class="bg-indigo-100 w-20 h-20 mx-auto rounded-full flex items-center justify-center mb-4">
                        <svg xmlns="http://www.w3.org/2000/svg" class="h-10 w-10 text-indigo-600" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 20l4-16m4 4l4 4-4 4M6 16l-4-4 4-4" />
                        </svg>
                    </div>
                    <h3 class="text-xl font-bold text-gray-900 mb-2">Professores Especializados</h3>
                    <p class="text-gray-600">Educadores com experiência em ensinar programação para jovens.</p>
                </div>
                <div class="text-center">
                    <div class="bg-pink-100 w-20 h-20 mx-auto rounded-full flex items-center justify-center mb-4">
                        <svg xmlns="http://www.w3.org/2000/svg" class="h-10 w-10 text-pink-600" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 7h8m0 0v8m0-8l-8 8-4-4-6 6" />
                        </svg>
                    </div>
                    <h3 class="text-xl font-bold text-gray-900 mb-2">Portfólio de Projetos</h3>
                    <p class="text-gray-600">Cada aluno desenvolve um portfólio de projetos reais para mostrar suas habilidades.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Metodologia Section -->
    <section id="metodologia" class="py-16 bg-gray-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="md:flex md:items-center md:space-x-16">
                <div class="md:w-1/2 mb-8 md:mb-0">
                    <img src="https://placehold.co/600x400" alt="Educational infographic showing CodeMasters learning methodology with icons for active learning, projects, and mentorship" class="rounded-xl shadow-lg">
                </div>
                <div class="md:w-1/2">
                    <h2 class="title-font text-3xl md:text-4xl font-bold text-gray-900 mb-6">
                        Nossa Metodologia Exclusiva
                    </h2>
                    <div class="space-y-4">
                        <div class="flex items-start">
                            <div class="flex-shrink-0 mt-1">
                                <div class="bg-purple-600 rounded-full w-6 h-6 flex items-center justify-center">
                                    <span class="text-white text-sm font-bold">1</span>
                                </div>
                            </div>
                            <div class="ml-4">
                                <h3 class="text-lg font-bold text-gray-900">Aprendizado Baseado em Projetos</h3>
                                <p class="text-gray-600 mt-1">Os alunos criam projetos reais desde o início, aplicando conceitos de forma prática.</p>
                            </div>
                        </div>
                        <div class="flex items-start">
                            <div class="flex-shrink-0 mt-1">
                                <div class="bg-purple-600 rounded-full w-6 h-6 flex items-center justify-center">
                                    <span class="text-white text-sm font-bold">2</span>
                                </div>
                            </div>
                            <div class="ml-4">
                                <h3 class="text-lg font-bold text-gray-900">Desenvolvimento de Pensamento Computacional</h3>
                                <p class="text-gray-600 mt-1">Mais do que código, ensinamos a resolver problemas como um programador.</p>
                            </div>
                        </div>
                        <div class="flex items-start">
                            <div class="flex-shrink-0 mt-1">
                                <div class="bg-purple-600 rounded-full w-6 h-6 flex items-center justify-center">
                                    <span class="text-white text-sm font-bold">3</span>
                                </div>
                            </div>
                            <div class="ml-4">
                                <h3 class="text-lg font-bold text-gray-900">Ensino Personalizado</h3>
                                <p class="text-gray-600 mt-1">Adaptamos o ritmo e os projetos de acordo com o perfil e interesses de cada aluno.</p>
                            </div>
                        </div>
                        <div class="flex items-start">
                            <div class="flex-shrink-0 mt-1">
                                <div class="bg-purple-600 rounded-full w-6 h-6 flex items-center justify-center">
                                    <span class="text-white text-sm font-bold">4</span>
                                </div>
                            </div>
                            <div class="ml-4">
                                <h3 class="text-lg font-bold text-gray-900">Comunidade de Aprendizagem</h3>
                                <p class="text-gray-600 mt-1">Os estudantes aprendem colaborando e compartilhando conhecimentos.</p>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Depoimentos Section -->
    <section id="depoimentos" class="py-16 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center mb-12">
                <h2 class="title-font text-3xl md:text-4xl font-bold text-gray-900 mb-4">
                    O que dizem nossos alunos
                </h2>
                <p class="max-w-2xl mx-auto text-gray-600">
                    Veja como a CodeMasters está transformando a vida de jovens programadores.
                </p>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
                <div class="bg-gray-50 rounded-xl p-6">
                    <div class="flex items-center mb-4">
                        <img src="https://placehold.co/50x50" alt="Maria Santos, 14 anos, aluna de Python na CodeMasters" class="w-12 h-12 rounded-full">
                        <div class="ml-4">
                            <h4 class="font-bold text-gray-900">Maria Santos</h4>
                            <p class="text-sm text-gray-600">14 anos, Aluna Python</p>
                        </div>
                    </div>
                    <p class="text-gray-700 italic">
                        "Na CodeMasters aprendi a criar meu primeiro jogo em Python! Os professores explicam muito bem e temos muitos desafios interessantes."
                    </p>
                    <div class="mt-4">
                        <div class="flex text-yellow-400">
                            <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" viewBox="0 0 20 20" fill="currentColor">
                                <path d="M9.049 2.927c.3-.921 1.603-.921 1.902 0l1.07 3.292a1 1 0 00.95.69h3.462c.969 0 1.371 1.24.588 1.81l-2.8 2.034a1 1 0 00-.364 1.118l1.07 3.292c.3.921-.755 1.688-1.54 1.118l-2.8-2.034a1 1 0 00-1.175 0l-2.8 2.034c-.784.57-1.838-.197-1.539-1.118l1.07-3.292a1 1 0 00-.364-1.118L2.98 8.72c-.783-.57-.38-1.81.588-1.81h3.461a1 1 0 00.951-.69l1.07-3.292z" />
                            </svg>
                            <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" viewBox="0 0 20 20" fill="currentColor">
                                <path d="M9.049 2.927c.3-.921 1.603-.921 1.902 0l1.07 3.292a1 1 0 00.95.69h3.462c.969 0 1.371 1.24.588 1.81l-2.8 2.034a1 1 0 00-.364 1.118l1.07 3.292c.3.921-.755 1.688-1.54 1.118l-2.8-2.034a1 1 0 00-1.175 0l-2.8 2.034c-.784.57-1.838-.197-1.539-1.118l1.07-3.292a1 1 0 00-.364-1.118L2.98 8.72c-.783-.57-.38-1.81.588-1.81h3.461a1 1 
