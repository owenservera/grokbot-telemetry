# sandbox_telemetry_parse — 2027-01-01 01:46:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5496306 lines=7840
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3546 |
| `process_role_sample` | 3546 |
| `store_fuse_start` | 736 |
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
| `chromeBrowserPssKb` | {'int': 3546} |
| `chromeGpuPssKb` | {'int': 3546} |
| `chromeOtherPssKb` | {'int': 3546} |
| `chromeProcesses` | {'int': 3546} |
| `chromeProfiles` | {'int': 3546} |
| `chromeRendererMaxPssKb` | {'int': 3546} |
| `chromeRendererPssKb` | {'int': 3546} |
| `chromeRenderers` | {'int': 3546} |
| `chromeTabs` | {'int': 3546} |
| `chromeTabsProbedProfiles` | {'int': 3546} |
| `chromeUtilityPssKb` | {'int': 3546} |
| `desktopPssKb` | {'int': 3546} |
| `hostPssKb` | {'int': 3546} |
| `initMode` | {'str': 3546} |
| `kind` | {'str': 3546} |
| `memAvailableKb` | {'int': 3546} |
| `memTotalKb` | {'int': 3546} |
| `memoryTuning` | {'bool': 3546} |
| `otherPssKb` | {'int': 3546} |
| `processes` | {'int': 3546} |
| `pssFallbackProcesses` | {'int': 3546} |
| `pssShmemKb` | {'int': 3546} |
| `shmemKb` | {'int': 3546} |
| `systemdProcesses` | {'int': 3546} |
| `systemdPssKb` | {'int': 3546} |
| `tmpfsDevShmKb` | {'int': 3546} |
| `tmpfsOtherKb` | {'int': 3546} |
| `tmpfsRunKb` | {'int': 3546} |
| `tmpfsRunUserKb` | {'int': 3546} |
| `tmpfsTailnetKb` | {'int': 3546} |
| `tmpfsTotalUsedKb` | {'int': 3546} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3546} |
| `boundedLogPssKb` | {'int': 3546} |
| `boxNodeOtherPssKb` | {'int': 3546} |
| `boxSystemPssKb` | {'int': 3546} |
| `cookiePersistPssKb` | {'int': 3546} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3546} |
| `desktopOtherPssKb` | {'int': 3546} |
| `egressTunnelPssKb` | {'int': 3546} |
| `execDaemonPrimaryPssKb` | {'int': 3546} |
| `execDaemonWindowProcesses` | {'int': 3546} |
| `execDaemonWindowPssKb` | {'int': 3546} |
| `exitWatchPssKb` | {'int': 3546} |
| `kind` | {'str': 3546} |
| `memoryTuning` | {'bool': 3546} |
| `memoryWatchPssKb` | {'int': 3546} |
| `picomPssKb` | {'int': 3546} |
| `playwrightServerPssKb` | {'int': 3546} |
| `playwrightWorkerPssKb` | {'int': 3546} |
| `sandHostPssKb` | {'int': 3546} |
| `sessionSyncPssKb` | {'int': 3546} |
| `storeFusePssKb` | {'int': 3546} |
| `supervisorPssKb` | {'int': 3546} |
| `systemdJournaldPssKb` | {'int': 3546} |
| `systemdOtherPssKb` | {'int': 3546} |
| `trustAnchorsPssKb` | {'int': 3546} |
| `uaGovernorPssKb` | {'int': 3546} |
| `unrecognizedNodeProcesses` | {'int': 3546} |
| `unrecognizedNodePssKb` | {'int': 3546} |
| `unrecognizedOtherPssKb` | {'int': 3546} |
| `webBotAuthPssKb` | {'int': 3546} |
| `websockifyPssKb` | {'int': 3546} |
| `windowRouterPssKb` | {'int': 3546} |
| `x11vncPssKb` | {'int': 3546} |
| `xfcePanelPssKb` | {'int': 3546} |
| `xfwm4PssKb` | {'int': 3546} |
| `xvfbPssKb` | {'int': 3546} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 736} |
| `kind` | {'str': 736} |
| `source` | {'str': 736} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3546 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
