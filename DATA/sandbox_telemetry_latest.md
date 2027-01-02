# sandbox_telemetry_parse — 2027-01-02 16:37:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8013302 lines=11444
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5169 |
| `process_role_sample` | 5169 |
| `store_fuse_start` | 1094 |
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
| `chromeBrowserPssKb` | {'int': 5169} |
| `chromeGpuPssKb` | {'int': 5169} |
| `chromeOtherPssKb` | {'int': 5169} |
| `chromeProcesses` | {'int': 5169} |
| `chromeProfiles` | {'int': 5169} |
| `chromeRendererMaxPssKb` | {'int': 5169} |
| `chromeRendererPssKb` | {'int': 5169} |
| `chromeRenderers` | {'int': 5169} |
| `chromeTabs` | {'int': 5169} |
| `chromeTabsProbedProfiles` | {'int': 5169} |
| `chromeUtilityPssKb` | {'int': 5169} |
| `desktopPssKb` | {'int': 5169} |
| `hostPssKb` | {'int': 5169} |
| `initMode` | {'str': 5169} |
| `kind` | {'str': 5169} |
| `memAvailableKb` | {'int': 5169} |
| `memTotalKb` | {'int': 5169} |
| `memoryTuning` | {'bool': 5169} |
| `otherPssKb` | {'int': 5169} |
| `processes` | {'int': 5169} |
| `pssFallbackProcesses` | {'int': 5169} |
| `pssShmemKb` | {'int': 5169} |
| `shmemKb` | {'int': 5169} |
| `systemdProcesses` | {'int': 5169} |
| `systemdPssKb` | {'int': 5169} |
| `tmpfsDevShmKb` | {'int': 5169} |
| `tmpfsOtherKb` | {'int': 5169} |
| `tmpfsRunKb` | {'int': 5169} |
| `tmpfsRunUserKb` | {'int': 5169} |
| `tmpfsTailnetKb` | {'int': 5169} |
| `tmpfsTotalUsedKb` | {'int': 5169} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5169} |
| `boundedLogPssKb` | {'int': 5169} |
| `boxNodeOtherPssKb` | {'int': 5169} |
| `boxSystemPssKb` | {'int': 5169} |
| `cookiePersistPssKb` | {'int': 5169} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5169} |
| `desktopOtherPssKb` | {'int': 5169} |
| `egressTunnelPssKb` | {'int': 5169} |
| `execDaemonPrimaryPssKb` | {'int': 5169} |
| `execDaemonWindowProcesses` | {'int': 5169} |
| `execDaemonWindowPssKb` | {'int': 5169} |
| `exitWatchPssKb` | {'int': 5169} |
| `kind` | {'str': 5169} |
| `memoryTuning` | {'bool': 5169} |
| `memoryWatchPssKb` | {'int': 5169} |
| `picomPssKb` | {'int': 5169} |
| `playwrightServerPssKb` | {'int': 5169} |
| `playwrightWorkerPssKb` | {'int': 5169} |
| `sandHostPssKb` | {'int': 5169} |
| `sessionSyncPssKb` | {'int': 5169} |
| `storeFusePssKb` | {'int': 5169} |
| `supervisorPssKb` | {'int': 5169} |
| `systemdJournaldPssKb` | {'int': 5169} |
| `systemdOtherPssKb` | {'int': 5169} |
| `trustAnchorsPssKb` | {'int': 5169} |
| `uaGovernorPssKb` | {'int': 5169} |
| `unrecognizedNodeProcesses` | {'int': 5169} |
| `unrecognizedNodePssKb` | {'int': 5169} |
| `unrecognizedOtherPssKb` | {'int': 5169} |
| `webBotAuthPssKb` | {'int': 5169} |
| `websockifyPssKb` | {'int': 5169} |
| `windowRouterPssKb` | {'int': 5169} |
| `x11vncPssKb` | {'int': 5169} |
| `xfcePanelPssKb` | {'int': 5169} |
| `xfwm4PssKb` | {'int': 5169} |
| `xvfbPssKb` | {'int': 5169} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1094} |
| `kind` | {'str': 1094} |
| `source` | {'str': 1094} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5169 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
