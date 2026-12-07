# clarksdesign.shop
wood working

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Clark's Design | Custom Woodworking & Cabinets</title>

<style>
:root {
  --green: #254b38;
  --pine: #183528;
  --light-green: #dce6d9;
  --cream: #f5f1e7;
  --wood: #a77b50;
  --text: #253329;
  --card: #ffffff;
}

[data-theme="dark"] {
  --green: #789b7c;
  --pine: #101d16;
  --light-green: #293e30;
  --cream: #17251c;
  --wood: #c39a6b;
  --text: #f2eee3;
  --card: #223329;
}

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  scroll-behavior: smooth;
}

body {
  font-family: Georgia, serif;
  background: var(--cream);
  color: var(--text);
  transition: 0.3s;
  line-height: 1.6;
}

header {
  background: var(--pine);
  color: #f5f1e7;
  padding: 22px 8%;
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 15px;
}

.logo h1 {
  font-size: 25px;
  letter-spacing: 2px;
}

.logo p {
  font-size: 11px;
  letter-spacing: 3px;
  color: #c4d0bd;
  text-transform: uppercase;
}

nav {
  display: flex;
  align-items: center;
  gap: 23px;
  flex-wrap: wrap;
}

nav a {
  color: #f5f1e7;
  text-decoration: none;
  font-size: 15px;
}

nav a:hover {
  color: #b5c9a9;
}

.theme-button {
  background: var(--wood);
  color: white;
  border: none;
  padding: 9px 15px;
  border-radius: 5px;
  cursor: pointer;
}

.hero {
  min-height: 570px;
  background:
  linear-gradient(rgba(15,35,24,.72),
  rgba(15,35,24,.75)),
  url("https://images.unsplash.com/photo-1600566753086-00f18fb6b3ea")
  center/cover;
  display: flex;
  align-items: center;
  justify-content: center;
  text-align: center;
  color: white;
  padding: 50px 20px;
}

.hero-content {
  max-width: 800px;
}

.hero h2 {
  font-size: clamp(38px, 6vw, 65px);
  line-height: 1.15;
  margin-bottom: 20px;
}

.hero p {
  font-size: 19px;
  margin-bottom: 30px;
}

.button {
  display: inline-block;
  background: var(--wood);
  color: white;
  padding: 13px 27px;
  text-decoration: none;
  border-radius: 4px;
  margin: 5px;
  transition: .3s;
}

.button:hover {
  background: var(--green);
  transform: translateY(-3px);
}

section {
  padding: 80px 8%;
}

.section-heading {
  text-align: center;
  margin-bottom: 45px;
}

.section-heading h2 {
  font-size: 36px;
  color: var(--green);
  margin-bottom: 10px;
}

.section-heading p {
  max-width: 650px;
  margin: auto;
}

.about {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 45px;
  align-items: center;
}

.about img {
  width: 100%;
  height: 400px;
  object-fit: cover;
  border-radius: 7px;
}

.about h2 {
  font-size: 35px;
  color: var(--green);
  margin-bottom: 20px;
}

.services {
  background: var(--light-green);
}

.service-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 22px;
}

.service-card {
  background: var(--card);
  padding: 35px 25px;
  border-radius: 7px;
  text-align: center;
  border-bottom: 4px solid var(--wood);
}

.service-card h3 {
  color: var(--green);
  margin-bottom: 12px;
  font-size: 22px;
}

.service-icon {
  font-size: 35px;
  margin-bottom: 15px;
}

/* PORTFOLIO */

.portfolio-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 20px;
}

.portfolio-item {
  position: relative;
  overflow: hidden;
  border-radius: 7px;
  background: var(--pine);
  min-height: 260px;
}

.portfolio-item img {
  width: 100%;
  height: 280px;
  object-fit: cover;
  display: block;
  transition: .4s;
}

.portfolio-item:hover img {
  transform: scale(1.06);
}

.portfolio-caption {
  position: absolute;
  bottom: 0;
  width: 100%;
  padding: 25px 15px 15px;
  color: white;
  background: linear-gradient(transparent, rgba(0,0,0,.85));
}

.portfolio-caption h3 {
  font-size: 20px;
}

/* CONTACT */

.contact {
  background: var(--pine);
  color: #f5f1e7;
  text-align: center;
}

.contact h2 {
  font-size: 38px;
  margin-bottom: 15px;
}

.contact p {
  margin: 10px 0;
}

.contact a {
  color: #d2b58d;
  text-decoration: none;
}

.contact .button {
  color: white;
}

footer {
  background: #101d16;
  color: #c9d2c5;
  text-align: center;
  padding: 25px;
  font-size: 14px;
}

@media(max-width: 850px) {
  .about {
    grid-template-columns: 1fr;
  }

  .service-grid,
  .portfolio-grid {
    grid-template-columns: repeat(2, 1fr);
  }

  header {
    justify-content: center;
  }

  nav {
    justify-content: center;
  }
}

@media(max-width: 550px) {
  .service-grid,
  .portfolio-grid {
    grid-template-columns: 1fr;
  }

  section {
    padding: 55px 6%;
  }

  nav {
    gap: 13px;
  }
}
</style>
</head>

<body>

