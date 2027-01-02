# sandbox_telemetry_parse — 2027-01-02 07:39:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7419876 lines=10602
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4786 |
| `process_role_sample` | 4786 |
| `store_fuse_start` | 1018 |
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
| `chromeBrowserPssKb` | {'int': 4786} |
| `chromeGpuPssKb` | {'int': 4786} |
| `chromeOtherPssKb` | {'int': 4786} |
| `chromeProcesses` | {'int': 4786} |
| `chromeProfiles` | {'int': 4786} |
| `chromeRendererMaxPssKb` | {'int': 4786} |
| `chromeRendererPssKb` | {'int': 4786} |
| `chromeRenderers` | {'int': 4786} |
| `chromeTabs` | {'int': 4786} |
| `chromeTabsProbedProfiles` | {'int': 4786} |
| `chromeUtilityPssKb` | {'int': 4786} |
| `desktopPssKb` | {'int': 4786} |
| `hostPssKb` | {'int': 4786} |
| `initMode` | {'str': 4786} |
| `kind` | {'str': 4786} |
| `memAvailableKb` | {'int': 4786} |
| `memTotalKb` | {'int': 4786} |
| `memoryTuning` | {'bool': 4786} |
| `otherPssKb` | {'int': 4786} |
| `processes` | {'int': 4786} |
| `pssFallbackProcesses` | {'int': 4786} |
| `pssShmemKb` | {'int': 4786} |
| `shmemKb` | {'int': 4786} |
| `systemdProcesses` | {'int': 4786} |
| `systemdPssKb` | {'int': 4786} |
| `tmpfsDevShmKb` | {'int': 4786} |
| `tmpfsOtherKb` | {'int': 4786} |
| `tmpfsRunKb` | {'int': 4786} |
| `tmpfsRunUserKb` | {'int': 4786} |
| `tmpfsTailnetKb` | {'int': 4786} |
| `tmpfsTotalUsedKb` | {'int': 4786} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4786} |
| `boundedLogPssKb` | {'int': 4786} |
| `boxNodeOtherPssKb` | {'int': 4786} |
| `boxSystemPssKb` | {'int': 4786} |
| `cookiePersistPssKb` | {'int': 4786} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4786} |
| `desktopOtherPssKb` | {'int': 4786} |
| `egressTunnelPssKb` | {'int': 4786} |
| `execDaemonPrimaryPssKb` | {'int': 4786} |
| `execDaemonWindowProcesses` | {'int': 4786} |
| `execDaemonWindowPssKb` | {'int': 4786} |
| `exitWatchPssKb` | {'int': 4786} |
| `kind` | {'str': 4786} |
| `memoryTuning` | {'bool': 4786} |
| `memoryWatchPssKb` | {'int': 4786} |
| `picomPssKb` | {'int': 4786} |
| `playwrightServerPssKb` | {'int': 4786} |
| `playwrightWorkerPssKb` | {'int': 4786} |
| `sandHostPssKb` | {'int': 4786} |
| `sessionSyncPssKb` | {'int': 4786} |
| `storeFusePssKb` | {'int': 4786} |
| `supervisorPssKb` | {'int': 4786} |
| `systemdJournaldPssKb` | {'int': 4786} |
| `systemdOtherPssKb` | {'int': 4786} |
| `trustAnchorsPssKb` | {'int': 4786} |
| `uaGovernorPssKb` | {'int': 4786} |
| `unrecognizedNodeProcesses` | {'int': 4786} |
| `unrecognizedNodePssKb` | {'int': 4786} |
| `unrecognizedOtherPssKb` | {'int': 4786} |
| `webBotAuthPssKb` | {'int': 4786} |
| `websockifyPssKb` | {'int': 4786} |
| `windowRouterPssKb` | {'int': 4786} |
| `x11vncPssKb` | {'int': 4786} |
| `xfcePanelPssKb` | {'int': 4786} |
| `xfwm4PssKb` | {'int': 4786} |
| `xvfbPssKb` | {'int': 4786} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1018} |
| `kind` | {'str': 1018} |
| `source` | {'str': 1018} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4786 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
