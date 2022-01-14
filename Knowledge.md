## 項目レベルセキュリティの一括プロファイルチェック入力
`項目レベルセキュリティ`
`スクリプト`
`javascript`
`一括処理`
 - 項目レベルセキュリティをプロファイルごとに設定するスクリプト
 - 各項目に同じプロファイルの設定を行いたい際に使用
※プロファイルの数が少ない場合はプロファイルから設定を行った方が早い

### 使用方法
準備) 以下のコードのidListにまとめて入力したいプロファイルのID（上一桁をとったもの）を入力
 1. 「参照可能」チェックボックスを右クリック。
 2. 「検証」ボタンを押下。
 3. ブラウザ上のコンソールに以下を貼り付けて実行。

```java
// 編集可能
let idList = [""]; // チェックボックスに振られたIDの上一桁をとったもの
let len = idList.length;
let i = 0;
document.getElementById("r000000000000000").checked = true;
document.getElementById("r000000000000000").click();
document.getElementById("d000000000000000").checked = true;
document.getElementById("d000000000000000").click();
while (i < len) {
	let num = i++;
	document.getElementById( "d" + idList[num]).checked = true;
}


// 参照のみ
let idList = [""]; // チェックボックスに振られたIDの上一桁をとったもの
document.getElementById("r000000000000000").checked = true;
document.getElementById("r000000000000000").click();
document.getElementById("d000000000000000").checked = true;
document.getElementById("d000000000000000").click();
let len = idList.length;
let i = 0;
while (i < len) {
	let num = i++;
	document.getElementById( "d" + idList[num]).checked = true;
	document.getElementById( "r" + idList[num]).checked = true;
}

// 参照のみ・・・数式ver
let idList = [""]; // チェックボックスに振られたIDの上一桁をとったもの
let len = idList.length;
let i = 0;
document.getElementById("d000000000000000").checked = true;
document.getElementById("d000000000000000").click();
while (i < len) {
	let num = i++;
	document.getElementById( "d" + idList[num]).checked = true;
}
```