* オブジェクト間の距離を取得
  オブジェクト間の距離を取得するには一方のオブジェクトのtransform.position からもう一方のオブジェクトのtransform.position を減算（引
  き算）して得たVector3 型の値のプロパティ「magnitude 」からfloat (System.single 型として)取得することができる。

  `float オブジェクト間の距離 = (obuject1.transform.position-obuject2.transform.position).magnitude;`