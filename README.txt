Texas Tech University Applied Personal Finance Calculator Suite
===============================================================

Version 2.0 - December 2026

PURPOSE
This suite provides course-neutral educational calculators for Applied Personal Finance instruction. The calculators share a common Texas Tech University Applied Personal Finance brand, four-step workflow, consistent controls, interpretation prompts, reasonableness checks, print/save behavior, and educational disclosures.

FILES
- index.html - topic-based navigation hub with an optional PFI 3301 sequence
- tvm.html
- financial-statements.html
- credit-card-payoff.html
- borrowing.html
- college-roi.html
- retirement-match.html
- health-insurance-comparison.html
- homeowners-coinsurance.html
- federal-tax.html
- assets/apf-theme.css - shared visual design system
- assets/apf-common.js - shared behavior and learning prompts
- assets/ttu-personal-finance-reverse.webp - provided Texas Tech Personal Finance brand image

DEPLOYMENT
Upload the complete folder contents to the root of a GitHub Pages repository. Keep the assets folder intact. Use index.html as the landing page.

STUDENT EXPERIENCE
1. Identify the financial question.
2. Enter known information and assumptions.
3. Calculate.
4. Interpret the result and perform a reasonableness check.

All student-entered fields start blank. Optional practice examples populate fields without automatically calculating where supported.


Version 2.1 usability refinements:
- Replaced the four equal Identify/Enter/Calculate/Interpret tiles with a compact "Before you calculate" guidance box.
- Added calculator-specific plain-language definitions for common terms and input concepts.
- Definitions are expandable to keep the primary calculator interface uncluttered.

Version 2.2 refinements:
- TVM: added Texas Instruments BA II Plus keystroke guidance for TVM setup, P/Y, C/Y, END/BGN, zero vs unknown values, cash-flow signs, and CPT usage.
- Federal Tax: added 2027 tax-year option using IRS Revenue Procedure 2026-35 figures; added 2027 standard deductions and ordinary income tax brackets; added 2027 reference information; redesigned the form for a more horizontal layout; added explicit common-term definitions.
- Borrowing: removed duplicated Learning Support & Methodology content while retaining the detailed how-to, concepts, methodology, disclosures, and a concise sources section.
- College Cost: expanded Return on Investment (ROI) wording and plain-language explanation.
- Retirement Match: clarified employer match rate versus match cap with a dollar-for-dollar example.
- All calculators: added the independent-instructional-resource disclaimer requested by the instructor.

Version 2.3 TVM refinement:
- Expanded the Excel equivalency section into a step-by-step Excel tutorial.
- Added calculator-to-Excel field mapping, periodic rate/time conversion, cash-flow sign guidance, worked FV example, function syntax for FV/PV/PMT/NPER/RATE, END/BEGIN timing guidance, and common Excel TVM mistakes.
- Retained and integrated the detailed BA II Plus keystroke guide beneath the Excel section.

Version 2.3.1 TVM practice-example fix:
- Moved the TVM practice-example loader from the shared suite script into the TVM calculator itself.
- The example now explicitly leaves FV blank because it is the unknown, enters PV as a true zero, sets PMT as money invested, and loads monthly compounding/payment timing correctly.
- Added a student-facing confirmation message and expected-result check of approximately $25,015.61.

Version 2.4 navigation redesign:
- Rebuilt the landing page around student navigation rather than course structure.
- Added a prominent "Start with the question you are trying to answer" orientation.
- Added topic jump links.
- Reorganized calculators into large, consistent student-facing cards with a short description and "Best for" guidance.
- Retained a smaller PFI 3301 course-sequence section at the bottom as secondary navigation.
- Simplified the visual hierarchy so the primary purpose of the page is finding the correct calculator quickly.

Version 2.4.1 navigation refinement:
- Moved each topic description directly beneath its section title so the heading and explanation read as one visual unit.
