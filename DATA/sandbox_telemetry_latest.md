# sandbox_telemetry_parse — 2027-01-02 13:24:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7798074 lines=11141
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5030 |
| `process_role_sample` | 5030 |
| `store_fuse_start` | 1069 |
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
| `chromeBrowserPssKb` | {'int': 5030} |
| `chromeGpuPssKb` | {'int': 5030} |
| `chromeOtherPssKb` | {'int': 5030} |
| `chromeProcesses` | {'int': 5030} |
| `chromeProfiles` | {'int': 5030} |
| `chromeRendererMaxPssKb` | {'int': 5030} |
| `chromeRendererPssKb` | {'int': 5030} |
| `chromeRenderers` | {'int': 5030} |
| `chromeTabs` | {'int': 5030} |
| `chromeTabsProbedProfiles` | {'int': 5030} |
| `chromeUtilityPssKb` | {'int': 5030} |
| `desktopPssKb` | {'int': 5030} |
| `hostPssKb` | {'int': 5030} |
| `initMode` | {'str': 5030} |
| `kind` | {'str': 5030} |
| `memAvailableKb` | {'int': 5030} |
| `memTotalKb` | {'int': 5030} |
| `memoryTuning` | {'bool': 5030} |
| `otherPssKb` | {'int': 5030} |
| `processes` | {'int': 5030} |
| `pssFallbackProcesses` | {'int': 5030} |
| `pssShmemKb` | {'int': 5030} |
| `shmemKb` | {'int': 5030} |
| `systemdProcesses` | {'int': 5030} |
| `systemdPssKb` | {'int': 5030} |
| `tmpfsDevShmKb` | {'int': 5030} |
| `tmpfsOtherKb` | {'int': 5030} |
| `tmpfsRunKb` | {'int': 5030} |
| `tmpfsRunUserKb` | {'int': 5030} |
| `tmpfsTailnetKb` | {'int': 5030} |
| `tmpfsTotalUsedKb` | {'int': 5030} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5030} |
| `boundedLogPssKb` | {'int': 5030} |
| `boxNodeOtherPssKb` | {'int': 5030} |
| `boxSystemPssKb` | {'int': 5030} |
| `cookiePersistPssKb` | {'int': 5030} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5030} |
| `desktopOtherPssKb` | {'int': 5030} |
| `egressTunnelPssKb` | {'int': 5030} |
| `execDaemonPrimaryPssKb` | {'int': 5030} |
| `execDaemonWindowProcesses` | {'int': 5030} |
| `execDaemonWindowPssKb` | {'int': 5030} |
| `exitWatchPssKb` | {'int': 5030} |
| `kind` | {'str': 5030} |
| `memoryTuning` | {'bool': 5030} |
| `memoryWatchPssKb` | {'int': 5030} |
| `picomPssKb` | {'int': 5030} |
| `playwrightServerPssKb` | {'int': 5030} |
| `playwrightWorkerPssKb` | {'int': 5030} |
| `sandHostPssKb` | {'int': 5030} |
| `sessionSyncPssKb` | {'int': 5030} |
| `storeFusePssKb` | {'int': 5030} |
| `supervisorPssKb` | {'int': 5030} |
| `systemdJournaldPssKb` | {'int': 5030} |
| `systemdOtherPssKb` | {'int': 5030} |
| `trustAnchorsPssKb` | {'int': 5030} |
| `uaGovernorPssKb` | {'int': 5030} |
| `unrecognizedNodeProcesses` | {'int': 5030} |
| `unrecognizedNodePssKb` | {'int': 5030} |
| `unrecognizedOtherPssKb` | {'int': 5030} |
| `webBotAuthPssKb` | {'int': 5030} |
| `websockifyPssKb` | {'int': 5030} |
| `windowRouterPssKb` | {'int': 5030} |
| `x11vncPssKb` | {'int': 5030} |
| `xfcePanelPssKb` | {'int': 5030} |
| `xfwm4PssKb` | {'int': 5030} |
| `xvfbPssKb` | {'int': 5030} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1069} |
| `kind` | {'str': 1069} |
| `source` | {'str': 1069} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5030 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
