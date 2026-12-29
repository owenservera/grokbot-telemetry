# sandbox_telemetry_parse — 2026-12-29 13:23:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1545387 lines=2204
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 997 |
| `process_role_sample` | 997 |
| `store_fuse_start` | 202 |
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
| `chromeBrowserPssKb` | {'int': 997} |
| `chromeGpuPssKb` | {'int': 997} |
| `chromeOtherPssKb` | {'int': 997} |
| `chromeProcesses` | {'int': 997} |
| `chromeProfiles` | {'int': 997} |
| `chromeRendererMaxPssKb` | {'int': 997} |
| `chromeRendererPssKb` | {'int': 997} |
| `chromeRenderers` | {'int': 997} |
| `chromeTabs` | {'int': 997} |
| `chromeTabsProbedProfiles` | {'int': 997} |
| `chromeUtilityPssKb` | {'int': 997} |
| `desktopPssKb` | {'int': 997} |
| `hostPssKb` | {'int': 997} |
| `initMode` | {'str': 997} |
| `kind` | {'str': 997} |
| `memAvailableKb` | {'int': 997} |
| `memTotalKb` | {'int': 997} |
| `memoryTuning` | {'bool': 997} |
| `otherPssKb` | {'int': 997} |
| `processes` | {'int': 997} |
| `pssFallbackProcesses` | {'int': 997} |
| `pssShmemKb` | {'int': 997} |
| `shmemKb` | {'int': 997} |
| `systemdProcesses` | {'int': 997} |
| `systemdPssKb` | {'int': 997} |
| `tmpfsDevShmKb` | {'int': 997} |
| `tmpfsOtherKb` | {'int': 997} |
| `tmpfsRunKb` | {'int': 997} |
| `tmpfsRunUserKb` | {'int': 997} |
| `tmpfsTailnetKb` | {'int': 997} |
| `tmpfsTotalUsedKb` | {'int': 997} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 997} |
| `boundedLogPssKb` | {'int': 997} |
| `boxNodeOtherPssKb` | {'int': 997} |
| `boxSystemPssKb` | {'int': 997} |
| `cookiePersistPssKb` | {'int': 997} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 997} |
| `desktopOtherPssKb` | {'int': 997} |
| `egressTunnelPssKb` | {'int': 997} |
| `execDaemonPrimaryPssKb` | {'int': 997} |
| `execDaemonWindowProcesses` | {'int': 997} |
| `execDaemonWindowPssKb` | {'int': 997} |
| `exitWatchPssKb` | {'int': 997} |
| `kind` | {'str': 997} |
| `memoryTuning` | {'bool': 997} |
| `memoryWatchPssKb` | {'int': 997} |
| `picomPssKb` | {'int': 997} |
| `playwrightServerPssKb` | {'int': 997} |
| `playwrightWorkerPssKb` | {'int': 997} |
| `sandHostPssKb` | {'int': 997} |
| `sessionSyncPssKb` | {'int': 997} |
| `storeFusePssKb` | {'int': 997} |
| `supervisorPssKb` | {'int': 997} |
| `systemdJournaldPssKb` | {'int': 997} |
| `systemdOtherPssKb` | {'int': 997} |
| `trustAnchorsPssKb` | {'int': 997} |
| `uaGovernorPssKb` | {'int': 997} |
| `unrecognizedNodeProcesses` | {'int': 997} |
| `unrecognizedNodePssKb` | {'int': 997} |
| `unrecognizedOtherPssKb` | {'int': 997} |
| `webBotAuthPssKb` | {'int': 997} |
| `websockifyPssKb` | {'int': 997} |
| `windowRouterPssKb` | {'int': 997} |
| `x11vncPssKb` | {'int': 997} |
| `xfcePanelPssKb` | {'int': 997} |
| `xfwm4PssKb` | {'int': 997} |
| `xvfbPssKb` | {'int': 997} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 202} |
| `kind` | {'str': 202} |
| `source` | {'str': 202} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=997 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
