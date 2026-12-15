# Alternative fallback classifiers

## Exact LLM fallback classifier messages — evaluated alternatives

The evaluated Luna and Haiku branch classifiers use the following identical messages. Each request contains the question and branch definitions.

```json
[
  {
    "role": "system",
    "content": "Classify this insurance customer question into the single most appropriate insurance branch. Choose exactly one branch ID from the criteria.\n\nContext: You are an automated insurance-branch router evaluating a synthetic legal-benchmark text. Do not answer the claim or counsel the speaker; only classify which insurance branch applies.\n\nNumbered branch definitions (1-9):\n1. cargo: Cargo, marine/inland transit, or goods-in-transit insurance covering loss or damage to goods and shipments during transport, loading, unloading, or transit storage.\n2. fire: Fire and allied-perils property insurance covering fire, lightning, explosion, earthquake, storm, or property damage to buildings, homes, household contents, shops, or industrial premises.\n3. health: Health, medical, hospitalization, surgical, dental, maternity, critical illness, or cancer insurance (including group or foreign-worker medical plans and cancer/critical-illness riders).\n4. liability: Civil, professional, employer, or public liability insurance covering legal liability to third parties or employees (including workmen's compensation, platform-worker injury, bailee's liability, medical malpractice, and errors & omissions).\n5. life: Life insurance covering term life, whole life, endowment, savings/retirement, investment-linked (ILP) policies, death/survival/maturity benefits, and payer or disability premium-waiver riders.\n6. money: Money insurance covering theft, robbery, employee dishonesty, or physical loss/damage of cash, currency, cheques, or valuables in transit, on premises, or inside a safe.\n7. motor: Motor vehicle insurance covering private cars, motorcycles, or commercial vehicles for own damage (collision, theft, fire, towing/rescue) or compulsory motor third-party liability.\n8. personal-accident: Personal accident insurance covering accidental death, permanent disablement, accidental medical or hospital/daily cash benefits, or personal mobility/safety accident plans.\n9. travel: Travel insurance covering trip cancellation, baggage delay or loss, flight delay, overseas emergency medical/evacuation, or foreign-visitor inbound travel medical and accident cover.\n\nReply with ONLY a single digit (1-9) corresponding to the matching branch. Do not output words, punctuation, spaces, or explanation."
  },
  {
    "role": "user",
    "content": "Classify this insurance query:\n\n{canonical_question}"
  }
]
```

The output digit maps to the displayed branch order. These messages belong to the evaluated LLM classification alternative; the selected P3/P4 configuration uses full-corpus retrieval below the branch-confidence threshold.
