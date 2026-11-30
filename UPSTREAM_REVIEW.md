# Upstream review: v1.30.2

Previous upstream reference: `58fea3d33581871a2dbf94344261bea918ec6c65`
Incoming stable release: [`v1.30.2`](https://github.com/zed-industries/zed/releases/tag/v1.30.2) (`610ea4b8de1c6e887f03563f067278002f41256e`)
[Upstream comparison](https://github.com/zed-industries/zed/compare/58fea3d33581871a2dbf94344261bea918ec6c65...610ea4b8de1c6e887f03563f067278002f41256e)

**Manual approval required for this exact candidate, including a clean merge.**

A clean merge only means Git found no textual conflicts. It can introduce new workflows, defaults, startup hooks or other behavior. Every path below needs review; passing checks or an empty keyword scan never grants approval.

Fork baseline for the actual changes: `fae804031162360135bccf43bdbc20be7e22b5ee`.

**Behavior preservation: unverified.** 0 actual changed paths require review; 0 incoming automation paths were withheld. A maintainer must explicitly accept or remove the changes before approving.

## Merge state

The merge was aborted. This draft PR contains only this report; no upstream source has been integrated.

Conflicting paths:

- `.github/workflows/after_release.yml`
- `.github/workflows/community_pr_board.yml`
- `.github/workflows/community_pr_board_refresh.yml`
- `.github/workflows/community_pr_cleanup.yml`
- `.github/workflows/deploy_collab.yml`
- `.github/workflows/release.yml`
- `.github/workflows/release_nightly.yml`
- `.github/workflows/run_bundling.yml`
- `.github/workflows/slack_notify_community_automation_failure.yml`
- `.github/workflows/triage_queue_board.yml`
- `.github/workflows/wezel.yml`
- `Cargo.lock`
- `Cargo.toml`
- `assets/keymaps/default-linux.json`
- `assets/keymaps/default-macos.json`
- `assets/settings/default.json`
- `crates/acp_thread/src/acp_thread.rs`
- `crates/acp_thread/src/compaction.rs`
- `crates/acp_thread/src/config_options.rs`
- `crates/acp_thread/src/connection.rs`
- `crates/acp_thread/src/content.rs`
- `crates/acp_thread/src/elicitation.rs`
- `crates/acp_thread/src/terminal.rs`
- `crates/agent/src/agent.rs`
- `crates/agent/src/sandboxing.rs`
- `crates/agent/src/tests/mod.rs`
- `crates/agent/src/thread.rs`
- `crates/agent/src/tools/ask_user_tool.rs`
- `crates/agent/src/tools/list_directory_tool.rs`
- `crates/agent/src/tools/read_file_tool.rs`
- `crates/agent/src/tools/tool_permissions.rs`
- `crates/agent_servers/src/acp.rs`
- `crates/agent_servers/src/acp/debug_log.rs`
- `crates/agent_servers/src/acp/runtime.rs`
- `crates/agent_servers/src/acp/session_updates.rs`
- `crates/agent_servers/src/acp/transport.rs`
- `crates/agent_servers/src/acp/v1.rs`
- `crates/agent_servers/src/acp/v2.rs`
- `crates/agent_ui/src/agent_ui.rs`
- `crates/agent_ui/src/config_options.rs`
- `crates/agent_ui/src/conversation_view.rs`
- `crates/agent_ui/src/conversation_view/elicitation.rs`
- `crates/agent_ui/src/conversation_view/subagent_card.rs`
- `crates/agent_ui/src/conversation_view/thread_view.rs`
- `crates/agent_ui/src/mention_set.rs`
- `crates/agent_ui/src/message_editor.rs`
- `crates/agent_ui/src/thread_metadata_store.rs`
- `crates/anthropic/src/anthropic.rs`
- `crates/anthropic/src/completion.rs`
- `crates/auto_update_ui/Cargo.toml`
- `crates/auto_update_ui/src/auto_update_ui.rs`
- `crates/bedrock/src/bedrock.rs`
- `crates/bedrock/src/models.rs`
- `crates/cli/Cargo.toml`
- `crates/client/src/telemetry.rs`
- `crates/copilot_chat/src/copilot_chat.rs`
- `crates/editor/src/hover_popover.rs`
- `crates/file_finder/src/file_finder.rs`
- `crates/fs/src/fake_git_repo.rs`
- `crates/fs/src/fs.rs`
- `crates/git/src/repository.rs`
- `crates/git_ui/Cargo.toml`
- `crates/git_ui/src/git_graph.rs`
- `crates/git_ui/src/git_panel.rs`
- `crates/git_ui/src/git_ui.rs`
- `crates/git_ui/src/repository_selector.rs`
- `crates/git_ui_core/src/worktree_picker.rs`
- `crates/google_ai/Cargo.toml`
- `crates/google_ai/src/completion.rs`
- `crates/google_ai/src/google_ai.rs`
- `crates/gpui/Cargo.toml`
- `crates/gpui/src/app.rs`
- `crates/gpui/src/element.rs`
- `crates/gpui/src/elements/animation.rs`
- `crates/gpui/src/elements/div.rs`
- `crates/gpui/src/platform/test/window.rs`
- `crates/gpui/src/randomized_element_tree.rs`
- `crates/gpui/src/scene.rs`
- `crates/gpui/src/svg_renderer.rs`
- `crates/gpui/src/taffy.rs`
- `crates/gpui/src/window.rs`
- `crates/gpui_apple/src/metal_renderer.rs`
- `crates/gpui_ios/src/ios/window.rs`
- `crates/gpui_linux/src/linux/platform.rs`
- `crates/gpui_linux/src/linux/wayland/client.rs`
- `crates/gpui_linux/src/linux/x11/client.rs`
- `crates/gpui_linux/src/linux/xdg_desktop_portal.rs`
- `crates/gpui_macos/src/window.rs`
- `crates/gpui_platform/benches/randomized_element_tree.rs`
- `crates/gpui_wgpu/src/shaders_subpixel.wgsl`
- `crates/gpui_wgpu/src/wgpu_renderer.rs`
- `crates/keymap_editor/src/keymap_editor.rs`
- `crates/language/src/buffer.rs`
- `crates/language_model/src/registry.rs`
- `crates/language_models/src/provider/bedrock.rs`
- `crates/language_models/src/provider/google.rs`
- `crates/language_models/src/provider/open_ai.rs`
- `crates/languages/src/lib.rs`
- `crates/livekit_client/Cargo.toml`
- `crates/multi_buffer/src/multi_buffer_tests.rs`
- `crates/notifications/Cargo.toml`
- `crates/onboarding/src/onboarding.rs`
- `crates/open_path_prompt/src/open_path_prompt.rs`
- `crates/open_path_prompt/src/open_path_prompt_tests.rs`
- `crates/openai_subscribed/src/openai_subscribed.rs`
- `crates/opencode/src/completion.rs`
- `crates/path/src/path_component.rs`
- `crates/picker_preview/src/picker_preview.rs`
- `crates/project/src/agent_server_store.rs`
- `crates/project/src/git_store.rs`
- `crates/project/src/lsp_command.rs`
- `crates/project/src/project.rs`
- `crates/project/src/search.rs`
- `crates/project_panel/src/project_panel.rs`
- `crates/remote/src/transport/ssh.rs`
- `crates/remote/src/transport/wsl.rs`
- `crates/remote_server/Cargo.toml`
- `crates/repl/src/notebook/notebook_ui.rs`
- `crates/repl/src/outputs.rs`
- `crates/sandbox/Cargo.toml`
- `crates/sandbox/src/macos_seatbelt.rs`
- `crates/sandbox/src/sandbox.rs`
- `crates/sandbox/src/wsl_sandbox_test_helper.rs`
- `crates/sandbox_linux/examples/end_to_end.rs`
- `crates/sandbox_linux/src/broker.rs`
- `crates/sandbox_linux/src/net.rs`
- `crates/sandbox_linux/src/policy.rs`
- `crates/sandbox_linux/src/sandbox_linux.rs`
- `crates/sandbox_linux/src/supervisor.rs`
- `crates/search/src/project_search.rs`
- `crates/search/src/search.rs`
- `crates/search/src/search_bar.rs`
- `crates/settings/src/keymap_file.rs`
- `crates/settings/src/settings.rs`
- `crates/settings_content/src/settings_content.rs`
- `crates/settings_ui/src/page_data.rs`
- `crates/settings_ui/src/pages.rs`
- `crates/settings_ui/src/pages/edit_prediction_provider_setup.rs`
- `crates/settings_ui/src/pages/skill_creator.rs`
- `crates/settings_ui/src/pages/skills_setup.rs`
- `crates/settings_ui/src/settings_ui.rs`
- `crates/sidebar/src/sidebar.rs`
- `crates/sidebar/src/sidebar_tests.rs`
- `crates/terminal/src/terminal.rs`
- `crates/terminal_view/src/terminal_view.rs`
- `crates/theme_extension/src/theme_extension.rs`
- `crates/title_bar/Cargo.toml`
- `crates/title_bar/src/title_bar.rs`
- `crates/ui/src/components/ai.rs`
- `crates/ui/src/components/context_menu.rs`
- `crates/workspace/src/multi_workspace.rs`
- `crates/workspace/src/notifications.rs`
- `crates/workspace/src/persistence.rs`
- `crates/worktree/src/worktree.rs`
- `crates/zed/Cargo.toml`
- `crates/zed/src/main.rs`
- `crates/zed/src/zed.rs`
- `crates/zed/src/zed/open_listener.rs`
- `docs/src/account/plans-and-pricing.md`
- `script/gpui-bench-compare`
- `script/test-wsl-sandbox.ps1`
- `tooling/compliance/Cargo.toml`
- `tooling/crates_io_client/Cargo.toml`
- `tooling/crates_io_client/src/real_crates_io_client.rs`
- `tooling/crates_io_client/src/simulated_crates_io_client.rs`
- `tooling/crates_io_client/src/tests.rs`
- `tooling/crates_io_client/src/types.rs`
- `tooling/xtask/src/tasks/wsl_sandbox_tests.rs`

## Incoming automation held out of the candidate

No automation was imported into the candidate. Review the incoming automation paths below even if the merge conflicted.

## Actual changes to Ned requiring approval

No application changes were integrated; approval is still required once a candidate is resolved.

## All incoming upstream changes and potential behavior impact

| Change | Path | Potential effect requiring review |
| --- | --- | --- |
| Modified | `.github/workflows/run_tests.yml` | GitHub automation, permissions, checks or publication |
| Modified | `Cargo.lock` | Dependencies, compilation, packaging or release behavior |
| Modified | `Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `Dockerfile-collab` | AI or collaboration surface; verify it stays unavailable |
| Added | `assets/icons/attach.svg` | Application assets, themes or branding |
| Added | `assets/icons/book_copy.svg` | Application assets, themes or branding |
| Added | `assets/icons/database_zap.svg` | Application assets, themes or branding |
| Deleted | `assets/icons/fast_forward_ultrafast.svg` | Application assets, themes or branding |
| Added | `assets/icons/indicator.svg` | Application assets, themes or branding |
| Added | `assets/icons/text_snippet.svg` | Application assets, themes or branding |
| Added | `assets/icons/tool_copy.svg` | Application assets, themes or branding |
| Added | `assets/icons/tool_notification.svg` | Application assets, themes or branding |
| Added | `assets/icons/triangle_right.svg` | Application assets, themes or branding |
| Modified | `assets/keymaps/default-linux.json` | Defaults, settings, shortcuts or feature availability |
| Modified | `assets/keymaps/default-macos.json` | Defaults, settings, shortcuts or feature availability |
| Modified | `assets/keymaps/default-windows.json` | Defaults, settings, shortcuts or feature availability |
| Modified | `assets/settings/default.json` | Defaults, settings, shortcuts or feature availability |
| Modified | `crates/acp_thread/src/acp_thread.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/acp_thread/src/compaction.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/acp_thread/src/config_options.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/acp_thread/src/connection.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/acp_thread/src/content.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/acp_thread/src/diff/patch.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/acp_thread/src/elicitation.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/acp_thread/src/mention.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/acp_thread/src/terminal.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/action_log/src/action_log.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/agent/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `crates/agent/src/agent.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent/src/db.rs` | AI or collaboration surface; verify it stays unavailable |
| Deleted | `crates/agent/src/global_skills.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent/src/sandboxing.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent/src/templates.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent/src/templates/system_prompt.hbs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent/src/tests/mod.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent/src/thread.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent/src/tools/ask_user_tool.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent/src/tools/context_server_registry.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent/src/tools/copy_path_tool.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent/src/tools/create_directory_tool.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent/src/tools/delete_path_tool.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent/src/tools/edit_session.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent/src/tools/evals/edit_file.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent/src/tools/evals/terminal_tool.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent/src/tools/evals/write_file.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent/src/tools/grep_tool.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent/src/tools/list_directory_tool.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent/src/tools/move_path_tool.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent/src/tools/read_file_tool.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent/src/tools/symbol_locator.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent/src/tools/terminal_tool.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent/src/tools/tool_permissions.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent_servers/src/acp.rs` | AI or collaboration surface; verify it stays unavailable |
| Deleted | `crates/agent_servers/src/acp/auth_status.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent_servers/src/acp/debug_log.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent_servers/src/acp/runtime.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent_servers/src/acp/session_updates.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent_servers/src/acp/transport.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent_servers/src/acp/v1.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent_servers/src/acp/v2.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent_servers/src/e2e_tests.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent_settings/src/agent_settings.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent_skills/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `crates/agent_skills/agent_skills.rs` | AI or collaboration surface; verify it stays unavailable |
| Deleted | `crates/agent_skills/global_skill_paths.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent_ui/src/agent_configuration/configure_context_server_modal.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent_ui/src/agent_diff.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent_ui/src/agent_panel.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent_ui/src/agent_ui.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent_ui/src/completion_provider.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent_ui/src/config_options.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent_ui/src/conversation_view.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent_ui/src/conversation_view/elicitation.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent_ui/src/conversation_view/subagent_card.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent_ui/src/conversation_view/thread_view.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent_ui/src/mention_set.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent_ui/src/message_editor.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent_ui/src/profile_selector.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent_ui/src/terminal_thread_metadata_store.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent_ui/src/test_support.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent_ui/src/thread_metadata_store.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent_ui/src/threads_archive_view.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent_ui/src/ui.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent_ui/src/ui/mention_crease.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/agent_ui/src/ui/session_notice.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/anthropic/src/anthropic.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/anthropic/src/completion.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/audio/src/audio.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/audio/src/audio_pipeline/rodio_ext.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/bedrock/src/bedrock.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/bedrock/src/models.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/buffer_diff/src/buffer_diff.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/call/src/call_impl/room.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/cli/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `crates/cli/src/main.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/clock/src/system_clock.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/collab/src/db/queries/rooms.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/collab/tests/integration/integration_tests.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/collab/tests/integration/remote_editing_collaboration_tests.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/collab_ui/src/collab_panel.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/collab_ui/src/collab_panel/channel_modal.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/command_palette/src/command_palette.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/component/src/component.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/component/src/component_layout.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/context_server/src/client.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/context_server/src/listener.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/context_server/src/types.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/copilot/src/copilot.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/copilot/src/copilot_edit_prediction_delegate.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/copilot_chat/src/copilot_chat.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/copilot_chat/src/model.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/dap/src/adapters.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/dap/src/dap.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/dap_adapters/src/go.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/debugger_ui/src/debugger_panel.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/debugger_ui/src/dropdown_menus.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/debugger_ui/src/new_process_modal.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/debugger_ui/src/session/running.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/debugger_ui/src/session/running/variable_list.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/dev_container/src/devcontainer_api.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/dev_container/src/devcontainer_manifest.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/diagnostics/src/diagnostics.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/docs_preprocessor/src/ai_discovery.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/docs_preprocessor/src/main.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/edit_prediction/src/edit_prediction.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/edit_prediction/src/example_spec.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/edit_prediction/src/mercury.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/edit_prediction/src/open_ai_compatible.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/edit_prediction_cli/src/anthropic_client.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/edit_prediction_cli/src/filter_languages.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/edit_prediction_cli/src/format_prompt.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/edit_prediction_cli/src/load_project.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/edit_prediction_cli/src/main.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/edit_prediction_cli/src/openai_client.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/edit_prediction_cli/src/predict.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/edit_prediction_cli/src/qa.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/edit_prediction_cli/src/reorder_patch.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/edit_prediction_cli/src/repair.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/edit_prediction_cli/src/synthesize.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/edit_prediction_cli/src/word_diff.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/edit_prediction_context/src/edit_prediction_context.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/edit_prediction_context/src/fake_definition_lsp.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/edit_prediction_metrics/src/kept_rate.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/edit_prediction_ui/src/rate_prediction_modal.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/editor/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `crates/editor/src/code_context_menus.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/editor/src/completions.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/editor/src/config.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/editor/src/display_map.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/editor/src/display_map/block_map.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/editor/src/display_map/tab_map.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/editor/src/edit_prediction.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/editor/src/edit_prediction_tests.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/editor/src/editor.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/editor/src/editor_tests.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/editor/src/element.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/editor/src/element/mouse.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/editor/src/emmet_ext.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/editor/src/git.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/editor/src/hover_links.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/editor/src/hover_popover.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/editor/src/indent_guides.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/editor/src/inlays.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/editor/src/input.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/editor/src/items.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/editor/src/rewrap.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/editor/src/scroll.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/editor/src/scroll/autoscroll.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/editor/src/selection.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/editor/src/split_editor_view.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/editor/src/test.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/editor/src/test/editor_test_context.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/eval_cli/Dockerfile` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/eval_cli/src/main.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/eval_cli/zed_eval/source.py` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/extension_host/src/extension_store_test.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/extension_host/src/wasm_host.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/extensions_ui/src/components/extension_card.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/extensions_ui/src/extension_suggestions.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/extensions_ui/src/extensions_ui.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/feedback/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `crates/fs/src/fake_git_repo.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/fs/src/fs.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/fs/tests/integration/fs_tests.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/fs_benchmarks/src/main.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/fuzzy_nucleo/src/fuzzy_nucleo.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/git/src/repository.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/git_hosting_providers/src/providers/azure.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/git_ui/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `crates/git_ui/src/branch_picker.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/git_ui/src/clone.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/git_ui/src/git_graph.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/git_ui/src/git_panel.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/git_ui/src/git_picker.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/git_ui/src/git_ui.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/git_ui/src/project_diff.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/git_ui/src/remote_output.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/git_ui/src/repository_selector.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/git_ui_core/src/git_ui_core.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/git_ui_core/src/worktree_labels.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/git_ui_core/src/worktree_picker.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/git_ui_core/src/worktree_service.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/google_ai/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `crates/google_ai/src/completion.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/google_ai/src/google_ai.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Deleted | `crates/gpui/examples/native_view.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/examples/native_view_appkit_field.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui/src/app.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui/src/element.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui/src/elements/animation.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui/src/elements/div.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui/src/elements/list.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui/src/geometry.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui/src/key_dispatch.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui/src/keymap/context.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui/src/platform.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui/src/platform/test/window.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui/src/randomized_element_tree.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui/src/scene.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui/src/svg_renderer.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui/src/taffy.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui/src/text_system.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui/src/text_system/line.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui/src/text_system/line_layout.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui/src/text_system/line_wrapper.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui/src/window.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/src/window/native_view.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui/tests/eq_hash.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui_apple/src/metal_renderer.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui_apple/src/shaders.metal` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui_ios/src/ios/window.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui_linux/src/linux/dispatcher.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui_linux/src/linux/platform.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui_linux/src/linux/wayland/client.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui_linux/src/linux/x11/client.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui_linux/src/linux/x11/clipboard.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui_linux/src/linux/x11/window.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui_linux/src/linux/xdg_desktop_portal.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui_macos/src/window.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/gpui_macos/src/window/native_views.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui_macros/src/derive_inspector_reflection.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui_platform/benches/randomized_element_tree.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui_util/src/lib.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui_web/src/events.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui_web/src/viewport.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui_web/src/window.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui_wgpu/src/shaders_subpixel.wgsl` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui_wgpu/src/wgpu_context.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui_wgpu/src/wgpu_renderer.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui_windows/src/clipboard.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui_windows/src/direct_write.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui_windows/src/directx_renderer.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/gpui_windows/src/platform.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/grammars/src/tsx/highlights.scm` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/grammars/src/typescript/highlights.scm` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/html_to_markdown/src/html_element.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/http_client/src/http_client.rs` | Privacy, networking, background work or updates |
| Modified | `crates/http_client_tls/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `crates/http_proxy/src/allowlist.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/http_proxy/src/proxy/connection.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/icons/src/icons.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/inspector_ui/src/div_inspector.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/install_cli/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `crates/keymap_editor/src/action_completion_provider.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/language/src/buffer.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/language/src/buffer/row_chunk.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/language/src/buffer_tests.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/language/src/language.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/language/src/language_registry.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/language/src/language_settings.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/language/src/modeline.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/language/src/proto.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/language/src/text_diff.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/language_core/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `crates/language_core/src/toolchain.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/language_extension/src/extension_lsp_adapter.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/language_model/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `crates/language_model/src/fake_provider.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/language_model/src/language_model.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/language_model_core/src/chat_completion.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/language_model_core/src/request.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/language_models/src/provider/anthropic.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/language_models/src/provider/anthropic_compatible.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/language_models/src/provider/bedrock.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/language_models/src/provider/cloud.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/language_models/src/provider/deepseek.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/language_models/src/provider/google.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/language_models/src/provider/llama_cpp.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/language_models/src/provider/lmstudio.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/language_models/src/provider/mistral.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/language_models/src/provider/open_ai.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/language_models/src/provider/open_router.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/language_models_cloud/src/language_models_cloud.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/languages/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `crates/languages/src/c.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/languages/src/lib.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/languages/src/python.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/languages/src/rust.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/languages/src/typescript.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/languages/src/vtsls.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/livekit_client/src/record.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/lmstudio/src/lmstudio.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/lsp/src/input_handler.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/lsp/src/lsp.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/markdown/src/html/html_minifier.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/markdown/src/markdown.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/markdown/src/mermaid.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/markdown/src/parser.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/markdown_preview/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `crates/markdown_preview/src/markdown_preview_view.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/menu/src/menu.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/migrator/src/migrations.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/migrator/src/migrator.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/mistral/src/mistral.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/multi_buffer/src/anchor.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/multi_buffer/src/multi_buffer.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/multi_buffer/src/multi_buffer_tests.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/notifications/src/status_toast.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/ollama/src/ollama.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/onboarding/src/theme_preview.rs` | Startup, UI, menus, window behavior or action registration |
| Modified | `crates/open_ai/src/completion.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/open_ai/src/open_ai.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/open_path_prompt/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `crates/open_path_prompt/src/open_path_prompt.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/open_path_prompt/src/open_path_prompt_tests.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/open_router/src/open_router.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/openai_subscribed/src/openai_subscribed.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/opencode/src/completion.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/outline_panel/src/outline_panel.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/path/src/abs_path.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/path/src/path_component.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/paths/src/paths.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/picker_preview/src/picker_preview.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/platform_title_bar/src/platforms/platform_linux.rs` | Startup, UI, menus, window behavior or action registration |
| Modified | `crates/project/src/agent_server_store.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/project/src/buffer_store.rs` | Editing, files, LSP, completion or search behavior |
| Added | `crates/project/src/connection_manager.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/project/src/context_server_store.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/project/src/debugger/breakpoint_store.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/project/src/debugger/dap_command.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/project/src/debugger/dap_store.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/project/src/debugger/locators/go.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/project/src/debugger/session.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/project/src/environment.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/project/src/git_store.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/project/src/git_store/pending_op.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/project/src/image_store.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/project/src/lsp_command.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/project/src/lsp_command/signature_help.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/project/src/lsp_store.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/project/src/lsp_store/lsp_ext_command.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/project/src/project.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/project/src/project_search.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/project/src/search.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/project/src/terminals.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/project/src/worktree_store.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/project/tests/integration/dynamic_registration.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/project/tests/integration/git_store.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/project/tests/integration/project_tests.rs` | Editing, files, LSP, completion or search behavior |
| Modified | `crates/project_panel/src/project_panel.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/project_panel/src/project_panel_tests.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/project_symbols/src/project_symbols.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/prompt_store/src/prompt_store.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/prompt_store/src/prompts.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/proto/proto/ai.proto` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/proto/proto/call.proto` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/proto/proto/lsp.proto` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/proto/proto/worktree.proto` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/proto/proto/zed.proto` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/proto/src/proto.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/proxy_handshake/src/proxy_handshake.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/recent_projects/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `crates/recent_projects/src/recent_projects.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/recent_projects/src/remote_servers.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/remote/src/transport/ssh.rs` | Privacy, networking, background work or updates |
| Modified | `crates/remote/src/transport/wsl.rs` | Privacy, networking, background work or updates |
| Modified | `crates/remote_connection/src/remote_connection.rs` | Privacy, networking, background work or updates |
| Modified | `crates/remote_server/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Deleted | `crates/remote_server/src/global_skills.rs` | Privacy, networking, background work or updates |
| Modified | `crates/remote_server/src/headless_project.rs` | Privacy, networking, background work or updates |
| Modified | `crates/remote_server/src/remote_editing_tests.rs` | Privacy, networking, background work or updates |
| Modified | `crates/remote_server/src/server.rs` | Privacy, networking, background work or updates |
| Modified | `crates/repl/src/components/kernel_options.rs` | Notebook data, execution, kernels or completion |
| Modified | `crates/repl/src/notebook/notebook_ui.rs` | Notebook data, execution, kernels or completion |
| Modified | `crates/repl/src/outputs.rs` | Notebook data, execution, kernels or completion |
| Modified | `crates/repl/src/outputs/table.rs` | Notebook data, execution, kernels or completion |
| Modified | `crates/repl/src/outputs/user_error.rs` | Notebook data, execution, kernels or completion |
| Modified | `crates/repl/src/repl_editor.rs` | Notebook data, execution, kernels or completion |
| Modified | `crates/repl/src/repl_sessions_ui.rs` | Notebook data, execution, kernels or completion |
| Modified | `crates/rope/src/rope.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/sandbox/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `crates/sandbox/README.md` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/sandbox/src/linux_bubblewrap.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/sandbox/src/macos_seatbelt.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/sandbox/src/sandbox.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/sandbox/src/util.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/sandbox/src/util/canonical_path.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/sandbox/src/util/host_filesystem_location.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/sandbox/src/windows_psec.rs` | Other upstream change; effect on Ned needs manual review |
| Added | `crates/sandbox/src/windows_wsl.rs` | Other upstream change; effect on Ned needs manual review |
| Added | `crates/sandbox/src/wsl_sandbox_test_helper.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/sandbox_linux/examples/end_to_end.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/sandbox_linux/src/broker.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/sandbox_linux/src/net.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/sandbox_linux/src/policy.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/sandbox_linux/src/sandbox_linux.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/sandbox_linux/src/supervisor.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/scheduler/src/tests.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/search/src/buffer_search.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/search/src/project_search.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/search/src/search.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/search/src/search_bar.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/search/src/text_finder.rs` | Other upstream change; effect on Ned needs manual review |
| Added | `crates/settings/src/editable_setting_control.rs` | Defaults, settings, shortcuts or feature availability |
| Modified | `crates/settings/src/editorconfig_store.rs` | Defaults, settings, shortcuts or feature availability |
| Modified | `crates/settings/src/granted_write_path.rs` | Defaults, settings, shortcuts or feature availability |
| Modified | `crates/settings/src/keymap_file.rs` | Defaults, settings, shortcuts or feature availability |
| Modified | `crates/settings/src/settings.rs` | Defaults, settings, shortcuts or feature availability |
| Modified | `crates/settings_content/src/agent.rs` | Defaults, settings, shortcuts or feature availability |
| Modified | `crates/settings_content/src/language.rs` | Defaults, settings, shortcuts or feature availability |
| Modified | `crates/settings_content/src/merge_from.rs` | Defaults, settings, shortcuts or feature availability |
| Modified | `crates/settings_content/src/settings_content.rs` | Defaults, settings, shortcuts or feature availability |
| Modified | `crates/settings_json/src/settings_json.rs` | Defaults, settings, shortcuts or feature availability |
| Modified | `crates/settings_profile_selector/src/settings_profile_selector.rs` | Defaults, settings, shortcuts or feature availability |
| Modified | `crates/settings_ui/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `crates/settings_ui/src/pages.rs` | Defaults, settings, shortcuts or feature availability |
| Modified | `crates/settings_ui/src/pages/external_agents_page.rs` | Defaults, settings, shortcuts or feature availability |
| Modified | `crates/settings_ui/src/pages/sandbox_settings.rs` | Defaults, settings, shortcuts or feature availability |
| Modified | `crates/settings_ui/src/pages/skill_creator.rs` | Defaults, settings, shortcuts or feature availability |
| Modified | `crates/settings_ui/src/pages/skills_setup.rs` | Defaults, settings, shortcuts or feature availability |
| Modified | `crates/settings_ui/src/settings_ui.rs` | Defaults, settings, shortcuts or feature availability |
| Modified | `crates/shell_command_parser/src/shell_command_parser.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/sidebar/src/sidebar.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/sidebar/src/sidebar_tests.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/sidebar/src/thread_switcher.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/snippet_provider/src/lib.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/sqlez/src/bindable.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/sqlez/src/connection.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/sum_tree/src/sum_tree.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/tabular_data_preview/src/settings.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/tabular_data_preview/src/table_view.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/tabular_data_preview/src/types/coordinates.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/task/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Added | `crates/task/src/static_source.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/task/src/task.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/tasks_ui/src/modal.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/terminal/src/alacritty/hyperlinks.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/terminal/src/terminal.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/terminal_view/src/persistence.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/terminal_view/src/terminal_element.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/terminal_view/src/terminal_panel.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/terminal_view/src/terminal_view.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/text/src/anchor.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/text/src/network.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/text/src/selection.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/text/src/text.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/theme/src/icon_theme.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/theme/src/scale.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/theme_extension/src/theme_extension.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/theme_importer/src/main.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/title_bar/src/title_bar.rs` | Startup, UI, menus, window behavior or action registration |
| Modified | `crates/toolchain_selector/src/toolchain_selector.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/ui/src/components/ai/ai_setting_item.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/ui/src/components/ai/thread_item.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/ui/src/components/banner.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/ui/src/components/button/button_like.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/ui/src/components/button/button_link.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/ui/src/components/button/copy_button.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/ui/src/components/callout.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/ui/src/components/chip.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/ui/src/components/collab/collab_notification.rs` | AI or collaboration surface; verify it stays unavailable |
| Modified | `crates/ui/src/components/context_menu.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/ui/src/components/data_table/tests.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/ui/src/components/diff_stat.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/ui/src/components/dropdown_menu.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/ui/src/components/label/loading_label.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/ui/src/components/label/spinner_label.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/ui/src/components/list/list_bullet_item.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/ui/src/components/modal.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/ui/src/components/notification/announcement_toast.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/ui/src/components/redistributable_columns.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/ui/src/components/tooltip.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/ui/src/components/tree_view_item.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/ui/src/styles/animation.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/ui/src/traits/toggleable.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/ui/src/utils/format_distance.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/ui_input/src/input_field.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/util/src/fs.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/util/src/markdown.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/util/src/path_list.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/util/src/paths.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/util/src/util.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/util_macros/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `crates/util_macros/src/util_macros.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/vim/src/command.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/vim/src/normal.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/vim/src/normal/increment.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/vim/src/normal/paste.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/vim/src/normal/search.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/vim/src/object.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/vim/src/state.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/vim/src/surrounds.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/vim/src/vim.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `crates/vim/test_data/test_star_hash_under_cursor.json` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/vim/test_data/test_visual_star_hash.json` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/web_search/src/web_search.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/workspace/src/dock.rs` | Startup, UI, menus, window behavior or action registration |
| Modified | `crates/workspace/src/item.rs` | Startup, UI, menus, window behavior or action registration |
| Modified | `crates/workspace/src/multi_workspace.rs` | Startup, UI, menus, window behavior or action registration |
| Modified | `crates/workspace/src/multi_workspace_tests.rs` | Startup, UI, menus, window behavior or action registration |
| Modified | `crates/workspace/src/notifications.rs` | Startup, UI, menus, window behavior or action registration |
| Modified | `crates/workspace/src/pane.rs` | Startup, UI, menus, window behavior or action registration |
| Modified | `crates/workspace/src/pane_group.rs` | Startup, UI, menus, window behavior or action registration |
| Modified | `crates/workspace/src/persistence.rs` | Startup, UI, menus, window behavior or action registration |
| Modified | `crates/workspace/src/persistence/model.rs` | Startup, UI, menus, window behavior or action registration |
| Modified | `crates/workspace/src/status_bar.rs` | Startup, UI, menus, window behavior or action registration |
| Modified | `crates/workspace/src/theme_preview.rs` | Startup, UI, menus, window behavior or action registration |
| Modified | `crates/workspace/src/toast_layer.rs` | Startup, UI, menus, window behavior or action registration |
| Modified | `crates/workspace/src/toolbar.rs` | Startup, UI, menus, window behavior or action registration |
| Modified | `crates/workspace/src/workspace.rs` | Startup, UI, menus, window behavior or action registration |
| Modified | `crates/workspace/src/workspace_error.rs` | Startup, UI, menus, window behavior or action registration |
| Modified | `crates/worktree/src/worktree.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/worktree/tests/integration/worktree_tests.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/zed/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `crates/zed/RELEASE_CHANNEL` | Startup, UI, menus, window behavior or action registration |
| Modified | `crates/zed/src/main.rs` | Startup, UI, menus, window behavior or action registration |
| Modified | `crates/zed/src/zed.rs` | Startup, UI, menus, window behavior or action registration |
| Modified | `crates/zed/src/zed/open_listener.rs` | Startup, UI, menus, window behavior or action registration |
| Modified | `crates/zed/src/zed/quick_action_bar/repl_menu.rs` | Startup, UI, menus, window behavior or action registration |
| Modified | `crates/zed/src/zed/telemetry_log.rs` | Startup, UI, menus, window behavior or action registration |
| Modified | `crates/zed_actions/src/lib.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/zed_credentials_provider/src/zed_credentials_provider.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/zeta_prompt/src/hashed_regions.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/zeta_prompt/src/multi_region.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/zeta_prompt/src/udiff.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/zeta_prompt/src/zeta_prompt.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/zlog/src/filter.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `crates/zlog/src/zlog.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `docs/src/account/plans-and-pricing.md` | Other upstream change; effect on Ned needs manual review |
| Modified | `docs/src/account/zed-hosted-models.md` | Other upstream change; effect on Ned needs manual review |
| Modified | `docs/src/ai/external-agents.md` | AI or collaboration surface; verify it stays unavailable |
| Modified | `docs/src/ai/sandboxing.md` | Other upstream change; effect on Ned needs manual review |
| Modified | `docs/src/ai/skills.md` | Other upstream change; effect on Ned needs manual review |
| Modified | `flake.lock` | Other upstream change; effect on Ned needs manual review |
| Modified | `rust-toolchain.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `script/gpui-bench-compare` | Dependencies, compilation, packaging or release behavior |
| Added | `script/test-wsl-sandbox.ps1` | Dependencies, compilation, packaging or release behavior |
| Modified | `tooling/compliance/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `tooling/compliance/src/git.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `tooling/compliance/src/github.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `tooling/crates_io_client/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `tooling/crates_io_client/src/real_crates_io_client.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `tooling/crates_io_client/src/simulated_crates_io_client.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `tooling/crates_io_client/src/tests.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `tooling/crates_io_client/src/types.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `tooling/xtask/Cargo.toml` | Dependencies, compilation, packaging or release behavior |
| Modified | `tooling/xtask/src/main.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `tooling/xtask/src/tasks.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `tooling/xtask/src/tasks/gpui.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `tooling/xtask/src/tasks/gpui/publish_plan.rs` | Other upstream change; effect on Ned needs manual review |
| Deleted | `tooling/xtask/src/tasks/gpui/registry.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `tooling/xtask/src/tasks/workflows/run_tests.rs` | Other upstream change; effect on Ned needs manual review |
| Modified | `tooling/xtask/src/tasks/workflows/steps.rs` | Other upstream change; effect on Ned needs manual review |
| Added | `tooling/xtask/src/tasks/wsl_sandbox_tests.rs` | Other upstream change; effect on Ned needs manual review |

## AI, telemetry, startup and background-task candidates

- `Cargo.lock`
- `Cargo.toml`
- `assets/icons/attach.svg`
- `assets/icons/book_copy.svg`
- `assets/icons/database_zap.svg`
- `assets/icons/indicator.svg`
- `assets/icons/text_snippet.svg`
- `assets/icons/tool_copy.svg`
- `assets/icons/tool_notification.svg`
- `assets/icons/triangle_right.svg`
- `crates/acp_thread/src/acp_thread.rs`
- `crates/acp_thread/src/connection.rs`
- `crates/acp_thread/src/terminal.rs`
- `crates/agent/src/templates/system_prompt.hbs`
- `crates/agent/src/thread.rs`
- `crates/agent/src/tools/ask_user_tool.rs`
- `crates/agent/src/tools/context_server_registry.rs`
- `crates/agent/src/tools/copy_path_tool.rs`
- `crates/agent/src/tools/create_directory_tool.rs`
- `crates/agent/src/tools/delete_path_tool.rs`
- `crates/agent/src/tools/list_directory_tool.rs`
- `crates/agent/src/tools/move_path_tool.rs`
- `crates/agent/src/tools/read_file_tool.rs`
- `crates/agent/src/tools/terminal_tool.rs`
- `crates/agent/src/tools/tool_permissions.rs`
- `crates/agent_servers/src/acp.rs`
- `crates/agent_servers/src/acp/transport.rs`
- `crates/agent_servers/src/acp/v1.rs`
- `crates/agent_servers/src/acp/v2.rs`
- `crates/agent_settings/src/agent_settings.rs`
- `crates/agent_ui/src/agent_panel.rs`
- `crates/agent_ui/src/config_options.rs`
- `crates/agent_ui/src/conversation_view.rs`
- `crates/agent_ui/src/conversation_view/elicitation.rs`
- `crates/agent_ui/src/conversation_view/subagent_card.rs`
- `crates/agent_ui/src/conversation_view/thread_view.rs`
- `crates/agent_ui/src/profile_selector.rs`
- `crates/agent_ui/src/test_support.rs`
- `crates/agent_ui/src/thread_metadata_store.rs`
- `crates/agent_ui/src/threads_archive_view.rs`
- `crates/agent_ui/src/ui/mention_crease.rs`
- `crates/anthropic/src/anthropic.rs`
- `crates/anthropic/src/completion.rs`
- `crates/collab/tests/integration/integration_tests.rs`
- `crates/copilot/src/copilot.rs`
- `crates/edit_prediction/src/open_ai_compatible.rs`
- `crates/edit_prediction_cli/src/format_prompt.rs`
- `crates/eval_cli/src/main.rs`
- `crates/fs/src/fs.rs`
- `crates/fs/tests/integration/fs_tests.rs`
- `crates/git_ui/src/git_ui.rs`
- `crates/git_ui/src/project_diff.rs`
- `crates/git_ui/src/remote_output.rs`
- `crates/gpui/src/elements/animation.rs`
- `crates/gpui/src/platform/test/window.rs`
- `crates/gpui/src/scene.rs`
- `crates/gpui/src/svg_renderer.rs`
- `crates/gpui/src/window.rs`
- `crates/language/src/buffer.rs`
- `crates/language_models/src/provider/bedrock.rs`
- `crates/language_models/src/provider/google.rs`
- `crates/language_models_cloud/src/language_models_cloud.rs`
- `crates/migrator/src/migrations.rs`
- `crates/migrator/src/migrator.rs`
- `crates/multi_buffer/src/multi_buffer.rs`
- `crates/paths/src/paths.rs`
- `crates/project/src/agent_server_store.rs`
- `crates/project/src/connection_manager.rs`
- `crates/project/src/git_store.rs`
- `crates/remote_server/src/remote_editing_tests.rs`
- `crates/sandbox/Cargo.toml`
- `crates/sandbox/src/linux_bubblewrap.rs`
- `crates/sandbox/src/sandbox.rs`
- `crates/sandbox/src/windows_wsl.rs`
- `crates/sandbox/src/wsl_sandbox_test_helper.rs`
- `crates/settings_content/src/language.rs`
- `crates/settings_ui/src/pages/skill_creator.rs`
- `crates/sidebar/src/sidebar.rs`
- `crates/sidebar/src/sidebar_tests.rs`
- `crates/task/src/static_source.rs`
- `crates/toolchain_selector/src/toolchain_selector.rs`
- `crates/ui/src/components/button/button_link.rs`
- `crates/workspace/src/dock.rs`
- `crates/workspace/src/workspace.rs`
- `crates/zed/src/zed/open_listener.rs`
- `docs/src/account/plans-and-pricing.md`
- `docs/src/account/zed-hosted-models.md`
- `docs/src/ai/sandboxing.md`
- `script/test-wsl-sandbox.ps1`
- `tooling/xtask/src/tasks/wsl_sandbox_tests.rs`

## Network-related additions

- `Cargo.lock`
- `Cargo.toml`
- `assets/icons/attach.svg`
- `assets/icons/book_copy.svg`
- `assets/icons/database_zap.svg`
- `assets/icons/indicator.svg`
- `assets/icons/text_snippet.svg`
- `assets/icons/tool_copy.svg`
- `assets/icons/tool_notification.svg`
- `assets/icons/triangle_right.svg`
- `crates/agent/src/templates/system_prompt.hbs`
- `crates/anthropic/src/anthropic.rs`
- `crates/anthropic/src/completion.rs`
- `crates/git_ui/src/remote_output.rs`
- `crates/gpui/src/svg_renderer.rs`
- `crates/language_models/src/provider/google.rs`
- `crates/project/src/agent_server_store.rs`
- `crates/sandbox/src/windows_wsl.rs`
- `crates/ui/src/components/button/button_link.rs`
- `docs/src/account/plans-and-pricing.md`
- `script/test-wsl-sandbox.ps1`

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
