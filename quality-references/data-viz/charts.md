# Data Visualization & Charts

> Reference this file when building: chart dashboards, analytics views, data-heavy UIs, financial charts, interactive graphs.

---

## Decision: Which chart approach?

| Need | Use | Reference Repo |
|---|---|---|
| Standard charts in React (bar, line, pie, area) | Recharts or nivo | plouc/nivo |
| Financial candlestick / real-time trading | TradingView Lightweight Charts | tradingview/lightweight-charts |
| Admin dashboard with charts | shadcn/ui + Recharts | satnaing/shadcn-admin |
| SQL-driven BI dashboards | Evidence | evidence-dev/evidence |
| Python interactive charts | Plotly | polakowo/vectorbt |
| Python static charts | Matplotlib | je-suis-tm/quant-trading |

---

## Repos

### [plouc/nivo](https://github.com/plouc/nivo)
**Stars**: ~14,000 | **Stack**: TypeScript, React, D3.js, React-spring

**Go to these files:**
- `packages/core/src/theming/` — Theme system that controls every visual element
- `packages/bar/src/Bar.tsx` vs `packages/bar/src/BarCanvas.tsx` — SVG vs Canvas rendering comparison
- `packages/` — Each chart type is its own package (@nivo/bar, @nivo/line, @nivo/heatmap)

**What to replicate:**
- **Monorepo per chart** — independent packages, independent versioning
- **Triple rendering** — same API across SVG, Canvas, HTML
- **Declarative theming** — nested theme object deep-merged for consistent styling
- **D3 computation separated from React rendering** — scales and layouts computed outside the render tree
- **React-spring transitions** — smooth enter/exit/update on data changes

**Inline pattern — Chart theming:**
```tsx
import { ResponsiveLine } from "@nivo/line";

const theme = {
  background: "transparent",
  textColor: "hsl(var(--foreground))",
  fontSize: 12,
  axis: {
    ticks: { text: { fill: "hsl(var(--muted-foreground))" } },
    legend: { text: { fill: "hsl(var(--foreground))", fontSize: 14 } },
  },
  grid: { line: { stroke: "hsl(var(--border))", strokeDasharray: "4 4" } },
  crosshair: { line: { stroke: "hsl(var(--primary))", strokeWidth: 1 } },
  tooltip: {
    container: {
      background: "hsl(var(--card))",
      color: "hsl(var(--card-foreground))",
      borderRadius: "var(--radius)",
      boxShadow: "0 4px 6px -1px rgb(0 0 0 / 0.1)",
      border: "1px solid hsl(var(--border))",
      padding: "8px 12px",
      fontSize: 13,
    },
  },
};

<ResponsiveLine
  data={chartData}
  theme={theme}
  colors={["hsl(var(--primary))", "hsl(var(--secondary))"]}
  margin={{ top: 20, right: 20, bottom: 50, left: 60 }}
  enableArea
  areaOpacity={0.1}
  enablePoints={false}
  useMesh
  curve="monotoneX"
/>
```

---

### [tradingview/lightweight-charts](https://github.com/tradingview/lightweight-charts)
**Stars**: ~14,200 | **Stack**: TypeScript, HTML5 Canvas, Rollup

**Go to these files:**
- `src/` — Canvas-based rendering architecture
- `plugin-examples/` — Extending charts with custom overlays without modifying core
- `indicator-examples/` — Technical indicator computation and rendering

**What to replicate:**
- **Canvas rendering** — pure Canvas, no SVG/DOM overhead, thousands of data points
- **Plugin system** — extend with custom drawings, overlays, indicators
- **O(1) append** — time-series data model optimized for streaming updates
- **Financial indicator patterns** — moving averages, bands, computed cleanly

