```
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class CubeGenerator : MonoBehaviour {
	List<GameObject> goList = new List<GameObject>();
	public GameObject CubePrefab;
	void Start () {
		//int k = 0;
		for (int i = 0; i < 10; i++) {
			for(int j = 0; j<10;j++){
				GameObject go = Instantiate (CubePrefab);
				//goList[k].transform.position = new Vector3 (i, 0, j);
				//k++;
				goList.Add (go);
			}
		}
	}
	// Update is called once per frame
	void Update () {
		MoveToCircle ();
	}
	void MoveToCircle(){
		int k = 0;
		for (int i = 0; i < 10; i++) {
			for (int j = 0; j < 10; j++) {
				float time = Time.time;
				float dist = Vector3.Distance(GameObject.Find ("souce").transform.position, goList[k].transform.position);
				float x = i;
				float y = Mathf.Sin(time+dist);
				float z = Mathf.Cos(time+dist);
				goList[k].transform.position = new Vector3 (x, y, z);
				k++;
			}
		}
	}
}

```

