<html lang="en" class="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0" />
  <title>Curated Archive — Mixed Portrait & Landscape Gallery</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600&family=Playfair+Display:ital,wght@0,500;0,600;1,400&display=swap" rel="stylesheet">
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', 'sans-serif'],
            serif: ['Playfair Display', 'Georgia', 'serif'],
          },
          colors: {
            obsidian: '#0b0c0e',
            charcoal: '#121417',
            slatecard: '#181b20',
            hairline: 'rgba(255, 255, 255, 0.09)',
          }
        }
      }
    };
  </script>
  <style>
    /* Base darkroom styling & custom scrollbars */
    html, body {
      background-color: #0b0c0e;
      color: #f3f4f6;
      -webkit-tap-highlight-color: transparent;
      scroll-behavior: smooth;
    }

    ::-webkit-scrollbar {
      width: 8px;
      height: 8px;
    }
    ::-webkit-scrollbar-track {
      background: #0b0c0e;
    }
    ::-webkit-scrollbar-thumb {
      background: #272b33;
      border-radius: 9999px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #3b414d;
    }

    /* Editorial layout blocks for zero-gap asymmetric sets */
    .set-editorial-flow {
      display: flex;
      flex-direction: column;
      gap: 0.75rem;
      width: 100%;
    }
    @media (min-width: 640px) {
      .set-editorial-flow {
        gap: 1rem;
      }
    }

    .editorial-frame {
      position: relative;
      overflow: hidden;
      border-radius: 1rem;
      background-color: #121417;
      border: 1px solid rgba(255, 255, 255, 0.06);
      box-shadow: 0 12px 36px rgba(0, 0, 0, 0.45);
      transform: translateZ(0);
      transition: border-color 0.3s ease, transform 0.3s ease;
    }
    .editorial-frame:hover {
      border-color: rgba(255, 255, 255, 0.22);
    }
    .editorial-frame img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      display: block;
      transition: transform 0.55s cubic-bezier(0.22, 1, 0.36, 1);
    }
    .editorial-frame:hover img {
      transform: scale(1.018);
    }

    /* Subtle fade-in animation for sequential frames */
    @keyframes cardReveal {
      from {
        opacity: 0;
        transform: translateY(12px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }
    .card-animate {
      animation: cardReveal 0.35s cubic-bezier(0.22, 1, 0.36, 1) both;
    }

    /* Hide horizontal scrollbar on filter pill strip while keeping swipe scroll */
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }

    /* Lightbox image smooth zoom & drag transitions */
    #lightbox-img {
      transition: transform 0.25s cubic-bezier(0.22, 1, 0.36, 1), opacity 0.2s ease;
      user-select: none;
      -webkit-user-select: none;
      touch-action: none;
    }
    #lightbox-img.is-dragging {
      transition: none;
    }
  </style>
