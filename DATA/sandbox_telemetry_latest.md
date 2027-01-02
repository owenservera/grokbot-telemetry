# sandbox_telemetry_parse — 2027-01-02 10:37:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7614954 lines=10878
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4912 |
| `process_role_sample` | 4912 |
| `store_fuse_start` | 1042 |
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
| `chromeBrowserPssKb` | {'int': 4912} |
| `chromeGpuPssKb` | {'int': 4912} |
| `chromeOtherPssKb` | {'int': 4912} |
| `chromeProcesses` | {'int': 4912} |
| `chromeProfiles` | {'int': 4912} |
| `chromeRendererMaxPssKb` | {'int': 4912} |
| `chromeRendererPssKb` | {'int': 4912} |
| `chromeRenderers` | {'int': 4912} |
| `chromeTabs` | {'int': 4912} |
| `chromeTabsProbedProfiles` | {'int': 4912} |
| `chromeUtilityPssKb` | {'int': 4912} |
| `desktopPssKb` | {'int': 4912} |
| `hostPssKb` | {'int': 4912} |
| `initMode` | {'str': 4912} |
| `kind` | {'str': 4912} |
| `memAvailableKb` | {'int': 4912} |
| `memTotalKb` | {'int': 4912} |
| `memoryTuning` | {'bool': 4912} |
| `otherPssKb` | {'int': 4912} |
| `processes` | {'int': 4912} |
| `pssFallbackProcesses` | {'int': 4912} |
| `pssShmemKb` | {'int': 4912} |
| `shmemKb` | {'int': 4912} |
| `systemdProcesses` | {'int': 4912} |
| `systemdPssKb` | {'int': 4912} |
| `tmpfsDevShmKb` | {'int': 4912} |
| `tmpfsOtherKb` | {'int': 4912} |
| `tmpfsRunKb` | {'int': 4912} |
| `tmpfsRunUserKb` | {'int': 4912} |
| `tmpfsTailnetKb` | {'int': 4912} |
| `tmpfsTotalUsedKb` | {'int': 4912} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4912} |
| `boundedLogPssKb` | {'int': 4912} |
| `boxNodeOtherPssKb` | {'int': 4912} |
| `boxSystemPssKb` | {'int': 4912} |
| `cookiePersistPssKb` | {'int': 4912} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4912} |
| `desktopOtherPssKb` | {'int': 4912} |
| `egressTunnelPssKb` | {'int': 4912} |
| `execDaemonPrimaryPssKb` | {'int': 4912} |
| `execDaemonWindowProcesses` | {'int': 4912} |
| `execDaemonWindowPssKb` | {'int': 4912} |
| `exitWatchPssKb` | {'int': 4912} |
| `kind` | {'str': 4912} |
| `memoryTuning` | {'bool': 4912} |
| `memoryWatchPssKb` | {'int': 4912} |
| `picomPssKb` | {'int': 4912} |
| `playwrightServerPssKb` | {'int': 4912} |
| `playwrightWorkerPssKb` | {'int': 4912} |
| `sandHostPssKb` | {'int': 4912} |
| `sessionSyncPssKb` | {'int': 4912} |
| `storeFusePssKb` | {'int': 4912} |
| `supervisorPssKb` | {'int': 4912} |
| `systemdJournaldPssKb` | {'int': 4912} |
| `systemdOtherPssKb` | {'int': 4912} |
| `trustAnchorsPssKb` | {'int': 4912} |
| `uaGovernorPssKb` | {'int': 4912} |
| `unrecognizedNodeProcesses` | {'int': 4912} |
| `unrecognizedNodePssKb` | {'int': 4912} |
| `unrecognizedOtherPssKb` | {'int': 4912} |
| `webBotAuthPssKb` | {'int': 4912} |
| `websockifyPssKb` | {'int': 4912} |
| `windowRouterPssKb` | {'int': 4912} |
| `x11vncPssKb` | {'int': 4912} |
| `xfcePanelPssKb` | {'int': 4912} |
| `xfwm4PssKb` | {'int': 4912} |
| `xvfbPssKb` | {'int': 4912} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1042} |
| `kind` | {'str': 1042} |
| `source` | {'str': 1042} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4912 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
