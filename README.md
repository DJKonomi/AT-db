# AT-db

**AnisonTagger Database** - アニソン楽曲データベース

## 📊 概要

このリポジトリは、AnisonTagger アプリケーション用の楽曲データベースを配信するためのものです。

## 📦 データベース情報

- **形式**: SQLite 3
- **ファイル名**: `moe_v2.db`
- **収録曲数**: 564,582件
- **ユニークタイトル**: 316,414件
- **ファイルサイズ**: 約131MB

## 📥 ダウンロード

最新版は [Releases](https://github.com/DJKonomi/AT-db/releases/latest) からダウンロードできます。

直接ダウンロードURL:
```
https://github.com/DJKonomi/AT-db/releases/latest/download/moe_v2.db
```

## 📚 データソース

以下のソースから楽曲情報を収集・統合しています：

- アニソンデータベース (anison.info)
- うたネット
- アイドルマスター楽曲データベース
- ErogameScape

## 🔄 更新頻度

不定期更新

## 📝 データベーススキーマ

```sql
CREATE TABLE songs (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    title_norm TEXT NOT NULL,        -- 正規化されたタイトル
    artists_norm TEXT,                -- アーティスト名（JSON配列）
    category TEXT,                    -- カテゴリー（TV/ゲーム等）
    program TEXT,                     -- 作品名
    lyricist TEXT,                    -- 作詞者
    composer TEXT,                    -- 作曲者
    arranger TEXT,                    -- 編曲者
    brand_name TEXT,                  -- ブランド名
    track_number TEXT,                -- 楽曲番号
    release_date TEXT,                -- 発売日
    type1 TEXT,                       -- 種別1（OP/ED等）
    type2 TEXT,                       -- 種別2
    extras TEXT,                      -- 追加情報（JSON配列）
    source_priority INTEGER,          -- ソース優先度
    bold INTEGER DEFAULT 0,           -- 太字フラグ
    chara INTEGER DEFAULT 0,          -- キャラソンフラグ
    rekidai INTEGER DEFAULT 0         -- 歴代フラグ
);

-- インデックス
CREATE INDEX idx_title_norm ON songs(title_norm);
CREATE INDEX idx_artists ON songs(artists_norm);
CREATE INDEX idx_category ON songs(category);
```

## 📄 ライセンス

このデータベースは各ソースサイトから収集した公開情報を基に構築されています。

## 🔗 関連リンク

- AnisonTagger アプリケーション（開発中）

---

**Last Updated**: 2025-10-02
