数値と文字列は、以下のような方法で変換することができます。 
* 数値から文字列へ変換する方法 • 長さ0の文字列と数値を連結する
```javascript
let val = "" + 数値;
```
* String型を利用して、文字列リテラルに変換する  
```javascript
let val = new String(数値).toString();
```  
または  
```javascript
let val = new String(数値);
```
* 文字列から数値へ変換する方法(parseIntやparseFloatを使用する)  
```javascript
let str = "123px";
let str2 = "234.25em";
let val1 = parseInt(str);
let val2 = parseInt(str2);
let val3 = parseFloat(str);  
let val4 = parseFloat(str2);
```
"px"などの単位は無視して数値に変換されます
