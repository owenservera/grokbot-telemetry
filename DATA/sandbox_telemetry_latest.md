# sandbox_telemetry_parse — 2027-01-01 18:05:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6543920 lines=9351
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4221 |
| `process_role_sample` | 4221 |
| `store_fuse_start` | 897 |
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
| `chromeBrowserPssKb` | {'int': 4221} |
| `chromeGpuPssKb` | {'int': 4221} |
| `chromeOtherPssKb` | {'int': 4221} |
| `chromeProcesses` | {'int': 4221} |
| `chromeProfiles` | {'int': 4221} |
| `chromeRendererMaxPssKb` | {'int': 4221} |
| `chromeRendererPssKb` | {'int': 4221} |
| `chromeRenderers` | {'int': 4221} |
| `chromeTabs` | {'int': 4221} |
| `chromeTabsProbedProfiles` | {'int': 4221} |
| `chromeUtilityPssKb` | {'int': 4221} |
| `desktopPssKb` | {'int': 4221} |
| `hostPssKb` | {'int': 4221} |
| `initMode` | {'str': 4221} |
| `kind` | {'str': 4221} |
| `memAvailableKb` | {'int': 4221} |
| `memTotalKb` | {'int': 4221} |
| `memoryTuning` | {'bool': 4221} |
| `otherPssKb` | {'int': 4221} |
| `processes` | {'int': 4221} |
| `pssFallbackProcesses` | {'int': 4221} |
| `pssShmemKb` | {'int': 4221} |
| `shmemKb` | {'int': 4221} |
| `systemdProcesses` | {'int': 4221} |
| `systemdPssKb` | {'int': 4221} |
| `tmpfsDevShmKb` | {'int': 4221} |
| `tmpfsOtherKb` | {'int': 4221} |
| `tmpfsRunKb` | {'int': 4221} |
| `tmpfsRunUserKb` | {'int': 4221} |
| `tmpfsTailnetKb` | {'int': 4221} |
| `tmpfsTotalUsedKb` | {'int': 4221} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4221} |
| `boundedLogPssKb` | {'int': 4221} |
| `boxNodeOtherPssKb` | {'int': 4221} |
| `boxSystemPssKb` | {'int': 4221} |
| `cookiePersistPssKb` | {'int': 4221} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4221} |
| `desktopOtherPssKb` | {'int': 4221} |
| `egressTunnelPssKb` | {'int': 4221} |
| `execDaemonPrimaryPssKb` | {'int': 4221} |
| `execDaemonWindowProcesses` | {'int': 4221} |
| `execDaemonWindowPssKb` | {'int': 4221} |
| `exitWatchPssKb` | {'int': 4221} |
| `kind` | {'str': 4221} |
| `memoryTuning` | {'bool': 4221} |
| `memoryWatchPssKb` | {'int': 4221} |
| `picomPssKb` | {'int': 4221} |
| `playwrightServerPssKb` | {'int': 4221} |
| `playwrightWorkerPssKb` | {'int': 4221} |
| `sandHostPssKb` | {'int': 4221} |
| `sessionSyncPssKb` | {'int': 4221} |
| `storeFusePssKb` | {'int': 4221} |
| `supervisorPssKb` | {'int': 4221} |
| `systemdJournaldPssKb` | {'int': 4221} |
| `systemdOtherPssKb` | {'int': 4221} |
| `trustAnchorsPssKb` | {'int': 4221} |
| `uaGovernorPssKb` | {'int': 4221} |
| `unrecognizedNodeProcesses` | {'int': 4221} |
| `unrecognizedNodePssKb` | {'int': 4221} |
| `unrecognizedOtherPssKb` | {'int': 4221} |
| `webBotAuthPssKb` | {'int': 4221} |
| `websockifyPssKb` | {'int': 4221} |
| `windowRouterPssKb` | {'int': 4221} |
| `x11vncPssKb` | {'int': 4221} |
| `xfcePanelPssKb` | {'int': 4221} |
| `xfwm4PssKb` | {'int': 4221} |
| `xvfbPssKb` | {'int': 4221} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 897} |
| `kind` | {'str': 897} |
| `source` | {'str': 897} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4221 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
