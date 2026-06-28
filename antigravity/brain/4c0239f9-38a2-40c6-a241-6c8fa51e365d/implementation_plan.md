# Implementation Plan - KoinX Tax Loss Harvesting

This implementation plan outlines the steps to build a responsive, production-quality Tax Loss Harvesting simulation application. The app will feature a realistic holdings table, dynamic calculators for capital gains tax offsets, and summary cards comparing Pre-Harvesting and After-Harvesting states.

## User Review Required

> [!IMPORTANT]
> **Active Workspace Recommendation**:
> Since there is no active workspace currently, we have set up the project in the subdirectory:
> `C:\Users\kulsu\.gemini\antigravity\scratch\koinx-tax-harvesting`
> We recommend setting this subdirectory as your active workspace for a seamless development experience.

> [!NOTE]
> **Tax Offset Assumptions**:
> - We implement the standard tax offset rules:
>   - **Short-Term Capital Loss (STCL)** can offset both **Short-Term Capital Gains (STCG)** and **Long-Term Capital Gains (LTCG)**.
>   - **Long-Term Capital Loss (LTCL)** can only offset **Long-Term Capital Gains (LTCG)**.
>   - Selected assets with unrealized losses are harvested by selling a user-specified percentage (0% to 100%), which dynamically calculates the realized loss.
> - Default tax rates are set to:
>   - STCG Tax Rate: **30%** (matching VDA tax in India or standard short-term rates)
>   - LTCG Tax Rate: **15%** (matching standard long-term capital gains rates)
> - Initial baseline capital gains (representing gains already realized this year before harvesting) will be mock-loaded as:
>   - STCG: **$15,000**
>   - LTCG: **$10,000**

## Open Questions
- None at this stage. All requirements are well-defined. If you want to customize tax rates or initial capital gains, you will be able to do so directly through the UI settings dashboard.

## Proposed Changes

We will create a highly structured, TypeScript-enabled React application inside the `koinx-tax-harvesting` folder.

```
src/
  ├── assets/          # Icons & static files
  ├── components/      # UI Elements (Table, Rows, Cards, Checkbox, Badges)
  ├── constants/       # App constants and defaults
  ├── context/         # React Context for global state
  ├── hooks/           # Custom hooks for fetching and harvesting
  ├── pages/           # Dashboard layout page
  ├── services/        # Mock API calls
  ├── types/           # TS Interfaces
  └── utils/           # Math & tax calculations
```

---

### Component & File Blueprint

#### [NEW] [types/index.ts](file:///C:/Users/kulsu/.gemini/antigravity/scratch/koinx-tax-harvesting/src/types/index.ts)
Contains all TypeScript models: `CryptoHolding`, `TaxSummary`, `HarvestingSimulationState`, and custom hook return types.

#### [NEW] [constants/index.ts](file:///C:/Users/kulsu/.gemini/antigravity/scratch/koinx-tax-harvesting/src/constants/index.ts)
Holds default values, initial gains, tax rates, and mock data for crypto symbols.

#### [NEW] [utils/taxCalculator.ts](file:///C:/Users/kulsu/.gemini/antigravity/scratch/koinx-tax-harvesting/src/utils/taxCalculator.ts)
Pure utility functions for capital gains:
- `calculatePnL(quantity, buyPrice, currentPrice)`
- `calculateTaxLiability(stcg, ltcg, stcgRate, ltcgRate)`
- `simulateHarvesting(initialGains, selectedHoldings, taxRates)`

#### [NEW] [services/api.ts](file:///C:/Users/kulsu/.gemini/antigravity/scratch/koinx-tax-harvesting/src/services/api.ts)
Mock service to fetch holdings and baseline tax data with simulated network latency (800ms), and error handling toggles.

#### [NEW] [context/TaxHarvestingContext.tsx](file:///C:/Users/kulsu/.gemini/antigravity/scratch/koinx-tax-harvesting/src/context/TaxHarvestingContext.tsx)
State provider managing:
- Fetching states (loading, error, retry)
- Selected holdings
- Amount-to-sell percentages
- Dynamic calculations for Pre vs. Post-harvesting.

#### [NEW] [hooks/useTaxHarvesting.ts](file:///C:/Users/kulsu/.gemini/antigravity/scratch/koinx-tax-harvesting/src/hooks/useTaxHarvesting.ts)
React Hook wrapper around context usage for cleaner component structure.

