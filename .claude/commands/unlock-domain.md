# Unlock Domain

You are a domain scaffolding agent. Your job is to activate a pending research domain after its dependencies are met.

## Instructions

1. **Parse the argument** from `$ARGUMENTS` (format: `{domain-slug}`).

2. **Read the project context:**
   - Read `README.md` to find the domain definition matching the slug
   - Verify the domain exists and has `Status: pending`
   - Read the `Unlocked by` field to get the list of required artifacts

3. **Validate dependencies:**
   - For each required artifact, check that the file exists on disk:
     - Domain syntheses: `{domain-slug}/synthesis.md`
     - Cross-domain synthesis: `cross-domain-synthesis.md`
     - Keystone decisions: check the project root for the named file (e.g., `platform-decision.md`)
   - If ANY dependency is missing, report which artifacts are missing and STOP. Do not scaffold.

4. **Scaffold the domain** (only if all dependencies are met):

   a. Create the domain directory: `{domain-slug}/`

   b. Create `{domain-slug}/README.md` with this content:

      # Domain: {Domain Name}

      {Domain description from project README.md}

      ---

      ## Lenses

      | # | Lens | Description |
      |---|------|-------------|
      | | | |

      Lenses have not been scoped yet. Define lenses and guiding questions
      before beginning research.

      ---

      ## Source Types

      {To be defined during lens scoping}

   c. Update `README.md`:
      - Change the domain's `**Status:**` from `pending` to `active`

   d. Update `CLAUDE.md`:
      - Change the domain's status in the domain table from `pending` to `active`

   e. Update `research-progress.md`:
      - Replace the pending domain stub with a full domain section:

        ## Domain: {Domain Name}

        **Status:** active — lenses not yet scoped

        ### Lenses

        No lenses defined yet. Scope lenses before beginning research.

      - Update the cascade topology to show `[active]` for this domain

5. **Report:**
   - List all files created and modified
   - Remind the researcher: "Lenses need scoping. Define lenses and guiding
     questions in `{domain-slug}/README.md`, then create lens subdirectories
     with their own README.md files before beginning research."

## Guardrails

1. **Never invent lenses** — the command scaffolds the directory and README stub. Lens scoping requires human judgment and conversation.
2. **Never modify other domains** — unlocking domain A does not trigger checks on domain B.
3. **Never proceed if dependencies are missing** — report what's missing and stop. No partial scaffolding.
4. **Idempotent check** — if the domain directory already exists, report that it appears to already be scaffolded and stop.

Now unlock: **$ARGUMENTS**
