# sandbox_telemetry_parse — 2026-12-29 12:43:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1508007 lines=2148
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 973 |
| `process_role_sample` | 973 |
| `store_fuse_start` | 194 |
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
| `chromeBrowserPssKb` | {'int': 973} |
| `chromeGpuPssKb` | {'int': 973} |
| `chromeOtherPssKb` | {'int': 973} |
| `chromeProcesses` | {'int': 973} |
| `chromeProfiles` | {'int': 973} |
| `chromeRendererMaxPssKb` | {'int': 973} |
| `chromeRendererPssKb` | {'int': 973} |
| `chromeRenderers` | {'int': 973} |
| `chromeTabs` | {'int': 973} |
| `chromeTabsProbedProfiles` | {'int': 973} |
| `chromeUtilityPssKb` | {'int': 973} |
| `desktopPssKb` | {'int': 973} |
| `hostPssKb` | {'int': 973} |
| `initMode` | {'str': 973} |
| `kind` | {'str': 973} |
| `memAvailableKb` | {'int': 973} |
| `memTotalKb` | {'int': 973} |
| `memoryTuning` | {'bool': 973} |
| `otherPssKb` | {'int': 973} |
| `processes` | {'int': 973} |
| `pssFallbackProcesses` | {'int': 973} |
| `pssShmemKb` | {'int': 973} |
| `shmemKb` | {'int': 973} |
| `systemdProcesses` | {'int': 973} |
| `systemdPssKb` | {'int': 973} |
| `tmpfsDevShmKb` | {'int': 973} |
| `tmpfsOtherKb` | {'int': 973} |
| `tmpfsRunKb` | {'int': 973} |
| `tmpfsRunUserKb` | {'int': 973} |
| `tmpfsTailnetKb` | {'int': 973} |
| `tmpfsTotalUsedKb` | {'int': 973} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 973} |
| `boundedLogPssKb` | {'int': 973} |
| `boxNodeOtherPssKb` | {'int': 973} |
| `boxSystemPssKb` | {'int': 973} |
| `cookiePersistPssKb` | {'int': 973} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 973} |
| `desktopOtherPssKb` | {'int': 973} |
| `egressTunnelPssKb` | {'int': 973} |
| `execDaemonPrimaryPssKb` | {'int': 973} |
| `execDaemonWindowProcesses` | {'int': 973} |
| `execDaemonWindowPssKb` | {'int': 973} |
| `exitWatchPssKb` | {'int': 973} |
| `kind` | {'str': 973} |
| `memoryTuning` | {'bool': 973} |
| `memoryWatchPssKb` | {'int': 973} |
| `picomPssKb` | {'int': 973} |
| `playwrightServerPssKb` | {'int': 973} |
| `playwrightWorkerPssKb` | {'int': 973} |
| `sandHostPssKb` | {'int': 973} |
| `sessionSyncPssKb` | {'int': 973} |
| `storeFusePssKb` | {'int': 973} |
| `supervisorPssKb` | {'int': 973} |
| `systemdJournaldPssKb` | {'int': 973} |
| `systemdOtherPssKb` | {'int': 973} |
| `trustAnchorsPssKb` | {'int': 973} |
| `uaGovernorPssKb` | {'int': 973} |
| `unrecognizedNodeProcesses` | {'int': 973} |
| `unrecognizedNodePssKb` | {'int': 973} |
| `unrecognizedOtherPssKb` | {'int': 973} |
| `webBotAuthPssKb` | {'int': 973} |
| `websockifyPssKb` | {'int': 973} |
| `windowRouterPssKb` | {'int': 973} |
| `x11vncPssKb` | {'int': 973} |
| `xfcePanelPssKb` | {'int': 973} |
| `xfwm4PssKb` | {'int': 973} |
| `xvfbPssKb` | {'int': 973} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 194} |
| `kind` | {'str': 194} |
| `source` | {'str': 194} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=973 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
