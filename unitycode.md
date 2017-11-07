* オブジェクト間の距離を取得
  オブジェクト間の距離を取得するには一方のオブジェクトのtransform.position からもう一方のオブジェクトのtransform.position を減算（引
  き算）して得たVector3 型の値のプロパティ「magnitude 」からfloat (System.single 型として)取得することができる。

  `float オブジェクト間の距離 = (obuject1.transform.position-obuject2.transform.position).magnitude;`
* オブジェクトを連続的に回転させる
"from"という角度から"to"という角度へ、"t"という割合だけ寄った角度を計算してくれる。ここで、"t"は0から1までの少数である。
このサンプルでは、はじめ"from"という角度を向いていたオブジェクトが、1秒かけてゆっくりと"to"という角度を向く、という処理を行っている。

`Quaternion from;`

`Quaternion to;`

`float t = 0;`

`public void Update()`

`{`

   ` if(t < 1)`

     `   t += Time.deltaTime;`
`
    transform.rotation = Quaternion.Slerp(from, to, t);
`
`
}
`