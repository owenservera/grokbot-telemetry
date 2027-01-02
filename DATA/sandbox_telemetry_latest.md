# sandbox_telemetry_parse — 2027-01-02 11:37:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7684689 lines=10977
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4957 |
| `process_role_sample` | 4957 |
| `store_fuse_start` | 1051 |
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
| `chromeBrowserPssKb` | {'int': 4957} |
| `chromeGpuPssKb` | {'int': 4957} |
| `chromeOtherPssKb` | {'int': 4957} |
| `chromeProcesses` | {'int': 4957} |
| `chromeProfiles` | {'int': 4957} |
| `chromeRendererMaxPssKb` | {'int': 4957} |
| `chromeRendererPssKb` | {'int': 4957} |
| `chromeRenderers` | {'int': 4957} |
| `chromeTabs` | {'int': 4957} |
| `chromeTabsProbedProfiles` | {'int': 4957} |
| `chromeUtilityPssKb` | {'int': 4957} |
| `desktopPssKb` | {'int': 4957} |
| `hostPssKb` | {'int': 4957} |
| `initMode` | {'str': 4957} |
| `kind` | {'str': 4957} |
| `memAvailableKb` | {'int': 4957} |
| `memTotalKb` | {'int': 4957} |
| `memoryTuning` | {'bool': 4957} |
| `otherPssKb` | {'int': 4957} |
| `processes` | {'int': 4957} |
| `pssFallbackProcesses` | {'int': 4957} |
| `pssShmemKb` | {'int': 4957} |
| `shmemKb` | {'int': 4957} |
| `systemdProcesses` | {'int': 4957} |
| `systemdPssKb` | {'int': 4957} |
| `tmpfsDevShmKb` | {'int': 4957} |
| `tmpfsOtherKb` | {'int': 4957} |
| `tmpfsRunKb` | {'int': 4957} |
| `tmpfsRunUserKb` | {'int': 4957} |
| `tmpfsTailnetKb` | {'int': 4957} |
| `tmpfsTotalUsedKb` | {'int': 4957} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4957} |
| `boundedLogPssKb` | {'int': 4957} |
| `boxNodeOtherPssKb` | {'int': 4957} |
| `boxSystemPssKb` | {'int': 4957} |
| `cookiePersistPssKb` | {'int': 4957} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4957} |
| `desktopOtherPssKb` | {'int': 4957} |
| `egressTunnelPssKb` | {'int': 4957} |
| `execDaemonPrimaryPssKb` | {'int': 4957} |
| `execDaemonWindowProcesses` | {'int': 4957} |
| `execDaemonWindowPssKb` | {'int': 4957} |
| `exitWatchPssKb` | {'int': 4957} |
| `kind` | {'str': 4957} |
| `memoryTuning` | {'bool': 4957} |
| `memoryWatchPssKb` | {'int': 4957} |
| `picomPssKb` | {'int': 4957} |
| `playwrightServerPssKb` | {'int': 4957} |
| `playwrightWorkerPssKb` | {'int': 4957} |
| `sandHostPssKb` | {'int': 4957} |
| `sessionSyncPssKb` | {'int': 4957} |
| `storeFusePssKb` | {'int': 4957} |
| `supervisorPssKb` | {'int': 4957} |
| `systemdJournaldPssKb` | {'int': 4957} |
| `systemdOtherPssKb` | {'int': 4957} |
| `trustAnchorsPssKb` | {'int': 4957} |
| `uaGovernorPssKb` | {'int': 4957} |
| `unrecognizedNodeProcesses` | {'int': 4957} |
| `unrecognizedNodePssKb` | {'int': 4957} |
| `unrecognizedOtherPssKb` | {'int': 4957} |
| `webBotAuthPssKb` | {'int': 4957} |
| `websockifyPssKb` | {'int': 4957} |
| `windowRouterPssKb` | {'int': 4957} |
| `x11vncPssKb` | {'int': 4957} |
| `xfcePanelPssKb` | {'int': 4957} |
| `xfwm4PssKb` | {'int': 4957} |
| `xvfbPssKb` | {'int': 4957} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1051} |
| `kind` | {'str': 1051} |
| `source` | {'str': 1051} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4957 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
