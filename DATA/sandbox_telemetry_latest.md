# sandbox_telemetry_parse — 2026-12-29 11:31:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1427675 lines=2036
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 921 |
| `process_role_sample` | 921 |
| `store_fuse_start` | 186 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
| `host_boot_fetch` | 1 |

## schema (key → value types) by kind

### `boot_stage`

| key | types |
|-----|-------|
| `durationMs` | {'int': 4} |
| `kind` | {'str': 4} |
| `stage` | {'str': 4} |

### `egress_tunnel`

| key | types |
|-----|-------|
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

### `host_boot_fetch`

| key | types |
|-----|-------|
| `durationMs` | {'int': 1} |
| `fromVersion` | {'str': 1} |
| `kind` | {'str': 1} |
| `outcome` | {'str': 1} |
| `reason` | {'str': 1} |
| `swapMs` | {'int': 1} |
| `toVersion` | {'str': 1} |

### `memory_sample`

| key | types |
|-----|-------|
| `chromeBrowserPssKb` | {'int': 921} |
| `chromeGpuPssKb` | {'int': 921} |
| `chromeOtherPssKb` | {'int': 921} |
| `chromeProcesses` | {'int': 921} |
| `chromeProfiles` | {'int': 921} |
| `chromeRendererMaxPssKb` | {'int': 921} |
| `chromeRendererPssKb` | {'int': 921} |
| `chromeRenderers` | {'int': 921} |
| `chromeTabs` | {'int': 921} |
| `chromeTabsProbedProfiles` | {'int': 921} |
| `chromeUtilityPssKb` | {'int': 921} |
| `desktopPssKb` | {'int': 921} |
| `hostPssKb` | {'int': 921} |
| `initMode` | {'str': 921} |
| `kind` | {'str': 921} |
| `memAvailableKb` | {'int': 921} |
| `memTotalKb` | {'int': 921} |
| `memoryTuning` | {'bool': 921} |
| `otherPssKb` | {'int': 921} |
| `processes` | {'int': 921} |
| `pssFallbackProcesses` | {'int': 921} |
| `pssShmemKb` | {'int': 921} |
| `shmemKb` | {'int': 921} |
| `systemdProcesses` | {'int': 921} |
| `systemdPssKb` | {'int': 921} |
| `tmpfsDevShmKb` | {'int': 921} |
| `tmpfsOtherKb` | {'int': 921} |
| `tmpfsRunKb` | {'int': 921} |
| `tmpfsRunUserKb` | {'int': 921} |
| `tmpfsTailnetKb` | {'int': 921} |
| `tmpfsTotalUsedKb` | {'int': 921} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 921} |
| `boundedLogPssKb` | {'int': 921} |
| `boxNodeOtherPssKb` | {'int': 921} |
| `boxSystemPssKb` | {'int': 921} |
| `cookiePersistPssKb` | {'int': 921} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 921} |
| `desktopOtherPssKb` | {'int': 921} |
| `egressTunnelPssKb` | {'int': 921} |
| `execDaemonPrimaryPssKb` | {'int': 921} |
| `execDaemonWindowProcesses` | {'int': 921} |
| `execDaemonWindowPssKb` | {'int': 921} |
| `exitWatchPssKb` | {'int': 921} |
| `kind` | {'str': 921} |
| `memoryTuning` | {'bool': 921} |
| `memoryWatchPssKb` | {'int': 921} |
| `picomPssKb` | {'int': 921} |
| `playwrightServerPssKb` | {'int': 921} |
| `playwrightWorkerPssKb` | {'int': 921} |
| `sandHostPssKb` | {'int': 921} |
| `sessionSyncPssKb` | {'int': 921} |
| `storeFusePssKb` | {'int': 921} |
| `supervisorPssKb` | {'int': 921} |
| `systemdJournaldPssKb` | {'int': 921} |
| `systemdOtherPssKb` | {'int': 921} |
| `trustAnchorsPssKb` | {'int': 921} |
| `uaGovernorPssKb` | {'int': 921} |
| `unrecognizedNodeProcesses` | {'int': 921} |
| `unrecognizedNodePssKb` | {'int': 921} |
| `unrecognizedOtherPssKb` | {'int': 921} |
| `webBotAuthPssKb` | {'int': 921} |
| `websockifyPssKb` | {'int': 921} |
| `windowRouterPssKb` | {'int': 921} |
| `x11vncPssKb` | {'int': 921} |
| `xfcePanelPssKb` | {'int': 921} |
| `xfwm4PssKb` | {'int': 921} |
| `xvfbPssKb` | {'int': 921} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 186} |
| `kind` | {'str': 186} |
| `source` | {'str': 186} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=921 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
