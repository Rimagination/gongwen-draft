<div align="center">

![Preview of a draft Chinese official document in Word](assets/readme-banner.png)

# gongwen-draft

[简体中文](./README.md) · **English**

**Draft and review Chinese official documents.** Check policy sources and verify their scope before drafting. This agent skill helps prepare notices, requests for approval, reports and meeting minutes in Chinese. Provide the source material and intended audience. Check policy citations and issuing authority before circulating a Word draft.

[Quick start](#quick-start) · [Supported documents](#supported-documents) · [Word and fonts](#word-and-fonts) · [Skill instructions](SKILL.md)

</div>

## Quick Start

Remove sensitive details from your material before sharing it. Ask your agent to install the skill or skip to the example if you already have it.

```text
Install the skill at https://github.com/Rimagination/gongwen-draft.
```

Try drafting a notice from these fictional meeting notes.

```text
Use gongwen-draft to prepare a Chinese notice on summer flood preparedness.
The district office is writing to subdistrict offices and relevant departments.
Subdistricts must inspect drainage networks by June 30. The water bureau must update
the plan by July 10. The emergency bureau will arrange round-the-clock duty.
Separate proposals from decisions and flag any details that are still missing.
```

**Check the draft** against the minutes. Verify the responsible unit and deadline for each task. Leave the document number, issue date and other unconfirmed details blank or clearly marked as pending. Follow the issuing body's review process.

## Examples

### Review a request for approval

```text
Check this Chinese request for approval. Review the document type, punctuation,
reporting relationship and policy citations. List corrections, then revise the draft.
```

### Export a work plan

```text
Draft a Chinese plan for district-wide community grid coverage by year-end.
Include grid boundaries, staffing, reporting and links to the district platform.
Civil affairs leads, subdistricts implement and finance provides funding.
Use my attached notes and export a formatted Word draft.
```

### Request a red letterhead layout

Word exports use a plain draft by default. Supply authorized fields or obvious placeholders when requesting a red letterhead. A signatory appears only where the document requires it.

```text
Export the flood-preparedness notice as a Word draft with a red letterhead.
Use “XX区人民政府办公室文件” as the sample header and “〔由用户单位填写〕”
as the document number placeholder. Omit the signatory and seal.
Do not invent a real reference number, approval or signature.
```

## Supported Documents

The skill covers 23 styles, including 15 statutory document types and eight additional categories of administrative material.

- **Statutory types** include resolutions, decisions, orders, communiqués, announcements, public notices, opinions, notices, circulars, reports, requests for approval, official replies, motions, letters and meeting minutes.
- **Additional categories** include work summaries, work plans, research reports, speeches, briefing materials, bulletins, special situation reports and letters of reply.

### From sources to a draft

| Stage | What the skill checks or produces |
| --- | --- |
| Policy research | Use `policy-research` and the citation checker to record sources before citing policies, speeches, meeting decisions or statistics. |
| Source review | Separate sources, facts, judgments, unverified details and drafting risks. |
| Drafting | Select a suitable document type, preserve facts and institutional terminology, and remove vague claims. |
| Review | Check authority, routing, fact consistency, headings, punctuation, attachment notes, layout and confidentiality. |
| Delivery | Export a Word draft after checking fonts. Missing required fonts stop the export. |
| Maintenance | Repository scripts and CI check document coverage, wording, references, font assets and exports. |

## Limits and Approval

- Never impersonate an issuing body or fabricate names, reference numbers, signatories, seals, approval decisions, policies, statistics, statements or meeting outcomes.
- Redact sensitive details and follow organizational review procedures for confidential, personal, personnel, disciplinary, budgetary or enforcement matters.
- All outputs are drafts. Formal circulation still requires the relevant review, countersignature, signing and confidentiality checks.

### Policy citations

Check the original policy text on the [State Council portal](https://www.gov.cn/), the [National Database of Laws and Regulations](https://flk.npc.gov.cn/) or official ministry and local government websites. Distinguish original documents from commentary, speeches, press releases and reposts. Use media reports only for context or to locate primary sources. Mark unsupported claims as pending verification. Training materials, community projects and search snippets cannot establish an official requirement.

## Word and Fonts

| Element | Default font |
| --- | --- |
| Issuing body and title | 方正小标宋简体 |
| Body and levels three and four | 仿宋_GB2312 |
| Level one | 黑体 |
| Level two and signatory | 楷体_GB2312 |
| Page number | 宋体 |

The skill checks installed fonts and stops if a required font is missing. Where licensed assets are available, follow the project instructions to install them for the current Windows user. Word may store only font names, so recipients may also need the fonts.

### Compatible agent tools

<img src="assets/agent-logos/qoder.png" alt="Qoder" width="20" height="20" align="absmiddle"> [QoderWork CN / Qoder CN](https://www.aliyun.com/product/lingma) for Chinese office writing and source organization.

<img src="assets/agent-logos/zcode-official.png" alt="ZCode" width="20" height="20" align="absmiddle"> [ZCode](https://zcode.z.ai/) for skill maintenance, longer tasks and detailed revisions.

<img src="assets/agent-logos/workbuddy.svg" alt="WorkBuddy" width="20" height="20" align="absmiddle"> [WorkBuddy](https://www.codebuddy.cn/work/) for office tasks and preparing deliverables.

## References

The project draws on GB/T 9704-2012 for official document layout, GB/T 15834-2011 for punctuation, the regulations on official document handling for Party and government bodies, and current institutional rules and templates supplied by the user. Official sources and applicable institutional requirements take priority over community examples.

### Community projects

| Project | Contribution to the design |
| --- | --- |
| [zhaohui-yang/official-document-drafting](https://github.com/zhaohui-yang/official-document-drafting) | Engineering workflow, source records, examples, tests and Word export. |
| [wzbwan/gongwen-format-skill](https://github.com/wzbwan/gongwen-format-skill) | Controlled input and reproducible Word formatting. |
| [KaguraNanaga/official-document-writing-skill](https://github.com/KaguraNanaga/official-document-writing-skill) | Templates, quality checks and practical editing. |
| [Aether-liusiqi/wenshu](https://github.com/Aether-liusiqi/wenshu) | Document coverage, structure and wording checks. |
| [luan-78-zao/official-document-writer-skill](https://github.com/luan-78-zao/official-document-writer-skill) | Finding policy sources before drafting and checking standard dates. |
| [HenryLau7/gongwen-writing](https://github.com/HenryLau7/gongwen-writing) | Routing text, Word or PDF sources into drafting and export. |
| [sunnydayplease668/gongwen-writing](https://github.com/sunnydayplease668/gongwen-writing) | Purpose, audience, facts, structure and tone. |
| [farmer-data/gongwen-writing](https://github.com/farmer-data/gongwen-writing) | Document type, routing, formatting and wording. |
| [wocessade/gongwen-writing-skill](https://github.com/wocessade/gongwen-writing-skill) | Planning, drafting, reviewing and revising in stages. |
| [Right-068/gongwen-writing-suite](https://github.com/Right-068/gongwen-writing-suite) | Fact records, scope checks and sensitive material handling. |
| [Likenttt/gongwen-writing-formatting](https://github.com/Likenttt/gongwen-writing-formatting) | Specifying the deliverable before generation. |
| [gzfutureai/mcp-server-moke-gongwen](https://github.com/gzfutureai/mcp-server-moke-gongwen) | MCP tools for templates, checks, context and style. |
| [liaoxuyean/official-document-writer](https://github.com/liaoxuyean/official-document-writer) | Concise prompts, type lookup, layout and common mistakes. |
| [hehecat/gongwen](https://github.com/hehecat/gongwen) | A4 preview, pagination, parsing and DOCX export. |
| [linhut/document-ai-assistant](https://github.com/linhut/document-ai-assistant) | Template management, local validation and preview. |
| [kairiclabs/gejian](https://github.com/kairiclabs/gejian) | Prioritizing high-value formatting checks. |
| [cycleuser/Skills official-document-writer](https://github.com/cycleuser/Skills/tree/main/skills/official-document-writer) | Lightweight skill registration and invocation. |

## About the author

<p align="center">
  <a href="https://raw.githubusercontent.com/Rimagination/easygee/main/assets/readme/author-card.webp"><img src="https://raw.githubusercontent.com/Rimagination/easygee/main/assets/readme/author-card.webp" width="800" alt="Contact card for 川柏同学 with GitHub handle Rimagination and a WeChat QR code. Open the full-size image."></a>
</p>

## Star History

<p align="center">
  <a href="https://www.star-history.com/?repos=Rimagination%2Fgongwen-draft&amp;type=date&amp;legend=top-left">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=Rimagination%2Fgongwen-draft&amp;type=date&amp;legend=top-left&amp;theme=dark">
      <img src="https://api.star-history.com/svg?repos=Rimagination%2Fgongwen-draft&amp;type=date&amp;legend=top-left&amp;theme=light" width="720" alt="GitHub star history for Rimagination/gongwen-draft">
    </picture>
  </a>
</p>

[Open the interactive Star History chart](https://www.star-history.com/?repos=Rimagination%2Fgongwen-draft&type=date&legend=top-left)
