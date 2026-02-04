Contrast verification for the green title
---------------------------------------

Chosen Tailwind class: text-green-700

Hex value (Tailwind v3 default): #15803d

Background assumed: white (#ffffff)

Contrast calculation (sRGB -> linear -> relative luminance):
 - #15803d (R=0x15=21, G=0x80=128, B=0x3d=61)
 - sRGB normalized: R=0.08235, G=0.50196, B=0.23922
 - Linearized: R_lin ≈ 0.0075, G_lin ≈ 0.216, B_lin ≈ 0.0466
 - Relative luminance L_text = 0.2126*R_lin + 0.7152*G_lin + 0.0722*B_lin ≈ 0.1595
 - Background luminance L_bg (white) = 1.0
 - Contrast ratio = (L_bg + 0.05) / (L_text + 0.05) ≈ (1.05) / (0.1595 + 0.05) ≈ 5.01 : 1

WCAG results:
 - WCAG AA (normal text) requires >= 4.5:1 — PASS (≈ 5.01:1)
 - WCAG AA (large text) requires >= 3:1 — PASS
 - WCAG AAA (normal text) requires >= 7:1 — FAIL

Notes:
 - If stronger contrast is desired, text-green-800 (#166534) yields ≈ 7.11:1 (meets AAA for normal text against white).
 - This verification assumes a white page background (#ffffff). If your project uses a different background color, recompute with that background.

Recommendation:
 - Use class="text-green-700" on the h1 for WCAG AA compliance against a white background. For higher contrast, prefer text-green-800. 
