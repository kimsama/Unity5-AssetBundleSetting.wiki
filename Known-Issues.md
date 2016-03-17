
Unity 5.3.x 기준

## Switching Build Target

BuildPipeline.BuildAssetBundles 호출시 BuiltTarget을 현재 Build Setting과 다른 플랫폼으로 설정한 경우 에셋 번들후 Build Setting의 Target Platform이 AssetBundle 빌드시 설정한 타겟 플랫폼으로 변경된다. 정확하게는 BuildPipeline.BuildAssetBundles를 호출하는 시점에서 변경이 일어 난다. 그래서 타겟 플랫폼 변경시 변경된 플랫폼으로 텍스쳐 등의 에셋을 다시 임포트하는 것도 이전과 동일. Cache Server를 사용하고 있더라도 시간이 많이 걸리는 것은 여전하므로 주의를 요함. 

Unity 5.x 에서 Build Setting의 플랫폼 변경 없이 - 에셋을 변경된 플랫폼에 맞게 다시 임포트하는 일 없이 - 에셋 번들의 빌드가 가능하도록 변경된 줄 알았는데 착각이었던듯. -_-

## Scene AssetBundles

### 다른 프로젝트에서 에셋 번들로 빌드한 scene의 사용

Scene을 에셋 번들로 사용하는 경우 동일한 Unity 프로젝트에서 빌드한 에셋 번들을 사용해야 한다. 

1. 프로젝트 크기가 계속해서 커지는 것을 막기 위해서 레벨 관련한 리소스들만 별도의 Unity 프로젝트 B에 생성
2. B에서 Scene 파일을 에셋 번들로 빌드해서 생성. 
3. 원래의 프로젝트 A에서 B 프로젝트에서 생성한 에셋 번들(scene)을 읽어 들이는 경우 에셋 번들에서 참조하는 스크립트들이 A 프로젝트에 존재하더라도 Missing Reference 경고가 출력되고 해당 스크립트가 모두 빠져 있는 현상이 나타난다. 
4. 결론은 scene 파일의 경우 동일한 프로젝트 내에서 빌드해서 사용해야 한다는 점에 주의. 

### 여러 개의 scene을 하나의 에셋 번들로 빌드해서 사용하기 



## ETC