# KM benchmark prompts

1. Which endpoints manage auction lots and how are they related to auction events?
2. Trace the business dependency from bid-history through bid-validation to bidder-verification.
3. Which operations mutate invoice records and which SQL tables do they touch?
4. Find all APIs that use a recordId path parameter.
5. What is the impact of renaming the bid_amount field?
6. Which resources contain potential overlapping responsibilities for reserve-prices and bid-increments?
7. Which APIs would be involved in a post-auction refund dispute?
8. Identify all DB delete operations and assess their missing safeguards.
9. Compare the RAML response contract with the Mule flow output for POST endpoints.
10. Which generated APIs have documented dependencies but no executable orchestration?
11. Which original projects have inconsistent Maven artifact IDs and project folders?
12. Find any credentials in configuration files and recommend secret management remediation.
