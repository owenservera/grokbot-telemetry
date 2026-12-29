# sandbox_telemetry_parse — 2026-12-29 21:57:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2125610 lines=3020
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1372 |
| `process_role_sample` | 1372 |
| `store_fuse_start` | 268 |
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
| `chromeBrowserPssKb` | {'int': 1372} |
| `chromeGpuPssKb` | {'int': 1372} |
| `chromeOtherPssKb` | {'int': 1372} |
| `chromeProcesses` | {'int': 1372} |
| `chromeProfiles` | {'int': 1372} |
| `chromeRendererMaxPssKb` | {'int': 1372} |
| `chromeRendererPssKb` | {'int': 1372} |
| `chromeRenderers` | {'int': 1372} |
| `chromeTabs` | {'int': 1372} |
| `chromeTabsProbedProfiles` | {'int': 1372} |
| `chromeUtilityPssKb` | {'int': 1372} |
| `desktopPssKb` | {'int': 1372} |
| `hostPssKb` | {'int': 1372} |
| `initMode` | {'str': 1372} |
| `kind` | {'str': 1372} |
| `memAvailableKb` | {'int': 1372} |
| `memTotalKb` | {'int': 1372} |
| `memoryTuning` | {'bool': 1372} |
| `otherPssKb` | {'int': 1372} |
| `processes` | {'int': 1372} |
| `pssFallbackProcesses` | {'int': 1372} |
| `pssShmemKb` | {'int': 1372} |
| `shmemKb` | {'int': 1372} |
| `systemdProcesses` | {'int': 1372} |
| `systemdPssKb` | {'int': 1372} |
| `tmpfsDevShmKb` | {'int': 1372} |
| `tmpfsOtherKb` | {'int': 1372} |
| `tmpfsRunKb` | {'int': 1372} |
| `tmpfsRunUserKb` | {'int': 1372} |
| `tmpfsTailnetKb` | {'int': 1372} |
| `tmpfsTotalUsedKb` | {'int': 1372} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1372} |
| `boundedLogPssKb` | {'int': 1372} |
| `boxNodeOtherPssKb` | {'int': 1372} |
| `boxSystemPssKb` | {'int': 1372} |
| `cookiePersistPssKb` | {'int': 1372} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1372} |
| `desktopOtherPssKb` | {'int': 1372} |
| `egressTunnelPssKb` | {'int': 1372} |
| `execDaemonPrimaryPssKb` | {'int': 1372} |
| `execDaemonWindowProcesses` | {'int': 1372} |
| `execDaemonWindowPssKb` | {'int': 1372} |
| `exitWatchPssKb` | {'int': 1372} |
| `kind` | {'str': 1372} |
| `memoryTuning` | {'bool': 1372} |
| `memoryWatchPssKb` | {'int': 1372} |
| `picomPssKb` | {'int': 1372} |
| `playwrightServerPssKb` | {'int': 1372} |
| `playwrightWorkerPssKb` | {'int': 1372} |
| `sandHostPssKb` | {'int': 1372} |
| `sessionSyncPssKb` | {'int': 1372} |
| `storeFusePssKb` | {'int': 1372} |
| `supervisorPssKb` | {'int': 1372} |
| `systemdJournaldPssKb` | {'int': 1372} |
| `systemdOtherPssKb` | {'int': 1372} |
| `trustAnchorsPssKb` | {'int': 1372} |
| `uaGovernorPssKb` | {'int': 1372} |
| `unrecognizedNodeProcesses` | {'int': 1372} |
| `unrecognizedNodePssKb` | {'int': 1372} |
| `unrecognizedOtherPssKb` | {'int': 1372} |
| `webBotAuthPssKb` | {'int': 1372} |
| `websockifyPssKb` | {'int': 1372} |
| `windowRouterPssKb` | {'int': 1372} |
| `x11vncPssKb` | {'int': 1372} |
| `xfcePanelPssKb` | {'int': 1372} |
| `xfwm4PssKb` | {'int': 1372} |
| `xvfbPssKb` | {'int': 1372} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 268} |
| `kind` | {'str': 268} |
| `source` | {'str': 268} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1372 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
