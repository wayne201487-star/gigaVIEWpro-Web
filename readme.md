2D Atmospheric Lighting Studio PRO 🎨✨

繁體中文 (zh-TW)

2D 動態氛圍打光與繪圖工作坊 PRO 是一個完全運行於瀏覽器本地端的專業級 2D 動態光影與特效合成工具。透過 WebGL2 與自訂的 GLSL 著色器，它能自動為你的普通 2D 圖片推算 3D 立體法線，並加上極具空氣感的動態光影、層間雲霧與物理水面特效。

🌟 核心功能

🧠 自動立體法線推算：匯入普通去背 PNG，即時自動生成 3D 表面法線，支援高精細 (1024px/1600px) 法線精度。

🥞 多圖層與 Z 軸深度 (最多 8 層)：支援圖層堆疊、旋轉、鏡像翻轉與獨立 Z 軸深度調整。

💡 三盞獨立遮罩氛圍燈：自訂強度、顏色、Z 軸高度與照射半徑，可獨立指定照亮特定圖層（Masking）。

🌊 雙視角物理水波紋引擎：

🪞 倒影模式 (Side View)：帶有完美透視變形與波光的高級垂直鏡像倒影。

🦅 透射模式 (Top-Down)：專為俯視地圖設計，依照 Z 軸深度將底層淹沒於水面下產生折射，高層物件正常立於水面上。

🖌️ 雙模式動態筆刷與操作指南：內建「塊面 (Block)」與「描邊 (Liner)」筆刷，支援數位板與 Apple Pencil 原生感壓。畫出的筆畫能即時生成 3D 邊緣受光。

繪圖與擦除：滑鼠左鍵拖曳 / 觸控筆下筆

平移畫布 (Pan)：按住 滑鼠中鍵 (滾輪) 拖曳，或按住 Alt + 滑鼠左鍵 拖曳

縮放畫布 (Zoom)：滾動滑鼠滾輪

調整筆刷大小：快捷鍵 [ 縮小，] 放大

快速吸色：快捷鍵 I

復原 (Undo)：Ctrl + Z

切換工具：V (移動/光點)、B (筆刷)、E (橡皮擦)

🌫️ 層間流體雲霧：基於 FBM 雜訊的動態雲霧，可穿插於任意兩個圖層之間，營造巨物透視感。

💾 本地專案存檔 (.giga)：免後端、免資料庫！進度自動暫存於瀏覽器 IndexedDB，並支援一鍵打包/讀取 .giga 專案檔。

📐 8K 超高畫質輸出：支援匯出高達 8192 x 8192 px 的無 UI 乾淨去背 PNG。

🔒 隱私與安全性

純前端架構 (HTML + JS + WebGL2)，100% 離線運算，您的畫作與專案檔案永遠不會上傳至任何雲端伺服器。

English (en)

2D Atmospheric Lighting Studio PRO is a professional-grade, fully browser-based 2D dynamic lighting and compositing tool. Powered by WebGL2 and custom GLSL shaders, it automatically generates 3D normal maps from plain 2D images, allowing you to add highly atmospheric lighting, depth mist, and physically-based water effects.

🌟 Key Features

🧠 Auto 3D Normal Generation: Import plain transparent PNGs to instantly generate 3D surface normals. Supports high-detail precision (1024px/1600px).

🥞 Multi-Layer & Z-Depth (Up to 8 Layers): Stack, rotate, flip, and assign physical Z-depth to your layers.

💡 3 Masked Dynamic Lights: Fully customize intensity, color, Z-height, and radius. Assign specific lights to illuminate specific layers.

🌊 Dual-Mode Water Ripple Engine:

🪞 Reflection Mode (Side View): Physically-based vertical reflections with perspective distortion and specular highlights.

🦅 Refraction Mode (Top-Down): Designed for isometric/top-down maps. Layers below the Water Z-Index are refracted and submerged, while layers above stand perfectly on top.

🖌️ Dual-Mode Brush Engine & Controls: Built-in "Block" and "Liner" brushes with native pressure support for drawing tablets and Apple Pencil. Drawn strokes instantly receive 3D edge lighting.

Draw / Erase: Left Mouse Button drag / Stylus tip

Pan Canvas: Hold Middle Mouse Button (Scroll Wheel) drag, OR Alt + Left Mouse Button drag

Zoom Canvas: Mouse Wheel scroll

Brush Size: Press [ to decrease, ] to increase

Color Picker: Press I

Undo: Ctrl + Z

Tool Shortcuts: V (Move/Lights), B (Brush), E (Eraser)

🌫️ Z-Index Mist & Haze: FBM noise-based dynamic mist that can be interleaved between any two layers to create massive depth and scale.

💾 Local Project Saving (.giga): No backend required! Auto-saves progress via IndexedDB and allows packing/unpacking entire projects into a single .giga binary file.

📐 8K Ultra-HD Export: Export clean, UI-free transparent PNGs up to 8192 x 8192 px.

🔒 Privacy & Security

Pure front-end architecture. 100% offline rendering. Your artwork and project files are processed locally on your GPU and are never uploaded to any server.

日本語 (ja)

2D ダイナミックライティング＆ペイントスタジオ PRO は、ブラウザ上で完全にローカル動作するプロフェッショナル向けの 2D ライティング・合成ツールです。WebGL2 とカスタム GLSL シェーダーにより、通常の 2D 画像から自動的に 3D 法線（ノーマルマップ）を生成し、空気感のある動的な光と影、フォグ、そして物理ベースの水面エフェクトを追加できます。

🌟 主な機能

