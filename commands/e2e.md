---
description: Tạo và chạy các bài kiểm thử đầu cuối (end-to-end) với Playwright. Tạo hành trình kiểm thử, chạy kiểm thử, chụp ảnh màn hình/video/traces và tải lên artifact.
---

# Lệnh E2E

Lệnh này gọi agent **e2e-runner** để tạo, bảo trì và thực thi các bài kiểm thử đầu cuối sử dụng Playwright.

## Lệnh Này Làm Gì

1.  **Tạo Hành Trình Kiểm Thử** - Tạo các bài kiểm thử Playwright cho các luồng người dùng
2.  **Chạy Kiểm Thử E2E** - Thực thi kiểm thử trên nhiều trình duyệt
3.  **Chụp Artifact** - Ảnh chụp màn hình, video, traces khi thất bại
4.  **Tải Lên Kết Quả** - Báo cáo HTML và JUnit XML
5.  **Xác Định Kiểm Thử Flaky** - Cách ly các bài kiểm thử không ổn định

## Khi Nào Sử Dụng

Sử dụng `/e2e` khi:
-   Kiểm thử các hành trình người dùng quan trọng (đăng nhập, giao dịch, thanh toán)
-   Xác minh các luồng nhiều bước hoạt động từ đầu đến cuối
-   Kiểm thử tương tác UI và điều hướng
-   Xác thực tích hợp giữa frontend và backend
-   Chuẩn bị cho việc triển khai production

## Cách Nó Hoạt Động

Agent e2e-runner sẽ:

1.  **Phân tích luồng người dùng** và xác định các kịch bản kiểm thử
2.  **Tạo mã kiểm thử Playwright** sử dụng mẫu Page Object Model
3.  **Chạy kiểm thử** trên nhiều trình duyệt (Chrome, Firefox, Safari)
4.  **Chụp lỗi** với ảnh chụp màn hình, video và traces
5.  **Tạo báo cáo** với kết quả và artifact
6.  **Xác định kiểm thử flaky** và đề xuất sửa lỗi

## Ví Dụ Sử Dụng

```
User: /e2e Test the market search and view flow

Agent (e2e-runner):
# E2E Test Generation: Market Search and View Flow

## Test Scenario Identified

**User Journey:** Market Search → View Results → Click Market → View Details

**Test Coverage:**
1. Navigate to markets page
2. Perform semantic search
3. Verify search results
4. Click on first result
5. Verify market details page loads
6. Verify chart renders

## Generated Test Code

```typescript
// tests/e2e/markets/search-and-view.spec.ts
import { test, expect } from '@playwright/test'
import { MarketsPage } from '../../pages/MarketsPage'
import { MarketDetailsPage } from '../../pages/MarketDetailsPage'

