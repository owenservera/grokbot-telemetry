# sandbox_telemetry_parse — 2026-12-28 18:56:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=312187 lines=453
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 201 |
| `process_role_sample` | 201 |
| `store_fuse_start` | 43 |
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
| `chromeBrowserPssKb` | {'int': 201} |
| `chromeGpuPssKb` | {'int': 201} |
| `chromeOtherPssKb` | {'int': 201} |
| `chromeProcesses` | {'int': 201} |
| `chromeProfiles` | {'int': 201} |
| `chromeRendererMaxPssKb` | {'int': 201} |
| `chromeRendererPssKb` | {'int': 201} |
| `chromeRenderers` | {'int': 201} |
| `chromeTabs` | {'int': 201} |
| `chromeTabsProbedProfiles` | {'int': 201} |
| `chromeUtilityPssKb` | {'int': 201} |
| `desktopPssKb` | {'int': 201} |
| `hostPssKb` | {'int': 201} |
| `initMode` | {'str': 201} |
| `kind` | {'str': 201} |
| `memAvailableKb` | {'int': 201} |
| `memTotalKb` | {'int': 201} |
| `memoryTuning` | {'bool': 201} |
| `otherPssKb` | {'int': 201} |
| `processes` | {'int': 201} |
| `pssFallbackProcesses` | {'int': 201} |
| `pssShmemKb` | {'int': 201} |
| `shmemKb` | {'int': 201} |
| `systemdProcesses` | {'int': 201} |
| `systemdPssKb` | {'int': 201} |
| `tmpfsDevShmKb` | {'int': 201} |
| `tmpfsOtherKb` | {'int': 201} |
| `tmpfsRunKb` | {'int': 201} |
| `tmpfsRunUserKb` | {'int': 201} |
| `tmpfsTailnetKb` | {'int': 201} |
| `tmpfsTotalUsedKb` | {'int': 201} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 201} |
| `boundedLogPssKb` | {'int': 201} |
| `boxNodeOtherPssKb` | {'int': 201} |
| `boxSystemPssKb` | {'int': 201} |
| `cookiePersistPssKb` | {'int': 201} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 201} |
| `desktopOtherPssKb` | {'int': 201} |
| `egressTunnelPssKb` | {'int': 201} |
| `execDaemonPrimaryPssKb` | {'int': 201} |
| `execDaemonWindowProcesses` | {'int': 201} |
| `execDaemonWindowPssKb` | {'int': 201} |
| `exitWatchPssKb` | {'int': 201} |
| `kind` | {'str': 201} |
| `memoryTuning` | {'bool': 201} |
| `memoryWatchPssKb` | {'int': 201} |
| `picomPssKb` | {'int': 201} |
| `playwrightServerPssKb` | {'int': 201} |
| `playwrightWorkerPssKb` | {'int': 201} |
| `sandHostPssKb` | {'int': 201} |
| `sessionSyncPssKb` | {'int': 201} |
| `storeFusePssKb` | {'int': 201} |
| `supervisorPssKb` | {'int': 201} |
| `systemdJournaldPssKb` | {'int': 201} |
| `systemdOtherPssKb` | {'int': 201} |
| `trustAnchorsPssKb` | {'int': 201} |
| `uaGovernorPssKb` | {'int': 201} |
| `unrecognizedNodeProcesses` | {'int': 201} |
| `unrecognizedNodePssKb` | {'int': 201} |
| `unrecognizedOtherPssKb` | {'int': 201} |
| `webBotAuthPssKb` | {'int': 201} |
| `websockifyPssKb` | {'int': 201} |
| `windowRouterPssKb` | {'int': 201} |
| `x11vncPssKb` | {'int': 201} |
| `xfcePanelPssKb` | {'int': 201} |
| `xfwm4PssKb` | {'int': 201} |
| `xvfbPssKb` | {'int': 201} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 43} |
| `kind` | {'str': 43} |
| `source` | {'str': 43} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=201 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
