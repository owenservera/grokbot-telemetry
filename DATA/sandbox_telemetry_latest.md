# sandbox_telemetry_parse — 2026-12-31 21:34:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5223571 lines=7451
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3370 |
| `process_role_sample` | 3370 |
| `store_fuse_start` | 699 |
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
| `chromeBrowserPssKb` | {'int': 3370} |
| `chromeGpuPssKb` | {'int': 3370} |
| `chromeOtherPssKb` | {'int': 3370} |
| `chromeProcesses` | {'int': 3370} |
| `chromeProfiles` | {'int': 3370} |
| `chromeRendererMaxPssKb` | {'int': 3370} |
| `chromeRendererPssKb` | {'int': 3370} |
| `chromeRenderers` | {'int': 3370} |
| `chromeTabs` | {'int': 3370} |
| `chromeTabsProbedProfiles` | {'int': 3370} |
| `chromeUtilityPssKb` | {'int': 3370} |
| `desktopPssKb` | {'int': 3370} |
| `hostPssKb` | {'int': 3370} |
| `initMode` | {'str': 3370} |
| `kind` | {'str': 3370} |
| `memAvailableKb` | {'int': 3370} |
| `memTotalKb` | {'int': 3370} |
| `memoryTuning` | {'bool': 3370} |
| `otherPssKb` | {'int': 3370} |
| `processes` | {'int': 3370} |
| `pssFallbackProcesses` | {'int': 3370} |
| `pssShmemKb` | {'int': 3370} |
| `shmemKb` | {'int': 3370} |
| `systemdProcesses` | {'int': 3370} |
| `systemdPssKb` | {'int': 3370} |
| `tmpfsDevShmKb` | {'int': 3370} |
| `tmpfsOtherKb` | {'int': 3370} |
| `tmpfsRunKb` | {'int': 3370} |
| `tmpfsRunUserKb` | {'int': 3370} |
| `tmpfsTailnetKb` | {'int': 3370} |
| `tmpfsTotalUsedKb` | {'int': 3370} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3370} |
| `boundedLogPssKb` | {'int': 3370} |
| `boxNodeOtherPssKb` | {'int': 3370} |
| `boxSystemPssKb` | {'int': 3370} |
| `cookiePersistPssKb` | {'int': 3370} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3370} |
| `desktopOtherPssKb` | {'int': 3370} |
| `egressTunnelPssKb` | {'int': 3370} |
| `execDaemonPrimaryPssKb` | {'int': 3370} |
| `execDaemonWindowProcesses` | {'int': 3370} |
| `execDaemonWindowPssKb` | {'int': 3370} |
| `exitWatchPssKb` | {'int': 3370} |
| `kind` | {'str': 3370} |
| `memoryTuning` | {'bool': 3370} |
| `memoryWatchPssKb` | {'int': 3370} |
| `picomPssKb` | {'int': 3370} |
| `playwrightServerPssKb` | {'int': 3370} |
| `playwrightWorkerPssKb` | {'int': 3370} |
| `sandHostPssKb` | {'int': 3370} |
| `sessionSyncPssKb` | {'int': 3370} |
| `storeFusePssKb` | {'int': 3370} |
| `supervisorPssKb` | {'int': 3370} |
| `systemdJournaldPssKb` | {'int': 3370} |
| `systemdOtherPssKb` | {'int': 3370} |
| `trustAnchorsPssKb` | {'int': 3370} |
| `uaGovernorPssKb` | {'int': 3370} |
| `unrecognizedNodeProcesses` | {'int': 3370} |
| `unrecognizedNodePssKb` | {'int': 3370} |
| `unrecognizedOtherPssKb` | {'int': 3370} |
| `webBotAuthPssKb` | {'int': 3370} |
| `websockifyPssKb` | {'int': 3370} |
| `windowRouterPssKb` | {'int': 3370} |
| `x11vncPssKb` | {'int': 3370} |
| `xfcePanelPssKb` | {'int': 3370} |
| `xfwm4PssKb` | {'int': 3370} |
| `xvfbPssKb` | {'int': 3370} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 699} |
| `kind` | {'str': 699} |
| `source` | {'str': 699} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3370 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
