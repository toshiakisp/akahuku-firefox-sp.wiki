# 他の拡張機能などとの連携の仕組みについて

## 動作順序
赤福を含む多くの拡張機能では DOMContentLoaded　イベントに対応してコンテンツを変更するが、赤福と連携する他の拡張機能等では赤福より後に動きたい・先に動きたいという場合がある。何も対処をしないと、ランダムな順番で処理が走ってしまう。

従来は、「合間合間に」に対して特別に、「合間」のDOMContentLoaded　イベントハンドラを登録しなおすことで、実行順序を制御していた。または、リスキーだが、赤福のonLoadイベントハンドラに動的にパッチをあてて、赤福のあとに処理が走るようにしていた（ねないこ等）。しかし、赤福や合間がFrameスクリプトとして動作するようになったe10s以後の環境では、これらの手法は使えなくなる。

sp_rev.37以降では、赤福が以下のカスタムイベントを発火させることで動作順序の問題を解決する。合間合間にを含む他拡張機能は所望の順序（赤福より先か後か）でコンテンツ変更を行えるようにする。

### AkahukuContentBeforeApplied　イベント

赤福がコンテンツを変更する直前に発火する。赤福が変更する予定のドキュメントでのみ。

Event: target = Document, bubbles = true, cancelable = false

### AkahukuContentApplied　イベント

赤福がコンテンツを変更した後に発火する。

Event: target = Document, bubbles = true, cancelable = false

### AkahukuFrameLoaded　イベント (e10sが有効な環境でのみ)

E10sが有効な環境で、Frameスクリプトとして赤福が動作しようとする場合に　DOMContentLoaded より前に一度だけ発火する。
Frameスクリプトでは、XUL Window に Akahuku があるかどうか等の手段で赤福の存在を検知することができないが、
このイベントの発生を監視すれば早期に赤福（カスタムイベントに対応したバージョン）の存在を検知することができる。

Event: target = (Content Frame Message Manager), bubbles = false, cancelable = false
