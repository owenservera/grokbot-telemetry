# sandbox_telemetry_parse — 2027-01-02 05:03:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7249127 lines=10356
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4676 |
| `process_role_sample` | 4676 |
| `store_fuse_start` | 992 |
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
| `chromeBrowserPssKb` | {'int': 4676} |
| `chromeGpuPssKb` | {'int': 4676} |
| `chromeOtherPssKb` | {'int': 4676} |
| `chromeProcesses` | {'int': 4676} |
| `chromeProfiles` | {'int': 4676} |
| `chromeRendererMaxPssKb` | {'int': 4676} |
| `chromeRendererPssKb` | {'int': 4676} |
| `chromeRenderers` | {'int': 4676} |
| `chromeTabs` | {'int': 4676} |
| `chromeTabsProbedProfiles` | {'int': 4676} |
| `chromeUtilityPssKb` | {'int': 4676} |
| `desktopPssKb` | {'int': 4676} |
| `hostPssKb` | {'int': 4676} |
| `initMode` | {'str': 4676} |
| `kind` | {'str': 4676} |
| `memAvailableKb` | {'int': 4676} |
| `memTotalKb` | {'int': 4676} |
| `memoryTuning` | {'bool': 4676} |
| `otherPssKb` | {'int': 4676} |
| `processes` | {'int': 4676} |
| `pssFallbackProcesses` | {'int': 4676} |
| `pssShmemKb` | {'int': 4676} |
| `shmemKb` | {'int': 4676} |
| `systemdProcesses` | {'int': 4676} |
| `systemdPssKb` | {'int': 4676} |
| `tmpfsDevShmKb` | {'int': 4676} |
| `tmpfsOtherKb` | {'int': 4676} |
| `tmpfsRunKb` | {'int': 4676} |
| `tmpfsRunUserKb` | {'int': 4676} |
| `tmpfsTailnetKb` | {'int': 4676} |
| `tmpfsTotalUsedKb` | {'int': 4676} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4676} |
| `boundedLogPssKb` | {'int': 4676} |
| `boxNodeOtherPssKb` | {'int': 4676} |
| `boxSystemPssKb` | {'int': 4676} |
| `cookiePersistPssKb` | {'int': 4676} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4676} |
| `desktopOtherPssKb` | {'int': 4676} |
| `egressTunnelPssKb` | {'int': 4676} |
| `execDaemonPrimaryPssKb` | {'int': 4676} |
| `execDaemonWindowProcesses` | {'int': 4676} |
| `execDaemonWindowPssKb` | {'int': 4676} |
| `exitWatchPssKb` | {'int': 4676} |
| `kind` | {'str': 4676} |
| `memoryTuning` | {'bool': 4676} |
| `memoryWatchPssKb` | {'int': 4676} |
| `picomPssKb` | {'int': 4676} |
| `playwrightServerPssKb` | {'int': 4676} |
| `playwrightWorkerPssKb` | {'int': 4676} |
| `sandHostPssKb` | {'int': 4676} |
| `sessionSyncPssKb` | {'int': 4676} |
| `storeFusePssKb` | {'int': 4676} |
| `supervisorPssKb` | {'int': 4676} |
| `systemdJournaldPssKb` | {'int': 4676} |
| `systemdOtherPssKb` | {'int': 4676} |
| `trustAnchorsPssKb` | {'int': 4676} |
| `uaGovernorPssKb` | {'int': 4676} |
| `unrecognizedNodeProcesses` | {'int': 4676} |
| `unrecognizedNodePssKb` | {'int': 4676} |
| `unrecognizedOtherPssKb` | {'int': 4676} |
| `webBotAuthPssKb` | {'int': 4676} |
| `websockifyPssKb` | {'int': 4676} |
| `windowRouterPssKb` | {'int': 4676} |
| `x11vncPssKb` | {'int': 4676} |
| `xfcePanelPssKb` | {'int': 4676} |
| `xfwm4PssKb` | {'int': 4676} |
| `xvfbPssKb` | {'int': 4676} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 992} |
| `kind` | {'str': 992} |
| `source` | {'str': 992} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4676 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
