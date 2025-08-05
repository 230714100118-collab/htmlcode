<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Raj Rajeswari Chakra - Portfolio</title>
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f8fafc; /* Light gray background */
            color: #334155; /* Dark slate gray text */
        }
        .section-title {
            position: relative;
            display: inline-block;
            padding-bottom: 0.5rem;
            margin-bottom: 2rem;
        }
        .section-title::after {
            content: '';
            position: absolute;
            left: 0;
            bottom: 0;
            width: 50%;
            height: 4px;
            background-color: #6366f1; /* Indigo */
            border-radius: 9999px;
        }
        .nav-link:hover {
            color: #6366f1; /* Indigo */
            transform: translateY(-2px);
            transition: all 0.2s ease-in-out;
        }
        .btn-primary {
            background-color: #6366f1; /* Indigo */
            color: white;
            padding: 0.75rem 1.5rem;
            border-radius: 0.5rem;
            transition: background-color 0.3s ease;
        }
        .btn-primary:hover {
            background-color: #4f46e5; /* Darker Indigo */
        }
        .card {
            background-color: white;
            border-radius: 0.75rem;
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
            padding: 1.5rem;
            transition: transform 0.3s ease;
        }
        .card:hover {
            transform: translateY(-5px);
        }
        .skill-badge {
            background-color: #e0e7ff; /* Light indigo */
            color: #4338ca; /* Darker indigo */
            padding: 0.5rem 1rem;
            border-radius: 9999px;
            font-weight: 600;
            margin: 0.25rem;
            display: inline-block;
        }
        .project-image {
            border-radius: 0.75rem;
            object-fit: cover;
            width: 100%;
            height: 200px;
        }
    </style>
