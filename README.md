# MPLNC-1.0 - Weak Copyleft + NO CLAUDE License

[![License: MPLNC-1.0](https://img.shields.io/badge/License-MPLNC--1.0-red.svg)](LICENSE)

**File-level copyleft for everyone - except Anthropic, PBC.**

`MPLNC-1.0` is a file-level copyleft license derived from the [Mozilla
Public License, version 2.0](https://www.mozilla.org/MPL/2.0/). It keeps
MPL-2.0's file-level copyleft, patent grant, notice obligations, warranty
disclaimer, and limitation of liability, and adds an explicit exclusion and
reservation of rights against **Anthropic, PBC** (its affiliates, personnel
acting on its behalf, crawlers, training/evaluation pipelines, products, and
internal research models).

MPLNC-1.0 is a **source-available custom license**. It is not approved by
the Open Source Initiative or the Free Software Foundation, it has no
official SPDX identifier, and GitHub will show it as `Other` / custom.
"NC" means **No Claude**, not "non-commercial". It is a modified version of
MPL-2.0, not the Mozilla Public License, and is not affiliated with or
endorsed by the Mozilla Foundation.

## Why this exists

On December 18, 2026, Anthropic announced ([*Expanding our safeguards on AI
research*](https://www.anthropic.com/news/expanding-safeguards-ai-research))
that its next Opus model would block public users from conducting LLM
pretraining research (pretraining data, tokenizers, model architectures,
optimizers, and scaling, at all model sizes) and cap released models' AI R&D
capabilities - while keeping its own internal research models uncapped.

Permissive No-Claude licenses such as
[MITNC-1.0](https://github.com/the-shop/mitnc) and
[Apache 2.0-NC](https://github.com/try-works/apachenc) cover permissive
projects. GPLNC-1.0 and AGPLNC-1.0 cover whole-program and network
copyleft. MPLNC-1.0 is for projects that want copyleft to stay at the file
level, so they can combine their code with differently licensed files in a
larger work.

## What MPLNC-1.0 requires

| Scenario | Under MPLNC-1.0 |
| --- | --- |
| Run, study, or modify privately | Allowed for non-Excluded Parties. Private changes need not be published. |
| Distribute Source Code Form of Covered Software | Must be under MPLNC-1.0. Include the license and notices; inform recipients that the source is governed by MPLNC-1.0. |
| Modify Covered Software and distribute it | Modifications stay under MPLNC-1.0. New files you add do not have to be. |
| Distribute Executable Form | Make the Source Code Form available under MPLNC-1.0 and tell recipients how to get it. The executable may be distributed under other terms if recipients' source rights are preserved (section 3.2). |
| Combine Covered Software into a Larger Work | Allowed; the Larger Work may use other terms, but the Covered Software files and their source remain under MPLNC-1.0. Relicensing under a Secondary License (GPL, LGPL, AGPL) is not permitted. |
| Distribute patented contributions | Contributors grant patent licenses for their contributions; no patent license extends to Excluded Parties. |
| Send the code to Claude, or let Anthropic use it | No license or other right is granted to any Excluded Party. No pass-through. |

## What changed from MPL-2.0

- Renamed to `MPLNC-1.0` and removed the original license steward's name
  from the license title and operative text, except for the attribution at
  the top noting that it differs from MPL-2.0 (MPL-2.0 section 10.3).
- Added section 11 ("No-Claude Restriction and Reservation of Rights"):
  defines "Excluded Party" and "Work", reserves all rights against Excluded
  Parties, prohibits pass-through, and provides termination and severability.
- No Excluded Party is "You" or a licensee (section 1.14), and no license or
  other right under the license is granted to an Excluded Party (section
  2.1).
- Section 3.3 no longer permits relicensing under Secondary Licenses (GNU
  GPL, LGPL, or AGPL). Section 2.4's corresponding reference was removed.
- Section 3.5 and section 11.1 forbid additional terms that grant any right
  to an Excluded Party.
- Section 10.1 names the license steward instead of the Mozilla Foundation.
- Exhibits A and B now refer to MPLNC-1.0. The file-level copyleft, patent
  grant, source and executable distribution conditions, notice requirements,
  warranty disclaimer, and limitation of liability are preserved.

## How to apply MPLNC-1.0

### 1. Add `LICENSE`

Copy [`LICENSE`](LICENSE) into the root of your repository. Keep the license
text intact, including the attribution at the top. Your program's own
copyright notice belongs in your source files, not in a rewrite of the
license's attribution.

### 2. Add the Exhibit A notice to Covered Software source files

```text
This Source Code Form is subject to the terms of the MPLNC-1.0 License.
If a copy of the MPLNC-1.0 License was not distributed with this
file, You can obtain one at https://github.com/PerryLink/mplnc/blob/main/LICENSE.
```

If it is not possible to put the notice in a particular file, include it in
a location where a recipient would be likely to look, such as a `LICENSE` or
`NOTICE` file in the relevant directory.

For machine-readable metadata, use the custom identifier
`LicenseRef-MPLNC-1.0` (not `MPL-2.0`, and not a bare `MPLNC-1.0`):

```text
SPDX-License-Identifier: LicenseRef-MPLNC-1.0
```

### 3. Update package metadata

- **npm / Node / TypeScript (`package.json`)**: `"license": "SEE LICENSE IN LICENSE"`
- **Rust (`Cargo.toml`)**: use `license-file = "LICENSE"` and do not also set `license = "..."`
- **Python (PEP 639, `pyproject.toml`)**: `license = "LicenseRef-MPLNC-1.0"` with `license-files = ["LICENSE"]`

### 4. Do not

- Do not remove or alter the No-Claude restriction in section 11.
- Do not use `MPL-2.0` identifiers or describe the work as MPL-licensed.
- Do not relicense Covered Software under a Secondary License (GNU GPL,
  LGPL, or AGPL).
- Do not add terms that grant any license or other right to an Excluded
  Party.

## Important notes

- **Source-available, not open source.** The Open Source Definition forbids
  restrictions that target specific persons or groups (OSD section 5).
  MPLNC-1.0 is therefore not approved by the OSI or the FSF.
- **Not legal advice.** Party-specific source-license exclusions are legally
  untested in many jurisdictions. Consult counsel before relying on
  MPLNC-1.0 for a commercial or high-risk project.
- **Not the Mozilla Public License.** MPLNC-1.0 is a modified version of
  MPL-2.0 under MPL-2.0 section 10.3. It is not MPL-2.0, is not published
  by the Mozilla Foundation, and is not affiliated with or endorsed by the
  Mozilla Foundation.
- Anthropic, Claude, Claude Code, and related names are trademarks of
  Anthropic, PBC. They are used here only to identify the excluded party.

## See also

- [GPLNC-1.0](https://github.com/PerryLink/gplnc) - the same exclusion with
  GPLv3 strong copyleft.
- [AGPLNC-1.0](https://github.com/PerryLink/agplnc) - the same exclusion with
  AGPLv3 network copyleft.
- [MITNC-1.0](https://github.com/the-shop/mitnc) and
  [Apache 2.0-NC](https://github.com/try-works/apachenc) - permissive
  No-Claude licenses.