#### [NEW] [components/Badge.tsx](file:///C:/Users/kulsu/.gemini/antigravity/scratch/koinx-tax-harvesting/src/components/Badge.tsx)
Highly crafted, visual indicators for STCG/LTCG and positive/negative returns.

#### [NEW] [components/Checkbox.tsx](file:///C:/Users/kulsu/.gemini/antigravity/scratch/koinx-tax-harvesting/src/components/Checkbox.tsx)
Custom accessible checkbox component with focus rings and animations.

#### [NEW] [components/Loader.tsx](file:///C:/Users/kulsu/.gemini/antigravity/scratch/koinx-tax-harvesting/src/components/Loader.tsx)
A premium-looking skeleton screen Loader that mirrors the dashboard structure.

#### [NEW] [components/EmptyState.tsx](file:///C:/Users/kulsu/.gemini/antigravity/scratch/koinx-tax-harvesting/src/components/EmptyState.tsx)
Displays when no assets are in the database or match filters.

#### [NEW] [components/SummaryItem.tsx](file:///C:/Users/kulsu/.gemini/antigravity/scratch/koinx-tax-harvesting/src/components/SummaryItem.tsx)
A key-value display row for financial stats.

#### [NEW] [components/CapitalGainCard.tsx](file:///C:/Users/kulsu/.gemini/antigravity/scratch/koinx-tax-harvesting/src/components/CapitalGainCard.tsx)
The UI card for displaying Capital Gains tax states:
- Pre-Harvesting Card (Dark Navy Charcoal palette)
- After-Harvesting Card (Sleek Slate/Charcoal palette)

#### [NEW] [components/HoldingRow.tsx](file:///C:/Users/kulsu/.gemini/antigravity/scratch/koinx-tax-harvesting/src/components/HoldingRow.tsx)
Renders a row in the holdings table.
- Highlighting when selected.
- Slider/Input to edit the "Amount to Sell" (from 0% to 100%).
- Showing potential tax offsets.

#### [NEW] [components/HoldingTable.tsx](file:///C:/Users/kulsu/.gemini/antigravity/scratch/koinx-tax-harvesting/src/components/HoldingTable.tsx)
Responsive holdings list. Supports sticky table headers, selective filtering (All vs. At-a-Loss vs. In-Profit), and sorting.

#### [NEW] [components/TaxSavingsBanner.tsx](file:///C:/Users/kulsu/.gemini/antigravity/scratch/koinx-tax-harvesting/src/components/TaxSavingsBanner.tsx)
A dynamic, eye-catching banner showing current tax savings if changes are harvested.

#### [NEW] [components/Header.tsx](file:///C:/Users/kulsu/.gemini/antigravity/scratch/koinx-tax-harvesting/src/components/Header.tsx)
Professional navigation header with app logo and system status indicators.

#### [NEW] [components/Footer.tsx](file:///C:/Users/kulsu/.gemini/antigravity/scratch/koinx-tax-harvesting/src/components/Footer.tsx)
Subtle footer containing notes on simulated data and standard tax disclosures.

#### [NEW] [pages/Dashboard.tsx](file:///C:/Users/kulsu/.gemini/antigravity/scratch/koinx-tax-harvesting/src/pages/Dashboard.tsx)
Combines all components in a clean, professional grid:
- Mobile: Cards stacked, Table scrollable.
- Desktop: Left 2/3 is Table, Right 1/3 is summary cards and action panels.

#### [MODIFY] [App.tsx](file:///C:/Users/kulsu/.gemini/antigravity/scratch/koinx-tax-harvesting/src/App.tsx)
Wraps page components inside the context provider.

---

## Verification Plan

### Automated Tests
- Run `npm run build` to verify TypeScript compile and Vite asset bundle production.
- Run `npm run lint` to verify syntax formatting.

### Manual Verification
- Simulate loading states by adjusting the API delay.
- Toggle the "Simulate API Error" switch to verify the error state and retry mechanism.
- Check "Select All" to harvest 100% of all losses, verifying that the "After Harvesting" card updates dynamically.
- Modify the "Amount to Sell" slider on individual rows and observe real-time calculations.
- Test responsive viewports (Mobile, Tablet, Desktop) to verify that the table becomes horizontally scrollable on small screens and cards wrap nicely.
