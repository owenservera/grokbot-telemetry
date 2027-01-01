# sandbox_telemetry_parse — 2027-01-01 05:29:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5734118 lines=8187
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3699 |
| `process_role_sample` | 3699 |
| `store_fuse_start` | 777 |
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
| `chromeBrowserPssKb` | {'int': 3699} |
| `chromeGpuPssKb` | {'int': 3699} |
| `chromeOtherPssKb` | {'int': 3699} |
| `chromeProcesses` | {'int': 3699} |
| `chromeProfiles` | {'int': 3699} |
| `chromeRendererMaxPssKb` | {'int': 3699} |
| `chromeRendererPssKb` | {'int': 3699} |
| `chromeRenderers` | {'int': 3699} |
| `chromeTabs` | {'int': 3699} |
| `chromeTabsProbedProfiles` | {'int': 3699} |
| `chromeUtilityPssKb` | {'int': 3699} |
| `desktopPssKb` | {'int': 3699} |
| `hostPssKb` | {'int': 3699} |
| `initMode` | {'str': 3699} |
| `kind` | {'str': 3699} |
| `memAvailableKb` | {'int': 3699} |
| `memTotalKb` | {'int': 3699} |
| `memoryTuning` | {'bool': 3699} |
| `otherPssKb` | {'int': 3699} |
| `processes` | {'int': 3699} |
| `pssFallbackProcesses` | {'int': 3699} |
| `pssShmemKb` | {'int': 3699} |
| `shmemKb` | {'int': 3699} |
| `systemdProcesses` | {'int': 3699} |
| `systemdPssKb` | {'int': 3699} |
| `tmpfsDevShmKb` | {'int': 3699} |
| `tmpfsOtherKb` | {'int': 3699} |
| `tmpfsRunKb` | {'int': 3699} |
| `tmpfsRunUserKb` | {'int': 3699} |
| `tmpfsTailnetKb` | {'int': 3699} |
| `tmpfsTotalUsedKb` | {'int': 3699} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3699} |
| `boundedLogPssKb` | {'int': 3699} |
| `boxNodeOtherPssKb` | {'int': 3699} |
| `boxSystemPssKb` | {'int': 3699} |
| `cookiePersistPssKb` | {'int': 3699} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3699} |
| `desktopOtherPssKb` | {'int': 3699} |
| `egressTunnelPssKb` | {'int': 3699} |
| `execDaemonPrimaryPssKb` | {'int': 3699} |
| `execDaemonWindowProcesses` | {'int': 3699} |
| `execDaemonWindowPssKb` | {'int': 3699} |
| `exitWatchPssKb` | {'int': 3699} |
| `kind` | {'str': 3699} |
| `memoryTuning` | {'bool': 3699} |
| `memoryWatchPssKb` | {'int': 3699} |
| `picomPssKb` | {'int': 3699} |
| `playwrightServerPssKb` | {'int': 3699} |
| `playwrightWorkerPssKb` | {'int': 3699} |
| `sandHostPssKb` | {'int': 3699} |
| `sessionSyncPssKb` | {'int': 3699} |
| `storeFusePssKb` | {'int': 3699} |
| `supervisorPssKb` | {'int': 3699} |
| `systemdJournaldPssKb` | {'int': 3699} |
| `systemdOtherPssKb` | {'int': 3699} |
| `trustAnchorsPssKb` | {'int': 3699} |
| `uaGovernorPssKb` | {'int': 3699} |
| `unrecognizedNodeProcesses` | {'int': 3699} |
| `unrecognizedNodePssKb` | {'int': 3699} |
| `unrecognizedOtherPssKb` | {'int': 3699} |
| `webBotAuthPssKb` | {'int': 3699} |
| `websockifyPssKb` | {'int': 3699} |
| `windowRouterPssKb` | {'int': 3699} |
| `x11vncPssKb` | {'int': 3699} |
| `xfcePanelPssKb` | {'int': 3699} |
| `xfwm4PssKb` | {'int': 3699} |
| `xvfbPssKb` | {'int': 3699} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 777} |
| `kind` | {'str': 777} |
| `source` | {'str': 777} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3699 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
