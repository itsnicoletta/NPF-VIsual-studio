# Graph Report - NPF-visual-studio-claude  (2026-12-01)

## Corpus Check
- 6 files · ~14,067 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 1 file(s) not represented in the graph (top: (none) 1)

## Summary
- 725 nodes · 1495 edges · 62 communities (26 shown, 36 thin omitted)
- Extraction: 97% EXTRACTED · 3% INFERRED · 0% AMBIGUOUS · INFERRED: 41 edges (avg confidence: 0.87)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `d2980385`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- NPF Visual Lab
- CLAUDE.md
- .claude/CLAUDE.md
- validate_data.py
- csv
- test_design_system_tokens.py
- search_stack
- BM25
- preview.py
- TestThresholdGate
- UI/UX Pro Max - Design Intelligence
- test_data_contracts.py
- DesignSystemGenerator
- search
- mp4-muxer.js
- CatalogRefreshTest
- detect_domain
- Pre-Delivery Checklist (canonical — the only one)
- Quick Reference
- TestReasoningContract
- .generate
- _TagCollector
- ._apply_reasoning
- TestMetricMath
- _run_search
- TestFixtureValidation
- _style_is_dark_primary
- TestAmbientMotionPresets
- design_system.py
- core.py
- TestStyleTaxonomy
- generate_design_system
- _get_bm25
- _select_palette_for_mode
- TestLightResultOutputCoherence
- TestFormErrorHandling
- RtlFilterTest
- test_skill_script_paths.py
- _palette_is_dark
- _suggest_identities
- CatalogSummaryLineEndingsTest
- format_ascii_box
- TokenCliTest
- TestMapGuidance
- read_rows
- test_design_system_mode.py
- _filter_anti_patterns_for_mode
- TestStackFlagWithDesignSystem
- RtlCliTest
- TestBm25CoreBehavior
- TestImeGuidance
- TestLandingAndStackContract
- _normalize_rtl_level
- _style_search_destination
- _rtl_row_filter
- _stack_row_filter
- TestTextLayoutDataContracts
- PROMPT_unione.md
- _flatten_tokens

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
10. `CatalogRefreshTest` - 15 edges

## Surprising Connections (you probably didn't know these)
- `TestReasoningMatch` --uses--> `DesignSystemGenerator`  [INFERRED]
  .claude/skills/ui-ux-pro-max/scripts/tests/test_core.py → .claude/skills/ui-ux-pro-max/scripts/design_system.py
- `TestReasoningContract` --uses--> `DesignSystemGenerator`  [INFERRED]
  .claude/skills/ui-ux-pro-max/scripts/tests/test_data_contracts.py → .claude/skills/ui-ux-pro-max/scripts/design_system.py
- `TestLightResultOutputCoherence` --uses--> `DesignSystemGenerator`  [INFERRED]
  .claude/skills/ui-ux-pro-max/scripts/tests/test_design_system_mode.py → .claude/skills/ui-ux-pro-max/scripts/design_system.py
- `TestMapProductTypes` --uses--> `DesignSystemGenerator`  [INFERRED]
  .claude/skills/ui-ux-pro-max/scripts/tests/test_map_product_types.py → .claude/skills/ui-ux-pro-max/scripts/design_system.py
- `ArabicSynonymsAndRtlPreviewTest` --uses--> `DesignSystemGenerator`  [INFERRED]
  .claude/skills/ui-ux-pro-max/scripts/tests/test_rtl_support.py → .claude/skills/ui-ux-pro-max/scripts/design_system.py

## Import Cycles
- None detected.

## Communities (62 total, 36 thin omitted)

### Community 0 - "NPF Visual Lab"
Cohesion: 0.25
Nodes (7): Cambio automatico e morphing, Clip per Reel, Short e YouTube, Come si apre, Foto, Live con rekordbox, Novità, NPF Visual Lab

