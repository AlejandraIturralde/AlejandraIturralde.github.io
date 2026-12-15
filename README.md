<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="description" content="Portafolio académico de Alejandra Iturralde. Proyectos de Java, programación orientada a objetos y bases de datos.">
  <title>Alejandra Iturralde · Portafolio</title>

  <style>
    :root {
      color-scheme: light;
      --background: #f7f5f2;
      --surface: #ffffff;
      --text: #252332;
      --muted: #666272;
      --border: #dedbe3;
      --accent: #6550a3;
      --soft: #eee9f8;
      --hero: #302448;
      --hero-text: #ffffff;
    }

    body.dark {
      color-scheme: dark;
      --background: #18151e;
      --surface: #24202e;
      --text: #f4effa;
      --muted: #bcb3c9;
      --border: #41384e;
      --accent: #c6afff;
      --soft: #352b47;
      --hero: #241c35;
    }

    * { box-sizing: border-box; }
    html { scroll-behavior: smooth; scroll-padding-top: 30px; }

    body {
      margin: 0;
      background: var(--background);
      color: var(--text);
      font-family: system-ui, -apple-system, "Segoe UI", sans-serif;
      line-height: 1.65;
    }

    a { color: inherit; text-underline-offset: 5px; }
    button { font: inherit; cursor: pointer; }
    button, a, summary { -webkit-tap-highlight-color: transparent; }

    :focus-visible {
      outline: 3px solid var(--accent);
      outline-offset: 5px;
    }

    .container { width: min(1180px, 90%); margin: auto; }

    header {
      background: var(--hero);
      color: var(--hero-text);
    }

    nav {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 20px;
      padding: 25px 0;
      border-bottom: 1px solid #ffffff25;
    }

    .brand {
      text-decoration: none;
      font-weight: 800;
      letter-spacing: -.04em;
      font-size: 1.4rem;
    }

    .nav-actions {
      display: flex;
      align-items: center;
      gap: 20px;
    }

    .theme-button {
      color: white;
      background: transparent;
      border: 1px solid #ffffff60;
      padding: 8px 14px;
      border-radius: 30px;
    }

    .hero {
      display: grid;
      grid-template-columns: 1.05fr 1fr;
      gap: 70px;
      align-items: center;
      padding: 80px 0 90px;
    }

    .eyebrow {
      text-transform: uppercase;
      letter-spacing: .18em;
      font-size: .75rem;
      font-weight: 700;
    }

    h1 {
      font-size: clamp(3.5rem, 7vw, 6.5rem);
      line-height: .98;
      letter-spacing: -.065em;
      margin: 22px 0 30px;
    }

    .intro { font-size: 1.25rem; max-width: 480px; }
    .hero-description { color: #ded5eb; max-width: 470px; }

    .hero-links {
      display: flex;
      flex-wrap: wrap;
      gap: 22px;
      margin-top: 30px;
      font-weight: 600;
    }

    .index-title { font-size: 1.35rem; margin: 0 0 20px; }

    .index-card {
      display: grid;
      grid-template-columns: 44px 1fr 24px;
      gap: 15px;
      align-items: center;
      text-decoration: none;
      padding: 22px;
      margin: 10px 0;
      border-radius: 12px;
      background: #f2edf8;
      color: #302448;
      transition: transform .2s, background .2s;
    }

    .index-card:nth-of-type(2) { background: #ded3ed; }
    .index-card:nth-of-type(3) { background: #c8b6df; }
    .index-card:hover { transform: translateX(5px); background: #ffffff; }

    .index-number { font-size: 1.45rem; font-weight: 800; }
    .index-card strong { display: block; font-size: 1.05rem; }
    .index-card small { display: block; }
    .index-note { font-size: .85rem; color: #ded5eb; margin-top: 20px; }

    main { padding: 65px 0; }

    .section-heading {
      display: flex;
      justify-content: space-between;
      align-items: end;
      flex-wrap: wrap;
      gap: 20px;
      margin-bottom: 28px;
    }

    h2 {
      font-size: clamp(2rem, 4vw, 3rem);
      letter-spacing: -.045em;
      line-height: 1.15;
      margin: 8px 0;
    }

    .section-heading p { color: var(--muted); margin: 0; }

    .filters {
      display: flex;
      flex-wrap: wrap;
      gap: 9px;
      margin: 30px 0 35px;
    }

    .filter {
      border: 1px solid var(--border);
      background: var(--surface);
      color: var(--text);
      padding: 10px 17px;
      border-radius: 30px;
      transition: background .2s, color .2s;
    }

    .filter[aria-pressed="true"] {
      background: var(--accent);
      color: var(--background);
      border-color: var(--accent);
    }

    .projects {
      display: grid;
      grid-template-columns: repeat(3, minmax(0, 1fr));
      gap: 22px;
    }

    .project {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 18px;
      overflow: hidden;
      display: flex;
      flex-direction: column;
      transition: transform .2s, box-shadow .2s;
    }

    .project:hover {
      transform: translateY(-5px);
      box-shadow: 0 15px 35px #0000000d;
    }

    [hidden] { display: none !important; }

    .cover {
      min-height: 165px;
      padding: 25px;
      display: flex;
      justify-content: space-between;
      align-items: end;
      position: relative;
      overflow: hidden;
      color: white;
    }

    .cover::before {
      content: "";
      position: absolute;
      width: 180px;
      height: 180px;
      border: 35px solid #ffffff12;
      border-radius: 50%;
      right: -35px;
      top: -50px;
    }

    .cover-hotel { background: #294666; }
    .cover-farm { background: #3d604e; }
    .cover-turo { background: #645082; }
    .cover-number { font-size: 3.5rem; font-weight: 800; line-height: 1; opacity: .8; }
    .cover-label { font-size: .75rem; text-transform: uppercase; letter-spacing: .15em; }

    .project-content {
      padding: 25px;
      display: flex;
      flex-direction: column;
      flex: 1;
    }

    .subject {
      font-size: .72rem;
      color: var(--accent);
      text-transform: uppercase;
      letter-spacing: .08em;
      font-weight: 750;
    }

    h3 {
      font-size: 1.5rem;
      line-height: 1.2;
      letter-spacing: -.035em;
      margin: 12px 0;
    }

    .description { color: var(--muted); font-size: .94rem; margin: 0 0 20px; }

    .tags { display: flex; flex-wrap: wrap; gap: 7px; margin-bottom: 23px; }

    .tag {
      background: var(--soft);
      color: var(--accent);
      padding: 4px 10px;
      font-size: .75rem;
      border-radius: 6px;
    }

    details {
      border-top: 1px solid var(--border);
      padding-top: 15px;
      margin-bottom: 24px;
      font-size: .9rem;
    }

    summary { cursor: pointer; font-weight: 650; }
    details ul { padding-left: 20px; color: var(--muted); }

    .project-link {
      margin-top: auto;
      text-decoration: none;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
      color: var(--accent);
      font-weight: 700;
      font-size: .9rem;
    }

    .project-link:hover { text-decoration: underline; }

    .about {
      margin-top: 65px;
      padding: 35px;
      border: 1px solid var(--border);
      border-radius: 18px;
      display: grid;
      grid-template-columns: 1fr 1.4fr;
      gap: 40px;
    }

    .about h2 { font-size: 2rem; }
    .about p { color: var(--muted); margin-top: 0; }

    footer {
      border-top: 1px solid var(--border);
      padding: 25px 0;
      color: var(--muted);
      font-size: .85rem;
    }

    .footer-inner {
      display: flex;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 15px;
    }

    @media (max-width: 950px) {
      .hero { gap: 35px; }
      .projects { grid-template-columns: 1fr 1fr; }
    }

    @media (max-width: 680px) {
      .hero { grid-template-columns: 1fr; padding: 45px 0; }
      .projects { grid-template-columns: 1fr; }
      .about { grid-template-columns: 1fr; gap: 15px; padding: 25px; }
      .nav-actions { gap: 12px; font-size: .85rem; }
      h1 { font-size: clamp(3rem, 14vw, 5rem); }
      main { padding: 45px 0; }
    }

    @media (prefers-reduced-motion: reduce) {
      html { scroll-behavior: auto; }
      *, *::before { transition: none !important; }
    }
  </style>
</head>

<body id="inicio">
  <header>
    <div class="container">
      <nav aria-label="Navegación principal">
        <a class="brand" href="#inicio">AI.</a>
        <div class="nav-actions">
          <a href="#proyectos">Proyectos</a>
          <a href="#sobre-mi">Sobre mí</a>
          <button class="theme-button" id="theme" type="button" aria-pressed="false">
            Tema oscuro
          </button>
        </div>
      </nav>

      <div class="hero">
        <section aria-labelledby="nombre">
          <div class="eyebrow">Portafolio académico</div>
          <h1 id="nombre">Alejandra<br>Iturralde</h1>
          <p class="intro">
            Estudiante de Ingeniería en Sistemas.
            Construyo aplicaciones y exploro el mundo de los datos.
          </p>
          <p class="hero-description">
            Una selección de mis proyectos académicos.
            Cada repositorio reúne el código, la documentación
            y los aprendizajes del proceso.
          </p>
          <div class="hero-links">
            <a href="#proyectos">Explorar proyectos ↓</a>
            <a href="https://github.com/AlejandraIturralde"
               target="_blank" rel="noopener noreferrer">
              Mi GitHub ↗
            </a>
          </div>
        </section>

        <section aria-labelledby="indice">
          <h2 class="index-title" id="indice">Tres proyectos, distintas experiencias.</h2>

          <a class="index-card" href="#pet-home">
            <span class="index-number">01</span>
            <span>
              <strong>Pet Home Boarding</strong>
              <small>Bases de Datos I · Java y PostgreSQL</small>
            </span>
            <span aria-hidden="true">↗</span>
          </a>

          <a class="index-card" href="#say-farm">
            <span class="index-number">02</span>
            <span>
              <strong>SAY Farm!</strong>
              <small>Programación Orientada a Objetos · Java</small>
            </span>
            <span aria-hidden="true">↗</span>
          </a>

          <a class="index-card" href="#turo">
            <span class="index-number">03</span>
            <span>
              <strong>TuroDW</strong>
              <small>Bases de Datos II · Dashboard y reportes</small>
            </span>
            <span aria-hidden="true">↗</span>
          </a>

          <p class="index-note">
            Selecciona un proyecto para conocerlo.
          </p>
        </section>
      </div>
    </div>
  </header>

  <main class="container">
    <section id="proyectos" aria-labelledby="titulo-proyectos">
      <div class="section-heading">
        <div>
          <div class="eyebrow">Del aprendizaje a la práctica</div>
          <h2 id="titulo-proyectos">Mis proyectos</h2>
        </div>
        <p id="project-count" role="status" aria-live="polite">
          3 proyectos
        </p>
      </div>

      <div class="filters" role="group" aria-label="Filtrar por materia">
        <button class="filter" type="button" data-filter="all" aria-pressed="true">
          Todos
        </button>
        <button class="filter" type="button" data-filter="bd1" aria-pressed="false">
          Bases de Datos I
        </button>
        <button class="filter" type="button" data-filter="poo" aria-pressed="false">
          POO
        </button>
        <button class="filter" type="button" data-filter="bd2" aria-pressed="false">
          Bases de Datos II
        </button>
      </div>

      <div class="projects">
        <article class="project" id="pet-home" data-category="bd1">
          <div class="cover cover-hotel" aria-hidden="true">
            <span class="cover-number">01</span>
            <span class="cover-label">Gestión de alojamientos</span>
          </div>

          <div class="project-content">
            <span class="subject">Bases de Datos I</span>
            <h3>Pet Home Boarding</h3>
            <p class="description">
              Sistema de escritorio para gestionar el alojamiento
              y cuidado de mascotas, con paneles para usuarios,
              cuidadores y administradores.
            </p>

            <div class="tags">
              <span class="tag">Java</span>
              <span class="tag">Swing</span>
              <span class="tag">PostgreSQL</span>
              <span class="tag">JDBC</span>
            </div>

            <details>
              <summary>¿Qué incluye?</summary>
              <ul>
                <li>Gestión de usuarios y mascotas.</li>
                <li>Reservas y registro de cuidados.</li>
                <li>Pagos y transporte.</li>
                <li>Reportes en PDF.</li>
              </ul>
            </details>

            <a class="project-link"
               href="https://github.com/AlejandraIturralde/proyecto_base_1"
               target="_blank" rel="noopener noreferrer">
              Ver código y documentación
              <span aria-hidden="true">↗</span>
            </a>
          </div>
        </article>

        <article class="project" id="say-farm" data-category="poo">
          <div class="cover cover-farm" aria-hidden="true">
            <span class="cover-number">02</span>
            <span class="cover-label">Simulador de granja</span>
          </div>

          <div class="project-content">
            <span class="subject">Programación Orientada a Objetos</span>
            <h3>SAY Farm!</h3>
            <p class="description">
              Juego de escritorio para administrar una granja,
              cultivar alimentos, cuidar animales y conservar
              el progreso de cada jugador.
            </p>

            <div class="tags">
              <span class="tag">Java</span>
              <span class="tag">Swing</span>
              <span class="tag">POO</span>
              <span class="tag">Serialización</span>
            </div>

            <details>
              <summary>¿Qué incluye?</summary>
              <ul>
                <li>Siembra, riego y cosecha.</li>
                <li>Animales y recolección de productos.</li>
                <li>Gestión de parcelas y avance del tiempo.</li>
                <li>Guardado y recuperación de partidas.</li>
              </ul>
            </details>

            <a class="project-link"
               href="https://github.com/AlejandraIturralde/Proyecto_POO"
               target="_blank" rel="noopener noreferrer">
              Ver código y documentación
              <span aria-hidden="true">↗</span>
            </a>
          </div>
        </article>

        <article class="project" id="turo" data-category="bd2">
          <div class="cover cover-turo" aria-hidden="true">
            <span class="cover-number">03</span>
            <span class="cover-label">Análisis y visualización</span>
          </div>

          <div class="project-content">
            <span class="subject">Bases de Datos II</span>
            <h3>TuroDW</h3>
            <p class="description">
              Dashboard de escritorio para explorar información
              de alquiler de vehículos mediante indicadores,
              gráficos, filtros y reportes.
            </p>

            <div class="tags">
              <span class="tag">Java</span>
              <span class="tag">PostgreSQL</span>
              <span class="tag">Maven</span>
              <span class="tag">JFreeChart</span>
            </div>

            <details>
              <summary>¿Qué incluye?</summary>
              <ul>
                <li>Resumen de indicadores.</li>
                <li>Consulta de vehículos y usuarios.</li>
                <li>Visualización de información financiera.</li>
                <li>Reportes y exportación a PDF.</li>
              </ul>
            </details>

            <a class="project-link"
               href="https://github.com/AlejandraIturralde/Proyecto_base_2"
               target="_blank" rel="noopener noreferrer">
              Ver código y documentación
              <span aria-hidden="true">↗</span>
            </a>
          </div>
        </article>
      </div>
    </section>

    <section class="about" id="sobre-mi" aria-labelledby="titulo-sobre-mi">
      <div>
        <div class="eyebrow">Siempre aprendiendo</div>
        <h2 id="titulo-sobre-mi">Sobre mí</h2>
      </div>
      <div>
        <p>
          Soy Alejandra Iturralde, estudiante de Ingeniería en Sistemas.
          Me interesan el desarrollo de software y las bases de datos.
          Este espacio reúne proyectos que reflejan lo que voy
          aprendiendo y cómo lo aplico.
        </p>
        <p>
          Desde modelar objetos para un juego hasta conectar una
          aplicación con PostgreSQL, cada proyecto representa
          una oportunidad para resolver problemas y mejorar.
        </p>
        <a href="https://github.com/AlejandraIturralde"
           target="_blank" rel="noopener noreferrer">
          Conoce más de mi trabajo en GitHub ↗
        </a>
      </div>
    </section>
  </main>

  <footer>
    <div class="container footer-inner">
      <span>Alejandra Iturralde · Portafolio académico</span>
      <a href="#inicio">Volver al inicio ↑</a>
    </div>
  </footer>

  <script>
    const themeButton = document.querySelector("#theme");
    const filters = document.querySelectorAll(".filter");
    const projects = document.querySelectorAll(".project");
    const count = document.querySelector("#project-count");

    let savedTheme = null;
    try {
      savedTheme = localStorage.getItem("portfolio-theme");
    } catch {
      // El cambio de tema sigue funcionando sin almacenamiento local.
    }

    function setTheme(dark) {
      document.body.classList.toggle("dark", dark);
      themeButton.textContent = dark ? "Tema claro" : "Tema oscuro";
      themeButton.setAttribute("aria-pressed", String(dark));
    }

    setTheme(
      savedTheme
        ? savedTheme === "dark"
        : window.matchMedia("(prefers-color-scheme: dark)").matches
    );

    themeButton.addEventListener("click", () => {
      const dark = !document.body.classList.contains("dark");
      setTheme(dark);
      try {
        localStorage.setItem("portfolio-theme", dark ? "dark" : "light");
      } catch {}
    });

    function filterProjects(category) {
      let visible = 0;

      filters.forEach(button => {
        button.setAttribute(
          "aria-pressed",
          String(button.dataset.filter === category)
        );
      });

      projects.forEach(project => {
        const show = category === "all"
          || project.dataset.category === category;
        project.hidden = !show;
        if (show) visible++;
      });

      count.textContent = `${visible} ${
        visible === 1 ? "proyecto" : "proyectos"
      }`;
    }

    filters.forEach(button => {
      button.addEventListener("click", () => {
        filterProjects(button.dataset.filter);
      });
    });

    function revealLinkedProject() {
      const target = [...projects].find(
        project => `#${project.id}` === window.location.hash
      );

      if (target) {
        filterProjects("all");
        target.scrollIntoView({ block: "start" });
      }
    }

    window.addEventListener("hashchange", revealLinkedProject);
    revealLinkedProject();
  </script>
</body>
</html>
