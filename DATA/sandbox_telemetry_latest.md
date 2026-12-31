# sandbox_telemetry_parse — 2026-12-31 02:02:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3972934 lines=5651
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2564 |
| `process_role_sample` | 2564 |
| `store_fuse_start` | 511 |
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
| `chromeBrowserPssKb` | {'int': 2564} |
| `chromeGpuPssKb` | {'int': 2564} |
| `chromeOtherPssKb` | {'int': 2564} |
| `chromeProcesses` | {'int': 2564} |
| `chromeProfiles` | {'int': 2564} |
| `chromeRendererMaxPssKb` | {'int': 2564} |
| `chromeRendererPssKb` | {'int': 2564} |
| `chromeRenderers` | {'int': 2564} |
| `chromeTabs` | {'int': 2564} |
| `chromeTabsProbedProfiles` | {'int': 2564} |
| `chromeUtilityPssKb` | {'int': 2564} |
| `desktopPssKb` | {'int': 2564} |
| `hostPssKb` | {'int': 2564} |
| `initMode` | {'str': 2564} |
| `kind` | {'str': 2564} |
| `memAvailableKb` | {'int': 2564} |
| `memTotalKb` | {'int': 2564} |
| `memoryTuning` | {'bool': 2564} |
| `otherPssKb` | {'int': 2564} |
| `processes` | {'int': 2564} |
| `pssFallbackProcesses` | {'int': 2564} |
| `pssShmemKb` | {'int': 2564} |
| `shmemKb` | {'int': 2564} |
| `systemdProcesses` | {'int': 2564} |
| `systemdPssKb` | {'int': 2564} |
| `tmpfsDevShmKb` | {'int': 2564} |
| `tmpfsOtherKb` | {'int': 2564} |
| `tmpfsRunKb` | {'int': 2564} |
| `tmpfsRunUserKb` | {'int': 2564} |
| `tmpfsTailnetKb` | {'int': 2564} |
| `tmpfsTotalUsedKb` | {'int': 2564} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2564} |
| `boundedLogPssKb` | {'int': 2564} |
| `boxNodeOtherPssKb` | {'int': 2564} |
| `boxSystemPssKb` | {'int': 2564} |
| `cookiePersistPssKb` | {'int': 2564} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2564} |
| `desktopOtherPssKb` | {'int': 2564} |
| `egressTunnelPssKb` | {'int': 2564} |
| `execDaemonPrimaryPssKb` | {'int': 2564} |
| `execDaemonWindowProcesses` | {'int': 2564} |
| `execDaemonWindowPssKb` | {'int': 2564} |
| `exitWatchPssKb` | {'int': 2564} |
| `kind` | {'str': 2564} |
| `memoryTuning` | {'bool': 2564} |
| `memoryWatchPssKb` | {'int': 2564} |
| `picomPssKb` | {'int': 2564} |
| `playwrightServerPssKb` | {'int': 2564} |
| `playwrightWorkerPssKb` | {'int': 2564} |
| `sandHostPssKb` | {'int': 2564} |
| `sessionSyncPssKb` | {'int': 2564} |
| `storeFusePssKb` | {'int': 2564} |
| `supervisorPssKb` | {'int': 2564} |
| `systemdJournaldPssKb` | {'int': 2564} |
| `systemdOtherPssKb` | {'int': 2564} |
| `trustAnchorsPssKb` | {'int': 2564} |
| `uaGovernorPssKb` | {'int': 2564} |
| `unrecognizedNodeProcesses` | {'int': 2564} |
| `unrecognizedNodePssKb` | {'int': 2564} |
| `unrecognizedOtherPssKb` | {'int': 2564} |
| `webBotAuthPssKb` | {'int': 2564} |
| `websockifyPssKb` | {'int': 2564} |
| `windowRouterPssKb` | {'int': 2564} |
| `x11vncPssKb` | {'int': 2564} |
| `xfcePanelPssKb` | {'int': 2564} |
| `xfwm4PssKb` | {'int': 2564} |
| `xvfbPssKb` | {'int': 2564} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 511} |
| `kind` | {'str': 511} |
| `source` | {'str': 511} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2564 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
