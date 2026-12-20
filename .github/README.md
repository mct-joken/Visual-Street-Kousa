# Visual Street Kousa (VSK)  
**— 見える、黄砂。**

第36回 全国高専プログラミングコンテスト 課題部門応募作品  

<img width="2933" height="1650" alt="スライド1" src="https://github.com/user-attachments/assets/50e706da-cd19-4542-9cc7-8a7929176027" />
<img width="2933" height="1650" alt="スライド2" src="https://github.com/user-attachments/assets/cd9330ab-a991-4ea0-b0e9-3fa4bb386174" />
<img width="2933" height="1650" alt="スライド3" src="https://github.com/user-attachments/assets/54ffb036-cc9a-4139-ab78-19f8eafa5f9e" />
<img width="2933" height="1650" alt="スライド4" src="https://github.com/user-attachments/assets/8ea72dba-76d6-400d-a436-9c3bb4699bcc" />
<img width="2933" height="1650" alt="スライド5" src="https://github.com/user-attachments/assets/3ca2f04c-35e6-428d-9f5a-6e9ae79e90f5" />
<img width="2933" height="1650" alt="スライド6" src="https://github.com/user-attachments/assets/bd7de452-4664-41cd-ae86-653e05058f7b" />
<img width="2933" height="1650" alt="スライド7" src="https://github.com/user-attachments/assets/11315fbb-50ba-4909-b3d0-dad5c950bd42" />
<img width="2933" height="1650" alt="スライド8" src="https://github.com/user-attachments/assets/e3de7826-c465-42ba-aa31-5d1fedae1875" />
<img width="2933" height="1650" alt="スライド9" src="https://github.com/user-attachments/assets/5ba2485b-f0e3-4848-b763-21f273ec75a6" />
<img width="2933" height="1650" alt="スライド10" src="https://github.com/user-attachments/assets/dca51bb9-ecaa-4846-b5a4-befdfbb36bdc" />
<img width="2933" height="1650" alt="スライド11" src="https://github.com/user-attachments/assets/eba94b71-f765-41df-a43d-1820e0cba9ee" />
<img width="2933" height="1650" alt="スライド12" src="https://github.com/user-attachments/assets/46f8c3e2-279b-4cba-aa05-47ba994259b8" />
<img width="2933" height="1650" alt="スライド13" src="https://github.com/user-attachments/assets/d5384091-7e71-4cf9-a1a9-9e8858bd9487" />
<img width="2933" height="1650" alt="スライド14" src="https://github.com/user-attachments/assets/73e6072c-47e0-4f06-b8c9-afa96ff69ba0" />
<img width="2933" height="1650" alt="スライド15" src="https://github.com/user-attachments/assets/5d2c2af3-5fd5-4d1e-aa69-50330b247d3e" />
<img width="2933" height="1650" alt="スライド16" src="https://github.com/user-attachments/assets/26d8d64d-c595-4073-bb1f-32630b2c5677" />
<img width="2933" height="1650" alt="スライド17" src="https://github.com/user-attachments/assets/d306dfc9-8d8e-4492-b45b-4e39de5518e6" />
<img width="2933" height="1650" alt="スライド18" src="https://github.com/user-attachments/assets/3bce9617-a94a-4913-bb34-2c04d76d6744" />
<img width="2933" height="1650" alt="スライド19" src="https://github.com/user-attachments/assets/6fb56141-f370-43ea-9ee9-ce92e6e62929" />

---

## 概要
**Visual Street Kousa (VSK)** は、黄砂の濃度や視程を可視化し、地図上でシミュレーションできるアプリケーションです。  
地形データや太陽光シミュレーションと組み合わせて、黄砂の見え方や対策を確認できます。  

---

## 実行方法
1. リリースページに移動し、そこから最新版をダウンロードします。  
2. `Visual Studio Kousa 2025.exe` をダブルクリックして実行します。  

---

## 操作方法

### 基本移動
- **WASD + マウス** : 移動  
- **スペースキー** :  
  - 歩行モード → ジャンプ  
  - 飛行モード → 上昇  
- **左Shiftキー** : 飛行モード時に下降  
- **モード切替** : スペースキーを2回押すと歩行/飛行を切り替え  

### UIの操作
- **ドロップダウン** : マップを切り替え（デフォルト or 読み込み）  
- **黄砂情報** : 濃度・視程・対策情報を表示  
- **太陽スライダー** : 太陽の位置を変えて見え方をシミュレーション  
- **黄砂スライダー** : 濃度を変更  
- **住所入力欄** : 国土地理院データから任意の地形をインポート  

---

## マップについて

### デフォルトマップ
以下の地域を収録しています：
- 島根県益田市  
- 福岡県福岡市  
- 東京都渋谷区  
- 大阪府大阪市  
- 島根県隠岐の島町  

### 地形インポート
住所を入力して「決定」を押すことで、任意の地点の地形を読み込むことができます。
国土地理院API, 国土地理院DEM/航空写真を使用しています。

## 黄砂量取得機能について

黄砂量取得機能では、[気象庁のホームページの黄砂情報](https://www.data.jma.go.jp/env/kosa/fcst/)の画像を加工して取得しています。
