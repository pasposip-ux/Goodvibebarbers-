<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Good Vibes Barber Shop | Premium Grooming in Singapore</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&family=Playfair+Display:wght@400;500;600&display=swap" rel="stylesheet">
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://maps.googleapis.com/maps/api/js?key=AIzaSyA2_5HoKj3Hb5N9CvW1q4VJhKZgQ4S4n4M&libraries=places"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        'matte-black': '#1a1a1a',
                        'warm-gold': '#b89f65',
                        'off-white': '#f8f7f3'
                    },
                    fontFamily: {
                        'inter': ['Inter', 'sans-serif'],
                        'playfair': ['Playfair Display', 'serif']
                    },
                    animation: {
                        'fade-in': 'fadeIn 0.8s ease-in-out',
                        'slide-up': 'slideUp 0.6s ease-out'
                    },
                    keyframes: {
                        fadeIn: {
                            '0%': { opacity: '0' },
                            '100%': { opacity: '1' }
                        },
                        slideUp: {
                            '0%': { transform: 'translateY(20px)', opacity: '0' },
                            '100%': { transform: 'translateY(0)', opacity: '1' }
                        }
                    }
                }
            }
        }
    </script>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f8f7f3;
            color: #1a1a1a;
            overflow-x: hidden;
        }
        
        .hero-gradient {
            background: linear-gradient(135deg, rgba(248,247,243,0.9) 0%, rgba(248,247,243,0.7) 100%), url('https://images.unsplash.com/photo-1585747860715-2ba37e788b70?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=2074&q=80') center/cover no-repeat;
        }
        
        .service-card {
            transition: all 0.3s ease;
            border-bottom: 3px solid transparent;
        }
        
        .service-card:hover {
            transform: translateY(-8px);
            border-bottom: 3px solid #b89f65;
            box-shadow: 0 10px 25px rgba(0,0,0,0.08);
        }
        
        .booking-widget {
            min-height: 800px;
        }
        
        .instagram-feed {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
            gap: 12px;
        }
        
        .insta-post {
            aspect-ratio: 1/1;
            background-color: #eaeaea;
            border-radius: 8px;
            overflow: hidden;
        }
        
        .gold-underline {
            position: relative;
            display: inline-block;
        }
        
        .gold-underline:after {
            content: '';
            position: absolute;
            width: 60%;
            height: 3px;
            background-color: #b89f65;
            bottom: -8px;
            left: 20%;
        }
        
        .mobile-menu {
            transform: translateX(100%);
            transition: transform 0.3s ease;
        }
        
        .mobile-menu.active {
            transform: translateX(0);
        }
        
        @media (max-width: 768px) {
            .booking-widget {
                min-height: 700px;
            }
            
            .instagram-feed {
                grid-template-columns: repeat(2, 1fr);
            }
        }
    </style>
