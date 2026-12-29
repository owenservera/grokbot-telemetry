# sandbox_telemetry_parse — 2026-12-29 02:47:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=845303 lines=1209
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 545 |
| `process_role_sample` | 545 |
| `store_fuse_start` | 111 |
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
| `chromeBrowserPssKb` | {'int': 545} |
| `chromeGpuPssKb` | {'int': 545} |
| `chromeOtherPssKb` | {'int': 545} |
| `chromeProcesses` | {'int': 545} |
| `chromeProfiles` | {'int': 545} |
| `chromeRendererMaxPssKb` | {'int': 545} |
| `chromeRendererPssKb` | {'int': 545} |
| `chromeRenderers` | {'int': 545} |
| `chromeTabs` | {'int': 545} |
| `chromeTabsProbedProfiles` | {'int': 545} |
| `chromeUtilityPssKb` | {'int': 545} |
| `desktopPssKb` | {'int': 545} |
| `hostPssKb` | {'int': 545} |
| `initMode` | {'str': 545} |
| `kind` | {'str': 545} |
| `memAvailableKb` | {'int': 545} |
| `memTotalKb` | {'int': 545} |
| `memoryTuning` | {'bool': 545} |
| `otherPssKb` | {'int': 545} |
| `processes` | {'int': 545} |
| `pssFallbackProcesses` | {'int': 545} |
| `pssShmemKb` | {'int': 545} |
| `shmemKb` | {'int': 545} |
| `systemdProcesses` | {'int': 545} |
| `systemdPssKb` | {'int': 545} |
| `tmpfsDevShmKb` | {'int': 545} |
| `tmpfsOtherKb` | {'int': 545} |
| `tmpfsRunKb` | {'int': 545} |
| `tmpfsRunUserKb` | {'int': 545} |
| `tmpfsTailnetKb` | {'int': 545} |
| `tmpfsTotalUsedKb` | {'int': 545} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 545} |
| `boundedLogPssKb` | {'int': 545} |
| `boxNodeOtherPssKb` | {'int': 545} |
| `boxSystemPssKb` | {'int': 545} |
| `cookiePersistPssKb` | {'int': 545} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 545} |
| `desktopOtherPssKb` | {'int': 545} |
| `egressTunnelPssKb` | {'int': 545} |
| `execDaemonPrimaryPssKb` | {'int': 545} |
| `execDaemonWindowProcesses` | {'int': 545} |
| `execDaemonWindowPssKb` | {'int': 545} |
| `exitWatchPssKb` | {'int': 545} |
| `kind` | {'str': 545} |
| `memoryTuning` | {'bool': 545} |
| `memoryWatchPssKb` | {'int': 545} |
| `picomPssKb` | {'int': 545} |
| `playwrightServerPssKb` | {'int': 545} |
| `playwrightWorkerPssKb` | {'int': 545} |
| `sandHostPssKb` | {'int': 545} |
| `sessionSyncPssKb` | {'int': 545} |
| `storeFusePssKb` | {'int': 545} |
| `supervisorPssKb` | {'int': 545} |
| `systemdJournaldPssKb` | {'int': 545} |
| `systemdOtherPssKb` | {'int': 545} |
| `trustAnchorsPssKb` | {'int': 545} |
| `uaGovernorPssKb` | {'int': 545} |
| `unrecognizedNodeProcesses` | {'int': 545} |
| `unrecognizedNodePssKb` | {'int': 545} |
| `unrecognizedOtherPssKb` | {'int': 545} |
| `webBotAuthPssKb` | {'int': 545} |
| `websockifyPssKb` | {'int': 545} |
| `windowRouterPssKb` | {'int': 545} |
| `x11vncPssKb` | {'int': 545} |
| `xfcePanelPssKb` | {'int': 545} |
| `xfwm4PssKb` | {'int': 545} |
| `xvfbPssKb` | {'int': 545} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 111} |
| `kind` | {'str': 111} |
| `source` | {'str': 111} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=545 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
