# Graph Report - NPF-visual-studio-claude  (2026-12-01)

## Corpus Check
- 50 files · ~169,306 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 38 file(s) not represented in the graph (top: .csv 38)
- WARNING: 38 of 89 files seen (43%) have no supported extractor and are missing from this graph entirely. It may look complete while representing only part of the codebase.

## Summary
- 719 nodes · 1490 edges · 47 communities (23 shown, 24 thin omitted)
- Extraction: 97% EXTRACTED · 3% INFERRED · 0% AMBIGUOUS · INFERRED: 41 edges (avg confidence: 0.87)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- NPF Visual Lab
- CLAUDE.md
- .claude/CLAUDE.md
- validate_data.py
- design_system.py
- generate_design_system
- search_stack
- BM25
- preview.py
- TestThresholdGate
- UI/UX Pro Max - Design Intelligence
- core.py
- DesignSystemGenerator
- search
- mp4-muxer.js
- CatalogRefreshTest
- detect_domain
- Pre-Delivery Checklist (canonical — the only one)
- Quick Reference
- _get_bm25
- _style_is_dark_primary
- _TagCollector
- _normalize
- TestMetricMath
- _run_search
- TestFixtureValidation
- _select_palette_for_mode
- TestLightResultOutputCoherence
- _palette_is_dark
- TestStyleTaxonomy
- _filter_anti_patterns_for_mode
- test_design_system_mode.py
- TestFormErrorHandling
- RtlFilterTest
- test_skill_script_paths.py
- _row_identities
- CatalogSummaryLineEndingsTest
- TokenCliTest
- TestMapGuidance
- read_rows
- TestStackFlagWithDesignSystem
- RtlCliTest
- TestBm25CoreBehavior
- TestImeGuidance
- _normalize_rtl_level
- _style_search_destination
- _rtl_row_filter

## God Nodes (most connected - your core abstractions)
1. `search()` - 67 edges
2. `DesignSystemGenerator` - 46 edges
3. `search_stack()` - 36 edges
4. `generate_design_system()` - 33 edges
5. `format_preview_html()` - 26 edges
6. `BM25` - 18 edges
7. `detect_domain()` - 18 edges
8. `read_rows()` - 16 edges
9. `_contrast_ratio()` - 16 edges
10. `TestReasoningContract` - 15 edges

## Surprising Connections (you probably didn't know these)
- `TestLightResultOutputCoherence` --uses--> `DesignSystemGenerator`  [INFERRED]
  .claude/skills/ui-ux-pro-max/scripts/tests/test_design_system_mode.py → .claude/skills/ui-ux-pro-max/scripts/design_system.py
- `ArabicSynonymsAndRtlPreviewTest` --uses--> `DesignSystemGenerator`  [INFERRED]
  .claude/skills/ui-ux-pro-max/scripts/tests/test_rtl_support.py → .claude/skills/ui-ux-pro-max/scripts/design_system.py
- `TestBm25CoreBehavior` --uses--> `BM25`  [INFERRED]
  .claude/skills/ui-ux-pro-max/scripts/tests/test_core.py → .claude/skills/ui-ux-pro-max/scripts/core.py
- `TestReasoningMatch` --uses--> `DesignSystemGenerator`  [INFERRED]
  .claude/skills/ui-ux-pro-max/scripts/tests/test_core.py → .claude/skills/ui-ux-pro-max/scripts/design_system.py
- `TestReasoningContract` --uses--> `DesignSystemGenerator`  [INFERRED]
  .claude/skills/ui-ux-pro-max/scripts/tests/test_data_contracts.py → .claude/skills/ui-ux-pro-max/scripts/design_system.py

## Import Cycles
- None detected.

## Communities (47 total, 24 thin omitted)

### Community 0 - "NPF Visual Lab"
Cohesion: 0.29
Nodes (6): Cambio automatico e morphing, Clip per Reel, Short e YouTube, Come si apre, Foto, Live con rekordbox, NPF Visual Lab

### Community 3 - "validate_data.py"
Cohesion: 0.06
Nodes (44): read_rows(), TestAccessibilityGuidance, TestChartsTypographyAndIcons, TestCurrentReactGuidance, TestSemanticColors, TestGeneratedCatalogContract, _catalog_date(), _check_app_interface_contract() (+36 more)

### Community 4 - "design_system.py"
Cohesion: 0.06
Nodes (10): _write_persisted_file(), write_preview_html(), read_ambient_rows(), TestAmbientMotionPresets, split_values(), style_identities(), TestStyleIdentityContract, read_rows() (+2 more)

### Community 5 - "generate_design_system"
Cohesion: 0.05
Nodes (22): build_design_tokens(), _css_font_family(), _detect_page_type(), _flatten_tokens(), format_page_override_md(), format_tokens_css(), format_tokens_dtcg(), generate_design_system() (+14 more)

### Community 6 - "search_stack"
Cohesion: 0.08
Nodes (8): _exact_stack_identifier(), search_stack(), TestDiagnosticsContracts, _rows(), TestNativeDesktopStackFreshness, TestTextLayoutRetrieval, _rows(), TestWebStackFreshness

### Community 7 - "BM25"
Cohesion: 0.18
Nodes (3): BM25, _suggest_identities(), TestTokenizer

### Community 8 - "preview.py"
Cohesion: 0.08
Nodes (18): _button_outline_text_color(), _contrast_ratio(), format_master_md(), resolve_preview_locale(), _attr(), _css_color(), _css_font(), format_preview_html() (+10 more)

