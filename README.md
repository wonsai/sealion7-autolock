# 씨라이언7 오토락

BYD 씨라이언7용으로 이름과 패키지명만 바꾼 비공식 오토락 앱 두 가지입니다. 개인 사용 목적이며 BYD와 무관합니다.

| 폴더 | 원본 | 방식 |
| --- | --- | --- |
| `app-src` | [PoorGrammerA/BydAutoLock](https://github.com/PoorGrammerA/BydAutoLock) | BYD 클라우드 API로 잠금/해제 |
| `ble-src` | [PoorGrammerA/BydBleAutoLock](https://github.com/PoorGrammerA/BydBleAutoLock) | 블루투스(BLE)로 차량 직접 제어 |

원본 대비 변경점은 앱 이름과 `applicationId`뿐입니다. 각 폴더의 `LICENSE`(MIT)와 `README.md`는 원본 그대로입니다.

## 빌드

JDK 17과 Android SDK가 필요합니다. 각 폴더에서 실행합니다.

```powershell
.\gradlew.bat assembleDebug
```

빌드된 APK는 이 저장소의 Releases에 있습니다.

## 주의

- BLE 버전은 원작자가 한국(KR) 서버와 아토3 조합에서만 검증했습니다. 씨라이언7 동작은 확인되지 않았습니다.
- 실물 키를 항상 지니고, 첫 테스트는 주차 상태에서 하세요.
- 차대번호, 인증 값, 로그는 공개된 곳에 올리지 마세요.
