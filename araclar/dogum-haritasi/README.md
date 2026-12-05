# Tabirly Doğum Haritası Hesaplama aracı (derlenmiş)

Kaynak kod: https://github.com/Tabirly/tabirly-astroloji
Derleme: `npx vite build -c vite.embed.config.ts` → `dist-embed/` içeriği buraya `vN/` klasörüne kopyalanır.

WordPress'te kullanım (jsDelivr üzerinden):

```html
<div class="tabirly-astro" data-lang="tr"></div>
<script type="module" src="https://cdn.jsdelivr.net/gh/Tabirly/tabirly-data@main/araclar/dogum-haritasi/v1/tabirly-astro.js"></script>
```

Yeni sürümde dosyaları yeni bir `vN/` klasörüne koyup sayfalardaki adresi güncelleyin (önbellek sorunu yaşamamak için).
