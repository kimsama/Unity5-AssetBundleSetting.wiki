
Unity 5.3.x 기준

## Switching Build Target

BuildPipeline.BuildAssetBundles 호출시 BuiltTarget을 현재 Build Setting과 다른 플랫폼으로 설정한 경우 에셋 번들후 Build Setting의 Target Platform이 AssetBundle 빌드시 설정한 타겟 플랫폼으로 변경된다. 정확하게는 BuildPipeline.BuildAssetBundles를 호출하는 시점에서 변경이 일어 난다. 그래서 타겟 플랫폼 변경시 변경된 플랫폼으로 텍스쳐 등의 에셋을 다시 임포트하는 것도 이전과 동일. Cache Server를 사용하고 있더라도 시간이 많이 걸리는 것은 여전하므로 주의를 요함. 

Unity 5.x 에서 Build Setting의 플랫폼 변경 없이 - 에셋을 변경된 플랫폼에 맞게 다시 임포트하는 일 없이 - 에셋 번들의 빌드가 가능하도록 변경된 줄 알았는데 착각이었던듯. -_-

## Scene AssetBundles


## ETC