# sandbox_telemetry_parse — 2027-01-02 09:27:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7538944 lines=10769
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4863 |
| `process_role_sample` | 4863 |
| `store_fuse_start` | 1031 |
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
| `chromeBrowserPssKb` | {'int': 4863} |
| `chromeGpuPssKb` | {'int': 4863} |
| `chromeOtherPssKb` | {'int': 4863} |
| `chromeProcesses` | {'int': 4863} |
| `chromeProfiles` | {'int': 4863} |
| `chromeRendererMaxPssKb` | {'int': 4863} |
| `chromeRendererPssKb` | {'int': 4863} |
| `chromeRenderers` | {'int': 4863} |
| `chromeTabs` | {'int': 4863} |
| `chromeTabsProbedProfiles` | {'int': 4863} |
| `chromeUtilityPssKb` | {'int': 4863} |
| `desktopPssKb` | {'int': 4863} |
| `hostPssKb` | {'int': 4863} |
| `initMode` | {'str': 4863} |
| `kind` | {'str': 4863} |
| `memAvailableKb` | {'int': 4863} |
| `memTotalKb` | {'int': 4863} |
| `memoryTuning` | {'bool': 4863} |
| `otherPssKb` | {'int': 4863} |
| `processes` | {'int': 4863} |
| `pssFallbackProcesses` | {'int': 4863} |
| `pssShmemKb` | {'int': 4863} |
| `shmemKb` | {'int': 4863} |
| `systemdProcesses` | {'int': 4863} |
| `systemdPssKb` | {'int': 4863} |
| `tmpfsDevShmKb` | {'int': 4863} |
| `tmpfsOtherKb` | {'int': 4863} |
| `tmpfsRunKb` | {'int': 4863} |
| `tmpfsRunUserKb` | {'int': 4863} |
| `tmpfsTailnetKb` | {'int': 4863} |
| `tmpfsTotalUsedKb` | {'int': 4863} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4863} |
| `boundedLogPssKb` | {'int': 4863} |
| `boxNodeOtherPssKb` | {'int': 4863} |
| `boxSystemPssKb` | {'int': 4863} |
| `cookiePersistPssKb` | {'int': 4863} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4863} |
| `desktopOtherPssKb` | {'int': 4863} |
| `egressTunnelPssKb` | {'int': 4863} |
| `execDaemonPrimaryPssKb` | {'int': 4863} |
| `execDaemonWindowProcesses` | {'int': 4863} |
| `execDaemonWindowPssKb` | {'int': 4863} |
| `exitWatchPssKb` | {'int': 4863} |
| `kind` | {'str': 4863} |
| `memoryTuning` | {'bool': 4863} |
| `memoryWatchPssKb` | {'int': 4863} |
| `picomPssKb` | {'int': 4863} |
| `playwrightServerPssKb` | {'int': 4863} |
| `playwrightWorkerPssKb` | {'int': 4863} |
| `sandHostPssKb` | {'int': 4863} |
| `sessionSyncPssKb` | {'int': 4863} |
| `storeFusePssKb` | {'int': 4863} |
| `supervisorPssKb` | {'int': 4863} |
| `systemdJournaldPssKb` | {'int': 4863} |
| `systemdOtherPssKb` | {'int': 4863} |
| `trustAnchorsPssKb` | {'int': 4863} |
| `uaGovernorPssKb` | {'int': 4863} |
| `unrecognizedNodeProcesses` | {'int': 4863} |
| `unrecognizedNodePssKb` | {'int': 4863} |
| `unrecognizedOtherPssKb` | {'int': 4863} |
| `webBotAuthPssKb` | {'int': 4863} |
| `websockifyPssKb` | {'int': 4863} |
| `windowRouterPssKb` | {'int': 4863} |
| `x11vncPssKb` | {'int': 4863} |
| `xfcePanelPssKb` | {'int': 4863} |
| `xfwm4PssKb` | {'int': 4863} |
| `xvfbPssKb` | {'int': 4863} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1031} |
| `kind` | {'str': 1031} |
| `source` | {'str': 1031} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4863 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
