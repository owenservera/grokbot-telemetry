# sandbox_telemetry_parse — 2026-12-29 20:41:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2042083 lines=2903
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1318 |
| `process_role_sample` | 1318 |
| `store_fuse_start` | 259 |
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
| `chromeBrowserPssKb` | {'int': 1318} |
| `chromeGpuPssKb` | {'int': 1318} |
| `chromeOtherPssKb` | {'int': 1318} |
| `chromeProcesses` | {'int': 1318} |
| `chromeProfiles` | {'int': 1318} |
| `chromeRendererMaxPssKb` | {'int': 1318} |
| `chromeRendererPssKb` | {'int': 1318} |
| `chromeRenderers` | {'int': 1318} |
| `chromeTabs` | {'int': 1318} |
| `chromeTabsProbedProfiles` | {'int': 1318} |
| `chromeUtilityPssKb` | {'int': 1318} |
| `desktopPssKb` | {'int': 1318} |
| `hostPssKb` | {'int': 1318} |
| `initMode` | {'str': 1318} |
| `kind` | {'str': 1318} |
| `memAvailableKb` | {'int': 1318} |
| `memTotalKb` | {'int': 1318} |
| `memoryTuning` | {'bool': 1318} |
| `otherPssKb` | {'int': 1318} |
| `processes` | {'int': 1318} |
| `pssFallbackProcesses` | {'int': 1318} |
| `pssShmemKb` | {'int': 1318} |
| `shmemKb` | {'int': 1318} |
| `systemdProcesses` | {'int': 1318} |
| `systemdPssKb` | {'int': 1318} |
| `tmpfsDevShmKb` | {'int': 1318} |
| `tmpfsOtherKb` | {'int': 1318} |
| `tmpfsRunKb` | {'int': 1318} |
| `tmpfsRunUserKb` | {'int': 1318} |
| `tmpfsTailnetKb` | {'int': 1318} |
| `tmpfsTotalUsedKb` | {'int': 1318} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1318} |
| `boundedLogPssKb` | {'int': 1318} |
| `boxNodeOtherPssKb` | {'int': 1318} |
| `boxSystemPssKb` | {'int': 1318} |
| `cookiePersistPssKb` | {'int': 1318} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1318} |
| `desktopOtherPssKb` | {'int': 1318} |
| `egressTunnelPssKb` | {'int': 1318} |
| `execDaemonPrimaryPssKb` | {'int': 1318} |
| `execDaemonWindowProcesses` | {'int': 1318} |
| `execDaemonWindowPssKb` | {'int': 1318} |
| `exitWatchPssKb` | {'int': 1318} |
| `kind` | {'str': 1318} |
| `memoryTuning` | {'bool': 1318} |
| `memoryWatchPssKb` | {'int': 1318} |
| `picomPssKb` | {'int': 1318} |
| `playwrightServerPssKb` | {'int': 1318} |
| `playwrightWorkerPssKb` | {'int': 1318} |
| `sandHostPssKb` | {'int': 1318} |
| `sessionSyncPssKb` | {'int': 1318} |
| `storeFusePssKb` | {'int': 1318} |
| `supervisorPssKb` | {'int': 1318} |
| `systemdJournaldPssKb` | {'int': 1318} |
| `systemdOtherPssKb` | {'int': 1318} |
| `trustAnchorsPssKb` | {'int': 1318} |
| `uaGovernorPssKb` | {'int': 1318} |
| `unrecognizedNodeProcesses` | {'int': 1318} |
| `unrecognizedNodePssKb` | {'int': 1318} |
| `unrecognizedOtherPssKb` | {'int': 1318} |
| `webBotAuthPssKb` | {'int': 1318} |
| `websockifyPssKb` | {'int': 1318} |
| `windowRouterPssKb` | {'int': 1318} |
| `x11vncPssKb` | {'int': 1318} |
| `xfcePanelPssKb` | {'int': 1318} |
| `xfwm4PssKb` | {'int': 1318} |
| `xvfbPssKb` | {'int': 1318} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 259} |
| `kind` | {'str': 259} |
| `source` | {'str': 259} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1318 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