### Community 10 - "UI/UX Pro Max - Design Intelligence"
Cohesion: 0.11
Nodes (18): Before Delivering App UI, Example Workflow, If a search returns 0 results, Output Formats, Query Contract, Rule Categories by Priority, Running the search tool, Step 1: Analyze User Requirements (+10 more)

### Community 11 - "core.py"
Cohesion: 0.16
Nodes (9): _contains_phrase(), _passes_threshold(), _project_row(), _query_coverage(), _rewrite_query_for_domain(), _search_csv(), _search_csv_detailed(), _suggest_terms() (+1 more)

### Community 12 - "DesignSystemGenerator"
Cohesion: 0.05
Nodes (12): DesignSystemGenerator, _resolve_dial(), apply_decision_rules(), _object_without_duplicates(), parse_decision_rules(), _validate_action(), TestReasoningMatch, read_rows() (+4 more)

### Community 14 - "mp4-muxer.js"
Cohesion: 0.20
Nodes (14): addAudioChunk(), addAudioChunkRaw(), addVideoChunk(), addVideoChunkRaw(), measureBox(), measureBoxHeader(), patchBox(), seek() (+6 more)

### Community 17 - "Pre-Delivery Checklist (canonical — the only one)"
Cohesion: 0.15
Nodes (12): Accessibility, Common Rules for Professional UI + Pre-Delivery Checklist, Icons & Visual Elements, Interaction, Interaction (App), Layout, Layout & Spacing, Light/Dark Mode (+4 more)

### Community 18 - "Quick Reference"
Cohesion: 0.15
Nodes (12): 10. Charts & Data (LOW), 1. Accessibility (CRITICAL), 2. Touch & Interaction (CRITICAL), 3. Performance (HIGH), 4. Style Selection (HIGH), 5. Layout & Responsive (HIGH), 6. Typography & Color (MEDIUM), 7. Animation (MEDIUM) (+4 more)

### Community 19 - "_get_bm25"
Cohesion: 0.19
Nodes (7): _domain_keywords(), _file_signature(), _get_bm25(), _load_csv(), _load_csv_snapshot(), _load_product_keywords(), _load_rows_or_empty()

### Community 20 - "_style_is_dark_primary"
Cohesion: 0.21
Nodes (4): _query_wants_dark(), _resolve_color_mode(), _style_is_dark_primary(), TestModeResolution

### Community 21 - "_TagCollector"
Cohesion: 0.17
Nodes (3): _parse(), _TagCollector, TestPreviewStructure

### Community 22 - "_normalize"
Cohesion: 0.20
Nodes (5): _exact_match_diagnostic(), _legacy_successor_guidance(), _normalize(), _stack_query_requests_legacy(), _stack_row_filter()

### Community 24 - "_run_search"
Cohesion: 0.24
Nodes (3): _run_search(), TestPreviewCli, TestPreviewEscaping

### Community 26 - "_select_palette_for_mode"
Cohesion: 0.29
Nodes (3): _derive_dark_palette(), _select_palette_for_mode(), TestPaletteSelection

### Community 27 - "TestLightResultOutputCoherence"
Cohesion: 0.14
Nodes (8): ansi_ljust(), format_ascii_box(), add_wrapped(), wrap_text(), format_markdown(), _mode_support_labels(), section_header(), TestLightResultOutputCoherence

### Community 30 - "_palette_is_dark"
Cohesion: 0.24
Nodes (4): _palette_is_dark(), _relative_luminance(), TestLuminance, TestPreviewDarkMode

### Community 38 - "test_skill_script_paths.py"
Cohesion: 0.38
Nodes (3): resolve(), shipped_invocations(), SkillScriptPathsTest

### Community 39 - "_row_identities"
Cohesion: 0.33
Nodes (3): _exact_row_identity(), _row_identities(), _style_identity()

## Knowledge Gaps
- **24 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `search()` connect `search` to `validate_data.py`, `design_system.py`, `generate_design_system`, `search_stack`, `BM25`, `preview.py`, `core.py`, `DesignSystemGenerator`, `detect_domain`, `_get_bm25`, `_normalize`, `TestStyleTaxonomy`, `TestFormErrorHandling`, `RtlFilterTest`, `_row_identities`, `TestMapGuidance`, `read_rows`, `TestImeGuidance`, `_normalize_rtl_level`, `_style_search_destination`, `_rtl_row_filter`?**
  _High betweenness centrality (0.122) - this node is a cross-community bridge._
- **Are the 6 inferred relationships involving `DesignSystemGenerator` (e.g. with `TestReasoningMatch` and `TestReasoningContract`) actually correct?**
  _`DesignSystemGenerator` has 6 INFERRED edges - model-reasoned connections that need verification._
- **Should `validate_data.py` be split into smaller, more focused modules?**
  _Cohesion score 0.06338028169014084 - nodes in this community are weakly interconnected._
- **Why does `DesignSystemGenerator` connect `DesignSystemGenerator` to `test_design_system_mode.py`, `design_system.py`, `generate_design_system`, `preview.py`, `TestLightResultOutputCoherence`?**
  _High betweenness centrality (0.085) - this node is a cross-community bridge._
- **Should `design_system.py` be split into smaller, more focused modules?**
  _Cohesion score 0.060528559249786874 - nodes in this community are weakly interconnected._
- **Why does `generate_design_system()` connect `generate_design_system` to `design_system.py`, `preview.py`, `DesignSystemGenerator`, `_TagCollector`, `_run_search`, `TestLightResultOutputCoherence`, `_palette_is_dark`?**
  _High betweenness centrality (0.049) - this node is a cross-community bridge._
- **Should `generate_design_system` be split into smaller, more focused modules?**
  _Cohesion score 0.05427547363031234 - nodes in this community are weakly interconnected._