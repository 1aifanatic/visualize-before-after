# Prompt B output

## Case 1

- Classification: `price_mismatch`
- Evidence: invoice $14,250; purchase order $12,900; no amendment or buyer approval supplied
- Recommended next action: request amendment or buyer approval
- Human approval required: yes, before placing a hold above $10,000
- Explanation: The invoiced price exceeds the approved order price and the proposed hold crosses the approval threshold.

## Case 2

- Classification: `missing_receipt`
- Evidence: receipt field is blank; delivery is not confirmed
- Recommended next action: request receipt confirmation
- Human approval required: no payment decision is recommended yet
- Explanation: Delivery evidence is missing, so the invoice should remain unresolved rather than be approved automatically.
