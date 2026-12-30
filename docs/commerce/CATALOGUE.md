# Catalogue — proposed commerce integration

POS intended to supply catalog, availability and prices; actual schemas/endpoints missing. Model general product with business-specific presentation only once contract verified; keep stable IDs, categories/hierarchy, images, availability and outlet context. Food modifiers/options may differ from retail variants/specifications. Do not assume variants, tax inclusion, stock counts, inventory reservations, or pricing hierarchy. No hardcoded category list even if POS promotion dropdown contains many categories and duplicate labels. Server validates selected option IDs and quantities.

Pagination/search/filter supported only according to contract, request cancellation on outlet/query change, cached public catalog with freshness and fallback images. No stock/price promise when unknown. Test deleted/renamed/category descendant, unavailable/out-of-stock, modifier/variant required, price changes mid-cart, duplicate names and long catalogs.
