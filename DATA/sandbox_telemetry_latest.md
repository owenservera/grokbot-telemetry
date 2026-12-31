# sandbox_telemetry_parse — 2026-12-31 02:39:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4013507 lines=5712
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2590 |
| `process_role_sample` | 2590 |
| `store_fuse_start` | 520 |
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
| `chromeBrowserPssKb` | {'int': 2590} |
| `chromeGpuPssKb` | {'int': 2590} |
| `chromeOtherPssKb` | {'int': 2590} |
| `chromeProcesses` | {'int': 2590} |
| `chromeProfiles` | {'int': 2590} |
| `chromeRendererMaxPssKb` | {'int': 2590} |
| `chromeRendererPssKb` | {'int': 2590} |
| `chromeRenderers` | {'int': 2590} |
| `chromeTabs` | {'int': 2590} |
| `chromeTabsProbedProfiles` | {'int': 2590} |
| `chromeUtilityPssKb` | {'int': 2590} |
| `desktopPssKb` | {'int': 2590} |
| `hostPssKb` | {'int': 2590} |
| `initMode` | {'str': 2590} |
| `kind` | {'str': 2590} |
| `memAvailableKb` | {'int': 2590} |
| `memTotalKb` | {'int': 2590} |
| `memoryTuning` | {'bool': 2590} |
| `otherPssKb` | {'int': 2590} |
| `processes` | {'int': 2590} |
| `pssFallbackProcesses` | {'int': 2590} |
| `pssShmemKb` | {'int': 2590} |
| `shmemKb` | {'int': 2590} |
| `systemdProcesses` | {'int': 2590} |
| `systemdPssKb` | {'int': 2590} |
| `tmpfsDevShmKb` | {'int': 2590} |
| `tmpfsOtherKb` | {'int': 2590} |
| `tmpfsRunKb` | {'int': 2590} |
| `tmpfsRunUserKb` | {'int': 2590} |
| `tmpfsTailnetKb` | {'int': 2590} |
| `tmpfsTotalUsedKb` | {'int': 2590} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2590} |
| `boundedLogPssKb` | {'int': 2590} |
| `boxNodeOtherPssKb` | {'int': 2590} |
| `boxSystemPssKb` | {'int': 2590} |
| `cookiePersistPssKb` | {'int': 2590} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2590} |
| `desktopOtherPssKb` | {'int': 2590} |
| `egressTunnelPssKb` | {'int': 2590} |
| `execDaemonPrimaryPssKb` | {'int': 2590} |
| `execDaemonWindowProcesses` | {'int': 2590} |
| `execDaemonWindowPssKb` | {'int': 2590} |
| `exitWatchPssKb` | {'int': 2590} |
| `kind` | {'str': 2590} |
| `memoryTuning` | {'bool': 2590} |
| `memoryWatchPssKb` | {'int': 2590} |
| `picomPssKb` | {'int': 2590} |
| `playwrightServerPssKb` | {'int': 2590} |
| `playwrightWorkerPssKb` | {'int': 2590} |
| `sandHostPssKb` | {'int': 2590} |
| `sessionSyncPssKb` | {'int': 2590} |
| `storeFusePssKb` | {'int': 2590} |
| `supervisorPssKb` | {'int': 2590} |
| `systemdJournaldPssKb` | {'int': 2590} |
| `systemdOtherPssKb` | {'int': 2590} |
| `trustAnchorsPssKb` | {'int': 2590} |
| `uaGovernorPssKb` | {'int': 2590} |
| `unrecognizedNodeProcesses` | {'int': 2590} |
| `unrecognizedNodePssKb` | {'int': 2590} |
| `unrecognizedOtherPssKb` | {'int': 2590} |
| `webBotAuthPssKb` | {'int': 2590} |
| `websockifyPssKb` | {'int': 2590} |
| `windowRouterPssKb` | {'int': 2590} |
| `x11vncPssKb` | {'int': 2590} |
| `xfcePanelPssKb` | {'int': 2590} |
| `xfwm4PssKb` | {'int': 2590} |
| `xvfbPssKb` | {'int': 2590} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 520} |
| `kind` | {'str': 520} |
| `source` | {'str': 520} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2590 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
