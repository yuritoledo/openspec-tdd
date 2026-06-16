# Before / after — false red vs solid red

Same `tests.md` scenario. Two ways to write the red phase.

## ❌ Before — placeholder (false red)

```ts
import { describe, it, expect } from "vitest"

describe("AbilityCard", () => {
  it("renders the cast button when the ability is in range", () => {
    expect.fail("TDD Red Phase: Implementation missing")
  })
})
```

- Proves nothing — it would "fail" even if the contract were wrong.
- Gets fully **rewritten** at green, so the red phase bought you zero coverage.
- If someone forgets to come back, `tests.md` shows ✅ while the feature has **no real test**.

## ✅ After — solid red (this plugin)

```ts
import { render } from "@/test/render"     // ← discovered: project render helper
import { usePartyAtom } from "@/lib/atoms/party"
import { describe, it, expect, vi, beforeEach } from "vitest"

import { AbilityCard } from "./ability-card" // ← does not exist yet → import = RED

vi.mock("@/lib/atoms/party")

describe("AbilityCard", () => {
  beforeEach(() => vi.clearAllMocks())

  it("renders the cast button when the ability is in range", () => {
    vi.mocked(usePartyAtom).mockReturnValue({ ap: 3, range: 2 } as never)
    const { screen } = render(<AbilityCard id="fireball" distance={1} />)
    expect(screen.getByTestId("ability-cast-btn")).toBeInTheDocument()
  })

  it("disables the cast button when the target is out of range", () => {
    vi.mocked(usePartyAtom).mockReturnValue({ ap: 3, range: 1 } as never)
    const { screen } = render(<AbilityCard id="fireball" distance={3} />)
    expect(screen.getByTestId("ability-cast-btn")).toBeDisabled()
  })
})
```

- Fails for the **right reason**: `./ability-card` / `ability-cast-btn` don't exist yet.
- Defines the `data-testid` contract `opsx:apply` must satisfy.
- Turns green by **implementing**, with **no test rewrite**.
- Guards against regressions from the first commit.

## What the gate reports

```text
## opsx:tdd complete — rpg-feat-combat-abilities
Runner: npx vitest run   Render helper: @/test/render
Tests written: 14
RED (expected): 14 — Failed to resolve import "./ability-card"
Unexpected passes: 0
New data-testid contract (apply must implement these exact ids):
  - ability-cast-btn  → ability-card.tsx
  - ability-cost-ap   → ability-card.tsx
  - turn-indicator    → battle-grid.tsx
  - enemy-hp-bar-{id} → enemy-unit.tsx
  ...
```
