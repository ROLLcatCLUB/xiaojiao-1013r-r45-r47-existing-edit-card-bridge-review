# Prompt To Send To GPT Reviewer

Please review this package as a product/engineering audit, not as a request to rewrite the page from scratch.

Read these files first:

1. `README_GPT_REVIEW_1013R_R45_R47_EXISTING_EDIT_CARD_BRIDGE.md`
2. `SESSION_CONTEXT_FROM_CURRENT_CONVERSATION_1013R_R45_R47.md`
3. `validation/API_GENERATE_VALIDATION_1013R_R45_R47_EXISTING_EDIT_CARD_BRIDGE.json`
4. `validation/SOURCE_ASSERTIONS_1013R_R45_R47_EXISTING_EDIT_CARD_BRIDGE.json`
5. `artifacts/prep_room_page_copy_binds_unified_package_1013R_R21_CURRENT.html`
6. `source_refs/prep_room_in_page_model_quality_loop_1013R_R45_R47.py`

Audit question:

Has the R45-R47 model-generation candidate flow been correctly connected into the existing prep-room edit-card base, instead of creating a disconnected static/blue card visualization?

Please check:

- Whether model output is still field-patch based.
- Whether the generated candidate is shown through the existing "修改前 / 修改后 / 小教建议" review card.
- Whether the formal apply boundary is preserved.
- Whether the current page still has confusing generated-review scaffolding that should be removed or hidden before the next stage.
- Whether the right-side trigger/status panel is acceptable as a temporary review tool.
- Whether the implementation should next target per-field/line generation, big-unit section modal reuse, derivative preview reuse, or prompt/schema hardening.

Important constraints:

- Do not recommend pushing the whole `xiaobei-core` repository.
- Do not treat this as a standalone static-page deliverable.
- Do not recommend direct lesson-body overwrite.
- Preserve `teacher_review_required=true`, `review_status=pending_teacher_review`, `applied=false`, and `formal_apply_allowed=false`.

Expected reviewer output:

1. Pass / hold / fail judgement.
2. Specific reasons with file/function references.
3. Highest-risk issues.
4. Next implementation steps in order.

