# Prompt B

Classify the invoice exception as `missing_receipt`, `price_mismatch`, `duplicate_risk`, or `other`.

Return:

1. the classification;
2. the evidence from the case that supports it;
3. the recommended next action;
4. whether a human approval is required; and
5. a one-sentence explanation for the specialist.

Require human approval before placing or releasing a payment hold above $10,000. If evidence is insufficient, return `other`, identify the missing evidence, and do not resolve the exception automatically.
