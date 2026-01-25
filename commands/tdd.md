---
description: Thực thi quy trình phát triển hướng kiểm thử (TDD). Scaffold interfaces, tạo kiểm thử TRƯỚC, sau đó triển khai mã tối thiểu để vượt qua. Đảm bảo độ bao phủ 80%+.
---

# Lệnh TDD

Lệnh này gọi agent **tdd-guide** để thực thi phương pháp phát triển hướng kiểm thử.

## Lệnh Này Làm Gì

1.  **Scaffold Interfaces** - Định nghĩa types/interfaces trước
2.  **Tạo Kiểm Thử Trước** - Viết các bài kiểm thử thất bại (RED)
3.  **Triển Khai Mã Tối Thiểu** - Viết vừa đủ để vượt qua (GREEN)
4.  **Tái Cấu Trúc** - Cải thiện mã trong khi vẫn giữ kiểm thử xanh (REFACTOR)
5.  **Xác Minh Độ Bao Phủ** - Đảm bảo độ bao phủ kiểm thử 80%+

## Khi Nào Sử Dụng

Sử dụng `/tdd` khi:
-   Triển khai các tính năng mới
-   Thêm các hàm/component mới
-   Sửa lỗi (viết kiểm thử tái tạo lỗi trước)
-   Tái cấu trúc mã hiện có
-   Xây dựng logic nghiệp vụ quan trọng

## Cách Nó Hoạt Động

Agent tdd-guide sẽ:

1.  **Định nghĩa interfaces** cho đầu vào/đầu ra
2.  **Viết kiểm thử sẽ THẤT BẠI** (vì mã chưa tồn tại)
3.  **Chạy kiểm thử** và xác minh chúng thất bại đúng lý do
4.  **Viết triển khai tối thiểu** để làm cho kiểm thử vượt qua
5.  **Chạy kiểm thử** và xác minh chúng vượt qua
6.  **Tái cấu trúc** mã trong khi vẫn giữ kiểm thử xanh
7.  **Kiểm tra độ bao phủ** và thêm nhiều kiểm thử nếu dưới 80%

## Chu Trình TDD

```
RED → GREEN → REFACTOR → REPEAT

RED:      Viết một bài kiểm thử thất bại
GREEN:    Viết mã tối thiểu để vượt qua
REFACTOR: Cải thiện mã, giữ kiểm thử vượt qua
REPEAT:   Tính năng/kịch bản tiếp theo
```

## Ví Dụ Sử Dụng

```
User: /tdd I need a function to calculate market liquidity score

Agent (tdd-guide):
# TDD Session: Market Liquidity Score Calculator

## Step 1: Define Interface (SCAFFOLD)

```typescript
// lib/liquidity.ts
export interface MarketData {
  totalVolume: number
  bidAskSpread: number
  activeTraders: number
  lastTradeTime: Date
}

export function calculateLiquidityScore(market: MarketData): number {
  // TODO: Implementation
  throw new Error('Not implemented')
}
```

## Step 2: Write Failing Test (RED)

```typescript
// lib/liquidity.test.ts
import { calculateLiquidityScore } from './liquidity'

describe('calculateLiquidityScore', () => {
  it('should return high score for liquid market', () => {
    const market = {
      totalVolume: 100000,
      bidAskSpread: 0.01,
      activeTraders: 500,
      lastTradeTime: new Date()
    }

    const score = calculateLiquidityScore(market)

    expect(score).toBeGreaterThan(80)
    expect(score).toBeLessThanOrEqual(100)
  })

  it('should return low score for illiquid market', () => {
    const market = {
      totalVolume: 100,
      bidAskSpread: 0.5,
      activeTraders: 2,
      lastTradeTime: new Date(Date.now() - 86400000) // 1 day ago
    }

    const score = calculateLiquidityScore(market)

    expect(score).toBeLessThan(30)
    expect(score).toBeGreaterThanOrEqual(0)
  })

  it('should handle edge case: zero volume', () => {
    const market = {
      totalVolume: 0,
      bidAskSpread: 0,
      activeTraders: 0,
      lastTradeTime: new Date()
    }

    const score = calculateLiquidityScore(market)

    expect(score).toBe(0)
  })
})
```

## Step 3: Run Tests - Verify FAIL

```bash
npm test lib/liquidity.test.ts

FAIL lib/liquidity.test.ts
  ✕ should return high score for liquid market (2 ms)
    Error: Not implemented

1 test failed, 0 passed
```

✅ Tests fail as expected. Ready to implement.

## Step 4: Implement Minimal Code (GREEN)

```typescript
// lib/liquidity.ts
export function calculateLiquidityScore(market: MarketData): number {
  // Handle zero volume edge case
  if (market.totalVolume === 0) {
    return 0
  }

  // Calculate component scores (0-100 scale)
  const volumeScore = Math.min(market.totalVolume / 1000, 100)
  const spreadScore = Math.max(100 - (market.bidAskSpread * 1000), 0)
  const traderScore = Math.min(market.activeTraders / 10, 100)

  // Recent activity bonus
  const hoursSinceLastTrade = (Date.now() - market.lastTradeTime.getTime()) / (1000 * 60 * 60)
  const recencyScore = Math.max(100 - (hoursSinceLastTrade * 10), 0)

  // Weighted average
  const score = (
    volumeScore * 0.4 +
    spreadScore * 0.3 +
    traderScore * 0.2 +
    recencyScore * 0.1
  )

  return Math.min(Math.max(score, 0), 100) // Clamp to 0-100
}
```

## Step 5: Run Tests - Verify PASS

```bash
npm test lib/liquidity.test.ts