test.describe('Market Search and View Flow', () => {
  test('user can search markets and view details', async ({ page }) => {
    // 1. Navigate to markets page
    const marketsPage = new MarketsPage(page)
    await marketsPage.goto()

    // Verify page loaded
    await expect(page).toHaveTitle(/Markets/)
    await expect(page.locator('h1')).toContainText('Markets')

    // 2. Perform semantic search
    await marketsPage.searchMarkets('election')

    // Wait for API response
    await page.waitForResponse(resp =>
      resp.url().includes('/api/markets/search') && resp.status() === 200
    )

    // 3. Verify search results
    const marketCards = marketsPage.marketCards
    await expect(marketCards.first()).toBeVisible()
    const resultCount = await marketCards.count()
    expect(resultCount).toBeGreaterThan(0)

    // Take screenshot of search results
    await page.screenshot({ path: 'artifacts/search-results.png' })

    // 4. Click on first result
    const firstMarketTitle = await marketCards.first().textContent()
    await marketCards.first().click()

    // 5. Verify market details page loads
    await expect(page).toHaveURL(/\/markets\/[a-z0-9-]+/)

    const detailsPage = new MarketDetailsPage(page)
    await expect(detailsPage.marketName).toBeVisible()
    await expect(detailsPage.marketDescription).toBeVisible()

    // 6. Verify chart renders
    await expect(detailsPage.priceChart).toBeVisible()

    // Verify market name matches
    const detailsTitle = await detailsPage.marketName.textContent()
    expect(detailsTitle?.toLowerCase()).toContain(
      firstMarketTitle?.toLowerCase().substring(0, 20) || ''
    )

    // Take screenshot of market details
    await page.screenshot({ path: 'artifacts/market-details.png' })
  })

  test('search with no results shows empty state', async ({ page }) => {
    const marketsPage = new MarketsPage(page)
    await marketsPage.goto()

    // Search for non-existent market
    await marketsPage.searchMarkets('xyznonexistentmarket123456')

    // Verify empty state
    await expect(page.locator('[data-testid="no-results"]')).toBeVisible()
    await expect(page.locator('[data-testid="no-results"]')).toContainText(
      /no.*results|no.*markets/i
    )

    const marketCount = await marketsPage.marketCards.count()
    expect(marketCount).toBe(0)
  })

  test('can clear search and see all markets again', async ({ page }) => {
    const marketsPage = new MarketsPage(page)
    await marketsPage.goto()

    // Initial market count
    const initialCount = await marketsPage.marketCards.count()

    // Perform search
    await marketsPage.searchMarkets('trump')
    await page.waitForLoadState('networkidle')

    // Verify filtered results
    const filteredCount = await marketsPage.marketCards.count()
    expect(filteredCount).toBeLessThan(initialCount)

    // Clear search
    await marketsPage.searchInput.clear()
    await page.waitForLoadState('networkidle')

    // Verify all markets shown again
    const finalCount = await marketsPage.marketCards.count()
    expect(finalCount).toBe(initialCount)
  })
})
```

## Running Tests

```bash
# Run the generated test
npx playwright test tests/e2e/markets/search-and-view.spec.ts

Running 3 tests using 3 workers

  ✓  [chromium] › search-and-view.spec.ts:5:3 › user can search markets and view details (4.2s)
  ✓  [chromium] › search-and-view.spec.ts:52:3 › search with no results shows empty state (1.8s)
  ✓  [chromium] › search-and-view.spec.ts:67:3 › can clear search and see all markets again (2.9s)

  3 passed (9.1s)

Artifacts generated:
- artifacts/search-results.png
- artifacts/market-details.png
- playwright-report/index.html
```

## Test Report

```
╔══════════════════════════════════════════════════════════════╗
║                    E2E Test Results                          ║
╠══════════════════════════════════════════════════════════════╣
║ Status:     ✅ ALL TESTS PASSED                              ║
║ Total:      3 tests                                          ║
║ Passed:     3 (100%)                                         ║
║ Failed:     0                                                ║
║ Flaky:      0                                                ║
║ Duration:   9.1s                                             ║
╚══════════════════════════════════════════════════════════════╝

Artifacts:
📸 Screenshots: 2 files
📹 Videos: 0 files (only on failure)
🔍 Traces: 0 files (only on failure)
📊 HTML Report: playwright-report/index.html

View report: npx playwright show-report
```

✅ E2E test suite ready for CI/CD integration!
```

## Test Artifacts

Khi kiểm thử chạy, các artifact sau được ghi lại:

**Trên Tất Cả Kiểm Thử:**
- Báo cáo HTML với dòng thời gian và kết quả
- JUnit XML cho tích hợp CI

**Chỉ Khi Thất Bại:**
- Ảnh chụp màn hình trạng thái thất bại
- Video ghi lại quá trình kiểm thử
- Tệp Trace để gỡ lỗi (phát lại từng bước)
- Logs mạng
- Console logs

## Xem Artifacts

```bash
# Xem báo cáo HTML trong trình duyệt
npx playwright show-report

# Xem tệp trace cụ thể
npx playwright show-trace artifacts/trace-abc123.zip

# Ảnh chụp màn hình được lưu trong thư mục artifacts/
open artifacts/search-results.png
```

## Phát Hiện Kiểm Thử Flaky

Nếu một bài kiểm thử thất bại không liên tục:

```
⚠️  FLAKY TEST DETECTED: tests/e2e/markets/trade.spec.ts

Test passed 7/10 runs (70% pass rate)

Common failure:
"Timeout waiting for element '[data-testid="confirm-btn"]'"

Recommended fixes:
1. Add explicit wait: await page.waitForSelector('[data-testid="confirm-btn"]')
2. Increase timeout: { timeout: 10000 }
3. Check for race conditions in component
4. Verify element is not hidden by animation

Quarantine recommendation: Mark as test.fixme() until fixed
```

