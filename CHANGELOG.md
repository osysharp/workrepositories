# Osysharp.WorkRepositories — changes

## 2.0.0
- Grouped into classes (`osy restructure`). Calls move:
  - `AcceptItem(item, …)` → `item.Accept(…)`
  - `AddItem(…)` → `RepositoryItem.Keep(…)`
  - `CloseItemTo(item, …)` → `item.CloseTo(…)`
  - `CloseKindTo(…)` → `RepositoryShare.CloseKind(…)`
  - `CurrentOf(item)` → `item.StandingVersion()`
  - `EraseExpiredItems()` → `RepositoryItem.EraseExpired()`
  - `EraseItem(item, …)` → `item.Erase(…)`
  - `ExpiredItems()` → `RepositoryItem.Expired()`
  - `ItemOf(…)` → `RepositoryItem.Keyed(…)`
  - `ItemPath()` → `RepositoryItem.PagePath()`
  - `ItemSheetOf(…)` → `ItemSheet.Read(…)`
  - `ItemsOf(…)` → `RepositoryItem.ForAssignment(…)`
  - `KeepItemUntil(item, …)` → `item.KeepUntil(…)`
  - `MeetWith(…)` → `RepositoryItem.MeetCriterion(…)`
  - `NoteDisagreement(…)` → `RepositoryDisagreement.Record(…)`
  - `OpenDisagreements(…)` → `RepositoryDisagreement.Unsettled(…)`
  - `OpenItemTo(item, …)` → `item.OpenTo(…)`
  - `OpenKindTo(…)` → `RepositoryShare.OpenKind(…)`
  - `QuestionItem(item, …)` → `item.Question(…)`
  - `ReconcileItem(item, …)` → `item.Reconcile(…)`
  - `RejectItem(item, …)` → `item.Reject(…)`
  - `RepositoryOf(…)` → `RepositorySheet.Read(…)`
  - `ResolveDisagreement(disagreement, …)` → `disagreement.Resolve(…)`
  - `RestrictItem(item, …)` → `item.Restrict(…)`
  - `ReviseItem(item, …)` → `item.Revise(…)`
  - `RuleFor(…)` → `KindRule.ForKind(…)`
  - `SupersedeItem(item, …)` → `item.Supersede(…)`
  - `TakeContributorOffRepositories(…)` → `RepositoryItem.TakeContributorOff(…)`
  - `VersionsOf(item)` → `item.History()`
- No longer public, so a project cannot call them: `ByWords(…)`, `StandingTone(…)`, and the components `RepositoryItemRow`
  and `VersionCard`. They are the package's own now: the wording helpers on `RepositoryWords`, the two components drawn by
  `RepositoryList` and `RepositoryItemView`, which stay public.
- `RepositoryItem.PagePath()` and `RepositorySheet.Read(…)` are asked by the repository's own page as it opens, so each is a
  `[Server]` door for a signed-in caller; what they read is read under each row's own rules, as before.
- Published tools, actions and actors keep their names: what calls them by name is unchanged.
- A project moves when it bumps the kit: `use Osysharp.WorkRepositories@2;`, then the calls above.
