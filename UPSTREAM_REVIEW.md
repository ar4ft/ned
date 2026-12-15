# Upstream review: v1.32.0

Previous upstream reference: `58fea3d33581871a2dbf94344261bea918ec6c65`
Incoming stable release: [`v1.32.0`](https://github.com/zed-industries/zed/releases/tag/v1.32.0) (`53049128656d3c46bf910399794d78b2ae83c10e`)
[Upstream comparison](https://github.com/zed-industries/zed/compare/58fea3d33581871a2dbf94344261bea918ec6c65...53049128656d3c46bf910399794d78b2ae83c10e)

**Manual approval required for this exact candidate, including a clean merge.**

A clean merge only means Git found no textual conflicts. It can introduce new workflows, defaults, startup hooks or other behavior. Every path below needs review; passing checks or an empty keyword scan never grants approval.

Fork baseline for the actual changes: `fae804031162360135bccf43bdbc20be7e22b5ee`.

**Behavior preservation: unverified.** 0 actual changed paths require review; 0 incoming automation paths were withheld. A maintainer must explicitly accept or remove the changes before approving.

## Merge state

The merge was aborted. This draft PR contains only this report; no upstream source has been integrated.

Conflicting paths:

- `.github/workflows/after_release.yml`
- `.github/workflows/autofix_pr.yml`
- `.github/workflows/community_pr_board.yml`
- `.github/workflows/community_pr_board_refresh.yml`
- `.github/workflows/community_pr_cleanup.yml`
- `.github/workflows/deploy_collab.yml`
- `.github/workflows/pr_issue_labeler.yml`
- `.github/workflows/release.yml`
- `.github/workflows/release_nightly.yml`
- `.github/workflows/run_bundling.yml`
- `.github/workflows/run_tests.yml`
- `.github/workflows/slack_notify_community_automation_failure.yml`
- `.github/workflows/triage_queue_board.yml`
- `.github/workflows/wezel.yml`
- `AGENTS.md`
- `Cargo.lock`
- `Cargo.toml`
- `assets/keymaps/default-linux.json`
- `assets/keymaps/default-macos.json`
- `assets/settings/default.json`
- `crates/acp_thread/src/acp_thread.rs`
- `crates/acp_thread/src/connection.rs`
- `crates/acp_thread/src/terminal.rs`
- `crates/agent/Cargo.toml`
- `crates/agent/src/agent.rs`
- `crates/agent/src/db.rs`
- `crates/agent/src/sandboxing.rs`
- `crates/agent/src/tests/mod.rs`
- `crates/agent/src/thread.rs`
- `crates/agent_ui/src/agent_ui.rs`
- `crates/agent_ui/src/conversation_view.rs`
- `crates/agent_ui/src/conversation_view/subagent_card.rs`
- `crates/agent_ui/src/conversation_view/thread_view.rs`
- `crates/agent_ui/src/message_editor.rs`
- `crates/agent_ui/src/profile_selector.rs`
- `crates/agent_ui/src/ui/agent_notification.rs`
- `crates/agent_ui_benchmarks/Cargo.toml`
- `crates/audio/src/audio_pipeline.rs`
- `crates/auto_update_ui/Cargo.toml`
- `crates/auto_update_ui/src/auto_update_ui.rs`
- `crates/bedrock/Cargo.toml`
- `crates/bedrock/src/bedrock.rs`
- `crates/bedrock/src/models.rs`
- `crates/client/src/telemetry.rs`
- `crates/client/src/user.rs`
- `crates/collab/src/db/queries/projects.rs`
- `crates/dap/src/transport.rs`
- `crates/dev_container/src/lib.rs`
- `crates/editor/src/completions.rs`
- `crates/editor/src/editor.rs`
- `crates/editor/src/element/header.rs`
- `crates/editor/src/fold.rs`
- `crates/editor/src/inlays/inlay_hints.rs`
- `crates/editor/src/items.rs`
- `crates/file_finder/src/file_finder.rs`
- `crates/file_finder/src/file_finder_tests.rs`
- `crates/fs/src/fake_git_repo.rs`
- `crates/fs/src/fs_watcher.rs`
- `crates/git/src/repository.rs`
- `crates/git_ui/src/branch_picker.rs`
- `crates/git_ui/src/git_panel.rs`
- `crates/git_ui/src/git_ui.rs`
- `crates/git_ui_core/src/worktree_picker.rs`
- `crates/google_ai/src/google_ai.rs`
- `crates/gpui/Cargo.toml`
- `crates/gpui/examples/image/image.rs`
- `crates/gpui/examples/image_gallery.rs`
- `crates/gpui/src/app.rs`
- `crates/gpui/src/app/entity_map.rs`
- `crates/gpui/src/bounds_tree.rs`
- `crates/gpui/src/element.rs`
- `crates/gpui/src/elements/div.rs`
- `crates/gpui/src/elements/text.rs`
- `crates/gpui/src/path_winding.rs`
- `crates/gpui/src/platform/test/platform.rs`
- `crates/gpui/src/profiler.rs`
- `crates/gpui/src/randomized_element_tree.rs`
- `crates/gpui/src/scene.rs`
- `crates/gpui/src/svg_renderer.rs`
- `crates/gpui/src/tab_stop.rs`
- `crates/gpui/src/taffy.rs`
- `crates/gpui/src/text_system.rs`
- `crates/gpui/src/text_system/line_layout.rs`
- `crates/gpui/src/text_system/line_wrapper.rs`
- `crates/gpui/src/window.rs`
- `crates/gpui/src/window/native_view.rs`
- `crates/gpui_apple/Cargo.toml`
- `crates/gpui_apple/src/display_link.rs`
- `crates/gpui_apple/src/metal_atlas.rs`
- `crates/gpui_apple/src/metal_renderer.rs`
- `crates/gpui_apple/src/text_system.rs`
- `crates/gpui_linux/Cargo.toml`
- `crates/gpui_linux/src/linux/power.rs`
- `crates/gpui_linux/src/linux/wayland/client.rs`
- `crates/gpui_linux/src/linux/wayland/serial.rs`
- `crates/gpui_linux/src/linux/wayland/window.rs`
- `crates/gpui_linux/src/linux/x11/client.rs`
- `crates/gpui_macos/Cargo.toml`
- `crates/gpui_macos/src/display_link.rs`
- `crates/gpui_macos/src/keyboard.rs`
- `crates/gpui_macos/src/system_notifications.rs`
- `crates/gpui_macos/src/window.rs`
- `crates/gpui_macos/src/window/native_views.rs`
- `crates/gpui_wgpu/Cargo.toml`
- `crates/gpui_wgpu/src/wgpu_context.rs`
- `crates/gpui_wgpu/src/wgpu_renderer.rs`
- `crates/gpui_windows/build.rs`
- `crates/gpui_windows/src/direct_write.rs`
- `crates/gpui_windows/src/events.rs`
- `crates/gpui_windows/src/platform.rs`
- `crates/image_viewer/src/image_viewer.rs`
- `crates/input_latency_ui/src/input_latency_ui.rs`
- `crates/keymap_editor/src/keymap_editor.rs`
- `crates/language/src/proto.rs`
- `crates/language_core/src/highlight_cache.rs`
- `crates/language_model/src/registry.rs`
- `crates/language_models/Cargo.toml`
- `crates/language_models/src/provider/bedrock.rs`
- `crates/language_models/src/provider/ollama.rs`
- `crates/language_models/src/provider/opencode.rs`
- `crates/languages/Cargo.toml`
- `crates/livekit_client/Cargo.toml`
- `crates/markdown/src/markdown.rs`
- `crates/multi_buffer/src/multi_buffer.rs`
- `crates/multi_buffer/src/multi_buffer_tests.rs`
- `crates/node_runtime/Cargo.toml`
- `crates/notifications/Cargo.toml`
- `crates/onboarding/src/onboarding.rs`
- `crates/path/src/rel_path.rs`
- `crates/project/src/git_store.rs`
- `crates/project/src/lsp_store.rs`
- `crates/project/src/project.rs`
- `crates/project/src/trusted_worktrees.rs`
- `crates/project/tests/integration/project_tests.rs`
- `crates/release_channel/src/lib.rs`
- `crates/remote/src/remote_client.rs`
- `crates/remote/src/transport/docker.rs`
- `crates/remote/src/transport/mock.rs`
- `crates/remote/src/transport/ssh.rs`
- `crates/remote/src/transport/wsl.rs`
- `crates/remote_server/Cargo.toml`
- `crates/remote_server/src/headless_project.rs`
- `crates/remote_server/src/main.rs`
- `crates/remote_server/src/remote_editing_tests.rs`
- `crates/remote_server/src/server.rs`
- `crates/remote_server/tests/command.rs`
- `crates/repl/src/notebook/notebook_ui.rs`
- `crates/sandbox/src/macos_seatbelt.rs`
- `crates/sandbox/src/sandbox.rs`
- `crates/sandbox/src/windows_psec.rs`
- `crates/sandbox_linux/Cargo.toml`
- `crates/sandbox_linux/DESIGN.md`
- `crates/sandbox_linux/examples/end_to_end.rs`
- `crates/sandbox_linux/src/broker.rs`
- `crates/sandbox_linux/src/dns.rs`
- `crates/sandbox_linux/src/net.rs`
- `crates/sandbox_linux/src/policy.rs`
- `crates/settings/src/keymap_file.rs`
- `crates/settings/src/settings.rs`
- `crates/settings/src/settings_store.rs`
- `crates/settings_content/src/settings_content.rs`
- `crates/settings_ui/src/page_data.rs`
- `crates/settings_ui/src/pages.rs`
- `crates/settings_ui/src/pages/edit_prediction_provider_setup.rs`
- `crates/settings_ui/src/pages/external_agents_page.rs`
- `crates/settings_ui/src/pages/sandbox_settings.rs`
- `crates/settings_ui/src/pages/skill_creator.rs`
- `crates/settings_ui/src/pages/skills_setup.rs`
- `crates/settings_ui/src/settings_ui.rs`
- `crates/sidebar/src/sidebar.rs`
- `crates/sidebar/src/sidebar_tests.rs`
- `crates/sum_tree/Cargo.toml`
- `crates/sum_tree/src/sum_tree.rs`
- `crates/terminal/src/terminal.rs`
- `crates/title_bar/Cargo.toml`
- `crates/title_bar/src/title_bar.rs`
- `crates/ui/src/components/ai.rs`
- `crates/util/Cargo.toml`
- `crates/util/src/shell.rs`
- `crates/vim/src/normal/search.rs`
- `crates/workspace/src/toast_layer.rs`
- `crates/worktree/src/worktree.rs`
- `crates/zed/Cargo.toml`
- `crates/zed/src/main.rs`
- `crates/zed/src/zed.rs`
- `crates/zed/src/zed/open_listener.rs`
- `crates/zed/src/zed/telemetry_log.rs`
- `docs/AGENTS.md`
- `docs/src/account/plans-and-pricing.md`
- `docs/src/account/zed-hosted-models.md`
- `docs/src/ai/agent-settings.md`
- `docs/src/ai/use-a-gateway.md`
- `docs/src/languages/python.md`
- `docs/src/reference/all-settings.md`
- `script/github-community-pr-board.py`
- `tooling/xtask/Cargo.toml`
- `tooling/xtask/src/tasks/gpui.rs`
- `tooling/xtask/src/tasks/gpui/publish_plan.rs`
- `tooling/xtask/src/tasks/gpui/registry.rs`

## Incoming automation held out of the candidate

No automation was imported into the candidate. Review the incoming automation paths below even if the merge conflicted.

## Actual changes to Ned requiring approval

No application changes were integrated; approval is still required once a candidate is resolved.

## All incoming upstream changes and potential behavior impact

| Change | Path | Potential effect requiring review |
| --- | --- | --- |
| Modified | `.config/typos.toml` | Other upstream change; effect on Ned needs manual review |
| Modified | `.github/actionlint.yml` | GitHub automation, permissions, checks or publication |
| Modified | `.github/workflows/autofix_pr.yml` | GitHub automation, permissions, checks or publication |
| Modified | `.github/workflows/pr_issue_labeler.yml` | GitHub automation, permissions, checks or publication |
| Added | `.github/workflows/publish_gpui.yml` | GitHub automation, permissions, checks or publication |
| Modified | `.github/workflows/run_tests.yml` | GitHub automation, permissions, checks or publication |
| Modified | `AGENTS.md` | Other upstream change; effect on Ned needs manual review |
| Modified | `Cargo.lock` | Dependencies, compilation, packaging or release behavior |
| Modified | `Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Deleted | `Dockerfile-cross.dockerignore` | Other upstream change; effect on Ned needs manual review |
| Modified | `assets/icons/file_icons/docker.svg` | Application assets, themes or branding |
| Modified | `assets/keymaps/linux/jetbrains.json` | Defaults, settings, shortcuts or feature availability |
| Modified | `assets/keymaps/macos/jetbrains.json` | Defaults, settings, shortcuts or feature availability |
| Modified | `assets/keymaps/specific-overrides-macos.json` | Defaults, settings, shortcuts or feature availability |
| Modified | `assets/keymaps/specific-overrides.json` | Defaults, settings, shortcuts or feature availability |
| Modified | `assets/settings/default.json` | Defaults, settings, shortcuts or feature availability |
| Deleted | `assets/themes/.gitkeep` | Application assets, themes or branding |
| Modified | `clippy.toml` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/acp_thread/src/acp_thread.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/acp_thread/src/connection.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/acp_thread/src/terminal.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/agent/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `crates/agent/src/agent.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent/src/db.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent/src/sandboxing.rs` | AI or collaboration surface; verify it stays unavailable |
| Deleted | `crates/agent/src/templates/create_file_prompt.hbs` | AI or collaboration surface; verify it stays unavailable |
| Deleted | `crates/agent/src/templates/edit_file_prompt_diff_fenced.hbs` | AI or collaboration surface; verify it stays unavailable |
| Deleted | `crates/agent/src/templates/edit_file_prompt_xml.hbs` | AI or collaboration surface; verify it stays unavailable |
| Deleted | `crates/agent/src/templates/experimental_system_prompt.hbs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent/src/tests/mod.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent/src/thread.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent/src/thread_store.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent/src/tools/edit_session/streaming_fuzzy_matcher.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent_skills/agent_skills.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent_ui/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `crates/agent_ui/src/agent_panel.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent_ui/src/agent_ui.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent_ui/src/completion_provider.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent_ui/src/conversation_view.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent_ui/src/conversation_view/subagent_card.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent_ui/src/conversation_view/thread_view.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent_ui/src/message_editor.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent_ui/src/model_selector.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent_ui/src/model_selector_popover.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent_ui/src/profile_selector.rs` | AI or collaboration surface; verify it stays unavailable |
| Added | `crates/agent_ui/src/system_notifications.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent_ui/src/thread_metadata_store.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent_ui/src/ui.rs` | AI or collaboration surface; verify it stays unavailable |
| Deleted | `crates/agent_ui/src/ui/agent_notification.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent_ui_benchmarks/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `crates/ai_onboarding/src/ai_onboarding.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/ai_onboarding/src/plan_definitions.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/audio/src/audio_pipeline.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/auto_update/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `crates/auto_update/src/auto_update.rs` | Privacy, networking, background work or updates |
| Modified | `crates/bedrock/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `crates/bedrock/src/bedrock.rs` | Other upstream change; effect on Ned needs manual review |
| Added | `crates/bedrock/src/capability_catalog.rs` | Other upstream change; effect on Ned needs manual review |
| Added | `crates/bedrock/src/model_catalog.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/bedrock/src/models.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/call/src/call_impl/participant.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/call_hierarchy/src/call_hierarchy.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/cli/src/main.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/client/src/client.rs` | Privacy, networking, background work or updates |
| Modified | `crates/client/src/llm_token.rs` | Privacy, networking, background work or updates |
| Modified | `crates/client/src/user.rs` | Privacy, networking, background work or updates |
| Modified | `crates/cloud_api_types/src/plan.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/collab/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Deleted | `crates/collab/seed/github_users.json` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/collab/src/db.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/collab/src/db/ids.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/collab/src/db/queries/buffers.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/collab/src/db/queries/notifications.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/collab/src/db/queries/projects.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/collab/src/db/queries/rooms.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/collab/src/db/tables/channel_member.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/collab/src/rpc.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/collab/tests/integration/db_tests.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/collab/tests/integration/db_tests/db_tests.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/collab/tests/integration/integration_tests.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/collab/tests/integration/remote_editing_collaboration_tests.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/collections/src/collections.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/copilot/src/request.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/dap/src/adapters.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/dap/src/client.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/dap/src/transport.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/dap_adapters/src/go.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/dap_adapters/src/javascript.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/dap_adapters/src/python.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/db/README.md` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/db/src/db.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/debugger_ui/src/debugger_panel.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/debugger_ui/src/session/running.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/debugger_ui/src/tests/debugger_panel.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/dev_container/src/devcontainer_json.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/dev_container/src/devcontainer_manifest.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/dev_container/src/docker.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/dev_container/src/features.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/dev_container/src/lib.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/edit_prediction/src/license_detection.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/edit_prediction_cli/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Deleted | `crates/edit_prediction_cli/src/lib.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/editor/src/actions.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/editor/src/code_context_menus.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/editor/src/completions.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/editor/src/display_map.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/editor/src/display_map/block_map.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/editor/src/display_map/tab_map.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/editor/src/editor.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/editor/src/editor_tests.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/editor/src/element.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/editor/src/element/header.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/editor/src/fold.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/editor/src/git/blame.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/editor/src/inlays/inlay_hints.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/editor/src/input.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/editor/src/items.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/editor/src/jsx_tag_auto_close.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/editor/src/navigation.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/editor/src/runnables.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/extension_host/src/wasm_host/wit/since_v0_8_0.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/file_finder/src/file_finder.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/file_finder/src/file_finder_tests.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/fs/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `crates/fs/src/fake_git_repo.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/fs/src/fs.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/fs/src/fs_watcher.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/fs/src/fs_watcher/diagnostics.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/git/clippy.toml` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/git/src/repository.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/git_hosting_providers/src/providers/gitlab.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/git_ui/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `crates/git_ui/src/branch_picker.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/git_ui/src/diff_multibuffer.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/git_ui/src/git_panel.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/git_ui/src/git_ui.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/git_ui/src/project_diff.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/git_ui/src/solo_diff_view.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/git_ui_core/src/worktree_picker.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/google_ai/src/google_ai.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Added | `crates/gpui/examples/example_support/image_http.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui/examples/image/image.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui/examples/image_gallery.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui/src/action.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui/src/app.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui/src/app/entity_map.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui/src/asset_cache.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui/src/assets.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui/src/bounds_tree.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui/src/element.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui/src/elements/deferred.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui/src/elements/div.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui/src/elements/image_cache.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui/src/elements/list.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui/src/elements/text.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui/src/elements/uniform_list.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui/src/geometry.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui/src/gpui.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui/src/inspector.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui/src/key_dispatch.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui/src/keymap.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui/src/path_winding.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui/src/platform.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui/src/platform/keyboard.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui/src/platform/test/platform.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui/src/profiler.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui/src/profiler/journal.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui/src/queue.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui/src/randomized_element_tree.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui/src/scene.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui/src/style.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui/src/subscription.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui/src/svg_renderer.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui/src/tab_stop.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui/src/taffy.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui/src/text_system.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui/src/text_system/line.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui/src/text_system/line_layout.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui/src/text_system/line_wrapper.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui/src/view.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui/src/window.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui/src/window/a11y.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui/src/window/a11y/debug.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui/src/window/native_view.rs` | Other upstream change; effect on Ned needs manual review |
| Added | `crates/gpui/test_fonts/GpuiTestColor.ttf` | Other upstream change; effect on Ned needs manual review |
| Added | `crates/gpui/test_fonts/make_test_color_font.py` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui_apple/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `crates/gpui_apple/src/display_link.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui_apple/src/metal_atlas.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui_apple/src/metal_renderer.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui_apple/src/text_system.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui_linux/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `crates/gpui_linux/src/linux/power.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui_linux/src/linux/system_notifications.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui_linux/src/linux/wayland/client.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui_linux/src/linux/wayland/serial.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui_linux/src/linux/wayland/window.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui_linux/src/linux/x11/client.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui_linux/src/linux/x11/clipboard.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui_linux/src/linux/x11/window.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui_macos/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `crates/gpui_macos/src/display_link.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui_macos/src/keyboard.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui_macos/src/screen_capture.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui_macos/src/system_notifications.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui_macos/src/window.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui_macos/src/window/native_views.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui_util/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Added | `crates/gpui_util/src/collections.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui_util/src/lib.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui_web/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `crates/gpui_web/src/events.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui_web/src/glyph_cache.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui_web/src/text_system.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui_web/src/window.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui_wgpu/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `crates/gpui_wgpu/src/cosmic_text_system.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui_wgpu/src/wgpu_atlas.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui_wgpu/src/wgpu_context.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui_wgpu/src/wgpu_renderer.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui_windows/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `crates/gpui_windows/build.rs` | Dependencies, compilation, packaging or release behavior |
| Modified | `crates/gpui_windows/src/clipboard.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui_windows/src/direct_write.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui_windows/src/directx_atlas.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui_windows/src/directx_renderer.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui_windows/src/events.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui_windows/src/keyboard.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui_windows/src/platform.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui_windows/src/system_notifications.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui_windows/src/util.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui_windows/src/window.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/grammars/src/python/injections.scm` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/image_viewer/src/image_viewer.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/input_latency_ui/src/input_latency_ui.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/language/src/buffer.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/language/src/language.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/language/src/proto.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/language/src/syntax_map.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/language/src/syntax_map/syntax_map_tests.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/language_core/src/highlight_cache.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/language_model/src/registry.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/language_models/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `crates/language_models/src/provider.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/language_models/src/provider/bedrock.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/language_models/src/provider/cloud.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/language_models/src/provider/mistral.rs` | AI or collaboration surface; verify it stays unavailable |
| Added | `crates/language_models/src/provider/model_catalog_cache.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/language_models/src/provider/ollama.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/language_models/src/provider/opencode.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/languages/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `crates/languages/src/vtsls.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/livekit_client/src/livekit_client/playback.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/markdown/src/markdown.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/multi_buffer/src/multi_buffer.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/multi_buffer/src/multi_buffer_tests.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/node_runtime/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `crates/ollama/src/ollama.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/onboarding/src/onboarding.rs` | Startup, UI, menus, window behavior or action registration |
| Modified | `crates/outline_panel/src/outline_panel.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/path/src/rel_path.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/paths/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `crates/paths/src/paths.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/project/src/buffer_store.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/project/src/debugger/breakpoint_store.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/project/src/debugger/dap_store.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/project/src/debugger/session.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/project/src/git_store.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/project/src/git_store/diff_buffer_list.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/project/src/lsp_store.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/project/src/manifest_tree.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/project/src/project.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/project/src/project_settings.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/project/src/trusted_worktrees.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/project/src/worktree_store.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/project/tests/integration/project_tests.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/project/tests/integration/trusted_worktrees.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/proto/proto/git.proto` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/proto/src/proto.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/release_channel/src/lib.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/remote/src/remote_client.rs` | Privacy, networking, background work or updates |
| Modified | `crates/remote/src/transport/docker.rs` | Privacy, networking, background work or updates |
| Modified | `crates/remote/src/transport/mock.rs` | Privacy, networking, background work or updates |
| Modified | `crates/remote_server/src/main.rs` | Privacy, networking, background work or updates |
| Modified | `crates/remote_server/src/remote_editing_tests.rs` | Privacy, networking, background work or updates |
| Modified | `crates/remote_server/src/server.rs` | Privacy, networking, background work or updates |
| Added | `crates/remote_server/src/tcp.rs` | Privacy, networking, background work or updates |
| Modified | `crates/remote_server/tests/command.rs` | Privacy, networking, background work or updates |
| Modified | `crates/sandbox/src/macos_seatbelt.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/sandbox/src/sandbox.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/sandbox/src/windows_psec.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/sandbox_linux/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `crates/sandbox_linux/DESIGN.md` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/sandbox_linux/examples/end_to_end.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/sandbox_linux/src/broker.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/sandbox_linux/src/dns.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/sandbox_linux/src/net.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/sandbox_linux/src/policy.rs` | Other upstream change; effect on Ned needs manual review |
| Added | `crates/sandbox_linux/src/policy/negated_suffix_tests.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/search/src/buffer_search.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/search/src/buffer_search/registrar.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/search/src/project_search.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/settings/src/settings.rs` | Defaults, settings, shortcuts or feature availability |
| Modified | `crates/settings/src/settings_store.rs` | Defaults, settings, shortcuts or feature availability |
| Modified | `crates/settings_content/src/agent.rs` | Defaults, settings, shortcuts or feature availability |
| Modified | `crates/settings_content/src/language_model.rs` | Defaults, settings, shortcuts or feature availability |
| Modified | `crates/settings_json/src/settings_json.rs` | Defaults, settings, shortcuts or feature availability |
| Modified | `crates/settings_profile_selector/src/settings_profile_selector.rs` | Defaults, settings, shortcuts or feature availability |
| Modified | `crates/settings_ui/src/page_data.rs` | Defaults, settings, shortcuts or feature availability |
| Modified | `crates/settings_ui/src/settings_ui.rs` | Defaults, settings, shortcuts or feature availability |
| Modified | `crates/shell_command_parser/src/shell_command_parser.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/sidebar/src/sidebar.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/sidebar/src/sidebar_tests.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/sqlez/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `crates/sqlez/src/migrations.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/sum_tree/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `crates/sum_tree/src/cursor.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/sum_tree/src/sum_tree.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/tab_switcher/src/tab_switcher.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/tab_switcher/src/tab_switcher_tests.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/terminal/src/terminal.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/terminal_view/src/terminal_element.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/terminal_view/src/terminal_view.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/text/src/text.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/theme_selector/src/icon_theme_selector.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/theme_selector/src/theme_selector.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/time_format/src/time_format.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/title_bar/src/plan_chip.rs` | Startup, UI, menus, window behavior or action registration |
| Modified | `crates/ui/src/components/button/toggle_button.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/util/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `crates/util/src/shell.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/util/src/util.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/vim/src/normal/search.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/vim/src/normal/yank.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/vim/src/vim.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/vim/src/visual.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/vim/test_data/test_builtin_marks.json` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/vim/test_data/test_change_sentence_object.json` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/vim/test_data/test_delete_paragraph.json` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/vim/test_data/test_delete_sentence_object.json` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/vim/test_data/test_digraph_insert_multicursor.json` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/vim/test_data/test_dot_repeat_registers.json` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/vim/test_data/test_increment_zero_leading_zeros.json` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/vim/test_data/test_marks.json` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/vim/test_data/test_paragraph_object_with_landing_positions_not_at_beginning_of_line.json` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/vim/test_data/test_period_mark.json` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/vim/test_data/test_space_only_ascii_eol.json` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/vim/test_data/test_visual_sentence_object.json` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/workspace/src/dock.rs` | Startup, UI, menus, window behavior or action registration |
| Modified | `crates/workspace/src/item.rs` | Startup, UI, menus, window behavior or action registration |
| Modified | `crates/workspace/src/pane.rs` | Startup, UI, menus, window behavior or action registration |
| Modified | `crates/workspace/src/persistence/model.rs` | Startup, UI, menus, window behavior or action registration |
| Modified | `crates/workspace/src/toast_layer.rs` | Startup, UI, menus, window behavior or action registration |
| Modified | `crates/workspace/src/workspace.rs` | Startup, UI, menus, window behavior or action registration |
| Modified | `crates/worktree/src/worktree.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/worktree/tests/integration/worktree_tests.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/zed/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `crates/zed/RELEASE_CHANNEL` | Startup, UI, menus, window behavior or action registration |
| Modified | `crates/zed/resources/windows/zed.iss` | Startup, UI, menus, window behavior or action registration |
| Modified | `crates/zed/src/main.rs` | Startup, UI, menus, window behavior or action registration |
| Modified | `crates/zed/src/visual_test_runner.rs` | Startup, UI, menus, window behavior or action registration |
| Modified | `crates/zed/src/zed.rs` | Startup, UI, menus, window behavior or action registration |
| Modified | `crates/zed_actions/src/lib.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `docs/AGENTS.md` | Other upstream change; effect on Ned needs manual review |
| Modified | `docs/src/account/plans-and-pricing.md` | Other upstream change; effect on Ned needs manual review |
| Modified | `docs/src/account/zed-hosted-models.md` | Other upstream change; effect on Ned needs manual review |
| Modified | `docs/src/ai/agent-panel.md` | AI or collaboration surface; verify it stays unavailable |
| Modified | `docs/src/ai/agent-profiles.md` | AI or collaboration surface; verify it stays unavailable |
| Modified | `docs/src/ai/agent-settings.md` | AI or collaboration surface; verify it stays unavailable |
| Modified | `docs/src/ai/privacy-and-security.md` | Other upstream change; effect on Ned needs manual review |
| Modified | `docs/src/ai/terminal-threads.md` | Other upstream change; effect on Ned needs manual review |
| Modified | `docs/src/ai/use-a-gateway.md` | Other upstream change; effect on Ned needs manual review |
| Modified | `docs/src/dev-containers.md` | Other upstream change; effect on Ned needs manual review |
| Modified | `docs/src/languages/java.md` | Other upstream change; effect on Ned needs manual review |
| Modified | `docs/src/languages/python.md` | Other upstream change; effect on Ned needs manual review |
| Modified | `docs/src/reference/all-settings.md` | Other upstream change; effect on Ned needs manual review |
| Modified | `script/bootstrap` | Dependencies, compilation, packaging or release behavior |
| Modified | `script/bootstrap.ps1` | Dependencies, compilation, packaging or release behavior |
| Modified | `script/bundle-windows.ps1` | Dependencies, compilation, packaging or release behavior |
| Modified | `script/check-todos` | Dependencies, compilation, packaging or release behavior |
| Deleted | `script/exit-ci-if-dev-drive-is-full.ps1` | Dependencies, compilation, packaging or release behavior |
| Modified | `script/github-community-pr-board.py` | Dependencies, compilation, packaging or release behavior |
| Deleted | `script/lib/blob-store.ps1` | Dependencies, compilation, packaging or release behavior |
| Deleted | `script/lib/squawk.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `script/licenses/zed-licenses.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `script/new-crate` | Dependencies, compilation, packaging or release behavior |
| Modified | `script/reset_db` | Dependencies, compilation, packaging or release behavior |
| Deleted | `script/seed-db` | Dependencies, compilation, packaging or release behavior |
| Deleted | `script/setup-dev-driver.ps1` | Dependencies, compilation, packaging or release behavior |
| Deleted | `script/squawk` | Dependencies, compilation, packaging or release behavior |
| Deleted | `script/upload-nightly.ps1` | Dependencies, compilation, packaging or release behavior |
| Modified | `tooling/xtask/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `tooling/xtask/src/tasks/gpui.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `tooling/xtask/src/tasks/gpui/crate_graph.rs` | Other upstream change; effect on Ned needs manual review |
| Added | `tooling/xtask/src/tasks/gpui/manifest.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `tooling/xtask/src/tasks/gpui/publish_plan.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `tooling/xtask/src/tasks/gpui/registry.rs` | Other upstream change; effect on Ned needs manual review |
| Added | `tooling/xtask/src/tasks/gpui/release.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `tooling/xtask/src/tasks/gpui/validation.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `tooling/xtask/src/tasks/gpui/validation/apache_licensed.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `tooling/xtask/src/tasks/gpui/validation/unique_publish_names.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `tooling/xtask/src/tasks/workflows.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `tooling/xtask/src/tasks/workflows/autofix_pr.rs` | Other upstream change; effect on Ned needs manual review |
| Added | `tooling/xtask/src/tasks/workflows/publish_gpui.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `tooling/xtask/src/tasks/workflows/run_tests.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `tooling/xtask/src/tasks/workflows/runners.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `tooling/xtask/src/tasks/workflows/steps.rs` | Other upstream change; effect on Ned needs manual review |

## AI, telemetry, startup and background-task candidates

- `Cargo.lock`
- `Cargo.toml`
- `assets/settings/default.json`
- `crates/acp_thread/src/acp_thread.rs`
- `crates/acp_thread/src/connection.rs`
- `crates/agent/Cargo.toml`
- `crates/agent/src/agent.rs`
- `crates/agent/src/tests/mod.rs`
- `crates/agent/src/thread.rs`
- `crates/agent_ui/src/agent_panel.rs`
- `crates/agent_ui/src/agent_ui.rs`
- `crates/agent_ui/src/conversation_view.rs`
- `crates/agent_ui/src/conversation_view/subagent_card.rs`
- `crates/agent_ui/src/conversation_view/thread_view.rs`
- `crates/agent_ui/src/model_selector.rs`
- `crates/agent_ui/src/profile_selector.rs`
- `crates/audio/src/audio_pipeline.rs`
- `crates/bedrock/src/capability_catalog.rs`
- `crates/bedrock/src/models.rs`
- `crates/call_hierarchy/src/call_hierarchy.rs`
- `crates/client/src/llm_token.rs`
- `crates/collab/src/db/queries/rooms.rs`
- `crates/collab/tests/integration/db_tests/db_tests.rs`
- `crates/collab/tests/integration/remote_editing_collaboration_tests.rs`
- `crates/dap/src/transport.rs`
- `crates/dev_container/src/devcontainer_manifest.rs`
- `crates/dev_container/src/lib.rs`
- `crates/editor/src/completions.rs`
- `crates/editor/src/element/header.rs`
- `crates/editor/src/inlays/inlay_hints.rs`
- `crates/editor/src/runnables.rs`
- `crates/file_finder/src/file_finder_tests.rs`
- `crates/fs/src/fs.rs`
- `crates/git/src/repository.rs`
- `crates/git_hosting_providers/src/providers/gitlab.rs`
- `crates/git_ui/Cargo.toml`
- `crates/git_ui/src/git_panel.rs`
- `crates/git_ui/src/solo_diff_view.rs`
- `crates/git_ui_core/src/worktree_picker.rs`
- `crates/gpui/examples/example_support/image_http.rs`
- `crates/gpui/examples/image/image.rs`
- `crates/gpui/examples/image_gallery.rs`
- `crates/gpui/src/randomized_element_tree.rs`
- `crates/gpui/src/svg_renderer.rs`
- `crates/gpui/src/text_system/line.rs`
- `crates/gpui/src/window.rs`
- `crates/gpui/test_fonts/make_test_color_font.py`
- `crates/gpui_macos/src/window.rs`
- `crates/gpui_web/src/window.rs`
- `crates/gpui_wgpu/Cargo.toml`
- `crates/gpui_wgpu/src/wgpu_atlas.rs`
- `crates/gpui_windows/src/system_notifications.rs`
- `crates/image_viewer/src/image_viewer.rs`
- `crates/language/src/buffer.rs`
- `crates/language/src/syntax_map/syntax_map_tests.rs`
- `crates/language_models/src/provider/bedrock.rs`
- `crates/language_models/src/provider/cloud.rs`
- `crates/language_models/src/provider/model_catalog_cache.rs`
- `crates/language_models/src/provider/opencode.rs`
- `crates/multi_buffer/src/multi_buffer_tests.rs`
- `crates/outline_panel/src/outline_panel.rs`
- `crates/project/src/git_store.rs`
- `crates/project/src/trusted_worktrees.rs`
- `crates/project/tests/integration/project_tests.rs`
- `crates/remote/src/transport/docker.rs`
- `crates/remote_server/src/server.rs`
- `crates/remote_server/src/tcp.rs`
- `crates/remote_server/tests/command.rs`
- `crates/sandbox/src/macos_seatbelt.rs`
- `crates/sandbox/src/sandbox.rs`
- `crates/sandbox_linux/src/dns.rs`
- `crates/search/src/buffer_search.rs`
- `crates/settings_content/src/agent.rs`
- `crates/settings_content/src/language_model.rs`
- `crates/settings_ui/src/page_data.rs`
- `crates/sidebar/src/sidebar.rs`
- `crates/vim/src/visual.rs`
- `crates/workspace/src/workspace.rs`
- `crates/worktree/tests/integration/worktree_tests.rs`
- `docs/src/account/plans-and-pricing.md`
- `docs/src/account/zed-hosted-models.md`
- `docs/src/ai/agent-panel.md`
- `docs/src/ai/agent-profiles.md`
- `docs/src/ai/agent-settings.md`
- `docs/src/ai/terminal-threads.md`
- `docs/src/ai/use-a-gateway.md`
- `docs/src/languages/java.md`
- `docs/src/languages/python.md`
- `docs/src/reference/all-settings.md`
- `tooling/xtask/src/tasks/gpui/manifest.rs`

## Network-related additions

- `Cargo.lock`
- `Cargo.toml`
- `crates/agent/src/agent.rs`
- `crates/agent/src/tests/mod.rs`
- `crates/bedrock/src/capability_catalog.rs`
- `crates/dev_container/src/devcontainer_manifest.rs`
- `crates/dev_container/src/lib.rs`
- `crates/file_finder/src/file_finder_tests.rs`
- `crates/git_hosting_providers/src/providers/gitlab.rs`
- `crates/gpui/examples/example_support/image_http.rs`
- `crates/gpui/examples/image/image.rs`
- `crates/gpui/examples/image_gallery.rs`
- `crates/gpui/src/svg_renderer.rs`
- `crates/gpui_wgpu/Cargo.toml`
- `crates/language_models/src/provider/bedrock.rs`
- `crates/language_models/src/provider/cloud.rs`
- `crates/language_models/src/provider/model_catalog_cache.rs`
- `crates/language_models/src/provider/opencode.rs`
- `crates/remote_server/src/server.rs`
- `crates/remote_server/src/tcp.rs`
- `crates/sandbox/src/sandbox.rs`
- `crates/sandbox_linux/src/dns.rs`
- `docs/src/account/plans-and-pricing.md`
- `docs/src/account/zed-hosted-models.md`
- `docs/src/ai/use-a-gateway.md`
- `docs/src/languages/java.md`
- `docs/src/languages/python.md`
- `tooling/xtask/src/tasks/gpui/manifest.rs`

## Required human review

- [ ] Review new startup hooks, background tasks, network endpoints, menus and command registrations.
- [ ] Confirm AI providers, agents and telemetry collectors remain disabled; review guard changes before refreshing hashes.
- [ ] Review Apple Silicon and Intel dependency audits, regression tests and development packages.
- [ ] Check Python kernel discovery and notebook open/save/data preservation.
- [ ] Review proxy-recorded startup traffic and benchmark artifacts; investigate unknown hosts or missing graphical checks.
- [ ] Confirm editor and remote-helper dependency trees still exclude call/audio, LiveKit and WebRTC implementations.
- [ ] Confirm signing remains manual and no upstream workflow can replace the fork with upstream binaries.
- [ ] Explicitly accept or remove every behavior change and document the decision in this PR; port any wanted upstream automation separately.
- [ ] After reviewing, manually run **Approve upstream candidate** on `main` with this PR number and its current full head SHA. Confirm the review checkbox. Approval expires on any new commit.
- [ ] Review the resulting Mac checks, then mark this draft ready and merge manually using a merge commit. No signed release is triggered by merging.
