<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AurumMine - Investasi Mesin Mining Profesional</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        .gradient-bg {
            background: linear-gradient(135deg, #1e3a8a 0%, #0f172a 100%);
        }
        .mining-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.1), 0 10px 10px -5px rgba(0, 0, 0, 0.04);
        }
        .dashboard-card {
            transition: all 0.3s ease;
        }
        .dashboard-card:hover {
            transform: scale(1.03);
        }
    </style>
</head>
<body class="bg-gray-100">
    <!-- Navigation -->
    <nav class="gradient-bg text-white shadow-lg">
        <div class="container mx-auto px-6 py-3 flex justify-between items-center">
            <div class="flex items-center space-x-4">
                <img src="https://storage.googleapis.com/workspace-0f70711f-8b4e-4d94-86f1-2a93ccde5887/image/572ae95f-b637-4dba-b72e-fb969c05ac1c.png" alt="AurumMine Logo - Golden cryptocurrency mining rig icon with blue background" class="h-10">
                <span class="font-semibold text-xl">AurumMine</span>
            </div>
            <div class="hidden md:flex items-center space-x-8">
                <a href="#home" class="hover:text-blue-300">Beranda</a>
                <a href="#products" class="hover:text-blue-300">Produk</a>
                <a href="#about" class="hover:text-blue-300">Tentang</a>
                <a href="#contact" class="hover:text-blue-300">Kontak</a>
            </div>
            <div class="flex items-center space-x-4">
                <button onclick="showModal('login')" class="bg-blue-600 hover:bg-blue-700 px-4 py-2 rounded-md">Masuk</button>
                <button onclick="showModal('register')" class="bg-gray-800 hover:bg-gray-700 px-4 py-2 rounded-md">Daftar</button>
            </div>
        </div>
    </nav>

    <!-- Hero Section -->
    <section id="home" class="gradient-bg text-white py-20">
        <div class="container mx-auto px-6 flex flex-col md:flex-row items-center">
            <div class="md:w-1/2 mb-10 md:mb-0">
                <h1 class="text-4xl md:text-5xl font-bold leading-tight mb-4">Investasi Mesin Mining Cryptocurrency</h1>
                <p class="text-xl mb-8 text-blue-100">Dapatkan passive income dengan teknologi mining terbaru. Kami kelola, Anda dapatkan keuntungan.</p>
                <div class="flex flex-wrap gap-4">
                    <button onclick="scrollToSection('products')" class="bg-blue-600 hover:bg-blue-700 px-6 py-3 rounded-md font-medium">Mulai Investasi</button>
                </div>
            </div>
            <div class="md:w-1/2">
                <img src="https://storage.googleapis.com/workspace-0f70711f-8b4e-4d94-86f1-2a93ccde5887/image/90175b24-acff-481c-80bb-e09710934696.png" alt="Modern cryptocurrency mining farm with rows of ASIC miners glowing in a data center" class="rounded-lg shadow-2xl">
            </div>
        </div>
    </section>

    <!-- Stats Section -->
    <section class="bg-white py-16">
        <div class="container mx-auto px-6">
            <div class="grid grid-cols-1 md:grid-cols-3 gap-8 text-center">
                <div class="p-6 dashboard-card">
                    <div class="text-5xl font-bold text-blue-600 mb-2">1500+</div>
                    <div class="text-gray-600">Investor Aktif</div>
                </div>
                <div class="p-6 dashboard-card">
                    <div class="text-5xl font-bold text-blue-600 mb-2">3.2 PB</div>
                    <div class="text-gray-600">Total Hashrate</div>
                </div>
                <div class="p-6 dashboard-card">
                    <div class="text-5xl font-bold text-blue-600 mb-2">98.7%</div>
                    <div class="text-gray-600">Uptime Rata-rata</div>
                </div>
            </div>
        </div>
    </section>

    <!-- Products Section -->
    <section id="products" class="py-16 bg-gray-50">
        <div class="container mx-auto px-6">
            <h2 class="text-3xl font-bold text-center mb-12">Paket Mesin Mining Kami</h2>
            <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
                <!-- Basic Package -->
                <div class="bg-white rounded-xl overflow-hidden shadow-md mining-card transition-all duration-300">
                    <img src="https://storage.googleapis.com/workspace-0f70711f-8b4e-4d94-86f1-2a93ccde5887/image/419be877-60d3-4d54-8223-e9445199b345.png" alt="Basic mining rig setup with two GPUs in a small frame" class="w-full h-48 object-cover">
                    <div class="p-6">
                        <div class="flex justify-between items-center mb-2">
                            <h3 class="text-xl font-semibold">Starter Miner</h3>
                            <span class="bg-blue-100 text-blue-800 text-xs font-semibold px-2.5 py-0.5 rounded">Terpopuler</span>
                        </div>
                        <p class="text-gray-600 mb-4">Cocok untuk pemula dengan modal terbatas</p>
                        <div class="mb-4">
                            <span class="text-2xl font-bold">$1,200</span>
                            <span class="text-sm text-gray-500">/unit</span>
                        </div>
                        <ul class="mb-6 space-y-2">
                            <li class="flex items-center">
                                <svg class="w-4 h-4 mr-2 text-green-500" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"></path>
                                </svg>
                                Hashrate 50 TH/s
                            </li>
                            <li class="flex items-center">
                                <svg class="w-4 h-4 mr-2 text-green-500" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"></path>
                                </svg>
                                ROI 8-10 bulan
                            </li>
                            <li class="flex items-center">
                                <svg class="w-4 h-4 mr-2 text-green-500" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"></path>
                                </svg>
                                Bisa mining Bitcoin & Litecoin
                            </li>
                        </ul>
                        <button onclick="showPurchaseModal('Starter Miner', 1200)" class="w-full bg-blue-600 hover:bg-blue-700 text-white py-2 px-4 rounded-md transition duration-300">
                            Beli Sekarang
                        </button>
                    </div>
                </div>

                <!-- Standard Package -->
                <div class="bg-white rounded-xl overflow-hidden shadow-md mining-card transition-all duration-300">
                    <img src="https://storage.googleapis.com/workspace-0f70711f-8b4e-4d94-86f1-2a93ccde5887/image/d8e61171-8322-45ec-9a47-25136500bfdc.png" alt="Standard mining rig with multiple GPUs and cooling solution" class="w-full h-48 object-cover">
                    <div class="p-6">
                        <h3 class="text-xl font-semibold mb-2">Advanced Miner</h3>
                        <p class="text-gray-600 mb-4">Untuk investor menengah dengan ekspektasi ROI lebih cepat</p>
                        <div class="mb-4">
                            <span class="text-2xl font-bold">$3,500</span>
                            <span class="text-sm text-gray-500">/unit</span>
                        </div>
                        <ul class="mb-6 space-y-2">
                            <li class="flex items-center">
                                <svg class="w-4 h-4 mr-2 text-green-500" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"></path>
                                </svg>
                                Hashrate 150 TH/s
                            </li>
                            <li class="flex items-center">
                                <svg class="w-4 h-4 mr-2 text-green-500" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"></path>
                                </svg>
                                ROI 6-8 bulan
                            </li>
                            <li class="flex items-center">
                                <svg class="w-4 h-4 mr-2 text-green-500" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"></path>
                                </svg>
                                Fitur auto-switching mining pool
                            </li>
                        </ul>
                        <button onclick="showPurchaseModal('Advanced Miner', 3500)" class="w-full bg-blue-600 hover:bg-blue-700 text-white py-2 px-4 rounded-md transition duration-300">
                            Beli Sekarang
                        </button>
                    </div>
                </div>

                <!-- Professional Package -->
                <div class="bg-white rounded-xl overflow-hidden shadow-md mining-card transition-all duration-300">
                    <img src="https://storage.googleapis.com/workspace-0f70711f-8b4e-4d94-86f1-2a93ccde5887/image/9b37b657-7b7d-4f4a-87a3-b1270eb7d329.png" alt="Professional mining setup with multiple ASIC miners in a rack" class="w-full h-48 object-cover">
                    <div class="p-6">
                        <h3 class="text-xl font-semibold mb-2">Enterprise Miner</h3>
                        <p class="text-gray-600 mb-4">Solusi mining skala besar dengan profitabilitas maksimal</p>
                        <div class="mb-4">
                            <span class="text-2xl font-bold">$8,000</span>
                            <span class="text-sm text-gray-500">/unit</span>
                        </div>
                        <ul class="mb-6 space-y-2">
                            <li class="flex items-center">
                                <svg class="w-4 h-4 mr-2 text-green-500" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"></path>
                                </svg>
                                Hashrate 350 TH/s
                            </li>
                            <li class="flex items-center">
                                <svg class="w-4 h-4 mr-2 text-green-500" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"></path>
                                </svg>
                                ROI 4-6 bulan
                            </li>
                            <li class="flex items-center">
                                <svg class="w-4 h-4 mr-2 text-green-500" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"></path>
                                </svg>
                                Dedicated technician support
                            </li>
                        </ul>
                        <button onclick="showPurchaseModal('Enterprise Miner', 8000)" class="w-full bg-blue-600 hover:bg-blue-700 text-white py-2 px-4 rounded-md transition duration-300">
                            Beli Sekarang
                        </button>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- How It Works -->
    <section class="py-16 bg-white">
        <div class="container mx-auto px-6">
            <h2 class="text-3xl font-bold text-center mb-12">Bagaimana Cara Kerjanya?</h2>
            <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
                <div class="text-center p-6">
                    <div class="bg-blue-100 w-16 h-16 mx-auto rounded-full flex items-center justify-center mb-4">
                        <span class="text-blue-600 text-2xl">1</span>
                    </div>
                    <h3 class="text-xl font-semibold mb-2">Pilih Mesin Mining</h3>
                    <p class="text-gray-600">Pilih paket mesin mining sesuai dengan budget dan kebutuhan Anda</p>
                </div>
                <div class="text-center p-6">
                    <div class="bg-blue-100 w-16 h-16 mx-auto rounded-full flex items-center justify-center mb-4">
                        <span class="text-blue-600 text-2xl">2</span>
                    </div>
                    <h3 class="text-xl font-semibold mb-2">Lakukan Pembayaran</h3>
                    <p class="text-gray-600">Bayar melalui berbagai metode pembayaran yang kami sediakan</p>
                </div>
                <div class="text-center p-6">
                    <div class="bg-blue-100 w-16 h-16 mx-auto rounded-full flex items-center justify-center mb-4">
                        <span class="text-blue-600 text-2xl">3</span>
                    </div>
                    <h3 class="text-xl font-semibold mb-2">Mulai Hasilkan Profit</h3>
                    <p class="text-gray-600">Mesin akan langsung beroperasi dan Anda bisa memantau hasil mining melalui dashboard</p>
                </div>
            </div>
        </div>
    </section>

    <!-- About Section -->
    <section id="about" class="py-16 bg-gray-50">
        <div class="container mx-auto px-6">
            <div class="flex flex-col md:flex-row items-center">
                <div class="md:w-1/2 mb-8 md:mb-0">
                    <img src="https://storage.googleapis.com/workspace-0f70711f-8b4e-4d94-86f1-2a93ccde5887/image/c87cf484-518a-4e07-a668-853d611196c8.png" alt="Data center facility with rows of mining equipment and network infrastructure" class="rounded-lg shadow-lg">
                </div>
                <div class="md:w-1/2 md:pl-12">
                    <h2 class="text-3xl font-bold mb-6">Tentang AurumMine</h2>
                    <p class="text-gray-600 mb-4">AurumMine adalah platform investasi mesin mining cryptocurrency terdepan di Indonesia. Kami menyediakan infrastruktur mining kelas enterprise dengan teknologi terkini.</p>
                    <p class="text-gray-600 mb-6">Dengan tim ahli yang berpengalaman lebih dari 8 tahun di industri blockchain dan mining, kami memastikan operasional mesin berjalan optimal untuk memberikan keuntungan maksimal bagi para investor.</p>
                    <div class="space-y-4">
                        <div class="flex items-start">
                            <svg class="w-6 h-6 text-green-500 mr-2 mt-1" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"></path>
                            </svg>
                            <div>
                                <h4 class="font-semibold">Fasilitas Tier-3 Data Center</h4>
                                <p class="text-gray-600">Mesin ditempatkan di datacenter dengan pendinginan optimal dan catu daya redundan</p>
                            </div>
                        </div>
                        <div class="flex items-start">
                            <svg class="w-6 h-6 text-green-500 mr-2 mt-1" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"></path>
                            </svg>
                            <div>
                                <h4 class="font-semibold">24/7 Monitoring</h4>
                                <p class="text-gray-600">Tim teknisi standby memastikan mesin beroperasi dengan uptime maksimal</p>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section id="contact" class="py-16 bg-white">
        <div class="container mx-auto px-6">
            <h2 class="text-3xl font-bold text-center mb-12">Hubungi Kami</h2>
            <div class="max-w-3xl mx-auto bg-gray-50 rounded-xl shadow-md p-8">
                <form id="contactForm">
                    <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                        <div>
                            <label for="name" class="block text-gray-700 font-medium mb-2">Nama Lengkap</label>
                            <input type="text" id="name" class="w-full px-4 py-2 border border-gray-300 rounded-md focus:ring-blue-500 focus:border-blue-500">
                        </div>
                        <div>
                            <label for="email" class="block text-gray-700 font-medium mb-2">Email</label>
                            <input type="email" id="email" class="w-full px-4 py-2 border border-gray-300 rounded-md focus:ring-blue-500 focus:border-blue-500">
                        </div>
                    </div>
                    <div class="mt-6">
                        <label for="subject" class="block text-gray-700 font-medium mb-2">Subjek</label>
                        <input type="text" id="subject" class="w-full px-4 py-2 border border-gray-300 rounded-md focus:ring-blue-500 focus:border-blue-500">
                    </div>
                    <div class="mt-6">
                        <label for="message" class="block text-gray-700 font-medium mb-2">Pesan</label>
                        <textarea id="message" rows="4" class="w-full px-4 py-2 border border-gray-300 rounded-md focus:ring-blue-500 focus:border-blue-500"></textarea>
                    </div>
                    <div class="mt-6">
                        <button type="submit" class="bg-blue-600 hover:bg-blue-700 text-white py-2 px-6 rounded-md transition duration-300">
                            Kirim Pesan
                        </button>
                    </div>
                </form>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="gradient-bg text-white py-12">
        <div class="container mx-auto px-6">
            <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
                <div>
                    <h3 class="text-xl font-semibold mb-4">AurumMine</h3>
                    <p class="text-blue-100">Platform investasi mesin mining cryptocurrency terpercaya dengan teknologi terkini.</p>
                </div>
                <div>
                    <h3 class="text-xl font-semibold mb-4">Produk</h3>
                    <ul class="space-y-2">
                        <li><a href="#" class="text-blue-100 hover:text-white">Starter Miner</a></li>
                        <li><a href="#" class="text-blue-100 hover:text-white">Advanced Miner</a></li>
                        <li><a href="#" class="text-blue-100 hover:text-white">Enterprise Miner</a></li>
                    </ul>
                </div>
                <div>
                    <h3 class="text-xl font-semibold mb-4">Perusahaan</h3>
                    <ul class="space-y-2">
                        <li><a href="#" class="text-blue-100 hover:text-white">Tentang Kami</a></li>
                        <li><a href="#" class="text-blue-100 hover:text-white">Tim</a></li>
                        <li><a href="#" class="text-blue-100 hover:text-white">Karir</a></li>
                    </ul>
                </div>
                <div>
                    <h3 class="text-xl font-semibold mb-4">Hubungi Kami</h3>
                    <ul class="space-y-2">
                        <li class="flex items-center">
                            <svg class="w-5 h-5 mr-2" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"></path>
                            </svg>
                            <span>support@aurummine.com</span>
                        </li>
                        <li class="flex items-center">
                            <svg class="w-5 h-5 mr-2" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"></path>
                            </svg>
                            <span>+62 21 1234 5678</span>
                        </li>
                    </ul>
                </div>
            </div>
            <div class="border-t border-blue-800 mt-8 pt-8 text-sm text-blue-100 text-center">
                <p>© 2023 AurumMine. All rights reserved.</p>
            </div>
        </div>
    </footer>

    <!-- Modals -->
    <!-- Login Modal -->
    <div id="loginModal" class="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center z-50 hidden">
        <div class="bg-white rounded-lg max-w-md w-full p-6 m-4">
            <div class="flex justify-between items-center mb-4">
                <h3 class="text-xl font-semibold">Masuk ke Akun Anda</h3>
                <button onclick="hideModal('login')" class="text-gray-500 hover:text-gray-700">
                    <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"></path>
                    </svg>
                </button>
            </div>
            <form id="loginForm" class="space-y-4">
                <div>
                    <label for="loginEmail" class="block text-gray-700 mb-2">Alamat Email</label>
                    <input type="email" id="loginEmail" class="w-full px-4 py-2 border border-gray-300 rounded-md focus:ring-blue-500 focus:border-blue-500" required>
                </div>
                <div>
                    <label for="loginPassword" class="block text-gray-700 mb-2">Password</label>
                    <input type="password" id="loginPassword" class="w-full px-4 py-2 border border-gray-300 rounded-md focus:ring-blue-500 focus:border-blue-500" required>
                </div>
                <div class="flex items-center justify-between">
                    <div class="flex items-center">
                        <input id="rememberMe" type="checkbox" class="h-4 w-4 text-blue-600 focus:ring-blue-500 border-gray-300 rounded">
                        <label for="rememberMe" class="ml-2 block text-sm text-gray-700">Ingat saya</label>
                    </div>
                    <a href="#" class="text-sm text-blue-600 hover:text-blue-800">Lupa password?</a>
                </div>
                <button type="submit" class="w-full bg-blue-600 hover:bg-blue-700 text-white py-2 px-4 rounded-md">
                    Masuk
                </button>
            </form>
            <p class="mt-4 text-center text-sm text-gray-600">
                Belum punya akun? 
                <a href="#" onclick="switchToRegister()" class="text-blue-600 hover:text-blue-800 font-medium">Daftar sekarang</a>
            </p>
        </div>
    </div>

    <!-- Register Modal -->
    <div id="registerModal" class="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center z-50 hidden">
        <div class="bg-white rounded-lg max-w-md w-full p-6 m-4">
            <div class="flex justify-between items-center mb-4">
                <h3 class="text-xl font-semibold">Buat Akun Baru</h3>
                <button onclick="hideModal('register')" class="text-gray-500 hover:text-gray-700">
                    <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"></path>
                    </svg>
                </button>
            </div>
            <form id="registerForm" class="space-y-4">
                <div class="grid grid-cols-2 gap-4">
                    <div>
                        <label for="firstName" class="block text-gray-700 mb-2">Nama Depan</label>
                        <input type="text" id="firstName" class="w-full px-4 py-2 border border-gray-300 rounded-md focus:ring-blue-500 focus:border-blue-500" required>
                    </div>
                    <div>
                        <label for="lastName" class="block text-gray-700 mb-2">Nama Belakang</label>
                        <input type="text" id="lastName" class="w-full px-4 py-2 border border-gray-300 rounded-md focus:ring-blue-500 focus:border-blue-500" required>
                    </div>
                </div>
                <div>
                    <label for="registerEmail" class="block text-gray-700 mb-2">Alamat Email</label>
                    <input type="email" id="registerEmail" class="w-full px-4 py-2 border border-gray-300 rounded-md focus:ring-blue-500 focus:border-blue-500" required>
                </div>
                <div>
                    <label for="registerPassword" class="block text-gray-700 mb-2">Password</label>
                    <input type="password" id="registerPassword" class="w-full px-4 py-2 border border-gray-300 rounded-md focus:ring-blue-500 focus:border-blue-500" required>
                </div>
                <div>
                    <label for="confirmPassword" class="block text-gray-700 mb-2">Konfirmasi Password</label>
                    <input type="password" id="confirmPassword" class="w-full px-4 py-2 border border-gray-300 rounded-md focus:ring-blue-500 focus:border-blue-500" required>
                </div>
                <div class="flex items-center">
                    <input id="agreeTerms" type="checkbox" class="h-4 w-4 text-blue-600 focus:ring-blue-500 border-gray-300 rounded" required>
                    <label for="agreeTerms" class="ml-2 block text-sm text-gray-700">
                        Saya setuju dengan <a href="#" class="text-blue-600 hover:text-blue-800">Syarat dan Ketentuan</a>
                    </label>
                </div>
                <button type="submit" class="w-full bg-blue-600 hover:bg-blue-700 text-white py-2 px-4 rounded-md">
                    Daftar
                </button>
            </form>
            <p class="mt-4 text-center text-sm text-gray-600">
                Sudah punya akun? 
                <a href="#" onclick="switchToLogin()" class="text-blue-600 hover:text-blue-800 font-medium">Masuk disini</a>
            </p>
        </div>
    </div>

    <!-- Purchase Modal -->
    <div id="purchaseModal" class="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center z-50 hidden">
        <div class="bg-white rounded-lg max-w-md w-full p-6 m-4">
            <div class="flex justify-between items-center mb-4">
                <h3 class="text-xl font-semibold">Konfirmasi Pembelian</h3>
                <button onclick="hideModal('purchase')" class="text-gray-500 hover:text-gray-700">
                    <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"></path>
                    </svg>
                </button>
            </div>
            <div class="mb-6">
                <p class="text-gray-600 mb-2">Anda akan membeli:</p>
                <h4 class="text-lg font-medium" id="purchaseItemName">Starter Miner</h4>
                <p class="text-gray-600 mb-4">Harga: <span class="font-semibold" id="purchaseItemPrice">$1,200</span></p>
                <div class="border-t border-b border-gray-200 py-4 myWithoutInspector">
                    <label for="quantity" class="block text-gray-700 mb-2">Jumlah Unit</label>
                    <div class="flex items-center">
                        <button onclick="decrementQuantity()" class="bg-gray-200 hover:bg-gray-300 px-3 py-1 rounded-l">
                            -
                        </button>
                        <input type="number" id="quantity" value="1" min="1" class="w-16 px-2 py-1 border-t border-b border-gray-300 text-center">
                        <button onclick="incrementQuantity()" class="bg-gray-200 hover:bg-gray-300 px-3 py-1 rounded-r">
                            +
                        </button>
                    </div>
                </div>
                <div class="mt-4">
                    <label class="block text-gray-700 mb-2">Metode Pembayaran</label>
                    <select id="paymentMethod" class="w-full px-4 py-2 border border-gray-300 rounded-md focus:ring-blue-500 focus:border-blue-500">
                        <option value="bank">Transfer Bank</option>
                        <option value="crypto">Cryptocurrency</option>
                        <option value="credit">Kartu Kredit/Debit</option>
                    </select>
                </div>
            </div>
            <div class="flex justify-between items-center mb-6">
                <span class="font-semibold">Total Pembayaran</span>
                <span class="text-xl font-bold" id="totalAmount">$1,200</span>
            </div>
            <button onclick="confirmPurchase()" class="w-full bg-blue-600 hover:bg-blue-700 text-white py-2 px-4 rounded-md">
                Konfirmasi Pembayaran
            </button>
        </div>
    </div>

    <!-- Dashboard Modal (hidden by default, shown after login) -->
    <div id="dashboardModal" class="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center z-50 hidden">
        <div class="bg-white rounded-lg w-full max-w-4xl p-6 m-4 max-h-[90vh] overflow-y-auto">
            <div class="flex justify-between items-center mb-6">
                <h3 class="text-2xl font-semibold">Dashboard Investor</h3>
                <div class="flex items-center space-x-4">
                    <span id="userWelcome" class="text-gray-700">Halo, <span class="font-medium">Pengguna</span></span>
                    <button onclick="hideModal('dashboard')" class="text-gray-500 hover:text-gray-700">
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"></path>
                        </svg>
                    </button>
                </div>
            </div>
            
            <div class="grid grid-cols-1 md:grid-cols-3 gap-6 mb-8">
                <div class="bg-blue-50 p-6 rounded-lg">
                    <div class="flex items-center justify-between">
                        <div>
                            <p class="text-gray-600">Total Investasi</p>
                            <p class="text-2xl font-bold mt-2" id="totalInvestment">$0</p>
                        </div>
                        <div class="bg-blue-100 p-3 rounded-full">
                            <svg class="w-6 h-6 text-blue-600" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8c-1.657 0-3 .895-3 2s1.343 2 3 2 3 .895 3 2-1.343 2-3 2m0-8c1.11 0 2.08.402 2.599 1M12 8V7m0 1v8m0 0v1m0-1c-1.11 0-2.08-.402-2.599-1M21 12a9 9 0 11-18 0 9 9 0 0118 0z"></path>
                            </svg>
                        </div>
                    </div>
                </div>
                <div class="bg-green-50 p-6 rounded-lg">
                    <div class="flex items-center justify-between">
                        <div>
                            <p class="text-gray-600">Penghasilan Bulan Ini</p>
                            <p class="text-2xl font-bold mt-2" id="monthlyEarning">$0</p>
                        </div>
                        <div class="bg-green-100 p-3 rounded-full">
                            <svg class="w-6 h-6 text-green-600" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 7h8m0 0v8m0-8l-8 8-4-4-6 6"></path>
                            </svg>
                        </div>
                    </div>
                </div>
                <div class="bg-purple-50 p-6 rounded-lg">
                    <div class="flex items-center justify-between">
                        <div>
                            <p class="text-gray-600">Total Mesin</p>
                            <p class="text-2xl font-bold mt-2" id="totalMachines">0</p>
                        </div>
                        <div class="bg-purple-100 p-3 rounded-full">
                            <svg class="w-6 h-6 text-purple-600" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 3v2m6-2v2M9 19v2m6-2v2M5 9H3m2 6H3m18-6h-2m2 6h-2M7 19h10a2 2 0 002-2V7a2 2 0 00-2-2H7a2 2 0 00-2 2v10a2 2 0 002 2zM9 9h6v6H9V9z"></path>
                            </svg>
                        </div>
                    </div>
                </div>
            </div>

            <h4 class="text-xl font-semibold mb-4">Portofolio Mesin</h4>
            <div class="overflow-x-auto">
                <table class="min-w-full bg-white border border-gray-200 rounded-lg">
                    <thead class="bg-gray-50">
                        <tr>
                            <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Nama Mesin</th>
                            <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Jumlah</th>
                            <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Hashrate</th>
                            <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">ROI</th>
                            <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Status</th>
                        </tr>
                    </thead>
                    <tbody class="divide-y divide-gray-200" id="machineList">
                        <!-- Machines will be added here -->
                    </tbody>
                </table>
            </div>

            <h4 class="text-xl font-semibold mt-8 mb-4">Riwayat Transaksi</h4>
            <div class="overflow-x-auto">
                <table class="min-w-full bg-white border border-gray-200 rounded-lg">
                    <thead class="bg-gray-50">
                        <tr>
                            <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Tanggal</th>
                            <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Deskripsi</th>
                            <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Jumlah</th>
                            <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Status</th>
                        </tr>
                    </thead>
                    <tbody class="divide-y divide-gray-200" id="transactionHistory">
                        <!-- Transactions will be added here -->
                    </tbody>
                </table>
            </div>

            <div class="mt-6 flex justify-end">
                <button onclick="hideModal('dashboard')" class="bg-gray-200 hover:bg-gray-300 text-gray-800 py-2 px-4 rounded-md">
                    Tutup Dashboard
                </button>
            </div>
        </div>
    </div>

    <!-- JavaScript -->
    <script>
        // Global variables
        let currentUser = null;
        let cartItems = [];
        let transactions = [];
        let currentPurchaseItem = { name: '', price: 0 };

        // Modal functions
        function showModal(modalType) {
            document.getElementById(modalType + 'Modal').classList.remove('hidden');
        }

        function hideModal(modalType) {
            document.getElementById(modalType + 'Modal').classList.add('hidden');
        }

        function switchToRegister() {
            hideModal('login');
            showModal('register');
        }

        function switchToLogin() {
            hideModal('register');
            showModal('login');
        }

        function showPurchaseModal(itemName, itemPrice) {
            if (!currentUser) {
                alert('Silakan login terlebih dahulu untuk melakukan pembelian');
                showModal('login');
                return;
            }

            currentPurchaseItem = { name: itemName, price: itemPrice };
            document.getElementById('purchaseItemName').textContent = itemName;
            document.getElementById('purchaseItemPrice').textContent = '$' + itemPrice.toLocaleString();
            document.getElementById('quantity').value = 1;
            updateTotalAmount();
            
            showModal('purchase');
        }

        function incrementQuantity() {
            const quantityInput = document.getElementById('quantity');
            const currentValue = parseInt(quantityInput.value);
            quantityInput.value = currentValue + 1;
            updateTotalAmount();
        }

        function decrementQuantity() {
            const quantityInput = document.getElementById('quantity');
            const currentValue = parseInt(quantityInput.value);
            if (currentValue > 1) {
                quantityInput.value = currentValue - 1;
                updateTotalAmount();
            }
        }

        function updateTotalAmount() {
            const quantity = parseInt(document.getElementById('quantity').value);
            const total = quantity * currentPurchaseItem.price;
            document.getElementById('totalAmount').textContent = '$' + total.toLocaleString();
        }

        function confirmPurchase() {
            const quantity = parseInt(document.getElementById('quantity').value);
            const paymentMethod = document.getElementById('paymentMethod').value;
            const totalAmount = quantity * currentPurchaseItem.price;
            const transactionDate = new Date().toLocaleDateString();
            
            // Add to transaction history
            transactions.push({
                date: transactionDate,
                description: `Pembelian ${quantity} unit ${currentPurchaseItem.name}`,
                amount: totalAmount,
                status: 'Berhasil'
            });
            
            // Update dashboard stats
            updateDashboard();
            
            hideModal('purchase');
            alert(`Pembelian ${quantity} unit ${currentPurchaseItem.name} sebesar $${totalAmount.toLocaleString()} berhasil!`);
        }

        // Form handlers
        document.getElementById('loginForm').addEventListener('submit', function(e) {
            e.preventDefault();
            const email = document.getElementById('loginEmail').value;
            const password = document.getElementById('loginPassword').value;
            
            // Simple validation
            if (email && password) {
                currentUser = {
                    firstName: 'John',
                    lastName: 'Doe',
                    email: email
                };
                
                hideModal('login');
                showModal('dashboard');
                updateDashboard();
            } else {
                alert('Silakan isi semua field');
            }
        });

        document.getElementById('registerForm').addEventListener('submit', function(e) {
            e.preventDefault();
            const firstName = document.getElementById('firstName').value;
            const lastName = document.getElementById('lastName').value;
            const email = document.getElementById('registerEmail').value;
            const password = document.getElementById('registerPassword').value;
            const confirmPassword = document.getElementById('confirmPassword').value;
            
            // Simple validation
            if (!firstName || !lastName || !email || !password || !confirmPassword) {
                alert('Silakan isi semua field');
                return;
            }
            
            if (password !== confirmPassword) {
                alert('Password dan konfirmasi password tidak sama');
                return;
            }
            
            currentUser = {
                firstName: firstName,
                lastName: lastName,
                email: email
            };
            
            hideModal('register');
            showModal('dashboard');
            updateDashboard();
        });

        document.getElementById('contactForm').addEventListener('submit', function(e) {
            e.preventDefault();
            alert('Pesan Anda telah terkirim. Kami akan menghubungi Anda segera.');
            this.reset();
        });

        // Dashboard functions
        function updateDashboard() {
            if (!currentUser) return;
            
            // Update user info
            document.getElementById('userWelcome').innerHTML = `Halo, <span class="font-medium">${currentUser.firstName}</span>`;
            
            // Calculate summary
            const totalInvestment = transactions.reduce((sum, transaction) => sum + transaction.amount, 0);
            const monthlyEarning = totalInvestment > 0 ? Math.round(totalInvestment * 0.12 / 12) : 0; // Simulate 12% annual return
            const machineCount = transactions.filter(t => t.description.includes('Pembelian')).length;
            
            // Update summary
            document.getElementById('totalInvestment').textContent = '$' + totalInvestment.toLocaleString();
            document.getElementById('monthlyEarning').textContent = '$' + monthlyEarning.toLocaleString();
            document.getElementById('totalMachines').textContent = machineCount;
            
            // Update machine list
            const machineList = document.getElementById('machineList');
            machineList.innerHTML = '';
            
            if (transactions.length > 0) {
                // Simulate machine data
                const machineTypes = [
                    { name: 'Starter Miner', hashrate: '50 TH/s', roi: '8-10 bulan' },
                    { name: 'Advanced Miner', hashrate: '150 TH/s', roi: '6-8 bulan' },
                    { name: 'Enterprise Miner', hashrate: '350 TH/s', roi: '4-6 bulan' }
                ];
                
                machineTypes.forEach(machine => {
                    const count = transactions.filter(t => t.description.includes(machine.name)).length;
                    if (count > 0) {
                        const tr = document.createElement('tr');
                        tr.innerHTML = `
                            <td class="px-6 py-4 whitespace-nowrap">${machine.name}</td>
                            <td class="px-6 py-4 whitespace-nowrap">${count}</td>
                            <td class="px-6 py-4 whitespace-nowrap">${machine.hashrate}</td>
                            <td class="px-6 py-4 whitespace-nowrap">${machine.roi}</td>
                            <td class="px-6 py-4 whitespace-nowrap">
                                <span class="px-2 py-1 text-xs font-semibold rounded-full bg-green-100 text-green-800">Aktif</span>
                            </td>
                        `;
                        machineList.appendChild(tr);
                    }
                });
            }
            
            // Update transaction history
            const transactionHistory = document.getElementById('transacti
