# 實作計畫書（implementation_plan.md）：木柵暖湯拉麵所多頁網站

## 1. 專案多頁檔案目錄結構樹
本專案為純靜態原生多頁網站，根目錄僅包含以下檔案與資料夾（嚴格確認絕無 `package.json`、`node_modules` 或任何前端框架設定檔）：

```text
muzhawarm-ramen/
├── index.html              # 首頁：Hero、核心理念、招牌推薦、用餐流程
├── team.html               # 職人團隊：副 Banner、主廚專欄、團隊卡片、品質承諾
├── services.html           # 菜單與服務：拉麵／小菜／包場方案、客製說明、FAQ
├── contact.html            # 聯絡與交通：營業時間、交通指引、Google 地圖、洽詢表單
├── style.css               # 全站共用樣式表（:root 變數、Flexbox/Grid、RWD 斷點）
├── script.js               # 全站共用原生 JS（手機版漢堡選單切換與互動預留）
├── PRD.md                  # 產品需求文件（Single Source of Truth）
├── implementation_plan.md  # 本實作架構計畫書
└── img/                    # 專屬視覺素材資料夾
    ├── hero-ramen.jpg
    ├── ramen-chicken.jpg
    ├── ramen-pork.jpg
    ├── ramen-yuzu.jpg
    ├── ramen-miso.jpg
    ├── chef-portrait.jpg
    ├── team-member-1.jpg
    ├── team-member-2.jpg
    └── shop-interior.jpg