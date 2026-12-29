<div align="center">

[![License](https://img.shields.io/github/license/tigerduck-app/name-abbr?style=for-the-badge)](LICENSE)

**繁體中文** | [English](README.en.md)
</div>

## 總覽

NTUST 課程名稱與教室名稱的縮寫對照表，供 [TigerDuck](https://github.com/tigerduck-app/tigerduck-app) 各平台客戶端與後端共用。

## 檔案

| 檔案 | 說明 |
|------|------|
| `class-name-abbr.json` | 英文課程全名 → 縮寫 |
| `classroom-name-abbr.json` | 教室代號 → 縮寫 / 拼音 / 英譯 |
| `club-search-keywords.json` | 社團 → 搜尋關鍵字 |

## 更新

每學期開課資料公布後，執行腳本從 NTUST 選課系統 API 抓取新課程：

```bash
python3 update_abbr.py --semester 1151
```

- 包含大學部、研究所、三校課程（台大、台師大）
- 既有條目不會被覆蓋，只新增缺少的名稱
- 教室資料可能在學期初期尚未公布

`club-search-keywords.json` 由人工編輯，一行一個社團：

```json
{"id": 139, "name": "開源技術開發研究社", "keywords": ["Google Developer Groups on Campus"]}
```

- `id` 是 `https://clubs.ntust.edu.tw/api/v1/public/clubs` 的社團編號，`name` 只供辨識
- `keywords` 可放多個，不分大小寫、全形半形；依序包含輸入的字就算符合，例如 `gdgoc`、`ＧＤＧＯＣ`、`googleoc`
- 社團原本的中英文名稱本來就能搜尋，不用填

## 授權

[MIT](LICENSE)
