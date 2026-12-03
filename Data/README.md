# 土庄デモのGISデータ

QGISの「データソースマネージャ」からファイルを開き、使用するレイヤーを選んでください。公開中の散策画面は引き続き index.html 内のデータを使用します。

| ファイル | 収録内容と用途 |
|---|---|
| [tonosho_integrated.gpkg](tonosho_integrated.gpkg) | 編集用の統合原資料。香川県建物4,564件、OSM建物1,473件・地点53件・施設区域5件、照合候補1,610件とリレーション・メンバー表。QGISで名称付き建物を表示するには buildings_guide を選択。照合方法と抽出範囲は documentation 表に収録。 |
| [tonosho_buildings.geojson](tonosho_buildings.geojson) | 香川県の建物4,564件。用途、構造、階数、推定高さ、調査年などの県属性付き。経緯度（EPSG:4326）。高さ0はデモで仮高5 mとして描画。 |
| [walk_places.gpkg](walk_places.gpkg) | 描画・検索に使用した地点のスナップショット。pins は73地点、featured は名称の常時表示フラグ。local_areas は検索用の地名13件。EPSG:4326。 |
| [olive_bus.gpkg](olive_bus.gpkg) | 小豆島オリーブバス静的GTFSの散策範囲内の抽出。stops は37乗降地点で停留所IDを保持。route_segments は7路線の描画用線分129件で、共用する路線名を保持。HTMLのローカル座標を経緯度に逆変換。時刻表は含まない。 |

## 出典と再利用条件

- 香川県「都市計画基礎調査（土地利用・建物）」2023年調査を土庄町周辺で抽出・変換。県の建物データはCC BY。県データ単独で使う場合は建物GeoJSONを利用できます。[香川県公開ページ](https://opendata.pref.kagawa.lg.jp/dataset/917.html)
- © OpenStreetMap contributors。OSMから抽出・照合した統合データベースおよび地点データベースはODbL 1.0で提供します。統合版には上記の県データも含まれます。matches の accepted は自動照合結果です。[OSMの著作権表示](https://www.openstreetmap.org/copyright)・[ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/)
- 小豆島オリーブバス株式会社／公共交通オープンデータセンター。CC BY 4.0。路線形状・停留所を抽出・加工しています。[配布元](https://ckan.odpt.org/organization/shodoshima_olive_bus)・[ライセンス](https://creativecommons.org/licenses/by/4.0/)
- 地理院標準地図・航空写真・標高・水域の独立データ配布については今回の公開対象から除外しました。個別の取得元と利用手続は国土地理院の案内を参照してください。[地理院タイル一覧](https://maps.gsi.go.jp/development/ichiran.html)・[地図の利用手続ナビ](https://service.gsi.go.jp/onestop/navi/index/)
