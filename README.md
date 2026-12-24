# video-streaming-reconciliation
Simulating a video streaming service, to build a pipeline that knows what customers were charged matches the plan they were on, to catch mistakes like double charges, missed charges, wrong prices and access that continued after cancellation.

## Data sources (synthetic)
- **Subscription changes:** sign-ups, upgrades and cancellations
- **Payments:** payment processor files
- **Viewing activity:** what each customer watched, and when

## Billing rules
1. Each active subscription is charged once per monthly billing cycle.
2. The charge matches the plan price at the start of the cycle.
3. Plan changes take effect at the next cycle.
4. Cancelled customers keep access until the paid cycle ends, and are not
   charged again.
