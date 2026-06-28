# Walkthrough - KoinX Tax-Loss Harvesting Simulator

We have completed the implementation of the KoinX Tax-Loss Harvesting simulator. The application has been built from scratch, verified, compiled successfully, and is ready for production.

Below is a summary of the files created and modifications made.

## Codebase Summary

### 1. Types & Constants
- Created [types/index.ts](file:///C:/Users/kulsu/.gemini/antigravity/scratch/koinx-tax-harvesting/src/types/index.ts): Declared clean interfaces for holdings data, tax summary configurations, range simulations, and tax calculations.
- Created [constants/index.ts](file:///C:/Users/kulsu/.gemini/antigravity/scratch/koinx-tax-harvesting/src/constants/index.ts): Declared baseline capital gains ($15k STCG / $10k LTCG), tax rates (30% STCG / 15% LTCG), and mock holdings representing standard cryptocurrencies.

### 2. Logic & Services
- Created [utils/taxCalculator.ts](file:///C:/Users/kulsu/.gemini/antigravity/scratch/koinx-tax-harvesting/src/utils/taxCalculator.ts): Implemented the offset engine applying standard taxation rules. Short-term losses offset short-term gains first, then long-term gains. Long-term losses only offset long-term gains.
- Created [services/api.ts](file:///C:/Users/kulsu/.gemini/antigravity/scratch/koinx-tax-harvesting/src/services/api.ts): Set up mock API calls with `setTimeout` delays and local-storage-persisted server error simulation.

### 3. State Management
- Created [context/TaxHarvestingContext.tsx](file:///C:/Users/kulsu/.gemini/antigravity/scratch/koinx-tax-harvesting/src/context/TaxHarvestingContext.tsx): Manages selection states, sliders, loader statuses, error limits, and memoizes calculations.
- Created [hooks/useTaxHarvesting.ts](file:///C:/Users/kulsu/.gemini/antigravity/scratch/koinx-tax-harvesting/src/hooks/useTaxHarvesting.ts): Exported context hooks using TS-safe checks.

### 4. Custom UI Elements
- Created [components/Badge.tsx](file:///C:/Users/kulsu/.gemini/antigravity/scratch/koinx-tax-harvesting/src/components/Badge.tsx): Visual pills for STCG/LTCG, gains/losses.
- Created [components/Checkbox.tsx](file:///C:/Users/kulsu/.gemini/antigravity/scratch/koinx-tax-harvesting/src/components/Checkbox.tsx): Accessible form checkbox.
- Created [components/Loader.tsx](file:///C:/Users/kulsu/.gemini/antigravity/scratch/koinx-tax-harvesting/src/components/Loader.tsx): Pulse skeletons and loading indicators.
- Created [components/EmptyState.tsx](file:///C:/Users/kulsu/.gemini/antigravity/scratch/koinx-tax-harvesting/src/components/EmptyState.tsx): Placeholder card.
- Created [components/SummaryItem.tsx](file:///C:/Users/kulsu/.gemini/antigravity/scratch/koinx-tax-harvesting/src/components/SummaryItem.tsx): Standard presentation list rows.
- Created [components/TaxSavingsBanner.tsx](file:///C:/Users/kulsu/.gemini/antigravity/scratch/koinx-tax-harvesting/src/components/TaxSavingsBanner.tsx): emerald alert showing dynamic savings.

### 5. Layout & Core Components
- Created [components/Header.tsx](file:///C:/Users/kulsu/.gemini/antigravity/scratch/koinx-tax-harvesting/src/components/Header.tsx): KoinX branding with an error-simulator toggle in the top bar.
- Created [components/Footer.tsx](file:///C:/Users/kulsu/.gemini/antigravity/scratch/koinx-tax-harvesting/src/components/Footer.tsx): Legal info and Indian tax disclaimer.
- Created [components/CapitalGainCard.tsx](file:///C:/Users/kulsu/.gemini/antigravity/scratch/koinx-tax-harvesting/src/components/CapitalGainCard.tsx): Styled card displaying summary data comparing Pre and Post states.
- Created [components/HoldingRow.tsx](file:///C:/Users/kulsu/.gemini/antigravity/scratch/koinx-tax-harvesting/src/components/HoldingRow.tsx): Displays individual holdings, inline range inputs, and real-time potential savings.
- Created [components/HoldingTable.tsx](file:///C:/Users/kulsu/.gemini/antigravity/scratch/koinx-tax-harvesting/src/components/HoldingTable.tsx): Renders data grid with filter tabs ("All", "Only Losses", "Only Gains"), sorting headers, and batch triggers.
- Created [pages/Dashboard.tsx](file:///C:/Users/kulsu/.gemini/antigravity/scratch/koinx-tax-harvesting/src/pages/Dashboard.tsx): Responsive dashboard compiling panels.

### 6. Styles & Scaffolding
- Modified [index.html](file:///C:/Users/kulsu/.gemini/antigravity/scratch/koinx-tax-harvesting/index.html): Imported the Google Inter font link and changed page title.
- Modified [src/index.css](file:///C:/Users/kulsu/.gemini/antigravity/scratch/koinx-tax-harvesting/src/index.css): Loaded Tailwind v4 directives and configured theme variable mappings.
- Modified [src/App.tsx](file:///C:/Users/kulsu/.gemini/antigravity/scratch/koinx-tax-harvesting/src/App.tsx): Wraps the page layout within context provider.

---

## Verification Results

### Build Verification
Run compilation test:
```powershell
npm run build
```
Result:
- **Build successful**
- Output bundle:
  - `dist/index.html` (0.74 kB)
  - `dist/assets/index-CsGJus1D.css` (29.31 kB)
  - `dist/assets/index-qXySU497.js` (227.58 kB)
- Verified that strict TypeScript checks compile cleanly without unused variable errors or verbatim module import warnings.

### Design Verification
- **Aesthetic**: Implemented slate layouts, clean tables, subtle borders, natural hover states, and accessibility parameters (e.g. keyboard triggers for checkboxes).
- **Responsive Layout**: Validated that layout stacks cards on mobile and enables side-by-side grids on large monitors with scrollable tables.
