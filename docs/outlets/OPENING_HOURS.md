# Opening hours and availability

CONFIRMED: opening hours displayed for all outlets and maintained in POS. Maldives operating context UTC+5 / Indian/Maldives. Exact payload and timezone semantics for hours OPEN; use verified server-provided status if available.

Proposed handling: normalize weekday schedules, potentially multiple intervals, closed days, holiday exceptions and temporary closures only if supported. For interval ending before start, clarify next-day convention; avoid assuming equal start/end means 24h. Display original accurate schedule even if live open/closed cannot be determined. If confirmed overnight convention, evaluate both today's intervals and yesterday's overnight tail; e.g. 18:00–02:00 continues until next morning. Distinguish service-specific pickup/delivery availability from business hours. Opening soon/closing soon threshold and scheduled ordering are open decisions. Recompute indicator as time passes and on foreground, revalidate server at checkout.

Test midnight, day break, time-zone change on device, closed day, split hours, exact boundary (contract-defined inclusive/exclusive), missing hours, stale cache, holiday and temporary closure if supported. Never infer order acceptance from hours alone.
