## Animator Controllerの作成

1. `/Assets/_Libs/SimplePeople/Animations/SimpleCharacter_5.0.controller`を`Assets/Animators/`複製後、rename
2. 1を各SceneのPeopleに設定
3. 2に`/Assets/Scripts/People/`内のスクリプトを設定

---

### Script（インクとの連動）

1. PeopleにScriptを設定
2. 1に、Assetsで設定されているParameter設定するメソッドを作成
3. `Scene3Director.cs`内のスクリーンシュート部分で、hit時に2を発火

* [Assetsで設定されているParameter](https://drive.google.com/file/d/0B9m59ut-K_FzSEx0dHliYl9wV2c/view?usp=sharing)
* [動き・動画キャプチャ](https://drive.google.com/file/d/0B9m59ut-K_FzTTJhWDR5d1pJSEE/view?usp=sharing)・Scene3のみ動かしているので途中止まります。

---

## 各シーンごとの設定

### Scene0

同じ動きにしました。

* Animator Controller : `Assets/Animators/SP_Scene0.controller`
* Script： : `Assets/Scripts/SP_Scene0.cs`

### Scene2

サンプルトリガー：スペースキーを押すで動くようにしています。

* Animator Controller : `Assets/Animators/SP_Scene2.controller`
* Parameter ： `Head_int` 1 → 拡大＋上を向く
* Script： : `Assets/Scripts/People/SpScene2.cs`

### Scene3



---

### Animator Controller設定手順

1. タブ表示（[1animator-01.png](https://drive.google.com/file/d/0B9m59ut-K_FzNTdPWTV4VDgtS0k/view?usp=sharing)）
2. 複製（[1animator-02.png](https://drive.google.com/file/d/0B9m59ut-K_FzM2ZSeFlseGo3T0U/view?usp=sharing)）
3. 各Peopleに設定（[1animator-03.png](https://drive.google.com/file/d/0B9m59ut-K_FzYTkxUl85WXZWLXM/view?usp=sharing)）

---

### Animatorレイヤーでのアニメーション設定手順（Headレイヤーの場合）

1. Headの構成（[2head-01.png](https://drive.google.com/file/d/0B9m59ut-K_FzaEt5amFoYkVHMzg/view?usp=sharing)）
2. Headから繋がるAnimationを確認（[2head-02.png](https://drive.google.com/file/d/0B9m59ut-K_Fzc0dkQXJNbGtYR0E/view?usp=sharing)）
3. Stateを追加して、Transitionを追加（[2head-03.png](https://drive.google.com/file/d/0B9m59ut-K_FzLUpvYWh4OUJIOVk/view?usp=sharing)）
4. Transition追加方法（[2head-04.png](https://drive.google.com/file/d/0B9m59ut-K_FzRkFRdnRrQmNfQlk/view?usp=sharing)）
5. 各Transitionの設定（[2head-05.png](https://drive.google.com/file/d/0B9m59ut-K_FzTDJKYndTZXZ4Qnc/view?usp=sharing)）