**Inline pattern — Basic financial chart:**
```tsx
import { createChart, ColorType } from "lightweight-charts";
import { useEffect, useRef } from "react";

function CandlestickChart({ data }: { data: CandlestickData[] }) {
  const chartContainerRef = useRef<HTMLDivElement>(null);

  useEffect(() => {
    if (!chartContainerRef.current) return;

    const chart = createChart(chartContainerRef.current, {
      layout: {
        background: { type: ColorType.Solid, color: "transparent" },
        textColor: "hsl(var(--muted-foreground))",
      },
      grid: {
        vertLines: { color: "hsl(var(--border))" },
        horzLines: { color: "hsl(var(--border))" },
      },
      width: chartContainerRef.current.clientWidth,
      height: 400,
    });

    const candleSeries = chart.addCandlestickSeries({
      upColor: "#22c55e",
      downColor: "#ef4444",
      borderVisible: false,
      wickUpColor: "#22c55e",
      wickDownColor: "#ef4444",
    });

    candleSeries.setData(data);
    chart.timeScale().fitContent();

    const handleResize = () => {
      chart.applyOptions({ width: chartContainerRef.current!.clientWidth });
    };
    window.addEventListener("resize", handleResize);

    return () => {
      window.removeEventListener("resize", handleResize);
      chart.remove();
    };
  }, [data]);

  return <div ref={chartContainerRef} className="w-full" />;
}
```

---

### [satnaing/shadcn-admin](https://github.com/satnaing/shadcn-admin)
**Stars**: ~11,500 | **Stack**: TypeScript, React, Vite, shadcn/ui

**What to replicate:**
- Dashboard chart integration with shadcn/ui components
- Chart containers that resize responsively
- Stats cards + charts + tables on one page

---

### [evidence-dev/evidence](https://github.com/evidence-dev/evidence) *(Hidden Gem)*
**Stars**: ~6,100 | **Stack**: JavaScript, Svelte, DuckDB, Tailwind

**Go to these files:**
- `/sites/` — Example dashboard implementations
- `/packages/` — Query engine, viz components, deployment tooling

**What to replicate:**
- **SQL-in-Markdown** — write SQL in `.md`, reference results in charts
- **Templated pages** — one template generates per-customer dashboards
- **DuckDB** — local analytical queries without a server
- **Static site generation** for data-heavy dashboards

**When to use:** When building reporting tools or internal BI dashboards from SQL queries.

---

## Quick Pattern: Dashboard Chart Section

```tsx
function AnalyticsDashboard({ data }) {
  return (
    <div className="space-y-6">
      {/* Stats row */}
      <div className="grid gap-4 sm:grid-cols-2 lg:grid-cols-4">
        <StatCard label="Revenue" value="$45,231" change={12.5} icon={DollarSign} />
        <StatCard label="Users" value="2,350" change={-3.2} icon={Users} />
        <StatCard label="Orders" value="1,234" change={8.1} icon={ShoppingCart} />
        <StatCard label="Conversion" value="3.2%" change={1.2} icon={TrendingUp} />
      </div>

      {/* Charts row */}
      <div className="grid gap-4 lg:grid-cols-7">
        {/* Main chart — wider */}
        <Card className="lg:col-span-4">
          <CardHeader>
            <CardTitle>Revenue Over Time</CardTitle>
          </CardHeader>
          <CardContent>
            <div className="h-[300px]">
              <ResponsiveLine data={data.revenue} theme={chartTheme} />
            </div>
          </CardContent>
        </Card>

        {/* Side chart — narrower */}
        <Card className="lg:col-span-3">
          <CardHeader>
            <CardTitle>Revenue by Source</CardTitle>
          </CardHeader>
          <CardContent>
            <div className="h-[300px]">
              <ResponsivePie data={data.sources} theme={chartTheme} />
            </div>
          </CardContent>
        </Card>
      </div>

      {/* Data table */}
      <Card>
        <CardHeader>
          <CardTitle>Recent Transactions</CardTitle>
        </CardHeader>
        <CardContent>
          <DataTable columns={columns} data={data.transactions} />
        </CardContent>
      </Card>
    </div>
  );
}
```
