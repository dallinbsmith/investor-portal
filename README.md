# Problem 7: Investor Portal (MSW)

## Background
LPs need a self-service portal to view their fund investments, distributions, documents, and statements. This is the LP-facing view of the fund management system.

## The Challenge
Build a React application using **MSW** to simulate the backend. This focuses on read-heavy operations and data presentation.

## Requirements

### MSW Handlers
- `GET /api/investor/profile` - Current LP's profile
- `GET /api/investor/funds` - Funds the LP is invested in
- `GET /api/investor/funds/:id` - Detailed fund position
- `GET /api/investor/distributions` - Distribution history
- `GET /api/investor/documents` - Available documents (K-1s, reports, etc.)
- `GET /api/investor/capital-calls` - Pending/completed capital calls

### React Application
1. Dashboard with portfolio overview
2. Fund detail view with performance metrics
3. Distribution history with filtering
4. Document library with download simulation
5. Capital call status tracker

## Key Metrics to Display
```
Portfolio Summary:
- Total Committed: $15,000,000
- Total Contributed: $9,000,000
- Total Distributed: $2,500,000
- Net Asset Value: $11,200,000
- TVPI: 1.52x (Total Value / Paid In)
- DPI: 0.28x (Distributed / Paid In)

Per Fund:
- Commitment / Contributed / Unfunded
- Distributions received
- Current NAV
- IRR (Internal Rate of Return)
```

## Starter Files
- `src/` - React application
- `src/mocks/` - MSW handlers and comprehensive mock data
- `package.json` - Includes MSW dependency

## Setup
```bash
npm install
npm run dev
```

## Bonus Challenges
- Add date range filtering for distributions
- Implement document "download" with blob generation
- Add fund comparison view
- Create notification center for pending actions
- Add export to CSV functionality
# investor-portal
