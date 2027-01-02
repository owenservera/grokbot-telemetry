# sandbox_telemetry_parse — 2027-01-02 01:42:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7026063 lines=10040
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4532 |
| `process_role_sample` | 4532 |
| `store_fuse_start` | 964 |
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
| `chromeBrowserPssKb` | {'int': 4532} |
| `chromeGpuPssKb` | {'int': 4532} |
| `chromeOtherPssKb` | {'int': 4532} |
| `chromeProcesses` | {'int': 4532} |
| `chromeProfiles` | {'int': 4532} |
| `chromeRendererMaxPssKb` | {'int': 4532} |
| `chromeRendererPssKb` | {'int': 4532} |
| `chromeRenderers` | {'int': 4532} |
| `chromeTabs` | {'int': 4532} |
| `chromeTabsProbedProfiles` | {'int': 4532} |
| `chromeUtilityPssKb` | {'int': 4532} |
| `desktopPssKb` | {'int': 4532} |
| `hostPssKb` | {'int': 4532} |
| `initMode` | {'str': 4532} |
| `kind` | {'str': 4532} |
| `memAvailableKb` | {'int': 4532} |
| `memTotalKb` | {'int': 4532} |
| `memoryTuning` | {'bool': 4532} |
| `otherPssKb` | {'int': 4532} |
| `processes` | {'int': 4532} |
| `pssFallbackProcesses` | {'int': 4532} |
| `pssShmemKb` | {'int': 4532} |
| `shmemKb` | {'int': 4532} |
| `systemdProcesses` | {'int': 4532} |
| `systemdPssKb` | {'int': 4532} |
| `tmpfsDevShmKb` | {'int': 4532} |
| `tmpfsOtherKb` | {'int': 4532} |
| `tmpfsRunKb` | {'int': 4532} |
| `tmpfsRunUserKb` | {'int': 4532} |
| `tmpfsTailnetKb` | {'int': 4532} |
| `tmpfsTotalUsedKb` | {'int': 4532} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4532} |
| `boundedLogPssKb` | {'int': 4532} |
| `boxNodeOtherPssKb` | {'int': 4532} |
| `boxSystemPssKb` | {'int': 4532} |
| `cookiePersistPssKb` | {'int': 4532} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4532} |
| `desktopOtherPssKb` | {'int': 4532} |
| `egressTunnelPssKb` | {'int': 4532} |
| `execDaemonPrimaryPssKb` | {'int': 4532} |
| `execDaemonWindowProcesses` | {'int': 4532} |
| `execDaemonWindowPssKb` | {'int': 4532} |
| `exitWatchPssKb` | {'int': 4532} |
| `kind` | {'str': 4532} |
| `memoryTuning` | {'bool': 4532} |
| `memoryWatchPssKb` | {'int': 4532} |
| `picomPssKb` | {'int': 4532} |
| `playwrightServerPssKb` | {'int': 4532} |
| `playwrightWorkerPssKb` | {'int': 4532} |
| `sandHostPssKb` | {'int': 4532} |
| `sessionSyncPssKb` | {'int': 4532} |
| `storeFusePssKb` | {'int': 4532} |
| `supervisorPssKb` | {'int': 4532} |
| `systemdJournaldPssKb` | {'int': 4532} |
| `systemdOtherPssKb` | {'int': 4532} |
| `trustAnchorsPssKb` | {'int': 4532} |
| `uaGovernorPssKb` | {'int': 4532} |
| `unrecognizedNodeProcesses` | {'int': 4532} |
| `unrecognizedNodePssKb` | {'int': 4532} |
| `unrecognizedOtherPssKb` | {'int': 4532} |
| `webBotAuthPssKb` | {'int': 4532} |
| `websockifyPssKb` | {'int': 4532} |
| `windowRouterPssKb` | {'int': 4532} |
| `x11vncPssKb` | {'int': 4532} |
| `xfcePanelPssKb` | {'int': 4532} |
| `xfwm4PssKb` | {'int': 4532} |
| `xvfbPssKb` | {'int': 4532} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 964} |
| `kind` | {'str': 964} |
| `source` | {'str': 964} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4532 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
