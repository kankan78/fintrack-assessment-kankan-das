## Clarifications

1) Ambiguities (quote → assumption → why)  
- "Accept a batch of bank records (uploaded as JSON, representing a CSV import)" → API receives validated JSON array (no file upload in scope) → starter code includes an API route; simplest shippable path.  
- "Match them against internal payment records for a given period" → period = `[start, end)` UTC/ISO; filter by payment `createdAt` and bank `valueDate` consistently → avoids DST edge cases and aligns with typical reporting windows.  
- "Produce a reconciliation report: matched pairs, unmatched items, and discrepancies" → discrepancies = same identifier match but amount/date/currency mismatch; unmatched = no confident match → separates “no match” vs “possible match but inconsistent,” supporting review.  

2) Compliance is main along with payment  
Can you confirm compliance requirements (PCI DSS Level 1, SOC 2) are in-scope and should be prioritized alongside core payment reconciliation?  
Any specific compliance controls to enforce in code (e.g., logging/redaction, encryption, access/audit trails) for this assessment?

3) Main matching criteria / when we say it is failing  
What is the intended matching key/order (e.g., `transactionId`/`reference`/`externalRef`, amount, currency, date window, description), and which are mandatory vs fallback?  
When should a match be marked “failed” vs “discrepancy” (e.g., no candidate found, multiple candidates/ambiguity, amount delta tolerance exceeded, currency/date mismatch)?
