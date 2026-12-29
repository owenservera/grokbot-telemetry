# sandbox_telemetry_parse — 2026-12-29 20:11:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2004933 lines=2851
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1294 |
| `process_role_sample` | 1294 |
| `store_fuse_start` | 255 |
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
| `chromeBrowserPssKb` | {'int': 1294} |
| `chromeGpuPssKb` | {'int': 1294} |
| `chromeOtherPssKb` | {'int': 1294} |
| `chromeProcesses` | {'int': 1294} |
| `chromeProfiles` | {'int': 1294} |
| `chromeRendererMaxPssKb` | {'int': 1294} |
| `chromeRendererPssKb` | {'int': 1294} |
| `chromeRenderers` | {'int': 1294} |
| `chromeTabs` | {'int': 1294} |
| `chromeTabsProbedProfiles` | {'int': 1294} |
| `chromeUtilityPssKb` | {'int': 1294} |
| `desktopPssKb` | {'int': 1294} |
| `hostPssKb` | {'int': 1294} |
| `initMode` | {'str': 1294} |
| `kind` | {'str': 1294} |
| `memAvailableKb` | {'int': 1294} |
| `memTotalKb` | {'int': 1294} |
| `memoryTuning` | {'bool': 1294} |
| `otherPssKb` | {'int': 1294} |
| `processes` | {'int': 1294} |
| `pssFallbackProcesses` | {'int': 1294} |
| `pssShmemKb` | {'int': 1294} |
| `shmemKb` | {'int': 1294} |
| `systemdProcesses` | {'int': 1294} |
| `systemdPssKb` | {'int': 1294} |
| `tmpfsDevShmKb` | {'int': 1294} |
| `tmpfsOtherKb` | {'int': 1294} |
| `tmpfsRunKb` | {'int': 1294} |
| `tmpfsRunUserKb` | {'int': 1294} |
| `tmpfsTailnetKb` | {'int': 1294} |
| `tmpfsTotalUsedKb` | {'int': 1294} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1294} |
| `boundedLogPssKb` | {'int': 1294} |
| `boxNodeOtherPssKb` | {'int': 1294} |
| `boxSystemPssKb` | {'int': 1294} |
| `cookiePersistPssKb` | {'int': 1294} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1294} |
| `desktopOtherPssKb` | {'int': 1294} |
| `egressTunnelPssKb` | {'int': 1294} |
| `execDaemonPrimaryPssKb` | {'int': 1294} |
| `execDaemonWindowProcesses` | {'int': 1294} |
| `execDaemonWindowPssKb` | {'int': 1294} |
| `exitWatchPssKb` | {'int': 1294} |
| `kind` | {'str': 1294} |
| `memoryTuning` | {'bool': 1294} |
| `memoryWatchPssKb` | {'int': 1294} |
| `picomPssKb` | {'int': 1294} |
| `playwrightServerPssKb` | {'int': 1294} |
| `playwrightWorkerPssKb` | {'int': 1294} |
| `sandHostPssKb` | {'int': 1294} |
| `sessionSyncPssKb` | {'int': 1294} |
| `storeFusePssKb` | {'int': 1294} |
| `supervisorPssKb` | {'int': 1294} |
| `systemdJournaldPssKb` | {'int': 1294} |
| `systemdOtherPssKb` | {'int': 1294} |
| `trustAnchorsPssKb` | {'int': 1294} |
| `uaGovernorPssKb` | {'int': 1294} |
| `unrecognizedNodeProcesses` | {'int': 1294} |
| `unrecognizedNodePssKb` | {'int': 1294} |
| `unrecognizedOtherPssKb` | {'int': 1294} |
| `webBotAuthPssKb` | {'int': 1294} |
| `websockifyPssKb` | {'int': 1294} |
| `windowRouterPssKb` | {'int': 1294} |
| `x11vncPssKb` | {'int': 1294} |
| `xfcePanelPssKb` | {'int': 1294} |
| `xfwm4PssKb` | {'int': 1294} |
| `xvfbPssKb` | {'int': 1294} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 255} |
| `kind` | {'str': 255} |
| `source` | {'str': 255} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1294 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
