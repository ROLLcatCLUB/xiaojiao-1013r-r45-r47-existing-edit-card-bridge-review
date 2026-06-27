# Current Session Context For GPT Review

## Starting Point

The session began as a new handoff continuation after the GitHub review-submission chain had been added to:

- `SESSION_HANDOFF_20260627_R25_R29_FOUR_LEVEL_FRAME_TO_R30_NEXT.md`
- `SESSION_HANDOFF_20260627_R25_R29_FOUR_LEVEL_FRAME_TO_R30_NEXT.index.json`

The user asked the new Codex session to inspect the real base first, especially `history-viewer.html` and the existing archive, then plan forward rather than writing another separate static page.

## User Direction Through The Session

Key user requirements and corrections:

- Continue from existing prep-room assets, not a separate page.
- Push the line toward GPT review.
- Understand that backend validation should become visible only through the proper product surface.
- Generated/review-only content should be visually distinguishable during review.
- "审核生成物" wording should be removed.
- Content to remove later should be red; content to keep should use normal color.
- The route targets for tools and actions should be sorted out, not randomly point into the wrong content area.
- The actual target page is:
  `file:///D:/Documents/SmartEdu/xiaobei-core/outputs/PREP_ROOM_RENDER_CANVAS_DEEPEN_V1/1013R_R21_page_copy_binds_unified_package/prep_room_page_copy_binds_unified_package_1013R_R21.html`
- Model-generated content should be blue only when it is the actual generated candidate/change, not when an unrelated new card is invented.
- The model generation pipeline should be:
  whole prompt from lesson-design fields -> model output -> decomposed into field candidates -> each field/line can be revised by agent intent -> candidate lands in the corresponding existing field.
- Existing contracts and field structures must be found and honored.

## Error Corrected In This Session

An earlier implementation created a new blue card in the lesson body:

- `r45r47-main-candidate`
- `r45r47-field-patch-panel`

The user rejected this because the page already had an existing edit-card base on click, including:

- 修改前
- 修改后
- 小教建议
- 采纳 / 重改 / 取消

The user explicitly instructed: first find the base, then give a plan, then implement.

## Base Found

Existing front-end base:

- `renderEditBubble(view, title)`
- `renderEditPanel(view, title)`
- `handlePrepEditTarget(value)`
- R36 edit bubble:
  - `makeEditPanel(anchor)`
  - `placeEditBubble(anchor)`
- R21 polish layer:
  - `polishEditBubble()`
  - `polishBigUnitEditModal()`

Existing contract/source base:

- `prep_room_lesson_reasoning_contract_1013E.py`
  - requires `field_patch_candidates`
  - requires mapping to `section_id` or `step_id`
  - requires `teacher_review_required=true`
- `prep_room_single_lesson_viewmodel_1013R_R10.py`
  - defines sections, process steps, and big screen short text
- `prep_room_unified_viewmodel_1013R_R15.py`
  - defines unified prep-room ViewModel structure
- `1013R_R17_render_blocks_protocol.md`
  - defines render-block protocol

## Implemented Correction

The corrected integration:

1. Keeps the right-side "模型候选沙盒" as a trigger/status tool.
2. Calls the local `/api/prep-room/model-quality/generate` endpoint.
3. Stores the returned candidate in `reasoning_binding_1013F.patch_candidate`.
4. Selects an existing edit target from the first field patch.
5. Opens the existing edit card instead of inserting a new blue card.
6. Uses the old card to show:
   - 修改前 = `before_summary`
   - 修改后 = `after_candidate`
   - 小教建议 = candidate suggestion or reasoning basis
   - 影响范围 = patch impact scope

## Current Validation Result

The local API returned:

- `success=true`
- `patch_count=3`
- first patch:
  - `target_section=teaching_process`
  - `target_step_id=intro`
  - `target_field=teacher_action`
- `review_status=pending_teacher_review`
- `applied=false`
- `quality_total_score=28`

Source assertions:

- `renderEditPanel()` reads `activeFieldPatchCandidate(view)`.
- `polishEditBubble()` reads `__PREP_ROOM_R45_R47_ACTIVE_EDIT_PATCH__`.
- `renderR45R47MainCandidate()` now only calls `bridgeR45R47CandidateToExistingEdit(...)`.
- Old output wording "正文会出现蓝色" is removed.
- Old dynamic label pattern for "模型生成" is removed.

## Open Review Questions

Please judge whether the corrected bridge is now consistent with the product concept:

- The teacher sees candidates in the existing edit card.
- The model result is field-level and review-only.
- No direct write to official lesson body happens.
- The right-side tool is a trigger/status area, not the main generated-content surface.
- Any remaining generated visual scaffolding should be kept only if useful for review, or removed before final product shaping.

