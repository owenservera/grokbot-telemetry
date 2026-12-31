# sandbox_telemetry_parse — 2026-12-31 17:45:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4992072 lines=7114
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3221 |
| `process_role_sample` | 3221 |
| `store_fuse_start` | 660 |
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
| `chromeBrowserPssKb` | {'int': 3221} |
| `chromeGpuPssKb` | {'int': 3221} |
| `chromeOtherPssKb` | {'int': 3221} |
| `chromeProcesses` | {'int': 3221} |
| `chromeProfiles` | {'int': 3221} |
| `chromeRendererMaxPssKb` | {'int': 3221} |
| `chromeRendererPssKb` | {'int': 3221} |
| `chromeRenderers` | {'int': 3221} |
| `chromeTabs` | {'int': 3221} |
| `chromeTabsProbedProfiles` | {'int': 3221} |
| `chromeUtilityPssKb` | {'int': 3221} |
| `desktopPssKb` | {'int': 3221} |
| `hostPssKb` | {'int': 3221} |
| `initMode` | {'str': 3221} |
| `kind` | {'str': 3221} |
| `memAvailableKb` | {'int': 3221} |
| `memTotalKb` | {'int': 3221} |
| `memoryTuning` | {'bool': 3221} |
| `otherPssKb` | {'int': 3221} |
| `processes` | {'int': 3221} |
| `pssFallbackProcesses` | {'int': 3221} |
| `pssShmemKb` | {'int': 3221} |
| `shmemKb` | {'int': 3221} |
| `systemdProcesses` | {'int': 3221} |
| `systemdPssKb` | {'int': 3221} |
| `tmpfsDevShmKb` | {'int': 3221} |
| `tmpfsOtherKb` | {'int': 3221} |
| `tmpfsRunKb` | {'int': 3221} |
| `tmpfsRunUserKb` | {'int': 3221} |
| `tmpfsTailnetKb` | {'int': 3221} |
| `tmpfsTotalUsedKb` | {'int': 3221} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3221} |
| `boundedLogPssKb` | {'int': 3221} |
| `boxNodeOtherPssKb` | {'int': 3221} |
| `boxSystemPssKb` | {'int': 3221} |
| `cookiePersistPssKb` | {'int': 3221} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3221} |
| `desktopOtherPssKb` | {'int': 3221} |
| `egressTunnelPssKb` | {'int': 3221} |
| `execDaemonPrimaryPssKb` | {'int': 3221} |
| `execDaemonWindowProcesses` | {'int': 3221} |
| `execDaemonWindowPssKb` | {'int': 3221} |
| `exitWatchPssKb` | {'int': 3221} |
| `kind` | {'str': 3221} |
| `memoryTuning` | {'bool': 3221} |
| `memoryWatchPssKb` | {'int': 3221} |
| `picomPssKb` | {'int': 3221} |
| `playwrightServerPssKb` | {'int': 3221} |
| `playwrightWorkerPssKb` | {'int': 3221} |
| `sandHostPssKb` | {'int': 3221} |
| `sessionSyncPssKb` | {'int': 3221} |
| `storeFusePssKb` | {'int': 3221} |
| `supervisorPssKb` | {'int': 3221} |
| `systemdJournaldPssKb` | {'int': 3221} |
| `systemdOtherPssKb` | {'int': 3221} |
| `trustAnchorsPssKb` | {'int': 3221} |
| `uaGovernorPssKb` | {'int': 3221} |
| `unrecognizedNodeProcesses` | {'int': 3221} |
| `unrecognizedNodePssKb` | {'int': 3221} |
| `unrecognizedOtherPssKb` | {'int': 3221} |
| `webBotAuthPssKb` | {'int': 3221} |
| `websockifyPssKb` | {'int': 3221} |
| `windowRouterPssKb` | {'int': 3221} |
| `x11vncPssKb` | {'int': 3221} |
| `xfcePanelPssKb` | {'int': 3221} |
| `xfwm4PssKb` | {'int': 3221} |
| `xvfbPssKb` | {'int': 3221} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 660} |
| `kind` | {'str': 660} |
| `source` | {'str': 660} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3221 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
