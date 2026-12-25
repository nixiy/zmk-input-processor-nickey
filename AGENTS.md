# zmk-input-processor-nickey の作業ガイド

このリポジトリは ZMK の入力イベントを処理する Zephyr モジュール。導入例は [README](README.md)、機能仕様は [スワイプ](docs/swipe.md) と [慣性スクロール](docs/inertia.md) にある。作業前に `git status -sb` と利用側の `config/west.yml` を確認する。

## 責務と参照先

- [zephyr/module.yml](zephyr/module.yml) で CMake と DTS のルートを登録し、[CMakeLists.txt](CMakeLists.txt) で各 compatible の有効なインスタンスがあるときだけ該当する C ファイルをコンパイルする。分割構成では両機能とも central に置く。インスタンスのない peripheral にマウス HID 依存を持ち込まない。
- [src](src/) と [Devicetree バインディング](dts/bindings/input/processor/) は対で変更する。既存の compatible、プロパティ名、既定値、`#input-processor-cells = <0>` を利用している設定への影響を確認する。設定を追加したら範囲検査、README の例、機能別の docs も更新する。
- 動作確認に使ったのは [cormoran/zmk の v0.3 系](https://github.com/cormoran/zmk/tree/3931facea7507151a53f209ca4f8a717fa6bd400/app)。API や処理順は利用側が固定した ZMK の `app/include/drivers/input_processor.h`、`app/src/pointing/input_listener.c`、`app/src/hid.c`、`app/src/endpoints.c` と照合する。
- 利用例は [Nickey44A-PAD v2](https://github.com/nixiy/zmk-config-nickey44a-pad-v2) の [左右 TPS43 の開発資料](https://github.com/nixiy/zmk-config-nickey44a-pad-v2/blob/main/docs/dual-tps43.md)。ピン、物理方向、キー割り当て、左右間の転送、スクロール倍率は利用側で決める。TPS43 の指の本数・絶対座標と両手ドラッグは v2 の `modules/azoteq` にある。TOUCH の値だけから本数を推測しない。

## スワイプの変更と回帰テスト

[実装](src/input_processor_touch_swipe.c) はリスナーごとに別インスタンスを使う。軸補正 → スワイプ → スクロール倍率 → 任意の慣性の順を守る。スワイプは倍率適用前の値で判定する。

- TOUCH 開始から全離指まで発火は最大1回。重複する押下、逆方向への動き、レイヤー変更、キー出力失敗で再発火させない。離指で全状態をクリアし、次の接触で再度発火できることを確認する。
- 横移動は符号付きで加算し、縦移動は絶対値の累計で優勢判定する。上下の往復で縦の移動距離を相殺しない。しきい値と軸比の両条件は等号を含む。大きな正負値でも飽和加算と64ビットの比較を保つ。
- HWHEEL は接触外も含め常に `ZMK_INPUT_PROC_STOP`。WHEEL、TOUCH、カーソル、ボタンは値・符号・sync を保って後段へ渡す。横スクロールを残したい経路に無条件に挿入しない。
- 負方向が `left-keycode`、正方向が `right-keycode`。レイヤーはしきい値到達時に判定する。v2 右では軸補正後に物理右が負になるため、右で戻る、左で進む。Layer 1 は物理方向どおりのタブ移動。左パッドの左右スワイプは無効。
- モジュールの既定値は threshold=8、axis-ratio=2。v2 右の設定は160と2。例として縦が +40、−40 なら縦累計は80。横159では発火せず、同方向に1追加すると発火する。縦累計81なら横160で発火しない。逆方向と複数デバイスの状態分離も試す。

## 慣性の変更と回帰テスト

[実装](src/input_processor_touch_inertia.c) は任意機能。**v2 の通常構成は慣性なし**。慣性を変更した場合はテスト用 overlay で明示的に有効化し、別のビルド先で検証する。

- インスタンス単位の mutex と遅延ワークで再接触と送信を同期する。コールバックはスレッド文脈で実行する。速度は Q8 固定小数点。起動・停止しきい値、符号、端数、1回の送信上限 ±127 を確認する。
- 接触中に縦ホイール入力がなければ離指しても起動しない。重複する離指で再始動させない。再接触やゼロを含む新しいホイール入力で停止する。慣性は HID に直接出力するので、倍率調整を先に済ませる。
- `cancel-scroll-inertia-on-ctrl` 有効時は左右の Ctrl を両方試す。手動の Ctrl＋ホイールは通し、慣性を停止する。Ctrl を離しても古い速度が復活しないことを確認する。別キーボードの Ctrl は検出できない。

## 組み込み検証と依存更新

1. 兄弟リポジトリ `../zmk-config-nickey44a-pad-v2` の AGENTS.md にある PowerShell 例を v2 ルートで使う。ローカル検証では `ZMK_EXTRA_MODULES` に v2 とこの作業ツリーを渡す。west 管理のコピーと二重に登録しない。ビルド先の `zephyr_modules.txt` で実際に使われたパスを確認する。
2. 通常の右（スワイプあり・慣性なし）と左（両方なし）をビルドし、v2 の `scripts/check_dual_tps43.py` を実行する。この検査は生成設定とイベントモデルを確認する。C のジェスチャ判定や実機の感触は別途試す。
3. 慣性ありの検証では [設定例](docs/inertia.md) のノードをテスト用 overlay のルートに置く。右の `&tps43_listener` の既存の処理列を維持し、末尾に `<&touch_inertia>` を追加する。`-DEXTRA_DTC_OVERLAY_FILE=<絶対パス>` を右の CMake 引数に追加する。通常構成の検査には慣性なしの前提があるため、別途生成 DTS と実機で両方向の減衰、再接触、Ctrl、スリープ復帰を確認する。
4. 利用側の Actions は `config/west.yml` の固定 SHA を取得する。両リポジトリの更新を依頼された場合は、公開範囲を確認し、モジュールのコミットがリモートで取得可能になってから利用側で SHA を更新する。該当する west ワークスペースで `west update zmk-input-processor-nickey` 後、ローカル上書きを外して再確認する。
