# sandbox_telemetry_parse — 2027-01-02 04:35:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7221187 lines=10316
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4658 |
| `process_role_sample` | 4658 |
| `store_fuse_start` | 988 |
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
| `chromeBrowserPssKb` | {'int': 4658} |
| `chromeGpuPssKb` | {'int': 4658} |
| `chromeOtherPssKb` | {'int': 4658} |
| `chromeProcesses` | {'int': 4658} |
| `chromeProfiles` | {'int': 4658} |
| `chromeRendererMaxPssKb` | {'int': 4658} |
| `chromeRendererPssKb` | {'int': 4658} |
| `chromeRenderers` | {'int': 4658} |
| `chromeTabs` | {'int': 4658} |
| `chromeTabsProbedProfiles` | {'int': 4658} |
| `chromeUtilityPssKb` | {'int': 4658} |
| `desktopPssKb` | {'int': 4658} |
| `hostPssKb` | {'int': 4658} |
| `initMode` | {'str': 4658} |
| `kind` | {'str': 4658} |
| `memAvailableKb` | {'int': 4658} |
| `memTotalKb` | {'int': 4658} |
| `memoryTuning` | {'bool': 4658} |
| `otherPssKb` | {'int': 4658} |
| `processes` | {'int': 4658} |
| `pssFallbackProcesses` | {'int': 4658} |
| `pssShmemKb` | {'int': 4658} |
| `shmemKb` | {'int': 4658} |
| `systemdProcesses` | {'int': 4658} |
| `systemdPssKb` | {'int': 4658} |
| `tmpfsDevShmKb` | {'int': 4658} |
| `tmpfsOtherKb` | {'int': 4658} |
| `tmpfsRunKb` | {'int': 4658} |
| `tmpfsRunUserKb` | {'int': 4658} |
| `tmpfsTailnetKb` | {'int': 4658} |
| `tmpfsTotalUsedKb` | {'int': 4658} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4658} |
| `boundedLogPssKb` | {'int': 4658} |
| `boxNodeOtherPssKb` | {'int': 4658} |
| `boxSystemPssKb` | {'int': 4658} |
| `cookiePersistPssKb` | {'int': 4658} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4658} |
| `desktopOtherPssKb` | {'int': 4658} |
| `egressTunnelPssKb` | {'int': 4658} |
| `execDaemonPrimaryPssKb` | {'int': 4658} |
| `execDaemonWindowProcesses` | {'int': 4658} |
| `execDaemonWindowPssKb` | {'int': 4658} |
| `exitWatchPssKb` | {'int': 4658} |
| `kind` | {'str': 4658} |
| `memoryTuning` | {'bool': 4658} |
| `memoryWatchPssKb` | {'int': 4658} |
| `picomPssKb` | {'int': 4658} |
| `playwrightServerPssKb` | {'int': 4658} |
| `playwrightWorkerPssKb` | {'int': 4658} |
| `sandHostPssKb` | {'int': 4658} |
| `sessionSyncPssKb` | {'int': 4658} |
| `storeFusePssKb` | {'int': 4658} |
| `supervisorPssKb` | {'int': 4658} |
| `systemdJournaldPssKb` | {'int': 4658} |
| `systemdOtherPssKb` | {'int': 4658} |
| `trustAnchorsPssKb` | {'int': 4658} |
| `uaGovernorPssKb` | {'int': 4658} |
| `unrecognizedNodeProcesses` | {'int': 4658} |
| `unrecognizedNodePssKb` | {'int': 4658} |
| `unrecognizedOtherPssKb` | {'int': 4658} |
| `webBotAuthPssKb` | {'int': 4658} |
| `websockifyPssKb` | {'int': 4658} |
| `windowRouterPssKb` | {'int': 4658} |
| `x11vncPssKb` | {'int': 4658} |
| `xfcePanelPssKb` | {'int': 4658} |
| `xfwm4PssKb` | {'int': 4658} |
| `xvfbPssKb` | {'int': 4658} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 988} |
| `kind` | {'str': 988} |
| `source` | {'str': 988} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4658 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
