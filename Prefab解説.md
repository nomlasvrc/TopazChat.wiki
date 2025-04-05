### TopazChat Player.prefab
メインprefabです。このPrefabについている`Topaz Chat Player`コンポーネントで各種設定を行うことができます。

### TopazChat Player + Reverb Filter.prefab
リバーブフィルターをかけることができます。
- 10fps以下などフレームレートが非常に低い場合に、音声が途切れる可能性があります。気になる場合は`Dummy AudioSources`の`Buffer Length`を増やしてみてください。
- 映像も配信する場合は、音声が遅れて聞こえる場合があります。気になる場合は`Dummy AudioSources`の`Buffer Length`を減らしてみてください。数値を減らした場合は、低フレームレートで途切れる可能性があります。
- 音声フィルタは`VideoPlayer`ゲームオブジェクト以下の`Left 3D`, `Right 3D`, `Stereo 2D`に追加してください。例としてリバーブフィルタを追加してあります。ローパスフィルタを追加するなど、ご自由に編集してください。
- デフォルトでは3D立体音響で再生するようになっています。2Dステレオ再生（ヘッドホンに直接ステレオ再生）で再生する場合は、VideoPlayerゲームオブジェクト以下の`Left 3D`, `Right 3D`ゲームオブジェクトを無効にし、`Stereo 2D`を有効にしてください。
- `Dummy AudioSources`ゲームオブジェクト以下のAudioSourceは無効にしないでください。このAudioSourceから出力される音をVideoPlayer以下のAudioSourceにコピーすることで、音声フィルタを動作させる仕組みになっています。

### AutoPause.prefab
プレイヤーが離れると自動で一時停止するようにするprefabです。TopazPlayerと同じ位置に置いてください。  
`Pause Distance`が一時停止する距離、`Resume Distance`が再開する距離です。ギズモをオンにすると範囲を見ることができます。  
一時停止と再開を繰り返してしまうのを避けるため、Resume DistanceはPause Distanceより十分に小さな値にしてください。  

### Controller_Mini.prefab
Resyncと音量調整のみのコントローラーです。大規模ワールドなどにご利用ください。  

### SubScreen.prefab
サブスクリーンです。  
**注：** TopazPlayerがシーン上に複数置かれている場合、うまく動作しないことがあります。  