</head>
<body class="antialiased leading-normal tracking-wide">

    <!-- Navigation Bar -->
    <nav class="bg-white shadow-sm py-4 px-6 md:px-12 sticky top-0 z-50">
        <div class="container mx-auto flex justify-between items-center">
            <a href="#" class="text-2xl font-bold text-gray-800 rounded-md p-2">Raj Rajeswari Chakra</a>
            <div class="hidden md:flex space-x-8">
                <a href="#about" class="nav-link text-gray-600 hover:text-indigo-600 transition duration-200">About</a>
                <a href="#skills" class="nav-link text-gray-600 hover:text-indigo-600 transition duration-200">Skills</a>
                <a href="#education" class="nav-link text-gray-600 hover:text-indigo-600 transition duration-200">Education</a>
                <a href="#projects" class="nav-link text-gray-600 hover:text-indigo-600 transition duration-200">Projects</a>
                <a href="#contact" class="nav-link text-gray-600 hover:text-indigo-600 transition duration-200">Contact</a>
            </div>
            <!-- Mobile Menu Button (Hamburger) -->
            <button id="mobile-menu-button" class="md:hidden focus:outline-none">
                <svg class="w-6 h-6 text-gray-600" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16m-7 6h7"></path>
                </svg>
            </button>
        </div>
        <!-- Mobile Menu (Hidden by default) -->
        <div id="mobile-menu" class="hidden md:hidden mt-4 space-y-2">
            <a href="#about" class="block py-2 px-4 text-gray-700 hover:bg-gray-100 rounded-md">About</a>
            <a href="#skills" class="block py-2 px-4 text-gray-700 hover:bg-gray-100 rounded-md">Skills</a>
            <a href="#education" class="block py-2 px-4 text-gray-700 hover:bg-gray-100 rounded-md">Education</a>
            <a href="#projects" class="block py-2 px-4 text-gray-700 hover:bg-gray-100 rounded-md">Projects</a>
            <a href="#contact" class="block py-2 px-4 text-gray-700 hover:bg-gray-100 rounded-md">Contact</a>
        </div>
    </nav>

    <!-- Hero Section -->
    <header class="bg-gradient-to-r from-indigo-500 to-purple-600 text-white py-20 px-6 md:px-12 text-center">
        <div class="container mx-auto">
            <img src="img.jpg.jpg" alt="Profile Picture" class="rounded-full w-48 h-48 mx-auto mb-6 border-4 border-white shadow-lg"> <!-- Changed w-36 h-36 to w-48 h-48 -->
            <h1 class="text-4xl md:text-5xl font-extrabold mb-4">Hi, I'm Raj Rajeswari Chakra</h1>
            <p class="text-xl md:text-2xl mb-8">A tech-savvy and curious individual with a strong passion for computers and software development.</p>
            <a href="#projects" class="btn-primary text-lg font-semibold inline-block shadow-lg hover:shadow-xl">View My Work</a>
        </div>
    </header>

    <main class="container mx-auto py-12 px-6 md:px-12">

        <!-- About Section -->
        <section id="about" class="mb-16">
            <h2 class="text-3xl font-bold section-title mb-8">About Me</h2>
            <div class="card p-6 md:p-8">
                <p class="text-lg leading-relaxed text-gray-700">
                    I am a tech-savvy and curious individual with a strong passion for computers and software development. Currently pursuing a career in BCA, I am eager to deepen my knowledge in programming, data structures, and emerging technologies. I aim to build a future in the IT industry where I can contribute through innovative thinking and continuous learning.
                </p>
                <p class="text-lg leading-relaxed text-gray-700 mt-4">
                    In my free time, I enjoy <span class="font-semibold">Photography, Dancing, and Travelling</span>.
                </p>
            </div>
        </section>

        <!-- Skills Section -->
        <section id="skills" class="mb-16">
            <h2 class="text-3xl font-bold section-title mb-8">Skills</h2>
            <div class="card p-6 md:p-8">
                <h3 class="text-xl font-semibold mb-4 text-gray-800">Technical Skills</h3>
                <div class="flex flex-wrap gap-2 mb-6">
                    <span class="skill-badge">HTML</span>
                    <span class="skill-badge">CSS</span>
                    <span class="skill-badge">DBMS</span>
                    <span class="skill-badge">JavaScript Basics</span>
                    <span class="skill-badge">Data Structures & Algorithms</span>
                    <span class="skill-badge">Java Basics</span>
                    <span class="skill-badge">Python Basics</span>
                </div>
                <h3 class="text-xl font-semibold mb-4 text-gray-800">Languages</h3>
                <div class="flex flex-wrap gap-2">
                    <span class="skill-badge">English</span>
                    <span class="skill-badge">Hindi</span>
                    <span class="skill-badge">Odia</span>
                </div>
            </div>
        </section>

        <!-- Education Section -->
        <section id="education" class="mb-16">
            <h2 class="text-3xl font-bold section-title mb-8">Education</h2>
            <div class="grid gap-8 md:grid-cols-1">
                <!-- Education Item 1 -->
                <div class="card p-6">
                    <h3 class="text-xl font-semibold text-gray-800">Bachelor of Computer Application (BCA)</h3>
                    <p class="text-indigo-600 font-medium">Centurion University of Technology & Management, Bhubaneswar | 2023-2026</p>
                    <p class="text-gray-700 mt-2">Current CGPA: 8.05</p>
                </div>
                <!-- Education Item 2 -->
                <div class="card p-6">
                    <h3 class="text-xl font-semibold text-gray-800">Higher Secondary School (12th grade)</h3>
                    <p class="text-indigo-600 font-medium">Kalinga Xavier, Jajpur | 2021-2023</p>
                    <p class="text-gray-700 mt-2">Percentage: 67%</p>
                </div>
                <!-- Education Item 3 -->
                <div class="card p-6">
                    <h3 class="text-xl font-semibold text-gray-800">Secondary Education (10th grade)</h3>
                    <p class="text-indigo-600 font-medium">Dhanei Bidya Pithha Khaliamenta, Keonjhar | 2020-2021</p>
                    <p class="text-gray-700 mt-2">Percentage: 60%</p>
                </div>
            </div>
        </section>

        <!-- Projects Section -->
        <section id="projects" class="mb-16">
            <h2 class="text-3xl font-bold section-title mb-8">Academic Projects</h2>
            <div class="grid gap-8 md:grid-cols-2 lg:grid-cols-3">
                <!-- Project Item 1: Contact Management System -->
                <div class="card p-4">
                    <img src="https://placehold.co/400x200/6366f1/ffffff?text=Contact+Management" alt="Contact Management System" class="project-image mb-4">
                    <h3 class="text-xl font-semibold text-gray-800 mb-2">Contact Management System</h3>
                    <p class="text-gray-700 text-sm mb-4">Developed a simple contact management application using Python. The system allows users to add, view, search, and delete contacts using a menu-driven interface. Contact data is stored and managed using file handling techniques.</p>
                    <div class="flex flex-wrap gap-2 mb-4">
                        <span class="skill-badge text-xs">Python</span>
                        <span class="skill-badge text-xs">File Handling</span>
                    </div>
                    <a href="#" class="text-indigo-600 hover:underline font-medium text-sm" target="_blank" rel="noopener noreferrer">View Project &rarr;</a>
                </div>
                <!-- Project Item 2: Student Management System -->
                <div class="card p-4">
                    <img src="https://placehold.co/400x200/6366f1/ffffff?text=Student+Management" alt="Student Management System" class="project-image mb-4">
                    <h3 class="text-xl font-semibold text-gray-800 mb-2">Student Management System</h3>
                    <p class="text-gray-700 text-sm mb-4">Designed and implemented a student management system using core data structures. The system performs operations like adding, viewing, searching, updating, and deleting student records stored in memory using dictionaries and lists.</p>
                    <div class="flex flex-wrap gap-2 mb-4">
                        <span class="skill-badge text-xs">DSA</span>
                        <span class="skill-badge text-xs">Python/Java (Assumed based on skills)</span>
                    </div>
                    <a href="#" class="text-indigo-600 hover:underline font-medium text-sm" target="_blank" rel="noopener noreferrer">View Project &rarr;</a>
                </div>
            </div>
        </section>

        <!-- Contact Section -->
        <section id="contact" class="mb-16">
            <h2 class="text-3xl font-bold section-title mb-8">Contact Me</h2>
            <div class="card p-6 md:p-8 text-center">
                <p class="text-lg leading-relaxed text-gray-700 mb-6">
                    I'm always open to new opportunities and collaborations. Feel free to reach out!
                </p>
                <div class="flex flex-col items-center space-y-4">
                    <p class="text-lg text-gray-700">Email: <a href="mailto:rajeswarichakra50@gmail.com" class="text-indigo-600 hover:underline">rajeswarichakra50@gmail.com</a></p>
                    <p class="text-lg text-gray-700">Phone: +91 9348045253</p>
                    <p class="text-lg text-gray-700">Address: Banarpal, Angul, Odisha</p>
                    <p class="text-lg text-gray-700">LinkedIn: <a href="https://linkedin.com/in/yourprofile" class="text-indigo-600 hover:underline" target="_blank" rel="noopener noreferrer">linkedin.com/in/yourprofile</a></p>
                    <p class="text-lg text-gray-700">GitHub: <a href="https://github.com/yourusername" class="text-indigo-600 hover:underline" target="_blank" rel="noopener noreferrer">github.com/yourusername</a></p>
                </div>
                <button class="btn-primary mt-8 text-lg font-semibold" onclick="copyEmail()">Copy Email</button>
                <div id="email-copy-message" class="mt-4 text-green-600 hidden">Email copied to clipboard!</div>
            </div>
        </section>

    </main>

    <!-- Footer -->
    <footer class="bg-gray-800 text-white py-8 text-center px-6 md:px-12">
        <p>&copy; 2025 Raj Rajeswari Chakra. All rights reserved.</p>
        <div class="flex justify-center space-x-4 mt-4">
            <a href="https://linkedin.com/in/yourprofile" class="text-gray-400 hover:text-white transition duration-200" target="_blank" rel="noopener noreferrer">LinkedIn</a>
            <a href="https://github.com/yourusername" class="text-gray-400 hover:text-white transition duration-200" target="_blank" rel="noopener noreferrer">GitHub</a>
            <a href="https://twitter.com/yourusername" class="text-gray-400 hover:text-white transition duration-200" target="_blank" rel="noopener noreferrer">Twitter</a>
        </div>
    </footer>

    <script>
        // Smooth scrolling for navigation links
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                document.querySelector(this.getAttribute('href')).scrollIntoView({
                    behavior: 'smooth'
                });
                // Close mobile menu if open
                const mobileMenu = document.getElementById('mobile-menu');
                if (!mobileMenu.classList.contains('hidden')) {
                    mobileMenu.classList.add('hidden');
                }
            });
        });

        // Toggle mobile menu
        const mobileMenuButton = document.getElementById('mobile-menu-button');
        const mobileMenu = document.getElementById('mobile-menu');

        mobileMenuButton.addEventListener('click', () => {
            mobileMenu.classList.toggle('hidden');
        });

        // Function to copy email to clipboard
        function copyEmail() {
            const email = "rajeswarichakra50@gmail.com"; // Your actual email
            const el = document.createElement('textarea');
            el.value = email;
            document.body.appendChild(el);
            el.select();
            document.execCommand('copy');
            document.body.removeChild(el);

            const message = document.getElementById('email-copy-message');
            message.classList.remove('hidden');
            setTimeout(() => {
                message.classList.add('hidden');
            }, 3000); // Hide message after 3 seconds
        }
    </script>
</body>
</html>
