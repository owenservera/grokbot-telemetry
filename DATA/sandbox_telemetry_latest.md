# sandbox_telemetry_parse — 2026-12-31 17:05:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4949975 lines=7051
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3194 |
| `process_role_sample` | 3194 |
| `store_fuse_start` | 651 |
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
| `chromeBrowserPssKb` | {'int': 3194} |
| `chromeGpuPssKb` | {'int': 3194} |
| `chromeOtherPssKb` | {'int': 3194} |
| `chromeProcesses` | {'int': 3194} |
| `chromeProfiles` | {'int': 3194} |
| `chromeRendererMaxPssKb` | {'int': 3194} |
| `chromeRendererPssKb` | {'int': 3194} |
| `chromeRenderers` | {'int': 3194} |
| `chromeTabs` | {'int': 3194} |
| `chromeTabsProbedProfiles` | {'int': 3194} |
| `chromeUtilityPssKb` | {'int': 3194} |
| `desktopPssKb` | {'int': 3194} |
| `hostPssKb` | {'int': 3194} |
| `initMode` | {'str': 3194} |
| `kind` | {'str': 3194} |
| `memAvailableKb` | {'int': 3194} |
| `memTotalKb` | {'int': 3194} |
| `memoryTuning` | {'bool': 3194} |
| `otherPssKb` | {'int': 3194} |
| `processes` | {'int': 3194} |
| `pssFallbackProcesses` | {'int': 3194} |
| `pssShmemKb` | {'int': 3194} |
| `shmemKb` | {'int': 3194} |
| `systemdProcesses` | {'int': 3194} |
| `systemdPssKb` | {'int': 3194} |
| `tmpfsDevShmKb` | {'int': 3194} |
| `tmpfsOtherKb` | {'int': 3194} |
| `tmpfsRunKb` | {'int': 3194} |
| `tmpfsRunUserKb` | {'int': 3194} |
| `tmpfsTailnetKb` | {'int': 3194} |
| `tmpfsTotalUsedKb` | {'int': 3194} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3194} |
| `boundedLogPssKb` | {'int': 3194} |
| `boxNodeOtherPssKb` | {'int': 3194} |
| `boxSystemPssKb` | {'int': 3194} |
| `cookiePersistPssKb` | {'int': 3194} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3194} |
| `desktopOtherPssKb` | {'int': 3194} |
| `egressTunnelPssKb` | {'int': 3194} |
| `execDaemonPrimaryPssKb` | {'int': 3194} |
| `execDaemonWindowProcesses` | {'int': 3194} |
| `execDaemonWindowPssKb` | {'int': 3194} |
| `exitWatchPssKb` | {'int': 3194} |
| `kind` | {'str': 3194} |
| `memoryTuning` | {'bool': 3194} |
| `memoryWatchPssKb` | {'int': 3194} |
| `picomPssKb` | {'int': 3194} |
| `playwrightServerPssKb` | {'int': 3194} |
| `playwrightWorkerPssKb` | {'int': 3194} |
| `sandHostPssKb` | {'int': 3194} |
| `sessionSyncPssKb` | {'int': 3194} |
| `storeFusePssKb` | {'int': 3194} |
| `supervisorPssKb` | {'int': 3194} |
| `systemdJournaldPssKb` | {'int': 3194} |
| `systemdOtherPssKb` | {'int': 3194} |
| `trustAnchorsPssKb` | {'int': 3194} |
| `uaGovernorPssKb` | {'int': 3194} |
| `unrecognizedNodeProcesses` | {'int': 3194} |
| `unrecognizedNodePssKb` | {'int': 3194} |
| `unrecognizedOtherPssKb` | {'int': 3194} |
| `webBotAuthPssKb` | {'int': 3194} |
| `websockifyPssKb` | {'int': 3194} |
| `windowRouterPssKb` | {'int': 3194} |
| `x11vncPssKb` | {'int': 3194} |
| `xfcePanelPssKb` | {'int': 3194} |
| `xfwm4PssKb` | {'int': 3194} |
| `xvfbPssKb` | {'int': 3194} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 651} |
| `kind` | {'str': 651} |
| `source` | {'str': 651} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3194 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
