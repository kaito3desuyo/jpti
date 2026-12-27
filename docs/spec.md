# JPTI 仕様 第2版（草案）

- 状態: 草案。未決の点は 9 章にまとめた
- 日付: 2026-12-27
- 第1版: [JPTI の設計シート](https://docs.google.com/spreadsheets/d/1XSroQhguG03YM2QGQ0fXlMt4RhGypVx5d2N4S_s_O_o/)
- 参照した仕様: GTFS Schedule（2026-04-27 版）、GTFS-JP 第 4.0 版

## 1. 目的

JPTI（Japan Public Transport Information Format）は、日本の公共交通のデータを表す形式である。GTFS で表せる時刻表に、GTFS にない次の 3 つを加える。

- 線路としての路線と、駅の並び
- 運用（1 日の車両の動き）
- 編成と車両

全国のデータベースである TraRepo と、相鉄線を扱う相鉄ラボの両方で使える形にする。この文書はデータの形だけを決める。相鉄ラボの DB をこの形に変えるかどうかは、相鉄ラボの側で決める。

## 2. 設計の方針

1. GTFS にある概念はGTFS と同じ名前と意味で表す。
2. GTFS にない概念は別の表に分ける。GTFS に当たる表だけを取り出しても時刻表として読める。
3. 表の名前は、1 行が表すものを名詞の複数形で書く。`lists` は使わない。
4. 鉄道だけを指す言葉は避ける。バスと船も同じ表で扱う。
5. 列名に表の名前を繰り返さない。外部キーは、指す表の名前の単数形に `_id` を付ける。
6. ほかの列から計算できる値は、形式に含めない。

## 3. データの段階

すべての表がそろわなくても使えるように、3 つの段階を設ける。GTFS から取り込んだデータは、段階 1 から始める。

| 段階 | 加わるもの | 表 |
|---|---|---|
| 1. 時刻表 | GTFS と同じ範囲 | `networks`・`agencies`・`stations`・`stops`・`routes`・`calendars`・`calendar_dates`・`trip_classes`・`trip_blocks`・`trips`・`stop_times`・`trip_links` |
| 2. 路線 | 線路としての路線と経路 | `lines`・`line_stations`・`route_paths`・`route_path_sections` |
| 3. 運用 | 運用と車両 | `operations`・`operation_segments`・`formations`・`vehicles`・`vehicle_formations` |

段階 3 は、段階 2 がなくても使える。

## 4. 全体の形

```text
networks（同じカレンダーを共有する範囲）
 ├─ calendars ── operations ── operation_segments ─┐
 ├─ trip_classes                                    │
 └─ routes（運行系統）                              │
      ├─ trips ── stop_times ◀──────────────────────┘
      │    ├─ trip_blocks（直通する列車のまとまり）
      │    └─ trip_links（併結と分割の続き方）
      └─ route_paths（系統の中の経路）
           └─ route_path_sections ── lines ── line_stations ── stations ── stops
```

## 5. 表の定義

どの表も `id`（UUID）を主キーに持つ。以下の表では `id` を省く。「必須」が空の列は、値がなくてもよい。

### 5.1 時刻表（段階 1）

#### networks

同じカレンダーを共有する範囲を表す。線路がつながっている範囲ではない。相鉄線と直通先のように、1 組の平日ダイヤと土休日ダイヤで扱うものを 1 つの網とする。

| 列 | 必須 | 内容 |
|---|---|---|
| `name` | ○ | 網の名前 |
| `description` | | 説明 |

#### agencies

| 列 | 必須 | 内容 |
|---|---|---|
| `corporate_number` | | 法人番号。鉄道とバスを同じ法人が営むときは、同じ番号の行を複数置いてよい |
| `parent_corporate_number` | | 親会社の法人番号 |
| `official_name` | ○ | 正式な名称 |
| `name` | ○ | 案内に使う名称 |
| `agency_type` | | 第一種鉄道事業者、一般乗合バス事業者などの種類 |
| `url` | | 事業者のサイト。GTFS に出力するときは必須 |
| `phone`・`fare_url` | | 電話番号、乗車券を買えるページ |

#### stations と stops

`stations` は駅・停留所・港を、`stops` はその中の乗り場を表す。

| 表 | 列 | 必須 | 内容 |
|---|---|---|---|
| `stations` | `name` | ○ | 名前 |
| | `subname` | | 副駅名 |
| | `station_type` | ○ | 駅、停留所、港などの種類 |
| | `latitude`・`longitude` | | 緯度と経度。GTFS に出力するときは必須 |
| | `url`・`description` | | 駅のページ、説明 |
| | `wheelchair_boarding` | | 車いすで乗れるか。GTFS の値を使う |
| `stops` | `station_id` | ○ | 属する駅 |
| | `name` | ○ | 「1番線」などの名前 |
| | `platform_code` | | 「1」などの番号だけの表記 |
| | `description` | | 「大和・海老名方面」などの説明 |
| | `latitude`・`longitude` | | 緯度と経度 |

#### routes

利用者に 1 つの運行系統として見せる列車の集まりを表す。GTFS の `routes.txt` と同じ意味である。

| 列 | 必須 | 内容 |
|---|---|---|
| `network_id` | ○ | 属する網 |
| `agency_id` | ○ | 代表の事業者 |
| `name` | ○ | 「湘南新宿ライン」などの名前 |
| `short_name` | | 略称 |
| `route_type` | ○ | 交通の種類。GTFS の値を使う |
| `color`・`text_color` | | 色 |
| `sequence` | | 表示の順 |

#### calendars と calendar_dates

曜日の列、`start_date`、`calendar_dates` の列は GTFS と同じ意味である。違いは次の 3 点である。

- `calendars` は `network_id`（必須）と `name`（必須）を持つ。
- `end_date` は空でもよい。空は、次の改正の日が決まっていないことを表す。値は有効な最後の日で、次の改正の日ではない。
- ダイヤ改正ごとに新しい行を作る。

#### trip_classes

`network_id`（必須）、`name`（必須）、`color`、`sequence` を持つ。特急のように系統をまたぐ種別があるので、網に付ける。

#### trips

| 列 | 必須 | 内容 |
|---|---|---|
| `route_id` | ○ | 運行系統 |
| `calendar_id` | ○ | 運転日 |
| `trip_block_id` | ○ | 直通する列車のまとまり |
| `trip_class_id` | | 種別 |
| `number` | | 列車番号、便番号 |
| `name` | | 「踊り子」などの列車名 |
| `headsign` | | 行先の表示 |
| `direction` | ○ | 0 は上り、1 は下り |
| `route_path_id` | | 走る経路（段階 2） |
| `leaves_depot`・`enters_depot` | | 出庫する列車か、入庫する列車か |

`route_id` と `calendar_id` は、同じ網に属するものを指す。`route_path_id` は、`route_id` の系統に属する経路を指す。

列車番号や種別が途中で変わるときは、変わる駅で列車を分け、同じ `trip_blocks` に入れる。

#### stop_times

| 列 | 必須 | 内容 |
|---|---|---|
| `trip_id` | ○ | 列車 |
| `station_id` | ○ | 駅 |
| `stop_id` | | 乗り場 |
| `sequence` | ○ | 列車の中での順 |
| `call_type` | ○ | 0 は停車、1 は通過、2 は客を扱わない停車 |
| `pickup_type`・`drop_off_type` | ○ | 乗車と降車の扱い。GTFS の値を使う |
| `arrival_day_number`・`departure_day_number` | | 運転日を 1 とした日の番号。翌日は 2 |
| `arrival_time`・`departure_time` | | 0 時から 23 時台までの時刻 |

最初の駅の発時刻と、最後の駅の着時刻は必ず入れる。

#### trip_blocks

乗客が乗ったまま進める列車のまとまりを表す。直通する列車を 1 本の列車として見せるときの単位になる。列は `id` だけである。

- 直通しない列車にも、1 本だけのまとまりを作る。
- 同じまとまりの列車は、同じカレンダーに属するものにする。
- 列車は時刻の順に続くものとみなす。前の列車の最後の駅と、次の列車の最初の駅は同じにする。
- 折り返しの前後は別のまとまりにする。同じ車両が折り返すことは、運用で表す。

#### trip_links

併結と分割があるまとまりで、どの列車がどの列車に続くかを表す。時刻の順だけでは続き方が決まらないためである。直通だけのまとまりには書かない。

| 列 | 必須 | 内容 |
|---|---|---|
| `from_trip_id` | ○ | 前の列車 |
| `to_trip_id` | ○ | 次の列車 |

- 2 つの列車は、同じ `trip_blocks` に属するものにする。
- 併結は複数の `from_trip_id` から 1 つの `to_trip_id` へつなぐ。分割はその逆である。
- 併結か分割が 1 か所でもあるまとまりでは、すべてのつながりを書く。

### 5.2 路線（段階 2）

#### lines

線路や道路の上の路線を表す。運行系統とは別のものである。支線は別の行にする。

`agency_id`（必須）、`name`（必須）、`short_name`、`nickname`、`code`、`description`、`url`、`color`、`text_color` を持つ。

#### line_stations

| 列 | 必須 | 内容 |
|---|---|---|
| `line_id` | ○ | 路線 |
| `station_id` | ○ | 駅 |
| `sequence` | ○ | 路線の中での順。下りの向きに増える |
| `station_code` | | 駅ナンバリング |
| `distance_km` | | 起点からのキロ程 |

環状線では同じ駅を 2 回置いてよい。

#### route_paths と route_path_sections

`route_paths` は、系統が通る道筋を表す。枝分かれする系統では道筋ごとに 1 行を置く。`route_id`（必須）と `name` を持つ。

`route_path_sections` は、経路が使う路線の区間を表す。

| 列 | 必須 | 内容 |
|---|---|---|
| `route_path_id` | ○ | 経路 |
| `sequence` | ○ | 経路の中での順。下りの向きに並べる |
| `from_line_station_id`・`to_line_station_id` | ○ | 区間の両端。同じ路線のものを指す |

隣り合う区間は前の終わりの駅と次の始まりの駅を同じにする。上りの列車は経路を逆から読む。

### 5.3 運用（段階 3）

#### operations

1 日の車両の動きに付けた番号を表す。`calendar_id`（必須）と `number`（必須）を持つ。運用は系統をまたぐことがあるので、系統には付けない。

#### operation_segments

運用が受け持つ列車の区間を表す。

| 列 | 必須 | 内容 |
|---|---|---|
| `operation_id` | ○ | 運用 |
| `trip_id` | ○ | 列車 |
| `from_stop_time_id`・`to_stop_time_id` | ○ | 受け持つ区間の両端 |
| `coupling_order` | | 併結しているときの、進行方向の前からの順 |
| `next_operation_segment_id` | | 同じ車両が次に受け持つ区間 |

併結して走る列車には、運用の数だけ行を置く。`next_operation_segment_id` は、運用番号が途中で変わるときなど、番号と時刻だけでは次の区間が決まらない場合に入れる。

#### formations・vehicles・vehicle_formations

| 表 | 列 |
|---|---|
| `formations` | `agency_id`（必須）、`series`（形式）、`number`（編成番号、必須）、`description`、`start_date`、`end_date` |
| `vehicles` | `number`（車両番号、必須）、`home_depot`（所属）、`production_date`、`scrapped_date` |
| `vehicle_formations` | `formation_id`（必須）、`vehicle_id`（必須）、`car_number`（号車、必須） |

## 6. 表し方の例

### 湘南新宿ライン

系統は 1 行、経路は 2 行になる。

| `route_paths` | 道筋 |
|---|---|
| 1 | 宇都宮線と横須賀線を結ぶ |
| 2 | 高崎線と東海道線を結ぶ |

駅の時刻表は系統ではなく路線で引く。大宮駅の宇都宮線の時刻表には、宇都宮線、上野東京ライン、湘南新宿ラインの列車が並ぶ。

### 併結

A と B が途中の駅で併結して C になる場合は、3 本を同じ `trip_blocks` に入れ、`trip_links` に A から C、B から C の 2 行を置く。C には、A の車両の運用と B の車両の運用を、`operation_segments` の 2 行で割り当てる。

### 種別が途中で変わる直通列車

変わる駅で列車を 2 つに分け、同じ `trip_blocks` に入れる。`trip_links` は書かない。運用が同じなら、`operation_segments` は同じ `operation_id` を指す。

## 7. GTFS との変換

### 7.1 出力

| JPTI | GTFS | 変換 |
|---|---|---|
| `agencies` | `agency.txt` | `agency_timezone` は `Asia/Tokyo` にする |
| `stations`・`stops` | `stops.txt` | `stations` は `location_type=1`、`stops` は `location_type=0` にする。乗り場が分からない駅には、GTFS-JP の例にならって `location_type=0` の行を 1 つ作る |
| `routes` | `routes.txt` | そのまま写す |
| `calendars` | `calendar.txt` | `id` を `service_id` に写す。空の `end_date` には、出力する期間の最終日を入れる |
| `calendar_dates` | `calendar_dates.txt` | そのまま写す |
| `trips` | `trips.txt` | `number` を `trip_short_name` に写す |
| `stop_times` | `stop_times.txt` | 通過の行は出さない。2 日目の時刻には 24 時間を足す。着と発の片方しかない駅では、同じ時刻を両方に入れる |
| `trip_blocks` | `trips.txt` の `block_id` と `transfers.txt` | `id` を `block_id` に写す。時刻の順に隣り合う 2 本を `transfer_type=4` で出す |
| `trip_links` | `transfers.txt` | 書かれたつながりを `transfer_type=4` で出す |

- `block_id` と `transfers.txt` の両方に出すのは、Google 乗換案内が `transfer_type` の 4 に対応せず、GTFS-JP が `block_id` を勧めているためである。
- 併結か分割があるまとまりでは `block_id` を空にする。同じ時間に走る列車が含まれ、1 つの車両が順に走るという GTFS の意味に合わない。
- 1 日の運用は `block_id` に入れない。折り返しのあとも乗り続けられると読まれるおそれがある。
- GTFS の `trip_short_name` は、同じ運転日の中で重ならないことが望ましい。1 本の列車を種別の変わる駅で分けると同じ列車番号が 2 行になるので、出力の前に扱いを決める。
- 網ごとに別のデータセットにする。

段階 2 と 3 の表は、`jpti_operations.txt` のように、頭に `jpti_` を付けた追加のファイルに出す。GTFS-JP は独自のフィールド名を `jp` で始めることと、独自のファイル名を `jp` で終えることを禁じている。このため、フィールド名には `jpti_` を付けない。

### 7.2 取り込み

GTFS には路線、運用、編成に当たるものがないので、段階 1 の表だけが埋まる。`routes.txt` の行は `routes` に入れる。`lines` は作らない。

GTFS の `block_id` には、折り返しの前後の列車が入っていることがある。乗ったまま進める列車だけに付けたデータだと確かめられたときに限り、`trip_blocks` に写す。確かめられないときは `transfers.txt` の `transfer_type=4` からまとまりを作り、それもなければ列車ごとに 1 つのまとまりを作る。

## 8. 第1版からの変更

| 第1版 | 第2版 | 理由 |
|---|---|---|
| `service` | `networks` と `routes` に分ける | カレンダーを共有する範囲と、利用者に見せる系統は、広さが違う |
| `route` | `lines` | GTFS の `routes` は運行系統を指す |
| `LineSystem` | `route_paths` と `route_path_sections` | 枝分かれする系統を表す |
| `routeStationList` | `line_stations` | 1 行は 1 駅である |
| `trip.block_id` | `trip_blocks` のまま。`trip_links` を足す | 併結と分割の続き方を表す |
| `time` | `stop_times` | GTFS にそろえる |
| `extra_calendar` | `calendar_dates` | GTFS にそろえる |
| `operation` と `trip` の中間の表 | `operation_segments` | 名前を付け、併結の順と次の区間を足す |
| `fare_rule`・`fare_attributes`・`stop.zone_id`・`language` | この草案では定めない | 9 章で扱う |

## 9. 未決の点

1. 網の広さ: JR 東日本のように大きな事業者を 1 つの網にするか、地域や改正の単位で分けるか。
2. 網をまたぐ直通: 別の網の列車を同じ `trip_blocks` に入れてよいか。カレンダーが別なので、同じ日に両方が走ることを確かめる方法が要る。
3. 駅の同一性: 複数の GTFS を取り込んだときに、同じ駅だと判断する方法と、元の ID の残し方。
4. 運賃と翻訳: 第1版の表を引き継ぐか、GTFS の Fares V2 と `translations.txt` に合わせるか。
5. 線路の形: 駅と駅の間の形と距離を持つ表を足すか。
6. 実績: 目撃や、その日に実際に入った編成を、JPTI に含めるか。
7. データの権利: データごとに出どころと利用条件を記録する形。取り込みと公開の前に決める。
8. 上りと下り: 直通先で呼び方が逆になる系統で、どちらの向きを `direction` に入れるか。相鉄ラボは相鉄線の向きにそろえている。
