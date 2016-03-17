
See the original gist page can be found at [Get Unity StreamingAssets file path with Android and iOS.](https://gist.github.com/amowu/8121334)

``` csharp
// Put your file to "YOUR_UNITY_PROJ/Assets/StreamingAssets"
// example: "YOUR_UNITY_PROJ/Assets/StreamingAssets/db.bytes"

string dbPath = "";

if (Application.platform == RuntimePlatform.Android)
{
  // Android
  string oriPath = System.IO.Path.Combine(Application.streamingAssetsPath, "db.bytes");
  
  // Android only use WWW to read file -> apk로 압축되어 있기 때문!
  WWW reader = new WWW(oriPath);
  while ( ! reader.isDone) {}
  
  // Application.persistentDataPath 폴더는 읽기/쓰기 가능하므로 이 폴더로 파일을 옮긴 다음
  realPath = Application.persistentDataPath + "/db";
  System.IO.File.WriteAllBytes(realPath, reader.bytes);
  
  // persistentDataPath 폴더의 경로를 반환.
  dbPath = realPath;
}
else
{
  // iOS
  dbPath = System.IO.Path.Combine(Application.streamingAssetsPath, "db.bytes");
}
```



