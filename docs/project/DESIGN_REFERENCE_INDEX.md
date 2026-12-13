# LifeMate Command Center: design reference index

This catalogue records the original Persian/RTL design brief from August 2026. The original source mockups are not part of this checkout. Refer to the current source for layout behavior, and use only synthetic data when documenting or testing screens.

For work on the current design, start with the [UI building guide](BUILDING_ADMIN_UI.md), the [UX v2 reference](UX_V2_DESIGN_REFERENCE.md) and the [QA gate](../qa/COMMAND_CENTER_QA_GATE.md). Existing [design assets](../../public/design-assets/README.md) are catalogued separately; [Playwright](../../e2e) contains synthetic visual baselines. Screens from the historical brief are design intent, not evidence that every workflow is implemented or live.

## Full source screen catalogue

1. Founder Command Center
2. AI Executive Daily Brief
3. User 360 and privacy
4. Secure temporary sensitive-access approval
5. User/account search workspace
6. Ecosystem/product analytics
7. Support inbox/queue
8. Support ticket detail
9. Activation funnel
10. Promotion rules/codes
11. Subscription and recurring revenue
12. AI Marketing Studio
13. Campaigns and attribution
14. Financial overview
15. Budget vs Actual
16. Financial scenario planner/runway
17. Operations Command Center
18. Security Command Center
19. Roles and permissions
20. Audit log
21. Secure login and MFA
22. Relationships, access and consent
23. Social content calendar
24. Cohort retention
25. LifeMate AI Advisor
26. CEO mobile monitoring
27. Command Center settings
28. Loading / Empty / Error / Permission state reference

## Visual rules carried into implementation

- Persian-first, RTL by default.
- Desktop-first management experience; responsive down to mobile monitoring/approval flows.
- Warm off-white surfaces, LifeMate mint/green primary, soft blue/violet/coral accents.
- Clean shadows and rounded cards without excessive glassmorphism.
- Dense enough for operational work, but calm and highly scannable.
- No generic corporate/hospital navy dashboard aesthetic.
- Raw health and Women Health data are not shown by default.
- AI, financial, security and social-publishing sensitive actions require human review/approval.
- Every data surface includes Loading, Empty, Error, Forbidden and Stale/Unavailable states.
- Unavailable metrics use `—`; never fabricate a KPI.
