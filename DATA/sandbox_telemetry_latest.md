# sandbox_telemetry_parse — 2026-12-31 04:46:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4148229 lines=5903
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2677 |
| `process_role_sample` | 2677 |
| `store_fuse_start` | 537 |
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
| `chromeBrowserPssKb` | {'int': 2677} |
| `chromeGpuPssKb` | {'int': 2677} |
| `chromeOtherPssKb` | {'int': 2677} |
| `chromeProcesses` | {'int': 2677} |
| `chromeProfiles` | {'int': 2677} |
| `chromeRendererMaxPssKb` | {'int': 2677} |
| `chromeRendererPssKb` | {'int': 2677} |
| `chromeRenderers` | {'int': 2677} |
| `chromeTabs` | {'int': 2677} |
| `chromeTabsProbedProfiles` | {'int': 2677} |
| `chromeUtilityPssKb` | {'int': 2677} |
| `desktopPssKb` | {'int': 2677} |
| `hostPssKb` | {'int': 2677} |
| `initMode` | {'str': 2677} |
| `kind` | {'str': 2677} |
| `memAvailableKb` | {'int': 2677} |
| `memTotalKb` | {'int': 2677} |
| `memoryTuning` | {'bool': 2677} |
| `otherPssKb` | {'int': 2677} |
| `processes` | {'int': 2677} |
| `pssFallbackProcesses` | {'int': 2677} |
| `pssShmemKb` | {'int': 2677} |
| `shmemKb` | {'int': 2677} |
| `systemdProcesses` | {'int': 2677} |
| `systemdPssKb` | {'int': 2677} |
| `tmpfsDevShmKb` | {'int': 2677} |
| `tmpfsOtherKb` | {'int': 2677} |
| `tmpfsRunKb` | {'int': 2677} |
| `tmpfsRunUserKb` | {'int': 2677} |
| `tmpfsTailnetKb` | {'int': 2677} |
| `tmpfsTotalUsedKb` | {'int': 2677} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2677} |
| `boundedLogPssKb` | {'int': 2677} |
| `boxNodeOtherPssKb` | {'int': 2677} |
| `boxSystemPssKb` | {'int': 2677} |
| `cookiePersistPssKb` | {'int': 2677} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2677} |
| `desktopOtherPssKb` | {'int': 2677} |
| `egressTunnelPssKb` | {'int': 2677} |
| `execDaemonPrimaryPssKb` | {'int': 2677} |
| `execDaemonWindowProcesses` | {'int': 2677} |
| `execDaemonWindowPssKb` | {'int': 2677} |
| `exitWatchPssKb` | {'int': 2677} |
| `kind` | {'str': 2677} |
| `memoryTuning` | {'bool': 2677} |
| `memoryWatchPssKb` | {'int': 2677} |
| `picomPssKb` | {'int': 2677} |
| `playwrightServerPssKb` | {'int': 2677} |
| `playwrightWorkerPssKb` | {'int': 2677} |
| `sandHostPssKb` | {'int': 2677} |
| `sessionSyncPssKb` | {'int': 2677} |
| `storeFusePssKb` | {'int': 2677} |
| `supervisorPssKb` | {'int': 2677} |
| `systemdJournaldPssKb` | {'int': 2677} |
| `systemdOtherPssKb` | {'int': 2677} |
| `trustAnchorsPssKb` | {'int': 2677} |
| `uaGovernorPssKb` | {'int': 2677} |
| `unrecognizedNodeProcesses` | {'int': 2677} |
| `unrecognizedNodePssKb` | {'int': 2677} |
| `unrecognizedOtherPssKb` | {'int': 2677} |
| `webBotAuthPssKb` | {'int': 2677} |
| `websockifyPssKb` | {'int': 2677} |
| `windowRouterPssKb` | {'int': 2677} |
| `x11vncPssKb` | {'int': 2677} |
| `xfcePanelPssKb` | {'int': 2677} |
| `xfwm4PssKb` | {'int': 2677} |
| `xvfbPssKb` | {'int': 2677} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 537} |
| `kind` | {'str': 537} |
| `source` | {'str': 537} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2677 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
