# 라우럴! 광고 설정

Android와 iOS 앱은 AdMob에 미출시 앱으로 등록했다. **홈 화면 배너**와 **공연 결과 배너** 광고 단위를 각각 만들고 동영상 형식과 자동 새로고침을 껐다. 홈은 조작 영역과 떨어진 하단에, 전체 결과 화면은 상단에 320×50 배너를 표시한다. 화면이 좁거나 낮으면 해당 공간을 게임 조작에 사용한다. 공연 시작, 점수 저장과 다음 공연 이동은 광고 요청과 독립적으로 진행된다.

| 플랫폼 | AdMob 앱 ID | 홈 화면 배너 단위 ID | 공연 결과 배너 단위 ID |
| --- | --- | --- | --- |
| Android | `ca-app-pub-6973627802571104~5381884148` | `ca-app-pub-6973627802571104/6073017851` | `ca-app-pub-6973627802571104/2288816940` |
| iOS | `ca-app-pub-6973627802571104~7269680883` | `ca-app-pub-6973627802571104/1173586955` | `ca-app-pub-6973627802571104/4260374163` |

Android 앱 ID는 [AndroidManifest.xml](../android/app/src/main/AndroidManifest.xml), iOS 앱 ID는 [Info.plist](../ios/Runner/Info.plist)에 연결했다. 광고 단위 선택과 로딩은 [festival_ads.dart](../lib/festival_ads.dart)에서 관리한다.

## 테스트 빌드

- Android와 iOS 빌드에 `--dart-define=LAUREOL_ADS_MODE=test`를 넣으면 Google 공식 샘플 배너를 사용한다. GitHub의 iOS 내부 TestFlight 작업에서는 `test_ads=true`로 고른다. 설정에서 **홈 화면 광고 허용**을 켜고 홈으로 돌아오면 샘플 홈 배너를 확인할 수 있다. 결과 화면은 설정이나 전체 공연 결과에서 별도로 허용할 수 있다. [Google 테스트 광고 안내](https://developers.google.com/admob/flutter/test-ads)
- 기본 개발 빌드 모드는 `off`다. GitHub의 iOS App Store 작업은 `live`를 사용한다. Android 운영 빌드에는 `--dart-define=LAUREOL_ADS_MODE=live`를 넣는다.
- 운영 광고는 사용자가 허용한 화면에서만 UMP 갱신과 광고 요청을 시작한다. 기존 결과 화면 광고 동의는 해당 화면에만 적용한다. Google의 추가 동의가 필요하면 결과 화면에서 양식을 띄우며, 홈 화면에서는 동의가 갖춰질 때까지 배너를 숨긴다. 광고는 비개인화로 요청하고 앱 제공자 식별자는 끈다. 설정에서 화면별 광고 허용을 철회하거나 필요한 경우 Google 개인정보 옵션을 열 수 있다. [Google Flutter UMP 안내](https://developers.google.com/admob/flutter/privacy)
- 배너 옆의 **광고 정보**에서 표시 기준을 확인할 수 있다. **광고 신고**는 광고 응답 ID와 표시 시각이 담긴 고객지원 메일 초안을 연다. 광고 검토 센터에서 응답 ID로 해당 광고를 확인할 수 있다. [광고 응답 ID 안내](https://developers.google.com/admob/ios/response-info)

## 운영 광고 준비

1. AdMob 계정 소유자가 **지급**에서 결제 프로필을 완료한다. 현재 콘솔에 결제 설정 미완료가 표시된다.
2. 각 앱을 출시한 뒤 공식 스토어 등록정보를 AdMob의 해당 iOS·Android 앱에 연결한다.
3. 스토어 개발자 웹사이트의 도메인 루트에 [app-ads.txt](https://jordonpark.github.io/app-ads.txt)를 게시하고 AdMob에서 소유권 확인과 앱 검토 상태를 확인한다. [Google app-ads.txt 게시 안내](https://support.google.com/admob/answer/9363762) · [Google 앱 검증 안내](https://support.google.com/admob/answer/14538460)
4. 운영 지역과 앱 설정에 맞춰 AdMob 개인정보 메시지를 게시하고, 제출하는 스토어의 개인정보 공개 항목을 SDK 설정에 맞춰 확인한다. [Google Mobile Ads 개인정보 공개 안내](https://developers.google.com/admob/ios/privacy/data-disclosure)

## App Store Connect 앱 개인정보

**앱 개인정보 → 시작하기**에서 데이터 수집에 **예**를 선택한다. 아래 표는 iOS의 Google Mobile Ads 13.12.0 및 UMP 3.1.0에 포함된 개인정보 매니페스트를 현재 앱 설정에 대조한 입력 기준이다. 현재 앱은 제3자 배너를 사용하고 개발자 자체 광고·마케팅에는 이 데이터를 사용하지 않는다. 점수와 환경설정은 기기에만 저장한다. [Apple 입력 안내](https://developer.apple.com/help/app-store-connect/manage-app-information/manage-app-privacy/) · [Google의 iOS 데이터 공개 안내](https://developers.google.com/admob/ios/privacy/data-disclosure)

| Apple 데이터 유형 | 수집 목적 | 사용자에 연결 |
| --- | --- | --- |
| 대략적인 위치 (Coarse Location) | 제3자 광고, 분석, 앱 기능 | 예 |
| 기기 ID (Device ID) | 제3자 광고, 분석 | 예 |
| 제품 상호 작용 (Product Interaction) | 제3자 광고, 분석, 앱 기능 | 예 |
| 광고 데이터 (Advertising Data) | 제3자 광고, 분석 | 예 |
| 충돌 데이터 (Crash Data) | 분석 | 아니요 |
| 성능 데이터 (Performance Data) | 제3자 광고, 분석, 앱 기능 | 아니요 |
| 기타 진단 데이터 (Other Diagnostic Data) | 제3자 광고, 분석 | 아니요 |

앱은 ATT를 요청하지 않고 Google에 비개인화 요청을 보낸다. 게시 전 **추적에 사용** 항목을 검토할 때는 Google Ads의 기기 ID 매니페스트가 SDK 전체 기능에서 추적 가능성을 표시하는 점도 고려한다. Apple은 타사 앱·사이트의 데이터와 광고 또는 광고 측정에 연결하는 행위까지 추적으로 정의한다. [Apple의 추적 정의](https://developer.apple.com/app-store/app-privacy-details/#tracking) · [Google의 iOS ATT 및 IDFA 안내](https://developers.google.com/admob/ios/privacy/idfa)
