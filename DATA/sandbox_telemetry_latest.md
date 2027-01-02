# sandbox_telemetry_parse — 2027-01-02 16:36:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8011767 lines=11442
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5168 |
| `process_role_sample` | 5168 |
| `store_fuse_start` | 1094 |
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
| `chromeBrowserPssKb` | {'int': 5168} |
| `chromeGpuPssKb` | {'int': 5168} |
| `chromeOtherPssKb` | {'int': 5168} |
| `chromeProcesses` | {'int': 5168} |
| `chromeProfiles` | {'int': 5168} |
| `chromeRendererMaxPssKb` | {'int': 5168} |
| `chromeRendererPssKb` | {'int': 5168} |
| `chromeRenderers` | {'int': 5168} |
| `chromeTabs` | {'int': 5168} |
| `chromeTabsProbedProfiles` | {'int': 5168} |
| `chromeUtilityPssKb` | {'int': 5168} |
| `desktopPssKb` | {'int': 5168} |
| `hostPssKb` | {'int': 5168} |
| `initMode` | {'str': 5168} |
| `kind` | {'str': 5168} |
| `memAvailableKb` | {'int': 5168} |
| `memTotalKb` | {'int': 5168} |
| `memoryTuning` | {'bool': 5168} |
| `otherPssKb` | {'int': 5168} |
| `processes` | {'int': 5168} |
| `pssFallbackProcesses` | {'int': 5168} |
| `pssShmemKb` | {'int': 5168} |
| `shmemKb` | {'int': 5168} |
| `systemdProcesses` | {'int': 5168} |
| `systemdPssKb` | {'int': 5168} |
| `tmpfsDevShmKb` | {'int': 5168} |
| `tmpfsOtherKb` | {'int': 5168} |
| `tmpfsRunKb` | {'int': 5168} |
| `tmpfsRunUserKb` | {'int': 5168} |
| `tmpfsTailnetKb` | {'int': 5168} |
| `tmpfsTotalUsedKb` | {'int': 5168} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5168} |
| `boundedLogPssKb` | {'int': 5168} |
| `boxNodeOtherPssKb` | {'int': 5168} |
| `boxSystemPssKb` | {'int': 5168} |
| `cookiePersistPssKb` | {'int': 5168} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5168} |
| `desktopOtherPssKb` | {'int': 5168} |
| `egressTunnelPssKb` | {'int': 5168} |
| `execDaemonPrimaryPssKb` | {'int': 5168} |
| `execDaemonWindowProcesses` | {'int': 5168} |
| `execDaemonWindowPssKb` | {'int': 5168} |
| `exitWatchPssKb` | {'int': 5168} |
| `kind` | {'str': 5168} |
| `memoryTuning` | {'bool': 5168} |
| `memoryWatchPssKb` | {'int': 5168} |
| `picomPssKb` | {'int': 5168} |
| `playwrightServerPssKb` | {'int': 5168} |
| `playwrightWorkerPssKb` | {'int': 5168} |
| `sandHostPssKb` | {'int': 5168} |
| `sessionSyncPssKb` | {'int': 5168} |
| `storeFusePssKb` | {'int': 5168} |
| `supervisorPssKb` | {'int': 5168} |
| `systemdJournaldPssKb` | {'int': 5168} |
| `systemdOtherPssKb` | {'int': 5168} |
| `trustAnchorsPssKb` | {'int': 5168} |
| `uaGovernorPssKb` | {'int': 5168} |
| `unrecognizedNodeProcesses` | {'int': 5168} |
| `unrecognizedNodePssKb` | {'int': 5168} |
| `unrecognizedOtherPssKb` | {'int': 5168} |
| `webBotAuthPssKb` | {'int': 5168} |
| `websockifyPssKb` | {'int': 5168} |
| `windowRouterPssKb` | {'int': 5168} |
| `x11vncPssKb` | {'int': 5168} |
| `xfcePanelPssKb` | {'int': 5168} |
| `xfwm4PssKb` | {'int': 5168} |
| `xvfbPssKb` | {'int': 5168} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1094} |
| `kind` | {'str': 1094} |
| `source` | {'str': 1094} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5168 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
