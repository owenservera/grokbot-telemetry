# sandbox_telemetry_parse — 2027-01-02 10:20:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7591775 lines=10846
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4897 |
| `process_role_sample` | 4897 |
| `store_fuse_start` | 1040 |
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
| `chromeBrowserPssKb` | {'int': 4897} |
| `chromeGpuPssKb` | {'int': 4897} |
| `chromeOtherPssKb` | {'int': 4897} |
| `chromeProcesses` | {'int': 4897} |
| `chromeProfiles` | {'int': 4897} |
| `chromeRendererMaxPssKb` | {'int': 4897} |
| `chromeRendererPssKb` | {'int': 4897} |
| `chromeRenderers` | {'int': 4897} |
| `chromeTabs` | {'int': 4897} |
| `chromeTabsProbedProfiles` | {'int': 4897} |
| `chromeUtilityPssKb` | {'int': 4897} |
| `desktopPssKb` | {'int': 4897} |
| `hostPssKb` | {'int': 4897} |
| `initMode` | {'str': 4897} |
| `kind` | {'str': 4897} |
| `memAvailableKb` | {'int': 4897} |
| `memTotalKb` | {'int': 4897} |
| `memoryTuning` | {'bool': 4897} |
| `otherPssKb` | {'int': 4897} |
| `processes` | {'int': 4897} |
| `pssFallbackProcesses` | {'int': 4897} |
| `pssShmemKb` | {'int': 4897} |
| `shmemKb` | {'int': 4897} |
| `systemdProcesses` | {'int': 4897} |
| `systemdPssKb` | {'int': 4897} |
| `tmpfsDevShmKb` | {'int': 4897} |
| `tmpfsOtherKb` | {'int': 4897} |
| `tmpfsRunKb` | {'int': 4897} |
| `tmpfsRunUserKb` | {'int': 4897} |
| `tmpfsTailnetKb` | {'int': 4897} |
| `tmpfsTotalUsedKb` | {'int': 4897} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4897} |
| `boundedLogPssKb` | {'int': 4897} |
| `boxNodeOtherPssKb` | {'int': 4897} |
| `boxSystemPssKb` | {'int': 4897} |
| `cookiePersistPssKb` | {'int': 4897} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4897} |
| `desktopOtherPssKb` | {'int': 4897} |
| `egressTunnelPssKb` | {'int': 4897} |
| `execDaemonPrimaryPssKb` | {'int': 4897} |
| `execDaemonWindowProcesses` | {'int': 4897} |
| `execDaemonWindowPssKb` | {'int': 4897} |
| `exitWatchPssKb` | {'int': 4897} |
| `kind` | {'str': 4897} |
| `memoryTuning` | {'bool': 4897} |
| `memoryWatchPssKb` | {'int': 4897} |
| `picomPssKb` | {'int': 4897} |
| `playwrightServerPssKb` | {'int': 4897} |
| `playwrightWorkerPssKb` | {'int': 4897} |
| `sandHostPssKb` | {'int': 4897} |
| `sessionSyncPssKb` | {'int': 4897} |
| `storeFusePssKb` | {'int': 4897} |
| `supervisorPssKb` | {'int': 4897} |
| `systemdJournaldPssKb` | {'int': 4897} |
| `systemdOtherPssKb` | {'int': 4897} |
| `trustAnchorsPssKb` | {'int': 4897} |
| `uaGovernorPssKb` | {'int': 4897} |
| `unrecognizedNodeProcesses` | {'int': 4897} |
| `unrecognizedNodePssKb` | {'int': 4897} |
| `unrecognizedOtherPssKb` | {'int': 4897} |
| `webBotAuthPssKb` | {'int': 4897} |
| `websockifyPssKb` | {'int': 4897} |
| `windowRouterPssKb` | {'int': 4897} |
| `x11vncPssKb` | {'int': 4897} |
| `xfcePanelPssKb` | {'int': 4897} |
| `xfwm4PssKb` | {'int': 4897} |
| `xvfbPssKb` | {'int': 4897} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1040} |
| `kind` | {'str': 1040} |
| `source` | {'str': 1040} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4897 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
