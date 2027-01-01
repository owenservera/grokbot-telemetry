# sandbox_telemetry_parse — 2027-01-01 10:34:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6067472 lines=8664
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3914 |
| `process_role_sample` | 3914 |
| `store_fuse_start` | 824 |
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
| `chromeBrowserPssKb` | {'int': 3914} |
| `chromeGpuPssKb` | {'int': 3914} |
| `chromeOtherPssKb` | {'int': 3914} |
| `chromeProcesses` | {'int': 3914} |
| `chromeProfiles` | {'int': 3914} |
| `chromeRendererMaxPssKb` | {'int': 3914} |
| `chromeRendererPssKb` | {'int': 3914} |
| `chromeRenderers` | {'int': 3914} |
| `chromeTabs` | {'int': 3914} |
| `chromeTabsProbedProfiles` | {'int': 3914} |
| `chromeUtilityPssKb` | {'int': 3914} |
| `desktopPssKb` | {'int': 3914} |
| `hostPssKb` | {'int': 3914} |
| `initMode` | {'str': 3914} |
| `kind` | {'str': 3914} |
| `memAvailableKb` | {'int': 3914} |
| `memTotalKb` | {'int': 3914} |
| `memoryTuning` | {'bool': 3914} |
| `otherPssKb` | {'int': 3914} |
| `processes` | {'int': 3914} |
| `pssFallbackProcesses` | {'int': 3914} |
| `pssShmemKb` | {'int': 3914} |
| `shmemKb` | {'int': 3914} |
| `systemdProcesses` | {'int': 3914} |
| `systemdPssKb` | {'int': 3914} |
| `tmpfsDevShmKb` | {'int': 3914} |
| `tmpfsOtherKb` | {'int': 3914} |
| `tmpfsRunKb` | {'int': 3914} |
| `tmpfsRunUserKb` | {'int': 3914} |
| `tmpfsTailnetKb` | {'int': 3914} |
| `tmpfsTotalUsedKb` | {'int': 3914} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3914} |
| `boundedLogPssKb` | {'int': 3914} |
| `boxNodeOtherPssKb` | {'int': 3914} |
| `boxSystemPssKb` | {'int': 3914} |
| `cookiePersistPssKb` | {'int': 3914} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3914} |
| `desktopOtherPssKb` | {'int': 3914} |
| `egressTunnelPssKb` | {'int': 3914} |
| `execDaemonPrimaryPssKb` | {'int': 3914} |
| `execDaemonWindowProcesses` | {'int': 3914} |
| `execDaemonWindowPssKb` | {'int': 3914} |
| `exitWatchPssKb` | {'int': 3914} |
| `kind` | {'str': 3914} |
| `memoryTuning` | {'bool': 3914} |
| `memoryWatchPssKb` | {'int': 3914} |
| `picomPssKb` | {'int': 3914} |
| `playwrightServerPssKb` | {'int': 3914} |
| `playwrightWorkerPssKb` | {'int': 3914} |
| `sandHostPssKb` | {'int': 3914} |
| `sessionSyncPssKb` | {'int': 3914} |
| `storeFusePssKb` | {'int': 3914} |
| `supervisorPssKb` | {'int': 3914} |
| `systemdJournaldPssKb` | {'int': 3914} |
| `systemdOtherPssKb` | {'int': 3914} |
| `trustAnchorsPssKb` | {'int': 3914} |
| `uaGovernorPssKb` | {'int': 3914} |
| `unrecognizedNodeProcesses` | {'int': 3914} |
| `unrecognizedNodePssKb` | {'int': 3914} |
| `unrecognizedOtherPssKb` | {'int': 3914} |
| `webBotAuthPssKb` | {'int': 3914} |
| `websockifyPssKb` | {'int': 3914} |
| `windowRouterPssKb` | {'int': 3914} |
| `x11vncPssKb` | {'int': 3914} |
| `xfcePanelPssKb` | {'int': 3914} |
| `xfwm4PssKb` | {'int': 3914} |
| `xvfbPssKb` | {'int': 3914} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 824} |
| `kind` | {'str': 824} |
| `source` | {'str': 824} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3914 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
