# sandbox_telemetry_parse — 2027-01-02 05:53:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7303562 lines=10436
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4711 |
| `process_role_sample` | 4711 |
| `store_fuse_start` | 1002 |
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
| `chromeBrowserPssKb` | {'int': 4711} |
| `chromeGpuPssKb` | {'int': 4711} |
| `chromeOtherPssKb` | {'int': 4711} |
| `chromeProcesses` | {'int': 4711} |
| `chromeProfiles` | {'int': 4711} |
| `chromeRendererMaxPssKb` | {'int': 4711} |
| `chromeRendererPssKb` | {'int': 4711} |
| `chromeRenderers` | {'int': 4711} |
| `chromeTabs` | {'int': 4711} |
| `chromeTabsProbedProfiles` | {'int': 4711} |
| `chromeUtilityPssKb` | {'int': 4711} |
| `desktopPssKb` | {'int': 4711} |
| `hostPssKb` | {'int': 4711} |
| `initMode` | {'str': 4711} |
| `kind` | {'str': 4711} |
| `memAvailableKb` | {'int': 4711} |
| `memTotalKb` | {'int': 4711} |
| `memoryTuning` | {'bool': 4711} |
| `otherPssKb` | {'int': 4711} |
| `processes` | {'int': 4711} |
| `pssFallbackProcesses` | {'int': 4711} |
| `pssShmemKb` | {'int': 4711} |
| `shmemKb` | {'int': 4711} |
| `systemdProcesses` | {'int': 4711} |
| `systemdPssKb` | {'int': 4711} |
| `tmpfsDevShmKb` | {'int': 4711} |
| `tmpfsOtherKb` | {'int': 4711} |
| `tmpfsRunKb` | {'int': 4711} |
| `tmpfsRunUserKb` | {'int': 4711} |
| `tmpfsTailnetKb` | {'int': 4711} |
| `tmpfsTotalUsedKb` | {'int': 4711} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4711} |
| `boundedLogPssKb` | {'int': 4711} |
| `boxNodeOtherPssKb` | {'int': 4711} |
| `boxSystemPssKb` | {'int': 4711} |
| `cookiePersistPssKb` | {'int': 4711} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4711} |
| `desktopOtherPssKb` | {'int': 4711} |
| `egressTunnelPssKb` | {'int': 4711} |
| `execDaemonPrimaryPssKb` | {'int': 4711} |
| `execDaemonWindowProcesses` | {'int': 4711} |
| `execDaemonWindowPssKb` | {'int': 4711} |
| `exitWatchPssKb` | {'int': 4711} |
| `kind` | {'str': 4711} |
| `memoryTuning` | {'bool': 4711} |
| `memoryWatchPssKb` | {'int': 4711} |
| `picomPssKb` | {'int': 4711} |
| `playwrightServerPssKb` | {'int': 4711} |
| `playwrightWorkerPssKb` | {'int': 4711} |
| `sandHostPssKb` | {'int': 4711} |
| `sessionSyncPssKb` | {'int': 4711} |
| `storeFusePssKb` | {'int': 4711} |
| `supervisorPssKb` | {'int': 4711} |
| `systemdJournaldPssKb` | {'int': 4711} |
| `systemdOtherPssKb` | {'int': 4711} |
| `trustAnchorsPssKb` | {'int': 4711} |
| `uaGovernorPssKb` | {'int': 4711} |
| `unrecognizedNodeProcesses` | {'int': 4711} |
| `unrecognizedNodePssKb` | {'int': 4711} |
| `unrecognizedOtherPssKb` | {'int': 4711} |
| `webBotAuthPssKb` | {'int': 4711} |
| `websockifyPssKb` | {'int': 4711} |
| `windowRouterPssKb` | {'int': 4711} |
| `x11vncPssKb` | {'int': 4711} |
| `xfcePanelPssKb` | {'int': 4711} |
| `xfwm4PssKb` | {'int': 4711} |
| `xvfbPssKb` | {'int': 4711} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1002} |
| `kind` | {'str': 1002} |
| `source` | {'str': 1002} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4711 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
