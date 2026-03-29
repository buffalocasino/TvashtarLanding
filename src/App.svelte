<script>
  let scrollToSection = (id) => {
    document.getElementById(id)?.scrollIntoView({ behavior: 'smooth' });
  };
</script>

<main>
  <!-- Navigation -->
  <nav>
    <div class="nav-container">
      <div class="logo">
        <span class="logo-icon">◈</span>
        <span class="logo-text">Tvashtar Gaming</span>
      </div>
      <div class="nav-links">
        <button on:click={() => scrollToSection('studios')}>Studios</button>
        <button on:click={() => scrollToSection('games')}>Games</button>
        <button on:click={() => scrollToSection('pricing')}>Pricing</button>
        <button on:click={() => scrollToSection('contact')} class="nav-cta">Contact</button>
      </div>
    </div>
  </nav>

  <!-- Hero Section -->
  <section id="hero">
    <div class="hero-bg-effects">
      <div class="glow glow-1"></div>
      <div class="glow glow-2"></div>
      <div class="glow glow-3"></div>
    </div>
    <div class="hero-content">
      <div class="hero-badge">Next-Gen Gaming Company</div>
      <h1>
        <span class="gradient-text">Tvashtar</span>
        <br />
        Gaming
      </h1>
      <p class="hero-subtitle">
        Building the future of interactive entertainment. From premium slot games to 
        full-scale gaming experiences — we create worlds worth playing.
      </p>
      <div class="hero-actions">
        <button on:click={() => scrollToSection('studios')} class="btn-primary">
          Explore Our Studios
          <span class="btn-arrow">→</span>
        </button>
        <button on:click={() => scrollToSection('games')} class="btn-secondary">
          View Games
        </button>
      </div>
      <div class="hero-stats">
        <div class="stat">
          <span class="stat-number">5+</span>
          <span class="stat-label">Active Divisions</span>
        </div>
        <div class="stat-divider"></div>
        <div class="stat">
          <span class="stat-number">50+</span>
          <span class="stat-label">Games Released</span>
        </div>
        <div class="stat-divider"></div>
        <div class="stat">
          <span class="stat-number">24/7</span>
          <span class="stat-label">Support</span>
        </div>
      </div>
    </div>
  </section>

  <!-- Studios Section -->
  <section id="studios">
    <div class="section-container">
      <div class="section-header">
        <span class="section-tag">Our Divisions</span>
        <h2>Tvashtar Studios</h2>
        <p>Specialized gaming divisions crafting unique experiences across multiple genres</p>
      </div>
      <div class="studios-grid">
        <div class="studio-card featured">
          <div class="studio-badge">Flagship</div>
          <div class="studio-icon">🎰</div>
          <h3>Slot Studios</h3>
          <p>Premium slot games with stunning visuals, innovative mechanics, and certified fairness. Our flagship division.</p>
          <button on:click={() => scrollToSection('games')} class="studio-link">
            View Games <span>→</span>
          </button>
        </div>
        <div class="studio-card">
          <div class="studio-icon">🎮</div>
          <h3>Arcade Division</h3>
          <p>Classic and modern arcade experiences reimagined for today's players.</p>
          <span class="studio-status">Coming Soon</span>
        </div>
        <div class="studio-card">
          <div class="studio-icon">🏆</div>
          <h3>Tournament Hub</h3>
          <p>Competitive gaming platform with rankings, prizes, and live events.</p>
          <span class="studio-status">Coming Soon</span>
        </div>
        <div class="studio-card">
          <div class="studio-icon">🎲</div>
          <h3>Table Games</h3>
          <p>Virtual table games — poker, blackjack, roulette, and more.</p>
          <span class="studio-status">In Development</span>
        </div>
      </div>
    </div>
  </section>

  <!-- Games Showcase -->
  <section id="games">
    <div class="section-container">
      <div class="section-header">
        <span class="section-tag">Our Portfolio</span>
        <h2>Featured Games</h2>
        <p>Explore our collection of premium slot games designed with cutting-edge technology</p>
      </div>
      <div class="games-grid">
        <div class="game-card">
          <div class="game-image game-1">
            <div class="game-overlay">
              <span class="game-type">Video Slot</span>
            </div>
          </div>
          <div class="game-info">
            <h3>Cosmic Fortune</h3>
            <p>5-Reel adventure through space with massive jackpots</p>
            <div class="game-meta">
              <span>96.5% RTP</span>
              <span>Medium Volatility</span>
            </div>
          </div>
        </div>
        <div class="game-card">
          <div class="game-image game-2">
            <div class="game-overlay">
              <span class="game-type">Classic Slot</span>
            </div>
          </div>
          <div class="game-info">
            <h3>Ancient Treasures</h3>
            <p>Journey through Egypt with wild multipliers</p>
            <div class="game-meta">
              <span>97.2% RTP</span>
              <span>High Volatility</span>
            </div>
          </div>
        </div>
        <div class="game-card">
          <div class="game-image game-3">
            <div class="game-overlay">
              <span class="game-type">Megaways</span>
            </div>
          </div>
          <div class="game-info">
            <h3>Dragon's Vault</h3>
            <p>117,649 ways to win with cascading reels</p>
            <div class="game-meta">
              <span>96.8% RTP</span>
              <span>Very High Volatility</span>
            </div>
          </div>
        </div>
        <div class="game-card">
          <div class="game-image game-4">
            <div class="game-overlay">
              <span class="game-type">Progressive</span>
            </div>
          </div>
          <div class="game-info">
            <h3>Neon Nights</h3>
            <p>Cyberpunk themed with progressive jackpots</p>
            <div class="game-meta">
              <span>95.8% RTP</span>
              <span>Medium Volatility</span>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- Features Section -->
  <section id="features">
    <div class="section-container">
      <div class="section-header">
        <span class="section-tag">Why Choose Us</span>
        <h2>Premium Features</h2>
        <p>Built with industry-leading technology and design standards</p>
      </div>
      <div class="features-grid">
        <div class="feature-card">
          <div class="feature-icon">⚡</div>
          <h3>Lightning Fast</h3>
          <p>Optimized for performance with instant load times and smooth 60fps animations</p>
        </div>
        <div class="feature-card">
          <div class="feature-icon">🎨</div>
          <h3>Custom Designs</h3>
          <p>Unique artwork and themes tailored to your brand and vision</p>
        </div>
        <div class="feature-card">
          <div class="feature-icon">📱</div>
          <h3>Mobile Ready</h3>
          <p>Fully responsive design that works flawlessly on all devices</p>
        </div>
        <div class="feature-card">
          <div class="feature-icon">🔒</div>
          <h3>Secure & Fair</h3>
          <p>Certified RNG and secure payment integrations</p>
        </div>
        <div class="feature-card">
          <div class="feature-icon">📊</div>
          <h3>Analytics</h3>
          <p>Comprehensive dashboard with real-time player insights</p>
        </div>
        <div class="feature-card">
          <div class="feature-icon">🌐</div>
          <h3>Multi-Platform</h3>
          <p>Deploy across web, iOS, Android, and gaming platforms</p>
        </div>
      </div>
    </div>
  </section>

  <!-- Pricing Section -->
  <section id="pricing">
    <div class="section-container">
      <div class="section-header">
        <span class="section-tag">Pricing</span>
        <h2>Get Your Studio</h2>
        <p>Choose the package that fits your gaming ambitions</p>
      </div>
      <div class="pricing-grid">
        <div class="pricing-card">
          <div class="pricing-header">
            <h3>Starter</h3>
            <div class="price">
              <span class="currency">$</span>
              <span class="amount">2,999</span>
            </div>
            <p>Perfect for indie operators</p>
          </div>
          <ul class="pricing-features">
            <li><span class="check">✓</span> 1 Custom Slot Game</li>
            <li><span class="check">✓</span> Standard Theme Design</li>
            <li><span class="check">✓</span> Web Deployment</li>
            <li><span class="check">✓</span> 6 Months Support</li>
            <li><span class="check">✓</span> Basic Analytics</li>
          </ul>
          <button class="pricing-btn">Select Plan</button>
        </div>
        <div class="pricing-card featured">
          <div class="popular-badge">Most Popular</div>
          <div class="pricing-header">
            <h3>Professional</h3>
            <div class="price">
              <span class="currency">$</span>
              <span class="amount">7,499</span>
            </div>
            <p>For growing platforms</p>
          </div>
          <ul class="pricing-features">
            <li><span class="check">✓</span> 3 Custom Slot Games</li>
            <li><span class="check">✓</span> Premium Theme Design</li>
            <li><span class="check">✓</span> Web + Mobile Deployment</li>
            <li><span class="check">✓</span> 12 Months Support</li>
            <li><span class="check">✓</span> Advanced Analytics</li>
            <li><span class="check">✓</span> Custom Bonuses System</li>
          </ul>
          <button class="pricing-btn primary">Select Plan</button>
        </div>
        <div class="pricing-card">
          <div class="pricing-header">
            <h3>Enterprise</h3>
            <div class="price">
              <span class="currency">$</span>
              <span class="amount">19,999</span>
            </div>
            <p>Full studio solution</p>
          </div>
          <ul class="pricing-features">
            <li><span class="check">✓</span> 10 Custom Slot Games</li>
            <li><span class="check">✓</span> Bespoke Art Direction</li>
            <li><span class="check">✓</span> All Platforms</li>
            <li><span class="check">✓</span> Lifetime Support</li>
            <li><span class="check">✓</span> Enterprise Analytics</li>
            <li><span class="check">✓</span> White Label Solution</li>
            <li><span class="check">✓</span> Dedicated Account Manager</li>
          </ul>
          <button class="pricing-btn">Contact Us</button>
        </div>
      </div>
    </div>
  </section>

  <!-- Contact Section -->
  <section id="contact">
    <div class="section-container">
      <div class="contact-content">
        <div class="contact-info">
          <span class="section-tag">Get In Touch</span>
          <h2>Ready to Launch?</h2>
          <p>Let's discuss how Tvashtar Slot Studios can transform your gaming platform. Our team is ready to bring your vision to life.</p>
          <div class="contact-details">
            <div class="contact-item">
              <span class="contact-icon">✉</span>
              <span>hello@tvashtarstudios.com</span>
            </div>
            <div class="contact-item">
              <span class="contact-icon">◆</span>
              <span>Discord: TvashtarStudios</span>
            </div>
          </div>
        </div>
        <div class="contact-form">
          <div class="form-group">
            <input type="text" placeholder="Your Name" />
          </div>
          <div class="form-group">
            <input type="email" placeholder="Your Email" />
          </div>
          <div class="form-group">
            <textarea placeholder="Tell us about your project" rows="4"></textarea>
          </div>
          <button class="btn-primary full-width">
            Send Message
            <span class="btn-arrow">→</span>
          </button>
        </div>
      </div>
    </div>
  </section>

  <!-- Footer -->
  <footer>
    <div class="footer-container">
      <div class="footer-top">
        <div class="footer-brand">
          <div class="logo">
            <span class="logo-icon">◈</span>
            <span class="logo-text">Tvashtar Gaming</span>
          </div>
          <p>Building the future of interactive entertainment.</p>
        </div>
        <div class="footer-links">
          <div class="footer-column">
            <h4>Studios</h4>
            <button on:click={() => scrollToSection('studios')}>All Studios</button>
            <button on:click={() => scrollToSection('games')}>Slot Games</button>
            <a href="#arcade">Arcade</a>
          </div>
          <div class="footer-column">
            <h4>Company</h4>
            <a href="#about">About</a>
            <a href="#careers">Careers</a>
            <a href="#press">Press</a>
          </div>
          <div class="footer-column">
            <h4>Legal</h4>
            <a href="#privacy">Privacy</a>
            <a href="#terms">Terms</a>
            <a href="#licensing">Licensing</a>
          </div>
        </div>
      </div>
      <div class="footer-bottom">
        <p>© 2026 Tvashtar Gaming. All rights reserved.</p>
        <div class="social-links">
          <a href="#twitter" aria-label="Twitter">𝕏</a>
          <a href="#discord" aria-label="Discord">◈</a>
          <a href="#github" aria-label="GitHub">⌘</a>
        </div>
      </div>
    </div>
  </footer>
