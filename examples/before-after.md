# Solid red example

`/opsx:tdd` reads `specs/**/*.md`, translates each `#### Scenario:` THEN clause into a real
assertion, and imports the not-yet-existing module. The suite fails because the implementation
is missing — not because of a stub.

## Example spec (input)

```markdown
### Requirement: Cast button respects range

#### Scenario: renders the cast button when the ability is in range
- **WHEN** `AbilityCard` is rendered with `distance={1}` and party `range=2`
- **THEN** an element with `data-testid="ability-cast-btn"` is present and enabled

#### Scenario: disables the cast button when the target is out of range
- **WHEN** `AbilityCard` is rendered with `distance={3}` and party `range=1`
- **THEN** the element with `data-testid="ability-cast-btn"` is disabled
```

## Generated test file (solid RED)

```ts
import { render } from "@/test/render"     // ← discovered: project render helper
import { usePartyAtom } from "@/lib/atoms/party"
import { describe, it, expect, vi, beforeEach } from "vitest"

import { AbilityCard } from "./ability-card" // ← does not exist yet → import = RED

vi.mock("@/lib/atoms/party")

describe("Requirement: Cast button respects range", () => {
  beforeEach(() => vi.clearAllMocks())

  it("renders the cast button when the ability is in range", () => {
    vi.mocked(usePartyAtom).mockReturnValue({ ap: 3, range: 2 } as never)
    const { screen } = render(<AbilityCard id="fireball" distance={1} />)
    expect(screen.getByTestId("ability-cast-btn")).toBeInTheDocument()
    expect(screen.getByTestId("ability-cast-btn")).not.toBeDisabled()
  })

  it("disables the cast button when the target is out of range", () => {
    vi.mocked(usePartyAtom).mockReturnValue({ ap: 3, range: 1 } as never)
    const { screen } = render(<AbilityCard id="fireball" distance={3} />)
    expect(screen.getByTestId("ability-cast-btn")).toBeDisabled()
  })
})
```

Fails for the **right reason**: `./ability-card` doesn't exist yet → import error → RED.
Defines the `data-testid` contract `opsx:apply` must satisfy.
Turns green by implementing — **no test rewrite needed**.

## What the gate reports

```text
## opsx:tdd complete — rpg-feat-combat-abilities
Runner: npx vitest run   Render helper: @/test/render
Specs read: 3 files · 14 scenarios
Tests written: 14
RED (expected): 14 — Failed to resolve import "./ability-card"
Unexpected passes: 0
New data-testid contract (apply must implement these exact ids):
  - ability-cast-btn  → AbilityCard.tsx
  - ability-cost-ap   → AbilityCard.tsx
  - turn-indicator    → BattleGrid.tsx
  - enemy-hp-bar-{id} → EnemyUnit.tsx
```
