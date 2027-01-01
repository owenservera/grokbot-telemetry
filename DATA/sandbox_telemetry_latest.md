# sandbox_telemetry_parse — 2027-01-01 01:16:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5460714 lines=7790
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3523 |
| `process_role_sample` | 3523 |
| `store_fuse_start` | 732 |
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
| `chromeBrowserPssKb` | {'int': 3523} |
| `chromeGpuPssKb` | {'int': 3523} |
| `chromeOtherPssKb` | {'int': 3523} |
| `chromeProcesses` | {'int': 3523} |
| `chromeProfiles` | {'int': 3523} |
| `chromeRendererMaxPssKb` | {'int': 3523} |
| `chromeRendererPssKb` | {'int': 3523} |
| `chromeRenderers` | {'int': 3523} |
| `chromeTabs` | {'int': 3523} |
| `chromeTabsProbedProfiles` | {'int': 3523} |
| `chromeUtilityPssKb` | {'int': 3523} |
| `desktopPssKb` | {'int': 3523} |
| `hostPssKb` | {'int': 3523} |
| `initMode` | {'str': 3523} |
| `kind` | {'str': 3523} |
| `memAvailableKb` | {'int': 3523} |
| `memTotalKb` | {'int': 3523} |
| `memoryTuning` | {'bool': 3523} |
| `otherPssKb` | {'int': 3523} |
| `processes` | {'int': 3523} |
| `pssFallbackProcesses` | {'int': 3523} |
| `pssShmemKb` | {'int': 3523} |
| `shmemKb` | {'int': 3523} |
| `systemdProcesses` | {'int': 3523} |
| `systemdPssKb` | {'int': 3523} |
| `tmpfsDevShmKb` | {'int': 3523} |
| `tmpfsOtherKb` | {'int': 3523} |
| `tmpfsRunKb` | {'int': 3523} |
| `tmpfsRunUserKb` | {'int': 3523} |
| `tmpfsTailnetKb` | {'int': 3523} |
| `tmpfsTotalUsedKb` | {'int': 3523} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3523} |
| `boundedLogPssKb` | {'int': 3523} |
| `boxNodeOtherPssKb` | {'int': 3523} |
| `boxSystemPssKb` | {'int': 3523} |
| `cookiePersistPssKb` | {'int': 3523} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3523} |
| `desktopOtherPssKb` | {'int': 3523} |
| `egressTunnelPssKb` | {'int': 3523} |
| `execDaemonPrimaryPssKb` | {'int': 3523} |
| `execDaemonWindowProcesses` | {'int': 3523} |
| `execDaemonWindowPssKb` | {'int': 3523} |
| `exitWatchPssKb` | {'int': 3523} |
| `kind` | {'str': 3523} |
| `memoryTuning` | {'bool': 3523} |
| `memoryWatchPssKb` | {'int': 3523} |
| `picomPssKb` | {'int': 3523} |
| `playwrightServerPssKb` | {'int': 3523} |
| `playwrightWorkerPssKb` | {'int': 3523} |
| `sandHostPssKb` | {'int': 3523} |
| `sessionSyncPssKb` | {'int': 3523} |
| `storeFusePssKb` | {'int': 3523} |
| `supervisorPssKb` | {'int': 3523} |
| `systemdJournaldPssKb` | {'int': 3523} |
| `systemdOtherPssKb` | {'int': 3523} |
| `trustAnchorsPssKb` | {'int': 3523} |
| `uaGovernorPssKb` | {'int': 3523} |
| `unrecognizedNodeProcesses` | {'int': 3523} |
| `unrecognizedNodePssKb` | {'int': 3523} |
| `unrecognizedOtherPssKb` | {'int': 3523} |
| `webBotAuthPssKb` | {'int': 3523} |
| `websockifyPssKb` | {'int': 3523} |
| `windowRouterPssKb` | {'int': 3523} |
| `x11vncPssKb` | {'int': 3523} |
| `xfcePanelPssKb` | {'int': 3523} |
| `xfwm4PssKb` | {'int': 3523} |
| `xvfbPssKb` | {'int': 3523} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 732} |
| `kind` | {'str': 732} |
| `source` | {'str': 732} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3523 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
