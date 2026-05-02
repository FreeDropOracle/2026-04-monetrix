# [Medium] Settled yield in YieldEscrow is unavailable for pending redemptions

## الملخص
يمكن أن يُستقر العائد في `YieldEscrow` بينما تظل التزامات الاسترداد غير مموّلة. لأن دالة `fundRedemptions()` تستمد سيولة USDC فقط من `MonetrixVault`، فإن العائد المستقر بالفعل في `YieldEscrow` يصبح محبوساً فعلياً ولا يمكن استخدامه لإصلاح عجز الاسترداد المعلق.

## الموقع
- **الملف**: `src/core/MonetrixVault.sol`
- **العقد**: `MonetrixVault`
- **الدوال**: `settle` (الأسطر 364-375)، `fundRedemptions` (الأسطر 419-429)
- **الملف المرتبط**: `src/core/YieldEscrow.sol`
- **الدالة**: `pullForDistribution` (الأسطر 36-41)

## الفئة
اقتصادي / مخاطر سيولة / خطأ في توجيه الاحتياطيات

## الوصف التقني
تتبع آلية إدارة العائد والاسترداد مسارين منفصلين:

1. **`settle(proposedYield)`**: ينقل العائد المكتسب من الخزنة إلى `YieldEscrow` كخطوة وسيطة قبل التوزيع.
2. **`fundRedemptions(amount)`**: تسحب سيولة من رصيد الخزنة الحالي من USDC فقط لتمويل `RedeemEscrow`.

المشكلة الجوهرية: لا يوجد مسار عكسي يسمح بـ:
- سحب العائد من `YieldEscrow` إلى الخزنة عند الحاجة للاسترداد
- استخدام العائد المستقر مباشرة لسد عجز `RedeemEscrow`
- أي آلية طوارئ (حتى بصلاحيات الحاكم) للوصول إلى العائد المحبوس

نتيجة ذلك: يمكن أن يُركن العائد في `YieldEscrow` بينما ينمو عجز الاسترداد، تاركاً البروتوكول بسيولة غير قابلة للاستخدام في لحظة الحاجة القصوى.

## الأثر
- **سيولة**: يمكن حظر مطالبات الاسترداد مؤقتاً رغم وجود عائد كافٍ على السلسلة.
- **ثقة المستخدم**: تأخيرات الاسترداد تحت الضغط تُضعف موثوقية البروتوكول كـ "نقطة دخول سائلة".
- **إدارة الأزمات**: لا توجد آلية طوارئ داخل العقد لاستعادة العائد المحبوس دون ترقية.

## سيناريو الاستغلال (بأرقام واقعية)
1. المستخدم يودع **2,000 USDC** → يسك **2,000 USDM**.
2. المستخدم يطلب استرداد **1,900 USDM** → `RedeemEscrow` يسجل عجزاً قدره 1,900 USDC.
3. المشغل يستدعي `vault.settle(100_000)` → ينقل **0.1 USDC** إلى `YieldEscrow`.
4. المستخدم يطلب استرداداً إضافياً **100 USDM** → العجز الكلي: **2,000 USDC**.
5. المشغل يستدعي `vault.fundRedemptions(0)` → الخزنة تنقل 1,999.9 USDC المتاح.
6. **النتيجة**: يبقى عجز قدره **0.1 USDC**، وهو نفس مبلغ العائد المحبوس في `YieldEscrow`، لكن لا يمكن استخدامه.

**الأثر العملي**: المستخدمون ينتظرون سيولة جديدة من الطبقة الأولى (L1) رغم أن البروتوكول يمتلك بالفعل العائد الكافي على سلسلة EVM.

## إثبات المفهوم (PoC)
- **الملف**: `test/c4/C4Submission.t.sol`
- **الدالة**: `test_M02_yieldEscrowLiquidity()`
- **الأمر للتشغيل**:
  ```bash
  forge test --match-path "test/c4/C4Submission.t.sol" --match-test "test_M02_yieldEscrowLiquidity" -vvv
  ```
- **الناتج المتوقع**:
  ```
  [PASS] test_M02_yieldEscrowLiquidity()
  Logs:
    RedeemEscrow shortfall after fund: 100000
    YieldEscrow balance (trapped): 100000
  ```

## التصحيح المقترح
إضافة مسار استرداد (reclaim) يسمح بإعادة توجيه العائد المستقر عند الحاجة:

```solidity
// في YieldEscrow.sol
interface IYieldEscrow {
    function pullForDistribution(uint256 amount) external;
    function reclaimTo(address to, uint256 amount) external; // جديد
}

// في MonetrixVault.sol
function emergencyReclaimYield(uint256 amount, bool toRedeemEscrow) external onlyGovernor {
    address target = toRedeemEscrow ? redeemEscrow : address(this);
    IYieldEscrow(yieldEscrow).reclaimTo(target, amount);
}

// تحسين fundRedemptions لسحب من YieldEscrow عند الحاجة
function fundRedemptions(uint256 amount) external onlyOperator {
    uint256 vaultBalance = usdc.balanceOf(address(this));
    if (vaultBalance < amount) {
        uint256 shortfall = amount - vaultBalance;
        // سحب العجز من YieldEscrow إذا كان متاحاً
        if (usdc.balanceOf(address(yieldEscrow)) >= shortfall) {
            IYieldEscrow(yieldEscrow).pullForDistribution(shortfall);
            // ثم إعادة توجيهه لـ RedeemEscrow
            usdc.transfer(address(redeemEscrow), shortfall);
        }
    }
    redeemEscrow.fundRedemptions(amount);
}
```

بدائل أبسط:
- منع `settle()` إذا كان `RedeemEscrow.shortfall() > 0`
- إضافة شرط `require(vaultBalance >= redeemEscrow.totalOwed())` قبل نقل العائد

## المخاطر المتبقية بعد التصحيح
- حتى مع مسار الاسترداد، تظل قرارات "متى تُستخدم السيولة للاسترداد مقابل توزيع العائد" تعتمد على الحكم البشري (الحوكمة/المشغل).
- إضافة مسارات طوارئ تزيد من سطح الهجوم؛ يجب تقييدها بـ `onlyGovernor` مع `timelock`.

## المراجع
- `MonetrixVault.sol:364-445` — منطق `settle` و`fundRedemptions`
- `YieldEscrow.sol:36-41` — دالة `pullForDistribution` الوحيدة الصادرة
- `README.md` — "Bridge + redemption coverage under bank-run conditions"
- INV-3 — "Redemption accounting correctness"

## التصنيف المقترح
🟠 **Medium** — فجوة سيولة عملية يمكن أن تُفاقم تأخيرات الاسترداد، مرتبطة بأولوية معلنة في وثيقة المسابقة، وغير مذكورة كـ "قضية معروفة علناً".
