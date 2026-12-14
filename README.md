# MiloPrep Exam Reference MCP Server

[![MiloPrep MCP connector](https://glama.ai/mcp/connectors/com.miloprep.www/miloprep/badges/score.svg)](https://glama.ai/mcp/connectors/com.miloprep.www/miloprep)

Public, zero-authentication, read-only remote **Model Context Protocol (MCP)** server hosted by [MiloPrep](https://www.miloprep.com) over **Streamable HTTP** (`JSON-RPC 2.0`).

Query verified exam blueprints, 552 public FAQs, sample practice multiple-choice questions with full rationales, and side-by-side program comparisons across **8 professional exams**: **CFA, FRM, CMA, CIA, CAIA, EA, CFP, and CPA**.

- **Remote Endpoint:** `https://www.miloprep.com/mcp`
- **Transport:** Streamable HTTP (`POST` JSON-RPC 2.0, `GET` discovery card)
- **Authentication:** None (public, read-only)
- **Official MCP Registry ID:** `com.miloprep.www/miloprep` ([View in Official Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=miloprep))
- **Glama Connector:** [glama.ai/mcp/connectors/com.miloprep.www/miloprep](https://glama.ai/mcp/connectors/com.miloprep.www/miloprep)
- **MCP.so Listing:** [mcp.so/servers/miloprep-exam-reference](https://mcp.so/servers/miloprep-exam-reference)

---

## Quick Setup

### Claude Code

```bash
claude mcp add miloprep-exam-reference --transport http https://www.miloprep.com/mcp
```

### Cursor / VS Code / Generic MCP JSON

```json
{
  "mcpServers": {
    "miloprep": {
      "type": "http",
      "url": "https://www.miloprep.com/mcp"
    }
  }
}
```

---

## Available Tools

| Tool | Description |
| :--- | :--- |
| **`get_exam_blueprint`** | Official exam structure, parts, question formats, item counts, sitting durations, topic weights, awarding-body sources, and library counts for any of the 8 exams. |
| **`lookup_exam_faq`** | Search 552 verified public FAQs, country guides, and study pathways across all 8 exams with canonical source URLs. |
| **`get_sample_practice_question`** | Fetch an original public sample MCQ complete with answer choices, choice-level rationales, correct answer, and full explanation. |
| **`compare_exam_programs`** | Compare two professional accounting, finance, or tax exams side by side (awarding bodies, parts, sitting time, question formats, and study hubs). |

## Available Resources

- `miloprep://exams` — Machine-readable catalog of all 8 supported exams and canonical hub links.
- `miloprep://faqs/summary` — Index summary of the 552 public FAQs (also served at [`https://www.miloprep.com/api/faqs`](https://www.miloprep.com/api/faqs)).

---

## Supported Exams & Free Study Guides

- **Finance:** [CFA](https://www.miloprep.com/cfa) · [FRM](https://www.miloprep.com/frm) · [CAIA](https://www.miloprep.com/caia) · [CFP](https://www.miloprep.com/cfp)
- **Accounting & Audit:** [CPA](https://www.miloprep.com/cpa) · [CMA](https://www.miloprep.com/cma) · [CIA](https://www.miloprep.com/cia)
- **Tax:** [EA (Enrolled Agent)](https://www.miloprep.com/ea)
- **Machine-Readable Docs:** [llms.txt](https://www.miloprep.com/llms.txt) · [llms-full.txt](https://www.miloprep.com/llms-full.txt) · [About MiloPrep](https://www.miloprep.com/about#official-channels)

---

*Disclaimer: MiloPrep is an independent study resource and is not affiliated with, endorsed by, or sponsored by CFA Institute, GARP, IMA, IIA, CAIA Association, IRS, CFP Board, or AICPA. Licensed under MIT.*
