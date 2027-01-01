# sandbox_telemetry_parse — 2027-01-01 21:33:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6764077 lines=9666
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4363 |
| `process_role_sample` | 4363 |
| `store_fuse_start` | 928 |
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
| `chromeBrowserPssKb` | {'int': 4363} |
| `chromeGpuPssKb` | {'int': 4363} |
| `chromeOtherPssKb` | {'int': 4363} |
| `chromeProcesses` | {'int': 4363} |
| `chromeProfiles` | {'int': 4363} |
| `chromeRendererMaxPssKb` | {'int': 4363} |
| `chromeRendererPssKb` | {'int': 4363} |
| `chromeRenderers` | {'int': 4363} |
| `chromeTabs` | {'int': 4363} |
| `chromeTabsProbedProfiles` | {'int': 4363} |
| `chromeUtilityPssKb` | {'int': 4363} |
| `desktopPssKb` | {'int': 4363} |
| `hostPssKb` | {'int': 4363} |
| `initMode` | {'str': 4363} |
| `kind` | {'str': 4363} |
| `memAvailableKb` | {'int': 4363} |
| `memTotalKb` | {'int': 4363} |
| `memoryTuning` | {'bool': 4363} |
| `otherPssKb` | {'int': 4363} |
| `processes` | {'int': 4363} |
| `pssFallbackProcesses` | {'int': 4363} |
| `pssShmemKb` | {'int': 4363} |
| `shmemKb` | {'int': 4363} |
| `systemdProcesses` | {'int': 4363} |
| `systemdPssKb` | {'int': 4363} |
| `tmpfsDevShmKb` | {'int': 4363} |
| `tmpfsOtherKb` | {'int': 4363} |
| `tmpfsRunKb` | {'int': 4363} |
| `tmpfsRunUserKb` | {'int': 4363} |
| `tmpfsTailnetKb` | {'int': 4363} |
| `tmpfsTotalUsedKb` | {'int': 4363} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4363} |
| `boundedLogPssKb` | {'int': 4363} |
| `boxNodeOtherPssKb` | {'int': 4363} |
| `boxSystemPssKb` | {'int': 4363} |
| `cookiePersistPssKb` | {'int': 4363} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4363} |
| `desktopOtherPssKb` | {'int': 4363} |
| `egressTunnelPssKb` | {'int': 4363} |
| `execDaemonPrimaryPssKb` | {'int': 4363} |
| `execDaemonWindowProcesses` | {'int': 4363} |
| `execDaemonWindowPssKb` | {'int': 4363} |
| `exitWatchPssKb` | {'int': 4363} |
| `kind` | {'str': 4363} |
| `memoryTuning` | {'bool': 4363} |
| `memoryWatchPssKb` | {'int': 4363} |
| `picomPssKb` | {'int': 4363} |
| `playwrightServerPssKb` | {'int': 4363} |
| `playwrightWorkerPssKb` | {'int': 4363} |
| `sandHostPssKb` | {'int': 4363} |
| `sessionSyncPssKb` | {'int': 4363} |
| `storeFusePssKb` | {'int': 4363} |
| `supervisorPssKb` | {'int': 4363} |
| `systemdJournaldPssKb` | {'int': 4363} |
| `systemdOtherPssKb` | {'int': 4363} |
| `trustAnchorsPssKb` | {'int': 4363} |
| `uaGovernorPssKb` | {'int': 4363} |
| `unrecognizedNodeProcesses` | {'int': 4363} |
| `unrecognizedNodePssKb` | {'int': 4363} |
| `unrecognizedOtherPssKb` | {'int': 4363} |
| `webBotAuthPssKb` | {'int': 4363} |
| `websockifyPssKb` | {'int': 4363} |
| `windowRouterPssKb` | {'int': 4363} |
| `x11vncPssKb` | {'int': 4363} |
| `xfcePanelPssKb` | {'int': 4363} |
| `xfwm4PssKb` | {'int': 4363} |
| `xvfbPssKb` | {'int': 4363} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 928} |
| `kind` | {'str': 928} |
| `source` | {'str': 928} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4363 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
