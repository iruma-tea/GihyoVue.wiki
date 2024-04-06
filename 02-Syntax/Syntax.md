# 2. 構文

## 2.1. リアクティブ変数の用意と値の書き換え
`const 変数 = ref(値);`  
`変数名.value = 新しい値`;

## 2.2. 算出プロパティ computed
`const 変数名 = computed (`   
&nbsp;&nbsp;&nbsp;&nbsp;`(): 計算結果のデータ型 => { `    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`計算処理;`  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`return 計算結果;`    
&nbsp;&nbsp;&nbsp;&nbsp;`}`   
`);`
