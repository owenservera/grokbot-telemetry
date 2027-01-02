# sandbox_telemetry_parse — 2027-01-02 03:34:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7151521 lines=10218
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4613 |
| `process_role_sample` | 4613 |
| `store_fuse_start` | 980 |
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
| `chromeBrowserPssKb` | {'int': 4613} |
| `chromeGpuPssKb` | {'int': 4613} |
| `chromeOtherPssKb` | {'int': 4613} |
| `chromeProcesses` | {'int': 4613} |
| `chromeProfiles` | {'int': 4613} |
| `chromeRendererMaxPssKb` | {'int': 4613} |
| `chromeRendererPssKb` | {'int': 4613} |
| `chromeRenderers` | {'int': 4613} |
| `chromeTabs` | {'int': 4613} |
| `chromeTabsProbedProfiles` | {'int': 4613} |
| `chromeUtilityPssKb` | {'int': 4613} |
| `desktopPssKb` | {'int': 4613} |
| `hostPssKb` | {'int': 4613} |
| `initMode` | {'str': 4613} |
| `kind` | {'str': 4613} |
| `memAvailableKb` | {'int': 4613} |
| `memTotalKb` | {'int': 4613} |
| `memoryTuning` | {'bool': 4613} |
| `otherPssKb` | {'int': 4613} |
| `processes` | {'int': 4613} |
| `pssFallbackProcesses` | {'int': 4613} |
| `pssShmemKb` | {'int': 4613} |
| `shmemKb` | {'int': 4613} |
| `systemdProcesses` | {'int': 4613} |
| `systemdPssKb` | {'int': 4613} |
| `tmpfsDevShmKb` | {'int': 4613} |
| `tmpfsOtherKb` | {'int': 4613} |
| `tmpfsRunKb` | {'int': 4613} |
| `tmpfsRunUserKb` | {'int': 4613} |
| `tmpfsTailnetKb` | {'int': 4613} |
| `tmpfsTotalUsedKb` | {'int': 4613} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4613} |
| `boundedLogPssKb` | {'int': 4613} |
| `boxNodeOtherPssKb` | {'int': 4613} |
| `boxSystemPssKb` | {'int': 4613} |
| `cookiePersistPssKb` | {'int': 4613} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4613} |
| `desktopOtherPssKb` | {'int': 4613} |
| `egressTunnelPssKb` | {'int': 4613} |
| `execDaemonPrimaryPssKb` | {'int': 4613} |
| `execDaemonWindowProcesses` | {'int': 4613} |
| `execDaemonWindowPssKb` | {'int': 4613} |
| `exitWatchPssKb` | {'int': 4613} |
| `kind` | {'str': 4613} |
| `memoryTuning` | {'bool': 4613} |
| `memoryWatchPssKb` | {'int': 4613} |
| `picomPssKb` | {'int': 4613} |
| `playwrightServerPssKb` | {'int': 4613} |
| `playwrightWorkerPssKb` | {'int': 4613} |
| `sandHostPssKb` | {'int': 4613} |
| `sessionSyncPssKb` | {'int': 4613} |
| `storeFusePssKb` | {'int': 4613} |
| `supervisorPssKb` | {'int': 4613} |
| `systemdJournaldPssKb` | {'int': 4613} |
| `systemdOtherPssKb` | {'int': 4613} |
| `trustAnchorsPssKb` | {'int': 4613} |
| `uaGovernorPssKb` | {'int': 4613} |
| `unrecognizedNodeProcesses` | {'int': 4613} |
| `unrecognizedNodePssKb` | {'int': 4613} |
| `unrecognizedOtherPssKb` | {'int': 4613} |
| `webBotAuthPssKb` | {'int': 4613} |
| `websockifyPssKb` | {'int': 4613} |
| `windowRouterPssKb` | {'int': 4613} |
| `x11vncPssKb` | {'int': 4613} |
| `xfcePanelPssKb` | {'int': 4613} |
| `xfwm4PssKb` | {'int': 4613} |
| `xvfbPssKb` | {'int': 4613} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 980} |
| `kind` | {'str': 980} |
| `source` | {'str': 980} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4613 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
