# Building-material-
By now <!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Premium Building Materials Depot</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        primary: '#2c3e50',
                        secondary: '#e67e22',
                    }
                }
            }
        }
    </script>
    <style>
        .product-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 20px rgba(0,0,0,0.1);
        }
        .whatsapp-btn:hover {
            background-color: #25D366 !important;
        }
    </style>
</head>
<body class="bg-gray-50 font-sans">
    <!-- Navigation -->
    <nav class="bg-primary text-white shadow-lg">
        <div class="container mx-auto px-6 py-3">
            <div class="flex justify-between items-center">
                <div class="text-2xl font-bold">BuildPro</div>
                <div class="hidden md:flex space-x-8">
                    <a href="#home" class="hover:text-secondary">Home</a>
                    <a href="#products" class="hover:text-secondary">Products</a>
                    <a href="#about" class="hover:text-secondary">About</a>
                    <a href="#contact" class="hover:text-secondary">Contact</a>
                </div>
                <div class="md:hidden">
                    <button class="mobile-menu-button">
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"></path>
                        </svg>
                    </button>
                </div>
            </div>
        </div>
    </nav>

    <!-- Hero Section -->
    <section id="home" class="relative">
        <img src="https://storage.googleapis.com/workspace-0f70711f-8b4e-4d94-86f1-2a93ccde5887/image/27933b6b-49c8-4db2-9cb5-9853604b98dd.png" alt="Construction site with various high-quality building materials including bricks, steel beams, and cement bags neatly stacked" class="w-full h-96 object-cover">
        <div class="absolute inset-0 bg-black bg-opacity-50"></div>
        <div class="absolute inset-0 flex items-center justify-center">
            <div class="text-center px-4">
                <h1 class="text-4xl md:text-6xl font-bold text-white mb-4">Quality Building Materials</h1>
                <p class="text-xl text-white mb-8">Supplying premium construction supplies since 2005</p>
                <a href="#contact" class="bg-secondary text-white px-8 py-3 rounded-lg font-semibold hover:bg-opacity-90 transition">Contact Us</a>
            </div>
        </div>
    </section>

    <!-- Featured Products -->
    <section id="products" class="py-16 bg-white">
        <div class="container mx-auto px-6">
            <h2 class="text-3xl font-bold text-center text-primary mb-12">Our Building Materials</h2>
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
                <!-- Product 1 -->
                <div class="product-card bg-white rounded-lg overflow-hidden shadow-md transition duration-300">
                    <img src="https://storage.googleapis.com/workspace-0f70711f-8b4e-4d94-86f1-2a93ccde5887/image/496df7fb-f3dc-4b2c-9103-090b957fd4c0.png" alt="Stack of premium quality red bricks with smooth texture and uniform shape" class="w-full h-48 object-cover">
                    <div class="p-4">
                        <h3 class="text-xl font-semibold mb-2">Bricks</h3>
                        <p class="text-gray-600 mb-4">High-quality red clay bricks for durable construction.</p>
                        <div class="flex justify-between items-center">
                            <span class="font-bold text-lg">₹8 per piece</span>
                        </div>
                    </div>
                </div>

                <!-- Product 2 -->
                <div class="product-card bg-white rounded-lg overflow-hidden shadow-md transition duration-300">
                    <img src="https://storage.googleapis.com/workspace-0f70711f-8b4e-4d94-86f1-2a93ccde5887/image/a4f776ae-cdc8-4835-8e50-d0cfbd43e6cf.png" alt="Shiny new steel rods of various diameters neatly bundled together on construction site" class="w-full h-48 object-cover">
                    <div class="p-4">
                        <h3 class="text-xl font-semibold mb-2">Steel Rods</h3>
                        <p class="text-gray-600 mb-4">TMT steel rods for reinforced concrete structures.</p>
                        <div class="flex justify-between items-center">
                            <span class="font-bold text-lg">₹65 per kg</span>
                        </div>
                    </div>
                </div>

                <!-- Product 3 -->
                <div class="product-card bg-white rounded-lg overflow-hidden shadow-md transition duration-300">
                    <img src="https://storage.googleapis.com/workspace-0f70711f-8b4e-4d94-86f1-2a93ccde5887/image/5b68233b-0f7f-4258-8722-ce9d6728fd8e.png" alt="Industrial-grade cement bags stacked in warehouse with brand logos visible" class="w-full h-48 object-cover">
                    <div class="p-4">
                        <h3 class="text-xl font-semibold mb-2">Cement</h3>
                        <p class="text-gray-600 mb-4">Premium OPC 53 grade cement for strong foundations.</p>
                        <div class="flex justify-between items-center">
                            <span class="font-bold text-lg">₹410 per bag</span>
                        </div>
                    </div>
                </div>

                <!-- Product 4 -->
                <div class="product-card bg-white rounded-lg overflow-hidden shadow-md transition duration-300">
                    <img src="https://storage.googleapis.com/workspace-0f70711f-8b4e-4d94-86f1-2a93ccde5887/image/a031615f-7689-49c2-80f9-f7a68341c354.png" alt="Various sizes of ceramic floor and wall tiles displayed in organized samples" class="w-full h-48 object-cover">
                    <div class="p-4">
                        <h3 class="text-xl font-semibold mb-2">Tiles</h3>
                        <p class="text-gray-600 mb-4">Ceramic and vitrified tiles for floors and walls.</p>
                        <div class="flex justify-between items-center">
                            <span class="font-bold text-lg">₹45/sq.ft</span>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- About Section -->
    <section id="about" class="py-16 bg-gray-100">
        <div class="container mx-auto px-6">
            <div class="flex flex-col md:flex-row items-center">
                <div class="md:w-1/2 mb-8 md:mb-0 md:pr-8">
                    <img src="https://storage.googleapis.com/workspace-0f70711f-8b4e-4d94-86f1-2a93ccde5887/image/1b2337b7-6bb1-4841-812f-5f8db6304bf7.png" alt="Well-organized building materials warehouse with workers managing inventory" class="rounded-lg shadow-lg">
                </div>
                <div class="md:w-1/2">
                    <h2 class="text-3xl font-bold text-primary mb-6">About Our Company</h2>
                    <p class="text-gray-700 mb-4">With over 15 years of experience in the building materials industry, we take pride in supplying high-quality construction materials to contractors, builders, and homeowners across the region.</p>
                    <p class="text-gray-700 mb-4">Our inventory includes everything from foundation materials to finishing products, all meeting the highest industry standards.</p>
                    <ul class="text-gray-700 space-y-2">
                        <li class="flex items-center"><span class="text-secondary mr-2">✓</span> Quality guaranteed materials</li>
                        <li class="flex items-center"><span class="text-secondary mr-2">✓</span> On-time delivery</li>
                        <li class="flex items-center"><span class="text-secondary mr-2">✓</span> Competitive wholesale pricing</li>
                        <li class="flex items-center"><span class="text-secondary mr-2">✓</span> Expert advice and support</li>
                    </ul>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section id="contact" class="py-16 bg-primary text-white">
        <div class="container mx-auto px-6">
            <h2 class="text-3xl font-bold text-center mb-12">Contact Us</h2>
            <div class="flex flex-col md:flex-row gap-8">
                <div class="md:w-1/2">
                    <h3 class="text-2xl font-semibold mb-4">Get in Touch</h3>
                    <p class="mb-6">We're here to answer any questions about our building materials. Call, message, or visit us today!</p>
                    
                    <div class="space-y-4">
                        <div class="flex items-center">
                            <div class="bg-secondary rounded-full p-3 mr-4">
                                <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"></path>
                                </svg>
                            </div>
                            <div>
                                <h4 class="font-semibold">Call Us</h4>
                                <p class="text-lg">9415278677</p>
                            </div>
                        </div>

                        <div class="flex items-center">
                            <div class="bg-secondary rounded-full p-3 mr-4">
                                <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"></path>
                                </svg>
                            </div>
                            <div>
                                <h4 class="font-semibold">Email</h4>
                                <p>sales@buildpro.com</p>
                            </div>
                        </div>

                        <div class="flex items-center">
                            <div class="bg-secondary rounded-full p-3 mr-4">
                                <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"></path>
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"></path>
                                </svg>
                            </div>
                            <div>
                                <h4 class="font-semibold">Address</h4>
                                <p>123 Construction Lane, Industrial Area, City - 201301</p>
                            </div>
                        </div>
                    </div>
                </div>

                <div class="md:w-1/2">
                    <form class="space-y-4">
                        <div>
                            <label for="name" class="block mb-1">Name</label>
                            <input type="text" id="name" class="w-full px-4 py-2 rounded text-gray-800">
                        </div>
                        <div>
                            <label for="phone" class="block mb-1">Phone</label>
                            <input type="tel" id="phone" class="w-full px-4 py-2 rounded text-gray-800">
                        </div>
                        <div>
                            <label for="email" class="block mb-1">Email</label>
                            <input type="email" id="email" class="w-full px-4 py-2 rounded text-gray-800">
                        </div>
                        <div>
                            <label for="message" class="block mb-1">Message</label>
                            <textarea id="message" rows="4" class="w-full px-4 py-2 rounded text-gray-800"></textarea>
                        </div>
                        <button type="submit" class="bg-secondary text-white px-6 py-3 rounded-lg font-semibold hover:bg-opacity-90 transition">Send Message</button>
                    </form>
                </div>
            </div>
        </div>
    </section>

    <!-- WhatsApp Float -->
    <a href="https://wa.me/919415278677" class="fixed bottom-8 right-8 bg-green-500 text-white w-16 h-16 rounded-full flex items-center justify-center shadow-lg hover:bg-green-600 transition whatsapp-btn">
        <svg class="w-8 h-8" fill="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
            <path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.966-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.174-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L0 24l6.335-1.652a11.882 11.882 0 005.663 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"/>
        </svg>
    </a>

    <!-- Footer -->
    <footer class="bg-gray-800 text-white py-8">
        <div class="container mx-auto px-6">
            <div class="flex flex-col md:flex-row justify-between">
                <div class="mb-6 md:mb-0">
                    <h3 class="text-xl font-bold mb-4">BuildPro</h3>
                    <p class="max-w-xs">Your trusted partner for quality building materials and construction supplies.</p>
                </div>
                <div class="grid grid-cols-2 gap-8">
                    <div>
                        <h4 class="text-lg font-semibold mb-4">Quick Links</h4>
                        <ul class="space-y-2">
                            <li><a href="#home" class="hover:text-secondary">Home</a></li>
                            <li><a href="#products" class="hover:text-secondary">Products</a></li>
                            <li><a href="#about" class="hover:text-secondary">About</a></li>
                            <li><a href="#contact" class="hover:text-secondary">Contact</a></li>
                        </ul>
                    </div>
                    <div>
                        <h4 class="text-lg font-semibold mb-4">Contact Info</h4>
                        <ul class="space-y-2">
                            <li>9415278677</li>
                            <li>sales@buildpro.com</li>
                            <li>123 Construction Lane, City</li>
                        </ul>
                    </div>
                </div>
            </div>
            <div class="border-t border-gray-700 mt-8 pt-8 text-center">
                <p>© 2023 BuildPro Building Materials. All rights reserved.</p>
            </div>
        </div>
    </footer>

    <script>
        // Mobile menu toggle
        document.querySelector('.mobile-menu-button').addEventListener('click', function() {
            document.querySelector('.md\\:flex').classList.toggle('hidden');
        });

        // Form submission
        document.querySelector('form').addEventListener('submit', function(e) {
            e.preventDefault();
            alert('Thank you for your message! We will contact you shortly.');
            this.reset();
        });
    </script>
</body>
</html>


