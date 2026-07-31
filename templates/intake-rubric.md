# Intake rubric

A scoring sheet for ranking candidate workflows. The point is to make prioritization a conversation about scores rather than about volume or who asked loudest.

## Scoring

Score each dimension 1 to 5. Total out of 25.

| Dimension | 1 | 3 | 5 |
| --- | --- | --- | --- |
| **Frequency** | Occasional, a few times a year | Weekly | Daily or multiple times daily |
| **Reach** | One person | One team | Multiple teams |
| **Time cost** | Minutes | Under an hour each time | Hours each time |
| **Measurability** | No clear before and after | Roughly estimable | Cleanly measurable |
| **Build effort (inverted)** | Large build before any signal | Moderate | Small, shippable quickly |

## Interpreting the total

| Score | Action |
| --- | --- |
| 20 to 25 | Build now. This is a strong first win candidate |
| 14 to 19 | Strong candidate. Queue behind anything scoring higher |
| 9 to 13 | Hold. Revisit if it recurs or if reach grows |
| Under 9 | Decline, with an explanation to whoever raised it |

## Automatic holds

Regardless of score, hold if:

- It is blocked by a governance or access question that should be settled first
- It requires data or systems the team does not currently have access to
- The requesting team does not have capacity to support it after launch

## Blank scoring sheet

Copy this per candidate:

---

**Candidate:** XXX
**Raised by:** XXX
**Date:** XXX

| Dimension | Score | Note |
| --- | --- | --- |
| Frequency | /5 | |
| Reach | /5 | |
| Time cost | /5 | |
| Measurability | /5 | |
| Build effort | /5 | |
| **Total** | **/25** | |

**Automatic holds triggered:** none / XXX

**Decision:** build now / queue / hold / decline

**Reasoning:**

**Communicated back to requester:** yes / no, on XXX
