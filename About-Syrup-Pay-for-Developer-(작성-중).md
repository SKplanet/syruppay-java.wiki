# Introduction
본 문서는 “Syrup Pay Payment Service” (이하 “Syrup Pay”)를 통한 결제 서비스를 제공하기 위해 필요한 외부 구성요소와의 연동 규격을 정의하고 Web(PC/Mobile 포함), App(Android/iOS) 환경에서의 Syrup Pay 연결을 위한 방법 및 Sample Codes를 포함합니다. 

# 용어정리
### 가맹점 (Merchant, mct)
사용자의 요청에 따라 Syrup Pay를 사용하는 Online/Offline Merchant를 의미합니다. 가맹점이 되기 위해서는, 사전 가맹점 계약체결을 통해 Syrup Pay에 유효 가맹점으로 등록되어 가맹점 ID와 Secret을 부여 받아야 합니다.

### 가맹점 Client
가맹점에서 제공하는 사용자 접점을 의미합니다. 가맹점에서 제공하는 Web Site나 Mobile Application 등이 이에 해당합니다.

### 가맹점 토큰
가맹점과 Syrup Pay 간의 거래인증, 회원가입, 설정 연결 시 필요한 토큰입니다. 거래 시에는 토큰에 최종 결제금액과 상품정보 등 거래에 필요한 최종 값을 가맹점에서 Syrup Pay로 전달할 때 사용하며 Syrup Pay는 해당 토큰이 유효한 경우에만 가맹점에서의 요청을 정상처리 합니다. 

### 자격증명 (SSOCredential, Single-Sign-On Credential)
가맹점 계약에 따라 Single-Sign-On 협약이 된 경우, 가맹점에서는 Syrup Pay에게 해당 가맹점의 사용자별 Unique한 SSOCredential 발급을 요청할 수 있습니다. Syrup Pay는 발급된 SSO Credetial 값이 유효한 가맹점 토큰에 포함되어 있을 경우, 정의된 SSO 정책에 따라 추가 Syrup Pay 로그인 절차 없이 결제 PIN 입력만으로 Syrup Pay 결제가 가능합니다. 만약 가맹점이 회원을 보유하고 있지 않은 경우는 자격증명관련 연동 부분은 skip할 수 있습니다.

# Supported Platform
Syrup Pay는 Web 기반의 Javascript Library 또는 Native Code 기반의 SDK (Android, iOS)모두를 제공합니다.

# Workflow
Syrup Pay의 실행 구조와 workflow를 간단하게 설명합니다.

## Case1) 가맹점이 Syrup Pay의 자동로그인 기능을 기능을 이용할 경우,
가맹점이 자체 회원 체계를 보유하고 있다면 Syrup Pay와 Single-Sign-On 기능을 이용할 수 있 구조는 다음과 같습니다. 

