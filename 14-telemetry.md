# Telemetry

**Concept.** Client telemetry covers failures, real-world experience and product
events without duplicating handlers or leaking data — on web and on native, where
a crash with no symbols and a start-up nobody measured are the two failures
nobody sees.

> **How to read this file.** 🌐 Generic pattern is the portable law; 🛠️
> Project-specific is that same law expressed as code in TypeScript · React,
> with the native form beside it.
> The split, `XXX-n` versus `XXX-Ln`, and why an `ARC-…` law is
> cited and never restated: `turystack-frontend-pattern` › *How a section is
> written*. `TEL-n` here is the frontend's namespace — the backend skill has
> its own `TEL-n`, and the two never cross.

---

**Rules defined here:** `TEL-1` · `TEL-2` · `TEL-3` · `TEL-4` · `TEL-7` ·
`TEL-8` · `TEL-9` — the law is the *Invariants* table below; every ❌ item cites the id
it violates.

**Retired ids:** `TEL-5` · `TEL-6` — retired, not renumbered. A review or
commit citing one points at a rule that no longer exists; the number is never
reused.

## 🌐 Generic pattern (portable — stack-independent)

### Invariants (the law the gates enforce)

| ID | Law (one line) | Mobile (iOS · Android) | Class | Gate | Detector (🛠️) |
|---|---|---|---|---|---|
| TEL-1 | The provider is initialized once, at bootstrap | Same, in the app's entry (`App` · `Application`) | constitutional | `manual` | Placement / ❌ |
| TEL-2 | The root error boundary reports before rendering the fallback | No render boundary: the crash reporter, installed at the entry, captures the crash and the hang, symbolicated (`TEL-9`) | constitutional | `manual` | Error reporting / ❌ |
| TEL-3 | Global and unhandled errors are captured once; no duplicate capture when the vendor already does it | Same | constitutional | `manual` | Error reporting / ❌ |
| TEL-4 | An API error keeps its catalogue code and status for correlation | Same: the report keeps `ApiError.code` and `status` | constitutional | `grit:log-level` | Error reporting / ❌ |
| TEL-7 | Real-user metrics are enabled when the product requires them | Native vitals: cold start, hang rate (iOS) · ANR rate (Android), slow and frozen frames — from MetricKit · Android vitals and `JankStats` | constitutional | `manual` | Real-user metrics |
| TEL-9 | A release ships with its symbols uploaded in CI — source maps (web), dSYM (iOS), the R8 mapping and native symbols (Android) — and a release whose upload failed is red | Same: dSYM · `mapping.txt` uploaded by the release job | constitutional | `manual` | Symbols / ❌ |
| TEL-8 | The vendor sits behind an app-local module; a component never imports the vendor SDK | Same | constitutional | `biome:noRestrictedImports` | Placement / ❌ |

Ids are stable across versions; a gap is a law that moved to the constitution.

**Why TEL-4 is a law and not a nicety.** The catalogue code is the only thing
that ties a client-side report to the backend log that produced it
(`ARC-ERR-2`). Reporting the failure as a fresh message string breaks that
join, and the same incident then reads as two unrelated problems.

**Why TEL-9 is a law.** A crash report without symbols is a list of addresses:
it says that the app died and never where. Symbols uploaded by hand are
uploaded until the week someone forgets, which is the week the crash ships. The
upload belongs to the release job, and its failure fails the release.

## Governed by the constitution

These laws live in `turystack-architecture-pattern` and are not restated here.
What follows is how the Turystack frontend expresses them.

| ID | Law | How this stack expresses it | Mobile (iOS · Android) |
|---|---|---|---|
| `ARC-OBS-1` | Every operation carries a correlation identifier. | the SDK client sends it; the report carries it back | `RequestIdMiddleware` sends it; the report carries it back |
| `ARC-OBS-5` | Dimensions and attributes are low cardinality. | `plan`, `status`, `route` — never an id or free text | same |
| `ARC-OBS-7` | An alert represents actionable impact. | an expected inline error is not automatically an alert | same |
| `ARC-OBS-8` | Instrumentation never changes behavior. | a failed report never breaks a render | same |
| `ARC-ERR-2` | The code is the contract; the message is human. | reports carry `Exception.code`, not the rendered text | reports carry `ApiError.code`, not the rendered text |
| `ARC-SEC-7` | Secrets stay out of telemetry. | no form payload or token in an event | same |
| `ARC-LAY-8` | Infra covered by a lib is used directly. | when a Turystack lib covers the provider, no parallel wrapper | same |

---

## 🛠️ Project-specific (TypeScript · React)

### Placement

`telemetry/` is optional and is born when a provider is selected. It exposes the
app's API (`initTelemetry`, `reportError`, `trackEvent`) and is the only place
that imports the vendor. If a Turystack lib covers that integration, use it
directly and do not create a parallel wrapper.

### Error reporting

- The root boundary reports render failures.
- Unhandled rejections and global errors are captured by the bootstrap/vendor.
- An API error preserves its catalogue `code` and its status — read with
  `apiExceptionOf(error)` and `statusOf(error)` of `@turystack/react-i18n`;
  the body on the wire spells the same status `status_code`.
- An expected error already presented inline does not necessarily become an
  alert; report according to the product's policy.

### Native

- The crash reporter starts in the entry (`App.init` · `Application.onCreate`)
  through the app's `telemetry` module (`TEL-1`, `TEL-8`); it captures crashes,
  hangs (iOS) and ANRs (Android).
- An `ApiError.code` · `ApiException.code` and the status ride along on a
  reported failure (`TEL-4`), never the body.
- Vitals (`TEL-7`): cold start (process start → first frame of the first
  screen), hang rate · ANR rate, slow and frozen frames — MetricKit's payloads
  on iOS, Android vitals and `JankStats` on Android — reported by app version so
  a release that regressed shows as one.

### Symbols

The release job uploads what turns addresses back into code (`TEL-9`): the web
build's source maps (uploaded to the vendor, never served publicly), the iOS
archive's dSYMs, and Android's R8 `mapping.txt` plus native symbols. A failed
upload fails the job.

### Product signals

Name the event after the domain (`invoice_paid`, `subscription_cancelled`) and
record only useful, limited dimensions (`plan`, `paymentMethod`, `status`). IDs
and free text do not become analytics attributes.

### Real-user metrics

- LCP, INP and CLS are measured when RUM is enabled.
- RUM initializes once at the root and respects consent/data policy.

### ❌ Never do

- `[TEL-2]` Using `console.error` as production reporting.
- `[TEL-8]` Importing Sentry/PostHog/vendor inside a component.
- `[ARC-OBS-5]` Recording an event on every render or click with no product meaning.
- `[ARC-SEC-7]` Sending an API/form payload to "make debugging easier".
- `[TEL-4]` Reporting an API error as a new string and losing its `code`.
- `[TEL-1]` Initializing the provider inside a component or a route.
- `[TEL-3]` Capturing the same unhandled rejection in both the bootstrap and the vendor.
- `[ARC-OBS-8]` Letting a failed report break the render it was observing.
- `[TEL-9]` Shipping a native release whose dSYM or mapping was not uploaded, or serving source maps publicly instead of uploading them.
- `[TEL-7]` A native app with no cold-start, hang/ANR or frame measure — the slow start nobody reports.
