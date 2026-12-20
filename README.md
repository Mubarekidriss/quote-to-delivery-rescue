# Quote-to-Delivery Rescue

**Practice Simulation** · Excel · Supply planning and project coordination

A fictional distributor must quote and deliver 12 order lines to three sites. After the baseline is built, North adds five business days to the lead time for conduit couplings (E-104). Without a sourcing change, two customer lines would miss their deadlines.

## Decision

The baseline uses warehouse stock and splits purchases across two vendors. The rescue moves all purchased items onto one Lakes purchase order, keeping the warehouse stock allocation unchanged. Moving only E-104 would leave $31.79 in merchandise savings on the remaining North lines, less than the $35 North freight charge. Full consolidation is $3.21 cheaper than that partial switch.

| Measure | Split-PO baseline | Revised: one Lakes PO |
| --- | ---: | ---: |
| On-time customer lines | 12 / 12 | 12 / 12 |
| Landed cost | $770.73 | $781.92 |
| Quote at 20% gross margin | $963.41 | $977.40 |
| Gross margin if the original quote is held | 20.0% | 18.8% |
| Purchase orders | 2 | 1 |

The rescue costs $11.19 more than the original baseline. It protects the simulated deadlines if Lakes confirms the full order and the customer confirms receiving times. The case assumes business days with no holidays, one warehouse-to-customer business day, and one freight charge per purchase order.

## Files

- [Excel workbook](Quote-to-Delivery-Rescue.xlsx): source inputs, quote and stock allocation, delivery dates, risk log, and customer update. Start on the `Compare` tab for the results or `Start here` for the scenario.
- [Decision memo](Decision-Memo.pdf): why the sourcing plan changed, the cost and schedule impact, and the simulated customer update.
- [Comparison screenshot](screenshots/compare.png) and [delivery plan and risk log screenshot](screenshots/plan-and-risks.png).

![Workbook comparison showing on-time delivery, cost and margin for both scenarios](screenshots/compare.png)

## Project scope

Mubarek Idris documented the sourcing decision and its rationale for this practice simulation. The customer, inputs, and results are fictional. This is not employer or client work.
