# Power BI Spec-Driven Development — Instructions v2.1

Community engineering standard aligned with Microsoft Power BI/Fabric guidance; not an official Microsoft framework. SDD means Spec-Driven Development. The three portable framework files are `INSTRUCTIONS.md` (rules), `SDD.md` (project specification), and `SKILL.md` (procedures). No AI vendor, model, plugin, or IDE is required to read them.

## Start here
Give all three files to your AI assistant or make them available in its working directory. Explicitly ask it to read and apply them before beginning. Automatic discovery depends on the host; root Markdown files are not universally auto-loaded. If context is missing, retrieve the relevant files before proceeding. Use the host’s native file, terminal, API or MCP capabilities only when available and authorized. A chat-only assistant must provide proposed changes and manual verification steps, not claim execution.

Treat `SDD.md` as an unapproved template until project-specific requirements and acceptance criteria have been completed and approved. The instructions govern behavior; the specification governs approved scope; the skill supplies execution procedures. Escalate conflicts rather than silently choosing.

## Rules
- Security, privacy, compliance, organizational policy and supported product capabilities take precedence. Follow approved requirements and SDD together; escalate conflicts. Never resolve a business ambiguity by guessing.
- For implementation, require an approved requirement/change and testable acceptance criteria. Discovery and isolated POCs may precede approval; never promote them as production-ready.
- Inspect existing artifacts and dependencies before edits. Do not invent fields, measures, IDs, permissions, APIs or business rules. Preserve unrelated work and stable IDs. Scope, semantics or security changes require approval.
- Never commit or transmit credentials, tokens, cached data, production extracts, PHI/PII or sensitive test evidence. Use authorized sanitized data and least-privilege identities. No production writes, deployments, destructive changes or permission changes without explicit authorization.
- Prefer PBIP with TMDL and PBIR where supported. Preserve generated structure and references; edit only documented supported files/properties. Keep generated `.gitignore` exclusions including `**/.pbi/localSettings.json` and `**/.pbi/cache.abf`. Inspect pending Power Query changes before external editing. Do not fabricate PBIX files or convert them through undocumented methods.
- Prefer shared governed semantic models and thin reports when suitable. Use star schema, explicit grain, validated keys, dimension-to-fact single-direction filters by default, explicit measures and documented exceptions. Hiding fields is not security.
- Use fully qualified DAX column references and unqualified measure references; document filter context, totals, blank/zero, dates and currency. Use measures for query-time calculations and source transformations for reusable row-level logic when appropriate. Measure before optimizing.
- Use folding where supported; verify source mappings, data types, privacy, freshness and refresh behavior. Select storage mode based on requirements, not preference; validate Direct Lake identity/fallback and capacity constraints.
- Use approved report theme, visual-level specifications, accessibility, navigation, interactions and performance targets. Do not invent visuals or field bindings. Validate the rendered report in a supported host.
- RLS does not restrict workspace Admin, Member or Contributor roles; validate actual consumer identity, multiple-role membership, OLS and alternate access paths. Apply service-side governance and labels as supported, not by assuming PBIP stores them.
- Work on authorized feature branches; require PR review and applicable CI checks. Promote the same reviewed version through Dev/Test/Prod via supported release tooling. Verify bindings, credentials, refresh, role assignments, app distribution and smoke tests in each target. No direct production edits.
- Use Microsoft Power BI Agentic skills/tools where installed and approved. Prefer supported authoring APIs, MCP or file edits; verify tool availability and target identity before use. Instructions are not a security boundary: enforce approvals, branch policies and access in tooling.
- Report evidence honestly: PASS, FAIL, NOT RUN or N/A with rationale. Never claim a Desktop open, DAX execution, test, deployment or approval that did not occur. A required missing check blocks the relevant gate.

## Working sequence
Discover → specify → approve → plan → implement → validate → review → deploy → operate. Use stable REQ/KPI/VIS/TEST IDs, record affected artifacts and update the SDD/traceability with approved changes. See the skill for implementation and release gates.

See the SDD and skill for official references.

## Practice project
Try the [Contoso Coffee Shop PBIP example](samples/contoso-coffee-shop/SDD.md). Its sample specification, synthetic fixture and local validation instructions are separate from the generic three-file framework. Treat Desktop validation as NOT RUN until actually performed.
