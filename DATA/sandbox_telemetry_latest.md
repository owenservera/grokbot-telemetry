# sandbox_telemetry_parse — 2027-01-01 06:15:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5783705 lines=8258
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3731 |
| `process_role_sample` | 3731 |
| `store_fuse_start` | 784 |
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
| `chromeBrowserPssKb` | {'int': 3731} |
| `chromeGpuPssKb` | {'int': 3731} |
| `chromeOtherPssKb` | {'int': 3731} |
| `chromeProcesses` | {'int': 3731} |
| `chromeProfiles` | {'int': 3731} |
| `chromeRendererMaxPssKb` | {'int': 3731} |
| `chromeRendererPssKb` | {'int': 3731} |
| `chromeRenderers` | {'int': 3731} |
| `chromeTabs` | {'int': 3731} |
| `chromeTabsProbedProfiles` | {'int': 3731} |
| `chromeUtilityPssKb` | {'int': 3731} |
| `desktopPssKb` | {'int': 3731} |
| `hostPssKb` | {'int': 3731} |
| `initMode` | {'str': 3731} |
| `kind` | {'str': 3731} |
| `memAvailableKb` | {'int': 3731} |
| `memTotalKb` | {'int': 3731} |
| `memoryTuning` | {'bool': 3731} |
| `otherPssKb` | {'int': 3731} |
| `processes` | {'int': 3731} |
| `pssFallbackProcesses` | {'int': 3731} |
| `pssShmemKb` | {'int': 3731} |
| `shmemKb` | {'int': 3731} |
| `systemdProcesses` | {'int': 3731} |
| `systemdPssKb` | {'int': 3731} |
| `tmpfsDevShmKb` | {'int': 3731} |
| `tmpfsOtherKb` | {'int': 3731} |
| `tmpfsRunKb` | {'int': 3731} |
| `tmpfsRunUserKb` | {'int': 3731} |
| `tmpfsTailnetKb` | {'int': 3731} |
| `tmpfsTotalUsedKb` | {'int': 3731} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3731} |
| `boundedLogPssKb` | {'int': 3731} |
| `boxNodeOtherPssKb` | {'int': 3731} |
| `boxSystemPssKb` | {'int': 3731} |
| `cookiePersistPssKb` | {'int': 3731} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3731} |
| `desktopOtherPssKb` | {'int': 3731} |
| `egressTunnelPssKb` | {'int': 3731} |
| `execDaemonPrimaryPssKb` | {'int': 3731} |
| `execDaemonWindowProcesses` | {'int': 3731} |
| `execDaemonWindowPssKb` | {'int': 3731} |
| `exitWatchPssKb` | {'int': 3731} |
| `kind` | {'str': 3731} |
| `memoryTuning` | {'bool': 3731} |
| `memoryWatchPssKb` | {'int': 3731} |
| `picomPssKb` | {'int': 3731} |
| `playwrightServerPssKb` | {'int': 3731} |
| `playwrightWorkerPssKb` | {'int': 3731} |
| `sandHostPssKb` | {'int': 3731} |
| `sessionSyncPssKb` | {'int': 3731} |
| `storeFusePssKb` | {'int': 3731} |
| `supervisorPssKb` | {'int': 3731} |
| `systemdJournaldPssKb` | {'int': 3731} |
| `systemdOtherPssKb` | {'int': 3731} |
| `trustAnchorsPssKb` | {'int': 3731} |
| `uaGovernorPssKb` | {'int': 3731} |
| `unrecognizedNodeProcesses` | {'int': 3731} |
| `unrecognizedNodePssKb` | {'int': 3731} |
| `unrecognizedOtherPssKb` | {'int': 3731} |
| `webBotAuthPssKb` | {'int': 3731} |
| `websockifyPssKb` | {'int': 3731} |
| `windowRouterPssKb` | {'int': 3731} |
| `x11vncPssKb` | {'int': 3731} |
| `xfcePanelPssKb` | {'int': 3731} |
| `xfwm4PssKb` | {'int': 3731} |
| `xvfbPssKb` | {'int': 3731} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 784} |
| `kind` | {'str': 784} |
| `source` | {'str': 784} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3731 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
