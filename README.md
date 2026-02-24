<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>REmodel | Luxury Recycled Outdoor Living</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/gsap.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/ScrollTrigger.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
    <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@400;600;800&family=Playfair+Display:ital,wght@0,400;0,600;1,400&family=Inter:wght@300;400;500&display=swap" rel="stylesheet">
    
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        coal: '#0a0a0a',
                        'coal-light': '#1a1a1a',
                        'old-money': '#1b4d3e',
                        'old-money-light': '#2d6a56',
                        'old-money-dark': '#0f2e26',
                        'cream': '#f5f5dc',
                        'gold': '#c9a962'
                    },
                    fontFamily: {
                        'display': ['Cinzel', 'serif'],
                        'serif': ['Playfair Display', 'serif'],
                        'sans': ['Inter', 'sans-serif']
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
            background-color: #0a0a0a;
            color: #f5f5dc;
            overflow-x: hidden;
            cursor: none;
        }
        
        .custom-cursor {
            width: 20px;
            height: 20px;
            border: 2px solid #c9a962;
            border-radius: 50%;
            position: fixed;
            pointer-events: none;
            z-index: 9999;
            transition: transform 0.1s, background 0.3s;
            mix-blend-mode: difference;
        }
        
        .custom-cursor.hover {
            transform: scale(2);
            background: rgba(201, 169, 98, 0.3);
        }
        
        .grain-overlay {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 9998;
            opacity: 0.03;
            background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 200 200' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noiseFilter'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noiseFilter)'/%3E%3C/svg%3E");
        }
        
        .hero-3d-container {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: 0;
        }
        
        .floating-element {
            position: absolute;
            transition: transform 0.3s ease-out;
            will-change: transform;
        }
        
        .text-reveal {
            clip-path: polygon(0 0, 100% 0, 100% 100%, 0% 100%);
        }
        
        .char {
            display: inline-block;
            transform: translateY(100%);
            opacity: 0;
        }
        
        .product-card {
            transform-style: preserve-3d;
            transition: transform 0.6s cubic-bezier(0.23, 1, 0.32, 1);
        }
        
        .product-card:hover {
            transform: rotateY(5deg) rotateX(5deg) translateZ(20px);
        }
        
        .product-image {
            transition: transform 0.6s cubic-bezier(0.23, 1, 0.32, 1);
        }
        
        .product-card:hover .product-image {
            transform: scale(1.05) translateZ(30px);
        }
        
        .luxury-border {
            position: relative;
        }
        
        .luxury-border::before {
            content: '';
            position: absolute;
            inset: 0;
            border: 1px solid transparent;
            background: linear-gradient(135deg, #c9a962, #1b4d3e, #c9a962) border-box;
            -webkit-mask: linear-gradient(#fff 0 0) padding-box, linear-gradient(#fff 0 0);
            mask: linear-gradient(#fff 0 0) padding-box, linear-gradient(#fff 0 0);
            -webkit-mask-composite: xor;
            mask-composite: exclude;
            opacity: 0;
            transition: opacity 0.5s;
        }
        
        .luxury-border:hover::before {
            opacity: 1;
        }
        
        .parallax-layer {
            will-change: transform;
        }
        
        .gold-shimmer {
            background: linear-gradient(90deg, transparent, rgba(201, 169, 98, 0.4), transparent);
            background-size: 200% 100%;
            animation: shimmer 3s infinite;
        }
        
        @keyframes shimmer {
            0% { background-position: -200% 0; }
            100% { background-position: 200% 0; }
        }
        
        .magnetic-btn {
            transition: transform 0.3s cubic-bezier(0.23, 1, 0.32, 1);
        }
        
        .scroll-indicator {
            animation: bounce 2s infinite;
        }
        
        @keyframes bounce {
            0%, 20%, 50%, 80%, 100% { transform: translateY(0); }
            40% { transform: translateY(-10px); }
            60% { transform: translateY(-5px); }
        }
        
        .nav-link {
            position: relative;
            overflow: hidden;
        }
        
        .nav-link::after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 0;
            width: 100%;
            height: 1px;
            background: #c9a962;
            transform: translateX(-100%);
            transition: transform 0.4s cubic-bezier(0.23, 1, 0.32, 1);
        }
        
        .nav-link:hover::after {
            transform: translateX(0);
        }
        
        .perspective-container {
            perspective: 1000px;
        }
        
        .tilt-card {
            transform-style: preserve-3d;
            transition: transform 0.1s;
        }
        
        .depth-shadow {
            box-shadow: 
                0 1px 1px rgba(0,0,0,0.3),
                0 2px 2px rgba(0,0,0,0.3),
                0 4px 4px rgba(0,0,0,0.3),
                0 8px 8px rgba(0,0,0,0.3),
                0 16px 16px rgba(0,0,0,0.3);
        }
        
        .text-stroke {
            -webkit-text-stroke: 1px rgba(201, 169, 98, 0.3);
            color: transparent;
        }
        
        .blend-difference {
            mix-blend-mode: difference;
        }
    </style>
</head>
<body class="bg-coal text-cream font-sans antialiased">

    <!-- Custom Cursor -->
    <div class="custom-cursor" id="cursor"></div>
    
    <!-- Grain Overlay -->
    <div class="grain-overlay"></div>

    <!-- Navigation -->
    <nav class="fixed top-0 left-0 w-full z-50 px-8 py-6 flex justify-between items-center mix-blend-difference">
        <div class="logo-container overflow-hidden">
            <h1 class="font-display text-3xl font-bold tracking-widest text-gold transform translate-y-full" id="logo">
                REmodel
            </h1>
        </div>
        
        <div class="hidden md:flex space-x-12">
            <a href="#collections" class="nav-link font-serif text-sm tracking-widest uppercase hover:text-gold transition-colors">Collections</a>
            <a href="#craftsmanship" class="nav-link font-serif text-sm tracking-widest uppercase hover:text-gold transition-colors">Craftsmanship</a>
            <a href="#sustainability" class="nav-link font-serif text-sm tracking-widest uppercase hover:text-gold transition-colors">Sustainability</a>
            <a href="#contact" class="nav-link font-serif text-sm tracking-widest uppercase hover:text-gold transition-colors">Contact</a>
        </div>
        
        <button class="magnetic-btn px-6 py-2 border border-gold text-gold font-serif text-sm tracking-widest uppercase hover:bg-gold hover:text-coal transition-all duration-500" id="menuBtn">
            Menu
        </button>
    </nav>

    <!-- Hero Section with 3D Canvas -->
    <section class="relative w-full h-screen overflow-hidden">
        <canvas id="heroCanvas" class="absolute inset-0 w-full h-full"></canvas>
        
        <div class="absolute inset-0 bg-gradient-to-b from-coal/30 via-transparent to-coal z-10"></div>
        
        <div class="relative z-20 h-full flex flex-col justify-center items-center text-center px-4">
            <div class="overflow-hidden mb-4">
                <p class="font-serif text-gold text-lg tracking-[0.3em] uppercase transform translate-y-full" id="heroSubtitle">
                    Sustainable Luxury
                </p>
            </div>
            
            <div class="overflow-hidden">
                <h1 class="font-display text-6xl md:text-9xl font-bold tracking-tighter leading-none" id="heroTitle">
                    <span class="block text-reveal">
                        <span class="char">R</span><span class="char">E</span><span class="char">m</span><span class="char">o</span><span class="char">d</span><span class="char">e</span><span class="char">l</span>
                    </span>
                </h1>
            </div>
            
            <div class="overflow-hidden mt-6">
                <p class="font-serif text-xl md:text-2xl text-cream/80 max-w-2xl transform translate-y-full" id="heroDesc">
                    Where recycled materials meet timeless elegance. Hand-crafted outdoor furniture for the discerning few.
                </p>
            </div>
            
            <div class="mt-12 transform scale-0" id="heroCta">
                <a href="#collections" class="magnetic-btn inline-block px-10 py-4 bg-old-money text-cream font-serif text-sm tracking-widest uppercase hover:bg-old-money-light transition-all duration-500 depth-shadow">
                    Explore Collection
                </a>
            </div>
        </div>
        
        <div class="absolute bottom-10 left-1/2 transform -translate-x-1/2 z-20 scroll-indicator">
            <div class="w-6 h-10 border-2 border-gold/50 rounded-full flex justify-center pt-2">
                <div class="w-1 h-2 bg-gold rounded-full animate-bounce"></div>
            </div>
        </div>
    </section>

    <!-- Marquee Section -->
    <div class="w-full py-8 bg-old-money-dark overflow-hidden border-y border-gold/20">
        <div class="flex whitespace-nowrap" id="marquee">
            <span class="font-display text-4xl md:text-6xl text-gold/20 mx-8">RECYCLED PLASTIC</span>
            <span class="font-display text-4xl md:text-6xl text-gold mx-8">•</span>
            <span class="font-display text-4xl md:text-6xl text-gold/20 mx-8">TIMELESS DESIGN</span>
            <span class="font-display text-4xl md:text-6xl text-gold mx-8">•</span>
            <span class="font-display text-4xl md:text-6xl text-gold/20 mx-8">SUSTAINABLE LUXURY</span>
            <span class="font-display text-4xl md:text-6xl text-gold mx-8">•</span>
            <span class="font-display text-4xl md:text-6xl text-gold/20 mx-8">HAND CRAFTED</span>
            <span class="font-display text-4xl md:text-6xl text-gold mx-8">•</span>
        </div>
    </div>

    <!-- Featured Collections -->
    <section id="collections" class="relative py-32 px-4 md:px-16 bg-coal">
        <div class="max-w-7xl mx-auto">
            <div class="flex flex-col md:flex-row justify-between items-end mb-20">
                <div>
                    <p class="font-serif text-gold text-sm tracking-[0.3em] uppercase mb-4 reveal-text">The Collection</p>
                    <h2 class="font-display text-5xl md:text-7xl font-bold leading-tight reveal-text">
                        Outdoor<br>
                        <span class="text-stroke">Opulence</span>
                    </h2>
                </div>
                <p class="font-sans text-cream/60 max-w-md mt-6 md:mt-0 text-sm leading-relaxed reveal-text">
                    Each piece is meticulously crafted from 100% recycled materials, transformed into furniture that withstands the elements while exuding sophistication.
                </p>
            </div>

            <!-- 3D Product Grid -->
            <div class="perspective-container">
                <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8" id="productGrid">
                    
                    <!-- Product 1: L-Shape Lounge -->
                    <div class="product-card group relative luxury-border bg-coal-light overflow-hidden cursor-pointer" data-product="1">
                        <div class="aspect-[4/3] overflow-hidden">
                            <img src="/mnt/kimi/upload/Light-Grey-Cove-Set-with-no-cushions-1.jpg" alt="Cove L-Shape Lounge" class="product-image w-full h-full object-cover">
                        </div>
                        <div class="absolute inset-0 bg-gradient-to-t from-coal via-coal/50 to-transparent opacity-0 group-hover:opacity-100 transition-opacity duration-500"></div>
                        <div class="absolute bottom-0 left-0 p-8 transform translate-y-4 group-hover:translate-y-0 transition-transform duration-500">
                            <p class="font-serif text-gold text-xs tracking-widest uppercase mb-2">The Cove Collection</p>
                            <h3 class="font-display text-2xl font-bold mb-2">L-Shape Lounge</h3>
                            <p class="font-sans text-sm text-cream/60 mb-4 opacity-0 group-hover:opacity-100 transition-opacity duration-500 delay-100">Modular elegance for expansive terraces</p>
                            <span class="inline-block text-gold font-serif text-sm tracking-widest border-b border-gold pb-1">View Details</span>
                        </div>
                        <div class="absolute top-4 right-4 w-12 h-12 border border-gold/30 rounded-full flex items-center justify-center opacity-0 group-hover:opacity-100 transition-all duration-500 transform scale-50 group-hover:scale-100">
                            <svg class="w-4 h-4 text-gold" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 8l4 4m0 0l-4 4m4-4H3"></path></svg>
                        </div>
                    </div>

                    <!-- Product 2: Garden Dining -->
                    <div class="product-card group relative luxury-border bg-coal-light overflow-hidden cursor-pointer mt-12 md:mt-0" data-product="2">
                        <div class="aspect-[4/3] overflow-hidden">
                            <img src="/mnt/kimi/upload/20210129_154849-scaled-e1617816905633.jpg" alt="Heritage Dining Set" class="product-image w-full h-full object-cover">
                        </div>
                        <div class="absolute inset-0 bg-gradient-to-t from-coal via-coal/50 to-transparent opacity-0 group-hover:opacity-100 transition-opacity duration-500"></div>
                        <div class="absolute bottom-0 left-0 p-8 transform translate-y-4 group-hover:translate-y-0 transition-transform duration-500">
                            <p class="font-serif text-gold text-xs tracking-widest uppercase mb-2">The Heritage Line</p>
                            <h3 class="font-display text-2xl font-bold mb-2">Picnic Ensemble</h3>
                            <p class="font-sans text-sm text-cream/60 mb-4 opacity-0 group-hover:opacity-100 transition-opacity duration-500 delay-100">Communal dining reimagined</p>
                            <span class="inline-block text-gold font-serif text-sm tracking-widest border-b border-gold pb-1">View Details</span>
                        </div>
                    </div>

                    <!-- Product 3: Adirondack -->
                    <div class="product-card group relative luxury-border bg-coal-light overflow-hidden cursor-pointer mt-12 md:mt-24" data-product="3">
                        <div class="aspect-[4/3] overflow-hidden">
                            <img src="/mnt/kimi/upload/mximu-plastic-adirondack-chairs-bs001td-2-64_600.jpg" alt="Adirondack Chairs" class="product-image w-full h-full object-cover">
                        </div>
                        <div class="absolute inset-0 bg-gradient-to-t from-coal via-coal/50 to-transparent opacity-0 group-hover:opacity-100 transition-opacity duration-500"></div>
                        <div class="absolute bottom-0 left-0 p-8 transform translate-y-4 group-hover:translate-y-0 transition-transform duration-500">
                            <p class="font-serif text-gold text-xs tracking-widest uppercase mb-2">The Alpine Series</p>
                            <h3 class="font-display text-2xl font-bold mb-2">Adirondack Pair</h3>
                            <p class="font-sans text-sm text-cream/60 mb-4 opacity-0 group-hover:opacity-100 transition-opacity duration-500 delay-100">Classic silhouettes, modern materials</p>
                            <span class="inline-block text-gold font-serif text-sm tracking-widest border-b border-gold pb-1">View Details</span>
                        </div>
                    </div>

                    <!-- Product 4: Conversation Set -->
                    <div class="product-card group relative luxury-border bg-coal-light overflow-hidden cursor-pointer" data-product="4">
                        <div class="aspect-[4/3] overflow-hidden">
                            <img src="/mnt/kimi/upload/recycled-plastic-conversation-set.jpg" alt="Conversation Set" class="product-image w-full h-full object-cover">
                        </div>
                        <div class="absolute inset-0 bg-gradient-to-t from-coal via-coal/50 to-transparent opacity-0 group-hover:opacity-100 transition-opacity duration-500"></div>
                        <div class="absolute bottom-0 left-0 p-8 transform translate-y-4 group-hover:translate-y-0 transition-transform duration-500">
                            <p class="font-serif text-gold text-xs tracking-widest uppercase mb-2">The Estate Collection</p>
                            <h3 class="font-display text-2xl font-bold mb-2">Fireside Set</h3>
                            <p class="font-sans text-sm text-cream/60 mb-4 opacity-0 group-hover:opacity-100 transition-opacity duration-500 delay-100">Intimate gatherings elevated</p>
                            <span class="inline-block text-gold font-serif text-sm tracking-widest border-b border-gold pb-1">View Details</span>
                        </div>
                    </div>

                    <!-- Product 5: Dark L-Shape -->
                    <div class="product-card group relative luxury-border bg-coal-light overflow-hidden cursor-pointer mt-12 md:mt-0" data-product="5">
                        <div class="aspect-[4/3] overflow-hidden">
                            <img src="/mnt/kimi/upload/Lshapeunitbox6slats (3).jpg" alt="Midnight Lounge" class="product-image w-full h-full object-cover">
                        </div>
                        <div class="absolute inset-0 bg-gradient-to-t from-coal via-coal/50 to-transparent opacity-0 group-hover:opacity-100 transition-opacity duration-500"></div>
                        <div class="absolute bottom-0 left-0 p-8 transform translate-y-4 group-hover:translate-y-0 transition-transform duration-500">
                            <p class="font-serif text-gold text-xs tracking-widest uppercase mb-2">The Noir Series</p>
                            <h3 class="font-display text-2xl font-bold mb-2">Midnight Modular</h3>
                            <p class="font-sans text-sm text-cream/60 mb-4 opacity-0 group-hover:opacity-100 transition-opacity duration-500 delay-100">Bold presence for contemporary spaces</p>
                            <span class="inline-block text-gold font-serif text-sm tracking-widest border-b border-gold pb-1">View Details</span>
                        </div>
                    </div>

                    <!-- Product 6: White Navy Set -->
                    <div class="product-card group relative luxury-border bg-coal-light overflow-hidden cursor-pointer mt-12 md:mt-24" data-product="6">
                        <div class="aspect-[4/3] overflow-hidden">
                            <img src="/mnt/kimi/upload/these-4-companies-make-recycled-plastic-outdoor-furniture_mecc-interiors-inc_loll-white_navy.jpg" alt="Coastal Living Set" class="product-image w-full h-full object-cover">
                        </div>
                        <div class="absolute inset-0 bg-gradient-to-t from-coal via-coal/50 to-transparent opacity-0 group-hover:opacity-100 transition-opacity duration-500"></div>
                        <div class="absolute bottom-0 left-0 p-8 transform translate-y-4 group-hover:translate-y-0 transition-transform duration-500">
                            <p class="font-serif text-gold text-xs tracking-widest uppercase mb-2">The Coastal Edit</p>
                            <h3 class="font-display text-2xl font-bold mb-2">Maritime Lounge</h3>
                            <p class="font-sans text-sm text-cream/60 mb-4 opacity-0 group-hover:opacity-100 transition-opacity duration-500 delay-100">Nautical sophistication</p>
                            <span class="inline-block text-gold font-serif text-sm tracking-widest border-b border-gold pb-1">View Details</span>
                        </div>
                    </div>

                </div>
            </div>
        </div>
    </section>

    <!-- Craftsmanship Section with Parallax -->
    <section id="craftsmanship" class="relative py-32 overflow-hidden bg-coal-light">
        <div class="absolute inset-0 opacity-20">
            <div class="absolute inset-0 bg-[radial-gradient(circle_at_50%_50%,_#1b4d3e_0%,_transparent_70%)]"></div>
        </div>
        
        <div class="relative z-10 max-w-7xl mx-auto px-4 md:px-16">
            <div class="grid grid-cols-1 lg:grid-cols-2 gap-16 items-center">
                <div class="relative">
                    <div class="parallax-layer relative z-10" data-speed="0.5">
                        <img src="/mnt/kimi/upload/cove-set-enviro-timbers-KZN-South-Africa-recycled-wood-plastic-timbers-hand-crafted-furniture-benches-tables-chairs-1-1.jpg" alt="Craftsmanship" class="w-full h-[600px] object-cover depth-shadow">
                    </div>
                    <div class="parallax-layer absolute -bottom-10 -right-10 w-64 h-64 border border-gold/30 z-0" data-speed="-0.3"></div>
                    <div class="parallax-layer absolute -top-10 -left-10 w-32 h-32 bg-old-money/20 z-20" data-speed="0.8"></div>
                </div>
                
                <div class="lg:pl-12">
                    <p class="font-serif text-gold text-sm tracking-[0.3em] uppercase mb-6 reveal-text">Artisanal Excellence</p>
                    <h2 class="font-display text-5xl md:text-6xl font-bold leading-tight mb-8 reveal-text">
                        Hand-Crafted in<br>
                        <span class="text-old-money">South Africa</span>
                    </h2>
                    <div class="space-y-6 font-sans text-cream/70 leading-relaxed reveal-text">
                        <p>Every REmodel piece begins its journey as discarded plastic, carefully selected and processed in our KZN workshop. Our artisans combine traditional woodworking techniques with innovative material science to create furniture that honors both heritage and sustainability.</p>
                        <p>The result is a collection that doesn't compromise. Weather-resistant yet refined. Eco-conscious yet luxurious. Built to last generations while reducing environmental impact.</p>
                    </div>
                    
                    <div class="mt-12 grid grid-cols-3 gap-8 border-t border-gold/20 pt-8 reveal-text">
                        <div>
                            <p class="font-display text-3xl text-gold mb-2">100%</p>
                            <p class="font-sans text-xs uppercase tracking-widest text-cream/50">Recycled Materials</p>
                        </div>
                        <div>
                            <p class="font-display text-3xl text-gold mb-2">25yr</p>
                            <p class="font-sans text-xs uppercase tracking-widest text-cream/50">Warranty</p>
                        </div>
                        <div>
                            <p class="font-display text-3xl text-gold mb-2">0%</p>
                            <p class="font-sans text-xs uppercase tracking-widest text-cream/50">Maintenance</p>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Sustainability Statement -->
    <section id="sustainability" class="relative py-32 bg-coal overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 md:px-16">
            <div class="text-center mb-20">
                <p class="font-serif text-gold text-sm tracking-[0.3em] uppercase mb-4 reveal-text">Our Promise</p>
                <h2 class="font-display text-5xl md:text-7xl font-bold reveal-text">Circular <span class="text-old-money">Luxury</span></h2>
            </div>
            
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
                <div class="tilt-card p-8 border border-gold/10 hover:border-gold/30 transition-colors duration-500 bg-coal-light group">
                    <div class="w-16 h-16 mb-6 relative">
                        <div class="absolute inset-0 bg-old-money/20 transform rotate-45 group-hover:rotate-90 transition-transform duration-700"></div>
                        <svg class="relative z-10 w-full h-full p-4 text-gold" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15"></path></svg>
                    </div>
                    <h3 class="font-display text-xl font-bold mb-3">Recycled Origin</h3>
                    <p class="font-sans text-sm text-cream/60 leading-relaxed">Transformed from post-consumer waste into premium outdoor furniture.</p>
                </div>
                
                <div class="tilt-card p-8 border border-gold/10 hover:border-gold/30 transition-colors duration-500 bg-coal-light group">
                    <div class="w-16 h-16 mb-6 relative">
                        <div class="absolute inset-0 bg-old-money/20 transform rotate-45 group-hover:rotate-90 transition-transform duration-700"></div>
                        <svg class="relative z-10 w-full h-full p-4 text-gold" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M3.055 11H5a2 2 0 012 2v1a2 2 0 002 2 2 2 0 012 2v2.945M8 3.935V5.5A2.5 2.5 0 0010.5 8h.5a2 2 0 012 2 2 2 0 104 0 2 2 0 012-2h1.064M15 20.488V18a2 2 0 012-2h3.064M21 12a9 9 0 11-18 0 9 9 0 0118 0z"></path></svg>
                    </div>
                    <h3 class="font-display text-xl font-bold mb-3">Carbon Neutral</h3>
                    <p class="font-sans text-sm text-cream/60 leading-relaxed">Every purchase offsets carbon emissions through our reforestation partners.</p>
                </div>
                
                <div class="tilt-card p-8 border border-gold/10 hover:border-gold/30 transition-colors duration-500 bg-coal-light group">
                    <div class="w-16 h-16 mb-6 relative">
                        <div class="absolute inset-0 bg-old-money/20 transform rotate-45 group-hover:rotate-90 transition-transform duration-700"></div>
                        <svg class="relative z-10 w-full h-full p-4 text-gold" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z"></path></svg>
                    </div>
                    <h3 class="font-display text-xl font-bold mb-3">Timeless Design</h3>
                    <p class="font-sans text-sm text-cream/60 leading-relaxed">Built to last decades, not seasons. True sustainability through longevity.</p>
                </div>
                
                <div class="tilt-card p-8 border border-gold/10 hover:border-gold/30 transition-colors duration-500 bg-coal-light group">
                    <div class="w-16 h-16 mb-6 relative">
                        <div class="absolute inset-0 bg-old-money/20 transform rotate-45 group-hover:rotate-90 transition-transform duration-700"></div>
                        <svg class="relative z-10 w-full h-full p-4 text-gold" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M14.828 14.828a4 4 0 01-5.656 0M9 10h.01M15 10h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z"></path></svg>
                    </div>
                    <h3 class="font-display text-xl font-bold mb-3">Zero Maintenance</h3>
                    <p class="font-sans text-sm text-cream/60 leading-relaxed">No staining, sealing, or sanding required. Beauty without burden.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Gallery Grid -->
    <section class="py-32 bg-coal">
        <div class="max-w-7xl mx-auto px-4 md:px-16">
            <div class="grid grid-cols-2 md:grid-cols-4 gap-4 auto-rows-[200px]">
                <div class="row-span-2 relative overflow-hidden group cursor-pointer">
                    <img src="/mnt/kimi/upload/plasticfurniture.jpg" alt="Dining Collection" class="w-full h-full object-cover transition-transform duration-700 group-hover:scale-110">
                    <div class="absolute inset-0 bg-coal/60 opacity-0 group-hover:opacity-100 transition-opacity duration-500 flex items-center justify-center">
                        <span class="font-display text-gold text-lg">Dining</span>
                    </div>
                </div>
                <div class="relative overflow-hidden group cursor-pointer">
                    <img src="/mnt/kimi/upload/Chairs-and-stool-768x576.jpg" alt="Accent Pieces" class="w-full h-full object-cover transition-transform duration-700 group-hover:scale-110">
                    <div class="absolute inset-0 bg-coal/60 opacity-0 group-hover:opacity-100 transition-opacity duration-500 flex items-center justify-center">
                        <span class="font-display text-gold text-lg">Accents</span>
                    </div>
                </div>
                <div class="row-span-2 relative overflow-hidden group cursor-pointer">
                    <img src="/mnt/kimi/upload/IMG-20180329-WA0024.jpg" alt="Grand Dining" class="w-full h-full object-cover transition-transform duration-700 group-hover:scale-110">
                    <div class="absolute inset-0 bg-coal/60 opacity-0 group-hover:opacity-100 transition-opacity duration-500 flex items-center justify-center">
                        <span class="font-display text-gold text-lg">Entertaining</span>
                    </div>
                </div>
                <div class="relative overflow-hidden group cursor-pointer">
                    <img src="/mnt/kimi/upload/2-Frames-fabrics-HomePage-Tab.jpg" alt="Comfort Seating" class="w-full h-full object-cover transition-transform duration-700 group-hover:scale-110">
                    <div class="absolute inset-0 bg-coal/60 opacity-0 group-hover:opacity-100 transition-opacity duration-500 flex items-center justify-center">
                        <span class="font-display text-gold text-lg">Comfort</span>
                    </div>
                </div>
                <div class="relative overflow-hidden group cursor-pointer">
                    <img src="/mnt/kimi/upload/IMG-20171129-WA0005-400x284.jpg" alt="Loungers" class="w-full h-full object-cover transition-transform duration-700 group-hover:scale-110">
                    <div class="absolute inset-0 bg-coal/60 opacity-0 group-hover:opacity-100 transition-opacity duration-500 flex items-center justify-center">
                        <span class="font-display text-gold text-lg">Loungers</span>
                    </div>
                </div>
                <div class="relative overflow-hidden group cursor-pointer">
                    <img src="/mnt/kimi/upload/greenplastics.jpg" alt="Color Options" class="w-full h-full object-cover transition-transform duration-700 group-hover:scale-110">
                    <div class="absolute inset-0 bg-coal/60 opacity-0 group-hover:opacity-100 transition-opacity duration-500 flex items-center justify-center">
                        <span class="font-display text-gold text-lg">Colors</span>
                    </div>
                </div>
                <div class="col-span-2 relative overflow-hidden group cursor-pointer">
                    <img src="/mnt/kimi/upload/Balcony-6-Seater-Picnic-Set-5.jpg" alt="Picnic Sets" class="w-full h-full object-cover transition-transform duration-700 group-hover:scale-110">
                    <div class="absolute inset-0 bg-coal/60 opacity-0 group-hover:opacity-100 transition-opacity duration-500 flex items-center justify-center">
                        <span class="font-display text-gold text-lg">Picnic Sets</span>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section id="contact" class="relative py-32 bg-coal-light overflow-hidden">
        <div class="absolute inset-0 bg-[url('data:image/svg+xml,%3Csvg width=\'60\' height=\'60\' viewBox=\'0 0 60 60\' xmlns=\'http://www.w3.org/2000/svg\'%3E%3Cg fill=\'none\' fill-rule=\'evenodd\'%3E%3Cg fill=\'%23c9a962\' fill-opacity=\'0.03\'%3E%3Cpath d=\'M36 34v-4h-2v4h-4v2h4v4h2v-4h4v-2h-4zm0-30V0h-2v4h-4v2h4v4h2V6h4V4h-4zM6 34v-4H4v4H0v2h4v4h2v-4h4v-2H6zM6 4V0H4v4H0v2h4v4h2V6h4V4H6z\'/%3E%3C/g%3E%3C/g%3E%3C/svg%3E')] opacity-20"></div>
        
        <div class="relative z-10 max-w-4xl mx-auto px-4 text-center">
            <p class="font-serif text-gold text-sm tracking-[0.3em] uppercase mb-6 reveal-text">Begin Your Project</p>
            <h2 class="font-display text-5xl md:text-7xl font-bold mb-8 reveal-text">Commission <span class="text-old-money">Excellence</span></h2>
            <p class="font-sans text-cream/60 text-lg mb-12 max-w-2xl mx-auto reveal-text">
                Ready to transform your outdoor space? Our design consultants are available to discuss custom configurations, color palettes, and bespoke solutions.
            </p>
            
            <div class="flex flex-col md:flex-row justify-center items-center gap-8 mb-16 reveal-text">
                <a href="mailto:remodel026@gmail.com" class="magnetic-btn group relative px-12 py-6 bg-old-money text-cream font-serif text-sm tracking-widest uppercase overflow-hidden depth-shadow hover:bg-old-money-light transition-colors duration-500">
                    <span class="relative z-10">Email Us</span>
                    <div class="absolute inset-0 bg-gold transform translate-y-full group-hover:translate-y-0 transition-transform duration-500"></div>
                    <span class="absolute inset-0 flex items-center justify-center text-coal font-serif text-sm tracking-widest uppercase opacity-0 group-hover:opacity-100 transition-opacity duration-500 delay-100">remodel026@gmail.com</span>
                </a>
                
                <a href="#" class="magnetic-btn px-12 py-6 border border-gold text-gold font-serif text-sm tracking-widest uppercase hover:bg-gold hover:text-coal transition-all duration-500">
                    Request Catalogue
                </a>
            </div>
            
            <div class="pt-16 border-t border-gold/10 reveal-text">
                <p class="font-serif text-gold text-lg mb-2">remodel026@gmail.com</p>
                <p class="font-sans text-cream/40 text-sm">KwaZulu-Natal, South Africa</p>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="bg-coal border-t border-gold/10 py-16 px-4 md:px-16">
        <div class="max-w-7xl mx-auto flex flex-col md:flex-row justify-between items-center">
            <div class="mb-8 md:mb-0">
                <h3 class="font-display text-3xl font-bold text-gold mb-2">REmodel</h3>
                <p class="font-sans text-xs text-cream/40 tracking-widest uppercase">Sustainable Luxury Outdoor Living</p>
            </div>
            
            <div class="flex space-x-8 mb-8 md:mb-0">
                <a href="#" class="font-sans text-sm text-cream/60 hover:text-gold transition-colors">Instagram</a>
                <a href="#" class="font-sans text-sm text-cream/60 hover:text-gold transition-colors">Pinterest</a>
                <a href="#" class="font-sans text-sm text-cream/60 hover:text-gold transition-colors">LinkedIn</a>
            </div>
            
            <p class="font-sans text-xs text-cream/30">&copy; 2024 REmodel. All rights reserved.</p>
        </div>
    </footer>

    <script>
        // Initialize GSAP
        gsap.registerPlugin(ScrollTrigger);

        // Custom Cursor
        const cursor = document.getElementById('cursor');
        let mouseX = 0, mouseY = 0;
        let cursorX = 0, cursorY = 0;

        document.addEventListener('mousemove', (e) => {
            mouseX = e.clientX;
            mouseY = e.clientY;
        });

        function animateCursor() {
            cursorX += (mouseX - cursorX) * 0.1;
            cursorY += (mouseY - cursorY) * 0.1;
            cursor.style.left = cursorX - 10 + 'px';
            cursor.style.top = cursorY - 10 + 'px';
            requestAnimationFrame(animateCursor);
        }
        animateCursor();

        // Hover effects for cursor
        document.querySelectorAll('a, button, .product-card').forEach(el => {
            el.addEventListener('mouseenter', () => cursor.classList.add('hover'));
            el.addEventListener('mouseleave', () => cursor.classList.remove('hover'));
        });

        // Three.js Hero Background
        const canvas = document.getElementById('heroCanvas');
        const scene = new THREE.Scene();
        const camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000);
        const renderer = new THREE.WebGLRenderer({ canvas, alpha: true, antialias: true });
        renderer.setSize(window.innerWidth, window.innerHeight);
        renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));

        // Create floating particles
        const particlesGeometry = new THREE.BufferGeometry();
        const particlesCount = 150;
        const posArray = new Float32Array(particlesCount * 3);
        const scaleArray = new Float32Array(particlesCount);

        for(let i = 0; i < particlesCount * 3; i += 3) {
            posArray[i] = (Math.random() - 0.5) * 10;
            posArray[i+1] = (Math.random() - 0.5) * 10;
            posArray[i+2] = (Math.random() - 0.5) * 10;
            scaleArray[i/3] = Math.random();
        }

        particlesGeometry.setAttribute('position', new THREE.BufferAttribute(posArray, 3));
        particlesGeometry.setAttribute('aScale', new THREE.BufferAttribute(scaleArray, 1));

        const particlesMaterial = new THREE.PointsMaterial({
            size: 0.02,
            color: 0xc9a962,
            transparent: true,
            opacity: 0.6,
            blending: THREE.AdditiveBlending
        });

        const particlesMesh = new THREE.Points(particlesGeometry, particlesMaterial);
        scene.add(particlesMesh);

        // Add geometric shapes
        const geometry1 = new THREE.IcosahedronGeometry(0.5, 0);
        const material1 = new THREE.MeshBasicMaterial({ 
            color: 0x1b4d3e, 
            wireframe: true,
            transparent: true,
            opacity: 0.3
        });
        const shape1 = new THREE.Mesh(geometry1, material1);
        shape1.position.set(2, 1, -2);
        scene.add(shape1);

        const geometry2 = new THREE.OctahedronGeometry(0.3, 0);
        const material2 = new THREE.MeshBasicMaterial({ 
            color: 0xc9a962, 
            wireframe: true,
            transparent: true,
            opacity: 0.4
        });
        const shape2 = new THREE.Mesh(geometry2, material2);
        shape2.position.set(-2, -1, -1);
        scene.add(shape2);

        camera.position.z = 3;

        // Mouse interaction for 3D scene
        let targetX = 0;
        let targetY = 0;

        document.addEventListener('mousemove', (event) => {
            targetX = (event.clientX / window.innerWidth) * 2 - 1;
            targetY = -(event.clientY / window.innerHeight) * 2 + 1;
        });

        function animate3D() {
            requestAnimationFrame(animate3D);

            particlesMesh.rotation.y += 0.001;
            particlesMesh.rotation.x += 0.0005;

            shape1.rotation.x += 0.01;
            shape1.rotation.y += 0.01;
            shape1.position.y = Math.sin(Date.now() * 0.001) * 0.5;

            shape2.rotation.x -= 0.01;
            shape2.rotation.y -= 0.01;
            shape2.position.y = Math.cos(Date.now() * 0.001) * 0.3;

            // Smooth camera follow
            camera.position.x += (targetX * 0.5 - camera.position.x) * 0.05;
            camera.position.y += (targetY * 0.5 - camera.position.y) * 0.05;
            camera.lookAt(scene.position);

            renderer.render(scene, camera);
        }
        animate3D();

        // Resize handler
        window.addEventListener('resize', () => {
            camera.aspect = window.innerWidth / window.innerHeight;
            camera.updateProjectionMatrix();
            renderer.setSize(window.innerWidth, window.innerHeight);
        });

        // Hero Animations
        const heroTl = gsap.timeline({ delay: 0.5 });
        
        heroTl.to('#logo', {
            y: 0,
            duration: 1,
            ease: 'power4.out'
        })
        .to('.char', {
            y: 0,
            opacity: 1,
            duration: 1.2,
            stagger: 0.05,
            ease: 'power4.out'
        }, '-=0.5')
        .to('#heroSubtitle', {
            y: 0,
            duration: 1,
            ease: 'power3.out'
        }, '-=0.8')
        .to('#heroDesc', {
            y: 0,
            duration: 1,
            ease: 'power3.out'
        }, '-=0.6')
        .to('#heroCta', {
            scale: 1,
            duration: 0.8,
            ease: 'back.out(1.7)'
        }, '-=0.4');

        // Scroll Reveal Animations
        gsap.utils.toArray('.reveal-text').forEach(element => {
            gsap.from(element, {
                scrollTrigger: {
                    trigger: element,
                    start: 'top 80%',
                    toggleActions: 'play none none reverse'
                },
                y: 50,
                opacity: 0,
                duration: 1,
                ease: 'power3.out'
            });
        });

        // Product Cards Stagger
        gsap.from('.product-card', {
            scrollTrigger: {
                trigger: '#productGrid',
                start: 'top 70%',
            },
            y: 100,
            opacity: 0,
            duration: 1,
            stagger: 0.2,
            ease: 'power3.out'
        });

        // Parallax Effect
        gsap.utils.toArray('.parallax-layer').forEach(layer => {
            const speed = layer.dataset.speed || 0.5;
            gsap.to(layer, {
                scrollTrigger: {
                    trigger: layer.parentElement,
                    start: 'top bottom',
                    end: 'bottom top',
                    scrub: true
                },
                y: (i, target) => -ScrollTrigger.maxScroll(window) * speed * 0.1,
                ease: 'none'
            });
        });

        // Marquee Animation
        const marquee = document.getElementById('marquee');
        let marqueePos = 0;
        function animateMarquee() {
            marqueePos -= 1;
            if (marqueePos <= -marquee.scrollWidth / 2) {
                marqueePos = 0;
            }
            marquee.style.transform = `translateX(${marqueePos}px)`;
            requestAnimationFrame(animateMarquee);
        }
        animateMarquee();

        // Magnetic Button Effect
        document.querySelectorAll('.magnetic-btn').forEach(btn => {
            btn.addEventListener('mousemove', (e) => {
                const rect = btn.getBoundingClientRect();
                const x = e.clientX - rect.left - rect.width / 2;
                const y = e.clientY - rect.top - rect.height / 2;
                
                gsap.to(btn, {
                    x: x * 0.3,
                    y: y * 0.3,
                    duration: 0.3,
                    ease: 'power2.out'
                });
            });
            
            btn.addEventListener('mouseleave', () => {
                gsap.to(btn, {
                    x: 0,
                    y: 0,
                    duration: 0.3,
                    ease: 'power2.out'
                });
            });
        });

        // 3D Tilt Effect for Cards
        document.querySelectorAll('.tilt-card').forEach(card => {
            card.addEventListener('mousemove', (e) => {
                const rect = card.getBoundingClientRect();
                const x = e.clientX - rect.left;
                const y = e.clientY - rect.top;
                
                const centerX = rect.width / 2;
                const centerY = rect.height / 2;
                
                const rotateX = (y - centerY) / 10;
                const rotateY = (centerX - x) / 10;
                
                card.style.transform = `perspective(1000px) rotateX(${rotateX}deg) rotateY(${rotateY}deg) scale3d(1.05, 1.05, 1.05)`;
            });
            
            card.addEventListener('mouseleave', () => {
                card.style.transform = 'perspective(1000px) rotateX(0) rotateY(0) scale3d(1, 1, 1)';
            });
        });

        // Smooth Scroll
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    gsap.to(window, {
                        duration: 1.5,
                        scrollTo: { y: target, offsetY: 70 },
                        ease: 'power3.inOut'
                    });
                }
            });
        });

        // Scroll Velocity Skew Effect
        let currentSkew = 0;
        let targetSkew = 0;
        
        window.addEventListener('scroll', () => {
            targetSkew = Math.min(Math.max(window.scrollY - (window.lastScrollY || 0), -5), 5) * 0.5;
            window.lastScrollY = window.scrollY;
        }, { passive: true });

        function updateSkew() {
            currentSkew += (targetSkew - currentSkew) * 0.1;
            targetSkew *= 0.9;
            
            document.querySelectorAll('.product-image').forEach(img => {
                img.style.transform = `skewY(${currentSkew}deg)`;
            });
            
            requestAnimationFrame(updateSkew);
        }
        updateSkew();

        // Menu Toggle
        const menuBtn = document.getElementById('menuBtn');
        let menuOpen = false;
        
        menuBtn.addEventListener('click', () => {
            menuOpen = !menuOpen;
            menuBtn.textContent = menuOpen ? 'Close' : 'Menu';
            
            if (menuOpen) {
                gsap.to(menuBtn, {
                    backgroundColor: '#c9a962',
                    color: '#0a0a0a',
                    duration: 0.3
                });
            } else {
                gsap.to(menuBtn, {
                    backgroundColor: 'transparent',
                    color: '#c9a962',
                    duration: 0.3
                });
            }
        });
    </script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/ScrollToPlugin.min.js"></script>
</body>
</html>