</head>
<body class="bg-off-white text-matte-black">
    <!-- Navigation -->
    <header class="sticky top-0 z-50 bg-off-white/95 backdrop-blur-sm border-b border-gray-200">
        <nav class="container mx-auto px-4 py-4 flex justify-between items-center">
            <div class="flex items-center">
                <a href="#" class="text-2xl font-playfair font-semibold">Good Vibes <span class="text-warm-gold">Barber Shop</span></a>
            </div>
            
            <!-- Desktop Navigation -->
            <div class="hidden md:flex items-center space-x-8">
                <a href="#home" class="font-medium hover:text-warm-gold transition">Home</a>
                <a href="#services" class="font-medium hover:text-warm-gold transition">Services</a>
                <a href="#about" class="font-medium hover:text-warm-gold transition">About</a>
                <a href="#contact" class="font-medium hover:text-warm-gold transition">Contact</a>
                <a href="#booking" class="bg-matte-black text-white px-6 py-3 rounded-md font-medium hover:bg-warm-gold hover:text-matte-black transition">Book Now</a>
            </div>
            
            <!-- Mobile menu button -->
            <button id="mobile-menu-button" class="md:hidden text-2xl">
                <i class="fas fa-bars"></i>
            </button>
        </nav>
        
        <!-- Mobile Menu -->
        <div id="mobile-menu" class="mobile-menu fixed inset-y-0 right-0 w-64 bg-off-white shadow-xl z-50 p-6 md:hidden">
            <div class="flex justify-between items-center mb-8">
                <div class="text-xl font-playfair font-semibold">Good Vibes</div>
                <button id="close-menu" class="text-2xl"><i class="fas fa-times"></i></button>
            </div>
            <div class="flex flex-col space-y-6">
                <a href="#home" class="text-lg font-medium hover:text-warm-gold transition">Home</a>
                <a href="#services" class="text-lg font-medium hover:text-warm-gold transition">Services</a>
                <a href="#about" class="text-lg font-medium hover:text-warm-gold transition">About</a>
                <a href="#contact" class="text-lg font-medium hover:text-warm-gold transition">Contact</a>
                <a href="#booking" class="bg-matte-black text-white px-6 py-3 rounded-md font-medium text-center mt-4 hover:bg-warm-gold hover:text-matte-black transition">Book Now</a>
            </div>
            <div class="mt-12 pt-8 border-t border-gray-200">
                <div class="flex space-x-4">
                    <a href="#" class="text-warm-gold text-xl"><i class="fab fa-instagram"></i></a>
                    <a href="#" class="text-warm-gold text-xl"><i class="fas fa-phone"></i></a>
                    <a href="#" class="text-warm-gold text-xl"><i class="fas fa-envelope"></i></a>
                </div>
            </div>
        </div>
    </header>

    <!-- Hero Section -->
    <section id="home" class="hero-gradient min-h-[90vh] flex items-center animate-fade-in">
        <div class="container mx-auto px-4 py-16">
            <div class="max-w-2xl">
                <h1 class="text-5xl md:text-7xl font-playfair font-bold mb-6 animate-slide-up">Zero Stress. <span class="text-warm-gold">Perfect Fades.</span></h1>
                <p class="text-2xl md:text-3xl font-light mb-8 text-gray-700 animate-slide-up" style="animation-delay: 0.2s">More Than a Haircut, It's a Vibe.</p>
                <p class="text-lg mb-10 text-gray-600 animate-slide-up" style="animation-delay: 0.4s">Premium grooming experience in the heart of Singapore. Your best look starts here.</p>
                <div class="flex flex-wrap gap-4 animate-slide-up" style="animation-delay: 0.6s">
                    <a href="#booking" class="bg-warm-gold text-matte-black px-8 py-4 rounded-md font-semibold hover:bg-amber-700 hover:text-white transition">Book Appointment</a>
                    <a href="#services" class="border-2 border-matte-black px-8 py-4 rounded-md font-semibold hover:bg-matte-black hover:text-white transition">View Services</a>
                </div>
            </div>
        </div>
    </section>

    <!-- Services Section -->
    <section id="services" class="py-20 bg-white">
        <div class="container mx-auto px-4">
            <div class="text-center mb-16">
                <h2 class="text-4xl md:text-5xl font-playfair font-bold mb-4 gold-underline">Our Services</h2>
                <p class="text-gray-600 max-w-2xl mx-auto">Precision grooming services designed for the modern gentleman. All services include complimentary consultation.</p>
            </div>
            
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
                <!-- Service Cards -->
                <div class="service-card bg-off-white p-8 rounded-lg shadow-md">
                    <div class="flex justify-between items-start mb-4">
                        <h3 class="text-2xl font-semibold">Haircut</h3>
                        <span class="text-warm-gold font-bold text-2xl">$35</span>
                    </div>
                    <p class="text-gray-600 mb-6">Precision cut and style with clipper and scissor work. Includes shampoo and finish.</p>
                    <div class="text-gray-500"><i class="far fa-clock mr-2"></i> 40 mins</div>
                </div>
                
                <div class="service-card bg-off-white p-8 rounded-lg shadow-md">
                    <div class="flex justify-between items-start mb-4">
                        <h3 class="text-2xl font-semibold">Student Haircut</h3>
                        <span class="text-warm-gold font-bold text-2xl">$25</span>
                    </div>
                    <p class="text-gray-600 mb-6">Special rate for students with valid ID. Same precision, friendly price.</p>
                    <div class="text-gray-500"><i class="far fa-clock mr-2"></i> 30 mins</div>
                </div>
                
                <div class="service-card bg-off-white p-8 rounded-lg shadow-md">
                    <div class="flex justify-between items-start mb-4">
                        <h3 class="text-2xl font-semibold">Vibes Experience</h3>
                        <span class="text-warm-gold font-bold text-2xl">$55</span>
                    </div>
                    <p class="text-gray-600 mb-6">Full service: Haircut & Beard Trim/Shave. Our most popular package.</p>
                    <div class="text-gray-500"><i class="far fa-clock mr-2"></i> 60 mins</div>
                </div>
                
                <div class="service-card bg-off-white p-8 rounded-lg shadow-md">
                    <div class="flex justify-between items-start mb-4">
                        <h3 class="text-2xl font-semibold">Beard Trim</h3>
                        <span class="text-warm-gold font-bold text-2xl">$25</span>
                    </div>
                    <p class="text-gray-600 mb-6">Precision beard shaping and trimming with hot towel treatment.</p>
                    <div class="text-gray-500"><i class="far fa-clock mr-2"></i> 30 mins</div>
                </div>
                
                <div class="service-card bg-off-white p-8 rounded-lg shadow-md">
                    <div class="flex justify-between items-start mb-4">
                        <h3 class="text-2xl font-semibold">Clean Shave</h3>
                        <span class="text-warm-gold font-bold text-2xl">$30</span>
                    </div>
                    <p class="text-gray-600 mb-6">Traditional straight razor shave with pre-shave oil and hot towels.</p>
                    <div class="text-gray-500"><i class="far fa-clock mr-2"></i> 30 mins</div>
                </div>
                
                <div class="service-card bg-off-white p-8 rounded-lg shadow-md">
                    <div class="flex justify-between items-start mb-4">
                        <h3 class="text-2xl font-semibold">Good Vibes Experience</h3>
                        <span class="text-warm-gold font-bold text-2xl">$70</span>
                    </div>
                    <p class="text-gray-600 mb-6">The works: Haircut, Head Massage, Beard/Shave, and Facial treatment.</p>
                    <div class="text-gray-500"><i class="far fa-clock mr-2"></i> 75-90 mins</div>
                </div>
            </div>
            
            <div class="mt-12 grid grid-cols-1 md:grid-cols-2 gap-8">
                <div class="bg-matte-black text-white p-8 rounded-lg">
                    <h3 class="text-2xl font-semibold mb-4 text-warm-gold">Add-On Services</h3>
                    <div class="flex justify-between py-3 border-b border-gray-700">
                        <span>Ear Wax</span>
                        <span class="font-semibold">$8</span>
                    </div>
                    <div class="flex justify-between py-3">
                        <span>Nose Wax</span>
                        <span class="font-semibold">$8</span>
                    </div>
                </div>
                
                <div class="bg-warm-gold text-matte-black p-8 rounded-lg">
                    <h3 class="text-2xl font-semibold mb-4">Why Choose Good Vibes?</h3>
                    <ul class="space-y-2">
                        <li class="flex items-start"><i class="fas fa-check mt-1 mr-3"></i> <span>Expert barbers with 10+ years experience</span></li>
                        <li class="flex items-start"><i class="fas fa-check mt-1 mr-3"></i> <span>Premium products & tools</span></li>
                        <li class="flex items-start"><i class="fas fa-check mt-1 mr-3"></i> <span>Relaxing, stress-free environment</span></li>
                        <li class="flex items-start"><i class="fas fa-check mt-1 mr-3"></i> <span>Convenient online booking</span></li>
                    </ul>
                </div>
            </div>
        </div>
    </section>

    <!-- About Section -->
    <section id="about" class="py-20 bg-off-white">
        <div class="container mx-auto px-4">
            <div class="grid grid-cols-1 lg:grid-cols-2 gap-12 items-center">
                <div>
                    <h2 class="text-4xl md:text-5xl font-playfair font-bold mb-6 gold-underline">About Us</h2>
                    <p class="text-lg text-gray-700 mb-6">Located at Yung An Road, Good Vibes Barber Shop is the go-to spot for premium grooming in Singapore.</p>
                    <p class="text-gray-600 mb-8">We specialize in precision fades and a relaxing atmosphere. Whether you're a student looking for a fresh look or you're ready for the full 'Good Vibes Experience,' our goal is to make sure you leave looking sharp and feeling stress-free.</p>
                    <div class="flex items-center space-x-6">
                        <div class="text-center">
                            <div class="text-3xl font-bold text-warm-gold">10+</div>
                            <div class="text-gray-600">Years Experience</div>
                        </div>
                        <div class="text-center">
                            <div class="text-3xl font-bold text-warm-gold">5K+</div>
                            <div class="text-gray-600">Happy Clients</div>
                        </div>
                        <div class="text-center">
                            <div class="text-3xl font-bold text-warm-gold">100%</div>
                            <div class="text-gray-600">Satisfaction</div>
                        </div>
                    </div>
                </div>
                <div class="relative">
                    <div class="bg-warm-gold h-80 w-full rounded-lg shadow-xl"></div>
                    <div class="bg-matte-black text-white p-6 rounded-lg shadow-xl absolute -bottom-6 -right-6 w-4/5">
                        <h3 class="text-xl font-semibold mb-3">Our Philosophy</h3>
                        <p class="text-gray-300">We believe a great haircut is more than just grooming—it's an experience that boosts confidence and sets the tone for your day.</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Booking Section -->
    <section id="booking" class="py-20 bg-white">
        <div class="container mx-auto px-4">
            <div class="text-center mb-12">
                <h2 class="text-4xl md:text-5xl font-playfair font-bold mb-4 gold-underline">Book Your Appointment</h2>
                <p class="text-gray-600 max-w-2xl mx-auto">Select your preferred service, date and time. We'll send SMS/Email reminders before your appointment.</p>
            </div>
            
            <!-- Booking Widget -->
            <div class="booking-widget bg-off-white rounded-xl shadow-lg p-4 md:p-8">
                <div class="text-center py-8">
                    <h3 class="text-2xl font-semibold mb-4">Online Booking System</h3>
                    <p class="text-gray-600 mb-6">Our booking system is powered by Fresha for seamless scheduling.</p>
                    <div class="flex justify-center">
                        <div class="inline-flex flex-col md:flex-row gap-4">
                            <div class="flex items-center">
                                <i class="fas fa-calendar-check text-warm-gold text-2xl mr-3"></i>
                                <div>
                                    <div class="font-semibold">Easy Scheduling</div>
                                    <div class="text-sm text-gray-500">Book 24/7 online</div>
                                </div>
                            </div>
                            <div class="flex items-center">
                                <i class="fas fa-bell text-warm-gold text-2xl mr-3"></i>
                                <div>
                                    <div class="font-semibold">Smart Reminders</div>
                                    <div class="text-sm text-gray-500">SMS & Email alerts</div>
                                </div>
                            </div>
                            <div class="flex items-center">
                                <i class="fas fa-clock text-warm-gold text-2xl mr-3"></i>
                                <div>
                                    <div class="font-semibold">Flexible Times</div>
                                    <div class="text-sm text-gray-500">Mon-Sat: 11AM-8PM</div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
                
                <!-- Placeholder for booking widget -->
                <div class="bg-gray-100 rounded-lg p-8 text-center border-2 border-dashed border-gray-300">
                    <i class="fas fa-calendar-alt text-5xl text-gray-400 mb-6"></i>
                    <h4 class="text-xl font-semibold mb-3">Integrated Booking System</h4>
                    <p class="text-gray-600 mb-6">In a production environment, this would connect to Fresha, Acuity, or a custom booking system.</p>
                    <button class="bg-warm-gold text-matte-black px-8 py-3 rounded-md font-semibold hover:bg-amber-700 hover:text-white transition">Launch Booking Widget</button>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact & Location -->
    <section id="contact" class="py-20 bg-matte-black text-white">
        <div class="container mx-auto px-4">
            <div class="text-center mb-12">
                <h2 class="text-4xl md:text-5xl font-playfair font-bold mb-4">Visit Our Shop</h2>
                <p class="text-gray-300 max-w-2xl mx-auto">Experience premium grooming in our modern-industrial space.</p>
            </div>
            
            <div class="grid grid-cols-1 lg:grid-cols-2 gap-12">
                <div>
                    <h3 class="text-2xl font-semibold mb-6 text-warm-gold">Contact Information</h3>
                    
                    <div class="space-y-6 mb-10">
                        <div class="flex items-start">
                            <i class="fas fa-map-marker-alt text-warm-gold text-xl mt-1 mr-4"></i>
                            <div>
                                <h4 class="font-semibold">Address</h4>
                                <p class="text-gray-300">BLK 360 YUNG AN ROAD #04-101, SINGAPORE 610360</p>
                            </div>
                        </div>
                        
                        <div class="flex items-start">
                            <i class="fas fa-clock text-warm-gold text-xl mt-1 mr-4"></i>
                            <div>
                                <h4 class="font-semibold">Operating Hours</h4>
                                <p class="text-gray-300">Mon – Sat | 11:00 AM – 8:00 PM</p>
                                <p class="text-gray-400">Closed Sundays</p>
                            </div>
                        </div>
                        
                        <div class="flex items-start">
                            <i class="fas fa-phone text-warm-gold text-xl mt-1 mr-4"></i>
                            <div>
                                <h4 class="font-semibold">Phone</h4>
                                <p class="text-gray-300">+65 8727 3741</p>
                            </div>
                        </div>
                        
                        <div class="flex items-start">
                            <i class="fas fa-envelope text-warm-gold text-xl mt-1 mr-4"></i>
                            <div>
                                <h4 class="font-semibold">Email</h4>
                                <p class="text-gray-300">pasposip@gmail.com</p>
                            </div>
                        </div>
                    </div>
                    
                    <h3 class="text-2xl font-semibold mb-6 text-warm-gold">Connect With Us</h3>
                    <div class="flex space-x-4 mb-8">
                        <a href="#" class="bg-gray-800 hover:bg-warm-gold hover:text-matte-black w-12 h-12 rounded-full flex items-center justify-center text-xl transition">
                            <i class="fab fa-instagram"></i>
                        </a>
                        <a href="#" class="bg-gray-800 hover:bg-warm-gold hover:text-matte-black w-12 h-12 rounded-full flex items-center justify-center text-xl transition">
                            <i class="fab fa-facebook-f"></i>
                        </a>
                        <a href="#" class="bg-gray-800 hover:bg-warm-gold hover:text-matte-black w-12 h-12 rounded-full flex items-center justify-center text-xl transition">
                            <i class="fab fa-whatsapp"></i>
                        </a>
                    </div>
                </div>
                
                <div>
                    <!-- Google Maps Embed -->
                    <div class="h-96 bg-gray-800 rounded-lg overflow-hidden mb-8">
                        <div id="map" class="h-full w-full"></div>
                    </div>
                    
                    <!-- Instagram Feed -->
                    <h3 class="text-2xl font-semibold mb-6 text-warm-gold">Instagram Feed</h3>
                    <div class="instagram-feed">
                        <div class="insta-post"></div>
                        <div class="insta-post"></div>
                        <div class="insta-post"></div>
                        <div class="insta-post"></div>
                        <div class="insta-post"></div>
                        <div class="insta-post"></div>
                    </div>
                    <p class="text-gray-400 mt-4">Follow us <a href="#" class="text-warm-gold hover:underline">@GoodVibesBarberShop</a> for latest styles and promotions.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="bg-gray-900 text-white py-12">
        <div class="container mx-auto px-4">
            <div class="flex flex-col md:flex-row justify-between items-center">
                <div class="mb-6 md:mb-0">
                    <div class="text-2xl font-playfair font-semibold mb-2">Good Vibes Barber Shop</div>
                    <p class="text-gray-400">Zero Stress. Perfect Fades. More Than a Haircut, It's a Vibe.</p>
                </div>
                
                <div class="flex flex-col items-center md:items-end">
                    <a href="#booking" class="bg-warm-gold text-matte-black px-8 py-3 rounded-md font-semibold hover:bg-amber-700 hover:text-white transition mb-4">Book Now</a>
                    <p class="text-gray-400 text-sm">© 2023 Good Vibes Barber Shop. All rights reserved.</p>
                    <p class="text-gray-400 text-sm mt-1">Website: www.GoodVibesBarber.com</p>
                </div>
            </div>
        </div>
    </footer>

    <script>
        // Mobile Menu Toggle
        const mobileMenuButton = document.getElementById('mobile-menu-button');
        const closeMenuButton = document.getElementById('close-menu');
        const mobileMenu = document.getElementById('mobile-menu');
        
        mobileMenuButton.addEventListener('click', () => {
            mobileMenu.classList.add('active');
            document.body.style.overflow = 'hidden';
        });
        
        closeMenuButton.addEventListener('click', () => {
            mobileMenu.classList.remove('active');
            document.body.style.overflow = 'auto';
        });
        
        // Close menu when clicking on a link
        document.querySelectorAll('#mobile-menu a').forEach(link => {
            link.addEventListener('click', () => {
                mobileMenu.classList.remove('active');
                document.body.style.overflow = 'auto';
            });
        });
        
        // Smooth scrolling for anchor links
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function(e) {
                e.preventDefault();
                
                const targetId = this.getAttribute('href');
                if(targetId === '#') return;
                
                const targetElement = document.querySelector(targetId);
                if(targetElement) {
                    window.scrollTo({
                        top: targetElement.offsetTop - 80,
                        behavior: 'smooth'
                    });
                }
            });
        });
        
        // Initialize Google Map
        function initMap() {
            const location = { lat: 1.3333, lng: 103.7455 }; // Approximate Singapore coordinates
            
            const map = new google.maps.Map(document.getElementById("map"), {
                zoom: 15,
                center: location,
                styles: [
                    {
                        "featureType": "all",
                        "elementType": "geometry",
                        "stylers": [{"color": "#242f3e"}]
                    },
                    {
                        "featureType": "all",
                        "elementType": "labels.text.stroke",
                        "stylers": [{"lightness": -80}]
                    },
                    {
                        "featureType": "administrative",
                        "elementType": "labels.text.fill",
                        "stylers": [{"color": "#746855"}]
                    },
                    {
                        "featureType": "poi",
                        "elementType": "labels.text.fill",
                        "stylers": [{"color": "#d59563"}]
                    },
                    {
                        "featureType": "poi.park",
                        "elementType": "geometry",
                        "stylers": [{"color": "#263c3f"}]
                    },
                    {
                        "featureType": "road",
                        "elementType": "geometry.fill",
                        "stylers": [{"color": "#2b3544"}]
                    }
                ]
            });
            
            const marker = new google.maps.Marker({
                position: location,
                map: map,
                title: "Good Vibes Barber Shop",
                icon: {
                    url: "https://maps.google.com/mapfiles/ms/icons/gold-dot.png"
                }
            });
            
            const infowindow = new google.maps.InfoWindow({
                content: "<div style='padding: 10px;'><h4 style='margin: 0 0 5px; color: #b89f65;'>Good Vibes Barber Shop</h4><p>BLK 360 YUNG AN ROAD #04-101<br>SINGAPORE 610360</p></div>"
            });
            
            marker.addListener("click", () => {
                infowindow.open(map, marker);
            });
        }
        
        // Initialize map when Google Maps API is loaded
        if(typeof google !== 'undefined') {
            window.onload = initMap;
        }
        
        // Animation on scroll
        const observerOptions = {
            threshold: 0.1,
            rootMargin: '0px 0px -50px 0px'
        };
        
        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if(entry.isIntersecting) {
                    entry.target.style.opacity = '1';
                    entry.target.style.transform = 'translateY(0)';
                }
            });
        }, observerOptions);
        
        // Observe service cards for animation
        document.querySelectorAll('.service-card').forEach(card => {
            card.style.opacity = '0';
            card.style.transform = 'translateY(20px)';
            card.style.transition = 'opacity 0.6s ease, transform 0.6s ease';
            observer.observe(card);
        });
    </script>
</body>
</html>
