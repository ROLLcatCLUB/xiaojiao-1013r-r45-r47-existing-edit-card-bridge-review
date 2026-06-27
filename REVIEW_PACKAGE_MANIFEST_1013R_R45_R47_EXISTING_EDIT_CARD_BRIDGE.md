# Review Package Manifest

## Package

- package_id: `1013R_R45_R47_EXISTING_EDIT_CARD_BRIDGE_GPT_REVIEW`
- created_for: GPT review of current-session correction
- local_root: `D:/Documents/SmartEdu/xiaobei-core/outputs/PREP_ROOM_RENDER_CANVAS_DEEPEN_V1/1013R_R45_R47_EXISTING_EDIT_CARD_BRIDGE_GPT_REVIEW`
- scope: R45-R47 model candidate integration into existing edit-card base
- target_page: `outputs/PREP_ROOM_RENDER_CANVAS_DEEPEN_V1/1013R_R21_page_copy_binds_unified_package/prep_room_page_copy_binds_unified_package_1013R_R21.html`

## Included Files

- `.gitattributes`
- `README_GPT_REVIEW_1013R_R45_R47_EXISTING_EDIT_CARD_BRIDGE.md`
- `SESSION_CONTEXT_FROM_CURRENT_CONVERSATION_1013R_R45_R47.md`
- `GPT_REVIEW_PROMPT_1013R_R45_R47_EXISTING_EDIT_CARD_BRIDGE.md`
- `REVIEW_PACKAGE_MANIFEST_1013R_R45_R47_EXISTING_EDIT_CARD_BRIDGE.md`
- `REVIEW_PACKAGE_INDEX_1013R_R45_R47_EXISTING_EDIT_CARD_BRIDGE.json`
- `FILE_HASHES_1013R_R45_R47_EXISTING_EDIT_CARD_BRIDGE.json`
- `artifacts/prep_room_page_copy_binds_unified_package_1013R_R21_CURRENT.html`
- `source_refs/prep_room_in_page_model_quality_loop_1013R_R45_R47.py`
- `source_refs/prep_room_lesson_reasoning_contract_1013E.py`
- `source_refs/prep_room_single_lesson_viewmodel_1013R_R10.py`
- `source_refs/prep_room_unified_viewmodel_1013R_R15.py`
- `source_refs/1013R_R17_render_blocks_protocol.md`
- `source_refs/previous_R45_R47_result.json`
- `validation/API_GENERATE_VALIDATION_1013R_R45_R47_EXISTING_EDIT_CARD_BRIDGE.json`
- `validation/SOURCE_ASSERTIONS_1013R_R45_R47_EXISTING_EDIT_CARD_BRIDGE.json`

## What GPT Should Inspect

1. Whether the current HTML artifact correctly routes model output into the existing edit-card UI.
2. Whether backend output is still field-patch based and review-only.
3. Whether the current correction addresses the user's rejection of disconnected blue cards.
4. Whether remaining generated/review-only scaffolding should be removed before productization.

## Allowed Upload Scope

Upload only this package directory and its ZIP.

Do not upload:

- `.env`
- API keys or provider tokens
- Feishu credentials
- local browser profiles
- database dumps
- vector indexes
- student private data
- full `xiaobei-core`
- `node_modules`
- Python caches
- screenshots with unrelated private information
- unrelated dirty worktree files

## Boundary Flags

- `teacher_review_required=true`
- `review_status=pending_teacher_review`
- `applied=false`
- `formal_apply_allowed=false`
- `database_written=false`
- `memory_written=false`
- `feishu_written=false`
- `main_repo_pushed=false`

