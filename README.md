# zmk-input-processor-nickey

タッチパッドのスワイプと慣性スクロールを処理する ZMK 用 Zephyr モジュールです。
センサーが出力する相対移動イベントとタッチ状態を使います。各機能は Devicetree で
有効にしたときだけビルドされます。

| 機能 | compatible | 動作 |
| --- | --- | --- |
| [左右スワイプ](docs/swipe.md) | `zmk,input-processor-touch-swipe` | 水平移動をキー入力に変換。指を離すまで最大1回 |
| [慣性スクロール](docs/inertia.md) | `zmk,input-processor-touch-inertia` | 指を離した後に縦スクロールを減衰させながら送信 |

## 導入

`config/west.yml` の `manifest.projects` に次の項目を追加します。動作を確認したら
`revision` を使用中のコミットの SHA に固定すると、同じ構成を再現できます。

```yaml
- name: zmk-input-processor-nickey
  url: https://github.com/nixiy/zmk-input-processor-nickey
  revision: main
```

ローカルでは `west update` 後に再ビルドします。旧版を同梱している場合は、
同じソースの CMake 登録と重複するバインディングを先に取り除いてください。

## スワイプの設定例

分割キーボードでは central 側に設定します。入力デバイスごとに別々の
プロセッサを定義してください。次の例では、入力デバイスのラベルを
`touchpad` とし、水平移動の負方向に「戻る」、正方向に「進む」を割り当てます。

```dts
#include <dt-bindings/zmk/keys.h>
#include <zephyr/dt-bindings/input/input-event-codes.h>

/ {
    browser_swipe: browser_swipe {
        compatible = "zmk,input-processor-touch-swipe";
        #input-processor-cells = <0>;
        hwheel-code = <INPUT_REL_HWHEEL>;
        wheel-code = <INPUT_REL_WHEEL>;
        touch-code = <INPUT_BTN_TOUCH>;
        threshold = <160>;
        axis-ratio = <2>;
        left-keycode = <C_AC_BACK>;
        right-keycode = <C_AC_FORWARD>;
        override-layer = <1>;
        override-left-keycode = <LC(TAB)>;
        override-right-keycode = <LC(LS(TAB))>;
    };

    touchpad_listener {
        compatible = "zmk,input-listener";
        device = <&touchpad>;
        input-processors = <&browser_swipe>;
    };
};
```

既存のリスナーを使う場合は、その `input-processors` に追加します。
軸の補正、スワイプ判定、スクロール量の調整、任意の慣性処理の順に並べます。
`threshold` は判定時点の入力単位です。軸の符号と感度は実機に合わせて調整してください。
スワイプ判定用の水平イベントは常に消費されます。縦イベントとタッチ状態は後段に渡ります。

## 検証環境

Nickey44A-PAD v2、TPS43、[cormoran/zmk の v0.3 系](https://github.com/cormoran/zmk/commit/3931facea7507151a53f209ca4f8a717fa6bd400)。
入力デバイスのドライバー、左右間の転送、ピン設定、キーの割り当てはキーボード側で設定します。

[MIT License](LICENSE)
