# Korean Checkout QA Cards · Free sample

Four complete cases from the 24-case pack. Run against mock orders in a test environment. Instructions in English; customer-facing examples in Korean.

## K03 · Coupon rounding / 쿠폰 계산

**Cart.** A fixed coupon is applied once to the entire order.

- Set up: subtotal=25000, coupon=2500, delivery=3000
- Passing example: 상품 금액 25,000원 · 할인 2,500원 · 배송비 3,000원 · 결제 금액 25,500원
- Failure example: 결제 금액 23,000원
- Verify: Apply and remove the coupon twice. Confirm only one discount is included and the visible total matches 25000 − 2500 + 3000.

## K10 · Destructive confirmation / 주문 취소 버튼

**Payment.** A modal asks whether to cancel an already placed order.

- Set up: primary=cancel_order, secondary=keep_order
- Passing example: 주문을 취소할까요? / 주문 취소 / 주문 유지
- Failure example: 주문을 취소할까요? / 확인 / 취소
- Verify: Activate each control on separate test orders. 주문 취소 cancels; 주문 유지 leaves the order unchanged. Repeat using keyboard focus.

## K19 · Directional particle and ㄹ / 방향 조사

**Strings.** An option ends in a vowel, a non-ㄹ consonant, or final ㄹ.

- Set up: option=카드 / 현금 / 선물
- Passing example: 카드로 변경 / 현금으로 변경 / 선물로 변경
- Failure example: 카드으로 변경 / 현금로 변경 / 선물으로 변경
- Verify: Evaluate all three options; the final ㄹ takes 로 here. For opaque brand names another passing design is a particle-free label.

## K22 · Equivalent Hangul / 정규화 검색

**Input.** This fixture treats canonically equivalent spellings as the same search text; the original label remains intact.

- Set up: search=가 (U+AC00) or 가 (U+1100 U+1161)
- Passing example: 두 검색어가 같은 ‘가방’ 상품을 찾음
- Failure example: 분해된 글자로 검색하면 결과 없음
- Verify: Search once with each supplied string. Match result IDs as well as what the UI displays. Scope this check to product search, not passwords or opaque IDs.

## Sample license

Korean Checkout QA Cards — v1.0

The buyer may use, edit, copy and share these materials within their organization for commercial or noncommercial product testing. Contractors engaged on the buyer's projects may use these materials for that work. Individual examples and findings may be included in a client report. Attribution is optional.

The buyer may not resell the pack, distribute the cases as a standalone library or template, or sublicense copies for general reuse outside their organization. The buyer retains ownership of their reports and records. The same permissions extend to the four cases in the free sample.

Provided as is, subject to rights that cannot be excluded under applicable law.
