# Branch routing · P3 and P4

## Branch classification request — P3 and P4

Decision models use typed API fields rather than chat `system`/`user` roles. The selected requests have this structure. Each request includes all nine branch definitions.

**Persian**

```json
{
  "model": "gemini-decision-1",
  "input": "{canonical_question}",
  "questions": {
    "branch": {
      "type": "choice",
      "instructions": "Classify this insurance customer question into the single most appropriate insurance branch. Choose exactly one branch ID from the criteria.",
      "criteria": {
        "cargo": "Cargo, marine/inland transit, or goods-in-transit insurance covering loss or damage to goods and shipments during transport, loading, unloading, or transit storage.",
        "fire": "Fire and allied-perils property insurance covering fire, lightning, explosion, earthquake, storm, or property damage to buildings, homes, household contents, shops, or industrial premises.",
        "health": "Health, medical, hospitalization, surgical, dental, maternity, critical illness, or cancer insurance (including group or foreign-worker medical plans and cancer/critical-illness riders).",
        "liability": "Civil, professional, employer, or public liability insurance covering legal liability to third parties or employees (including workmen's compensation, platform-worker injury, bailee's liability, medical malpractice, and errors & omissions).",
        "life": "Life insurance covering term life, whole life, endowment, savings/retirement, investment-linked (ILP) policies, death/survival/maturity benefits, and payer or disability premium-waiver riders.",
        "money": "Money insurance covering theft, robbery, employee dishonesty, or physical loss/damage of cash, currency, cheques, or valuables in transit, on premises, or inside a safe.",
        "motor": "Motor vehicle insurance covering private cars, motorcycles, or commercial vehicles for own damage (collision, theft, fire, towing/rescue) or compulsory motor third-party liability.",
        "personal-accident": "Personal accident insurance covering accidental death, permanent disablement, accidental medical or hospital/daily cash benefits, or personal mobility/safety accident plans.",
        "travel": "Travel insurance covering trip cancellation, baggage delay or loss, flight delay, overseas emergency medical/evacuation, or foreign-visitor inbound travel medical and accident cover."
      }
    }
  }
}
```

**English**

```json
{
  "model": "subq-snap-1.2",
  "state": "{canonical_question}",
  "questions": {
    "branch": {
      "type": "choice",
      "instructions": "Classify this insurance customer question into the single most appropriate insurance branch. Choose exactly one branch ID from the criteria.",
      "criteria": {
        "cargo": "Cargo, marine/inland transit, or goods-in-transit insurance covering loss or damage to goods and shipments during transport, loading, unloading, or transit storage.",
        "fire": "Fire and allied-perils property insurance covering fire, lightning, explosion, earthquake, storm, or property damage to buildings, homes, household contents, shops, or industrial premises.",
        "health": "Health, medical, hospitalization, surgical, dental, maternity, critical illness, or cancer insurance (including group or foreign-worker medical plans and cancer/critical-illness riders).",
        "liability": "Civil, professional, employer, or public liability insurance covering legal liability to third parties or employees (including workmen's compensation, platform-worker injury, bailee's liability, medical malpractice, and errors & omissions).",
        "life": "Life insurance covering term life, whole life, endowment, savings/retirement, investment-linked (ILP) policies, death/survival/maturity benefits, and payer or disability premium-waiver riders.",
        "money": "Money insurance covering theft, robbery, employee dishonesty, or physical loss/damage of cash, currency, cheques, or valuables in transit, on premises, or inside a safe.",
        "motor": "Motor vehicle insurance covering private cars, motorcycles, or commercial vehicles for own damage (collision, theft, fire, towing/rescue) or compulsory motor third-party liability.",
        "personal-accident": "Personal accident insurance covering accidental death, permanent disablement, accidental medical or hospital/daily cash benefits, or personal mobility/safety accident plans.",
        "travel": "Travel insurance covering trip cancellation, baggage delay or loss, flight delay, overseas emergency medical/evacuation, or foreign-visitor inbound travel medical and accident cover."
      }
    }
  }
}
```

The branch classifier receives the question and the nine branch definitions. In P3 and P4, predictions with confidence at least 0.95 determine the retrieval branch; lower-confidence predictions select full-corpus retrieval within the question's language.
