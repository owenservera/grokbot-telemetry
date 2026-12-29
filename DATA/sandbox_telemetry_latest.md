# sandbox_telemetry_parse — 2026-12-29 10:58:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1393486 lines=1986
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 899 |
| `process_role_sample` | 899 |
| `store_fuse_start` | 180 |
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
| `chromeBrowserPssKb` | {'int': 899} |
| `chromeGpuPssKb` | {'int': 899} |
| `chromeOtherPssKb` | {'int': 899} |
| `chromeProcesses` | {'int': 899} |
| `chromeProfiles` | {'int': 899} |
| `chromeRendererMaxPssKb` | {'int': 899} |
| `chromeRendererPssKb` | {'int': 899} |
| `chromeRenderers` | {'int': 899} |
| `chromeTabs` | {'int': 899} |
| `chromeTabsProbedProfiles` | {'int': 899} |
| `chromeUtilityPssKb` | {'int': 899} |
| `desktopPssKb` | {'int': 899} |
| `hostPssKb` | {'int': 899} |
| `initMode` | {'str': 899} |
| `kind` | {'str': 899} |
| `memAvailableKb` | {'int': 899} |
| `memTotalKb` | {'int': 899} |
| `memoryTuning` | {'bool': 899} |
| `otherPssKb` | {'int': 899} |
| `processes` | {'int': 899} |
| `pssFallbackProcesses` | {'int': 899} |
| `pssShmemKb` | {'int': 899} |
| `shmemKb` | {'int': 899} |
| `systemdProcesses` | {'int': 899} |
| `systemdPssKb` | {'int': 899} |
| `tmpfsDevShmKb` | {'int': 899} |
| `tmpfsOtherKb` | {'int': 899} |
| `tmpfsRunKb` | {'int': 899} |
| `tmpfsRunUserKb` | {'int': 899} |
| `tmpfsTailnetKb` | {'int': 899} |
| `tmpfsTotalUsedKb` | {'int': 899} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 899} |
| `boundedLogPssKb` | {'int': 899} |
| `boxNodeOtherPssKb` | {'int': 899} |
| `boxSystemPssKb` | {'int': 899} |
| `cookiePersistPssKb` | {'int': 899} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 899} |
| `desktopOtherPssKb` | {'int': 899} |
| `egressTunnelPssKb` | {'int': 899} |
| `execDaemonPrimaryPssKb` | {'int': 899} |
| `execDaemonWindowProcesses` | {'int': 899} |
| `execDaemonWindowPssKb` | {'int': 899} |
| `exitWatchPssKb` | {'int': 899} |
| `kind` | {'str': 899} |
| `memoryTuning` | {'bool': 899} |
| `memoryWatchPssKb` | {'int': 899} |
| `picomPssKb` | {'int': 899} |
| `playwrightServerPssKb` | {'int': 899} |
| `playwrightWorkerPssKb` | {'int': 899} |
| `sandHostPssKb` | {'int': 899} |
| `sessionSyncPssKb` | {'int': 899} |
| `storeFusePssKb` | {'int': 899} |
| `supervisorPssKb` | {'int': 899} |
| `systemdJournaldPssKb` | {'int': 899} |
| `systemdOtherPssKb` | {'int': 899} |
| `trustAnchorsPssKb` | {'int': 899} |
| `uaGovernorPssKb` | {'int': 899} |
| `unrecognizedNodeProcesses` | {'int': 899} |
| `unrecognizedNodePssKb` | {'int': 899} |
| `unrecognizedOtherPssKb` | {'int': 899} |
| `webBotAuthPssKb` | {'int': 899} |
| `websockifyPssKb` | {'int': 899} |
| `windowRouterPssKb` | {'int': 899} |
| `x11vncPssKb` | {'int': 899} |
| `xfcePanelPssKb` | {'int': 899} |
| `xfwm4PssKb` | {'int': 899} |
| `xvfbPssKb` | {'int': 899} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 180} |
| `kind` | {'str': 180} |
| `source` | {'str': 180} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=899 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