🧠 3D 法線の自動生成: 透過 PNG を読み込むだけで、即座に 3D 表面の凹凸を計算。高精細 (1024px/1600px) の法線精度にも対応。

🥞 マルチレイヤーと Z 奥行き (最大 8 枚): レイヤーの順序、回転、反転、および物理的な Z 軸の深さを自由に調整可能。

💡 3つのマスク対応ダイナミックライト: 強度、色、Z 高さ、照射半径を個別に設定。特定のレイヤーだけを照らすマスク機能も搭載。

🌊 デュアル視点・水面リプルエンジン:

🪞 反射モード (横視点): 遠近感の歪みと波光ハイライトを伴う、美しい垂直鏡面反射。

🦅 屈折モード (俯瞰/見下ろし): クォータービューや俯瞰マップ向け。設定した Z 軸より下のレイヤーは水底として屈折し、上のレイヤーは水面上に正常に描画されます。

🖌️ 筆圧対応ブラシエンジンと操作方法: 「面塗り (Block)」と「線画 (Liner)」ブラシを搭載。ペンタブレットや Apple Pencil の筆圧にネイティブ対応し、描いた線に即座に 3D ライティングが適用されます。

描画 / 消去: 左クリックでドラッグ / ペンで描画

キャンバス移動 (パン): 中ボタン (ホイール) を押しながらドラッグ、または Alt + 左クリック でドラッグ

ズーム (拡大縮小): マウスホイールをスクロール

ブラシサイズの調整: [ キーで縮小、] キーで拡大

スポイト: I キー

元に戻す: Ctrl + Z

ツール切り替え: V (移動/光源), B (ブラシ), E (消しゴム)

🌫️ Z 軸レイヤー間フォグ: FBM ノイズによる動的な雲霧。任意のレイヤー間に差し込むことで、巨大な空間の奥行きを演出。

💾 ローカルプロジェクト保存 (.giga): サーバー不要！進捗はブラウザの IndexedDB に自動保存され、独自フォーマット .giga ファイルとして一括書き出し・読み込みが可能。

📐 8K 超高画質出力: 最大 8192 x 8192 px の UI なし・背景透過 PNG のエクスポートに対応。

🔒 プライバシーとセキュリティ

完全なフロントエンド設計（HTML+JS+WebGL2）により、100% オフラインで処理されます。大切なイラストやプロジェクトファイルが外部サーバーに送信されることは一切ありません。

한국어 (ko)

2D 다이내믹 라이팅 및 페인팅 스튜디오 PRO는 브라우저에서 100% 로컬로 구동되는 전문가용 2D 라이팅 및 합성 툴입니다. WebGL2와 맞춤형 GLSL 셰이더를 통해 일반 2D 이미지에서 3D 노멀 맵을 자동으로 생성하며, 공기감 있는 동적 조명, 안개, 물리 기반 수면 효과를 추가할 수 있습니다.

🌟 주요 기능

🧠 3D 노멀 자동 생성: 투명 PNG를 불러오면 즉시 3D 표면 노멀 맵이 계산됩니다. 고정밀(1024px/1600px) 연산을 지원합니다.

🥞 다중 레이어 및 Z 깊이 (최대 8개): 레이어 스태킹, 회전, 반전 및 물리적 Z축 깊이(원근감)를 자유롭게 설정할 수 있습니다.

💡 3개의 마스크 지원 동적 조명: 조명의 강도, 색상, Z축 높이, 반경을 조정하고, 특정 레이어만 비추도록 조명 마스크를 설정할 수 있습니다.

🌊 듀얼 시점 수면 물결 엔진:

🪞 반사 모드 (측면): 원근감 왜곡과 하이라이트가 적용된 완벽한 물리 기반 수직 거울 반사.

🦅 굴절 모드 (부감/탑다운): 쿼터뷰 및 탑다운 맵 전용. 설정한 Z축 아래의 레이어는 물에 잠겨 굴절되고, 위쪽 레이어는 물 위에 정상적으로 렌더링됩니다.

🖌️ 필압 지원 브러시 엔진 및 조작법: '면채색(Block)' 및 '외곽선(Liner)' 브러시 내장. 타블렛 및 Apple Pencil의 필압을 네이티브로 지원하며, 그려진 브러시 획에 즉시 3D 광원이 적용됩니다.

그리기 / 지우기: 마우스 왼쪽 버튼 드래그 / 스타일러스 펜

캔버스 이동 (팬): 마우스 휠(가운데 버튼) 클릭 후 드래그 또는 Alt + 왼쪽 버튼 드래그

화면 줌: 마우스 휠 스크롤

브러시 크기 조절: [ 키로 축소, ] 키로 확대

스포이드: I 키

실행 취소: Ctrl + Z

도구 단축키: V (이동/조명), B (브러시), E (지우개)

🌫️ 레이어 간 운무 (Mist): FBM 노이즈 기반의 동적 안개. 두 레이어 사이에 삽입하여 거대한 스케일의 원근감을 연출할 수 있습니다.

💾 로컬 프로젝트 저장 (.giga): 백엔드 서버가 필요 없습니다! 작업 내역은 브라우저의 IndexedDB에 자동 임시 저장되며, .giga 단일 파일로 전체 프로젝트를 내보내거나 불러올 수 있습니다.

📐 8K 초고해상도 출력: 최대 8192 x 8192 px 해상도의 깔끔한 투명 PNG 렌더링을 지원합니다.

🔒 개인정보 보호 및 보안

순수 프론트엔드 아키텍처로 구현되어 100% 오프라인 렌더링을 수행합니다. 사용자의 일러스트 작업물과 프로젝트 파일은 어떠한 클라우드 서버로도 업로드되지 않아 절대적으로 안전합니다.
