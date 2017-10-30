## Animator Controller設定手順

1. タブ表示（[1animator-01.png](https://drive.google.com/file/d/0B9m59ut-K_FzNTdPWTV4VDgtS0k/view?usp=sharing)）
2. 複製（[1animator-02.png](https://drive.google.com/file/d/0B9m59ut-K_FzM2ZSeFlseGo3T0U/view?usp=sharing)）
3. 各Peopleに設定（[1animator-03.png](https://drive.google.com/file/d/0B9m59ut-K_FzYTkxUl85WXZWLXM/view?usp=sharing)）
4. 3.`/Assets/Scripts/People/`内のスクリプトを設定

---

## 各シーンごとの設定

### Scene0

[#5](https://github.com/wonder-shooter/display/issues/5) Scene00用Animation追加 [7274e50](https://github.com/wonder-shooter/display/commit/7274e500dc058258d517bf3959a5332cfe184086)

同じ動きにしました。

* Animator Controller : `Assets/Animators/SP_Scene0.controller`
* Script： : `Assets/Scripts/SP_Scene0.cs`

---

### Scene2

[#6](https://github.com/wonder-shooter/display/issues/6)  Scene2用Animation [c53279d](https://github.com/wonder-shooter/display/commit/c53279d002ad4998ae9312769ebaf11ed287f127)

サンプルトリガー：スペースキーを押すで動くようにしています。

* Animator Controller : `Assets/Animators/SP_Scene2.controller`
* Parameter ： `Head_int` 1 → 拡大＋上を向く
* Script : `Assets/Scripts/People/SpScene2.cs`

**Animator/各Layerでのアニメーション設定手順（Headレイヤーの場合）**

1. Headの構成（[2head-01.png](https://drive.google.com/file/d/0B9m59ut-K_FzaEt5amFoYkVHMzg/view?usp=sharing)）
2. Headから繋がるAnimationを確認（[2head-02.png](https://drive.google.com/file/d/0B9m59ut-K_Fzc0dkQXJNbGtYR0E/view?usp=sharing)）
3. Stateを追加して、Transitionを追加（[2head-03.png](https://drive.google.com/file/d/0B9m59ut-K_FzLUpvYWh4OUJIOVk/view?usp=sharing)）
4. Transition追加方法（[2head-04.png](https://drive.google.com/file/d/0B9m59ut-K_FzRkFRdnRrQmNfQlk/view?usp=sharing)）
5. 各Transitionの設定（[2head-05.png](https://drive.google.com/file/d/0B9m59ut-K_FzTDJKYndTZXZ4Qnc/view?usp=sharing)）

---

### Scene3

[#7](https://github.com/wonder-shooter/display/issues/7)  Scene03用アニメーション [023f4d8](https://github.com/wonder-shooter/display/commit/023f4d8e5ad0b2d96d23d9938e62330efc66e1d1)

* Animator Controller : `Assets/Animators/SP_Scene3.controller`

**Peopleインスタンス全てに設定**

判定は、`Assets/Scripts/Scene3/Scene3Director.cs`に入れました。

* Script インクがあったら倒れる：`Assets/Scripts/People/SpScene3People.cs`

**それぞれに設定した5パターンの動き**

走るの速さが変更できないので、ジャンプで修正するかもです。
動きはサンプルなので、他にも作成可能です。
3体People追加しました。

踊る（１）とジャンプ（2)は Parametor : `Movement_int`を使用しています。

* Script　歩く：通常なし
* Script　歩く2：`/Assets/Scripts/People/SpScene3_walk2.cs`
* Script　走る1：`/Assets/Scripts/People/SpScene3_run1.cs`
* Script　走る2：`/Assets/Scripts/People/SpScene3_run2.cs`
* Script　踊る：`/Assets/Scripts/People/SpScene3_dance.cs`
* Script　ジャンプ：`/Assets/Scripts/People/SpScene3_jump.cs`

**Script（インクとの連動）**

1. PeopleにScriptを設定
2. 1に、Assetsで設定されているParameter設定するメソッドを作成
3. `Scene3Director.cs`内のスクリーンシュート部分で、hit時に2を発火

* [Assetsで設定されているParameter](https://drive.google.com/file/d/0B9m59ut-K_FzSEx0dHliYl9wV2c/view?usp=sharing)
* [動き・動画キャプチャ](https://drive.google.com/file/d/0B9m59ut-K_FzTTJhWDR5d1pJSEE/view?usp=sharing)・Scene3のみ動かしているので途中止まります。