<!doctype html>
<html lang="vi" class="h-full" style="width: 100%; height: 100%;">
 <head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <script src="https://cdn.tailwindcss.com/3.4.17"></script>
  <script src="https://cdn.jsdelivr.net/npm/lucide@0.263.0/dist/umd/lucide.min.js"></script>
  <script src="/_sdk/element_sdk.js"></script>
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@700;900&amp;family=Be+Vietnam+Pro:wght@400;500;600;700&amp;display=swap" rel="stylesheet">
  <style>
  html, body { height: 100%; margin: 0; }
  body { font-family: 'Be Vietnam Pro', sans-serif; }
  .font-heading { font-family: 'Playfair Display', serif; }

  .pattern-border {
    background-image: repeating-linear-gradient(
      90deg,
      transparent, transparent 8px,
      currentColor 8px, currentColor 10px,
      transparent 10px, transparent 18px,
      currentColor 18px, currentColor 22px,
      transparent 22px, transparent 30px
    );
    height: 4px;
  }

  .zigzag {
    background: linear-gradient(135deg, var(--accent) 25%, transparent 25%) -12px 0,
                linear-gradient(225deg, var(--accent) 25%, transparent 25%) -12px 0,
                linear-gradient(315deg, var(--accent) 25%, transparent 25%),
                linear-gradient(45deg, var(--accent) 25%, transparent 25%);
    background-size: 24px 12px;
    background-repeat: repeat-x;
    height: 12px;
  }

  .section-card {
    position: relative;
    border: 2px solid;
    border-radius: 16px;
    background: linear-gradient(135deg, rgba(255,255,255,0.04), rgba(255,255,255,0.01));
    backdrop-filter: blur(8px);
    transition: all 0.35s cubic-bezier(0.34, 1.56, 0.64, 1);
    box-shadow: 0 4px 16px rgba(0,0,0,0.2);
  }

  .section-card:hover {
    transform: translateY(-8px);
    box-shadow: 0 16px 32px rgba(0,0,0,0.4);
  }

  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(40px); }
    to { opacity: 1; transform: translateY(0); }
  }
  
  @keyframes glowPulse {
    0%, 100% { box-shadow: 0 0 0 0 rgba(230,126,34,0.5); }
    50% { box-shadow: 0 0 20px 8px rgba(230,126,34,0); }
  }
  
  .animate-in { animation: fadeUp 0.7s ease-out forwards; }
  .delay-1 { animation-delay: 0.1s; }
  .delay-2 { animation-delay: 0.25s; }
  .delay-3 { animation-delay: 0.4s; }
  .delay-4 { animation-delay: 0.55s; }
  .delay-5 { animation-delay: 0.7s; }

  .gong-icon {
    width: 80px; height: 80px;
    border: 3px solid;
    border-radius: 50%;
    display: flex; align-items: center; justify-content: center;
    font-weight: 700; font-size: 36px;
    flex-shrink: 0;
    transition: all 0.35s ease;
    background: radial-gradient(circle, rgba(255,255,255,0.05), transparent);
  }

  .section-card:hover .gong-icon {
    animation: glowPulse 2s infinite;
  }

  .tribal-diamond {
    width: 12px; height: 12px;
    transform: rotate(45deg);
    display: inline-block;
  }

  .stat-num {
    font-family: 'Playfair Display', serif;
    font-weight: 900;
    line-height: 1;
    background: linear-gradient(135deg, #e67e22, #f5deb3);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
    font-size: 3.5rem;
  }

  .content-box {
    background: linear-gradient(135deg, rgba(26,17,8,0.7), rgba(26,17,8,0.4));
    border-radius: 10px;
    border: 1px solid rgba(230,126,34,0.25);
    padding: 18px;
    transition: all 0.3s ease;
  }

  .content-box:hover {
    border-color: rgba(230,126,34,0.6);
    background: linear-gradient(135deg, rgba(26,17,8,0.9), rgba(26,17,8,0.6));
    transform: translateX(4px);
  }
</style>
  <style>body { box-sizing: border-box; }</style>
  <script src="/_sdk/data_sdk.js" type="text/javascript"></script>
 </head>
 <body class="h-full overflow-auto" style="background: #1a1108;">
  <div id="app" class="w-full h-full" style="background: linear-gradient(180deg, #1a1108 0%, #2a1a0a 50%, #1a1108 100%); width: 100%; min-height: 100%;">
   <!-- Header -->
   <header class="relative text-center pt-6 pb-4 px-3 animate-in" style="opacity:0;">
    <div class="zigzag mb-3" style="--accent: #c0392b; height:4px;"></div>
    <div class="flex justify-center gap-2 mb-2">
     <div class="tribal-diamond" style="background:#c0392b; width:10px; height:10px;"></div>
     <div class="tribal-diamond" style="background:#e67e22; width:10px; height:10px;"></div>
     <div class="tribal-diamond" style="background:#c0392b; width:10px; height:10px;"></div>
    </div>
    <h1 id="el-main-title" class="font-heading text-5xl tracking-wide mb-2" style="color:#e67e22; line-height:1.1; letter-spacing: 2px;">DÂN TỘC GIA RAI</h1>
    <p id="el-main-subtitle" class="text-xl tracking-[0.2em] uppercase font-semibold" style="color:#c0392b;">Jarai · Tây Nguyên · Việt Nam</p>
    <div class="flex justify-center gap-2 mt-2">
     <div class="tribal-diamond" style="background:#c0392b; width:8px; height:8px;"></div>
     <div class="tribal-diamond" style="background:#e67e22; width:8px; height:8px;"></div>
     <div class="tribal-diamond" style="background:#c0392b; width:8px; height:8px;"></div>
    </div>
    <div class="zigzag mt-3" style="--accent: #c0392b; height:4px;"></div>
   </header>
   <div class="mx-auto px-4 pb-8 space-y-6" style="max-width: 900px;">
    <!-- 1. Dân số -->
    <section class="section-card p-6 animate-in delay-1" style="opacity:0; border-color:#e67e22;">
     <div class="flex items-start gap-5">
      <div class="gong-icon" style="border-color:#e67e22; color:#e67e22;">
       <i data-lucide="users" style="width:40px;height:40px;"></i>
      </div>
      <div class="flex-1 min-w-0 space-y-4">
       <h2 id="el-population-title" class="font-heading text-4xl" style="color:#e67e22;">DÂN SỐ</h2>
       <div class="pattern-border" style="color:#e67e22; opacity:0.4;"></div>
       <div class="flex items-baseline gap-2">
        <p id="el-population-number" class="stat-num">~513.930</p>
        <p id="el-population-desc" class="text-lg leading-relaxed" style="color:#d4a76a;">người (theo Tổng điều tra 2019)</p>
       </div>
       <div class="space-y-2">
        <p id="el-population-lang" class="text-base" style="color:#d4a76a;">Ngôn ngữ: Malayo-Polynesia</p>
        <p id="el-population-rank" class="text-base" style="color:#d4a76a;">Xếp hạng: thứ 15/54 dân tộc</p>
       </div>
      </div>
     </div>
    </section><!-- 2. Địa bàn -->
    <section class="section-card p-6 animate-in delay-2" style="opacity:0; border-color:#c0392b;">
     <div class="flex items-start gap-5">
      <div class="gong-icon" style="border-color:#c0392b; color:#c0392b;">
       <i data-lucide="map-pin" style="width:40px;height:40px;"></i>
      </div>
      <div class="flex-1 min-w-0 space-y-4">
       <h2 id="el-location-title" class="font-heading text-4xl" style="color:#c0392b;">ĐỊA BÀN CƯ TRÚ</h2>
       <div class="pattern-border" style="color:#c0392b; opacity:0.4;"></div>
       <div class="space-y-3">
        <div class="content-box">
         <p id="el-location-main" class="text-base leading-relaxed" style="color:#f5deb3;">Trung tâm: Tỉnh Gia Lai (chiếm khoảng 90% dân số)</p>
        </div>
        <div class="content-box">
         <p id="el-location-dist" class="text-base leading-relaxed" style="color:#f5deb3;">Phân bố: Kon Tum và phía Bắc Đắk Lắk</p>
        </div>
        <div class="content-box">
         <p id="el-location-desc" class="text-base leading-relaxed" style="color:#f5deb3;">Sống thành từng làng (plei/plơi) trên vùng cao nguyên đất đỏ bazan</p>
        </div>
       </div>
      </div>
     </div>
    </section><!-- 3. Kinh tế -->
    <section class="section-card p-6 animate-in delay-3" style="opacity:0; border-color:#e67e22;">
     <div class="flex items-start gap-5">
      <div class="gong-icon" style="border-color:#e67e22; color:#e67e22;">
       <i data-lucide="sprout" style="width:40px;height:40px;"></i>
      </div>
      <div class="flex-1 min-w-0">
       <h2 id="el-economy-title" class="font-heading text-4xl mb-3" style="color:#e67e22;">HOẠT ĐỘNG KINH TẾ</h2>
       <div class="pattern-border mb-4" style="color:#e67e22; opacity:0.4;"></div>
       <div class="space-y-3">
        <div class="content-box">
         <p class="text-sm font-semibold mb-2" style="color:#e67e22;">Canh tác chính</p>
         <p id="el-econ-main" class="text-base leading-relaxed" style="color:#f5deb3;">Làm rẫy (trồng lúa, ngô, sắn) + ruộng nước</p>
        </div>
        <div class="content-box">
         <p class="text-sm font-semibold mb-2" style="color:#e67e22;">Thủ công nam</p>
         <p id="el-econ-craft-m" class="text-base leading-relaxed" style="color:#f5deb3;">Đan lát thủ công (làm gùi - ba lô tre)</p>
        </div>
        <div class="content-box">
         <p class="text-sm font-semibold mb-2" style="color:#e67e22;">Thủ công nữ</p>
         <p id="el-econ-craft-f" class="text-base leading-relaxed" style="color:#f5deb3;">Dệt thổ cẩm (nhuộm từ cây rừng: chàm, nghệ)</p>
        </div>
       </div>
      </div>
     </div>
    </section><!-- 4. Vật chất -->
    <section class="section-card p-6 animate-in delay-4" style="opacity:0; border-color:#c0392b;">
     <div class="flex items-start gap-5">
      <div class="gong-icon" style="border-color:#c0392b; color:#c0392b;">
       <i data-lucide="home" style="width:40px;height:40px;"></i>
      </div>
      <div class="flex-1 min-w-0">
       <h2 id="el-material-title" class="font-heading text-4xl mb-3" style="color:#c0392b;">ĐỜI SỐNG VẬT CHẤT</h2>
       <div class="pattern-border mb-4" style="color:#c0392b; opacity:0.4;"></div>
       <div class="space-y-3">
        <div class="content-box">
         <p class="text-sm font-semibold mb-2" style="color:#f5deb3;">Nhà ở</p>
         <p id="el-material-house" class="text-base leading-relaxed" style="color:#d4a76a;">Nhà sàn theo chế độ mẫu hệ (phụ nữ là chủ hộ)</p>
        </div>
        <div class="content-box">
         <p class="text-sm font-semibold mb-2" style="color:#f5deb3;">Nhà Rông</p>
         <p id="el-material-rong" class="text-base leading-relaxed" style="color:#d4a76a;">Ngôi nhà chung lớn - biểu tượng thịnh vượng &amp; sinh hoạt cộng đồng</p>
        </div>
        <div class="content-box">
         <p class="text-sm font-semibold mb-2" style="color:#f5deb3;">Trang phục</p>
         <p id="el-material-clothing" class="text-base leading-relaxed" style="color:#d4a76a;">Nam: Khố, Nữ: Váy quấn - Màu chàm đen + hoa văn sặc sỡ</p>
        </div>
       </div>
      </div>
     </div>
    </section><!-- 5. Tinh thần -->
    <section class="section-card p-6 animate-in delay-5" style="opacity:0; border-color:#e67e22;">
     <div class="flex items-start gap-5">
      <div class="gong-icon" style="border-color:#e67e22; color:#e67e22;">
       <i data-lucide="music" style="width:40px;height:40px;"></i>
      </div>
      <div class="flex-1 min-w-0">
       <h2 id="el-spiritual-title" class="font-heading text-4xl mb-3" style="color:#e67e22;">ĐỜI SỐNG TINH THẦN</h2>
       <div class="pattern-border mb-4" style="color:#e67e22; opacity:0.4;"></div>
       <div class="content-box mb-4" style="background: linear-gradient(135deg, rgba(192,57,43,0.2), rgba(230,126,34,0.15)); border: 2px solid rgba(230,126,34,0.4);">
        <p class="text-5xl mb-3 text-center">🎵</p>
        <p id="el-spiritual-gong" class="font-heading text-lg text-center" style="color:#e67e22; line-height: 1.5;">Cồng chiêng Tây Nguyên<br><span class="text-sm" style="font-family: 'Be Vietnam Pro', sans-serif; font-weight: 400;">Di sản văn hóa UNESCO (2005)</span></p>
       </div>
       <div class="space-y-4 text-base">
        <div class="flex items-start gap-3"><span style="color:#c0392b; flex-shrink-0; font-weight:bold; font-size:18px;">◆</span>
         <p style="color:#d4a76a;"><strong style="color:#f5deb3;">Tín ngưỡng:</strong> <span id="el-spiritual-belief">Đa thần (vạn vật hữu linh) - Tôn thờ Yang, Vua Lửa, Vua Nước</span></p>
        </div>
        <div class="flex items-start gap-3"><span style="color:#e67e22; flex-shrink-0; font-weight:bold; font-size:18px;">◆</span>
         <p style="color:#d4a76a;"><strong style="color:#f5deb3;">Lễ hội:</strong> <span id="el-spiritual-festivals">Pơ Thi (bỏ mả), Cúng sức khỏe, Cầu mưa, Mừng lúa mới</span></p>
        </div>
        <div class="flex items-start gap-3"><span style="color:#c0392b; flex-shrink-0; font-weight:bold; font-size:18px;">◆</span>
         <p style="color:#d4a76a;"><strong style="color:#f5deb3;">Nghệ thuật:</strong> <span id="el-spiritual-art">Múa Sôang (vòng tròn) - Ai cũng phải biết để được công nhận là người lớn</span></p>
        </div>
       </div>
      </div>
     </div>
    </section>
   </div><!-- Footer -->
   <footer class="text-center py-4 px-3 mt-4" style="border-top: 1px solid rgba(230,126,34,0.2);">
    <div class="zigzag mb-2" style="--accent: #c0392b; height:2px;"></div>
    <div class="flex justify-center gap-1 mb-1">
     <div class="tribal-diamond" style="background:#c0392b; width:6px; height:6px;"></div>
     <div class="tribal-diamond" style="background:#e67e22; width:6px; height:6px;"></div>
     <div class="tribal-diamond" style="background:#c0392b; width:6px; height:6px;"></div>
    </div>
    <p class="text-sm" style="color:#6b5a42;">Dân tộc Gia Rai · Việt Nam</p>
   </footer>
  </div>
  <script>
const defaultConfig = {
  main_title: 'DÂN TỘC GIA RAI',
  main_subtitle: 'Jarai · Tây Nguyên · Việt Nam',
  population_title: 'DÂN SỐ',
  population_number: '~513.930',
  population_desc: 'người (theo Tổng điều tra 2019)',
  population_lang: 'Ngôn ngữ: Malayo-Polynesia',
  population_rank: 'Xếp hạng: thứ 15/54 dân tộc',
  location_title: 'ĐỊA BÀN CƯ TRÚ',
  location_main: 'Trung tâm: Tỉnh Gia Lai (chiếm khoảng 90% dân số)',
  location_dist: 'Phân bố: Kon Tum và phía Bắc Đắk Lắk',
  location_desc: 'Sống thành từng làng (plei/plơi) trên vùng cao nguyên đất đỏ bazan',
  economy_title: 'HOẠT ĐỘNG KINH TẾ',
  econ_main: 'Làm rẫy (trồng lúa, ngô, sắn) + ruộng nước',
  econ_craft_m: 'Đan lát thủ công (làm gùi - ba lô tre)',
  econ_craft_f: 'Dệt thổ cẩm (nhuộm từ cây rừng: chàm, nghệ)',
  material_title: 'ĐỜI SỐNG VẬT CHẤT',
  material_house: 'Nhà sàn theo chế độ mẫu hệ (phụ nữ là chủ hộ)',
  material_rong: 'Ngôi nhà chung lớn - biểu tượng thịnh vượng & sinh hoạt cộng đồng',
  material_clothing: 'Nam: Khố, Nữ: Váy quấn - Màu chàm đen + hoa văn sặc sỡ',
  spiritual_title: 'ĐỜI SỐNG TINH THẦN',
  spiritual_gong: 'Cồng chiêng Tây Nguyên - Di sản văn hóa phi vật thể của nhân loại (UNESCO, 2005)',
  spiritual_belief: 'Đa thần (vạn vật hữu linh) - Tôn thờ Yang, Vua Lửa, Vua Nước',
  spiritual_festivals: 'Pơ Thi (bỏ mả), Cúng sức khỏe, Cầu mưa, Mừng lúa mới',
  spiritual_art: 'Múa Sôang (vòng tròn) - Ai cũng phải biết để được công nhận là người lớn',
  background_color: '#1a1108',
  surface_color: '#e67e22',
  text_color: '#f5deb3',
  primary_action: '#c0392b',
  secondary_action: '#d4a76a',
  font_family: 'Be Vietnam Pro',
  font_size: 14
};

function applyConfig(config) {
  const el = (id) => document.getElementById(id);
  if (el('el-main-title')) el('el-main-title').textContent = config.main_title || defaultConfig.main_title;
  if (el('el-main-subtitle')) el('el-main-subtitle').textContent = config.main_subtitle || defaultConfig.main_subtitle;
  if (el('el-population-title')) el('el-population-title').textContent = config.population_title || defaultConfig.population_title;
  if (el('el-population-number')) el('el-population-number').textContent = config.population_number || defaultConfig.population_number;
  if (el('el-population-rank')) el('el-population-rank').textContent = config.population_rank || defaultConfig.population_rank;
  if (el('el-population-desc')) el('el-population-desc').textContent = config.population_desc || defaultConfig.population_desc;
  if (el('el-population-lang')) el('el-population-lang').textContent = config.population_lang || defaultConfig.population_lang;
  if (el('el-location-title')) el('el-location-title').textContent = config.location_title || defaultConfig.location_title;
  if (el('el-location-main')) el('el-location-main').textContent = config.location_main || defaultConfig.location_main;
  if (el('el-location-dist')) el('el-location-dist').textContent = config.location_dist || defaultConfig.location_dist;
  if (el('el-location-desc')) el('el-location-desc').textContent = config.location_desc || defaultConfig.location_desc;
  if (el('el-economy-title')) el('el-economy-title').textContent = config.economy_title || defaultConfig.economy_title;
  if (el('el-econ-main')) el('el-econ-main').textContent = config.econ_main || defaultConfig.econ_main;
  if (el('el-econ-craft-m')) el('el-econ-craft-m').textContent = config.econ_craft_m || defaultConfig.econ_craft_m;
  if (el('el-econ-craft-f')) el('el-econ-craft-f').textContent = config.econ_craft_f || defaultConfig.econ_craft_f;
  if (el('el-material-title')) el('el-material-title').textContent = config.material_title || defaultConfig.material_title;
  if (el('el-material-house')) el('el-material-house').textContent = config.material_house || defaultConfig.material_house;
  if (el('el-material-rong')) el('el-material-rong').textContent = config.material_rong || defaultConfig.material_rong;
  if (el('el-material-clothing')) el('el-material-clothing').textContent = config.material_clothing || defaultConfig.material_clothing;
  if (el('el-spiritual-title')) el('el-spiritual-title').textContent = config.spiritual_title || defaultConfig.spiritual_title;
  if (el('el-spiritual-gong')) el('el-spiritual-gong').textContent = config.spiritual_gong || defaultConfig.spiritual_gong;
  if (el('el-spiritual-belief')) el('el-spiritual-belief').textContent = config.spiritual_belief || defaultConfig.spiritual_belief;
  if (el('el-spiritual-festivals')) el('el-spiritual-festivals').textContent = config.spiritual_festivals || defaultConfig.spiritual_festivals;
  if (el('el-spiritual-art')) el('el-spiritual-art').textContent = config.spiritual_art || defaultConfig.spiritual_art;

  const f = config.font_family || defaultConfig.font_family;
  document.body.style.fontFamily = `${f}, sans-serif`;

  const sz = config.font_size || defaultConfig.font_size;
  document.body.style.fontSize = sz + 'px';
}

if (window.elementSdk) {
  window.elementSdk.init({
    defaultConfig,
    onConfigChange: async (config) => { applyConfig(config); },
    mapToCapabilities: (config) => ({
      recolorables: [
        { get: () => config.background_color || defaultConfig.background_color, set: (v) => { config.background_color = v; window.elementSdk.setConfig({ background_color: v }); } },
        { get: () => config.surface_color || defaultConfig.surface_color, set: (v) => { config.surface_color = v; window.elementSdk.setConfig({ surface_color: v }); } },
        { get: () => config.text_color || defaultConfig.text_color, set: (v) => { config.text_color = v; window.elementSdk.setConfig({ text_color: v }); } },
        { get: () => config.primary_action || defaultConfig.primary_action, set: (v) => { config.primary_action = v; window.elementSdk.setConfig({ primary_action: v }); } },
        { get: () => config.secondary_action || defaultConfig.secondary_action, set: (v) => { config.secondary_action = v; window.elementSdk.setConfig({ secondary_action: v }); } },
      ],
      borderables: [],
      fontEditable: { get: () => config.font_family || defaultConfig.font_family, set: (v) => { config.font_family = v; window.elementSdk.setConfig({ font_family: v }); } },
      fontSizeable: { get: () => config.font_size || defaultConfig.font_size, set: (v) => { config.font_size = v; window.elementSdk.setConfig({ font_size: v }); } },
    }),
    mapToEditPanelValues: (config) => new Map([
      ['main_title', config.main_title || defaultConfig.main_title],
      ['main_subtitle', config.main_subtitle || defaultConfig.main_subtitle],
      ['population_number', config.population_number || defaultConfig.population_number],
      ['population_desc', config.population_desc || defaultConfig.population_desc],
      ['population_lang', config.population_lang || defaultConfig.population_lang],
      ['population_rank', config.population_rank || defaultConfig.population_rank],
      ['location_main', config.location_main || defaultConfig.location_main],
      ['location_dist', config.location_dist || defaultConfig.location_dist],
      ['location_desc', config.location_desc || defaultConfig.location_desc],
      ['econ_main', config.econ_main || defaultConfig.econ_main],
      ['econ_craft_m', config.econ_craft_m || defaultConfig.econ_craft_m],
      ['econ_craft_f', config.econ_craft_f || defaultConfig.econ_craft_f],
      ['material_house', config.material_house || defaultConfig.material_house],
      ['material_rong', config.material_rong || defaultConfig.material_rong],
      ['material_clothing', config.material_clothing || defaultConfig.material_clothing],
      ['spiritual_gong', config.spiritual_gong || defaultConfig.spiritual_gong],
      ['spiritual_belief', config.spiritual_belief || defaultConfig.spiritual_belief],
      ['spiritual_festivals', config.spiritual_festivals || defaultConfig.spiritual_festivals],
      ['spiritual_art', config.spiritual_art || defaultConfig.spiritual_art],
    ])
  });
}

lucide.createIcons();
</script>
 <script>(function(){function c(){var b=a.contentDocument||a.contentWindow.document;if(b){var d=b.createElement('script');d.innerHTML="window.__CF$cv$params={r:'9e60ac3f06210444',t:'MTc3NTE0MTcwOS4wMDAwMDA='};var a=document.createElement('script');a.nonce='';a.src='/cdn-cgi/challenge-platform/scripts/jsd/main.js';document.getElementsByTagName('head')[0].appendChild(a);";b.getElementsByTagName('head')[0].appendChild(d)}}if(document.body){var a=document.createElement('iframe');a.height=1;a.width=1;a.style.position='absolute';a.style.top=0;a.style.left=0;a.style.border='none';a.style.visibility='hidden';document.body.appendChild(a);if('loading'!==document.readyState)c();else if(window.addEventListener)document.addEventListener('DOMContentLoaded',c);else{var e=document.onreadystatechange||function(){};document.onreadystatechange=function(b){e(b);'loading'!==document.readyState&&(document.onreadystatechange=e,c())}}}})();</script></body>
</html>
