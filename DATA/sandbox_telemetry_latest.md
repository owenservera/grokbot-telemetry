# sandbox_telemetry_parse — 2027-01-02 16:03:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7965513 lines=11379
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5138 |
| `process_role_sample` | 5138 |
| `store_fuse_start` | 1091 |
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
| `chromeBrowserPssKb` | {'int': 5138} |
| `chromeGpuPssKb` | {'int': 5138} |
| `chromeOtherPssKb` | {'int': 5138} |
| `chromeProcesses` | {'int': 5138} |
| `chromeProfiles` | {'int': 5138} |
| `chromeRendererMaxPssKb` | {'int': 5138} |
| `chromeRendererPssKb` | {'int': 5138} |
| `chromeRenderers` | {'int': 5138} |
| `chromeTabs` | {'int': 5138} |
| `chromeTabsProbedProfiles` | {'int': 5138} |
| `chromeUtilityPssKb` | {'int': 5138} |
| `desktopPssKb` | {'int': 5138} |
| `hostPssKb` | {'int': 5138} |
| `initMode` | {'str': 5138} |
| `kind` | {'str': 5138} |
| `memAvailableKb` | {'int': 5138} |
| `memTotalKb` | {'int': 5138} |
| `memoryTuning` | {'bool': 5138} |
| `otherPssKb` | {'int': 5138} |
| `processes` | {'int': 5138} |
| `pssFallbackProcesses` | {'int': 5138} |
| `pssShmemKb` | {'int': 5138} |
| `shmemKb` | {'int': 5138} |
| `systemdProcesses` | {'int': 5138} |
| `systemdPssKb` | {'int': 5138} |
| `tmpfsDevShmKb` | {'int': 5138} |
| `tmpfsOtherKb` | {'int': 5138} |
| `tmpfsRunKb` | {'int': 5138} |
| `tmpfsRunUserKb` | {'int': 5138} |
| `tmpfsTailnetKb` | {'int': 5138} |
| `tmpfsTotalUsedKb` | {'int': 5138} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5138} |
| `boundedLogPssKb` | {'int': 5138} |
| `boxNodeOtherPssKb` | {'int': 5138} |
| `boxSystemPssKb` | {'int': 5138} |
| `cookiePersistPssKb` | {'int': 5138} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5138} |
| `desktopOtherPssKb` | {'int': 5138} |
| `egressTunnelPssKb` | {'int': 5138} |
| `execDaemonPrimaryPssKb` | {'int': 5138} |
| `execDaemonWindowProcesses` | {'int': 5138} |
| `execDaemonWindowPssKb` | {'int': 5138} |
| `exitWatchPssKb` | {'int': 5138} |
| `kind` | {'str': 5138} |
| `memoryTuning` | {'bool': 5138} |
| `memoryWatchPssKb` | {'int': 5138} |
| `picomPssKb` | {'int': 5138} |
| `playwrightServerPssKb` | {'int': 5138} |
| `playwrightWorkerPssKb` | {'int': 5138} |
| `sandHostPssKb` | {'int': 5138} |
| `sessionSyncPssKb` | {'int': 5138} |
| `storeFusePssKb` | {'int': 5138} |
| `supervisorPssKb` | {'int': 5138} |
| `systemdJournaldPssKb` | {'int': 5138} |
| `systemdOtherPssKb` | {'int': 5138} |
| `trustAnchorsPssKb` | {'int': 5138} |
| `uaGovernorPssKb` | {'int': 5138} |
| `unrecognizedNodeProcesses` | {'int': 5138} |
| `unrecognizedNodePssKb` | {'int': 5138} |
| `unrecognizedOtherPssKb` | {'int': 5138} |
| `webBotAuthPssKb` | {'int': 5138} |
| `websockifyPssKb` | {'int': 5138} |
| `windowRouterPssKb` | {'int': 5138} |
| `x11vncPssKb` | {'int': 5138} |
| `xfcePanelPssKb` | {'int': 5138} |
| `xfwm4PssKb` | {'int': 5138} |
| `xvfbPssKb` | {'int': 5138} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1091} |
| `kind` | {'str': 1091} |
| `source` | {'str': 1091} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5138 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
