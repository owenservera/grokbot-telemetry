# sandbox_telemetry_parse — 2026-12-30 16:52:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3380412 lines=4801
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2182 |
| `process_role_sample` | 2182 |
| `store_fuse_start` | 429 |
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
| `chromeBrowserPssKb` | {'int': 2182} |
| `chromeGpuPssKb` | {'int': 2182} |
| `chromeOtherPssKb` | {'int': 2182} |
| `chromeProcesses` | {'int': 2182} |
| `chromeProfiles` | {'int': 2182} |
| `chromeRendererMaxPssKb` | {'int': 2182} |
| `chromeRendererPssKb` | {'int': 2182} |
| `chromeRenderers` | {'int': 2182} |
| `chromeTabs` | {'int': 2182} |
| `chromeTabsProbedProfiles` | {'int': 2182} |
| `chromeUtilityPssKb` | {'int': 2182} |
| `desktopPssKb` | {'int': 2182} |
| `hostPssKb` | {'int': 2182} |
| `initMode` | {'str': 2182} |
| `kind` | {'str': 2182} |
| `memAvailableKb` | {'int': 2182} |
| `memTotalKb` | {'int': 2182} |
| `memoryTuning` | {'bool': 2182} |
| `otherPssKb` | {'int': 2182} |
| `processes` | {'int': 2182} |
| `pssFallbackProcesses` | {'int': 2182} |
| `pssShmemKb` | {'int': 2182} |
| `shmemKb` | {'int': 2182} |
| `systemdProcesses` | {'int': 2182} |
| `systemdPssKb` | {'int': 2182} |
| `tmpfsDevShmKb` | {'int': 2182} |
| `tmpfsOtherKb` | {'int': 2182} |
| `tmpfsRunKb` | {'int': 2182} |
| `tmpfsRunUserKb` | {'int': 2182} |
| `tmpfsTailnetKb` | {'int': 2182} |
| `tmpfsTotalUsedKb` | {'int': 2182} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2182} |
| `boundedLogPssKb` | {'int': 2182} |
| `boxNodeOtherPssKb` | {'int': 2182} |
| `boxSystemPssKb` | {'int': 2182} |
| `cookiePersistPssKb` | {'int': 2182} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2182} |
| `desktopOtherPssKb` | {'int': 2182} |
| `egressTunnelPssKb` | {'int': 2182} |
| `execDaemonPrimaryPssKb` | {'int': 2182} |
| `execDaemonWindowProcesses` | {'int': 2182} |
| `execDaemonWindowPssKb` | {'int': 2182} |
| `exitWatchPssKb` | {'int': 2182} |
| `kind` | {'str': 2182} |
| `memoryTuning` | {'bool': 2182} |
| `memoryWatchPssKb` | {'int': 2182} |
| `picomPssKb` | {'int': 2182} |
| `playwrightServerPssKb` | {'int': 2182} |
| `playwrightWorkerPssKb` | {'int': 2182} |
| `sandHostPssKb` | {'int': 2182} |
| `sessionSyncPssKb` | {'int': 2182} |
| `storeFusePssKb` | {'int': 2182} |
| `supervisorPssKb` | {'int': 2182} |
| `systemdJournaldPssKb` | {'int': 2182} |
| `systemdOtherPssKb` | {'int': 2182} |
| `trustAnchorsPssKb` | {'int': 2182} |
| `uaGovernorPssKb` | {'int': 2182} |
| `unrecognizedNodeProcesses` | {'int': 2182} |
| `unrecognizedNodePssKb` | {'int': 2182} |
| `unrecognizedOtherPssKb` | {'int': 2182} |
| `webBotAuthPssKb` | {'int': 2182} |
| `websockifyPssKb` | {'int': 2182} |
| `windowRouterPssKb` | {'int': 2182} |
| `x11vncPssKb` | {'int': 2182} |
| `xfcePanelPssKb` | {'int': 2182} |
| `xfwm4PssKb` | {'int': 2182} |
| `xvfbPssKb` | {'int': 2182} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 429} |
| `kind` | {'str': 429} |
| `source` | {'str': 429} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2182 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
