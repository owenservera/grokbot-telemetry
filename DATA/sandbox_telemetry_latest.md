# sandbox_telemetry_parse — 2026-12-31 09:46:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4467618 lines=6359
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2883 |
| `process_role_sample` | 2883 |
| `store_fuse_start` | 581 |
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
| `chromeBrowserPssKb` | {'int': 2883} |
| `chromeGpuPssKb` | {'int': 2883} |
| `chromeOtherPssKb` | {'int': 2883} |
| `chromeProcesses` | {'int': 2883} |
| `chromeProfiles` | {'int': 2883} |
| `chromeRendererMaxPssKb` | {'int': 2883} |
| `chromeRendererPssKb` | {'int': 2883} |
| `chromeRenderers` | {'int': 2883} |
| `chromeTabs` | {'int': 2883} |
| `chromeTabsProbedProfiles` | {'int': 2883} |
| `chromeUtilityPssKb` | {'int': 2883} |
| `desktopPssKb` | {'int': 2883} |
| `hostPssKb` | {'int': 2883} |
| `initMode` | {'str': 2883} |
| `kind` | {'str': 2883} |
| `memAvailableKb` | {'int': 2883} |
| `memTotalKb` | {'int': 2883} |
| `memoryTuning` | {'bool': 2883} |
| `otherPssKb` | {'int': 2883} |
| `processes` | {'int': 2883} |
| `pssFallbackProcesses` | {'int': 2883} |
| `pssShmemKb` | {'int': 2883} |
| `shmemKb` | {'int': 2883} |
| `systemdProcesses` | {'int': 2883} |
| `systemdPssKb` | {'int': 2883} |
| `tmpfsDevShmKb` | {'int': 2883} |
| `tmpfsOtherKb` | {'int': 2883} |
| `tmpfsRunKb` | {'int': 2883} |
| `tmpfsRunUserKb` | {'int': 2883} |
| `tmpfsTailnetKb` | {'int': 2883} |
| `tmpfsTotalUsedKb` | {'int': 2883} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2883} |
| `boundedLogPssKb` | {'int': 2883} |
| `boxNodeOtherPssKb` | {'int': 2883} |
| `boxSystemPssKb` | {'int': 2883} |
| `cookiePersistPssKb` | {'int': 2883} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2883} |
| `desktopOtherPssKb` | {'int': 2883} |
| `egressTunnelPssKb` | {'int': 2883} |
| `execDaemonPrimaryPssKb` | {'int': 2883} |
| `execDaemonWindowProcesses` | {'int': 2883} |
| `execDaemonWindowPssKb` | {'int': 2883} |
| `exitWatchPssKb` | {'int': 2883} |
| `kind` | {'str': 2883} |
| `memoryTuning` | {'bool': 2883} |
| `memoryWatchPssKb` | {'int': 2883} |
| `picomPssKb` | {'int': 2883} |
| `playwrightServerPssKb` | {'int': 2883} |
| `playwrightWorkerPssKb` | {'int': 2883} |
| `sandHostPssKb` | {'int': 2883} |
| `sessionSyncPssKb` | {'int': 2883} |
| `storeFusePssKb` | {'int': 2883} |
| `supervisorPssKb` | {'int': 2883} |
| `systemdJournaldPssKb` | {'int': 2883} |
| `systemdOtherPssKb` | {'int': 2883} |
| `trustAnchorsPssKb` | {'int': 2883} |
| `uaGovernorPssKb` | {'int': 2883} |
| `unrecognizedNodeProcesses` | {'int': 2883} |
| `unrecognizedNodePssKb` | {'int': 2883} |
| `unrecognizedOtherPssKb` | {'int': 2883} |
| `webBotAuthPssKb` | {'int': 2883} |
| `websockifyPssKb` | {'int': 2883} |
| `windowRouterPssKb` | {'int': 2883} |
| `x11vncPssKb` | {'int': 2883} |
| `xfcePanelPssKb` | {'int': 2883} |
| `xfwm4PssKb` | {'int': 2883} |
| `xvfbPssKb` | {'int': 2883} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 581} |
| `kind` | {'str': 581} |
| `source` | {'str': 581} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2883 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
