# sandbox_telemetry_parse — 2027-01-01 21:49:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6779502 lines=9687
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4373 |
| `process_role_sample` | 4373 |
| `store_fuse_start` | 929 |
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
| `chromeBrowserPssKb` | {'int': 4373} |
| `chromeGpuPssKb` | {'int': 4373} |
| `chromeOtherPssKb` | {'int': 4373} |
| `chromeProcesses` | {'int': 4373} |
| `chromeProfiles` | {'int': 4373} |
| `chromeRendererMaxPssKb` | {'int': 4373} |
| `chromeRendererPssKb` | {'int': 4373} |
| `chromeRenderers` | {'int': 4373} |
| `chromeTabs` | {'int': 4373} |
| `chromeTabsProbedProfiles` | {'int': 4373} |
| `chromeUtilityPssKb` | {'int': 4373} |
| `desktopPssKb` | {'int': 4373} |
| `hostPssKb` | {'int': 4373} |
| `initMode` | {'str': 4373} |
| `kind` | {'str': 4373} |
| `memAvailableKb` | {'int': 4373} |
| `memTotalKb` | {'int': 4373} |
| `memoryTuning` | {'bool': 4373} |
| `otherPssKb` | {'int': 4373} |
| `processes` | {'int': 4373} |
| `pssFallbackProcesses` | {'int': 4373} |
| `pssShmemKb` | {'int': 4373} |
| `shmemKb` | {'int': 4373} |
| `systemdProcesses` | {'int': 4373} |
| `systemdPssKb` | {'int': 4373} |
| `tmpfsDevShmKb` | {'int': 4373} |
| `tmpfsOtherKb` | {'int': 4373} |
| `tmpfsRunKb` | {'int': 4373} |
| `tmpfsRunUserKb` | {'int': 4373} |
| `tmpfsTailnetKb` | {'int': 4373} |
| `tmpfsTotalUsedKb` | {'int': 4373} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4373} |
| `boundedLogPssKb` | {'int': 4373} |
| `boxNodeOtherPssKb` | {'int': 4373} |
| `boxSystemPssKb` | {'int': 4373} |
| `cookiePersistPssKb` | {'int': 4373} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4373} |
| `desktopOtherPssKb` | {'int': 4373} |
| `egressTunnelPssKb` | {'int': 4373} |
| `execDaemonPrimaryPssKb` | {'int': 4373} |
| `execDaemonWindowProcesses` | {'int': 4373} |
| `execDaemonWindowPssKb` | {'int': 4373} |
| `exitWatchPssKb` | {'int': 4373} |
| `kind` | {'str': 4373} |
| `memoryTuning` | {'bool': 4373} |
| `memoryWatchPssKb` | {'int': 4373} |
| `picomPssKb` | {'int': 4373} |
| `playwrightServerPssKb` | {'int': 4373} |
| `playwrightWorkerPssKb` | {'int': 4373} |
| `sandHostPssKb` | {'int': 4373} |
| `sessionSyncPssKb` | {'int': 4373} |
| `storeFusePssKb` | {'int': 4373} |
| `supervisorPssKb` | {'int': 4373} |
| `systemdJournaldPssKb` | {'int': 4373} |
| `systemdOtherPssKb` | {'int': 4373} |
| `trustAnchorsPssKb` | {'int': 4373} |
| `uaGovernorPssKb` | {'int': 4373} |
| `unrecognizedNodeProcesses` | {'int': 4373} |
| `unrecognizedNodePssKb` | {'int': 4373} |
| `unrecognizedOtherPssKb` | {'int': 4373} |
| `webBotAuthPssKb` | {'int': 4373} |
| `websockifyPssKb` | {'int': 4373} |
| `windowRouterPssKb` | {'int': 4373} |
| `x11vncPssKb` | {'int': 4373} |
| `xfcePanelPssKb` | {'int': 4373} |
| `xfwm4PssKb` | {'int': 4373} |
| `xvfbPssKb` | {'int': 4373} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 929} |
| `kind` | {'str': 929} |
| `source` | {'str': 929} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4373 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
