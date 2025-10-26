<script setup>

</script>
<template>
    <section class="hero">
  <div class="container hero-inner">
    <div class="hero-text">
      <h1>TicketPulse: Your All-in-One Ticket Solution</h1>

      <p>
        Streamline your support with our powerful and 
        intuitive ticket management system. Create, track, and            resolve issues with ease.
      </p>

      <div class="cta-buttons">
        <a href="/login" class="btn primary">Login</a>
        <a href="/signup" class="btn secondary">Get Started</a>
      </div>

    </div>

    <div class="hero-visual">
      <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1440 320" className="absolute bottom-0 left-0 w-full h-90">
        <path fill="#0099ff" fill-opacity="1.2" d="M0,192L17.1,176C34.3,160,69,128,103,133.3C137.1,139,171,181,206,176C240,
            171,274,117,309,128C342.9,139,377,213,411,224C445.7,235,480,181,514,186.7C548.6,192,583,256,617,272C651.4,288,686,256,
            720,245.3C754.3,235,789,245,823,261.3C857.1,277,891,299,926,288C960,277,994,235,1029,208C1062.9,181,1097,171,1131,
            176C1165.7,181,1200,203,1234,181.3C1268.6,160,1303,96,1337,101.3C1371.4,107,1406,181,1423,218.7L1440,256L1440,0L1422.9,
            0C1405.7,0,1371,0,1337,0C1302.9,0,1269,0,1234,0C1200,0,1166,0,1131,0C1097.1,0,1063,0,1029,0C994.3,0,960,0,926,0C891.4,0,
            857,0,823,0C788.6,0,754,0,720,0C685.7,0,651,0,617,0C582.9,0,549,0,514,0C480,0,446,0,411,0C377.1,0,343,0,309,0C274.3,0,240,
            0,206,0C171.4,0,137,0,103,0C68.6,0,34,0,17,0L0,0Z">
        </path>
      </svg>
    </div>
  </div>
</section>

<section class="features">
  <div class="container features-grid">
    <div class="feature-card">
      <h3>Full CRUD Functionality</h3>
      <p>Easily create, read, update, and delete tickets with our intuitive interface.</p>
    </div>
    <div class="feature-card">
      <h3>Insightful Dashboard</h3>
      <p>Get a high-level overview of your support metrics with our summary dashboard.</p>
    </div>
    <div class="feature-card">
      <h3>Secure Authentication</h3>
      <p>Protect your data with our secure login and signup system, with protected routes.</p>
    </div>
     <div class="feature-card">
      <h3>Real-time Validation</h3>
      <p>Ensure data integrity with instant form validation and clear feedback messages.</p>
    </div>
  </div>
</section>
</template>
<style scoped>
/* ===== HERO SECTION ===== */
.container {
  max-width: 1440px;
  margin: 0 auto;
  padding: 1rem 2rem;
}

.hero {
  position: relative;
  overflow: hidden;
  background: linear-gradient(135deg, #2563eb 0%, #1e3a8a 100%);
  color: white;
  padding: 6rem 0 4rem;
}

.hero-inner {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 2rem;
  position: relative;
  z-index: 1;
}

.hero-text {
  flex: 1 1 500px;
  max-width: 800px;
}

.hero-text h1 {
  font-size: 2.5rem;
  margin-bottom: 1rem;
  line-height: 1.2;
}

.hero-text p {
  font-size: 1.125rem;
  margin-bottom: 2rem;
  color: #e0e7ff;
  max-width: 480px;
}

.cta-buttons {
  display: flex;
  gap: 1rem;
}

.btn {
  display: inline-block;
  padding: 0.8rem 1.5rem;
  border-radius: 8px;
  text-decoration: none;
  font-weight: 600;
  transition: all 0.3s ease;
}

.btn.primary {
  background-color: white;
  color: #1e3a8a;
}

.btn.primary:hover {
  background-color: #e0e7ff;
}

.btn.secondary {
  background-color: transparent;
  border: 2px solid white;
  color: white;
}

.btn.secondary:hover {
  background-color: rgba(255, 255, 255, 0.2);
}

/* ===== Wave and Circle ===== */
.hero-visual {
  display: flex;
  flex-direction: column;
  justify-content: center; 
  align-items: center;     
  text-align: center;
  position: absolute;
  bottom: 120px;
  left: 0;
  width: 100%;
  z-index: -1; 

  /* background SVG */
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 1440 320'%3E%3Cpath fill='%230099ff' fill-opacity='1' d='M0,192L17.1,176C34.3,160,69,128,103,133.3C137.1,139,171,181,206,176C240,171,274,117,309,128C342.9,139,377,213,411,224C445.7,235,480,181,514,186.7C548.6,192,583,256,617,272C651.4,288,686,256,720,245.3C754.3,235,789,245,823,261.3C857.1,277,891,299,926,288C960,277,994,235,1029,208C1062.9,181,1097,171,1131,176C1165.7,181,1200,203,1234,181.3C1268.6,160,1303,96,1337,101.3C1371.4,107,1406,181,1423,218.7L1440,256L1440,0L0,0Z'%3E%3C/path%3E%3C/svg%3E");
  background-repeat: no-repeat;
  background-size: cover;
  background-position: bottom;
}

/* ===== FEATURES SECTION ===== */
.features {
  background-color: #E4F7FB;
  padding: 5rem 0;
}

.features-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 2rem;
}

.feature-card {
  background-color: #fff;
  border-radius: 16px;
  box-shadow: 0 8px 20px rgba(0, 0, 0, 0.05);
  padding: 2rem;
  transition: transform 0.3s ease;
}

.feature-card:hover {
  transform: translateY(-5px);
}

.feature-card h3 {
  margin-bottom: 0.75rem;
}

.feature-card p {
  color: #4b5563;
  font-size: 1rem;
  line-height: 1.6;
}

/* ===== Responsive Hero ===== */
@media (max-width: 768px) {
  .hero-inner {
    flex-direction: column;
    text-align: center;
  }

  .hero-text h1 {
    font-size: 2rem;
  }

  .hero-text p {
    margin: 0 auto 1.5rem;
  }

  .cta-buttons {
    justify-content: center;
  }

  .circle-decor {
    top: -40px;
    right: 50%;
    transform: translateX(50%);
  }
}
</style>