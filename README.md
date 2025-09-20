# MPS XRPL Source Code

XRPL 기반 자동 정산 시스템의 핵심 소스코드입니다.

## 📁 파일 구조

```
mps-xrpl-source/
├── server.js          # XRPL 트랜잭션 실행 백엔드
├── package.json       # 의존성 설정
└── README.md          # 프로젝트 문서
```

## 🚀 주요 기능

### XRPL 트랜잭션 타입
- **TrustSet**: MPS 토큰 발행 및 신뢰선 설정
- **Payment**: IOU 토큰 전송 (정산 처리)

### API 엔드포인트
- `POST /api/execute-settlement` - 실제 XRPL 정산 실행
- `GET /api/real-balances` - 실시간 잔액 조회
- `POST /api/process-settlement` - 정산 처리

## 🔧 설치 및 실행

```bash
# 의존성 설치
npm install

# 서버 실행
npm start
```

## 📋 환경변수

```bash
# .env 파일 생성
MPS_WALLET_SEED=your_mps_wallet_seed
COMPANY_A_WALLET_SEED=your_company_a_seed
COMPANY_B_WALLET_SEED=your_company_b_seed
```

## 🎯 XRPL 기능

### 1. TrustSet 트랜잭션
```javascript
const trustSetTx = {
  TransactionType: "TrustSet",
  Account: wallet.address,
  LimitAmount: {
    currency: "MPS",
    issuer: issuer.address,
    value: "1000000",
  },
};
```

### 2. Payment 트랜잭션
```javascript
const paymentTx = {
  TransactionType: "Payment",
  Account: fromWallet.address,
  Destination: toWallet.address,
  Amount: {
    currency: "MPS",
    issuer: issuer.address,
    value: "5",
  },
};
```

### 3. 잔액 조회
```javascript
// XRP 잔액
const accountInfo = await xrplClient.request({
  command: "account_info",
  account: wallet.address,
});

// IOU 토큰 잔액
const accountLines = await xrplClient.request({
  command: "account_lines",
  account: wallet.address,
});
```

## 🌐 네트워크

- **XRPL Devnet**: wss://s.devnet.rippletest.net:51233
- **포트**: 3002

## 📊 사용된 XRPL 기능

| 기능 | 트랜잭션 타입 | 용도 |
|------|---------------|------|
| 토큰 발행 | TrustSet | MPS IOU 토큰 생성 |
| 신뢰선 설정 | TrustSet | 고객사가 토큰 받을 수 있도록 |
| 토큰 전송 | Payment | 정산 처리 |
| 잔액 조회 | account_info, account_lines | 실시간 잔액 확인 |

## 🔗 XRPL Explorer

모든 트랜잭션을 실시간으로 확인할 수 있습니다:
- **Testnet Explorer**: https://testnet.xrpl.org/

---

**MPS XRPL Source Code** - 음악 산업의 투명한 정산을 위한 블록체인 솔루션 🎵✨