### Community 3 - "validate_data.py"
Cohesion: 0.06
Nodes (44): read_rows(), TestAccessibilityGuidance, TestChartsTypographyAndIcons, TestCurrentReactGuidance, TestSemanticColors, TestGeneratedCatalogContract, _catalog_date(), _check_app_interface_contract() (+36 more)

### Community 5 - "test_design_system_tokens.py"
Cohesion: 0.10
Nodes (10): build_design_tokens(), _css_font_family(), format_tokens_css(), _root_block(), _token_color_entries(), DarkModeTokenTest, GenerateTokensRoundTripTest, _node_available() (+2 more)

### Community 6 - "search_stack"
Cohesion: 0.07
Nodes (8): _exact_stack_identifier(), search_stack(), TestDiagnosticsContracts, _rows(), TestNativeDesktopStackFreshness, TestTextLayoutRetrieval, _rows(), TestWebStackFreshness

### Community 8 - "preview.py"
Cohesion: 0.08
Nodes (17): _button_outline_text_color(), _contrast_ratio(), format_master_md(), resolve_preview_locale(), _attr(), _css_color(), _css_font(), format_preview_html() (+9 more)

### Community 10 - "UI/UX Pro Max - Design Intelligence"
Cohesion: 0.11
Nodes (18): Before Delivering App UI, Example Workflow, If a search returns 0 results, Output Formats, Query Contract, Rule Categories by Priority, Running the search tool, Step 1: Analyze User Requirements (+10 more)

### Community 11 - "test_data_contracts.py"
Cohesion: 0.33
Nodes (3): split_values(), style_identities(), TestStyleIdentityContract

### Community 14 - "mp4-muxer.js"
Cohesion: 0.20
Nodes (14): addAudioChunk(), addAudioChunkRaw(), addVideoChunk(), addVideoChunkRaw(), measureBox(), measureBoxHeader(), patchBox(), seek() (+6 more)

### Community 17 - "Pre-Delivery Checklist (canonical — the only one)"
Cohesion: 0.15
Nodes (12): Accessibility, Common Rules for Professional UI + Pre-Delivery Checklist, Icons & Visual Elements, Interaction, Interaction (App), Layout, Layout & Spacing, Light/Dark Mode (+4 more)

### Community 18 - "Quick Reference"
Cohesion: 0.15
Nodes (12): 10. Charts & Data (LOW), 1. Accessibility (CRITICAL), 2. Touch & Interaction (CRITICAL), 3. Performance (HIGH), 4. Style Selection (HIGH), 5. Layout & Responsive (HIGH), 6. Typography & Color (MEDIUM), 7. Animation (MEDIUM) (+4 more)

### Community 19 - "TestReasoningContract"
Cohesion: 0.24
Nodes (4): apply_decision_rules(), _object_without_duplicates(), parse_decision_rules(), _validate_action()

### Community 20 - ".generate"
Cohesion: 0.22
Nodes (3): _resolve_dial(), read_rows(), TestReasoningContract

### Community 21 - "_TagCollector"
Cohesion: 0.17
Nodes (3): _parse(), _TagCollector, TestPreviewStructure

### Community 24 - "_run_search"
Cohesion: 0.27
Nodes (3): _run_search(), TestPreviewCli, TestPreviewEscaping

### Community 27 - "_style_is_dark_primary"
Cohesion: 0.21
Nodes (4): _query_wants_dark(), _resolve_color_mode(), _style_is_dark_primary(), TestModeResolution

### Community 29 - "design_system.py"
Cohesion: 0.11
Nodes (8): _detect_page_type(), format_page_override_md(), format_tokens_dtcg(), _generate_intelligent_overrides(), persist_design_system(), safe_slug(), _write_persisted_file(), format_output()

### Community 30 - "core.py"
Cohesion: 0.14
Nodes (11): _contains_phrase(), _exact_match_diagnostic(), _legacy_successor_guidance(), _normalize(), _passes_threshold(), _project_row(), _query_coverage(), _rewrite_query_for_domain() (+3 more)

