
아래의 내용은 Unity 5.3.x 버전을 기준으로 테스트 및 확인한 내용과 꽤(?) 자주 나오는 질문들과 관련한 내용들에 대한 정리. (5.2.x 등 이전 5.x 버전에서도 동일할 수 있지만 확인해 보지 않음)

## Switching Build Target

[BuildPipeline.BuildAssetBundles](http://docs.unity3d.com/ScriptReference/BuildPipeline.BuildAssetBundles.html) 호출시 [BuiltTarget](http://docs.unity3d.com/ScriptReference/BuildTarget.html)을 현재 Build Setting과 다른 플랫폼으로 설정한 경우 에셋 번들후 Build Setting의 타겟 플랫폼이 AssetBundle 빌드시 설정한 타겟 플랫폼으로 변경된다. 정확하게는 
[BuildPipeline.BuildAssetBundles](http://docs.unity3d.com/ScriptReference/BuildPipeline.BuildAssetBundles.html)를 호출하는 시점에서 변경이 일어 난다. 그래서 타겟 플랫폼 변경시 변경된 플랫폼으로 텍스쳐 등의 에셋을 다시 임포트하는 것도 이전 버전의 Unity들과 동일. [Cache Server](http://docs.unity3d.com/Manual/CacheServer.html)를 사용하고 있더라도 시간이 많이 걸리는 것은 여전하므로 주의를 요함. 

Unity 5.x 에서 Build Setting의 플랫폼 변경 없이 - 에셋을 변경된 플랫폼에 맞게 다시 임포트하는 일 없이 - 에셋 번들의 빌드가 가능하도록 변경된 줄 알았는데 착각이었던듯. -_-

## Scene AssetBundles

### 다른 프로젝트에서 에셋 번들로 빌드한 scene의 사용

Scene을 에셋 번들로 사용하는 경우 동일한 Unity 프로젝트에서 빌드한 에셋 번들을 사용해야 한다. 

1. 프로젝트 크기가 계속해서 커지는 것을 막기 위해서 레벨 관련한 리소스들만 별도의 Unity 프로젝트 B에 생성
2. B에서 Scene 파일을 에셋 번들로 빌드해서 생성. 
3. 원래의 프로젝트 A에서 B 프로젝트에서 생성한 에셋 번들(scene)을 읽어 들이는 경우 에셋 번들에서 참조하는 스크립트들이 A 프로젝트에 존재하더라도 _Missing Reference..._ 경고가 출력되고 해당 스크립트가 모두 빠져 있는 현상이 나타난다. 
4. 결론은 scene 파일의 경우 동일한 프로젝트 내에서 빌드해서 사용해야 한다는 점에 주의. 

### 여러 개의 scene을 에셋 번들로 빌드하는 방법에 따른 파일 크기의 차이. 

**가정**: a, b, c, d, e의 다섯 개의 scene 파일이 있고 이들 scene의 일부 GameObject들은 동일한 텍스쳐 및 메쉬 파일을 공유하고 있다. 텍스쳐 t1, t2  파일을 a, b, c, d, e에서 사용하고 있고 메쉬 데이터 m1, m2, m3, m4 역시 다섯 개의 scene 파일에서 사용한다고 가정. (a 씬 파일에서는 m1 메쉬를 b 씬 파일에서는 m2 메쉬를 c 씬에서는 m1, m2 메쉬를 사용하는 식) 그리고, scene 간에 서로 공유하는 prefab은 없다고 가정. 

이들 scene들을 에셋 번들로 생성하는 방법은 다음의 두 가지 경우를 생각할 수 있다. 

1. [a, e] 다섯 개의 scene 파일을 scenebundle이라는 하나의 에셋 번들로 만드는 경우.
2. [a, e] 다섯 개의 scene 파일을 모두 개별 에셋 번들로 만드는 경우. scenebundle-a, scenebundle-b etc.

**결과:** 결론은 1의 방법이 파일 크기가 훨씬 작다. 

1의 경우 각 씬마다 중복되는 리소스들에 대한 의존 관계를 고려해서 에셋 번들을 생성하지만 2의 경우에는 리소스들의 의존 관계를 고려하지 않고 씬마다 해당 리소스를 포함시켜 전체 크기는 2의 경우가 1의 경우보다 5배 가량 크다. 

## Application.streamingAssetsPath 경로

Uniyt 4.x에서 streamingAssetsPath의 경로가 타겟 플랫폼마다 다른 이유로 아래와 같은 방법을 사용.

``` csharp
string GetStreamingAssetsPath()
{
    if (Application.platform == RuntimePlatform.IPhonePlayer)
        return Application.dataPath + "/Raw";
    else if (Application.platform == RuntimePlatform.Android)
        return "jar:file://" + Application.dataPath + "!/assets/";
    else
        return Application.dataPath + "/StreamingAssets";
}
```

5.x에서는 더 이상 실행시 플랫폼별로 경로를 지정할 필요가 없도록 변경. 

``` csharp
string GetStreamingAssetsPath()
{
    return Application.streamingAssetsPath;
}
```

안드로이드의 경우 apk로 압축된 파일 내에 StreamingAsset 폴더의 파일들이 존재하므로 파일 읽기로는 접근이 안되고 [WWW](http://docs.unity3d.com/ScriptReference/WWW.html)를 사용해야 한다. 

안드로이드에서 StreamingAssets 폴더의 파일을 [Application.persistentDataPath](http://docs.unity3d.com/ScriptReference/Application-persistentDataPath.html) 경로로 옮긴 후 해당 경로에서 파일을 접근하는 방법에 대한 코드는 [여기](https://github.com/kimsama/Unity5-AssetBundleSetting/wiki/streamingAssetsPath)에서 확인 가능.

## 에셋번들 파일 이름

Unity 5.x에서 새로 변경된 방법으로 에셋 번들을 만드는 경우 _**에셋 번들의 이름은 소문자로만 생성**_된다는 점에 주의. Windows에서는 파일 이름의 대소문자 구분이 없으므로 에디터 상에서 로딩시 문제가 없는 경우도 파일 이름의 대소문자 철자 구분으로 iOS 등에서는 파일 읽기가 실패하는 경우가 발생할 수 있기 때문에 에셋 번들 파일 이름에 주의할 것. (이 경우에 한해서는 모두 소문자를 사용하는 것이 마음 편하다)

## 핑크색 텍스쳐

Unity에서 핑크색 텍스쳐가 표시되는 경우 Material이 문제인 경우가 십중팔구다. 해당 오브젝트의 머티리얼을 Inspector뷰에서 확인해서 텍스쳐가 제대로 설정되어 있음에도 핑크색으로 표시 된다면 Shader를 찾지 못해서 발생하는 문제이다.

Build Setting에서 타겟 플랫폼이 iOS(혹은 Andorid)로 설정이 되어 있는 상태에서 에셋 번들을 동일한 타겟 플랫폼으로 빌드한 후 에셋 번들을 로딩하면 텍스쳐들이 핑크색으로 표시되는데 이 문제는 에디터에서 읽어 들인 에셋 번들에 포함된 오브젝트의 Shader를 찾지 못해서 발생하는 문제이다. 

아래 코드에서처럼 에디터 상에서는 [Shader.Find](http://docs.unity3d.com/ScriptReference/Shader.Find.html)로 직접 해당 Shader를 찾아서 설정해 주면 에디터와 디바이스와 에셋번들을 일일이 빌드하지 않고도 문제를 해결할 수 있다. 
``` csharp
#if UNITY_EDITOR
    Shader shader = Shader.Find(shaderName);
    Renderer renderer.sharedMaterial.shader = shader;
#endif
```

([Shader.Find](http://docs.unity3d.com/ScriptReference/Shader.Find.html) 함수의 인자인 _shaderName_은 shader 파일의 파일 이름이 아니라 shader 코드 내의 Shader 이름이라는 점에 주의.)

## ScriptableObject

아래는 Unity 4.x의 내용, 5.x에서도 동일한지는 확인이 필요. 

* ScriptableObject를 상속한 클래스는 에셋번들에 포함되지 않는다. 
* CollectDependencies을 지정하거나 명시적으로 에셋번들에 넣지 않으면 번들을 읽어 들일 때 _"The referenced script on this Behaviour is missing!"_  경고가 표시
* 프로젝트의 스크립트는 실행 파일에 항상 포함되는데, ScriptableObject만은 예외인 듯.
* 에셋번들에 ScriptableObject을 상속한 데이터 등을 포함 할 때 주의할 것.
* 명시적으로 에셋번들에 넣고 싶을 때는 [MonoScript.FromScriptableObject()](http://docs.unity3d.com/ScriptReference/MonoScript.FromScriptableObject.html)를 사용하는 것도 하나의 방법.


## ETC

iOS에서만 발생하는 메모리 누수에 대한 보고
* [AssetBundle.LoadFromMemoryAsync leak memory](http://answers.unity3d.com/questions/1137151/ios-assetbundleloadfrommemoryasync-leak-memory.html)

디바이스상에서 ASSETBUNDLE.LOADFROMMEMORY 호출이 ASSETBUNDLE.LOADFROMFILE 보다 더 많은 메모리를 사용한다는 보고가 있다. 
* [ASSETBUNDLE.LOADFROMMEMORY USES MORE MEMORY ON DEVICE THAN ASSETBUNDLE.LOADFROMFILE](https://issuetracker.unity3d.com/issues/assetbundle-dot-loadfrommemory-uses-more-memory-on-device-than-assetbundle-dot-loadfromfile)