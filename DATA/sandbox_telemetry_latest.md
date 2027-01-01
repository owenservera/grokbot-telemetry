# sandbox_telemetry_parse — 2027-01-02 00:58:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6974915 lines=9967
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4499 |
| `process_role_sample` | 4499 |
| `store_fuse_start` | 957 |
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
| `chromeBrowserPssKb` | {'int': 4499} |
| `chromeGpuPssKb` | {'int': 4499} |
| `chromeOtherPssKb` | {'int': 4499} |
| `chromeProcesses` | {'int': 4499} |
| `chromeProfiles` | {'int': 4499} |
| `chromeRendererMaxPssKb` | {'int': 4499} |
| `chromeRendererPssKb` | {'int': 4499} |
| `chromeRenderers` | {'int': 4499} |
| `chromeTabs` | {'int': 4499} |
| `chromeTabsProbedProfiles` | {'int': 4499} |
| `chromeUtilityPssKb` | {'int': 4499} |
| `desktopPssKb` | {'int': 4499} |
| `hostPssKb` | {'int': 4499} |
| `initMode` | {'str': 4499} |
| `kind` | {'str': 4499} |
| `memAvailableKb` | {'int': 4499} |
| `memTotalKb` | {'int': 4499} |
| `memoryTuning` | {'bool': 4499} |
| `otherPssKb` | {'int': 4499} |
| `processes` | {'int': 4499} |
| `pssFallbackProcesses` | {'int': 4499} |
| `pssShmemKb` | {'int': 4499} |
| `shmemKb` | {'int': 4499} |
| `systemdProcesses` | {'int': 4499} |
| `systemdPssKb` | {'int': 4499} |
| `tmpfsDevShmKb` | {'int': 4499} |
| `tmpfsOtherKb` | {'int': 4499} |
| `tmpfsRunKb` | {'int': 4499} |
| `tmpfsRunUserKb` | {'int': 4499} |
| `tmpfsTailnetKb` | {'int': 4499} |
| `tmpfsTotalUsedKb` | {'int': 4499} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4499} |
| `boundedLogPssKb` | {'int': 4499} |
| `boxNodeOtherPssKb` | {'int': 4499} |
| `boxSystemPssKb` | {'int': 4499} |
| `cookiePersistPssKb` | {'int': 4499} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4499} |
| `desktopOtherPssKb` | {'int': 4499} |
| `egressTunnelPssKb` | {'int': 4499} |
| `execDaemonPrimaryPssKb` | {'int': 4499} |
| `execDaemonWindowProcesses` | {'int': 4499} |
| `execDaemonWindowPssKb` | {'int': 4499} |
| `exitWatchPssKb` | {'int': 4499} |
| `kind` | {'str': 4499} |
| `memoryTuning` | {'bool': 4499} |
| `memoryWatchPssKb` | {'int': 4499} |
| `picomPssKb` | {'int': 4499} |
| `playwrightServerPssKb` | {'int': 4499} |
| `playwrightWorkerPssKb` | {'int': 4499} |
| `sandHostPssKb` | {'int': 4499} |
| `sessionSyncPssKb` | {'int': 4499} |
| `storeFusePssKb` | {'int': 4499} |
| `supervisorPssKb` | {'int': 4499} |
| `systemdJournaldPssKb` | {'int': 4499} |
| `systemdOtherPssKb` | {'int': 4499} |
| `trustAnchorsPssKb` | {'int': 4499} |
| `uaGovernorPssKb` | {'int': 4499} |
| `unrecognizedNodeProcesses` | {'int': 4499} |
| `unrecognizedNodePssKb` | {'int': 4499} |
| `unrecognizedOtherPssKb` | {'int': 4499} |
| `webBotAuthPssKb` | {'int': 4499} |
| `websockifyPssKb` | {'int': 4499} |
| `windowRouterPssKb` | {'int': 4499} |
| `x11vncPssKb` | {'int': 4499} |
| `xfcePanelPssKb` | {'int': 4499} |
| `xfwm4PssKb` | {'int': 4499} |
| `xvfbPssKb` | {'int': 4499} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 957} |
| `kind` | {'str': 957} |
| `source` | {'str': 957} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4499 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
