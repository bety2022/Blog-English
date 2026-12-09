# Blog-English
“Hello everyone! My name is Carolina López, and I am a Multimedia and Web Development apprentice at SENA

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Code, Design & English | Carolina López</title>
  <style>
    :root {
      --bg-main: #0b0d13;
      --bg-card: #131722;
      --bg-card-hover: #181d2b;
      --border-subtle: #262c3f;
      --text-primary: #f3f4f6;
      --text-secondary: #9ca3af;
      --accent-purple: #8b5cf6;
      --accent-purple-glow: rgba(139, 92, 246, 0.25);
      --accent-yellow: #facc15;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
      background-color: var(--bg-main);
      color: var(--text-primary);
      line-height: 1.7;
    }

    header {
      background: radial-gradient(circle at top right, #1e1636 0%, var(--bg-main) 65%);
      border-bottom: 1px solid var(--border-subtle);
      padding: 3.5rem 1.5rem 2.5rem;
      text-align: center;
    }

    .badge {
      display: inline-block;
      background: var(--accent-purple-glow);
      color: var(--accent-yellow);
      border: 1px solid var(--accent-purple);
      padding: 0.3rem 0.9rem;
      border-radius: 999px;
      font-size: 0.8rem;
      font-weight: 600;
      letter-spacing: 0.05em;
      text-transform: uppercase;
      margin-bottom: 1rem;
    }

    header h1 {
      font-size: clamp(1.9rem, 4vw, 2.8rem);
      font-weight: 800;
      margin-bottom: 0.6rem;
      background: linear-gradient(90deg, #ffffff 20%, #c4b5fd 70%, var(--accent-yellow) 100%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }

    header p {
      color: var(--text-secondary);
      max-width: 720px;
      margin: 0 auto 1.5rem;
      font-size: 1rem;
    }

    nav {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 0.6rem;
      max-width: 960px;
      margin: 0 auto;
    }

    nav button {
      background: var(--bg-card);
      color: var(--text-primary);
      border: 1px solid var(--border-subtle);
      padding: 0.5rem 1rem;
      border-radius: 8px;
      cursor: pointer;
      font-size: 0.85rem;
      font-weight: 600;
      transition: all 0.2s ease;
    }

    nav button:hover,
    nav button.active {
      background: var(--accent-purple);
      border-color: var(--accent-purple);
      color: #ffffff;
      box-shadow: 0 0 15px var(--accent-purple-glow);
    }

    .container {
      max-width: 1050px;
      margin: 2.5rem auto;
      padding: 0 1.5rem;
      display: grid;
      grid-template-columns: 1fr;
      gap: 2rem;
    }

    .audio-banner {
      background: linear-gradient(135deg, #17142b 0%, #131722 100%);
      border: 1px solid var(--accent-purple);
      border-radius: 14px;
      padding: 1.5rem;
      display: flex;
      flex-direction: column;
      gap: 0.8rem;
    }

    .audio-banner h2 {
      font-size: 1.15rem;
      color: var(--accent-yellow);
      display: flex;
      align-items: center;
      gap: 0.5rem;
    }

    .audio-script {
      background: rgba(0, 0, 0, 0.35);
      border-left: 3px solid var(--accent-yellow);
      padding: 0.9rem 1.1rem;
      border-radius: 6px;
      font-style: italic;
      color: #e5e7eb;
      font-size: 0.95rem;
    }

    .posts-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(310px, 1fr));
      gap: 1.5rem;
    }

    article.post-card {
      background: var(--bg-card);
      border: 1px solid var(--border-subtle);
      border-radius: 14px;
      padding: 1.6rem;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      transition: transform 0.2s ease, border-color 0.2s ease;
    }

    article.post-card:hover {
      transform: translateY(-4px);
      border-color: var(--accent-purple);
      background: var(--bg-card-hover);
    }

    .post-meta {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 0.8rem;
      font-size: 0.78rem;
    }

    .category-tag {
      background: rgba(250, 204, 21, 0.12);
      color: var(--accent-yellow);
      border: 1px solid rgba(250, 204, 21, 0.35);
      padding: 0.2rem 0.65rem;
      border-radius: 6px;
      font-weight: 700;
    }

    .category-tag.required {
      background: rgba(139, 92, 246, 0.2);
      color: #ddd6fe;
      border-color: var(--accent-purple);
    }

    .post-date {
      color: var(--text-secondary);
    }

    article h3 {
      font-size: 1.25rem;
      color: #ffffff;
      margin-bottom: 0.9rem;
      line-height: 1.35;
    }

    article p {
      color: #d1d5db;
      font-size: 0.95rem;
      margin-bottom: 0.9rem;
    }

    .grammar-highlight {
      color: var(--accent-yellow);
      font-weight: 600;
    }

    .media-slot {
      margin-top: 1rem;
      padding: 0.8rem;
      background: #0d1018;
      border: 1px dashed var(--border-subtle);
      border-radius: 8px;
      font-size: 0.82rem;
      color: var(--text-secondary);
    }

    .media-slot strong {
      color: #c4b5fd;
    }

    footer {
      border-top: 1px solid var(--border-subtle);
      text-align: center;
      padding: 2rem 1rem;
      color: var(--text-secondary);
      font-size: 0.88rem;
      margin-top: 3rem;
    }

    footer span {
      color: var(--accent-yellow);
      font-weight: 600;
    }
  </style>
</head>
<body>

  <header>
    <div class="badge">SENA • English Level 6 (MCER B1.1) • Evidence GA7-240202501-AA1-EV03</div>
    <h1>Code, Design &amp; English: My B1.1 Learning Journey</h1>
    <p>
      By <strong> Carolina López </strong> | Multimedia &amp; Web Development Technologist (Ficha 3336506) — Bogotá, Colombia.
    </p>
    <nav id="filterNav">
      <button class="active" onclick="filterPosts('all', this)">All Posts (6)</button>
      <button onclick="filterPosts('personal', this)">Family, Work &amp; Travel (4)</button>
      <button onclick="filterPosts('required', this)">Media Literacy &amp; Law (2)</button>
    </nav>
  </header>

  <main class="container">
    <section class="audio-banner">
      <h2>🎙️ Oral Presentation &amp; Pronunciation Showcase (Audio / Video Script)</h2>
      <p style="font-size: 0.9rem; color: #d1d5db;">
        Embed your Vocaroo audio link or YouTube unlisted video here to demonstrate English phonology, rhythm, and intonation:
      </p>
      <div class="audio-script">
        “Hello everyone! My name is Carolina López, and I am a Multimedia and Web Development apprentice at SENA. Welcome to my English blog, where I share posts about my family, my work in web design and apparel, local tourism in Bogotá, and current tech trends. In this blog, you will also find two reflections from English Level 6: one about critical thinking and media literacy, and another about crime and punishment. Thank you for visiting my blog!”
      </div>
    </section>

    <section class="posts-grid" id="postsGrid">
      <!-- POST 1 -->
      <article class="post-card" data-group="personal">
        <div>
          <div class="post-meta">
            <span class="category-tag">Post 1 • Family &amp; Milestones</span>
            <span class="post-date">Dec 06, 2026</span>
          </div>
          <h3>Celebrating Family Milestones: Sofia’s Graduation Day</h3>
          <p>
            Welcome to my English learning blog! Learning a second language has been an exciting journey, and I love sharing meaningful family moments in English.
          </p>
          <p>
            On December 5th, my family celebrated a huge achievement: Sofia Meneses graduated from high school at Colegio Colsubsidio Ciudadela and also earned her technical degree in Data Processing in Bogotá. Sofia, <span class="grammar-highlight">who worked very hard all year</span>, looked radiant at the ceremony.
          </p>
          <p>
            Since I am passionate about fashion design, I illustrated and designed a three-piece burgundy and grey formal outfit collection for Sofi, Carola, and Ramsis, along with custom stationery and crocheted graduation cat keepsakes. My family was super proud of her, and <span class="grammar-highlight">so was I</span>!
          </p>
        </div>
        <div class="media-slot">
          <strong>📷 Visual Resource:</strong> Graduation fashion illustration &amp; custom stationery showcase.
        </div>
      </article>

      <!-- POST 2 -->
      <article class="post-card" data-group="personal">
        <div>
          <div class="post-meta">
            <span class="category-tag">Post 2 • Work &amp; Hobbies</span>
            <span class="post-date">Dec 07, 2026</span>
          </div>
          <h3>Blending Web Development, AI Agents, and Graphic Apparel Design</h3>
          <p>
            In my daily life, I combine frontend web development with visual arts. I build responsive web applications using React, Next.js, TypeScript, HTML, and CSS, and I also design Print-on-Demand (POD) graphic apparel for programmers under my brand portal, <strong>Bettylopdesigner</strong>.
          </p>
          <p>
            Designing dark-mode interfaces and developer T-shirts is both challenging and rewarding, <span class="grammar-highlight">isn't it?</span> When I create UI layouts or product descriptions, I practice clear technical communication in English.
          </p>
          <p>
            Besides coding, I enjoy exploring Salesforce administration and AI agent automation. I don't think learning new technologies is ever boring, and <span class="grammar-highlight">neither do my classmates</span> at SENA!
          </p>
        </div>
        <div class="media-slot">
          <strong>💻 Portfolio Link:</strong> <a href="https://bettylopdesigner.com" target="_blank" style="color:#facc15;">bettylopdesigner.com</a> — Developer Apparel &amp; Web UI.
        </div>
      </article>

      <!-- POST 3 -->
      <article class="post-card" data-group="personal">
        <div>
          <div class="post-meta">
            <span class="category-tag">Post 3 • Local Tourism &amp; Culture</span>
            <span class="post-date">Dec 07, 2026</span>
          </div>
          <h3>Discovering La Candelaria in Bogotá: A Window into Our Cultural Roots</h3>
          <p>
            As we studied in the <strong>Cultural Literacy</strong> module of English Level 6, understanding other cultures starts with knowing the history and diversity of our own country. One of the most fascinating tourist places to visit in Bogotá is <strong>La Candelaria</strong>, the historic downtown neighborhood <span class="grammar-highlight">which preserves centuries of colonial architecture, street art, and museums</span>.
          </p>
          <p>
            When visitors walk through its cobblestone streets, they can explore the Gold Museum, Chorro de Quevedo, and cozy local cafés. Last month, a tourist from Canada <span class="grammar-highlight">told me that</span> he loved Colombian coffee and vibrant murals. Stepping out of our comfort zone helps us appreciate both local traditions and global perspectives.
          </p>
        </div>
        <div class="media-slot">
          <strong>🗺️ Tourist Spot:</strong> La Candelaria Historic District &amp; Gold Museum, Bogotá D.C.
        </div>
      </article>

      <!-- POST 4 -->
      <article class="post-card" data-group="personal">
        <div>
          <div class="post-meta">
            <span class="category-tag">Post 4 • Current Events &amp; Tech</span>
            <span class="post-date">Dec 08, 2026</span>
          </div>
          <h3>How Artificial Intelligence Is Transforming Multimedia and Web Design</h3>
          <p>
            Current news in the technology industry focuses heavily on how Artificial Intelligence is reshaping creative and technical workflows. Today, web developers and multimedia designers use AI tools not to replace human creativity, but to automate repetitive tasks and prototype faster.
          </p>
          <p>
            During my recent training in AI agents for business, I learned how prompt engineering and APIs connect data analytics with user interfaces. Lifelong learning requires willpower and a determined mindset. Tech leaders always say that continuous upskilling is essential for remote work, and <span class="grammar-highlight">I do too</span>.
          </p>
        </div>
        <div class="media-slot">
          <strong>🎧 Audio Practice:</strong> Read aloud using connected speech and clear stress on technical terms.
        </div>
      </article>

      <!-- POST 5 (REQUIRED) -->
      <article class="post-card" data-group="required">
        <div>
          <div class="post-meta">
            <span class="category-tag required">Post 5 • Required Topic 1</span>
            <span class="post-date">Dec 08, 2026</span>
          </div>
          <h3>Beyond the Screen: Why Critical Thinking and Media Literacy Matter Today</h3>
          <p>
            Every day, we are exposed to hundreds of advertisements, social media posts, and news headlines. According to the <strong>Hidden Messages in Mass Media</strong> module, media literacy is about taking a second look at media texts to uncover implicit intentions, ideologies, and persuasion strategies.
          </p>
          <p>
            Advertisers often use techniques like emotional appeal, generalization, or celebrity endorsement to persuade audiences to buy products. Furthermore, news stories and digital images are always created from the author's perspective, <span class="grammar-highlight">aren't they?</span>
          </p>
          <p>
            Because editing software and AI can simulate reality, we cannot take everything we see for granted. By applying <strong>critical thinking</strong>—analyzing messages using observation, logic, and evidence—we become active receivers who make informed decisions.
          </p>
        </div>
        <div class="media-slot">
          <strong>🔍 Key Concepts:</strong> Media Literacy, Persuasion Techniques, Perspective &amp; Tag Questions.
        </div>
      </article>

      <!-- POST 6 (REQUIRED) -->
      <article class="post-card" data-group="required">
        <div>
          <div class="post-meta">
            <span class="category-tag required">Post 6 • Required Topic 2</span>
            <span class="post-date">Dec 09, 2026</span>
          </div>
          <h3>Digital Ethics and the Law: Understanding Crime and Punishment in Modern Society</h3>
          <p>
            In Unit 4 of English Level 6, we studied <strong>Reported Speech</strong> alongside vocabulary related to <strong>crime and punishment</strong>. Understanding the difference between minor offenses and serious felonies helps us discuss social responsibility and justice clearly in English.
          </p>
          <p>
            For instance, minor infractions like speeding or illegal parking usually result in a <strong>traffic ticket</strong> or a <strong>fine</strong>, whereas severe crimes such as burglary, arson, armed robbery, or white-collar fraud can lead to <strong>house arrest</strong>, <strong>community service</strong>, or <strong>jail time</strong>.
          </p>
          <p>
            In the digital world, cybercrime and identity theft are growing concerns. Yesterday, a cybersecurity analyst <span class="grammar-highlight">said that</span> many online scams <span class="grammar-highlight">had increased</span> because users ignored basic privacy warnings. Respecting the law—offline and online—keeps society safe.
          </p>
        </div>
        <div class="media-slot">
          <strong>⚖️ Key Grammar &amp; Vocab:</strong> Reported Speech (<em>said that / told me that</em>), Fines, Community Service &amp; Criminal Law.
        </div>
      </article>
    </section>
  </main>

  <footer>
    <p>
      Developed by <span>Beatriz Carolina López Amado</span> • SENA Tecnólogo en Desarrollo Multimedia y Web (Ficha 3336506) • Instructor: Eliana Ospina Pérez
    </p>
  </footer>

  <script>
    function filterPosts(group, btn) {
      document.querySelectorAll('#filterNav button').forEach(b => b.classList.remove('active'));
      btn.classList.add('active');
      document.querySelectorAll('.post-card').forEach(card => {
        if (group === 'all' || card.dataset.group === group) {
          card.style.display = 'flex';
        } else {
          card.style.display = 'none';
        }
      });
    }
  </script>
</body>
</html>
