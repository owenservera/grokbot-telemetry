# sandbox_telemetry_parse — 2027-01-02 09:58:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7570160 lines=10816
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4883 |
| `process_role_sample` | 4883 |
| `store_fuse_start` | 1038 |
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
| `chromeBrowserPssKb` | {'int': 4883} |
| `chromeGpuPssKb` | {'int': 4883} |
| `chromeOtherPssKb` | {'int': 4883} |
| `chromeProcesses` | {'int': 4883} |
| `chromeProfiles` | {'int': 4883} |
| `chromeRendererMaxPssKb` | {'int': 4883} |
| `chromeRendererPssKb` | {'int': 4883} |
| `chromeRenderers` | {'int': 4883} |
| `chromeTabs` | {'int': 4883} |
| `chromeTabsProbedProfiles` | {'int': 4883} |
| `chromeUtilityPssKb` | {'int': 4883} |
| `desktopPssKb` | {'int': 4883} |
| `hostPssKb` | {'int': 4883} |
| `initMode` | {'str': 4883} |
| `kind` | {'str': 4883} |
| `memAvailableKb` | {'int': 4883} |
| `memTotalKb` | {'int': 4883} |
| `memoryTuning` | {'bool': 4883} |
| `otherPssKb` | {'int': 4883} |
| `processes` | {'int': 4883} |
| `pssFallbackProcesses` | {'int': 4883} |
| `pssShmemKb` | {'int': 4883} |
| `shmemKb` | {'int': 4883} |
| `systemdProcesses` | {'int': 4883} |
| `systemdPssKb` | {'int': 4883} |
| `tmpfsDevShmKb` | {'int': 4883} |
| `tmpfsOtherKb` | {'int': 4883} |
| `tmpfsRunKb` | {'int': 4883} |
| `tmpfsRunUserKb` | {'int': 4883} |
| `tmpfsTailnetKb` | {'int': 4883} |
| `tmpfsTotalUsedKb` | {'int': 4883} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4883} |
| `boundedLogPssKb` | {'int': 4883} |
| `boxNodeOtherPssKb` | {'int': 4883} |
| `boxSystemPssKb` | {'int': 4883} |
| `cookiePersistPssKb` | {'int': 4883} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4883} |
| `desktopOtherPssKb` | {'int': 4883} |
| `egressTunnelPssKb` | {'int': 4883} |
| `execDaemonPrimaryPssKb` | {'int': 4883} |
| `execDaemonWindowProcesses` | {'int': 4883} |
| `execDaemonWindowPssKb` | {'int': 4883} |
| `exitWatchPssKb` | {'int': 4883} |
| `kind` | {'str': 4883} |
| `memoryTuning` | {'bool': 4883} |
| `memoryWatchPssKb` | {'int': 4883} |
| `picomPssKb` | {'int': 4883} |
| `playwrightServerPssKb` | {'int': 4883} |
| `playwrightWorkerPssKb` | {'int': 4883} |
| `sandHostPssKb` | {'int': 4883} |
| `sessionSyncPssKb` | {'int': 4883} |
| `storeFusePssKb` | {'int': 4883} |
| `supervisorPssKb` | {'int': 4883} |
| `systemdJournaldPssKb` | {'int': 4883} |
| `systemdOtherPssKb` | {'int': 4883} |
| `trustAnchorsPssKb` | {'int': 4883} |
| `uaGovernorPssKb` | {'int': 4883} |
| `unrecognizedNodeProcesses` | {'int': 4883} |
| `unrecognizedNodePssKb` | {'int': 4883} |
| `unrecognizedOtherPssKb` | {'int': 4883} |
| `webBotAuthPssKb` | {'int': 4883} |
| `websockifyPssKb` | {'int': 4883} |
| `windowRouterPssKb` | {'int': 4883} |
| `x11vncPssKb` | {'int': 4883} |
| `xfcePanelPssKb` | {'int': 4883} |
| `xfwm4PssKb` | {'int': 4883} |
| `xvfbPssKb` | {'int': 4883} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1038} |
| `kind` | {'str': 1038} |
| `source` | {'str': 1038} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4883 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
