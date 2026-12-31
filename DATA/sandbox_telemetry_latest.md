# sandbox_telemetry_parse — 2026-12-31 20:38:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5158475 lines=7358
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3328 |
| `process_role_sample` | 3328 |
| `store_fuse_start` | 690 |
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
| `chromeBrowserPssKb` | {'int': 3328} |
| `chromeGpuPssKb` | {'int': 3328} |
| `chromeOtherPssKb` | {'int': 3328} |
| `chromeProcesses` | {'int': 3328} |
| `chromeProfiles` | {'int': 3328} |
| `chromeRendererMaxPssKb` | {'int': 3328} |
| `chromeRendererPssKb` | {'int': 3328} |
| `chromeRenderers` | {'int': 3328} |
| `chromeTabs` | {'int': 3328} |
| `chromeTabsProbedProfiles` | {'int': 3328} |
| `chromeUtilityPssKb` | {'int': 3328} |
| `desktopPssKb` | {'int': 3328} |
| `hostPssKb` | {'int': 3328} |
| `initMode` | {'str': 3328} |
| `kind` | {'str': 3328} |
| `memAvailableKb` | {'int': 3328} |
| `memTotalKb` | {'int': 3328} |
| `memoryTuning` | {'bool': 3328} |
| `otherPssKb` | {'int': 3328} |
| `processes` | {'int': 3328} |
| `pssFallbackProcesses` | {'int': 3328} |
| `pssShmemKb` | {'int': 3328} |
| `shmemKb` | {'int': 3328} |
| `systemdProcesses` | {'int': 3328} |
| `systemdPssKb` | {'int': 3328} |
| `tmpfsDevShmKb` | {'int': 3328} |
| `tmpfsOtherKb` | {'int': 3328} |
| `tmpfsRunKb` | {'int': 3328} |
| `tmpfsRunUserKb` | {'int': 3328} |
| `tmpfsTailnetKb` | {'int': 3328} |
| `tmpfsTotalUsedKb` | {'int': 3328} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3328} |
| `boundedLogPssKb` | {'int': 3328} |
| `boxNodeOtherPssKb` | {'int': 3328} |
| `boxSystemPssKb` | {'int': 3328} |
| `cookiePersistPssKb` | {'int': 3328} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3328} |
| `desktopOtherPssKb` | {'int': 3328} |
| `egressTunnelPssKb` | {'int': 3328} |
| `execDaemonPrimaryPssKb` | {'int': 3328} |
| `execDaemonWindowProcesses` | {'int': 3328} |
| `execDaemonWindowPssKb` | {'int': 3328} |
| `exitWatchPssKb` | {'int': 3328} |
| `kind` | {'str': 3328} |
| `memoryTuning` | {'bool': 3328} |
| `memoryWatchPssKb` | {'int': 3328} |
| `picomPssKb` | {'int': 3328} |
| `playwrightServerPssKb` | {'int': 3328} |
| `playwrightWorkerPssKb` | {'int': 3328} |
| `sandHostPssKb` | {'int': 3328} |
| `sessionSyncPssKb` | {'int': 3328} |
| `storeFusePssKb` | {'int': 3328} |
| `supervisorPssKb` | {'int': 3328} |
| `systemdJournaldPssKb` | {'int': 3328} |
| `systemdOtherPssKb` | {'int': 3328} |
| `trustAnchorsPssKb` | {'int': 3328} |
| `uaGovernorPssKb` | {'int': 3328} |
| `unrecognizedNodeProcesses` | {'int': 3328} |
| `unrecognizedNodePssKb` | {'int': 3328} |
| `unrecognizedOtherPssKb` | {'int': 3328} |
| `webBotAuthPssKb` | {'int': 3328} |
| `websockifyPssKb` | {'int': 3328} |
| `windowRouterPssKb` | {'int': 3328} |
| `x11vncPssKb` | {'int': 3328} |
| `xfcePanelPssKb` | {'int': 3328} |
| `xfwm4PssKb` | {'int': 3328} |
| `xvfbPssKb` | {'int': 3328} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 690} |
| `kind` | {'str': 690} |
| `source` | {'str': 690} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3328 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
