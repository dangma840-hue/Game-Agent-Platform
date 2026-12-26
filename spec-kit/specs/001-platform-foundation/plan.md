# PLAN-001 — Platform Foundation

## Implementation approach
Chưa khóa framework/ngôn ngữ trước P0. Claude phải khảo sát yêu cầu Windows desktop, capture/input, process isolation và năng lực máy rồi đề xuất ADR so sánh ít nhất hai lựa chọn khả thi.

## Logical components
1. Desktop Shell — cửa sổ chính, navigation, settings.
2. Agent Registry — manifest, discovery, version/compatibility.
3. Agent Manager — lifecycle and commands.
4. Agent Runtime Host — process/session isolation.
5. Capability Broker — quyền capture, input, filesystem/config.
6. Scheduler — single/multi-agent admission control.
7. Observability — logs, metrics, health, session history.
8. Local Store — profiles and metadata.
9. Emergency Controller — global kill switch.

## Interfaces (conceptual)
- `IAgent`: initialize, start, pause, resume, stop, health, dispose.
- `IGameAdapter`: attach, detect_state, observe, execute_supported_action, detach.
- `IPerceptionProvider`: capture, infer_state, confidence.
- `IInputProvider`: send_allowed_input, release_all_inputs.
- `IAgentStore`: list, load_profile, save_profile, append_session_result.
- `IResourceProvider`: estimate, reserve, release.
- `IEmergencyStop`: trigger, reset_with_explicit_confirmation.

## Security and reliability
- Agent chạy với quyền tối thiểu.
- IPC có schema/version và xác thực local process phù hợp.
- Timeout cho mọi lời gọi adapter.
- Khi crash/disconnect: release all inputs, mark failed, block restart loop.
- Emergency Stop ưu tiên cao hơn mọi lệnh Agent.
- Chỉ cho phép adapter đã đăng ký/được người dùng chấp thuận.

## Testing
- Unit: lifecycle state machine, permission checks, scheduler, config validation.
- Integration: mock adapter, process crash, IPC timeout, input release.
- Manual: Windows launch, pause/resume/stop, emergency stop, resource limit.
- Performance: memory/CPU baseline for 1 and 2 mock agents.

## Open decisions for P0
- Desktop framework and language.
- Agent process model (in-process vs out-of-process; recommend isolated process for untrusted/unstable adapters).
- Screen capture and input provider.
- Local database/config format.
- Packaging/update strategy.
