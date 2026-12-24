# Snap! Windy Clothesline (찰칵! 바람 빨랫줄) — Pi Network Hackathon 제출 가이드

## 1. 앱 기본 정보 (Pi Developer Portal 입력용)

- **App Name:** Snap! Windy Clothesline
- **Category:** Games / Entertainment
- **Short Tagline (EN):** A breezy one-thumb rooftop arcade game — snap laundry in the sunbeam and match colorful pairs!
- **Short Tagline (KO):** 바람 타고 날아오는 빨래를 햇살 존에서 집게로 집고, 같은 색 짝꿍을 맞추는 발랄한 옥상 아케이드 게임!

### Full Description (EN)
**Snap! Windy Clothesline** is an original, lighthearted 45-second arcade game designed specifically for mobile play inside **Pi Browser**.
- **Sunbeam Timing:** Tap drifting laundry items as they pass through the glowing Sunbeam Zone for a Perfect Snap & combo multiplier.
- **Pair Match Twist:** Clip two items of the same color and watch them zip together for a sparkling Pair Bonus!
- **Raincloud Pop & Fever Mode:** Burst grumpy rainclouds for bonus points and catch Golden Socks for 5 seconds of 2× Sun Fever.
- **Pi Network Utility:** Supports Pi SDK v2 authentication (`username`, `payments`) plus optional Testnet Pi micro-transactions for **+15s Bonus Time (0.1 π)** and cosmetic clothespin skins (**Rainbow 0.5 π**, **Golden 1.0 π**).
- **Global Ready:** Built-in Korean / English toggle (`EN / 한글`) and automatic light/dark rooftop themes.

### Full Description (KO)
**찰칵! 바람 빨랫줄(Snap! Windy Clothesline)**은 **Pi Browser**에서 가볍게 즐길 수 있는 오리지널 45초 원터치 아케이드 게임입니다.
- 바람 타고 날아오는 빨래를 가운데 **햇살 존**에서 찰칵 집어 퍼펙트 콤보를 쌓고, **같은 색 2개**를 모아 짝꿍 보너스를 터뜨립니다.
- 장난꾸러기 **먹구름**은 톡 터뜨려 무지개 점수를 얻고, **황금 양말**로 5초간 2배 피버 타임을 즐길 수 있습니다.
- **Pi SDK v2** 연동(로그인 및 테스트넷 결제 코드)과 **한·영 전환**, **집게 스킨 2종·+15초 보너스 타임**이 포함되어 있습니다.

## 2. 배포 방법 (무료 정적 호스팅)

1. `windy-clothesline-pi.html` 파일 이름을 `index.html`로 바꿔 **GitHub Pages / Vercel / Netlify**에 업로드합니다.
2. 발급된 HTTPS 주소를 **Pi Developer Portal → Develop → App URL**에 등록합니다.
3. 실제 Pi 결제 승인을 붙일 때는 Node/Flask 서버에서 아래 두 엔드포인트를 구현한 뒤, HTML 상단 `PI_CONFIG.BACKEND_URL`에 주소를 넣으시면 됩니다.
   - `POST /payments/approve` (Pi Platform API `/v2/payments/{paymentId}/approve` 호출)
   - `POST /payments/complete` (Pi Platform API `/v2/payments/{paymentId}/complete` 호출)
4. 백엔드를 아직 연결하지 않은 상태나 일반 브라우저에서는 **데모 모드**로 모든 기능을 바로 시연할 수 있습니다.
