# sandbox_telemetry_parse — 2026-12-31 11:44:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4606766 lines=6553
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2973 |
| `process_role_sample` | 2973 |
| `store_fuse_start` | 595 |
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
| `chromeBrowserPssKb` | {'int': 2973} |
| `chromeGpuPssKb` | {'int': 2973} |
| `chromeOtherPssKb` | {'int': 2973} |
| `chromeProcesses` | {'int': 2973} |
| `chromeProfiles` | {'int': 2973} |
| `chromeRendererMaxPssKb` | {'int': 2973} |
| `chromeRendererPssKb` | {'int': 2973} |
| `chromeRenderers` | {'int': 2973} |
| `chromeTabs` | {'int': 2973} |
| `chromeTabsProbedProfiles` | {'int': 2973} |
| `chromeUtilityPssKb` | {'int': 2973} |
| `desktopPssKb` | {'int': 2973} |
| `hostPssKb` | {'int': 2973} |
| `initMode` | {'str': 2973} |
| `kind` | {'str': 2973} |
| `memAvailableKb` | {'int': 2973} |
| `memTotalKb` | {'int': 2973} |
| `memoryTuning` | {'bool': 2973} |
| `otherPssKb` | {'int': 2973} |
| `processes` | {'int': 2973} |
| `pssFallbackProcesses` | {'int': 2973} |
| `pssShmemKb` | {'int': 2973} |
| `shmemKb` | {'int': 2973} |
| `systemdProcesses` | {'int': 2973} |
| `systemdPssKb` | {'int': 2973} |
| `tmpfsDevShmKb` | {'int': 2973} |
| `tmpfsOtherKb` | {'int': 2973} |
| `tmpfsRunKb` | {'int': 2973} |
| `tmpfsRunUserKb` | {'int': 2973} |
| `tmpfsTailnetKb` | {'int': 2973} |
| `tmpfsTotalUsedKb` | {'int': 2973} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2973} |
| `boundedLogPssKb` | {'int': 2973} |
| `boxNodeOtherPssKb` | {'int': 2973} |
| `boxSystemPssKb` | {'int': 2973} |
| `cookiePersistPssKb` | {'int': 2973} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2973} |
| `desktopOtherPssKb` | {'int': 2973} |
| `egressTunnelPssKb` | {'int': 2973} |
| `execDaemonPrimaryPssKb` | {'int': 2973} |
| `execDaemonWindowProcesses` | {'int': 2973} |
| `execDaemonWindowPssKb` | {'int': 2973} |
| `exitWatchPssKb` | {'int': 2973} |
| `kind` | {'str': 2973} |
| `memoryTuning` | {'bool': 2973} |
| `memoryWatchPssKb` | {'int': 2973} |
| `picomPssKb` | {'int': 2973} |
| `playwrightServerPssKb` | {'int': 2973} |
| `playwrightWorkerPssKb` | {'int': 2973} |
| `sandHostPssKb` | {'int': 2973} |
| `sessionSyncPssKb` | {'int': 2973} |
| `storeFusePssKb` | {'int': 2973} |
| `supervisorPssKb` | {'int': 2973} |
| `systemdJournaldPssKb` | {'int': 2973} |
| `systemdOtherPssKb` | {'int': 2973} |
| `trustAnchorsPssKb` | {'int': 2973} |
| `uaGovernorPssKb` | {'int': 2973} |
| `unrecognizedNodeProcesses` | {'int': 2973} |
| `unrecognizedNodePssKb` | {'int': 2973} |
| `unrecognizedOtherPssKb` | {'int': 2973} |
| `webBotAuthPssKb` | {'int': 2973} |
| `websockifyPssKb` | {'int': 2973} |
| `windowRouterPssKb` | {'int': 2973} |
| `x11vncPssKb` | {'int': 2973} |
| `xfcePanelPssKb` | {'int': 2973} |
| `xfwm4PssKb` | {'int': 2973} |
| `xvfbPssKb` | {'int': 2973} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 595} |
| `kind` | {'str': 595} |
| `source` | {'str': 595} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2973 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
