# sandbox_telemetry_parse — 2026-12-31 02:05:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3977611 lines=5658
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2567 |
| `process_role_sample` | 2567 |
| `store_fuse_start` | 512 |
| `egress_tunnel` | 7 |
| `boot_stage` | 4 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 2567} |
| `chromeGpuPssKb` | {'int': 2567} |
| `chromeOtherPssKb` | {'int': 2567} |
| `chromeProcesses` | {'int': 2567} |
| `chromeProfiles` | {'int': 2567} |
| `chromeRendererMaxPssKb` | {'int': 2567} |
| `chromeRendererPssKb` | {'int': 2567} |
| `chromeRenderers` | {'int': 2567} |
| `chromeTabs` | {'int': 2567} |
| `chromeTabsProbedProfiles` | {'int': 2567} |
| `chromeUtilityPssKb` | {'int': 2567} |
| `desktopPssKb` | {'int': 2567} |
| `hostPssKb` | {'int': 2567} |
| `initMode` | {'str': 2567} |
| `kind` | {'str': 2567} |
| `memAvailableKb` | {'int': 2567} |
| `memTotalKb` | {'int': 2567} |
| `memoryTuning` | {'bool': 2567} |
| `otherPssKb` | {'int': 2567} |
| `processes` | {'int': 2567} |
| `pssFallbackProcesses` | {'int': 2567} |
| `pssShmemKb` | {'int': 2567} |
| `shmemKb` | {'int': 2567} |
| `systemdProcesses` | {'int': 2567} |
| `systemdPssKb` | {'int': 2567} |
| `tmpfsDevShmKb` | {'int': 2567} |
| `tmpfsOtherKb` | {'int': 2567} |
| `tmpfsRunKb` | {'int': 2567} |
| `tmpfsRunUserKb` | {'int': 2567} |
| `tmpfsTailnetKb` | {'int': 2567} |
| `tmpfsTotalUsedKb` | {'int': 2567} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2567} |
| `boundedLogPssKb` | {'int': 2567} |
| `boxNodeOtherPssKb` | {'int': 2567} |
| `boxSystemPssKb` | {'int': 2567} |
| `cookiePersistPssKb` | {'int': 2567} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2567} |
| `desktopOtherPssKb` | {'int': 2567} |
| `egressTunnelPssKb` | {'int': 2567} |
| `execDaemonPrimaryPssKb` | {'int': 2567} |
| `execDaemonWindowProcesses` | {'int': 2567} |
| `execDaemonWindowPssKb` | {'int': 2567} |
| `exitWatchPssKb` | {'int': 2567} |
| `kind` | {'str': 2567} |
| `memoryTuning` | {'bool': 2567} |
| `memoryWatchPssKb` | {'int': 2567} |
| `picomPssKb` | {'int': 2567} |
| `playwrightServerPssKb` | {'int': 2567} |
| `playwrightWorkerPssKb` | {'int': 2567} |
| `sandHostPssKb` | {'int': 2567} |
| `sessionSyncPssKb` | {'int': 2567} |
| `storeFusePssKb` | {'int': 2567} |
| `supervisorPssKb` | {'int': 2567} |
| `systemdJournaldPssKb` | {'int': 2567} |
| `systemdOtherPssKb` | {'int': 2567} |
| `trustAnchorsPssKb` | {'int': 2567} |
| `uaGovernorPssKb` | {'int': 2567} |
| `unrecognizedNodeProcesses` | {'int': 2567} |
| `unrecognizedNodePssKb` | {'int': 2567} |
| `unrecognizedOtherPssKb` | {'int': 2567} |
| `webBotAuthPssKb` | {'int': 2567} |
| `websockifyPssKb` | {'int': 2567} |
| `windowRouterPssKb` | {'int': 2567} |
| `x11vncPssKb` | {'int': 2567} |
| `xfcePanelPssKb` | {'int': 2567} |
| `xfwm4PssKb` | {'int': 2567} |
| `xvfbPssKb` | {'int': 2567} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 512} |
| `kind` | {'str': 512} |
| `source` | {'str': 512} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2567 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
