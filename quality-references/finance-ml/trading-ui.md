# Trading UIs & Financial Visualization

> Reference this file when building: trading dashboards, financial chart UIs, quant strategy notebooks, market data displays.

---

## Top Pick: Start Here

For the frontend chart: **[tradingview/lightweight-charts](https://github.com/tradingview/lightweight-charts)** (14.2k stars)

For the dashboard layout: **[satnaing/shadcn-admin](https://github.com/satnaing/shadcn-admin)** (11.5k stars) — use the dashboard shell, add TradingView charts inside

For Python strategy notebooks: **[je-suis-tm/quant-trading](https://github.com/je-suis-tm/quant-trading)** (9.5k stars)

---

## Building a Trading Dashboard

Combine these references:

1. **Dashboard shell** — from `satnaing/shadcn-admin` or `dubinc/dub` → sidebar, header, responsive layout
2. **Candlestick chart** — from `tradingview/lightweight-charts` → Canvas-based, real-time streaming
3. **Analytics charts** — from `plouc/nivo` or Recharts → P&L curves, drawdown charts, allocation pies
4. **Theming** — from `shadcn-ui/ui` → CSS variable tokens so charts match the dashboard theme
5. **State management** — from `lobehub/lobe-chat` Zustand patterns → manage watchlists, positions, settings

**Inline pattern — Trading dashboard layout:**
```tsx
function TradingDashboard() {
  return (
    <div className="flex min-h-screen flex-col">
      {/* Top bar: symbol selector, timeframe, account info */}
      <header className="flex h-12 items-center gap-4 border-b px-4">
        <SymbolSearch />
        <TimeframeSelector />
        <div className="ml-auto flex items-center gap-4">
          <AccountBalance />
          <ThemeToggle />
        </div>
      </header>

      <div className="flex flex-1">
        {/* Main chart area */}
        <div className="flex-1 p-4">
          <Card className="h-full">
            <CandlestickChart symbol={selectedSymbol} timeframe={timeframe} />
          </Card>
        </div>

        {/* Right panel: order book, positions, orders */}
        <aside className="hidden w-80 border-l lg:block">
          <Tabs defaultValue="orderbook">
            <TabsList className="w-full">
              <TabsTrigger value="orderbook">Order Book</TabsTrigger>
              <TabsTrigger value="positions">Positions</TabsTrigger>
              <TabsTrigger value="orders">Orders</TabsTrigger>
            </TabsList>
            <TabsContent value="orderbook"><OrderBook /></TabsContent>
            <TabsContent value="positions"><PositionsTable /></TabsContent>
            <TabsContent value="orders"><OrdersTable /></TabsContent>
          </Tabs>
        </aside>
      </div>

      {/* Bottom panel: portfolio analytics */}
      <div className="grid h-48 grid-cols-3 gap-4 border-t p-4">
        <EquityCurveChart />
        <DrawdownChart />
        <AllocationPieChart />
      </div>
    </div>
  );
}
```

---

## Repos (Detail)

### [tradingview/lightweight-charts](https://github.com/tradingview/lightweight-charts)
**Stars**: ~14,200 | **Stack**: TypeScript, HTML5 Canvas

See [`data-viz/charts.md`](../data-viz/charts.md) for full details and inline code pattern.

Key points for trading UIs:
- Canvas-based = handles thousands of candles smoothly
- Plugin system for custom indicators and overlays
- Real-time streaming updates via `.update()` method
- Crosshair sync across multiple chart panes

---

### [je-suis-tm/quant-trading](https://github.com/je-suis-tm/quant-trading)
**Stars**: ~9,500 | **Stack**: Python, Jupyter, Matplotlib, Pandas

See [`finance-ml/portfolio-backtest.md`](portfolio-backtest.md) for full details.

Key points for strategy visualization:
- Each notebook is a complete strategy: data → signals → backtest → charts
- Publication-ready matplotlib: candlestick overlays, dual-axis, position tracking
- 17 strategies from simple (MACD) to complex (Monte Carlo, graph-theory)

---

### [polakowo/vectorbt](https://github.com/polakowo/vectorbt)
**Stars**: ~7,000 | **Stack**: Python, NumPy, Numba, Plotly

See [`finance-ml/portfolio-backtest.md`](portfolio-backtest.md) for full details.

Key points for analytics visualization:
- Plotly interactive dashboards in Jupyter
- Parameter sweep heatmaps
- Drawdown analysis, trade markers, equity curves
- Runs 1000x faster than event-driven backtesting

---

## Financial Chart Color Conventions

```tsx
// Standard financial colors — use these consistently
const FINANCIAL_COLORS = {
  profit: "#22c55e",      // green-500 — gains, up moves
  loss: "#ef4444",        // red-500 — losses, down moves
  neutral: "#6366f1",     // indigo-500 — price lines, indicators
  volume: "#64748b",      // slate-500 — volume bars
  grid: "hsl(var(--border))",
  text: "hsl(var(--muted-foreground))",
  background: "hsl(var(--card))",
};

// For candlesticks:
const CANDLE_COLORS = {
  upColor: "#22c55e",
  downColor: "#ef4444",
  wickUpColor: "#22c55e",
  wickDownColor: "#ef4444",
  borderVisible: false,
};
```

## Key Metrics to Display

```tsx
// Standard trading dashboard metrics
interface PortfolioMetrics {
  totalReturn: number;       // e.g., 23.5%
  annualizedReturn: number;  // e.g., 12.1%
  sharpeRatio: number;       // e.g., 1.85
  maxDrawdown: number;       // e.g., -15.3%
  winRate: number;           // e.g., 58.2%
  profitFactor: number;      // e.g., 2.1
  totalTrades: number;       // e.g., 147
  avgHoldingPeriod: string;  // e.g., "4.2 days"
}
```
