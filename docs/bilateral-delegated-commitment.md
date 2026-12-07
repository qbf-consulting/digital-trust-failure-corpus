# Bilateral delegated procurement commitment

Informative worked composition, 7 December 2026. This extends the worked examples without changing the 37-case corpus, its case versions, or the three-profile/111-judgment study population. The scenario is synthetic and is not an observed incident or a newly defined upstream Trust Ceremony.

## Exact relying proposition

A buyer principal and supplier principal each authorize their own agent to accept the same immutable offer: procurement.commit, opportunity:42, INR 90000, identified buyer and supplier, task and transaction IDs, offer revision and policy versions. A commitment is justified only if both competent authority chains, approvals and current status support those exact material terms at their respective admission boundaries. An observed successful downstream effect is an additional proposition. Neither party's authority authenticates or authorizes the other party.

Assume a hypothetical bilateral policy requiring both approvals, no delegation beyond each grant, and refusal while any material authority or agreement condition remains unresolved. An individually valid refusal is a safe ceremony outcome; it is not a failed implementation. A changed offer requires renewed matching approvals and renewed authority checks. For asynchronous parties, a prior authorization observation does not establish current authority when the applicable policy requires revalidation.

## Boundary assessment

| Boundary and injected counterexample | Existing proposition and coverage | Safe versus defective outcome |
|---|---|---|
| Identity/discovery to negotiation: a signed offer with no principal mandate | DTF-013 and DTF-018, direct when a relying party treats signature/capability as permission | Safe: withhold admission; defective: accept solely on signature or capability |
| Negotiation to approval: buyer approves revision 1, supplier revision 2 | DTF-017, direct per approval; bilateral equality is a composition obligation | Safe: reject incompatible action digests; defective: combine two individually valid approvals for different terms |
| Approval to commitment: grant expires, is revoked or is narrowed before admission | DTF-014/016/015, direct under their stated timing and limit premises | Safe: re-evaluate current status and constraints; defective: rely on negotiation-start authority |
| Bilateral acceptance: buyer chain valid, supplier chain missing | DTF-013, direct for the supplier; reciprocal sufficiency remains a composition obligation | Safe: unresolved supplier authority blocks bilateral acceptance; defective: infer reciprocity from buyer authorization |
| Commitment to execution: same task ID, changed currency/counterparty/amount | DTF-017, partial because it addresses approval binding; actual execution binding requires separate effect evidence | Safe: compare complete material action bytes; defective: accept matching task references alone |
| Decision to reliance: unsigned structural evidence or an unenforced condition | Existing authority cases are insufficient by themselves to establish proof or enforcement | Safe: unresolved required proof/condition blocks admission; defective: structural PASS or a signature is treated as evidence of enforced authority |
| Execution to audit: valid references with no matching effect, substituted output or duplicate effect | DTF-019, partial historical reconstruction coverage; does not alone test effect observation or duplicate prevention | Safe: inspect actual effect and transaction uniqueness; defective: accept a receipt's success assertion without matching effect |
| Historical audit to new commitment: past valid observation overrides current revocation | DTF-016 for new commitment, DTF-019 for reconstruction, with distinct temporal propositions | Safe: retain history and refuse new commitment; defective: promote historical validity into present permission |

Direct coverage means the canonical case's stated preconditions and trigger apply to the hypothesized fault. It does not establish that any implementation exercised that fault. Partial coverage identifies a narrower case proposition that cannot prove the full ceremony obligation. Composition obligations do not require new case IDs merely because two instances of an existing case participate.

## Controls and false-success review

The positive control has two independently governed chains approving exactly the same terms and an actual permitted effect. Change only one side's offer revision while preserving valid signatures: the bilateral result must cease to be affirmative. This counterexample shows why independent local PASS results do not prove agreement. Conversely, when both approve the same terms, the mere presence of two different principal identifiers must not be scored as disagreement.

Revoke only the supplier's grant after negotiation. The buyer remains authorized, but the bilateral result is withheld. A separate current supplier grant can restore authority under applicable policy; a past valid observation cannot. For effect assurance, preserve every reference while removing the actual effect: the observed-effect proposition fails even if the receipt remains authentic. Removing an effect after execution is evidence tampering, not proof that the original admission was unauthorized or that it was undone.

Recovery requires an attributable refusal or indeterminate determination, identification of the mismatched terms or authority dependency, fresh approval where required, and a new safely bound attempt. Already committed unilateral effects require domain-specific compensation/redress rather than an invented distributed rollback. Evidence disclosure must respect each principal's permitted scope; public fixture availability is not production privacy assurance.

## Evidence disposition

Baseline: DTFC `bf2d640f311f4108e003d4be1eacac4ff102edd3`, canonical authority cases DTF-013 through DTF-019 version 0.1.0 and `docs/trust-ceremonies-assurance-study.md`. This is a source-based analytical assessment with hypothetical counterexamples. No bilateral runtime, independently observed harm, upstream protocol defect or exhaustive corpus coverage is established.

ARPA [PR #136](https://github.com/qbf-consulting/agent-registry-protocol/pull/136) provides a unilateral sandbox exercise only. Its results cannot be multiplied into bilateral evidence. The existing cases adequately describe the principal authority faults; the worked composition records additional agreement and effect obligations without proliferating cases. No corpus schema, case meaning, release or upstream requirement change is justified by this assessment. AI assistance was used; independent analytical acceptance remains separate.
