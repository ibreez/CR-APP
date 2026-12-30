# Design system — initial direction

CONFIRMED: clean, unique, premium, restrained yellow accents; 80% food / 20% retail hierarchy. Exact branding/tokens pending owner approval. Proposed palette (not final): light warm ivory #FAF8F3, white #FFFFFF, ink #242424, muted #65615A, key yellow #EAC64D with dark foreground #242424, subtle border #E4E0D7. Dark theme if approved: deep charcoal #171717, surface #242424, text #F7F5EF, accent muted gold-yellow. Verify contrast of actual state combinations; never use yellow text on white without a tested contrast ratio.

## Reusable tokens and components
Typography: one approved legible family with disciplined display/body hierarchy; native readable text scaling. Spacing proposed 4/8/12/16/24/32; radii 8/12/16; subtle elevation and minimal borders. Components consume semantic tokens, not scattered hex codes. Primary actions, selected state, key highlights use yellow selectively. Error/success/warning use accessible semantic colors plus text/icon. Imagery: genuine food/retail photos from POS/approved assets, not random decorative placeholders in production.

Build app shell, bottom navigation, search, outlet card, product card, section header, chips, cart bar, button, modal/sheet, loading skeleton, error/empty state, dynamic banner variants, promo card, voucher ticket, loyalty card and ledger. States normal/pressed/focused/disabled/loading. Dark-mode card colors fade in place without shifting layout if theme transitions used; support reduced motion. Membership card shows name, current tier, live coin balance; unknown tier uses elegant neutral fallback, not fake tier.

Acceptance: one token system; no excessive colored surfaces; consistent components across phone sizes and both platforms; no clipping at larger text, contrast tested; no decorative copy unless useful.
