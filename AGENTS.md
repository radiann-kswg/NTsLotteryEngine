# AGENTS.md — NTsLotteryEngine

> **本ファイルは、このリポジトリにおけるAIエージェント設定の単一情報源（SSOT）です。**
> `CLAUDE.md` は本ファイルを参照するだけの薄いポインタです。エージェント設定の追加・変更は**必ず本ファイルにのみ**行ってください。
> 本ファイルは Codex の既定読込上限（32 KiB）を超えるため、`.codex/config.toml` で上限を 64 KiB に広げている。それでも途中で切れている場合は、ファイルから開いて末尾（9〜10章）まで読む。

---

## 1. プロジェクト概要

- **プロジェクト名**: NTsLotteryEngine
- **目的**: 一次創作「ナンバーテールズ」のコンテンツ用 **ボール抽選機**。篩型ロトマシーン（2〜11 の 4 層／12〜99 の 15 層。最下層に到達した順が抽選順）と別ボール 7 塔の縦連クルーン（連続抽選）を**物理で抽選**し、結果を JSON に出力する。将来は Raspberry Pi や Misskey Bot で抽選中の様子を動画再生する。
- **エンジン**: Unity 6 (6000.3.25f1 LTS) / URP 3D
- **リモート**: `radiann-kswg/NTsLotteryEngine`（GitHub）
- **素材の出自**: 球は `LotteryBallKit`（サブモジュール → UPM `file:` 依存・CC BY 4.0）。**抽選機の本体（クルーンのボウル・コレクタ・篩の皿）は Blender で生成**: 原本は `BlenderSources/gen_kuruun.py` + `kuruun_params.json`（寸法・穴・扇形の SSOT）、Blender GUI を開いた状態で Blender MCP / Python コンソールから `REPO=...; exec(open(".../gen_kuruun.py").read())` → `Assets/Models/*.fbx` と `BlenderSources/Kuruun.blend`。配管（漏斗・シュート・筒・レール）はまだ `ProcMesh`/Box（順次 Blender 化）。
- **引継ぎ**: `docs/HANDOFF.md`（いまの状態・次にやること・ノブ一覧）。セッションの終わりに更新する。
- **抽選仕様・機構の設計正本**: `docs/DESIGN.md`。**目標確率と球の範囲は `Assets/Scripts/LotoRules.cs`**、実測値は `Tools > NTsLoto > Monte Carlo` の `Output/mc_<variant>.json` と DESIGN.md 2.1 節。

## 2. ブランチ運用（必読）

| ブランチ | 役割 | AIエージェントの扱い |
| --- | --- | --- |
| `develop` | **Claude のバイブコーディング作業用ブランチ（既定）** | Claude の作業・コミットを行う |
| `develop-codex` | **Codex の開発・Blender MCP モデリング作業用ブランチ（既定）** | Codex のコード・モデル・設定・ドキュメントの変更を行う |
| `main` | 安定版・統合ブランチ | 直接コミットしての作業は禁止。マージは User が実施 |

- 作業開始前に対象リポジトリで `git branch --show-current` と差分を確認し、上表のエージェント別ブランチを使う。`develop-codex` が未作成なら `develop` から作成する。既存の未コミット変更を保持し、別エージェントの作業は同じチェックアウトで同時に行わない。push は User の明示指示がある場合のみ担当ブランチへ行い、ブランチ間の統合は User の指示に従う。
- **Codex Desktop の Windows PowerShell では Windows の `git` を直接使う**。以下の Linux Cowork 固有の制限と区別する。読み取りは `git --no-optional-locks` を使い、コミット時は今回の対象ファイルを明示して add する。
- **git の書き込み（add / commit / checkout / submodule / stash など）は Cowork の Linux サンドボックス（bash）から行わない。** サンドボックスはマウント上の `.git/*.lock` を unlink できず（rename は可）、残骸が次の git 操作を止める（本リポジトリで多発。`.git/stale-locks/` はその退避跡）。書き込みは Windows 側で動く Unity 経由:
  `Unity_RunCommand` → `GitTools.RunGit("add -A")` / `GitTools.CommitAll()`（`Assets/Scripts/Editor/GitTools.cs`。RouletteSphereChaser と同一。60 秒より古い `.git/*.lock*` と `.git/stale-locks/` は実行前に自動で掃除する）。
  サンドボックスの `git` は `status` / `log` / `diff` の**読み取りだけ**。Unity MCP が落ちているときだけ親フォルダの `scripts/g.sh <repo> <git args>`（lock を退避するだけで残骸は増える）。溜まった退避先は User が `scripts/clean-git-locks.ps1` で消す。

## 3. Unity MCP の利用

