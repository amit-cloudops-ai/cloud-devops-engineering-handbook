# Incident Case Study: Cloudflare BYOIP Prefix Withdrawal — 20 February 2026

- **Source report:** [Cloudflare outage on February 20, 2026](https://blog.cloudflare.com/cloudflare-outage-february-20-2026/)
- **Source publication date:** 21 February 2026
- **Date accessed:** 3 December 2026
- **Collection index:** [danluu/post-mortems — Cloudflare entry](https://github.com/danluu/post-mortems)
- **Company / system:** Cloudflare / Addressing API / Bring Your Own IP (BYOIP)
- **Incident window:** 17:56–23:03 UTC on 20 February 2026 (6 hours, 7 minutes)

## Impact

A subset of Cloudflare customers using Bring Your Own IP (BYOIP) had their routes withdrawn from the Internet through Border Gateway Protocol (BGP). Their applications and services using those BYOIP prefixes became unreachable or experienced connection timeouts. The Cloudflare report also records HTTP 403 errors on the one.one.one.one website; DNS resolution through the 1.1.1.1 public resolver was not affected.

Cloudflare reported that approximately 1,100 prefixes were withdrawn between 17:56 and 18:46 UTC. This represented 25% of the 4,306 BYOIP prefixes advertised to the referenced peer. The incident did not affect every BYOIP customer: the configuration change was applied iteratively and was stopped before all customers were affected.

## Timeline

All times UTC, as reported by Cloudflare.

| Time | Event | Evidence |
|---|---|---|
| 2026-02-05 21:53 | Faulty sub-process merged into the codebase. | Cloudflare incident timeline |
| 2026-02-20 17:46 | Addressing API release containing the faulty sub-process completed. | Cloudflare incident timeline |
| 17:56 | The scheduled cleanup sub-task began running; prefix withdrawals started. | Cloudflare incident timeline |
| 18:13 | Cloudflare began responding to failures on one.one.one.one. | Cloudflare incident timeline |
| 18:18 | Internal incident declared. | Cloudflare incident timeline |
| 18:21 | Addressing API team paged and debugging began. | Cloudflare incident timeline |
| 18:46 | Faulty sub-task identified, stopped and disabled; remediation began. | Cloudflare incident timeline |
| 19:11 | Engineers began restoring serviceability for withdrawn prefixes and recovering removed prefixes. | Cloudflare incident timeline |
| 19:19 | Customer self-remediation guidance published; some customers re-advertised prefixes through the dashboard. | Cloudflare incident timeline |
| 19:44 | Database recovery for removed prefixes began. | Cloudflare incident timeline |
| 20:30 | A release to restore withdrawn prefixes with existing service bindings completed. | Cloudflare incident timeline |
| 21:08 | Global configuration update began to restore remaining prefixes. | Cloudflare incident timeline |
| 23:03 | Global configuration update completed; impact ended. | Cloudflare incident timeline |

## Trigger and contributing conditions

### Immediate trigger

Cloudflare was automating a manual workflow used to remove BYOIP prefixes. A recurring cleanup sub-task queried the Addressing API for prefixes pending deletion.

The sub-task used this request:

```http
GET /v1/prefixes?pending_delete
```

The API implementation checked the value using:

```go
if v := req.URL.Query().Get("pending_delete"); v != "" {
    // fetch prefixes pending deletion
}
```

Because the query parameter was present without a value, `Query().Get("pending_delete")` returned an empty string. The condition was therefore false. Instead of returning only pending-deletion prefixes, the API returned all BYOIP prefixes.

The cleanup task interpreted the returned prefixes as the objects it should remove. It began deleting all BYOIP prefixes and related dependent objects, including service bindings.

### Contributing conditions documented by Cloudflare

- The API represented a flag as a string, making the empty-value behaviour easy to misinterpret.
- Staging data and mock data were not sufficient to expose this case.
- Tests and code review focused on the customer-driven self-service API flow, not the scheduled task-runner independently mutating customer data.
- The operational workflow was close to production state and could trigger large-scale prefix withdrawals.
- Prefixes reached different states of impact: some were only withdrawn, while others also lost service bindings. The latter required more involved restoration.
- The safe, health-mediated configuration snapshot and rollback system described in Cloudflare's Code Orange: Fail Small initiative was not yet in production.

## Detection and response

The issue was detected through failures observed on one.one.one.one and investigated by Cloudflare engineers. The faulty recurring sub-task was identified and stopped at 18:46 UTC.

Recovery was not a single rollback. Some customers could re-advertise prefixes through the dashboard. Others required database recovery or a global configuration update to restore service bindings and propagate state back to edge machines. The final restoration update completed at 23:03 UTC.

## Corrective actions described by Cloudflare

| Action | Control category | Status in source |
|---|---|---|
| Standardize API schemas so flags are represented and validated consistently. | Prevention / validation | Planned improvement |
| Separate operational state from configured state. | Architecture / recovery | Planned improvement |
| Snapshot configuration and deploy snapshots through health-mediated rollouts. | Safe deployment / rollback | Part of ongoing Code Orange work |
| Detect unusually fast or broad prefix withdrawals and stop snapshot deployment. | Detection / circuit breaker | Planned improvement |
| Monitor customer service health and use those signals to stop risky changes. | Detection / blast-radius control | Ongoing work described in report |

Do not describe planned work as completed unless a later primary source confirms completion.

## Transferable engineering lessons

These are analysis conclusions derived from the source, not quotations from Cloudflare.

1. **Make dangerous intent explicit.** An absent or empty query value should not silently widen a destructive operation from a filtered set to every object.
2. **Test the autonomous actor, not only the customer journey.** A scheduled task that mutates customer state is a separate execution path and deserves independent tests, permissions and safeguards.
3. **Treat automation as a production actor.** A recurring cleanup job needs bounded scope, dry-run visibility, auditability, rate limits and a kill switch.
4. **Bound the blast radius.** Health-mediated progressive rollout and automatic stop conditions should apply to configuration changes that can affect routing.
5. **Design recovery for partial state.** Withdrawal-only and deletion-of-dependent-bindings are different failure states and require distinct restoration procedures.
6. **Separate desired state from operational state.** This makes rollback and reconciliation safer than trying to reconstruct production from a mutated source of truth.

## Caveats and fact boundaries

- This was **not a complete Cloudflare global outage**. The report describes a subset of BYOIP customers and related service impacts.
- Approximately 1,100 prefixes were withdrawn; do not describe all 1,100 as permanently deleted.
- The 6-hour-7-minute duration is the reported overall incident window. The prefix-withdrawal period described in the impact section was shorter.
- DNS resolution via the 1.1.1.1 public resolver was not affected; the one.one.one.one website saw HTTP 403 errors.
- Cloudflare's report distinguishes immediate mitigation from longer-term Code Orange work. Preserve those status distinctions.
- Do not infer customer counts, financial loss, exact traffic volumes, or internal team blame. The primary report does not provide them.

## Later Cloudflare resilience update

On 1 May 2026, Cloudflare published that its broader **Code Orange: Fail Small** initiative was complete. The company described health-mediated progressive rollout for many internal configuration changes, real-time health monitoring and automated rollback through Snapstone, revised break-glass pathways, and an internal Engineering Codex. This is relevant follow-up context, but it does not independently prove that every corrective action listed in the February BYOIP incident report was completed in exactly the proposed form. Source: [Code Orange: Fail Small is complete](https://blog.cloudflare.com/code-orange-fail-small-complete/).

## LinkedIn editorial angles

**Recommended format:** Breakdown (Authority), from the 10-format reference library.

**Core narrative:** A cleanup job intended to delete only pending IP prefixes queried an API with an empty filter value. The API interpreted that as a request for all prefixes. A routine automation task then withdrew customer routes.

**Potential hook:** "A cleanup job was supposed to delete only pending IP prefixes. One empty query value made it fetch every prefix instead."

**Technical visual:** A four-step request/response flow:
1. Cleanup task sends `?pending_delete`.
2. API reads an empty string.
3. The pending-deletion filter branch is skipped; all prefixes are returned.
4. The cleanup task treats the returned set as deletion candidates.

**Lesson:** Automation does not make a dangerous operation safe. Explicit intent, narrow permissions, staged rollout, health checks and bounded blast radius still matter.

**Primary source for publication:** https://blog.cloudflare.com/cloudflare-outage-february-20-2026/