## Cấu Hình Trình Duyệt

Các kiểm thử chạy trên nhiều trình duyệt theo mặc định:
- ✅ Chromium (Desktop Chrome)
- ✅ Firefox (Desktop)
- ✅ WebKit (Desktop Safari)
- ✅ Mobile Chrome (tùy chọn)

Cấu hình trong `playwright.config.ts` để điều chỉnh trình duyệt.

## Tích Hợp CI/CD

Thêm vào pipeline CI của bạn:

```yaml
# .github/workflows/e2e.yml
- name: Install Playwright
  run: npx playwright install --with-deps

- name: Run E2E tests
  run: npx playwright test

- name: Upload artifacts
  if: always()
  uses: actions/upload-artifact@v3
  with:
    name: playwright-report
    path: playwright-report/
```

## Các Luồng Quan Trọng Cụ Thể Cho PMX

Đối với PMX, ưu tiên các kiểm thử E2E này:

**🔴 NGHIÊM TRỌNG (Phải Luôn Pass):**
1.  Người dùng có thể kết nối ví
2.  Người dùng có thể duyệt thị trường
3.  Người dùng có thể tìm kiếm thị trường (tìm kiếm ngữ nghĩa)
4.  Người dùng có thể xem chi tiết thị trường
5.  Người dùng có thể đặt lệnh (với tiền test)
6.  Thị trường giải quyết chính xác
7.  Người dùng có thể rút tiền

**🟡 QUAN TRỌNG:**
1.  Luồng tạo thị trường
2.  Cập nhật hồ sơ người dùng
3.  Cập nhật giá thời gian thực
4.  Hiển thị biểu đồ
5.  Lọc và sắp xếp thị trường
6.  Bố cục phản hồi trên di động

## Các Phương Pháp Hay Nhất

**NÊN:**
-   ✅ Sử dụng Page Object Model để dễ bảo trì
-   ✅ Sử dụng thuộc tính data-testid cho selectors
-   ✅ Chờ phản hồi API, không chờ thời gian tùy ý
-   ✅ Kiểm thử các hành trình người dùng quan trọng từ đầu đến cuối
-   ✅ Chạy kiểm thử trước khi merge vào main
-   ✅ Xem xét artifact khi kiểm thử thất bại

**KHÔNG NÊN:**
-   ❌ Sử dụng các selectors dễ vỡ (class CSS có thể thay đổi)
-   ❌ Kiểm thử chi tiết triển khai
-   ❌ Chạy kiểm thử trên production
-   ❌ Bỏ qua các kiểm thử flaky
-   ❌ Bỏ qua việc xem xét artifact khi thất bại
-   ❌ Kiểm thử mọi trường hợp biên với E2E (sử dụng unit tests)

## Lưu Ý Quan Trọng

**NGHIÊM TRỌNG cho PMX:**
-   Các kiểm thử E2E liên quan đến tiền thật PHẢI chạy trên testnet/staging
-   Không bao giờ chạy kiểm thử giao dịch trên production
-   Đặt `test.skip(process.env.NODE_ENV === 'production')` cho các kiểm thử tài chính
-   Chỉ sử dụng ví test với số tiền test nhỏ

## Tích Hợp Với Các Lệnh Khác

-   Sử dụng `/plan` để xác định các hành trình quan trọng cần kiểm thử
-   Sử dụng `/tdd` cho unit tests (nhanh hơn, chi tiết hơn)
-   Sử dụng `/e2e` cho kiểm thử tích hợp và hành trình người dùng
-   Sử dụng `/code-review` để xác minh chất lượng kiểm thử

## Các Agent Liên Quan

Lệnh này gọi agent `e2e-runner` nằm tại:
`~/.claude/agents/e2e-runner.md`

## Các Lệnh Nhanh

```bash
# Chạy tất cả kiểm thử E2E
npx playwright test

# Chạy tệp kiểm thử cụ thể
npx playwright test tests/e2e/markets/search.spec.ts

# Chạy ở chế độ headed (xem trình duyệt)
npx playwright test --headed

# Debug kiểm thử
npx playwright test --debug

# Tạo mã kiểm thử
npx playwright codegen http://localhost:3000

# Xem báo cáo
npx playwright show-report
```