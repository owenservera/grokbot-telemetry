# sandbox_telemetry_parse — 2027-01-01 05:14:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5715409 lines=8159
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3687 |
| `process_role_sample` | 3687 |
| `store_fuse_start` | 773 |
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
| `chromeBrowserPssKb` | {'int': 3687} |
| `chromeGpuPssKb` | {'int': 3687} |
| `chromeOtherPssKb` | {'int': 3687} |
| `chromeProcesses` | {'int': 3687} |
| `chromeProfiles` | {'int': 3687} |
| `chromeRendererMaxPssKb` | {'int': 3687} |
| `chromeRendererPssKb` | {'int': 3687} |
| `chromeRenderers` | {'int': 3687} |
| `chromeTabs` | {'int': 3687} |
| `chromeTabsProbedProfiles` | {'int': 3687} |
| `chromeUtilityPssKb` | {'int': 3687} |
| `desktopPssKb` | {'int': 3687} |
| `hostPssKb` | {'int': 3687} |
| `initMode` | {'str': 3687} |
| `kind` | {'str': 3687} |
| `memAvailableKb` | {'int': 3687} |
| `memTotalKb` | {'int': 3687} |
| `memoryTuning` | {'bool': 3687} |
| `otherPssKb` | {'int': 3687} |
| `processes` | {'int': 3687} |
| `pssFallbackProcesses` | {'int': 3687} |
| `pssShmemKb` | {'int': 3687} |
| `shmemKb` | {'int': 3687} |
| `systemdProcesses` | {'int': 3687} |
| `systemdPssKb` | {'int': 3687} |
| `tmpfsDevShmKb` | {'int': 3687} |
| `tmpfsOtherKb` | {'int': 3687} |
| `tmpfsRunKb` | {'int': 3687} |
| `tmpfsRunUserKb` | {'int': 3687} |
| `tmpfsTailnetKb` | {'int': 3687} |
| `tmpfsTotalUsedKb` | {'int': 3687} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3687} |
| `boundedLogPssKb` | {'int': 3687} |
| `boxNodeOtherPssKb` | {'int': 3687} |
| `boxSystemPssKb` | {'int': 3687} |
| `cookiePersistPssKb` | {'int': 3687} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3687} |
| `desktopOtherPssKb` | {'int': 3687} |
| `egressTunnelPssKb` | {'int': 3687} |
| `execDaemonPrimaryPssKb` | {'int': 3687} |
| `execDaemonWindowProcesses` | {'int': 3687} |
| `execDaemonWindowPssKb` | {'int': 3687} |
| `exitWatchPssKb` | {'int': 3687} |
| `kind` | {'str': 3687} |
| `memoryTuning` | {'bool': 3687} |
| `memoryWatchPssKb` | {'int': 3687} |
| `picomPssKb` | {'int': 3687} |
| `playwrightServerPssKb` | {'int': 3687} |
| `playwrightWorkerPssKb` | {'int': 3687} |
| `sandHostPssKb` | {'int': 3687} |
| `sessionSyncPssKb` | {'int': 3687} |
| `storeFusePssKb` | {'int': 3687} |
| `supervisorPssKb` | {'int': 3687} |
| `systemdJournaldPssKb` | {'int': 3687} |
| `systemdOtherPssKb` | {'int': 3687} |
| `trustAnchorsPssKb` | {'int': 3687} |
| `uaGovernorPssKb` | {'int': 3687} |
| `unrecognizedNodeProcesses` | {'int': 3687} |
| `unrecognizedNodePssKb` | {'int': 3687} |
| `unrecognizedOtherPssKb` | {'int': 3687} |
| `webBotAuthPssKb` | {'int': 3687} |
| `websockifyPssKb` | {'int': 3687} |
| `windowRouterPssKb` | {'int': 3687} |
| `x11vncPssKb` | {'int': 3687} |
| `xfcePanelPssKb` | {'int': 3687} |
| `xfwm4PssKb` | {'int': 3687} |
| `xvfbPssKb` | {'int': 3687} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 773} |
| `kind` | {'str': 773} |
| `source` | {'str': 773} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3687 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