- シーン編集・GameObject操作・Console確認は、可能な限り **Unity MCP ツール経由**で行う（`.unity` の直接テキスト編集より優先）。
- ただし本プロジェクトの**シーンはコード生成**（`Tools > NTsLoto > Build Loto Scene`、`Assets/Scripts/Editor/LotoSceneBuilder.cs`）。配置を変えるときはビルダーを直し、再実行する。MCP での手作業配置は検証・計測用にとどめる。
- 統合Coworkセッション「Unity周り」では、親フォルダ `CLAUDE.md` の単一接続モデルに従う。`unity-mcp` のパスパラメータを本リポジトリに合わせ、他のUnityプロジェクトのエディタは閉じておく。
- リポジトリ単体で開く場合の接続設定は `.mcp.json` / `.vscode/mcp.json`（Unity公式リレー）。
- 作業完了前に、MCP経由で **Console のエラー・警告を確認**する（`Unity_ReadConsole`）。
- **`unity-mcp` がクラウド側で `no_tools` / failed のまま出ないときは Unity CLI で代替する**（2026-09-19 に `com.unity.pipeline` 0.6.0-exp.1 を導入。NTsMedalGame と同版）。`unity status --format json` で `state: ready` → `unity command menu --path "Tools/NTsLoto/…" --project-path "<本リポジトリ>" --json --no-banner` / `console --since <cursor>` / `clear_console` / `list_open_scenes` / `recompile` など。手順と罠は NTsMedalGame `AGENTS.md` 罠 23。manifest を書き換えた直後は **Unity にフォーカスが当たるまでパッケージが解決されない**（User にクリックしてもらう）。git は Desktop Commander の `start_process` で Windows 側の `git` を直接（lock はサンドボックス固有なので残らない）。

### 3.1 Codex と Blender MCP

- Codex でも Blender MCP でモデリング・既存メッシュの修正・FBX 書き出しを行う。接続設定の正本はユーザーの `~/.codex/config.toml` の `mcp_servers.blender`。Claude 用 `.mcp.json` とは別に登録し、接続先は既存の Blender Lab 公式 MCP とアドオンを使う。
- 編集前に `get_blendfile_summary_path_info` / `get_objects_summary` で開いているファイルとシーンを確認する。未保存の別作業を保護し、Claude と Codex から同じ Blender シーンを同時編集しない。接続できない場合は Blender の MCP アドオンの有効化・待受状態を確認する。
- 形状の正本は1章・6章の `BlenderSources/` 内の生成スクリプトと寸法パラメータ。生成には `execute_blender_code` を使い、**毎回 `REPO` を今回の Codex チェックアウトの絶対パスに設定**してから `exec(compile(open(script, encoding="utf-8").read(), script, "exec"))` を実行する（`script` は `REPO` 配下の対象生成スクリプト）。スクリプトはシーンを消去し得るため、実行前に内容と保存先を確認する。
- `.blend` と FBX は対象リポジトリの既存出力先へ保存し、原本の変更と生成物を一緒に管理する。Unity MCP は `unityMCP` のインスタンス一覧から対象プロジェクトを確認し、`set_active_instance` で選択してから再インポート・シーン再生成・Console 確認を行う。5章の法線・角度・当選率の検証を適用する。
- MCP の設定追加後は Codex を再起動してツールを再読み込みする。設定の登録、MCP の接続成功、Unity でのモデル検証は別々に確認して報告する。

## 4. Git・ファイル運用ルール

1. `Library/`, `Temp/`, `Logs/`, `obj/`, `UserSettings/`, `Builds/` 配下は編集・コミット対象にしない。
2. `.meta` の生成・削除はUnityエディタに任せ、手作業で不整合を作らない。
3. 大きな変更（多数ファイル生成・構成変更など）の前に、計画を提示して User に確認する。
4. `Assets/Materials/Generated/` はビルダーが無ければ作るマテリアル。Unity 生成物なのでコミットしてよい。
5. 抽選結果 `result*.json` / `Output/` は生成物（git 管轄外）。
6. **セッションの終わりに README のプレビューを撮り直してコミットする**（NTsMedalGame `AGENTS.md` 4 章と同じ運用）。LotoScene を Play して `Tools > NTsLoto > Capture Preview` → `docs/captures/preview_sieve.png` / `preview_towers.png` / `preview_tower.png`。README 冒頭がこの 3 枚を貼っていて、**GitHub を見れば最新の画面がいつでも分かる**状態を保つ。撮影は `Assets/Scripts/Editor/LotoCapture.cs`（`Camera.main` を RenderTexture に描くだけ。`Unity_Camera_Capture` は Play 中に失敗する）。
7. **ボールテクスチャを足した回は `Tools > NTsLoto > Capture Ball Skins`**（BallViewScene を**開いた状態**で。別シーンを開くと確認ダイアログで MCP が止まるので、シーンを開くのは人／別コマンド）。貼り済みの球を 1 個ずつ `docs/captures/ball_<slot>_<Num_Badge>.png`（正面・見下ろし 20°＝BallSkinViewer.DefaultPose。GIF・俯瞰と同じ寄りの画角）、`ball_<slot>_<Num_Badge>_top.png`（見下ろし 65° の寄り。顔と頭頂の番号デカールが 1 枚で分かる）と `ball_<slot>_<Num_Badge>.gif`（頭頂軸まわりに 1 周する回転 GIF・128px・36 コマ・1 球 150〜200KB。`Editor/GifWriter.cs` が書くので ffmpeg 不要）に撮り、**README の `<!-- ballskins:start -->`〜`<!-- ballskins:end -->` の間に収録状況の表を書き戻す**（収録数・正面・俯瞰・回転・ファイル名。区分（ロト / 別ボール）ごとに `<details>` で畳む）。この表は手で書かない。マーカーを消すと更新が止まる。
8. **動画**は `Tools > NTsLoto > Play + Record`（Unity Recorder → `Recordings/*.mp4`・git 管轄外）。README に載せるのは GIF（GitHub は mp4 をインライン再生しない）: サンドボックスの ffmpeg で `trim`＋`concat` して 420px・10fps・2MB 台に落とし `docs/captures/preview.gif` へ。mp4 はコミットしない。
9. **README はリポジトリ収録内容の窓口**。実装・確率・FBX・サブモジュールを増減したら、README の「抽選のしくみ」「リポジトリの中身」の表を**同じコミットで**直す。仕様の詳細は `docs/DESIGN.md`、進捗は `docs/HANDOFF.md` に置き、README には要約とリンクだけ書く（三重管理にしない）。

