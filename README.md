<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no, viewport-fit=cover">
  <title>Fluv1Cine • Séries, Filmes e Animes</title>
  <style>
    @import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&display=swap');
    
    * { margin: 0; padding: 0; box-sizing: border-box; }
    body {
      background: #141414;
      font-family: 'Inter', 'Segoe UI', system-ui, sans-serif;
      color: #ffffff;
      overflow-x: hidden;
      padding-bottom: 80px;
      line-height: 1.4;
      -webkit-font-smoothing: antialiased;
      -moz-osx-font-smoothing: grayscale;
    }
    
    .app-container { max-width: 100%; margin: 0 auto; min-height: 100vh; }

    .hero-banner {
      height: 70vh; max-height: 500px;
      background: linear-gradient(180deg, rgba(0,0,0,0.4) 0%, rgba(0,0,0,0.75) 50%, rgba(20,20,20,1) 100%),
        url('https://image.tmdb.org/t/p/original/7W0G3YqoiVaW8lw4kiTNAw5YVnw.jpg');
      background-size: cover; background-position: center; background-repeat: no-repeat;
      display: flex; align-items: center; padding: 0 4%; position: relative;
    }
    
    .hero-content { max-width: 600px; z-index: 2; }
    .hero-title { 
      font-size: clamp(2.2rem, 5vw, 3.2rem); 
      font-weight: 700; 
      margin-bottom: 1rem; 
      text-shadow: 2px 2px 4px rgba(0,0,0,0.8); 
      line-height: 1.1;
    }
    .hero-meta { display: flex; flex-wrap: wrap; gap: 1rem; margin-bottom: 1.5rem; font-size: 0.95rem; }
    .hero-badge { 
      background: rgba(255,255,255,0.15); 
      backdrop-filter: blur(10px); 
      padding: 0.4rem 1rem; 
      border-radius: 4px; 
      border: 1px solid rgba(255,255,255,0.2); 
      font-weight: 500; 
    }
    .hero-description { 
      font-size: 1rem; 
      line-height: 1.5; 
      max-width: 500px; 
      margin-bottom: 2rem; 
      opacity: 0.9; 
    }
    .hero-buttons { display: flex; gap: 1rem; flex-wrap: wrap; }
    .btn-play { 
      background: #e50914; 
      color: white; 
      border: none; 
      padding: 0.8rem 2rem; 
      border-radius: 4px; 
      font-size: 1rem; 
      font-weight: 600; 
      cursor: pointer; 
      display: flex; 
      align-items: center; 
      gap: 0.5rem; 
      transition: all 0.2s ease; 
      text-decoration: none; 
    }
    .btn-play:hover, .btn-play:active { 
      background: #f40612; 
      transform: scale(1.02); 
    }
    .btn-info { 
      background: rgba(109,109,110,0.7); 
      color: white; 
      border: 1px solid rgba(255,255,255,0.3); 
      padding: 0.8rem 2rem; 
      border-radius: 4px; 
      font-size: 1rem; 
      font-weight: 500; 
      cursor: pointer; 
      display: flex; 
      align-items: center; 
      gap: 0.5rem; 
      transition: all 0.2s ease; 
      text-decoration: none; 
    }
    .btn-info:hover, .btn-info:active { background: rgba(109,109,110,1); }

    .search-container { 
      padding: 1rem 2rem; 
      display: flex; 
      justify-content: center; 
      background: rgba(20,20,20,0.8);
    }
    .search-input { 
      background: rgba(255,255,255,0.08); 
      border: 1px solid rgba(255,255,255,0.1); 
      color: white; 
      padding: 0.8rem 1.5rem; 
      border-radius: 25px; 
      width: 100%; 
      max-width: 400px; 
      font-size: 0.95rem; 
      outline: none; 
      transition: all 0.2s ease;
    }
    .search-input:focus { 
      border-color: #e50914; 
      box-shadow: 0 0 0 3px rgba(229,9,20,0.2);
      background: rgba(255,255,255,0.12);
    }
    .search-input::placeholder { color: #888; }

    .section { padding: 1.5rem 4% 1rem; }
    .section-title { 
      font-size: 1.3rem; 
      font-weight: 700; 
      margin-bottom: 1.5rem; 
      padding-left: 2rem; 
    }
    .carousel { 
      display: flex; 
      gap: 0.8rem; 
      overflow-x: auto; 
      scroll-behavior: smooth; 
      padding: 0 2rem 1rem; 
      scrollbar-width: none; 
      -ms-overflow-style: none; 
    }
    .carousel::-webkit-scrollbar { display: none; }
    
    .media-poster { 
      min-width: 140px; 
      height: 210px; 
      background-color: #2a2a2a; 
      background-size: cover; 
      background-position: center; 
      border-radius: 8px; 
      cursor: pointer; 
      transition: all 0.3s cubic-bezier(0.25, 0.46, 0.45, 0.94); 
      position: relative; 
      flex-shrink: 0; 
      box-shadow: 0 8px 20px rgba(0,0,0,0.4); 
    }
    .media-poster:hover { 
      transform: scale(1.08) translateY(-8px) !important; 
      z-index: 20; 
      box-shadow: 0 25px 50px rgba(0,0,0,0.6); 
    }
    .media-poster::after { 
      content: ''; 
      position: absolute; 
      top: 0; left: 0; right: 0; bottom: 0; 
      background: linear-gradient(180deg, transparent 0%, rgba(0,0,0,0.85) 100%); 
      border-radius: 8px; 
      opacity: 0; 
      transition: opacity 0.3s ease; 
    }
    .media-poster:hover::after { opacity: 1; }
    .play-overlay { 
      position: absolute; 
      top: 50%; left: 50%; 
      transform: translate(-50%, -50%) scale(0.8); 
      background: #e50914; 
      width: 56px; height: 56px; 
      border-radius: 50%; 
      display: flex; align-items: center; justify-content: center; 
      font-size: 1.4rem; 
      opacity: 0; 
      transition: all 0.3s cubic-bezier(0.25, 0.46, 0.45, 0.94); 
      pointer-events: none; 
    }
    .media-poster:hover .play-overlay { 
      opacity: 1; 
      transform: translate(-50%, -50%) scale(1.1); 
    }
    
    .remove-btn { 
      position: absolute; 
      top: 8px; right: 8px; 
      background: rgba(0,0,0,0.8); 
      color: white; 
      border: none; 
      border-radius: 50%; 
      width: 32px; height: 32px; 
      font-size: 1rem; 
      display: flex; align-items: center; justify-content: center; 
      cursor: pointer; 
      opacity: 0; 
      transition: all 0.2s ease; 
      z-index: 5; 
      font-weight: 700;
    }
    .media-poster:hover .remove-btn { opacity: 1; }
    .remove-btn:hover { background: #e50914; transform: scale(1.1); }

    .bottom-nav { 
      position: fixed; 
      bottom: 0; left: 0; right: 0; 
      max-width: 600px; margin: 0 auto; 
      background: rgba(20,20,20,0.98); 
      backdrop-filter: blur(25px); 
      border-top: 1px solid #333; 
      display: flex; 
      justify-content: space-around; 
      padding: 12px 0; 
      z-index: 100; 
    }
    .nav-item { 
      display: flex; flex-direction: column; 
      align-items: center; gap: 4px; 
      color: #b3b3b3; 
      font-size: 0.7rem; 
      font-weight: 500; 
      cursor: pointer; 
      padding: 8px 12px; 
      border-radius: 50px; 
      transition: all 0.2s ease; 
      border: none; 
      background: none; 
      position: relative;
    }
    .nav-item.active { 
      color: #e50914; 
      background: rgba(229,9,20,0.25); 
      box-shadow: 0 4px 12px rgba(229,9,20,0.3);
    }
    .nav-icon { font-size: 1.4rem; }

    .toast { 
      position: fixed; 
      bottom: 95px; 
      left: 50%; 
      transform: translateX(-50%); 
      background: rgba(0,0,0,0.95); 
      backdrop-filter: blur(25px); 
      padding: 14px 24px; 
      border-radius: 30px; 
      color: white; 
      font-size: 0.9rem; 
      z-index: 300; 
      opacity: 0; 
      transition: all 0.3s cubic-bezier(0.25, 0.46, 0.45, 0.94); 
      pointer-events: none; 
      max-width: 90vw; 
      box-shadow: 0 15px 35px rgba(0,0,0,0.6);
      font-weight: 500;
    }
    .toast.show { 
      opacity: 1; 
      transform: translateX(-50%) translateY(-8px); 
    }
    .loading { 
      display: flex; 
      justify-content: center; 
      align-items: center; 
      padding: 4rem 2rem; 
      color: #b3b3b3; 
      font-size: 1.1rem;
    }

    @media (max-width: 768px) {
      .hero-banner { height: 60vh; padding: 0 5%; }
      .media-poster { min-width: 120px; height: 180px; }
      .carousel { gap: 0.6rem; padding: 0 1.5rem 1rem; }
      .search-container { padding: 1rem 1.5rem; }
    }
    @media (max-width: 480px) {
      .hero-buttons { flex-direction: column; width: 100%; }
      .btn-play, .btn-info { width: 100%; justify-content: center; margin-bottom: 0.5rem; }
      .toast { bottom: 105px; padding: 16px 20px; font-size: 0.85rem; }
      .search-input { padding: 0.75rem 1.25rem; font-size: 0.9rem; }
    }
  </style>
</head>
<body>
  <div class="app-container">
    <section class="hero-banner" id="heroBanner">
      <div class="hero-content">
        <h1 class="hero-title" id="heroTitle">Fluv1Cine</h1>
        <div class="hero-meta" id="heroMeta">
          <span class="hero-badge">🔥 Streaming Premium</span>
          <span class="hero-badge">4K • HDR</span>
        </div>
        <p class="hero-description" id="heroDescription">
          Séries, filmes e animes em qualidade máxima. Sua experiência de streaming perfeita.
        </p>
        <div class="hero-buttons">
          <button class="btn-play" id="heroPlayBtn">▶ Começar agora</button>
          <button class="btn-info" id="heroInfoBtn">ℹ️ Explorar</button>
        </div>
      </div>
    </section>

    <div class="search-container">
      <input type="text" class="search-input" id="searchInput" placeholder="🔍 Buscar séries, filmes ou animes...">
    </div>

    <section class="section" id="dynamicSection">
      <h2 class="section-title" id="sectionTitle">Carregando destaques...</h2>
      <div class="carousel" id="contentCarousel">
        <div class="loading">🚀 Inicializando Fluv1Cine...</div>
      </div>
    </section>

    <nav class="bottom-nav">
      <button class="nav-item active" data-nav="home"><span class="nav-icon">🏠</span><span>Início</span></button>
      <button class="nav-item" data-nav="series"><span class="nav-icon">📺</span><span>Séries</span></button>
      <button class="nav-item" data-nav="movies"><span class="nav-icon">🎬</span><span>Filmes</span></button>
      <button class="nav-item" data-nav="animes"><span class="nav-icon">🍥</span><span>Animes</span></button>
      <button class="nav-item" data-nav="list"><span class="nav-icon">📋</span><span>Lista</span></button>
    </nav>
  </div>

  <div id="toast" class="toast"></div>

  <script>
    // ==========================================================================
    // CONFIG GLOBAL
    // ==========================================================================
    const API_KEY = '3b7aad0b26b6ed9fac9e14eb5aabaa4f';
    const BASE_URL = 'https://api.themoviedb.org/3';
    const IMG_BASE = 'https://image.tmdb.org/t/p';
    
    let currentItems = [];
    let isListView = false;
    let searchActive = false;
    let currentCategory = 'home';
    let apiCache = {};

    // Fallback data para quando a API falhar
    const FALLBACK = {
      home: {
        title: 'Em Destaque',
        items: [
          { title: 'Breaking Bad', year: '2008', rating: '9.5', poster: 'https://image.tmdb.org/t/p/w342/oXQk5RBUlR3uBaTp2lG5fTbVvKY.jpg', backdrop: 'https://image.tmdb.org/t/p/original/7W0G3YqoiVaW8lw4kiTNAw5YVnw.jpg', overview: 'Um professor de química do ensino médio diagnosticado com câncer se junta a um ex-aluno para produzir e vender metanfetamina.' },
          { title: 'Better Call Saul', year: '2015', rating: '9.0', poster: 'https://image.tmdb.org/t/p/w342/5Y9ChQjGXGppfV3xOQ8eF5hWTFX.jpg', backdrop: 'https://image.tmdb.org/t/p/original/1sXPb0Z1Q2C3YT0J8W4wKT6tQ8k.jpg', overview: 'Antes de se tornar Saul Goodman, Jimmy McGill era um advogado tentando sobreviver.' }
        ]
      },
      series: {
        title: 'Séries Mais Bem Avaliadas',
        items: [
          { title: 'Stranger Things', year: '2016', rating: '8.7', poster: 'https://image.tmdb.org/t/p/w342/8HVdU3GHEdOW4IQ8B5F5dQ3l5hI.jpg', backdrop: 'https://image.tmdb.org/t/p/original/7W0G3YqoiVaW8lw4kiTNAw5YVnw.jpg', overview: 'Quando um garoto desaparece, uma pequena cidade descobre um mistério envolvendo experimentos secretos, forças sobrenaturais.' }
        ]
      },
      movies: {
        title: 'Filmes Mais Bem Avaliados',
        items: [
          { title: 'Interestelar', year: '2014', rating: '8.7', poster: 'https://image.tmdb.org/t/p/w342/gEU2QniE6E77NI6lCU6MxlNBvIx.jpg', backdrop: 'https://image.tmdb.org/t/p/original/rAiYTfKGqDCRIIqo664sY9XZIvQ.jpg', overview: 'As reservas naturais da Terra estão acabando. Um grupo de exploradores embarca na missão mais importante da história da humanidade.' }
        ]
      },
      animes: {
        title: 'Animes Populares',
        items: [
          { title: 'Attack on Titan', year: '2013', rating: '9.1', poster: 'https://image.tmdb.org/t/p/w342/8rhdQm1WgUvHpSbsWFl2zBIDjOF.jpg', backdrop: 'https://image.tmdb.org/t/p/original/7W0G3YqoiVaW8lw4kiTNAw5YVnw.jpg', overview: 'Humanidade luta contra gigantes devoradores de homens que quase os levaram à extinção.' }
        ]
      }
    };

    const els = {
      heroTitle: document.getElementById('heroTitle'),
      heroMeta: document.getElementById('heroMeta'),
      heroDesc: document.getElementById('heroDescription'),
      heroPlay: document.getElementById('heroPlayBtn'),
      heroInfo: document.getElementById('heroInfoBtn'),
      heroBanner: document.getElementById('heroBanner'),
      sectionTitle: document.getElementById('sectionTitle'),
      carousel: document.getElementById('contentCarousel'),
      search: document.getElementById('searchInput'),
      toast: document.getElementById('toast')
    };

    // ==========================================================================
    // API FUNCTIONS
    // ==========================================================================
    async function fetchTMDB(endpoint, params = {}) {
      try {
        const url = new URL(`${BASE_URL}/${endpoint}`);
        url.searchParams.set('api_key', API_KEY);
        url.searchParams.set('language', 'pt-BR');
        Object.entries(params).forEach(([k,v]) => url.searchParams.set(k,v));
        
        const res = await fetch(url);
        if (!res.ok) throw new Error(`HTTP ${res.status}`);
        return await res.json();
      } catch (e) {
        console.warn('API Error:', e);
        return null;
      }
    }

    function transformTMDB(results) {
      return (results || []).filter(i => i.poster_path).map(i => ({
        title: i.title || i.name,
        year: (i.release_date || i.first_air_date || '----').slice(0,4),
        rating: (i.vote_average || 0).toFixed(1),
        poster: `${IMG_BASE}/w342${i.poster_path}`,
        backdrop: i.backdrop_path ? `${IMG_BASE}/original${i.backdrop_path}` : null,
        overview: i.overview || 'Sem sinopse'
      }));
    }

    async function loadContent(category) {
      if (apiCache[category]) return apiCache[category];
      
      let data = null;
      try {
        switch(category) {
          case 'home':
            const [movies, tv] = await Promise.all([
              fetchTMDB('movie/popular', {page: 1}),
              fetchTMDB('tv/popular', {page: 1})
            ]);
            if (movies && tv) {
              data = {
                title: 'Em Destaque',
                items: [...transformTMDB(movies.results), ...transformTMDB(tv.results)].slice(0, 15)
              };
            }
            break;
          case 'series':
            const series = await fetchTMDB('tv/top_rated', {page: 1});
            if (series) data = { title: 'Séries Mais Bem Avaliadas', items: transformTMDB(series.results).slice(0, 20) };
            break;
          case 'movies':
            const films = await fetchTMDB('movie/top_rated', {page: 1});
            if (films) data = { title: 'Filmes Mais Bem Avaliados', items: transformTMDB(films.results).slice(0, 20) };
            break;
          case 'animes':
            const animeData = await fetchTMDB('discover/tv', { with_genres: '16', sort_by: 'vote_average.desc', 'vote_count.gte': 100, page: 1 });
            if (animeData) data = { title: 'Animes Populares', items: transformTMDB(animeData.results).slice(0, 20) };
            break;
        }
      } catch (e) {
        console.warn('loadContent error:', e);
      }
      
      if (!data || !data.items.length) {
        data = FALLBACK[category] || FALLBACK.home;
      }
      
      apiCache[category] = data;
      return data;
    }

    // ==========================================================================
    // UI FUNCTIONS
    // ==========================================================================
    function showToast(msg, duration = 3000) {
      els.toast.textContent = msg;
      els.toast.classList.add('show');
      setTimeout(() => els.toast.classList.remove('show'), duration);
    }

    function renderPosters(items, isList = false) {
      els.carousel.innerHTML = '';
      currentItems = items || [];
      isListView = isList;

      if (!currentItems.length) {
        els.carousel.innerHTML = '<div class="loading">📭 Nenhum resultado encontrado</div>';
        return;
      }

      currentItems.slice(0, 18).forEach(item => {
        if (!item.poster) return;
        
        const poster = document.createElement('div');
        poster.className = 'media-poster';
        poster.style.backgroundImage = `url(${item.poster})`;
        poster.title = `${item.title} (${item.year}) ⭐${item.rating}`;
        
        poster.innerHTML = '<div class="play-overlay">▶</div>';
        
        if (isList) {
          const removeBtn = document.createElement('button');
          removeBtn.className = 'remove-btn';
          removeBtn.textContent = '×';
          removeBtn.onclick = (e) => {
            e.stopPropagation();
            removeFromList(item.title);
          };
          poster.appendChild(removeBtn);
        }
        
        poster.onclick = () => showToast(`▶ Iniciando "${item.title}"`);
        poster.oncontextmenu = (e) => {
          e.preventDefault();
          addToList(item);
        };
        
        let pressTimer;
        poster.ontouchstart = () => {
          pressTimer = setTimeout(() => {
            if (!isList) addToList(item);
          }, 500);
        };
        poster.ontouchend = poster.ontouchmove = () => clearTimeout(pressTimer);
        
        els.carousel.appendChild(poster);
      });
    }

    function updateHero(item) {
      if (!item) {
        els.heroTitle.textContent = 'Fluv1Cine';
        els.heroMeta.innerHTML = '<span class="hero-badge">🔥 Premium</span><span class="hero-badge">4K</span>';
        els.heroDesc.textContent = 'Séries, filmes e animes em qualidade máxima';
        return;
      }
      
      els.heroTitle.textContent = item.title;
      els.heroMeta.innerHTML = `
        <span class="hero-badge">⭐ ${item.rating}</span>
        <span class="hero-badge">${item.year}</span>
        <span class="hero-badge">${isListView ? 'Lista' : 'HD'}</span>
      `;
      els.heroDesc.textContent = (item.overview || '').slice(0, 200) + '...';
      
      if (item.backdrop) {
        els.heroBanner.style.backgroundImage = 
          `linear-gradient(180deg, rgba(0,0,0,0.4) 0%, rgba(0,0,0,0.75) 50%, rgba(20,20,20,1) 100%), url(${item.backdrop})`;
      }
      
      els.heroPlay.onclick = () => showToast(`🎬 Reproduzindo "${item.title}"`);
      els.heroInfo.onclick = () => showToast(`📋 ${item.title}\n⭐ ${item.rating} | ${item.year}`);
    }

    // ==========================================================================
    // LIST MANAGEMENT
    // ==========================================================================
    function addToList(item) {
      const list = JSON.parse(localStorage.getItem('fluv1cineList') || '[]');
      if (!list.find(i => i.title === item.title)) {
        list.unshift(item);
        localStorage.setItem('fluv1cineList', JSON.stringify(list.slice(0, 50)));
        showToast(`✅ "${item.title}" adicionado à lista`, 2500);
      } else {
        showToast(`⚠️ "${item.title}" já está na lista`);
      }
    }

    function removeFromList(title) {
      const list = JSON.parse(localStorage.getItem('fluv1cineList') || '[]')
        .filter(i => i.title !== title);
      localStorage.setItem('fluv1cineList', JSON.stringify(list));
      showToast(`🗑️ "${title}" removido`, 2000);
      if (isListView) loadList();
    }

    function loadList() {
      const list = JSON.parse(localStorage.getItem('fluv1cineList') || '[]');
      els.search.value = '';
      searchActive = false;
      renderPosters(list, true);
      els.sectionTitle.textContent = `Minha Lista (${list.length})`;
      updateHero(list.length ? list[0] : null);
    }

    // ==========================================================================
    // SEARCH
    // ==========================================================================
    function performSearch(query) {
      if (!query) {
        searchActive = false;
        return;
      }
      searchActive = true;
      const filtered = currentItems.filter(item => 
        item.title.toLowerCase().includes(query.toLowerCase())
      );
      renderPosters(filtered, isListView);
      els.sectionTitle.textContent = `Resultados para "${query}" (${filtered.length})`;
    }

    // ==========================================================================
    // NAVIGATION & INIT
    // ==========================================================================
    async function navigate(category) {
      els.search.value = '';
      searchActive = false;
      els.carousel.innerHTML = '<div class="loading">🔄 Carregando...</div>';
      
      const data = await loadContent(category);
      currentCategory = category;
      renderPosters(data.items);
      els.sectionTitle.textContent = data.title;
      updateHero(data.items[0]);
      
      showToast(`📺 ${data.title}`);
    }

    function init() {
      document.querySelectorAll('.nav-item').forEach(btn => {
        btn.onclick = async () => {
          document.querySelectorAll('.nav-item').forEach(b => b.classList.remove('active'));
          btn.classList.add('active');
          
          const cat = btn.dataset.nav;
          if (cat === 'list') {
            loadList();
          } else {
            await navigate(cat);
          }
        };
      });

      els.search.oninput = (e) => performSearch(e.target.value);
      els.search.onblur = () => {
        if (!els.search.value) searchActive = false;
      };

      els.heroPlay.onclick = () => showToast('🎬 Player em desenvolvimento... (demo)');
      els.heroInfo.onclick = () => showToast('ℹ️ Detalhes completos em breve!');

      els.carousel.onwheel = (e) => {
        e.preventDefault();
        els.carousel.scrollBy({ left: e.deltaY * 2, behavior: 'smooth' });
      };

      navigate('home');
      showToast('🎉 Bem-vindo ao Fluv1Cine! Toque longo = ➕ Lista', 4000);
    }

    document.addEventListener('gesturestart', e => e.preventDefault());
    document.addEventListener('gesturechange', e => e.preventDefault());

    document.addEventListener('DOMContentLoaded', init);
  </script>
</body>
</html>
