# sandbox_telemetry_parse — 2026-12-30 01:53:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2381210 lines=3383
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1537 |
| `process_role_sample` | 1537 |
| `store_fuse_start` | 301 |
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
| `chromeBrowserPssKb` | {'int': 1537} |
| `chromeGpuPssKb` | {'int': 1537} |
| `chromeOtherPssKb` | {'int': 1537} |
| `chromeProcesses` | {'int': 1537} |
| `chromeProfiles` | {'int': 1537} |
| `chromeRendererMaxPssKb` | {'int': 1537} |
| `chromeRendererPssKb` | {'int': 1537} |
| `chromeRenderers` | {'int': 1537} |
| `chromeTabs` | {'int': 1537} |
| `chromeTabsProbedProfiles` | {'int': 1537} |
| `chromeUtilityPssKb` | {'int': 1537} |
| `desktopPssKb` | {'int': 1537} |
| `hostPssKb` | {'int': 1537} |
| `initMode` | {'str': 1537} |
| `kind` | {'str': 1537} |
| `memAvailableKb` | {'int': 1537} |
| `memTotalKb` | {'int': 1537} |
| `memoryTuning` | {'bool': 1537} |
| `otherPssKb` | {'int': 1537} |
| `processes` | {'int': 1537} |
| `pssFallbackProcesses` | {'int': 1537} |
| `pssShmemKb` | {'int': 1537} |
| `shmemKb` | {'int': 1537} |
| `systemdProcesses` | {'int': 1537} |
| `systemdPssKb` | {'int': 1537} |
| `tmpfsDevShmKb` | {'int': 1537} |
| `tmpfsOtherKb` | {'int': 1537} |
| `tmpfsRunKb` | {'int': 1537} |
| `tmpfsRunUserKb` | {'int': 1537} |
| `tmpfsTailnetKb` | {'int': 1537} |
| `tmpfsTotalUsedKb` | {'int': 1537} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1537} |
| `boundedLogPssKb` | {'int': 1537} |
| `boxNodeOtherPssKb` | {'int': 1537} |
| `boxSystemPssKb` | {'int': 1537} |
| `cookiePersistPssKb` | {'int': 1537} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1537} |
| `desktopOtherPssKb` | {'int': 1537} |
| `egressTunnelPssKb` | {'int': 1537} |
| `execDaemonPrimaryPssKb` | {'int': 1537} |
| `execDaemonWindowProcesses` | {'int': 1537} |
| `execDaemonWindowPssKb` | {'int': 1537} |
| `exitWatchPssKb` | {'int': 1537} |
| `kind` | {'str': 1537} |
| `memoryTuning` | {'bool': 1537} |
| `memoryWatchPssKb` | {'int': 1537} |
| `picomPssKb` | {'int': 1537} |
| `playwrightServerPssKb` | {'int': 1537} |
| `playwrightWorkerPssKb` | {'int': 1537} |
| `sandHostPssKb` | {'int': 1537} |
| `sessionSyncPssKb` | {'int': 1537} |
| `storeFusePssKb` | {'int': 1537} |
| `supervisorPssKb` | {'int': 1537} |
| `systemdJournaldPssKb` | {'int': 1537} |
| `systemdOtherPssKb` | {'int': 1537} |
| `trustAnchorsPssKb` | {'int': 1537} |
| `uaGovernorPssKb` | {'int': 1537} |
| `unrecognizedNodeProcesses` | {'int': 1537} |
| `unrecognizedNodePssKb` | {'int': 1537} |
| `unrecognizedOtherPssKb` | {'int': 1537} |
| `webBotAuthPssKb` | {'int': 1537} |
| `websockifyPssKb` | {'int': 1537} |
| `windowRouterPssKb` | {'int': 1537} |
| `x11vncPssKb` | {'int': 1537} |
| `xfcePanelPssKb` | {'int': 1537} |
| `xfwm4PssKb` | {'int': 1537} |
| `xvfbPssKb` | {'int': 1537} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 301} |
| `kind` | {'str': 301} |
| `source` | {'str': 301} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1537 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
