# MVVM入門

## この文書について

「MVVM(Model-View-ViewModel)」という設計パターンを、実際に手を動かしながら理解するためのドキュメントです。題材として、レストランやサロンにありそうな **簡単な予約サイト** を作りながら説明します。

対象読者: JavaScriptの基本文法（変数、関数、配列）はわかるが、設計パターンは初めて、という方。

---

## 第1章 まずは「良くない例」から見てみよう

MVVMを知らないと、こういうコードを書きがちです。

```html
<input id="nameInput" placeholder="お名前">
<select id="timeSelect">
  <option value="10:00">10:00</option>
  <option value="11:00">11:00</option>
</select>
<button id="reserveBtn">予約する</button>
<ul id="reservationList"></ul>

<script>
document.getElementById('reserveBtn').addEventListener('click', () => {
  const name = document.getElementById('nameInput').value;
  const time = document.getElementById('timeSelect').value;

  // 入力チェック
  if (name === '') {
    alert('名前を入力してください');
    return;
  }

  // データを保存
  const li = document.createElement('li');
  li.textContent = `${name} 様 - ${time}`;
  document.getElementById('reservationList').appendChild(li);

  // 入力欄をクリア
  document.getElementById('nameInput').value = '';
});
</script>
```

一見動きますが、これには問題があります。

- 「入力チェック」「データの保存」「画面の更新」が全部1つの関数に混ざっている
- このロジックが正しいかテストしたくても、実際にボタンをクリックしないと確認できない
- 予約データの管理方法（配列？サーバー？）を変えたくなったら、画面の処理まで全部書き直しになる

これを整理するのがMVVMです。

---

## 第2章 MVVMの3つの役割を「予約サイト」に当てはめる

| 役割 | 予約サイトでの担当 |
|---|---|
| **Model** | 予約データそのもの（誰が、何時に予約したか） |
| **View** | 画面のHTML表示（入力欄・予約一覧・ボタン） |
| **ViewModel** | 「予約する」というユーザー操作を受け取り、Modelを操作して、その結果をViewに伝える橋渡し役 |

図で表すとこうなります。

```
  ユーザーが「予約する」ボタンを押す
              │
              ▼
     ┌─────────────────┐
     │      View        │  ← 画面の見た目だけを担当
     │ (HTML / DOM操作)   │
     └────────┬─────────┘
              │ ボタンが押されたことを伝える
              ▼
     ┌─────────────────┐
     │    ViewModel      │  ← 入力チェックや「今どんな状態か」を管理
     │ (予約リストの状態、  │
     │  バリデーションなど) │
     └────────┬─────────┘
              │ データの読み書きを依頼
              ▼
     ┌─────────────────┐
     │      Model        │  ← 予約データそのもの
     │ (配列 / API通信など) │
     └─────────────────┘
```

ポイントは、**ViewModelは「HTML」や「DOM」のことを一切知らない**ということです。ViewModelにとって画面は「今こういう状態です」というデータでしかありません。実際に画面へ反映するのはViewの仕事です。

---

## 第3章 実際にコードを分けてみる

### 3-1. Model（予約データを管理する部分）

まずは「データの入れ物」と「データを操作するルール」だけを書きます。画面のことは一切考えません。

```javascript
// model.js
class ReservationModel {
  constructor() {
    this.reservations = []; // 予約の配列
  }

  // 予約を追加する
  add(name, time) {
    const reservation = { id: Date.now(), name, time };
    this.reservations.push(reservation);
    return reservation;
  }

  // 予約を削除する
  remove(id) {
    this.reservations = this.reservations.filter(r => r.id !== id);
  }

  // 予約一覧を取得する
  getAll() {
    return this.reservations;
  }
}
```

Modelは「配列に追加する」「配列から消す」といった、**予約というものが本来持っているルール**だけを持っています。ここには `document.getElementById` のようなHTMLに触れるコードは一切出てきません。

### 3-2. ViewModel（状態管理と橋渡し役）

次に、ユーザーの操作を受け取ってModelを操作し、Viewに「今の状態」を伝える部分を作ります。

```javascript
// viewModel.js
class ReservationViewModel {
  constructor(model) {
    this.model = model;
    this.name = '';
    this.time = '10:00';
    this.errorMessage = '';

    // 状態が変わったときに呼ばれる関数を登録できるようにする
    this.onChange = null;
  }

  // Viewから呼ばれる: 名前が入力されたとき
  setName(value) {
    this.name = value;
  }

  // Viewから呼ばれる: 時間が選ばれたとき
  setTime(value) {
    this.time = value;
  }

  // Viewから呼ばれる: 「予約する」ボタンが押されたとき
  submitReservation() {
    if (this.name.trim() === '') {
      this.errorMessage = '名前を入力してください';
      this.notify();
      return;
    }

    this.model.add(this.name, this.time);
    this.name = '';
    this.errorMessage = '';
    this.notify();
  }

  // Viewから呼ばれる: 予約を削除するとき
  deleteReservation(id) {
    this.model.remove(id);
    this.notify();
  }

  // 現在の状態をまとめて返す（Viewはこれだけ見ればよい）
  getState() {
    return {
      name: this.name,
      time: this.time,
      errorMessage: this.errorMessage,
      reservations: this.model.getAll(),
    };
  }

  // 状態が変わったことをViewに知らせる
  notify() {
    if (this.onChange) {
      this.onChange(this.getState());
    }
  }
}
```