</main>

<style>
  :global(*) {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
  }

  :global(body) {
    font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
    background: #0a0a0f;
    color: #ffffff;
    line-height: 1.6;
    overflow-x: hidden;
  }

  :global(html) {
    scroll-behavior: smooth;
  }

  main {
    min-height: 100vh;
  }

  /* Navigation */
  nav {
    position: fixed;
    top: 0;
    left: 0;
    right: 0;
    z-index: 100;
    background: rgba(10, 10, 15, 0.8);
    backdrop-filter: blur(20px);
    border-bottom: 1px solid rgba(255, 255, 255, 0.05);
  }

  .nav-container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 1rem 2rem;
    display: flex;
    justify-content: space-between;
    align-items: center;
  }

  .logo {
    display: flex;
    align-items: center;
    gap: 0.5rem;
  }

  .logo-icon {
    font-size: 1.5rem;
    color: #8b5cf6;
  }

  .logo-text {
    font-size: 1.25rem;
    font-weight: 700;
    letter-spacing: -0.02em;
  }

  .nav-links {
    display: flex;
    align-items: center;
    gap: 0.5rem;
  }

  .nav-links button {
    background: none;
    border: none;
    color: #a1a1aa;
    font-size: 0.875rem;
    padding: 0.5rem 1rem;
    cursor: pointer;
    transition: color 0.2s;
    font-family: inherit;
  }

  .nav-links button:hover {
    color: #ffffff;
  }

  .nav-cta {
    background: #8b5cf6 !important;
    color: #ffffff !important;
    border-radius: 8px;
    font-weight: 500;
  }

  .nav-cta:hover {
    background: #7c3aed !important;
  }

  /* Hero Section */
  #hero {
    min-height: 100vh;
    display: flex;
    align-items: center;
    justify-content: center;
    position: relative;
    padding: 8rem 2rem 4rem;
  }

  .hero-bg-effects {
    position: absolute;
    inset: 0;
    overflow: hidden;
    pointer-events: none;
  }

  .glow {
    position: absolute;
    border-radius: 50%;
    filter: blur(100px);
    opacity: 0.3;
  }

  .glow-1 {
    width: 600px;
    height: 600px;
    background: #8b5cf6;
    top: -200px;
    left: -100px;
  }

  .glow-2 {
    width: 400px;
    height: 400px;
    background: #06b6d4;
    bottom: -100px;
    right: -50px;
  }

  .glow-3 {
    width: 300px;
    height: 300px;
    background: #ec4899;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
  }

  .hero-content {
    max-width: 800px;
    text-align: center;
    position: relative;
    z-index: 1;
  }

  .hero-badge {
    display: inline-block;
    padding: 0.5rem 1rem;
    background: rgba(139, 92, 246, 0.1);
    border: 1px solid rgba(139, 92, 246, 0.3);
    border-radius: 100px;
    font-size: 0.875rem;
    color: #a78bfa;
    margin-bottom: 2rem;
  }

  h1 {
    font-size: clamp(3rem, 8vw, 5rem);
    font-weight: 800;
    line-height: 1.1;
    letter-spacing: -0.03em;
    margin-bottom: 1.5rem;
  }

  .gradient-text {
    background: linear-gradient(135deg, #8b5cf6 0%, #06b6d4 50%, #ec4899 100%);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
  }

  .hero-subtitle {
    font-size: 1.125rem;
    color: #a1a1aa;
    max-width: 600px;
    margin: 0 auto 2.5rem;
  }

  .hero-actions {
    display: flex;
    gap: 1rem;
    justify-content: center;
    margin-bottom: 4rem;
  }

  .btn-primary {
    background: linear-gradient(135deg, #8b5cf6, #7c3aed);
    color: #ffffff;
    border: none;
    padding: 1rem 2rem;
    font-size: 1rem;
    font-weight: 600;
    border-radius: 12px;
    cursor: pointer;
    display: flex;
    align-items: center;
    gap: 0.5rem;
    transition: transform 0.2s, box-shadow 0.2s;
    font-family: inherit;
  }

  .btn-primary:hover {
    transform: translateY(-2px);
    box-shadow: 0 10px 40px rgba(139, 92, 246, 0.4);
  }

  .btn-arrow {
    transition: transform 0.2s;
  }

  .btn-primary:hover .btn-arrow {
    transform: translateX(4px);
  }

  .btn-secondary {
    background: rgba(255, 255, 255, 0.05);
    color: #ffffff;
    border: 1px solid rgba(255, 255, 255, 0.1);
    padding: 1rem 2rem;
    font-size: 1rem;
    font-weight: 500;
    border-radius: 12px;
    cursor: pointer;
    transition: background 0.2s;
    font-family: inherit;
  }

  .btn-secondary:hover {
    background: rgba(255, 255, 255, 0.1);
  }

  .hero-stats {
    display: flex;
    justify-content: center;
    align-items: center;
    gap: 2rem;
  }

  .stat {
    display: flex;
    flex-direction: column;
    align-items: center;
  }

  .stat-number {
    font-size: 1.75rem;
    font-weight: 700;
    color: #ffffff;
  }

  .stat-label {
    font-size: 0.875rem;
    color: #71717a;
  }

  .stat-divider {
    width: 1px;
    height: 40px;
    background: rgba(255, 255, 255, 0.1);
  }

  /* Sections */
  section {
    padding: 6rem 2rem;
  }

  .section-container {
    max-width: 1200px;
    margin: 0 auto;
  }

  .section-header {
    text-align: center;
    margin-bottom: 4rem;
  }

  .section-tag {
    display: inline-block;
    padding: 0.375rem 0.75rem;
    background: rgba(139, 92, 246, 0.1);
    border-radius: 100px;
    font-size: 0.75rem;
    font-weight: 600;
    color: #a78bfa;
    text-transform: uppercase;
    letter-spacing: 0.05em;
    margin-bottom: 1rem;
  }

  .section-header h2 {
    font-size: clamp(2rem, 4vw, 3rem);
    font-weight: 700;
    margin-bottom: 1rem;
    letter-spacing: -0.02em;
  }

  .section-header p {
    color: #71717a;
    font-size: 1.125rem;
    max-width: 600px;
    margin: 0 auto;
  }

  /* Studios */
  .studios-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
    gap: 1.5rem;
  }

  .studio-card {
    background: rgba(255, 255, 255, 0.03);
    border: 1px solid rgba(255, 255, 255, 0.05);
    border-radius: 20px;
    padding: 2rem;
    position: relative;
    transition: transform 0.3s, border-color 0.3s;
  }

  .studio-card:hover {
    transform: translateY(-4px);
    border-color: rgba(139, 92, 246, 0.3);
  }

  .studio-card.featured {
    background: linear-gradient(135deg, rgba(139, 92, 246, 0.1), rgba(6, 182, 212, 0.05));
    border-color: rgba(139, 92, 246, 0.3);
    grid-column: span 1;
  }

  .studio-badge {
    position: absolute;
    top: 1rem;
    right: 1rem;
    background: linear-gradient(135deg, #8b5cf6, #7c3aed);
    color: #ffffff;
    padding: 0.25rem 0.75rem;
    border-radius: 100px;
    font-size: 0.6875rem;
    font-weight: 600;
    text-transform: uppercase;
    letter-spacing: 0.05em;
  }

  .studio-icon {
    font-size: 2.5rem;
    margin-bottom: 1rem;
  }

  .studio-card h3 {
    font-size: 1.25rem;
    font-weight: 600;
    margin-bottom: 0.75rem;
  }

  .studio-card p {
    color: #71717a;
    font-size: 0.875rem;
    line-height: 1.7;
    margin-bottom: 1.25rem;
  }

  .studio-link {
    display: inline-flex;
    align-items: center;
    gap: 0.5rem;
    background: none;
    border: none;
    color: #a78bfa;
    font-size: 0.875rem;
    font-weight: 500;
    cursor: pointer;
    padding: 0;
    font-family: inherit;
    transition: color 0.2s;
  }

  .studio-link:hover {
    color: #c4b5fd;
  }

  .studio-link span {
    transition: transform 0.2s;
  }

  .studio-link:hover span {
    transform: translateX(4px);
  }

  .studio-status {
    display: inline-block;
    padding: 0.375rem 0.75rem;
    background: rgba(255, 255, 255, 0.05);
    border-radius: 100px;
    font-size: 0.75rem;
    color: #71717a;
  }

  /* Games Grid */
  .games-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
    gap: 1.5rem;
  }

  .game-card {
    background: rgba(255, 255, 255, 0.03);
    border: 1px solid rgba(255, 255, 255, 0.05);
    border-radius: 16px;
    overflow: hidden;
    transition: transform 0.3s, border-color 0.3s;
  }

  .game-card:hover {
    transform: translateY(-4px);
    border-color: rgba(139, 92, 246, 0.3);
  }

  .game-image {
    height: 180px;
    position: relative;
  }

  .game-1 { background: linear-gradient(135deg, #1e1b4b, #312e81); }
  .game-2 { background: linear-gradient(135deg, #422006, #713f12); }
  .game-3 { background: linear-gradient(135deg, #0c4a6e, #164e63); }
  .game-4 { background: linear-gradient(135deg, #4a1d96, #7e22ce); }

  .game-overlay {
    position: absolute;
    top: 1rem;
    left: 1rem;
  }

  .game-type {
    background: rgba(0, 0, 0, 0.5);
    backdrop-filter: blur(10px);
    padding: 0.25rem 0.75rem;
    border-radius: 100px;
    font-size: 0.75rem;
    font-weight: 500;
  }

  .game-info {
    padding: 1.25rem;
  }

  .game-info h3 {
    font-size: 1.125rem;
    font-weight: 600;
    margin-bottom: 0.5rem;
  }

  .game-info p {
    color: #71717a;
    font-size: 0.875rem;
    margin-bottom: 1rem;
  }

  .game-meta {
    display: flex;
    gap: 1rem;
    font-size: 0.75rem;
    color: #a1a1aa;
  }

  /* Features */
  #features {
    background: rgba(255, 255, 255, 0.02);
  }

  .features-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: 1.5rem;
  }

  .feature-card {
    background: rgba(255, 255, 255, 0.03);
    border: 1px solid rgba(255, 255, 255, 0.05);
    border-radius: 16px;
    padding: 2rem;
    transition: border-color 0.3s;
  }

  .feature-card:hover {
    border-color: rgba(139, 92, 246, 0.3);
  }

  .feature-icon {
    font-size: 2rem;
    margin-bottom: 1rem;
  }

  .feature-card h3 {
    font-size: 1.125rem;
    font-weight: 600;
    margin-bottom: 0.75rem;
  }

  .feature-card p {
    color: #71717a;
    font-size: 0.875rem;
    line-height: 1.7;
  }

  /* Pricing */
  .pricing-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: 1.5rem;
    align-items: start;
  }

  .pricing-card {
    background: rgba(255, 255, 255, 0.03);
    border: 1px solid rgba(255, 255, 255, 0.05);
    border-radius: 20px;
    padding: 2rem;
    position: relative;
  }

  .pricing-card.featured {
    background: rgba(139, 92, 246, 0.1);
    border-color: rgba(139, 92, 246, 0.3);
    transform: scale(1.02);
  }

  .popular-badge {
    position: absolute;
    top: -12px;
    left: 50%;
    transform: translateX(-50%);
    background: linear-gradient(135deg, #8b5cf6, #7c3aed);
    color: #ffffff;
    padding: 0.375rem 1rem;
    border-radius: 100px;
    font-size: 0.75rem;
    font-weight: 600;
  }

  .pricing-header {
    text-align: center;
    padding-bottom: 1.5rem;
    border-bottom: 1px solid rgba(255, 255, 255, 0.05);
    margin-bottom: 1.5rem;
  }

  .pricing-header h3 {
    font-size: 1.25rem;
    font-weight: 600;
    margin-bottom: 1rem;
  }

  .price {
    display: flex;
    justify-content: center;
    align-items: baseline;
    gap: 0.25rem;
    margin-bottom: 0.5rem;
  }

  .currency {
    font-size: 1.25rem;
    color: #71717a;
  }

  .amount {
    font-size: 3rem;
    font-weight: 800;
    letter-spacing: -0.03em;
  }

  .pricing-header p {
    color: #71717a;
    font-size: 0.875rem;
  }

  .pricing-features {
    list-style: none;
    margin-bottom: 2rem;
  }

  .pricing-features li {
    display: flex;
    align-items: center;
    gap: 0.75rem;
    padding: 0.625rem 0;
    font-size: 0.875rem;
    color: #d4d4d8;
  }

  .check {
    color: #22c55e;
    font-weight: 600;
  }

  .pricing-btn {
    width: 100%;
    padding: 0.875rem;
    background: rgba(255, 255, 255, 0.05);
    border: 1px solid rgba(255, 255, 255, 0.1);
    color: #ffffff;
    border-radius: 12px;
    font-size: 0.875rem;
    font-weight: 600;
    cursor: pointer;
    transition: background 0.2s;
    font-family: inherit;
  }

  .pricing-btn:hover {
    background: rgba(255, 255, 255, 0.1);
  }

  .pricing-btn.primary {
    background: linear-gradient(135deg, #8b5cf6, #7c3aed);
    border: none;
  }

  .pricing-btn.primary:hover {
    box-shadow: 0 10px 40px rgba(139, 92, 246, 0.4);
  }

  /* Contact */
  #contact {
    background: rgba(255, 255, 255, 0.02);
  }

  .contact-content {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 4rem;
    align-items: center;
  }

  .contact-info h2 {
    font-size: 2.5rem;
    font-weight: 700;
    margin-bottom: 1rem;
    letter-spacing: -0.02em;
  }

  .contact-info p {
    color: #a1a1aa;
    margin-bottom: 2rem;
  }

  .contact-details {
    display: flex;
    flex-direction: column;
    gap: 1rem;
  }

  .contact-item {
    display: flex;
    align-items: center;
    gap: 0.75rem;
    color: #d4d4d8;
  }

  .contact-icon {
    color: #8b5cf6;
  }

  .contact-form {
    background: rgba(255, 255, 255, 0.03);
    border: 1px solid rgba(255, 255, 255, 0.05);
    border-radius: 20px;
    padding: 2rem;
  }

  .form-group {
    margin-bottom: 1rem;
  }

  .form-group input,
  .form-group textarea {
    width: 100%;
    padding: 0.875rem 1rem;
    background: rgba(255, 255, 255, 0.05);
    border: 1px solid rgba(255, 255, 255, 0.1);
    border-radius: 10px;
    color: #ffffff;
    font-size: 0.875rem;
    font-family: inherit;
    transition: border-color 0.2s;
  }

  .form-group input::placeholder,
  .form-group textarea::placeholder {
    color: #71717a;
  }

  .form-group input:focus,
  .form-group textarea:focus {
    outline: none;
    border-color: rgba(139, 92, 246, 0.5);
  }

  .form-group textarea {
    resize: vertical;
  }

  .full-width {
    width: 100%;
    justify-content: center;
  }

  /* Footer */
  footer {
    border-top: 1px solid rgba(255, 255, 255, 0.05);
    padding: 4rem 2rem 2rem;
  }

  .footer-container {
    max-width: 1200px;
    margin: 0 auto;
  }

  .footer-top {
    display: flex;
    justify-content: space-between;
    gap: 4rem;
    margin-bottom: 4rem;
  }

  .footer-brand p {
    color: #71717a;
    font-size: 0.875rem;
    margin-top: 1rem;
    max-width: 250px;
  }

  .footer-links {
    display: flex;
    gap: 4rem;
  }

  .footer-column {
    display: flex;
    flex-direction: column;
    gap: 0.75rem;
  }

  .footer-column h4 {
    font-size: 0.875rem;
    font-weight: 600;
    margin-bottom: 0.5rem;
  }

  .footer-column a,
  .footer-column button {
    color: #71717a;
    font-size: 0.875rem;
    text-decoration: none;
    background: none;
    border: none;
    cursor: pointer;
    text-align: left;
    padding: 0;
    font-family: inherit;
    transition: color 0.2s;
  }

  .footer-column a:hover,
  .footer-column button:hover {
    color: #ffffff;
  }

  .footer-bottom {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding-top: 2rem;
    border-top: 1px solid rgba(255, 255, 255, 0.05);
  }

  .footer-bottom p {
    color: #52525b;
    font-size: 0.875rem;
  }

  .social-links {
    display: flex;
    gap: 1rem;
  }

  .social-links a {
    width: 40px;
    height: 40px;
    display: flex;
    align-items: center;
    justify-content: center;
    background: rgba(255, 255, 255, 0.05);
    border-radius: 10px;
    color: #a1a1aa;
    text-decoration: none;
    transition: background 0.2s, color 0.2s;
  }

  .social-links a:hover {
    background: rgba(139, 92, 246, 0.2);
    color: #8b5cf6;
  }

  /* Responsive */
  @media (max-width: 768px) {
    .nav-links {
      display: none;
    }

    .hero-actions {
      flex-direction: column;
    }

    .hero-stats {
      flex-direction: column;
      gap: 1rem;
    }

    .stat-divider {
      width: 40px;
      height: 1px;
    }

    .contact-content {
      grid-template-columns: 1fr;
      gap: 2rem;
    }

    .footer-top {
      flex-direction: column;
      gap: 2rem;
    }

    .footer-links {
      flex-wrap: wrap;
      gap: 2rem;
    }

    .footer-bottom {
      flex-direction: column;
      gap: 1rem;
      text-align: center;
    }

    .pricing-card.featured {
      transform: none;
    }
  }
</style>
