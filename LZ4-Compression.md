
### Unity 5.3.x LZ4 압축

* 유니티 5.3.x부터 LZ4 실시간 decompress를 지원.
* 5.3 버전 이전에는 LZMA로 압축된 에셋번들을 LoadFromCacheOrDownload로 받으면 캐쉬폴더에 무압축 형태로 저장.
* 5.3.x 버전부터는 [Caching.compressionEnabled](http://docs.unity3d.com/ScriptReference/Caching-compressionEnabled.html) = true 일때(기본값이 true) LZMA로 받은 파일을 캐쉬로 저장할때 LZ4형식으로 저장
** LoadFromCacheOrDownload을 쓰는 경우 에셋번들을 생성시에 LZ4로 압축할 필요는 없다.
* LZ4압축은 LZMA 보다 일반적으로 50%정도 더 크지만, [chunk base compress](http://docs.unity3d.com/Manual/AssetBundleCompression.html)라서 실시간 decompress가 엄청나게 빠른 것이 특징.
* LZMA압축 1기가 기준으로 LZ4가 1.6기가, 무압축은 3기가.

### Application.persistentDataPath에 저장하는 방법

1. LZMA형식으로 다운받아서, 압축을 해제
2. LZ4형식으로 다시 직접 압축하여 원하는 위치에 저장
3. LoadFromFileAsync등으로 불러온다.

### References

[LZ4 Compression for Asset Bundles](https://docs.google.com/document/d/1XZSLTY54w8hfrU4t5G8FRS8C1jlAWVoXKjDEHJQs6a8/edit#)