![가맹점이 Syrup Pay의 자동로그인 기능을 이용할 경우](https://raw.githubusercontent.com/skplanet/syruppay-java/release/1.3/doc/images/syrup_pay_case1.png)

시럽페이는 결제시 가맹점과 거래인증및 거래승인 단계를 거쳐 결제를 진행합니다. 
### Step1) 거래인증 (1-1, 1-2 단계)
* 먼저 가맹점에서 거래승인 요청을 하려면 Syrup Pay Client Library에 거래 인증을 위한 Token값을 전달해 야 합니다. 이를 위해 가맹점 Client는 가맹점 서버에게 Token 생성을 요청합니다 (1-1), 
* 가맹점에서는 거래승인을 위한 Token을 생성하는데, Syrup Pay와의 Single-Sign-On 위해서는 Syrup Pay에게 자격증명 발행을 요청합니다. (1-2). 가맹점 서버는 거래 승인을 위한 Token값을 생성하여 가맹점 Client에 전달합니다.  
* 가맹점 Client는 Syrup Pay Client Library에게 거래 승인요청을 하게 되면 Syrup Pay에서 적절한 UI를 Display하고 사용자가 PIN입력하여 거래 승인을 수행하면 거래인증 결과를 가맹점 Client에 전달합니다.

### Step 2) 거래 승인 (3,4 단계)
* 가맹점 Client는 Syrup Pay로 부터 전달받은 거래인증 값을 가맹점 Server로 전달합니다 (3). 
* 가맹점 서버는 거래 Syrup Pay API서버로 거래 승인을 요청합니다, Syrup Pay API서버는 거래 승인을 수행하고 그 결과를 가맹점 서버로 전달합니다(4). 
* 가맹점 서버는 거래승인 성공 또는 실패 여부와 관련정보를 가맹점 Client에 전달합니다

## Case2) 가맹점과 Syrup Pay간의 자동로그인 기능이 필요 없는경우,
위의 경우와 동일하지만 거래인증 단계에서 Syrup Pay와 연동할 필요가 없기 때문에 아래와 같이  1-2단계가 생략 됩니다.

![가맹점과 Syrup Pay간의 자동로그인 기능이 필요 없는 경우](https://raw.githubusercontent.com/skplanet/syruppay-java/release/1.3/doc/images/syrup_pay_case2.png)

# Getting Started
Syrup Pay는 Web 기반의 Javascript Library 또는 Native SDK (Android, iOS)모두를 기본 제공합니다. Web 기반 연동일 경우 아래 내용을 참고하여 개발을 진행하면 됩니다. Native SDK 기반도 아래 Step과 동일하나  Client API를 호출하는 부분만 다릅니다. Native SDK 기반 연동 내용은 여기를 참고 하시면 됩니다.

## 결제 수행
Syrup Pay로 결제를 수행하기 위해 가맹점에서 수행해야될 Task는 다음과 같습니다.

#### 1. Syrup Pay로 부터 가맹점 ID 및 Secret을 부여 받고 서버정보를 Syrup Pay에 전달합니다.
 * 가맹점 ID : sample_id, 가맹점 Secret : WXpUuHbArT8G0aAyobieCQ4x9cxWH3cE

#### 2. (Server)거래 인증을 위해 가맹점 거래인증 Token을 생성합니다.
 * 자세한 가맹점 Token 생성은 syruppay-token 라이브러리를 참조하시기 바랍니다.
 * Syrup Pay와 Single-Sign-On 기능을 적용하려면 Syrup Pay 인증서버와 기 가입회원 확인 및 자격증명 발행요청 API를 개발하여 개맹점 사용자별 SSO Credential을 발급 받습니다.

개발 환경
* Java 1.5 이상

Gradle 빌드 시
```groovy
dependencies {
     compile 'com.skplanet.syruppay:syruppay-token:1.2.30'
}

```

Maven 빌드 시
```xml
<dependencies>
	<dependency>
		<groupId>com.skplanet.syruppay</groupId>
		<artifactId>syruppay-token</artifactId>
		<version>1.2.30</version>
	</dependency>
</dependencies>
```

SSO로 자동 로그인 후 결제가 가능한 토큰 생성
```java
String token = new SyrupPayTokenBuilder().of("가맹점 ID")
                    .login() 
                        .withMerchantUserId("가맹점의 회원 ID 또는 식별자")
                        .extraId("핸드폰과 같이 회원 별 추가 ID 체계가 존재할 경우 입력") // Optional
                        .withSsoCredential("발급 받은 SSO")
                    .and()
                    .pay()
                        .withOrderIdOfMerchant("가맹점에서 관리하는 주문 ID")
                        .withProductTitle("제품명")
                        .withProductDetails(
                            "http://deal.11st.co.kr/product/SellerProductDetail.tmall?method=getSellerProductDetail&prdNo=1122841340",
                            "http://deal.11st.co.kr/product/SellerProductDetail.tmall?method=getSellerProductDetail&prdNo=1265508741"
                            )
                        .withLanguageForDisplay(PayConfigurer.Language.KO)
                        .withAmount(50000)
                        .withCurrency(PayConfigurer.Currency.KRW)
                        .withShippingAddress(new PayConfigurer.ShippingAddress("137-332", "서초구 잠원동 하나아파트", "1동 1호", "서울", "", "kr"))
                        .withDeliveryPhoneNumber("01011112222")
                        .withDeliveryName("배송 수신자")
                        .withInstallmentPerCardInformation(new PayConfigurer.CardInstallmentInformation("카드구분 코드", "할부정보. ex. NN1;NN2;YY3;YY4;YY5;NH6"))
                        .withBsAbleToExchangeToCash(false)
                        .withPayableRuleWithCard(PayConfigurer.PayableLocaleRule.ONLY_ALLOWED_KOR)
                    .and()
                    .generateTokenBy("가맹점에게 전달한 비밀키");
```

#### 3. (Client) 가맹점 서버로 부터 가맹점 거래인증 Token을 넘겨받아 시럽페이 거래인증 요청 API를 호출하여 Syrup Pay 결제 Page를 띄웁니다.
 * Syrup Pay의 결제 Page는 팝업 형태 또는 Page 전환형태로 띄울 수 있습니다. 일반적으로 PC환경에서는 팝업형태, Mobile에서는 Page 전환형태가 권장됩니다. 
팝업형태의 API
``` javascript
function pay(token, returnUrl) {
    skplanet.syruppay.getPaymentAuth(token, returnUrl, paymentSuccessCallback, paymentFailureCallback );
}
```
Page 전환형태의 API
``` javascript
function pay(token, returnUrl) {
    skplanet.syruppay.getPaymentAuth(token, returnUrl, paymentSuccessCallback, paymentFailureCallback );
}
```

#### 4. (Client, Server) Syrup Pay 결제 Page에서 사용자가 유효한 PIN을 입력하면 Syrup Pay에서 거래인증 결과를 가맹점 Client로 전달합니다. 가맹점 Client는 해당 값을 이용하여 가맹점 서버에게 거래 승인 요청을 해야 합니다. 
 * 가맹점 Server는 거래 승인 요청 API를 개발해야 합니다. (본 규격서에서 정의하지 않습니다.)
 * 가맹점 Client에서는 가맹점 서버로 부터 거래 인증 결과를 받을 때까지 적절한 UI 표시를 해야 합니다. (ex, 결제 중입니다…Loading Page 노출)

#### 5. (Server) 가맹점 서버는 Syrup Pay에 거래승인 요청 API를 호출 하고 그 결과를  가맴점 Client에 전달합니다.
 * 거래 승인 요청에 대한 응답을 받지 못한경우 (Timeout등 발생) 정상거래가 일어났는지 알 수 가 없으므로 해당 거래에 대해서는 반드시 거래 망취소 요청을 해야 합니다.

#### 6. (Client) 가맹점 Client는 거래 승인 결과에 따라 적절한 사용자 UI 를 구성합니다 . (결제 성공 또는 실패 UI)

## 회원 가입
Syrup Pay로 회원 가입만 별도로 수행하기 위해서는 다음과 같은 절차를 따르면 됩니다. 
(Editor’s Note: 4.1의 결제 진행과정에서도 Syrup Pay회원이 아닌경우 회원가입을 수행할 수 있습니다. 따라서, 가망점에서 Syrup Pay 회원가입을 위한 별도의 링크를 제공할 때만 아래 내용을 개발하시면 됩니다.)

#### 1. Syrup Pay로 부터 가맹점 ID 및 Secret을 부여 받고 서버정보를 Syrup Pay에 전달합니다.

#### 2. (Server) 가맹점 Client에서 Syrup Pay결제시 요청하는 가맹점 Token 전달 API를 개발합니다.

#### 3. (Server)거래 인증을 위해 가맹점 거래인증 Token을 생성기능을 개발합니다.
 * 가맹점 Token의 규격은 본 규격서에 기술되어 있습니다.

#### 4. (Client) 가맹점 서버로 부터 가맹점 oken을 넘겨받아 시럽페이 회원가입 요청 API를 호출합니다.
 * Syrup Pay의 회원가입 Page는 팝업 형태 또는 Page 전환형태로 띄울 수 있습니다. 일반적으로 PC환경에서는 팝업형태, Mobile에서는 Page 전환형태가 권장됩니다. 팝업형태의 API는 여기, Page 전환형태의 API는 여기를 참고 하세요.

#### 5. (Client, Server) Syrup Pay 회원가입에 대한 결과를 넘겨 받으면 Client에서는 적절한 UI(회원가입 완료 축하 Message 등)처리를 수행합니다.

# Security Requirements
해당 Interface에서 별도 정의하지 않는 한, Syrup Pay의 모든 요청 및 응답은 HTTPS 기반으로 수행하며 Syrup Pay 서버는 **보안 취약성이 있는 SSL Protocol을 허용하지 않고 TLS Protocol 만**을 허용합니다.

가맹점에서 Syrup Pay로의 모든 요청 및 응답은 JWS(JSON Web Signature) 또는 JWE(JSON Web Encryption) 형식으로 전달되어야 하고 응답 유효성(위/변조 여부) 확인을 수행해야 합니다.
개발 편의를 위해, 가맹점 Server 단의 JWS/JWE Library(Java 기반)를 제공하고, 가맹점의 Web Site에서 Syrup Pay 결제 연동에 필요한 “Syrup Pay Client Library”를 함께 제공합니다.