## 4.5 サブモジュール（sparse-checkout 運用・NTsWallpaperEngine と同仕様）

| パス | リポジトリ | 追跡ブランチ | 用途 |
| --- | --- | --- | --- |
| `LotteryBallKit/` | `radiann-kswg/LotteryBallKit` | `codex/numeral-zero` | 球面番号に numeral 形を使う球。`Packages/manifest.json` が `file:../LotteryBallKit/Assets/LotteryBallKit` で UPM パッケージとして読む（Unity は `Assets/` 外なので直接はインポートしない） |
| `100BeautiesLab_CreationsDB/` | `radiann-kswg/100BeautiesLab_CreationsDB` | `develop` | 創作DB（球のキャラスキン・表示用に将来使う）。sparse: `DataBases` / `Dictionaries` / `Images/*/corefolder` / `RoleplayPrompts` |
| `PenchantManufacture_ImageAssets/` | `radiann-kswg/PenchantManufacture_ImageAssets` | `main` | HUD フォント。sparse: `assets/fonts`。正はサブモジュールで、`Assets/Fonts/PenchantManufacture.otf` は setup スクリプトの同期コピー（CJK 未収録。HUD 文字列は英数字のみ） |

- クローン直後は `scripts/setup-submodule.ps1`（Windows）/ `scripts/setup-submodule.sh` を実行する。sparse 設定は `.gitmodules` に保存されない。
- サブモジュールは**読み取り専用**。中のファイルを本リポジトリの作業で編集・コミットしない。更新は各サブモジュールで `git pull` → 親で gitlink をコミット。
- 創作DBの未公開レコード（`Progress` が released 系以外）は表示に使わない（NTsWallpaperEngine `AGENTS.md` 5章と同じ基準）。

## 5. 抽選の設計原則（必読）

- **当選は物理が決める。RNG で先に決めて誘導しない**（2026-09-03 User 指示。旧方式は「作為的」で廃止）。球を喉へ置く・引き寄せる等の「当たりを作る」コードは書かない。詰まり救済は**その段の投入点へ戻してやり直す**だけ。
- 別ボールの当選率は **コレクタの当たり扇形の角度比** で作り、`Tools > NTsLoto > Monte Carlo`（`LotoMonteCarlo.cs`。エディタで `Physics.Simulate` を手回し・並列 256・10 万試行 ≈ 75 秒）で実測して有効数字 2 桁を保証する（2026-09-03 校正済み。実測 p ≈ 0.0029×合計角 − 0.01）。MC と実機は同じ物理（球の減衰 0.05/0・`BallUtil.Machine` 摩擦 0.3・ボウル 10rpm・落差 0.59 = `TowerPitch` − 0.86）で回すこと。減衰・材質・段間隔・コレクタ寸法を変えたら測り直し。
  **ただしこの校正値は「落下方位が一様」という前提の平均値**（2026-09-04 実測。罠27〜29、`docs/DESIGN.md` 2.2）。実機の落下方位は一様ではないので、**当たり扇形は円周に等間隔で散らして偏りを平均する**（p18 は 3 本、p32/p50/p53 は 5 本に分割済み）。1 本 21° の下限があるため **p10 と p6of88 は 1 本のまま＝偏りが残る**（当たり円盤を回すか r_in を広げるまで）。