### Community 32 - "generate_design_system"
Cohesion: 0.13
Nodes (6): generate_design_system(), write_preview_html(), TestPersistence, TestPreviewDarkMode, TestPreviewNoScriptInjectionInCss, PersistTokenTest

### Community 33 - "_get_bm25"
Cohesion: 0.19
Nodes (7): _domain_keywords(), _file_signature(), _get_bm25(), _load_csv(), _load_csv_snapshot(), _load_product_keywords(), _load_rows_or_empty()

### Community 34 - "_select_palette_for_mode"
Cohesion: 0.29
Nodes (3): _derive_dark_palette(), _select_palette_for_mode(), TestPaletteSelection

### Community 35 - "TestLightResultOutputCoherence"
Cohesion: 0.24
Nodes (3): format_markdown(), _mode_support_labels(), TestLightResultOutputCoherence

### Community 38 - "test_skill_script_paths.py"
Cohesion: 0.38
Nodes (3): resolve(), shipped_invocations(), SkillScriptPathsTest

### Community 39 - "_palette_is_dark"
Cohesion: 0.31
Nodes (3): _palette_is_dark(), _relative_luminance(), TestLuminance

### Community 40 - "_suggest_identities"
Cohesion: 0.25
Nodes (4): _exact_row_identity(), _row_identities(), _style_identity(), _suggest_identities()

### Community 42 - "format_ascii_box"
Cohesion: 0.29
Nodes (5): ansi_ljust(), format_ascii_box(), add_wrapped(), wrap_text(), section_header()

### Community 59 - "PROMPT_unione.md"
Cohesion: 0.40
Nodes (4): 1. Preset: devono esserci TUTTI, 2. Morphing vero, 3. Bug da sistemare, 4. Prova prima di fare commit

## Knowledge Gaps
- **36 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `search()` connect `search` to `validate_data.py`, `csv`, `search_stack`, `preview.py`, `detect_domain`, `.generate`, `._apply_reasoning`, `TestAmbientMotionPresets`, `design_system.py`, `core.py`, `TestStyleTaxonomy`, `_get_bm25`, `TestFormErrorHandling`, `RtlFilterTest`, `_suggest_identities`, `TestMapGuidance`, `read_rows`, `TestImeGuidance`, `_normalize_rtl_level`, `_style_search_destination`, `_rtl_row_filter`, `._multi_domain_search`?**
  _High betweenness centrality (0.120) - this node is a cross-community bridge._
- **Are the 6 inferred relationships involving `DesignSystemGenerator` (e.g. with `TestReasoningMatch` and `TestReasoningContract`) actually correct?**
  _`DesignSystemGenerator` has 6 INFERRED edges - model-reasoned connections that need verification._
- **Should `validate_data.py` be split into smaller, more focused modules?**
  _Cohesion score 0.06338028169014084 - nodes in this community are weakly interconnected._
- **Why does `DesignSystemGenerator` connect `DesignSystemGenerator` to `generate_design_system`, `TestLightResultOutputCoherence`, `csv`, `preview.py`, `test_data_contracts.py`, `test_design_system_mode.py`, `.generate`, `._apply_reasoning`, `._resolve_style`, `._multi_domain_search`, `design_system.py`?**
  _High betweenness centrality (0.084) - this node is a cross-community bridge._
- **Should `test_design_system_tokens.py` be split into smaller, more focused modules?**
  _Cohesion score 0.0960591133004926 - nodes in this community are weakly interconnected._
- **Why does `generate_design_system()` connect `generate_design_system` to `TestLightResultOutputCoherence`, `test_design_system_tokens.py`, `preview.py`, `format_ascii_box`, `DesignSystemGenerator`, `.generate`, `_TagCollector`, `_run_search`, `design_system.py`?**
  _High betweenness centrality (0.049) - this node is a cross-community bridge._
- **Should `search_stack` be split into smaller, more focused modules?**
  _Cohesion score 0.0743321718931475 - nodes in this community are weakly interconnected._