ここが一番大事な部分です。`ReservationViewModel` は「予約する」というボタンが押されたら何をすべきか（入力チェック → Modelに追加 → 状態を通知）を知っていますが、**そのボタンが本当にHTMLの `<button>` なのか、それとも別の見た目なのかは一切知りません。**

### 3-3. View（画面表示とユーザー操作の受け渡しだけ）

最後に、実際の画面表示と、ユーザーの操作をViewModelに伝える部分を作ります。

```html
<input id="nameInput" placeholder="お名前">
<select id="timeSelect">
  <option value="10:00">10:00</option>
  <option value="11:00">11:00</option>
  <option value="12:00">12:00</option>
</select>
<button id="reserveBtn">予約する</button>
<p id="errorText" style="color:red;"></p>
<ul id="reservationList"></ul>
```

```javascript
// view.js
class ReservationView {
  constructor(viewModel) {
    this.viewModel = viewModel;

    // 画面が変わるべきタイミングで呼んでもらう関数を登録
    this.viewModel.onChange = (state) => this.render(state);

    // ユーザー操作をViewModelに伝える
    document.getElementById('nameInput').addEventListener('input', (e) => {
      this.viewModel.setName(e.target.value);
    });

    document.getElementById('timeSelect').addEventListener('change', (e) => {
      this.viewModel.setTime(e.target.value);
    });

    document.getElementById('reserveBtn').addEventListener('click', () => {
      this.viewModel.submitReservation();
    });
  }

  // ViewModelから渡された状態をもとに画面を書き換えるだけ
  render(state) {
    document.getElementById('nameInput').value = state.name;
    document.getElementById('errorText').textContent = state.errorMessage;

    const list = document.getElementById('reservationList');
    list.innerHTML = '';
    state.reservations.forEach(r => {
      const li = document.createElement('li');
      li.textContent = `${r.name} 様 - ${r.time} `;

      const deleteBtn = document.createElement('button');
      deleteBtn.textContent = '削除';
      deleteBtn.addEventListener('click', () => {
        this.viewModel.deleteReservation(r.id);
      });

      li.appendChild(deleteBtn);
      list.appendChild(li);
    });
  }
}
```

### 3-4. 組み立てる

```javascript
// main.js
const model = new ReservationModel();
const viewModel = new ReservationViewModel(model);
const view = new ReservationView(viewModel);
```

これで、最初の「良くない例」と同じ動作をするものが、役割ごとに分かれた形で完成しました。

---

## 第4章 分けたことで何が嬉しいのか

### 4-1. ロジックだけをテストできる

画面（HTML）を一切使わずに、予約ロジックが正しいかを確認できます。

```javascript
// テストの例（画面は登場しない）
const model = new ReservationModel();
const vm = new ReservationViewModel(model);

vm.setName('');
vm.submitReservation();
console.log(vm.errorMessage); // "名前を入力してください" が出るはず

vm.setName('鈴木');
vm.submitReservation();
console.log(model.getAll().length); // 1 になるはず
```

これは「良くない例」のように処理がイベントリスナーの中に埋め込まれていたら、実現できませんでした。

### 4-2. 見た目を変えても、ロジックはそのまま使える

例えば、リストの見た目を `<ul>` から、カード風のデザインに変更したくなったとします。その場合、書き換えるのは `ReservationView` の `render()` の中身だけで済みます。`ReservationModel` と `ReservationViewModel` は一切触る必要がありません。

### 4-3. どこに何を書けばいいか迷わなくなる

- 「予約に関するルールを追加したい」→ Model
- 「入力チェックや、ボタンを押したときの流れを変えたい」→ ViewModel
- 「見た目、レイアウト、色を変えたい」→ View

役割が明確なので、コードが増えてきても迷子になりにくいです。

---

## 第5章 この仕組みを支える2つの考え方

### 5-1. 状態(State)を1箇所にまとめる

ViewModelの `getState()` のように、**「今の画面がどうあるべきか」を1つのオブジェクトにまとめる**のがコツです。Viewはこの状態を受け取って表示するだけの「テンプレート係」に徹します。

### 5-2. 通知の仕組み(onChange)

ViewModelの状態が変わったら `notify()` を呼び、それを `onChange` 経由でViewに伝える。これが、本格的なMVVMフレームワーク（Vue.jsやReactなど）では「データバインディング」や「リアクティブシステム」と呼ばれ、自動化されている部分です。今回は仕組みを理解するために手動で実装しましたが、考え方は同じです。

> 補足: Vue.jsを使うと、この `onChange` の呼び出しやDOM操作の多くをフレームワークが自動でやってくれます。仕組みを理解した上でVue.jsやReactに進むと、「フレームワークが何を肩代わりしてくれているか」がよく分かるようになります。

---

## まとめ

- **Model**: 予約データとそのルール（画面のことは知らない）
- **ViewModel**: ボタンが押されたときの処理の流れや、今の状態を管理する橋渡し役（HTMLのことは知らない）
- **View**: 画面の表示と、ユーザー操作をViewModelに伝えるだけの役割
- 分けることで、**ロジックだけをテストできる**・**見た目の変更がロジックに影響しない**というメリットが得られる

まずは今回のように、`class` を3つに分けるところから始めてみると、MVVMの感覚がつかみやすいはずです。慣れてきたら、Vue.jsやReactがこの仕組みをどう自動化しているかを見比べてみると理解が深まります。