</head>
<body class="min-h-screen flex flex-col antialiased selection:bg-amber-400/20 selection:text-amber-200">

  <!-- Top Set Navigation Bar -->
  <header class="sticky top-0 z-30 bg-obsidian/80 backdrop-blur-xl border-b border-hairline/60">
    <div class="max-w-[1600px] mx-auto px-4 sm:px-6 lg:px-8 py-3">
      <div class="flex items-center justify-center">
        <!-- Minimal Set Jump / Filter Pills -->
        <div id="category-pills" class="flex items-center gap-1.5 overflow-x-auto no-scrollbar py-0.5" role="tablist" aria-label="Collection sets">
          <!-- Populated dynamically via JS -->
        </div>
      </div>
    </div>
  </header>

  <!-- Main Gallery Container -->
  <main class="flex-1 max-w-[1600px] w-full mx-auto px-4 sm:px-6 lg:px-8 py-8 sm:py-12">

    <!-- Gallery Container (renders continuous vertical sequential sets) -->
    <section id="gallery-container" aria-label="Image Gallery">
      <!-- Set chapters and sequential frames injected dynamically -->
    </section>

  </main>

  <!-- Minimal Darkroom Footer -->
  <footer class="py-8 px-4 sm:px-6 lg:px-8 text-[11px] text-zinc-600 text-center">
    <span>Click any image to inspect · Arrow keys or swipe to step · Double-tap or pinch to zoom</span>
  </footer>

  <!-- Fullscreen Lightbox Modal -->
  <div
    id="lightbox"
    class="fixed inset-0 z-50 hidden bg-black/95 backdrop-blur-2xl flex flex-col justify-between select-none"
    role="dialog"
    aria-modal="true"
    aria-label="Image Viewer"
  >
    <!-- Top Lightbox Bar (Minimal) -->
    <div class="relative z-20 flex items-center justify-between px-4 sm:px-6 py-4">
      <span id="lb-counter" class="text-xs font-medium tabular-nums text-zinc-400">
        1 / 38
      </span>

      <div class="flex items-center gap-2">
        <!-- Zoom Toggle Button -->
        <button
          id="lb-zoom-btn"
          type="button"
          class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-xl text-xs font-medium bg-white/10 hover:bg-white/20 text-zinc-200 transition cursor-pointer"
          title="Toggle Zoom (Z or Double-tap)"
        >
          <span id="lb-zoom-label">Zoom</span>
        </button>

        <!-- Close Lightbox Button -->
        <button
          id="lb-close-btn"
          type="button"
          class="inline-flex items-center justify-center w-8 h-8 rounded-xl bg-white/10 hover:bg-white/20 text-zinc-200 transition cursor-pointer"
          aria-label="Close viewer"
          title="Close (Esc)"
        >
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
          </svg>
        </button>
      </div>
    </div>

    <!-- Center Stage (Interactive Swipe / Pinch / Pan Canvas) -->
    <div id="lb-stage" class="relative flex-1 flex items-center justify-center overflow-hidden px-2 sm:px-14">
      
      <!-- Desktop Previous Arrow -->
      <button
        id="lb-prev-btn"
        type="button"
        class="hidden sm:flex absolute left-4 z-20 w-10 h-10 rounded-full bg-white/5 hover:bg-white/15 border border-white/10 text-zinc-200 items-center justify-center transition backdrop-blur-md cursor-pointer"
        aria-label="Previous image"
        title="Previous (←)"
      >
        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M15 19l-7-7 7-7" />
        </svg>
      </button>

      <!-- Active Image Wrapper -->
      <div class="w-full h-full flex items-center justify-center">
        <img
          id="lightbox-img"
          src=""
          alt=""
          draggable="false"
          class="max-w-full max-h-[82vh] sm:max-h-[85vh] w-auto h-auto object-contain rounded-lg shadow-[0_24px_80px_rgba(0,0,0,0.9)]"
        />
      </div>

      <!-- Desktop Next Arrow -->
      <button
        id="lb-next-btn"
        type="button"
        class="hidden sm:flex absolute right-4 z-20 w-10 h-10 rounded-full bg-white/5 hover:bg-white/15 border border-white/10 text-zinc-200 items-center justify-center transition backdrop-blur-md cursor-pointer"
        aria-label="Next image"
        title="Next (→)"
      >
        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7" />
        </svg>
      </button>

    </div>

    <!-- Minimal Bottom Filmstrip -->
    <div class="relative z-20 px-4 sm:px-8 pb-4 pt-2">
      <div id="lb-filmstrip" class="max-w-3xl mx-auto flex items-center justify-start sm:justify-center gap-1.5 overflow-x-auto no-scrollbar">
        <!-- Populated dynamically with sequence thumbnails -->
      </div>
    </div>
  </div>

  <script>
    /**
     * ============================================================================
     * 1. YOUR CURATED COLLECTION CONFIGURATION
     * ============================================================================
     * Replace the paths below with your actual image filenames/URLs (e.g.
     * "./images/A1.jpg", "./images/A2.jpg", ..., "./images/E8.jpg"), or leave
     * `GALLERY_IMAGES` empty (`[]`) to preview with the built-in placeholder sets.
     *
     * Each entry can be either:
     *   - A simple path string: "./images/A1.jpg" (Set, sequence, and aspect ratio
     *     are detected automatically from the filename and image dimensions!)
     *   - Or an object: { src: "./images/A1.jpg", width: 1200, height: 1800 }
     */
    const GALLERY_IMAGES = [
      // Example:
      // "./images/A1.jpg",
      // "./images/A2.jpg",
      // "./images/B1.jpg",
    ];

    const DEMO_SETS = [
      { code: 'A', count: 8, paletteIdx: 0 },
      { code: 'B', count: 8, paletteIdx: 1 },
      { code: 'C', count: 8, paletteIdx: 3 },
      { code: 'D', count: 6, paletteIdx: 4 },
      { code: 'E', count: 8, paletteIdx: 2 }
    ];

    /**
     * Extracts { set, seq, badge, category, title } from a filename or path.
     * Examples:
     *   "./images/A1.jpg" -> set: "A", seq: 1,  category: "Set A"
     *   "A10.png"         -> set: "A", seq: 10, category: "Set A"
     *   "SetB_04.jpg"     -> set: "B", seq: 4,  category: "Set B"
     */
    function parseSetAndSequence(filePathOrName) {
      const fileName = String(filePathOrName || '').split('/').pop().split('\\').pop();
      const baseName = fileName.replace(/\.[^/.]+$/, '').trim();

      const match = baseName.match(/^(?:set[\s_-]*)?([a-zA-Z]{1,4})[\s_-]*(\d+)(?:[\s_-]+(.*))?$/i);

      if (match) {
        const setCode = match[1].toUpperCase();
        const seqNum = parseInt(match[2], 10);
        const paddedSeq = String(seqNum).padStart(2, '0');
        return {
          hasSequence: true,
          set: setCode,
          seq: seqNum,
          badge: `${setCode} · ${paddedSeq}`,
          category: `Set ${setCode}`,
          title: `${setCode}${seqNum}`
        };
      }

      return {
        hasSequence: false,
        set: 'OTHER',
        seq: Number.MAX_SAFE_INTEGER,
        badge: 'Archive',
        category: 'Collection',
        title: baseName || 'Frame'
      };
    }

    /**
     * Natural comparator:
     * 1. Sequenced items come before unsequenced items
     * 2. Alphabetical by `set` (A before B, AA after Z or standard localeCompare)
     * 3. Numeric ascending by `seq` (A2 before A10)
     * 4. Natural numeric filename tie-breaker
     */
    function compareGalleryItems(a, b) {
      if (a.hasSequence && !b.hasSequence) return -1;
      if (!a.hasSequence && b.hasSequence) return 1;

      if (a.hasSequence && b.hasSequence) {
        if (a.set !== b.set) {
          return a.set.localeCompare(b.set, undefined, { sensitivity: 'base' });
        }
        if (a.seq !== b.seq) {
          return a.seq - b.seq;
        }
      }

      return (a.fileName || a.title).localeCompare(b.fileName || b.title, undefined, {
        numeric: true,
        sensitivity: 'base'
      });
    }

    // Curated aspect ratios mixing standard portrait (2:3, 3:4, 4:5, 9:16)
    // and landscape (3:2, 4:3, 16:9, 21:9) formats
    const ASPECT_PRESETS = [
      { w: 900, h: 1200, ratioLabel: '3:4', orientation: 'portrait' },
      { w: 1440, h: 960, ratioLabel: '3:2', orientation: 'landscape' },
      { w: 880, h: 1320, ratioLabel: '2:3', orientation: 'portrait' },
      { w: 1600, h: 900, ratioLabel: '16:9', orientation: 'landscape' },
      { w: 960, h: 1200, ratioLabel: '4:5', orientation: 'portrait' },
      { w: 1280, h: 960, ratioLabel: '4:3', orientation: 'landscape' },
      { w: 810, h: 1440, ratioLabel: '9:16', orientation: 'portrait' },
      { w: 1680, h: 840, ratioLabel: '2:1', orientation: 'landscape' }
    ];

    const PALETTES = [
      { bg1: '#1b263b', bg2: '#0d1b2a', accent: '#e0a96d', sub: '#778da9', style: 'horizon' },
      { bg1: '#2b1d2e', bg2: '#140d17', accent: '#f28482', sub: '#84a59d', style: 'portrait_arch' },
      { bg1: '#182825', bg2: '#0c1412', accent: '#80ed99', sub: '#57cc99', style: 'botanical' },
      { bg1: '#272324', bg2: '#121011', accent: '#f6bd60', sub: '#f5cac3', style: 'geometry' },
      { bg1: '#101935', bg2: '#070b19', accent: '#56cfe1', sub: '#72efdd', style: 'nocturne' }
    ];

    /**
     * Generates crisp procedural canvas artwork data URLs at authentic portrait
     * and landscape dimensions stamped with the Set + Sequence code (e.g. A1, B4).
     */
    function createDemoArtworkDataUrl(globalIdx, codeLabel, preset, palette) {
      const scale = 0.5;
      const w = Math.round(preset.w * scale);
      const h = Math.round(preset.h * scale);

      const canvas = document.createElement('canvas');
      canvas.width = w;
      canvas.height = h;
      const ctx = canvas.getContext('2d');

      const grad = ctx.createLinearGradient(0, 0, w * 0.35, h);
      grad.addColorStop(0, palette.bg1);
      grad.addColorStop(1, palette.bg2);
      ctx.fillStyle = grad;
      ctx.fillRect(0, 0, w, h);

      let seed = (globalIdx + 1) * 9301 + 49297;
      const rand = () => {
        seed = (seed * 16807) % 2147483647;
        return (seed - 1) / 2147483646;
      };

      ctx.save();
      if (palette.style === 'horizon') {
        const horizonY = h * (0.48 + (rand() - 0.5) * 0.16);
        ctx.beginPath();
        ctx.arc(w * (0.3 + rand() * 0.4), horizonY - h * 0.1, Math.min(w, h) * 0.11, 0, Math.PI * 2);
        ctx.fillStyle = palette.accent + 'cc';
        ctx.fill();

        for (let layer = 0; layer < 3; layer++) {
          ctx.beginPath();
          ctx.moveTo(0, h);
          const base = horizonY + layer * (h * 0.08);
          for (let x = 0; x <= w; x += w / 10) {
            const offset = Math.sin(x * 0.008 + globalIdx + layer * 1.7) * (h * 0.045);
            ctx.lineTo(x, base + offset);
          }
          ctx.lineTo(w, h);
          ctx.closePath();
          ctx.fillStyle = layer === 2 ? '#090b0e' : palette.sub + (layer === 0 ? '33' : '22');
          ctx.fill();
        }
      } else if (palette.style === 'portrait_arch') {
        const archW = w * 0.56;
        const archH = h * 0.68;
        const archX = (w - archW) / 2;
        const archY = h * 0.16;

        ctx.beginPath();
        ctx.arc(w / 2, archY + archW / 2, archW / 2, Math.PI, 0);
        ctx.lineTo(archX + archW, archY + archH);
        ctx.lineTo(archX, archY + archH);
        ctx.closePath();
        ctx.fillStyle = palette.accent + '28';
        ctx.fill();
        ctx.lineWidth = 1.5;
        ctx.strokeStyle = palette.accent + '66';
        ctx.stroke();

        ctx.beginPath();
        ctx.arc(w / 2, h * 0.43, Math.min(w, h) * 0.095, 0, Math.PI * 2);
        ctx.fillStyle = palette.accent + 'bb';
        ctx.fill();

        ctx.beginPath();
        ctx.ellipse(w / 2, h * 0.72, archW * 0.36, h * 0.18, 0, Math.PI, 0);
        ctx.fillStyle = palette.sub + '66';
        ctx.fill();
      } else if (palette.style === 'geometry') {
        ctx.fillStyle = palette.accent + '22';
        ctx.beginPath();
        ctx.moveTo(w * 0.15, 0);
        ctx.lineTo(w * 0.85, 0);
        ctx.lineTo(w * 0.55, h);
        ctx.lineTo(0, h * 0.75);
        ctx.closePath();
        ctx.fill();

        ctx.strokeStyle = palette.accent + '88';
        ctx.lineWidth = 1.5;
        ctx.strokeRect(w * 0.18, h * 0.18, w * 0.64, h * 0.64);

        ctx.beginPath();
        ctx.moveTo(w * 0.18, h * 0.82);
        ctx.lineTo(w * 0.82, h * 0.18);
        ctx.strokeStyle = palette.sub + '77';
        ctx.stroke();
      } else {
        for (let i = 0; i < 18; i++) {
          const bx = rand() * w;
          const by = rand() * h * 0.65;
          const r = 4 + rand() * 24;
          const glow = ctx.createRadialGradient(bx, by, 1, bx, by, r);
          glow.addColorStop(0, (i % 2 === 0 ? palette.accent : palette.sub) + 'aa');
          glow.addColorStop(1, 'transparent');
          ctx.fillStyle = glow;
          ctx.beginPath();
          ctx.arc(bx, by, r, 0, Math.PI * 2);
          ctx.fill();
        }
        ctx.strokeStyle = palette.accent + '44';
        ctx.lineWidth = 1.5;
        for (let y = h * 0.68; y < h * 0.94; y += 9) {
          ctx.beginPath();
          const lineW = w * (0.2 + rand() * 0.5);
          const startX = (w - lineW) * rand();
          ctx.moveTo(startX, y);
          ctx.lineTo(startX + lineW, y);
          ctx.stroke();
        }
      }
      ctx.restore();

      ctx.strokeStyle = 'rgba(255,255,255,0.08)';
      ctx.lineWidth = 1;
      ctx.strokeRect(12, 12, w - 24, h - 24);

      return canvas.toDataURL('image/jpeg', 0.88);
    }

    function buildDemoCollection() {
      const items = [];
      let globalIdx = 0;

      for (const setDef of DEMO_SETS) {
        for (let seq = 1; seq <= setDef.count; seq++) {
          const fileName = `${setDef.code}${seq}.jpg`;
          const parsed = parseSetAndSequence(fileName);
          // Give Set B, C, E portrait-heavy rhythms and Set A, D landscape/mixed rhythms for preview
          const isPortraitSet = ['B', 'C', 'E'].includes(setDef.code);
          const portraitPresets = ASPECT_PRESETS.filter(p => p.orientation === 'portrait');
          const landscapePresets = ASPECT_PRESETS.filter(p => p.orientation === 'landscape');
          const preset = isPortraitSet
            ? portraitPresets[(globalIdx + seq) % portraitPresets.length]
            : (setDef.code === 'A'
                ? landscapePresets[(globalIdx + seq) % landscapePresets.length]
                : ASPECT_PRESETS[(globalIdx + seq) % ASPECT_PRESETS.length]);
          const palette = PALETTES[setDef.paletteIdx];

          items.push({
            id: `demo-${setDef.code}${seq}`,
            fileName,
            hasSequence: parsed.hasSequence,
            set: parsed.set,
            seq: parsed.seq,
            badge: parsed.badge,
            category: parsed.category,
            title: `${setDef.code}${seq}`,
            orientation: preset.orientation,
            width: preset.w,
            height: preset.h,
            ratioLabel: preset.ratioLabel,
            src: createDemoArtworkDataUrl(globalIdx, `${setDef.code}${seq}`, preset, palette)
          });
          globalIdx++;
        }
      }

      return items.sort(compareGalleryItems);
    }

    /**
     * ============================================================================
     * 2. APPLICATION STATE
     * ============================================================================
     */
    const state = {
      allItems: [],
      filteredItems: [],
      activeCategory: 'All',
      setBlueprints: new Map(),
      lightboxIndex: -1,
      isZoomed: false,
      panX: 0,
      panY: 0,
      scale: 1
    };

    /**
     * ============================================================================
     * 3. DOM REFERENCES
     * ============================================================================
     */
    const els = {
      galleryContainer: document.getElementById('gallery-container'),
      categoryPills: document.getElementById('category-pills'),

      // Lightbox
      lightbox: document.getElementById('lightbox'),
      lbStage: document.getElementById('lb-stage'),
      lbImg: document.getElementById('lightbox-img'),
      lbCounter: document.getElementById('lb-counter'),
      lbZoomBtn: document.getElementById('lb-zoom-btn'),
      lbZoomLabel: document.getElementById('lb-zoom-label'),
      lbCloseBtn: document.getElementById('lb-close-btn'),
      lbPrevBtn: document.getElementById('lb-prev-btn'),
      lbNextBtn: document.getElementById('lb-next-btn'),
      lbFilmstrip: document.getElementById('lb-filmstrip')
    };

    /**
     * ============================================================================
     * 4. ASYMMETRIC EDITORIAL BLUEPRINTS & MINIMAL SEQUENTIAL RENDERING
     * ============================================================================
     */
    function computeAspectRatioLabel(w, h) {
      if (!w || !h) return '';
      const gcd = (a, b) => (b === 0 ? a : gcd(b, a % b));
      const divisor = gcd(w, h);
      const rw = Math.round(w / divisor);
      const rh = Math.round(h / divisor);
      if (rw <= 21 && rh <= 21) return `${rw}:${rh}`;
      return (w / h).toFixed(2) + ':1';
    }

    /**
     * Builds zero-gap editorial row blueprints for each Set while strictly
     * preserving the exact sequence order (A1 -> A2 -> A3...):
     *   - Portrait Sets: Mixes asymmetric 3-up blocks (1 tall hero on left or right
     *     paired with 2 half-height portrait frames stacked vertically on the opposite side)
     *     so both stacked portrait frames keep their true portrait proportions and match
     *     the exact height of the big portrait frame next to them.
     *   - Landscape Sets: Alternates wide 2-up diptychs, full-bleed cinematic heroes,
     *     and 3-up filmstrips so every row aligns flush edge-to-edge with zero dead space.
     *   - Mixed Sets: Uses proportional aspect-ratio justified rows so portrait and
     *     landscape frames share the exact same row height cleanly.
     *   - Explicit Set overrides:
     *       * Set B: Only the very last image is full-size
     *       * Set C: The very last image is full-size
     *       * Set E: The very last image is full-size
     */
    function buildSetRowsForSlice(sliceItems, setMode, options = {}) {
      const n = sliceItems.length;
      const rows = [];
      if (n === 0) return rows;

      let cursor = 0;

      if (setMode === 'portrait') {
        const targetTriplets = options.maxTriplets !== undefined
          ? options.maxTriplets
          : (n >= 12 ? 3 : n >= 7 ? 2 : n >= 4 ? 1 : 0);
        let tripletsPlaced = 0;
        let flipSide = Math.random() > 0.5;

        while (cursor < n) {
          const rem = n - cursor;
          const canPlaceTriplet = rem >= 3 && rem !== 4 && tripletsPlaced < targetTriplets;

          if (canPlaceTriplet && (cursor > 0 || n <= 5 || Math.random() > 0.35)) {
            rows.push({
              type: flipSide ? 'portrait-hero-right' : 'portrait-hero-left',
              ids: [sliceItems[cursor].id, sliceItems[cursor + 1].id, sliceItems[cursor + 2].id]
            });
            cursor += 3;
            tripletsPlaced++;
            flipSide = !flipSide;
          } else if (rem === 4) {
            rows.push({ type: 'portrait-pair', ids: [sliceItems[cursor].id, sliceItems[cursor + 1].id] });
            rows.push({ type: 'portrait-pair', ids: [sliceItems[cursor + 2].id, sliceItems[cursor + 3].id] });
            cursor += 4;
          } else if (rem >= 3) {
            rows.push({
              type: 'portrait-trio',
              ids: [sliceItems[cursor].id, sliceItems[cursor + 1].id, sliceItems[cursor + 2].id]
            });
            cursor += 3;
          } else if (rem === 2) {
            rows.push({ type: 'portrait-pair', ids: [sliceItems[cursor].id, sliceItems[cursor + 1].id] });
            cursor += 2;
          } else {
            rows.push({ type: 'portrait-single', ids: [sliceItems[cursor].id] });
            cursor += 1;
          }
        }
      } else if (setMode === 'landscape') {
        const targetHeroes = options.maxHeroes !== undefined
          ? options.maxHeroes
          : (n >= 12 ? 3 : n >= 7 ? 2 : n >= 3 ? 1 : 0);
        let heroesPlaced = 0;

        while (cursor < n) {
          const rem = n - cursor;
          const shouldPlaceHero =
            heroesPlaced < targetHeroes &&
            rem !== 2 &&
            (cursor === 0 || cursor >= Math.floor(n * 0.45));

          if (shouldPlaceHero) {
            rows.push({ type: 'landscape-hero', ids: [sliceItems[cursor].id] });
            cursor += 1;
            heroesPlaced++;
          } else if (rem === 3 && n >= 6) {
            rows.push({
              type: 'landscape-trio',
              ids: [sliceItems[cursor].id, sliceItems[cursor + 1].id, sliceItems[cursor + 2].id]
            });
            cursor += 3;
          } else if (rem >= 2) {
            rows.push({ type: 'landscape-pair', ids: [sliceItems[cursor].id, sliceItems[cursor + 1].id] });
            cursor += 2;
          } else {
            rows.push({ type: 'landscape-hero', ids: [sliceItems[cursor].id] });
            cursor += 1;
          }
        }
      } else {
        while (cursor < n) {
          const rem = n - cursor;
          if (rem === 1) {
            rows.push({ type: 'justified-row', ids: [sliceItems[cursor].id] });
            cursor += 1;
          } else if (rem === 4) {
            rows.push({ type: 'justified-row', ids: [sliceItems[cursor].id, sliceItems[cursor + 1].id] });
            rows.push({ type: 'justified-row', ids: [sliceItems[cursor + 2].id, sliceItems[cursor + 3].id] });
            cursor += 4;
          } else if (rem >= 3 && (rem % 3 === 0 || rem >= 5)) {
            rows.push({
              type: 'justified-row',
              ids: [sliceItems[cursor].id, sliceItems[cursor + 1].id, sliceItems[cursor + 2].id]
            });
            cursor += 3;
          } else {
            rows.push({ type: 'justified-row', ids: [sliceItems[cursor].id, sliceItems[cursor + 1].id] });
            cursor += 2;
          }
        }
      }

      return rows;
    }

    function buildEditorialBlueprints(items) {
      const blueprints = new Map();
      const setGroups = new Map();

      items.forEach(item => {
        const key = item.category || 'Unsequenced';
        if (!setGroups.has(key)) setGroups.set(key, []);
        setGroups.get(key).push(item);
      });

      setGroups.forEach((groupItems, key) => {
        const n = groupItems.length;
        const setCode = (groupItems[0]?.set || '').toUpperCase();
        const portraitCount = groupItems.filter(i => i.orientation === 'portrait').length;
        const portraitRatio = n > 0 ? portraitCount / n : 0;
        const setMode = portraitRatio >= 0.7 ? 'portrait' : portraitRatio <= 0.3 ? 'landscape' : 'mixed';

        // Set B: ONLY the very last image is full-size (no mid-set heroes/triplets)
        // Set C & Set E: The very last image is full-size
        if ((setCode === 'B' || setCode === 'C' || setCode === 'E') && n > 0) {
          const lastItem = groupItems[n - 1];
          const leadingItems = groupItems.slice(0, n - 1);
          const leadingOptions = setCode === 'B'
            ? { maxTriplets: 0, maxHeroes: 0 }
            : {};

          const rows = buildSetRowsForSlice(leadingItems, setMode, leadingOptions);
          rows.push({ type: 'full-size-finale', ids: [lastItem.id] });
          blueprints.set(key, rows);
          return;
        }

        blueprints.set(key, buildSetRowsForSlice(groupItems, setMode));
      });

      state.setBlueprints = blueprints;
    }

    /**
     * Randomly selects full-size featured frames per Set based on Set size:
     *   - Small set (2–6 images):  1 full-size image
     *   - Medium set (7–11 images): 2 well-spaced full-size images
     *   - Large set (12+ images):  3 well-spaced full-size images
     */
    function assignFeaturedFramesPerSet(items) {
      const featured = new Set();
      const setGroups = new Map();

      items.forEach(item => {
        const key = item.category || 'Unsequenced';
        if (!setGroups.has(key)) setGroups.set(key, []);
        setGroups.get(key).push(item);
      });

      setGroups.forEach(groupItems => {
        const n = groupItems.length;
        if (n < 2) return;

        let targetCount = 1;
        if (n >= 12) targetCount = 3;
        else if (n >= 7) targetCount = 2;

        // Divide the set into `targetCount` segments and pick a random index within each segment
        // so featured full-size frames feel balanced and never cluster awkwardly
        const segSize = n / targetCount;
        for (let s = 0; s < targetCount; s++) {
          const start = Math.floor(s * segSize);
          const end = Math.max(start + 1, Math.floor((s + 1) * segSize));
          const chosenIdx = start + Math.floor(Math.random() * (end - start));
          if (groupItems[chosenIdx]) {
            featured.add(groupItems[chosenIdx].id);
          }
        }
      });

      state.featuredIds = featured;
    }

    function renderCategoryPills() {
      const categories = ['All'];
      for (const item of state.allItems) {
        if (item.category && !categories.includes(item.category)) {
          categories.push(item.category);
        }
      }

      if (!categories.includes(state.activeCategory)) {
        state.activeCategory = 'All';
      }

      els.categoryPills.innerHTML = categories.map(cat => {
        const isActive = cat === state.activeCategory;
        const label = cat === 'All' ? 'All' : cat;

        return `
          <button
            type="button"
            data-category="${escapeHtml(cat)}"
            class="cat-pill shrink-0 px-3 py-1 rounded-xl text-xs font-medium transition cursor-pointer ${
              isActive
                ? 'bg-zinc-100 text-zinc-950'
                : 'text-zinc-400 hover:text-zinc-100 hover:bg-white/5'
            }"
          >
            ${escapeHtml(label)}
          </button>
        `;
      }).join('');

      els.categoryPills.querySelectorAll('.cat-pill').forEach(btn => {
        btn.addEventListener('click', () => {
          const chosen = btn.getAttribute('data-category');
          if (chosen === 'All') {
            state.activeCategory = 'All';
            renderCategoryPills();
            applyFilters();
            window.scrollTo({ top: 0, behavior: 'smooth' });
          } else if (state.activeCategory === 'All') {
            const sectionEl = document.getElementById(`set-section-${chosen.replace(/\s+/g, '-')}`);
            if (sectionEl) {
              const headerOffset = 72;
              const y = sectionEl.getBoundingClientRect().top + window.scrollY - headerOffset;
              window.scrollTo({ top: Math.max(0, y), behavior: 'smooth' });
              highlightActivePill(chosen);
              return;
            }
            state.activeCategory = chosen;
            renderCategoryPills();
            applyFilters();
          } else {
            state.activeCategory = chosen;
            renderCategoryPills();
            applyFilters();
            window.scrollTo({ top: 0, behavior: 'smooth' });
          }
        });
      });
    }

    function highlightActivePill(activeCatName) {
      els.categoryPills.querySelectorAll('.cat-pill').forEach(btn => {
        const cat = btn.getAttribute('data-category');
        const isCurrent = cat === activeCatName && state.activeCategory === 'All';
        btn.classList.toggle('text-zinc-100', isCurrent);
        btn.classList.toggle('bg-white/10', isCurrent);
      });
    }

    function applyFilters() {
      state.filteredItems = state.allItems.filter(item => {
        return state.activeCategory === 'All' || item.category === state.activeCategory;
      });

      buildEditorialBlueprints(state.filteredItems);
      renderGalleryView();
    }

    function renderFrameCard(entry, animIdx, extraClasses = '', inlineStyle = '') {
      const { item, filteredIdx } = entry;
      return `
        <article
          class="editorial-frame card-animate group cursor-zoom-in ${extraClasses}"
          style="animation-delay: ${Math.min(animIdx * 18, 220)}ms; ${inlineStyle}"
          data-index="${filteredIdx}"
          data-set-cat="${escapeHtml(item.category)}"
          tabindex="0"
          role="button"
          aria-label="Inspect image"
        >
          <img
            src="${item.src}"
            alt=""
            loading="lazy"
            decoding="async"
          />
        </article>
      `;
    }

    function renderEditorialRow(row, entryById, animOffset) {
      const entries = row.ids.map(id => entryById.get(id)).filter(Boolean);
      if (entries.length === 0) return '';

      // 1. Portrait Asymmetric 3-Up: Big Portrait on Left + Two Half-Height Stacked Portraits on Right
      // Mathematically, 2 stacked portrait cards of the same aspect ratio have half the width of 1 big
      // portrait card, so a 2:1 column split (8 cols + 4 cols, or 2fr : 1fr) makes the height of the
      // two stacked portrait photos match the exact height of the larger portrait photo beside them.
      if (row.type === 'portrait-hero-left' && entries.length === 3) {
        const heroRatio = (entries[0].item.width && entries[0].item.height)
          ? `${entries[0].item.width} / ${entries[0].item.height}`
          : '3 / 4';
        const subRatio1 = (entries[1].item.width && entries[1].item.height)
          ? `${entries[1].item.width} / ${entries[1].item.height}`
          : '3 / 4';
        const subRatio2 = (entries[2].item.width && entries[2].item.height)
          ? `${entries[2].item.width} / ${entries[2].item.height}`
          : '3 / 4';

        return `
          <div class="grid grid-cols-1 sm:grid-cols-12 gap-3 sm:gap-4 items-stretch">
            <div class="sm:col-span-8">
              ${renderFrameCard(entries[0], animOffset, 'h-full', `aspect-ratio: ${heroRatio};`)}
            </div>
            <div class="sm:col-span-4 grid grid-cols-2 sm:grid-cols-1 sm:grid-rows-2 gap-3 sm:gap-4">
              ${renderFrameCard(entries[1], animOffset + 1, 'h-full', `aspect-ratio: ${subRatio1};`)}
              ${renderFrameCard(entries[2], animOffset + 2, 'h-full', `aspect-ratio: ${subRatio2};`)}
            </div>
          </div>
        `;
      }

      // 2. Portrait Asymmetric 3-Up: Two Half-Height Stacked Portraits on Left + Big Portrait on Right
      if (row.type === 'portrait-hero-right' && entries.length === 3) {
        const subRatio1 = (entries[0].item.width && entries[0].item.height)
          ? `${entries[0].item.width} / ${entries[0].item.height}`
          : '3 / 4';
        const subRatio2 = (entries[1].item.width && entries[1].item.height)
          ? `${entries[1].item.width} / ${entries[1].item.height}`
          : '3 / 4';
        const heroRatio = (entries[2].item.width && entries[2].item.height)
          ? `${entries[2].item.width} / ${entries[2].item.height}`
          : '3 / 4';

        return `
          <div class="grid grid-cols-1 sm:grid-cols-12 gap-3 sm:gap-4 items-stretch">
            <div class="sm:col-span-4 grid grid-cols-2 sm:grid-cols-1 sm:grid-rows-2 gap-3 sm:gap-4 order-2 sm:order-1">
              ${renderFrameCard(entries[0], animOffset, 'h-full', `aspect-ratio: ${subRatio1};`)}
              ${renderFrameCard(entries[1], animOffset + 1, 'h-full', `aspect-ratio: ${subRatio2};`)}
            </div>
            <div class="sm:col-span-8 order-1 sm:order-2">
              ${renderFrameCard(entries[2], animOffset + 2, 'h-full', `aspect-ratio: ${heroRatio};`)}
            </div>
          </div>
        `;
      }

      // 3. Portrait 3-Across Balanced Row
      if (row.type === 'portrait-trio') {
        return `
          <div class="grid grid-cols-1 sm:grid-cols-3 gap-3 sm:gap-4">
            ${entries.map((e, i) => renderFrameCard(e, animOffset + i, 'aspect-[3/4]')).join('')}
          </div>
        `;
      }

      // 4. Portrait 2-Across Diptych
      if (row.type === 'portrait-pair') {
        return `
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 sm:gap-4">
            ${entries.map((e, i) => renderFrameCard(e, animOffset + i, 'aspect-[3/4]')).join('')}
          </div>
        `;
      }

      // 5. Portrait Single Centered Hero
      if (row.type === 'portrait-single') {
        return `
          <div class="max-w-xl mx-auto w-full">
            ${renderFrameCard(entries[0], animOffset, 'aspect-[3/4]')}
          </div>
        `;
      }

      // 6. Full-Size Finale (Full width of the gallery container, preserving true aspect ratio)
      if (row.type === 'full-size-finale') {
        const ratio = entries[0].item.width && entries[0].item.height
          ? `${entries[0].item.width} / ${entries[0].item.height}`
          : '3 / 4';
        return `
          <div class="w-full">
            ${renderFrameCard(entries[0], animOffset, 'w-full', `aspect-ratio: ${ratio};`)}
          </div>
        `;
      }

      // 7. Landscape Full-Width Panoramic Hero
      if (row.type === 'landscape-hero') {
        const ratio = entries[0].item.width && entries[0].item.height
          ? `${entries[0].item.width} / ${entries[0].item.height}`
          : '16 / 9';
        return `
          <div class="w-full">
            ${renderFrameCard(entries[0], animOffset, 'max-h-[82vh]', `aspect-ratio: ${ratio};`)}
          </div>
        `;
      }

      // 7. Landscape 2-Up Edge-to-Edge Diptych
      if (row.type === 'landscape-pair') {
        return `
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 sm:gap-4">
            ${entries.map((e, i) => renderFrameCard(e, animOffset + i, 'aspect-[3/2]')).join('')}
          </div>
        `;
      }

      // 8. Landscape 3-Up Filmstrip Row
      if (row.type === 'landscape-trio') {
        return `
          <div class="grid grid-cols-1 sm:grid-cols-3 gap-3 sm:gap-4">
            ${entries.map((e, i) => renderFrameCard(e, animOffset + i, 'aspect-[3/2]')).join('')}
          </div>
        `;
      }

      // 9. Mixed Orientation Justified Row (equal height across portrait & landscape in the same row)
      if (entries.length === 1) {
        const ratio = entries[0].item.width && entries[0].item.height
          ? `${entries[0].item.width} / ${entries[0].item.height}`
          : '4 / 3';
        return `
          <div class="max-w-3xl mx-auto w-full">
            ${renderFrameCard(entries[0], animOffset, 'max-h-[80vh]', `aspect-ratio: ${ratio};`)}
          </div>
        `;
      }

      return `
        <div class="flex flex-col sm:flex-row gap-3 sm:gap-4">
          ${entries.map((e, i) => {
            const ar = (e.item.width && e.item.height) ? (e.item.width / e.item.height) : 1;
            return renderFrameCard(
              e,
              animOffset + i,
              'w-full sm:w-auto',
              `flex: ${ar.toFixed(4)} 1 0%; aspect-ratio: ${e.item.width || 4} / ${e.item.height || 3};`
            );
          }).join('')}
        </div>
      `;
    }

    function renderGalleryView() {
      const items = state.filteredItems;
      const total = items.length;

      if (total === 0) {
        els.galleryContainer.innerHTML = '';
        return;
      }

      // Group filtered items strictly in Set order (A -> B -> C -> D...)
      const groups = [];
      const groupMap = new Map();
      const entryById = new Map();

      items.forEach((item, filteredIdx) => {
        const key = item.category || 'Unsequenced';
        if (!groupMap.has(key)) {
          const grp = { category: key, set: item.set, entries: [] };
          groupMap.set(key, grp);
          groups.push(grp);
        }
        const entry = { item, filteredIdx };
        groupMap.get(key).entries.push(entry);
        entryById.set(item.id, entry);
      });

      els.galleryContainer.innerHTML = `
        <div class="max-w-6xl mx-auto">
          ${groups.map((grp, groupIdx) => {
            const sectionId = `set-section-${grp.category.replace(/\s+/g, '-')}`;
            const rows = state.setBlueprints.get(grp.category) || [];
            let animCounter = 0;

            return `
              <section id="${escapeHtml(sectionId)}" data-set-section="${escapeHtml(grp.category)}" class="${groupIdx > 0 ? 'mt-20 pt-20 border-t border-white/[0.08]' : ''}">
                <div class="set-editorial-flow">
                  ${rows.map(row => {
                    const html = renderEditorialRow(row, entryById, animCounter);
                    animCounter += row.ids.length;
                    return html;
                  }).join('')}
                </div>
              </section>
            `;
          }).join('')}
        </div>
      `;

      // Attach click & keyboard handlers to every frame
      els.galleryContainer.querySelectorAll('.editorial-frame').forEach(card => {
        const openHandler = () => {
          const index = parseInt(card.getAttribute('data-index'), 10);
          openLightbox(index);
        };
        card.addEventListener('click', openHandler);
        card.addEventListener('keydown', (e) => {
          if (e.key === 'Enter' || e.key === ' ') {
            e.preventDefault();
            openHandler();
          }
        });
      });
    }

    // Track active Set pill silently as user scrolls
    let scrollSpyTicking = false;
    function updateScrollSpyOnScroll() {
      if (scrollSpyTicking) return;
      scrollSpyTicking = true;
      window.requestAnimationFrame(() => {
        scrollSpyTicking = false;
        const frames = els.galleryContainer.querySelectorAll('.editorial-frame');
        if (!frames.length) return;

        const targetY = window.innerHeight * 0.38;
        let closestFrame = frames[0];
        let minDistance = Infinity;

        frames.forEach(frame => {
          const rect = frame.getBoundingClientRect();
          const frameCenter = rect.top + rect.height / 2;
          const dist = Math.abs(frameCenter - targetY);
          if (dist < minDistance) {
            minDistance = dist;
            closestFrame = frame;
          }
        });

        if (closestFrame) {
          const setCat = closestFrame.getAttribute('data-set-cat');
          if (setCat) highlightActivePill(setCat);
        }
      });
    }
    window.addEventListener('scroll', updateScrollSpyOnScroll, { passive: true });

    /**
     * ============================================================================
     * 5. FULLSCREEN LIGHTBOX VIEWER (SWIPE, PINCH/DOUBLE-TAP ZOOM, KEYBOARD)
     * ============================================================================
     */
    function applyImageTransform() {
      els.lbImg.style.transform = `translate3d(${state.panX}px, ${state.panY}px, 0) scale(${state.scale})`;
    }

    function resetZoom() {
      state.isZoomed = false;
      state.scale = 1;
      state.panX = 0;
      state.panY = 0;
      els.lbImg.style.cursor = 'zoom-in';
      els.lbZoomLabel.textContent = 'Zoom';
      applyImageTransform();
    }

    function toggleZoom(targetScale = 2.2) {
      if (state.isZoomed || state.scale > 1.05) {
        resetZoom();
      } else {
        state.isZoomed = true;
        state.scale = targetScale;
        state.panX = 0;
        state.panY = 0;
        els.lbImg.style.cursor = 'grab';
        els.lbZoomLabel.textContent = `${Math.round(targetScale * 100)}%`;
        applyImageTransform();
      }
    }

    function renderLightboxFilmstrip(activeIndex) {
      if (!els.lbFilmstrip) return;
      els.lbFilmstrip.innerHTML = state.filteredItems.map((item, idx) => {
        const isCurrent = idx === activeIndex;
        return `
          <button
            type="button"
            data-film-idx="${idx}"
            class="film-thumb shrink-0 p-0.5 rounded-lg border transition cursor-pointer ${
              isCurrent
                ? 'border-white scale-105 opacity-100'
                : 'border-transparent opacity-45 hover:opacity-85'
            }"
            aria-label="Frame ${idx + 1}"
          >
            <img src="${item.src}" alt="" class="w-8 h-8 object-cover rounded-md bg-zinc-900" />
          </button>
        `;
      }).join('');

      els.lbFilmstrip.querySelectorAll('.film-thumb').forEach(btn => {
        btn.addEventListener('click', (e) => {
          e.stopPropagation();
          const targetIdx = parseInt(btn.getAttribute('data-film-idx'), 10);
          openLightbox(targetIdx);
        });
      });

      const activeThumb = els.lbFilmstrip.querySelector(`[data-film-idx="${activeIndex}"]`);
      if (activeThumb) {
        activeThumb.scrollIntoView({ behavior: 'smooth', block: 'nearest', inline: 'center' });
      }
    }

    function openLightbox(index) {
      if (index < 0 || index >= state.filteredItems.length) return;
      state.lightboxIndex = index;
      resetZoom();

      const item = state.filteredItems[index];

      els.lbImg.src = item.src;
      els.lbImg.alt = '';
      els.lbCounter.textContent = `${index + 1} / ${state.filteredItems.length}`;

      renderLightboxFilmstrip(index);

      els.lightbox.classList.remove('hidden');
      document.body.style.overflow = 'hidden';
    }

    function closeLightbox() {
      els.lightbox.classList.add('hidden');
      document.body.style.overflow = '';
      state.lightboxIndex = -1;
      resetZoom();
    }

    function stepLightbox(delta) {
      if (state.filteredItems.length === 0) return;
      const total = state.filteredItems.length;
      const nextIndex = (state.lightboxIndex + delta + total) % total;
      openLightbox(nextIndex);
    }

    // Touch swipe, pinch-to-zoom, double-tap & desktop pan setup
    (function setupLightboxGestures() {
      let touchStartX = 0;
      let touchStartY = 0;
      let startPanX = 0;
      let startPanY = 0;
      let isDragging = false;
      let initialPinchDist = 0;
      let initialPinchScale = 1;
      let lastTapTime = 0;

      const getDistance = (t1, t2) => Math.hypot(t2.clientX - t1.clientX, t2.clientY - t1.clientY);

      els.lbStage.addEventListener('touchstart', (e) => {
        if (e.touches.length === 2) {
          initialPinchDist = getDistance(e.touches[0], e.touches[1]);
          initialPinchScale = state.scale;
          els.lbImg.classList.add('is-dragging');
        } else if (e.touches.length === 1) {
          const now = Date.now();
          if (now - lastTapTime < 280) {
            // Double-tap zoom toggle on mobile
            e.preventDefault();
            toggleZoom(2.3);
            lastTapTime = 0;
            return;
          }
          lastTapTime = now;

          touchStartX = e.touches[0].clientX;
          touchStartY = e.touches[0].clientY;
          startPanX = state.panX;
          startPanY = state.panY;
          isDragging = true;
          els.lbImg.classList.add('is-dragging');
        }
      }, { passive: false });

      // Touch Move (Pinch zoom, Pan when zoomed, or Horizontal Swipe preview)
      els.lbStage.addEventListener('touchmove', (e) => {
        if (e.touches.length === 2 && initialPinchDist > 0) {
          e.preventDefault();
          const dist = getDistance(e.touches[0], e.touches[1]);
          const nextScale = Math.min(Math.max(1, initialPinchScale * (dist / initialPinchDist)), 4);
          state.scale = nextScale;
          state.isZoomed = nextScale > 1.05;
          if (!state.isZoomed) {
            state.panX = 0;
            state.panY = 0;
          }
          els.lbZoomLabel.textContent = state.isZoomed ? `${Math.round(state.scale * 100)}%` : 'Zoom';
          applyImageTransform();
        } else if (e.touches.length === 1 && isDragging) {
          const dx = e.touches[0].clientX - touchStartX;
          const dy = e.touches[0].clientY - touchStartY;

          if (state.scale > 1.05) {
            e.preventDefault();
            state.panX = startPanX + dx;
            state.panY = startPanY + dy;
            applyImageTransform();
          } else if (Math.abs(dx) > Math.abs(dy)) {
            // Subtle horizontal drag feedback during swipe
            e.preventDefault();
            els.lbImg.style.transform = `translate3d(${dx * 0.35}px, 0, 0) scale(1)`;
          }
        }
      }, { passive: false });

      // Touch End
      els.lbStage.addEventListener('touchend', (e) => {
        els.lbImg.classList.remove('is-dragging');
        initialPinchDist = 0;

        if (!isDragging) return;
        isDragging = false;

        if (state.scale <= 1.05 && e.changedTouches.length === 1) {
          const dx = e.changedTouches[0].clientX - touchStartX;
          const dy = e.changedTouches[0].clientY - touchStartY;

          if (Math.abs(dx) > 52 && Math.abs(dx) > Math.abs(dy) * 1.2) {
            if (dx < 0) stepLightbox(1);
            else stepLightbox(-1);
          } else {
            applyImageTransform();
          }
        }
      });

      // Desktop Mouse Click & Drag Panning when Zoomed
      els.lbImg.addEventListener('mousedown', (e) => {
        if (state.scale <= 1.05) return;
        e.preventDefault();
        isDragging = true;
        touchStartX = e.clientX;
        touchStartY = e.clientY;
        startPanX = state.panX;
        startPanY = state.panY;
        els.lbImg.style.cursor = 'grabbing';
        els.lbImg.classList.add('is-dragging');
      });

      window.addEventListener('mousemove', (e) => {
        if (!isDragging || state.scale <= 1.05) return;
        state.panX = startPanX + (e.clientX - touchStartX);
        state.panY = startPanY + (e.clientY - touchStartY);
        applyImageTransform();
      });

      window.addEventListener('mouseup', () => {
        if (!isDragging) return;
        isDragging = false;
        els.lbImg.classList.remove('is-dragging');
        if (state.scale > 1.05) {
          els.lbImg.style.cursor = 'grab';
        }
      });

      // Desktop Double-Click on Image to Toggle Zoom
      els.lbImg.addEventListener('dblclick', (e) => {
        e.stopPropagation();
        toggleZoom(2.2);
      });

      // Click Backdrop to Close
      els.lbStage.addEventListener('click', (e) => {
        if (e.target === els.lbStage) {
          closeLightbox();
        }
      });
    })();

    /**
     * ============================================================================
     * 6. LOCAL FOLDER / FILES LOADER (PARSES SET LETTER + SEQUENCE NUMBER)
     * ============================================================================
     */
    function inspectImageDimensions(objectUrl) {
      return new Promise((resolve) => {
        const img = new Image();
        img.onload = () => {
          resolve({
            width: img.naturalWidth || 1200,
            height: img.naturalHeight || 900
          });
        };
        img.onerror = () => {
          resolve({ width: 1200, height: 900 });
        };
        img.src = objectUrl;
      });
    }

    async function handleLocalFiles(fileList) {
      const files = Array.from(fileList).filter(f => f.type.startsWith('image/'));
      if (files.length === 0) return;

      // Revoke previous object URLs if user reloaded
      if (state.isUserLoaded) {
        state.allItems.forEach(item => {
          if (item.src.startsWith('blob:')) URL.revokeObjectURL(item.src);
        });
      }

      const loadedItems = await Promise.all(files.map(async (file, idx) => {
        const objectUrl = URL.createObjectURL(file);
        const { width, height } = await inspectImageDimensions(objectUrl);
        const orientation = height > width ? 'portrait' : 'landscape';
        const ratioLabel = computeAspectRatioLabel(width, height);
        const parsed = parseSetAndSequence(file.name);

        return {
          id: `local-${idx + 1}`,
          fileName: file.name,
          hasSequence: parsed.hasSequence,
          set: parsed.set,
          seq: parsed.seq,
          badge: parsed.badge,
          category: parsed.category,
          title: parsed.title,
          orientation,
          width,
          height,
          ratioLabel,
          description: '',
          src: objectUrl
        };
      }));

      // Sort naturally: Set A (1, 2, ... 10) -> Set B (1, 2, ...) -> etc.
      loadedItems.sort(compareGalleryItems);

      state.allItems = loadedItems;
      buildEditorialBlueprints(state.allItems);
      state.isUserLoaded = true;
      state.activeCategory = 'All';
      state.activeOrientation = 'all';
      updateOrientationButtons();

      els.btnResetDemo.classList.remove('hidden');

      renderCategoryPills();
      applyFilters();
    }

    /**
     * ============================================================================
     * 7. EXPORT MANIFEST & STANDALONE HTML PACKAGE
     * ============================================================================
     */
    function buildManifestArray() {
      return state.allItems.map((item, idx) => ({
        id: `item-${idx + 1}`,
        fileName: item.fileName || `image-${idx + 1}.jpg`,
        set: item.set,
        seq: item.seq,
        badge: item.badge,
        title: item.title,
        category: item.category,
        orientation: item.orientation,
        width: item.width,
        height: item.height,
        ratioLabel: item.ratioLabel,
        description: item.description,
        src: `./images/${item.fileName || `image-${idx + 1}.jpg`}`
      }));
    }

    function buildManifestJson() {
      return JSON.stringify(buildManifestArray(), null, 2);
    }

    function openExportModal() {
      const jsonStr = buildManifestJson();
      els.exportTextarea.value = jsonStr;
      els.exportSummary.textContent = `${state.allItems.length} ordered items · Ready for hosting`;
      els.copyFeedback.textContent = '';
      els.exportModal.classList.remove('hidden');
    }

    function downloadStandaloneHtml() {
      const manifestJson = buildManifestJson();
      const rawHtml = '<!DOCTYPE html>\n' + document.documentElement.outerHTML;
      const populatedHtml = rawHtml.replace(
        'const EMBEDDED_GALLERY_ITEMS = null;',
        `const EMBEDDED_GALLERY_ITEMS = ${manifestJson};`
      );
      const blob = new Blob([populatedHtml], { type: 'text/html;charset=utf-8' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = 'index.html';
      a.click();
      URL.revokeObjectURL(url);
      els.copyFeedback.textContent = 'Downloaded index.html — place it next to your images/ folder to host anywhere.';
    }

    /**
     * ============================================================================
     * 6. AUTOMATIC COLLECTION LOADER & INITIALIZATION
     * ============================================================================
     */
    function inspectImageDimensions(src) {
      return new Promise((resolve) => {
        const img = new Image();
        img.onload = () => {
          resolve({
            width: img.naturalWidth || 1200,
            height: img.naturalHeight || 900
          });
        };
        img.onerror = () => {
          resolve({ width: 1200, height: 900 });
        };
        img.src = src;
      });
    }

    function escapeHtml(str) {
      return String(str)
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;')
        .replace(/'/g, '&#039;');
    }

    // Lightbox controls
    els.lbCloseBtn.addEventListener('click', closeLightbox);
    els.lbPrevBtn.addEventListener('click', () => stepLightbox(-1));
    els.lbNextBtn.addEventListener('click', () => stepLightbox(1));
    els.lbZoomBtn.addEventListener('click', () => toggleZoom(2.2));

    // Keyboard shortcuts
    window.addEventListener('keydown', (e) => {
      if (els.lightbox.classList.contains('hidden')) return;

      if (e.key === 'Escape') closeLightbox();
      else if (e.key === 'ArrowRight') stepLightbox(1);
      else if (e.key === 'ArrowLeft') stepLightbox(-1);
      else if (e.key.toLowerCase() === 'z') toggleZoom(2.2);
    });

    // Boot Exhibition Gallery Automatically
    async function initGallery() {
      if (Array.isArray(GALLERY_IMAGES) && GALLERY_IMAGES.length > 0) {
        const resolvedItems = await Promise.all(GALLERY_IMAGES.map(async (entry, idx) => {
          const src = typeof entry === 'string' ? entry : entry.src;
          const fileName = src.split('/').pop().split('\\').pop();
          const parsed = parseSetAndSequence(fileName);
          const dims = (typeof entry === 'object' && entry.width && entry.height)
            ? { width: entry.width, height: entry.height }
            : await inspectImageDimensions(src);

          return {
            id: `item-${idx + 1}`,
            fileName,
            hasSequence: parsed.hasSequence,
            set: parsed.set,
            seq: parsed.seq,
            badge: parsed.badge,
            category: parsed.category,
            title: parsed.title,
            orientation: dims.height > dims.width ? 'portrait' : 'landscape',
            width: dims.width,
            height: dims.height,
            src
          };
        }));

        state.allItems = resolvedItems.sort(compareGalleryItems);
      } else {
        state.allItems = buildDemoCollection();
      }

      buildEditorialBlueprints(state.allItems);
      state.activeCategory = 'All';
      renderCategoryPills();
      applyFilters();
    }

    window.addEventListener('DOMContentLoaded', initGallery);
  </script>
</body>
</html>
