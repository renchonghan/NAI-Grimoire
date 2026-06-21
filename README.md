# NAI Grimoire — NovelAI 提示词魔法全书

> The ultimate prompt engineering codex for NovelAI image generation.
> A community-maintained spellbook of art styles, character cards, and NSFW scene composition.

---

## 结构 / Structure

```
📁 NAI Grimoire/
├── 📘 魔法基础-画师列表.md             Art Style Codex  —  772 artists, combos, tips
├── 📘 魔法基础-画师牌面-基石.html        Artist Card Gallery  —  748 ref images (上/下)
├── 📘 魔法基础-画师融合-基石.html        Artist Blend Gallery  —  700+ mix refs (上/中/下)
├── 📗 巧用法典-常规法典.md              Regular Codex  —  60+ art styles, scene templates
├── 📕 色色法典-00-索引.md               NSFW Codex Index  —  master TOC, 9,600+ entries
└── 📕 色色法典-01~13-*.md             NSFW Codex (13 vols)  —  positions, outfits, fetishes
```

## 用法 / Usage

- **查画风** → `魔法基础-画师列表.md` 翻到对应画师，复制标签组合，赋权重。
- **组画风** → `魔法基础-画师列表.md` 末尾的 9 组经验证可靠组合，直接抄比例。
- **找场景** → `巧用法典-常规法典.md` 或 `色色法典-00-索引.md` 按目录检索。
- **学技巧** → `魔法基础-画师列表.md` > 核心画师使用须知 + 实战技巧。

## 画风组合速查 / Verified Art-Style Combos

| # | 组合 | 比例 | 说明 |
|---|------|------|------|
| 1 | 毛玉牛乳 + CatCube + ke-ta | 1.2 / 0.4 / 0.3 | 暖光+苍白+奶油肤 |
| 2 | CatCube + 甘城 + mignon | 1.6 / 1.3 / 0.3 | 暖调+肉感+软腹, 甘城主导可爱 |
| 3 | CatCube + ke-ta + 甘城 + mignon | 1.6 / 0.3 / 1.2 / 0.8 | 干净明亮, 结构稳, 偏 cute |
| 4 ⭐⭐ | CatCube + ke-ta + MeIon + mignon + 甘城 + 皮肤质感增强 | 1.3 / 0.6 / 1.1 / 0.3 / 0.1 | 大杂烩, 轻量甘城脸+MeIon高光 |
| 5 ⭐⭐ | CatCube + MeIon (+甘城) + ke-ta + 皮肤质感增强 | 1.0 / 1.0 (/0.05) / 0.6 | 柔和成熟, 半厚涂皮纹 |
| 6 ⭐ | CatCube(隐式) + MeIon + tidsean + ke-ta + 甘城 + 皮肤质感增强 | - / 1.1 / 0.7 / 0.4 / 0.1 | 冷调暗光, TID尖脸衍生 |
| 7 ⭐⭐⭐ | allenes + MeIon + tidsean + mignon + 甘城 + 皮肤质感增强 | 1.3 / 0.7 / 0.6 / 0.4 / 0.1 | 半写实冷调3D向 |
| 8 | 鬼针草 + allenes + 毛玉牛乳 + ke-ta | 1.2 / 1.4 / 0.4 / 0.3 | 半写实双轨, 伤痕场景兼容 |
| 9 | CatCube + ke-ta + momoko + mignon | 1.2~1.8 / 0.3 / 0.7~1.4 / 0.5 | 华丽风格, 赛璐璐倾向 |

### ⭐ 特殊风格: 毛玉+MeIon 暖调混合

```
(masterpiece:1.3),(best quality:1.3),(highly detailed:1.2),(absurdres:1.2),(sharp focus:1.2),
clean soft shading,warm lighting,warm palette,creamy skin,tender shading,light lineart,soft lines,
(kedama_milk:1.2),
(meion:1.0),artist:meion,soft mature style,smooth skin,
soft and tender midsection,
(reddened skin:1.5),(flushed skin:1.3),
detailed skin shading,skin texture,(no gloss:1.3),(no shine:1.3),
color illustration,vibrant colors,soft gradient shading,blended shading,subsurface glow,
```

## 贡献 / Contributing

- 新增画师 → 按 `魔法基础-画师列表.md` 格式追加
- 修复锚点 → 标题中 `，、/（）【】+` 替换为 `-`，GFM 锚点规则
- 追加场景 → 参照现有条目格式，同时更新 `00-索引`

## 来源 / Credits

- [nai-artists.vercel.app](https://nai-artists.vercel.app) — 700+ artist tag database
- [nai4.top](https://nai4.top) — community prompt codex (archived)
- 300huafeng.cn — artist visual references (site deceased; archived in HTML)
- Danbooru tag convention

## 许可 / License

CC BY-NC-SA 4.0 — 署名 · 非商业 · 相同方式共享