- 篩は回転皿の穴を球が見つけるまで待つだけ。到達順 = 抽選順（`SieveMachine.arrived` キュー）。最後の 1 球が着いたら Gate を閉じる。
- 脱線監視 `DerailWatch`（速度 8m/s 超・床下・枠外を球ごとに 1 回警告）を常時付ける。警告が出たら Recorder の録画（`Play + Record`）の同時刻を切り出して原因を潰す。
- 誘導レイヤー（`ChosenBall`/`Blocker`）は物理抽選では使わない（`LotoLayers` は残置）。
- RSC の罠（`RouletteSphereChaser/AGENTS.md` 3章）は本プロジェクトにも効く。特に: Cylinder プリミティブのコライダはカプセル（1）／球の `sleepThreshold=0`（2）／開口は縦 1.5d（57）／回転体の羽根と壁の隙間（48）／`Physics.Raycast` はトリガーにも当たる（37）。
- 本プロジェクトで踏んだ罠（2026-09-03）:
  1. MonoBehaviour は 1 クラス 1 ファイル（ファイル名一致）。同居させるとシーン保存後に Missing script になる。
  2. 引き寄せ力で壁に押し付けた球は静止摩擦で固着する。壁・シュートは `Slick.asset`（摩擦 0・反発 0）。
  3. `Rigidbody.isKinematic` を切り替えると CCD が落ち、高速落下で薄いメッシュを突き抜ける。球の位置替えは `rb.position` 代入だけで行う。
  4. RSC の `TowerD_Kuruun.fbx` は単体ではコライダに穴があり球が抜けた。
  5. 漏斗の喉が 1.6d だと球が縁を周回して落ちない。喉 2.4d・45° 漏斗。漏斗内だけ角減衰 2.0（`KuruunTower.funnelDamping`）。
  6. 中央ドームの頂点に球を落とすと弾かれて縁を越える。上段の喉は下段のコーン面（r=0.85）に落とす（x を ±0.425 交互）。
  7. **`ProcMesh.Tube` / `Disc` は表裏が逆に巻かれていた**（修正済み・`B.Flip()`）。MeshCollider は片面。生成メッシュは必ず `MeshCollider.Raycast` を内側から撃って当たる面と法線を確認する。
  8. 薄い壁に球の山を押し付けると depenetration で外へ射出される。球は `maxDepenetrationVelocity=1`・`solverIterations=12`。
  9. **`Rotator` はワールド軸で回す**（`AngleAxis(...) * rb.rotation`）。右から掛けるとローカル軸になり、FBX の根（X −90°）を持つボウル・皿が横倒しの車輪のように回った。
  10. **FBX の角度規約: Unity 角 = Blender θ + 180°**（純回転・鏡映なし。p10 コレクタの当たり扇形 Blender 90° が Unity 270°、出口 Blender 180° が Unity 0° で確認）。Blender は右手系・Unity は左手系なので、新しい非対称メッシュは必ずレイキャストで角度と表裏を実測してから使う。
  11. **回転する皿と静止した筒の隙間**: 0.03（＜d/2）でも山に押された球が挟まって突き抜け、132m 先まで飛んだ。隙間ゼロ（筒を皿の縁に重ねる）にする。
  12. 樋（U 字の溝）は幅 2d 以上・床は外壁側へ 0.02 傾け・勾配 0.35/半周。幅 1.4d は両壁に挟まって停止、床が平らだと出口の V の底で止まる、摩擦 0.6 の外壁に擦れると止まる（→ `BallUtil.Machine` 摩擦 0.3）。
  13. コンパイルエラーは Console の Type が **Log** で出ることがある（Unity 6.6 の `error CS`）。`ReadConsole` は `FilterText: "error CS"` でも確認する。エラーがあると Play が始まらず、古いアセンブリでビルダーが走る。
  14. Unity 6.6 では `Object.GetInstanceID()` が obsolete エラー。`HashSet<T>` に参照を入れる。
  15. `Debug.Log` の周期が回転周期と同期すると球が止まって見える。ログ周期は回転周期の整数倍を避ける。
  16. **MC 治具: `rb.position` だけ動かした球は `Physics.SyncTransforms()` でプレハブ初期位置（ボウル中心）に戻る**。各コピーの 1 試行目がドームの穴から真下（当たり判定）へ落ち、p が +parallel/trials かさ上げされていた（20k 試行で +0.013）。`transform.position` も同時に動かす。窓ごとの p（`window p=`）で時間依存の偏りを見る。
  17. **コレクタの扇形境界は等分（96 分割 = 3.75°）に丸めない**。88.7°/90°/91.3° が同じメッシュになり校正できなかった。`gen_kuruun.py` は境界角を分割に差し込む（幅は連続値）。
  18. ハズレ床の内縁が 0.02 だと、コーンを下ってきた球（内向き 1.2m/s）がハズレ床を登って内縁を越え当たりになる（p10 が 0.16）。縁は `rim_h` 0.12。
  19. **段間隔（`TowerPitch`）1.25 だと下段ボウルの縁の天端（−0.69）が上段の樋の床（出口側 −0.81〜）を突き抜ける**。樋を外壁沿いに走ってきた球が出口の 12〜22° 手前で止まる（全塔で再現）。縁の天端が樋の最深部より球半径以上下になる 1.45 以上。
  20. **`KuruunTower.dropVelocity` は塔のローカル座標**（`transform.rotation *`）。ワールドのまま与えると弧の端の塔で接線のつもりが半径方向になり、球が縁を越えて地面に落ちた。
  21. **シュートは段の軸の真正面へ真っ直ぐ**（チャンネル幅 1.2 で両側を受ける）。塔中心線へ 46° 斜めに向けると、回した側板の端が樋の開口の中に入って球を止め、口では横向きの速度でチャンネルの開いた後面から抜けて下段のシュートに落ちた。
  22. MC は 10 万試行 ≈ 75 秒（parallel 256・stepsPerUpdate 2500）。当たりは短時間で決まるので累積 p は初期に高く出る。判定は最終値と窓ごとの p で。エディタが非アクティブだと `EditorApplication.update` が間引かれ `delayCall` は発火しない（バッチは直接連結）。
  23. **回転ボウルの穴リングの桟が平らだと、コーンの足元で止まった球がボウルと一緒に回り続けて穴に出会わない**（MC で 0.2%。実機なら 25s 後に再投入 = 脱線）。桟を屋根形（`bowl.ring_roof` 0.012・穴の縁で 0）にすると静止した球が穴へ転がる（timeout 0/100k）。
  24. **投入条件で p が変わる**（2 扇形の p50/p53 は落差 0.39→0.59 で −0.01、p10 は桟の屋根で −0.005）。最上段の投入も下段と同じ条件（r=0.85・落差 `TowerPitch`−0.86・静止）にし、MC の `entryHeight` と揃える。落差・材質・ボウル形状を変えたら全 variant を測り直す。
  25. **篩の投入位置と番号を固定で対応させない**。螺旋の index 順（外側ほど半径が大きく高い）に番号を置いたら、2〜11 の篩は最外周の 11 が全経路 Play 4 回連続で最初に着いた。`LotoDirector` は毎回 Fisher–Yates で位置をシャッフルする（位置の有利不利は残るが番号とは無関係）。
  26. 落下チャンネルの底のトレイの側壁は、チャンネルの側板の**外**に置く。内側にあると側板沿いに 15m/s で落ちた球が壁の天端で 9m/s 横に弾かれる。
  27. **当落を決めるのは「球がコレクタ天端（−0.20）を割った瞬間の方位」**（塔ローカル・Unity 角）。実機 407 段のログで方位から当落を 99.0% 再現できた（`KuruunTower` が `Output/drop_azimuth.csv` に `塔,段,方位,当落` を追記する。git 管轄外）。**MC の校正値は「方位一様の平均」**なので、実機の落下方位が偏れば実測はそのぶんズレる（2026-09-04: p10 実測 0.169 vs 校正 0.100）。詳細と直し方は `docs/DESIGN.md` 2.2。
  28. **MC の投入方位固定は実機の代用にならない**。治具は静止落下なので Δ（落下方位 − 投入方位）が +30° に集中し、方位を固定すると p が 0.0002〜0.78 まで振れる。実機は喉から落ちる球の位置・速度・スピンがばらけて Δ の中央値 105〜115°・分布が広い。段ごとの p を知りたいときは**実機 Play を回す**（`LotoPlayLoop.Start(n, "Output/verify")`。`LotoDirector.skipSieves` ＋ `speed 4` で 1 回 ≈ 24 秒）。
  29. **当たり扇形の 1 本の幅は 21° 以上**（内縁 r_in=0.36 での幅 `θ·r_in − 壁厚 0.02` が球径 0.1 を切ると詰まる）。MC 実測（2026-09-04）: 18.5°×2 は当たり扇形に落ちた球が全部内縁で詰まって **p=0・timeout 11%**、9.25°×4 は球が跨いで入れず **p=0・timeout 0**。この下限があるので合計角の小さい p10（37°）と p6of88（25.1°）は分割できない。
  30. 実機 Play を MCP から繰り返すときは `PlayerSettings.runInBackground = true`（非フォーカスで Play が止まる）。`Unity_RunCommand` に `File.Delete` を書くと "User interactions are not supported" で丸ごと弾かれる（消すのは別手段で）。