<header>
  <div class="logo">
    <h1>CLARK'S DESIGN</h1>
    <p>Woodworking & Cabinet Making</p>
  </div>

  <nav>
    <a href="#home">Home</a>
    <a href="#about">About</a>
    <a href="#services">Services</a>
    <a href="#portfolio">Portfolio</a>
    <a href="#contact">Contact</a>

    <button class="theme-button" onclick="toggleTheme()">
      ☀ / ☾
    </button>
  </nav>
</header>

<!-- HERO -->

<section class="hero" id="home">
  <div class="hero-content">
    <h2>Craftsmanship Built to Last.</h2>

    <p>
      Custom Cabinets. Quality Woodworking.
      Timeless Design.
    </p>

    <a href="#portfolio" class="button">
      Explore Our Work
    </a>

    <a href="#contact" class="button">
      Get In Touch
    </a>
  </div>
</section>

<!-- ABOUT -->

<section id="about">
  <div class="about">

    <img
      src="https://images.unsplash.com/photo-1600607687939-ce8a6c25118c"
      alt="Beautiful custom wood cabinetry"
    >

    <div>
      <h2>Built with Purpose. Crafted with Pride.</h2>

      <p>
        Welcome to Clark's Design Woodworking & Cabinet Making,
        home of Eddie Clark's Custom Cabinets.
      </p>

      <br>

      <p>
        We believe quality craftsmanship makes all the
        difference. Our passion is creating beautiful,
        functional woodworking and custom cabinetry
        designed to bring your vision to life.
      </p>

      <br>

      <p>
        From custom cabinets to unique woodworking projects,
        our goal is to deliver quality workmanship and
        attention to detail in every project.
      </p>
    </div>

  </div>
</section>

<!-- SERVICES -->

<section class="services" id="services">

  <div class="section-heading">
    <h2>What We Do</h2>
    <p>
      Custom woodworking and cabinetry designed
      around your vision.
    </p>
  </div>

  <div class="service-grid">

    <div class="service-card">
      <div class="service-icon">🪵</div>
      <h3>Custom Cabinets</h3>
      <p>
        Beautiful custom cabinets designed
        for your home and lifestyle.
      </p>
    </div>

    <div class="service-card">
      <div class="service-icon">🛠️</div>
      <h3>Custom Woodworking</h3>
      <p>
        Unique woodworking projects built
        with care and attention to detail.
      </p>
    </div>

    <div class="service-card">
      <div class="service-icon">🏡</div>
      <h3>Built-In Cabinetry</h3>
      <p>
        Functional and attractive built-ins
        that make the most of your space.
      </p>
    </div>

  </div>
</section>

<!-- PORTFOLIO -->

<section id="portfolio">

  <div class="section-heading">
    <h2>Our Work</h2>
    <p>
      A collection of woodworking and cabinetry
      projects showcasing quality and craftsmanship.
    </p>
  </div>

  <div class="portfolio-grid">

    <div class="portfolio-item">
      <img src="https://images.unsplash.com/photo-1600566753086-00f18fb6b3ea"
           alt="Custom kitchen cabinetry">
      <div class="portfolio-caption">
        <h3>Custom Kitchens</h3>
      </div>
    </div>

    <div class="portfolio-item">
      <img src="https://images.unsplash.com/photo-1600607687920-4e2a09cf159d"
           alt="Custom interior woodwork">
      <div class="portfolio-caption">
        <h3>Custom Woodwork</h3>
      </div>
    </div>

    <div class="portfolio-item">
      <img src="https://images.unsplash.com/photo-1600607687939-ce8a6c25118c"
           alt="Modern cabinetry">
      <div class="portfolio-caption">
        <h3>Cabinet Design</h3>
      </div>
    </div>

    <div class="portfolio-item">
      <img src="https://images.unsplash.com/photo-1600210492486-724fe5c67fb0"
           alt="Custom home interior">
      <div class="portfolio-caption">
        <h3>Interior Projects</h3>
      </div>
    </div>

    <div class="portfolio-item">
      <img src="https://images.unsplash.com/photo-1600566753190-17f0baa2a6c3"
           alt="Home cabinetry">
      <div class="portfolio-caption">
        <h3>Quality Craftsmanship</h3>
      </div>
    </div>

    <div class="portfolio-item">
      <img src="https://images.unsplash.com/photo-1600607687644-c7171b42498f"
           alt="Custom home design">
      <div class="portfolio-caption">
        <h3>Custom Designs</h3>
      </div>
    </div>

  </div>
</section>

<!-- CONTACT -->

<section class="contact" id="contact">

  <h2>Let's Build Something Beautiful.</h2>

  <p>
    Have a project in mind? Give Eddie a call.
  </p>

  <p>
    <strong>Eddie Clark's Custom Cabinets</strong>
  </p>

  <p>Dacusville, South Carolina</p>

  <p>
    Phone:
    <a href="tel:8644365744">864-436-5744</a>
  </p>

  <a href="tel:8644365744" class="button">
    Call Now
  </a>

</section>

<footer>
  <p>Clark's Design Woodworking & Cabinet Making</p>
  <p>Dacusville, SC | 864-436-5744</p>
  <p>© 2026 Clark's Design. All Rights Reserved.</p>
</footer>

<script>
function toggleTheme() {
  const current =
    document.documentElement.getAttribute("data-theme");

  if (current === "dark") {
    document.documentElement.setAttribute("data-theme", "light");
  } else {
    document.documentElement.setAttribute("data-theme", "dark");
  }
}

// Start in light mode
document.documentElement.setAttribute("data-theme", "light");
</script>

</body>
</html>