PASS lib/liquidity.test.ts
  ✓ should return high score for liquid market (3 ms)
  ✓ should return low score for illiquid market (2 ms)
  ✓ should handle edge case: zero volume (1 ms)

3 tests passed
```

✅ All tests passing!

## Step 6: Refactor (IMPROVE)

```typescript
// lib/liquidity.ts - Refactored with constants and better readability
const WEIGHTS = {
  VOLUME: 0.4,
  SPREAD: 0.3,
  TRADERS: 0.2,
  RECENCY: 0.1,
} as const

const SCALE_FACTORS = {
  VOLUME: 1000,
  SPREAD: 1000,
  TRADERS: 10,
  RECENCY_PENALTY: 10,
} as const

function clamp(value: number, min: number, max: number): number {
  return Math.min(Math.max(value, min), max)
}

export function calculateLiquidityScore(market: MarketData): number {
  if (market.totalVolume === 0) return 0

  const volumeScore = Math.min(market.totalVolume / SCALE_FACTORS.VOLUME, 100)
  const spreadScore = clamp(100 - (market.bidAskSpread * SCALE_FACTORS.SPREAD), 0, 100)
  const traderScore = Math.min(market.activeTraders / SCALE_FACTORS.TRADERS, 100)

  const hoursSinceLastTrade = (Date.now() - market.lastTradeTime.getTime()) / (1000 * 60 * 60)
  const recencyScore = clamp(100 - (hoursSinceLastTrade * SCALE_FACTORS.RECENCY_PENALTY), 0, 100)

  const weightedScore =
    volumeScore * WEIGHTS.VOLUME +
    spreadScore * WEIGHTS.SPREAD +
    traderScore * WEIGHTS.TRADERS +
    recencyScore * WEIGHTS.RECENCY

  return clamp(weightedScore, 0, 100)
}
```

## Step 7: Verify Tests Still Pass

```bash
npm test lib/liquidity.test.ts

PASS lib/liquidity.test.ts
  ✓ should return high score for liquid market (3 ms)
  ✓ should return low score for illiquid market (2 ms)
  ✓ should handle edge case: zero volume (1 ms)

3 tests passed
```

✅ Refactoring complete, tests still passing!

## Step 8: Check Coverage

```bash
npm test -- --coverage lib/liquidity.test.ts

File           | % Stmts | % Branch | % Funcs | % Lines
---------------|---------|----------|---------|--------
liquidity.ts   |   100   |   100    |   100   |   100

Coverage: 100% ✅ (Target: 80%)
```

✅ TDD session complete!
```

## Các Phương Pháp Hay Nhất Về TDD

**NÊN:**
-   ✅ Viết kiểm thử TRƯỚC, trước bất kỳ triển khai nào
-   ✅ Chạy kiểm thử và xác minh chúng THẤT BẠI trước khi triển khai
-   ✅ Viết mã tối thiểu để làm cho kiểm thử vượt qua
-   ✅ Chỉ tái cấu trúc sau khi kiểm thử xanh
-   ✅ Thêm các trường hợp biên và kịch bản lỗi
-   ✅ Nhắm mục tiêu độ bao phủ 80%+ (100% cho mã quan trọng)

**KHÔNG NÊN:**
-   ❌ Viết triển khai trước kiểm thử
-   ❌ Bỏ qua việc chạy kiểm thử sau mỗi thay đổi
-   ❌ Viết quá nhiều mã cùng một lúc
-   ❌ Bỏ qua các kiểm thử thất bại
-   ❌ Kiểm thử chi tiết triển khai (kiểm thử hành vi)
-   ❌ Mock mọi thứ (ưu tiên kiểm thử tích hợp)

## Các Loại Kiểm Thử Cần Bao Gồm

**Unit Tests** (Cấp hàm):
-   Kịch bản happy path
-   Các trường hợp biên (empty, null, max values)
-   Điều kiện lỗi
-   Giá trị biên

**Integration Tests** (Cấp component):
-   API endpoints
-   Hoạt động cơ sở dữ liệu
-   Các cuộc gọi dịch vụ bên ngoài
-   React components với hooks

**E2E Tests** (sử dụng lệnh `/e2e`):
-   Các luồng người dùng quan trọng
-   Quy trình nhiều bước
-   Tích hợp full stack

## Yêu Cầu Độ Bao Phủ

-   **Tối thiểu 80%** cho tất cả mã
-   **Yêu cầu 100%** cho:
    -   Các tính toán tài chính
    -   Logic xác thực
    -   Mã quan trọng về bảo mật
    -   Logic nghiệp vụ cốt lõi

## Lưu Ý Quan Trọng

**BẮT BUỘC**: Kiểm thử phải được viết TRƯỚC KHI triển khai. Chu trình TDD là:

1.  **RED** - Viết kiểm thử thất bại
2.  **GREEN** - Triển khai để vượt qua
3.  **REFACTOR** - Cải thiện mã

Không bao giờ bỏ qua giai đoạn RED. Không bao giờ viết mã trước kiểm thử.

## Tích Hợp Với Các Lệnh Khác

-   Sử dụng `/plan` trước để hiểu những gì cần xây dựng
-   Sử dụng `/tdd` để triển khai với kiểm thử
-   Sử dụng `/build-and-fix` nếu xảy ra lỗi build
-   Sử dụng `/code-review` để đánh giá triển khai
-   Sử dụng `/test-coverage` để xác minh độ bao phủ

## Các Agent Liên Quan

Lệnh này gọi agent `tdd-guide` nằm tại:
`~/.claude/agents/tdd-guide.md`

Và có thể tham khảo kỹ năng `tdd-workflow` tại:
`~/.claude/skills/tdd-workflow/`