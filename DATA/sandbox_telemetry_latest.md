# sandbox_telemetry_parse — 2027-01-02 09:59:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7571695 lines=10818
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4884 |
| `process_role_sample` | 4884 |
| `store_fuse_start` | 1038 |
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
| `chromeBrowserPssKb` | {'int': 4884} |
| `chromeGpuPssKb` | {'int': 4884} |
| `chromeOtherPssKb` | {'int': 4884} |
| `chromeProcesses` | {'int': 4884} |
| `chromeProfiles` | {'int': 4884} |
| `chromeRendererMaxPssKb` | {'int': 4884} |
| `chromeRendererPssKb` | {'int': 4884} |
| `chromeRenderers` | {'int': 4884} |
| `chromeTabs` | {'int': 4884} |
| `chromeTabsProbedProfiles` | {'int': 4884} |
| `chromeUtilityPssKb` | {'int': 4884} |
| `desktopPssKb` | {'int': 4884} |
| `hostPssKb` | {'int': 4884} |
| `initMode` | {'str': 4884} |
| `kind` | {'str': 4884} |
| `memAvailableKb` | {'int': 4884} |
| `memTotalKb` | {'int': 4884} |
| `memoryTuning` | {'bool': 4884} |
| `otherPssKb` | {'int': 4884} |
| `processes` | {'int': 4884} |
| `pssFallbackProcesses` | {'int': 4884} |
| `pssShmemKb` | {'int': 4884} |
| `shmemKb` | {'int': 4884} |
| `systemdProcesses` | {'int': 4884} |
| `systemdPssKb` | {'int': 4884} |
| `tmpfsDevShmKb` | {'int': 4884} |
| `tmpfsOtherKb` | {'int': 4884} |
| `tmpfsRunKb` | {'int': 4884} |
| `tmpfsRunUserKb` | {'int': 4884} |
| `tmpfsTailnetKb` | {'int': 4884} |
| `tmpfsTotalUsedKb` | {'int': 4884} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4884} |
| `boundedLogPssKb` | {'int': 4884} |
| `boxNodeOtherPssKb` | {'int': 4884} |
| `boxSystemPssKb` | {'int': 4884} |
| `cookiePersistPssKb` | {'int': 4884} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4884} |
| `desktopOtherPssKb` | {'int': 4884} |
| `egressTunnelPssKb` | {'int': 4884} |
| `execDaemonPrimaryPssKb` | {'int': 4884} |
| `execDaemonWindowProcesses` | {'int': 4884} |
| `execDaemonWindowPssKb` | {'int': 4884} |
| `exitWatchPssKb` | {'int': 4884} |
| `kind` | {'str': 4884} |
| `memoryTuning` | {'bool': 4884} |
| `memoryWatchPssKb` | {'int': 4884} |
| `picomPssKb` | {'int': 4884} |
| `playwrightServerPssKb` | {'int': 4884} |
| `playwrightWorkerPssKb` | {'int': 4884} |
| `sandHostPssKb` | {'int': 4884} |
| `sessionSyncPssKb` | {'int': 4884} |
| `storeFusePssKb` | {'int': 4884} |
| `supervisorPssKb` | {'int': 4884} |
| `systemdJournaldPssKb` | {'int': 4884} |
| `systemdOtherPssKb` | {'int': 4884} |
| `trustAnchorsPssKb` | {'int': 4884} |
| `uaGovernorPssKb` | {'int': 4884} |
| `unrecognizedNodeProcesses` | {'int': 4884} |
| `unrecognizedNodePssKb` | {'int': 4884} |
| `unrecognizedOtherPssKb` | {'int': 4884} |
| `webBotAuthPssKb` | {'int': 4884} |
| `websockifyPssKb` | {'int': 4884} |
| `windowRouterPssKb` | {'int': 4884} |
| `x11vncPssKb` | {'int': 4884} |
| `xfcePanelPssKb` | {'int': 4884} |
| `xfwm4PssKb` | {'int': 4884} |
| `xvfbPssKb` | {'int': 4884} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1038} |
| `kind` | {'str': 1038} |
| `source` | {'str': 1038} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4884 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