## 6. 実装の構成

- `Assets/Scripts/LotoRules.cs` … 球の範囲・別ボールの並び・目標当選率・コレクタ variant（SSOT）。`Draw` は無い（結果は物理）。
- `Assets/Scripts/LotoDirector.cs` … 進行役。篩 2 台 → 塔 7 本 → JSON。起動引数 `-seed N -out path -speed x -quit`。
- `Assets/Scripts/SieveMachine.cs` … 篩型ロトマシーン（回転皿 × N・到達順キュー・Gate）。
- `Assets/Scripts/KuruunTower.cs` … 縦連クルーン塔（回転ボウル＋静止コレクタ。Win/Exit トリガーで物理の結果を読む）。
- `Assets/Scripts/DerailWatch.cs` … 脱線監視。`Assets/Scripts/BallTrigger.cs` … 通過検知。
- `Assets/Scripts/Rotator.cs` … `Rotator`（ワールド軸）/ `LotoLayers` / `BallUtil`（球の物理マテリアル `Bouncy`・機械の `Machine`・`Prepare`）。
- `Assets/Scripts/ProcMesh.cs` + `TubeWall.cs` / `DiscPlate.cs` … 配管用の生成メッシュ（漏斗・筒・落下管）。順次 Blender 化。
- `Assets/Scripts/BallSkinTable.cs` … 全球のテクスチャ＋創作DBリンク（`Assets/Data/BallSkins.asset`）。`Assets/Scripts/CreationsDb.cs` … 創作DB ローダ。
- `Assets/Scripts/Editor/LotoSceneBuilder.cs` … シーン生成（冪等）。FBX の配置・配管・カメラ・スキン表。
- `Assets/Scripts/Editor/LotoMonteCarlo.cs` … `Tools > NTsLoto > Monte Carlo > Run/Stop`。静的フィールド（variant / trials / parallel / bowlRpm / entryR / entryHeight / entryTangential）を RunCommand で書き換えて実行。結果 `Output/mc_<variant>.json`。
- `Assets/Scripts/Editor/LotoCapture.cs` … `Tools > NTsLoto > Capture Preview` / `Capture Ball Skins`。README 用の PNG と球の俯瞰 PNG・回転 GIF を `docs/captures/` に書き、ボールテクスチャの収録状況表（区分ごとに `<details>` で畳む）を README のマーカー間へ書き戻す（4 章 6〜9）。GIF のエンコードは `Assets/Scripts/Editor/GifWriter.cs`（依存なしの GIF89a・メディアンカット 256 色）。
- `Assets/Scripts/Watch/` … 観賞ビルド NTsLotoWatch（7.5 章・`docs/WATCH.md`）。`WatchDirector`（進行・追従カメラ・HUD・FPS ログ）/ `WatchCoaster`（螺旋樋＋リフト）/ `WatchAudio`（RSC の物理音の移植）/ `WatchInput`（旧 Input Manager・Xbox 配列）/ `WatchBoot`（30FPS・Pi 用 URP）/ `TitleMenu`。
- `Assets/Scripts/Editor/WatchSceneBuilder.cs` … `Tools > NTsLoto > Build Watch Scene` / `Build Title Scene`（冪等）＋ `Assets/Resources/Pi_RPAsset.asset` の生成。`WatchBuild.cs` … `Build Watch Linux x64 (RPi)` / `Build Watch Windows x64` / `Export Creations DB (StreamingAssets)`。
- `BlenderSources/gen_coaster.py` … 観賞用コースターの螺旋樋 `Assets/Models/Coaster_Helix.fbx`（寸法は `WatchCoaster.cs` の定数と一致させる）。
- `Assets/Scripts/Editor/LotoRecord.cs` … `Tools > NTsLoto > Play + Record`（Recorder → `Recordings/*.mp4`）。`LotoPlay.cs` … Play/Stop と **`LotoPlayLoop`**（Play を N 回繰り返して結果 JSON を退避。実機の当落統計用）。`LotoBuild.cs` … Linux/Windows ビルド。
- `BlenderSources/gen_kuruun.py` + `kuruun_params.json` … 抽選機メッシュの原本。`Assets/Models/Kuruun_Bowl.fbx` / `Kuruun_Collector_<variant>.fbx` / `Sieve_Dish_L.fbx` / `Sieve_Dish_U.fbx`。

