# Osysharp.WorkRepositories.Agents — changes

## 3.0.0
- Grouped into classes (`osy restructure`). Calls move:
  - `HandItemsTo(…)` → `AgentFindings.HandItemsTo(…)`
  - `ListItems(…)` → `AgentFindings.ListItems(…)`
  - `NoteItemsDisagree(…)` → `AgentFindings.NoteItemsDisagree(…)`
  - `ProposeAction(…)` → `AgentFindings.ProposeAction(…)`
  - `ReadItem(…)` → `AgentFindings.ReadItem(…)`
  - `RecordCorrespondence(…)` → `AgentFindings.RecordCorrespondence(…)`
  - `RecordEvidence(…)` → `AgentFindings.RecordEvidence(…)`
  - `RecordFinding(…)` → `AgentFindings.RecordFinding(…)`
  - `TakeItemsFrom(…)` → `AgentFindings.TakeItemsFrom(…)`
- `Recorded` and `WorkInHand` are private to `AgentFindings` now: nothing outside the kit called them.
- Published tools, actions and actors keep their names: what calls them by name is unchanged.
- A project moves when it bumps the kit: `use Osysharp.WorkRepositories.Agents@3;`, then the calls above.
