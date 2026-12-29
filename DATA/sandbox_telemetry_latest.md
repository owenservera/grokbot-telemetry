# sandbox_telemetry_parse — 2026-12-29 12:48:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1515741 lines=2159
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 978 |
| `process_role_sample` | 978 |
| `store_fuse_start` | 195 |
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
| `chromeBrowserPssKb` | {'int': 978} |
| `chromeGpuPssKb` | {'int': 978} |
| `chromeOtherPssKb` | {'int': 978} |
| `chromeProcesses` | {'int': 978} |
| `chromeProfiles` | {'int': 978} |
| `chromeRendererMaxPssKb` | {'int': 978} |
| `chromeRendererPssKb` | {'int': 978} |
| `chromeRenderers` | {'int': 978} |
| `chromeTabs` | {'int': 978} |
| `chromeTabsProbedProfiles` | {'int': 978} |
| `chromeUtilityPssKb` | {'int': 978} |
| `desktopPssKb` | {'int': 978} |
| `hostPssKb` | {'int': 978} |
| `initMode` | {'str': 978} |
| `kind` | {'str': 978} |
| `memAvailableKb` | {'int': 978} |
| `memTotalKb` | {'int': 978} |
| `memoryTuning` | {'bool': 978} |
| `otherPssKb` | {'int': 978} |
| `processes` | {'int': 978} |
| `pssFallbackProcesses` | {'int': 978} |
| `pssShmemKb` | {'int': 978} |
| `shmemKb` | {'int': 978} |
| `systemdProcesses` | {'int': 978} |
| `systemdPssKb` | {'int': 978} |
| `tmpfsDevShmKb` | {'int': 978} |
| `tmpfsOtherKb` | {'int': 978} |
| `tmpfsRunKb` | {'int': 978} |
| `tmpfsRunUserKb` | {'int': 978} |
| `tmpfsTailnetKb` | {'int': 978} |
| `tmpfsTotalUsedKb` | {'int': 978} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 978} |
| `boundedLogPssKb` | {'int': 978} |
| `boxNodeOtherPssKb` | {'int': 978} |
| `boxSystemPssKb` | {'int': 978} |
| `cookiePersistPssKb` | {'int': 978} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 978} |
| `desktopOtherPssKb` | {'int': 978} |
| `egressTunnelPssKb` | {'int': 978} |
| `execDaemonPrimaryPssKb` | {'int': 978} |
| `execDaemonWindowProcesses` | {'int': 978} |
| `execDaemonWindowPssKb` | {'int': 978} |
| `exitWatchPssKb` | {'int': 978} |
| `kind` | {'str': 978} |
| `memoryTuning` | {'bool': 978} |
| `memoryWatchPssKb` | {'int': 978} |
| `picomPssKb` | {'int': 978} |
| `playwrightServerPssKb` | {'int': 978} |
| `playwrightWorkerPssKb` | {'int': 978} |
| `sandHostPssKb` | {'int': 978} |
| `sessionSyncPssKb` | {'int': 978} |
| `storeFusePssKb` | {'int': 978} |
| `supervisorPssKb` | {'int': 978} |
| `systemdJournaldPssKb` | {'int': 978} |
| `systemdOtherPssKb` | {'int': 978} |
| `trustAnchorsPssKb` | {'int': 978} |
| `uaGovernorPssKb` | {'int': 978} |
| `unrecognizedNodeProcesses` | {'int': 978} |
| `unrecognizedNodePssKb` | {'int': 978} |
| `unrecognizedOtherPssKb` | {'int': 978} |
| `webBotAuthPssKb` | {'int': 978} |
| `websockifyPssKb` | {'int': 978} |
| `windowRouterPssKb` | {'int': 978} |
| `x11vncPssKb` | {'int': 978} |
| `xfcePanelPssKb` | {'int': 978} |
| `xfwm4PssKb` | {'int': 978} |
| `xvfbPssKb` | {'int': 978} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 195} |
| `kind` | {'str': 195} |
| `source` | {'str': 195} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=978 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