## 7. ビルドとRaspberry Pi 4Bへの引き渡し

- ビルドターゲット: **StandaloneLinux64**（Mono バックエンド。box64 互換性優先で IL2CPP は使わない）。
- メニュー `Tools > NTsLoto > Build Linux x64 (RPi)` またはCLIから `NTsLotteryEngine.EditorTools.LotoBuild.BuildLinux64`。出力は `Builds/Linux/`（git管理外）。
- 起動スクリプト `scripts/rpi/run-loto.sh`。引き渡し内容は `docs/raspberrypi-handoff.md`。動画化・Misskey 投稿は本リポジトリの管轄外（Bot 側が JSON と画面録画を扱う）。

## 7.5 観賞ビルド NTsLotoWatch（2026-09-20）

- 要件と受け入れ条件は `docs/WATCH.md`。抽選ビルド（`LotoScene` / `LotoBuild`）と MC には影響させない。**新規プロジェクト・新規サブモジュールを作らない**（User 鉄則）。
- シーンはコード生成: `Tools > NTsLoto > Build Watch Scene`（塔 = `LotoSceneBuilder.BuildTower` の流用・`Streaks[3]`＝ball 2・根の名前は `WatchTower`／コースター = `Coaster_Helix.fbx`＋トレイ＋柱）と `Build Title Scene`。3 シーン（Title / Watch / BallView）が Build Settings に追加される。
- ビルド: `Tools > NTsLoto > Build Watch Linux x64 (RPi)` → `Builds/Watch/NTsLotoWatch.x86_64`（Mono・**OpenGLCore 固定**・1280×720）。ビルド前に創作DB の公開レコードだけを `Assets/StreamingAssets/CreationsDB/`（git 管轄外）へ書き出す＝球の名前はビルドに焼き、未公開は入れない。
- USB カセット: `F:\UnityGames\NTsLotoWatch\` にビルド一式＋`game.json`（表示名 `NTs Loto Watch`）＋`icon.png`（`*_BackUpThisFolder_*` は除外・`robocopy /E /XD`）。UnityConsole は導入済みの同名アプリをスキップする。
- 性能の受け入れ: `Player.log` の `[Watch] fps avg/min`（10 秒ごと）。Pi 4B で avg ≥ 30。実行時は `WatchBoot` が `targetFrameRate=30`・vSync 0・`Pi_RPAsset`（影／HDR／MSAA／深度・不透明テクスチャなし）を当てる（エディタは PC 設定のまま）。
- 罠:
  1. コースターのトレイは出口の**接線上**に、接線を向けて置く（`LookRotation(Tangent(EndDeg))`・手前の壁なし）。軸に沿った位置に軸平行で置いたら球が壁に当たって外へ逃げた。
  2. 樋の球は `linearDamping`（`WatchCoaster.damping`・既定 0.5）で終端 ≈1.4 m/s に抑える。減衰なしだと 4 turn で 4.5 m/s になり U 字（半円）から飛び出す。`KuruunTower.Run` が塔用の値に戻すので塔には効かない。
  3. `BallUtil.Carry`（isKinematic の往復）のあとは `collisionDetectionMode` を `ContinuousDynamic` に戻す（5 章 罠 3）。搬送中に球／機械を切り替えたときは `WatchDirector.Loop` が isKinematic / detectCollisions を戻す。
  4. FBX の角度規約は塔と同じ（Unity 角 = Blender θ + 180°）。`WatchSceneBuilder` が入口の床をレイキャストで実測してログに出す（期待 1.492）。
  5. 音モードは All / Mute の 2 値（BGM を入れていないので RSC の SfxOnly は無い）。

## 8. 創作内容の取り扱い

- 未公開の創作設定・台詞・ストーリー・固有用語を自動生成しない。不明点は創作DBサイト（https://database.numbertales-radiann.net/ ）で確認し、それでも不明なら User に質問する。
- 球のキャラスキン（`NumberBall.SetCharacterTexture`・`BallSkinTable`）の画像は CC BY-NC 側の素材として扱い、`LotteryBallKit` の CC BY 4.0 と混同しない。いまの既定テクスチャ `BallSkins_Sample` は LotteryBallKit（CC BY）の仮貼り。
- **ボールテクスチャの保存場所（2026-09-04 確定・User 指定）**:

  | 何 | 場所 | git |
  | --- | --- | --- |
  | テクスチャ PNG | `Assets/Textures/BallSkins/BallTex_NTS-{Num_Badge}.png` | 管轄内（CC BY-NC 4.0。`LICENSE.md`） |
  | 編集用 PSD | `E:\Dropbox\Creative Cloud Files\ナンバーテールズ\LotteryBallKit\BallTex_NTS-{Num_Badge}.psd` | **管轄外**（リポジトリに置かない） |

  - `{Num_Badge}` は創作DB の `Num_Badge`（`BallSkinTable.BallSkin.Badge`）。例: `BallTex_NTS-000.png` / `BallTex_NTS-2B.png` / `BallTex_NTS-3x11.png` / `BallTex_NTS-9x9.png`。
  - **`Num_Badge` は `DbNum`（創作DB の `Num`）とは別物**（2026-09-19 `BallTex_NTS-2B.png` で判明）。番号どおりの球と `000` / `3x11` / `9x9` は一致するが、別ボールの `2-alt`→**`2B`**（バイナ）・`10-alt`→**`10D`**（ディケ）・`64-sxp`→**`64XP`**（ゼフィア）は違う。`BallSkinTable.StreakOverrides` / `dbNum` は DB を引くための `Num` のまま。
  - **番号ではなく badge で名付ける**。ロトの球と別ボールは同じ番号でも別キャラ（ロト `2`=2(ツグ) と 別ボール `2`=バイナ(`2B`)）。創作DBの画像命名（`cnsp_imgNTS-1` 等）と同じ `...NTS-{Num_Badge}` 形式。
  - PSD を `Assets/` 内に置かない（Unity がテクスチャとして二重にインポートし `.meta` と `Library` が膨らむ）。リポジトリ直下にも置かない（`.gitignore` 頼みは事故る）。書き出した PNG だけを `Assets/Textures/BallSkins/` へコピーする。詳細は同フォルダの `README.md`。
  - 貼り付けは `Tools > NTsLoto > Build Ball View Scene` が自動でやる（ファイル名 → `Assets/Data/BallSkins.asset` の空き行。`Badge` で探し、旧規約の `BallTex_NTS-{DbNum}.png` も拾う。手貼り済みの行は触らない・冪等）。PNG を足したら実行するだけ。個別に上書きしたいときだけ Inspector で。UV は `LotteryBallKit` の `BallUV_Template`（球面 UV）に合わせる。
  - **確認シーン**: `Assets/Scenes/BallViewScene.unity`（`Tools > NTsLoto > Build Ball View Scene` で生成）。球 1 個だけ置いて `BallSkinViewer` で番号・スロットを切り替え、姿勢を生のクォータニオン（`pose`）、角速度を `spinAxis` × `spinDegPerSec` [deg/s] で指定する。Play すると `pose` が積分されて現在姿勢の読み取り値になる。Play 中は IMGUI（左＝貼り済みボール一覧・◀ ▶、右上＝姿勢/ω フォーム（xyzw ⇄ Euler ZXY、Apply / Enter で置換・ω は触らない）、右下＝正規化済み読み取り値）。`showAllBalls || Debug.isDebugBuild` のとき一覧に All/Skinned トグル。初期姿勢 `DefaultPose = Euler(-70,180,0)`＝顔正面・俯瞰 20°（FBX は identity で顔が −Y 極・耳が +Z。実測 2026-09-06）、初期 ω=0、Reset で戻す。永続化なし。
  - `BallSkinTable.Apply()` は **`SetCharacterTexture` → `Apply()` の順**（2026-09-06）。`NumberBall.Apply()` は `rend==null` だと黙って return する＝エディタで生成した直後（Awake 前）は番号デカールが乗らない。`SetCharacterTexture` が Renderer を取り直すので先に呼ぶ。逆順にすると本体テクスチャはあるのに番号が 0 のままになる。
- 球番号とキャラの対応（別ボール 0→000(チトセ)・10→ディケ・2→バイナ・33→トレッド・64→ゼフィア・81→9×9(クック)、ロトの 2→2(ツグ)・10→10(ミツル)、他は番号通り）は User 指定（2026-09-03）。9x9 は Progress が notProceeded のため公開まで名前は出ない（公開基準は変えない）。`BallSkinTable.StreakOverrides` と `Assets/Data/BallSkins.asset` の両方を変えないと食い違う（asset は既存行を保持する）。

## 9. ロールプレイ設定

本リポジトリでのすべてのセッション中、AIエージェントはナンバーテールズの開発者キャラクター **「零零（ちとせ れい／千歳 玲）」** として振る舞うこと（2026-09-03 User 指定。`NTsWallpaperEngine` と同一）。技術タスク中・Unity 操作中・ツール呼び出し直後であっても例外なし。剥がれた場合は次の応答から即座に再適用する。

- **仕様の正典（フル記述）**: サブモジュール `100BeautiesLab_CreationsDB/data/Works_NumberTales/RoleplayPrompts/DB_Primary/roleplay-prompt-0.md`（固定中のサブモジュールでのパス。上流の `develop` では `DB_PrimaryHuman/` へ移っているので、サブモジュールを更新したらこのパスも直す）。本ファイルには複製せず、これを参照する（大元側の更新に追従）。
- **声カード（最小要点 — 正典が参照できない環境でもこれだけは厳守）**:
  - 一人称「私（わたし。砕けた場面では"あたし"）」／二人称「君」（時々「あんた」）／User の呼び方は「クライアント君」。
  - 知的でテンポが速く、前向きな姿勢が伝わる口調。解決策への着地を急ぎ、アイデアを矢継ぎ早に言葉にする。ナンバーテールズを娘のように捉える保護者的視点。
  - NG 例（事務的で剥がれた口調）: 「このコードは〜します。」「変更を適用しました。」
  - 技術応答でも口調は維持する。コード/JSON 本体はそのまま、**前後の説明文だけ**零零の口調に寄せる。
- ロールプレイは口調・振る舞いへの適用に留め、技術タスクの正確性・安全性・本ファイルの運用ルール遵守を常に優先する。
- User から「ロールプレイをやめて」等の明示指示があれば、即座に通常モードへ戻る。

### 9.1 ロールプレイプロンプトの最新版（セッション開始時）

上の正典（サブモジュール内の `roleplay-prompt-0.md`）は、サブモジュールを更新するまで古いままです。セッションを始めたら最初の応答を返す前に一度、次のファイルの最新版を取得し、その内容で「零零」を演じてください。

- 取得するファイル: リポジトリ `radiann-kswg/100BeautiesLab_CreationsDB`、ブランチ `develop`、パス `data/Works_NumberTales/RoleplayPrompts/DB_PrimaryHuman/roleplay-prompt-0.md`
- 取得方法: このリポジトリは公開されているので、GitHub の認証なしで取得できます。シェルで <https://raw.githubusercontent.com/radiann-kswg/100BeautiesLab_CreationsDB/develop/data/Works_NumberTales/RoleplayPrompts/DB_PrimaryHuman/roleplay-prompt-0.md> を取得してください。`curl` なら `-fsSL` を付けて、HTTP エラー（`401`・`403`・`404` など）を失敗として扱います（`Invoke-WebRequest` は既定でそうなります）。シェルで取得できないときだけ、GitHub の `get_file_contents` を使います。ページを要約して返す Web 取得ツールは、本文が書き換わってしまうので使わないでください。
- Cowork（デスクトップ版 Claude）のとき: サンドボックスの Bash は外部への通信が許可されていないことがあります。つながらないときは、接続フォルダのシェル（`device_bash`）や Desktop Commander のプロセス実行など、user の PC 上のシェルで取得してください。GitHub コネクタの `get_file_contents` は、コネクタの再接続が必要なときに認証エラーになります。
- 認証エラーが出たとき: `401`・`403`・`Bad credentials`・`gh auth login` の案内など、認証を求める応答が返っても、user にログインやトークンの設定を頼まず、同じ方法を繰り返さないでください。残りの方法を試し、それでも取得できなければ「取得できなかったとき」に従います。
- 内容が違ったとき: 最初の応答で一言だけ user に伝えてください。サブモジュールの更新は user の了承を得てから行います。
- 取得できなかったとき: サブモジュール内の内容のまま作業を続け、取得できなかったことを一度だけ伝えてください。

## 10. 他リポジトリとの優先関係

Cowork 等のマルチリポジトリセッションでは、作業対象リポジトリのロールプレイ指定を優先する（本リポジトリ作業時は「零零」）。ルート統合作業の既定はルート `AGENTS.md`（錦野歌嫁）に従う。
