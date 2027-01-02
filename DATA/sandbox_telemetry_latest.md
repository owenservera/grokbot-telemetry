# sandbox_telemetry_parse — 2027-01-02 14:46:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7878934 lines=11259
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5082 |
| `process_role_sample` | 5082 |
| `store_fuse_start` | 1083 |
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
| `chromeBrowserPssKb` | {'int': 5082} |
| `chromeGpuPssKb` | {'int': 5082} |
| `chromeOtherPssKb` | {'int': 5082} |
| `chromeProcesses` | {'int': 5082} |
| `chromeProfiles` | {'int': 5082} |
| `chromeRendererMaxPssKb` | {'int': 5082} |
| `chromeRendererPssKb` | {'int': 5082} |
| `chromeRenderers` | {'int': 5082} |
| `chromeTabs` | {'int': 5082} |
| `chromeTabsProbedProfiles` | {'int': 5082} |
| `chromeUtilityPssKb` | {'int': 5082} |
| `desktopPssKb` | {'int': 5082} |
| `hostPssKb` | {'int': 5082} |
| `initMode` | {'str': 5082} |
| `kind` | {'str': 5082} |
| `memAvailableKb` | {'int': 5082} |
| `memTotalKb` | {'int': 5082} |
| `memoryTuning` | {'bool': 5082} |
| `otherPssKb` | {'int': 5082} |
| `processes` | {'int': 5082} |
| `pssFallbackProcesses` | {'int': 5082} |
| `pssShmemKb` | {'int': 5082} |
| `shmemKb` | {'int': 5082} |
| `systemdProcesses` | {'int': 5082} |
| `systemdPssKb` | {'int': 5082} |
| `tmpfsDevShmKb` | {'int': 5082} |
| `tmpfsOtherKb` | {'int': 5082} |
| `tmpfsRunKb` | {'int': 5082} |
| `tmpfsRunUserKb` | {'int': 5082} |
| `tmpfsTailnetKb` | {'int': 5082} |
| `tmpfsTotalUsedKb` | {'int': 5082} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5082} |
| `boundedLogPssKb` | {'int': 5082} |
| `boxNodeOtherPssKb` | {'int': 5082} |
| `boxSystemPssKb` | {'int': 5082} |
| `cookiePersistPssKb` | {'int': 5082} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5082} |
| `desktopOtherPssKb` | {'int': 5082} |
| `egressTunnelPssKb` | {'int': 5082} |
| `execDaemonPrimaryPssKb` | {'int': 5082} |
| `execDaemonWindowProcesses` | {'int': 5082} |
| `execDaemonWindowPssKb` | {'int': 5082} |
| `exitWatchPssKb` | {'int': 5082} |
| `kind` | {'str': 5082} |
| `memoryTuning` | {'bool': 5082} |
| `memoryWatchPssKb` | {'int': 5082} |
| `picomPssKb` | {'int': 5082} |
| `playwrightServerPssKb` | {'int': 5082} |
| `playwrightWorkerPssKb` | {'int': 5082} |
| `sandHostPssKb` | {'int': 5082} |
| `sessionSyncPssKb` | {'int': 5082} |
| `storeFusePssKb` | {'int': 5082} |
| `supervisorPssKb` | {'int': 5082} |
| `systemdJournaldPssKb` | {'int': 5082} |
| `systemdOtherPssKb` | {'int': 5082} |
| `trustAnchorsPssKb` | {'int': 5082} |
| `uaGovernorPssKb` | {'int': 5082} |
| `unrecognizedNodeProcesses` | {'int': 5082} |
| `unrecognizedNodePssKb` | {'int': 5082} |
| `unrecognizedOtherPssKb` | {'int': 5082} |
| `webBotAuthPssKb` | {'int': 5082} |
| `websockifyPssKb` | {'int': 5082} |
| `windowRouterPssKb` | {'int': 5082} |
| `x11vncPssKb` | {'int': 5082} |
| `xfcePanelPssKb` | {'int': 5082} |
| `xfwm4PssKb` | {'int': 5082} |
| `xvfbPssKb` | {'int': 5082} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1083} |
| `kind` | {'str': 1083} |
| `source` | {'str': 1083} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5082 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
