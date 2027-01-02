# sandbox_telemetry_parse — 2027-01-02 13:21:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7793463 lines=11135
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5027 |
| `process_role_sample` | 5027 |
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
| `chromeBrowserPssKb` | {'int': 5027} |
| `chromeGpuPssKb` | {'int': 5027} |
| `chromeOtherPssKb` | {'int': 5027} |
| `chromeProcesses` | {'int': 5027} |
| `chromeProfiles` | {'int': 5027} |
| `chromeRendererMaxPssKb` | {'int': 5027} |
| `chromeRendererPssKb` | {'int': 5027} |
| `chromeRenderers` | {'int': 5027} |
| `chromeTabs` | {'int': 5027} |
| `chromeTabsProbedProfiles` | {'int': 5027} |
| `chromeUtilityPssKb` | {'int': 5027} |
| `desktopPssKb` | {'int': 5027} |
| `hostPssKb` | {'int': 5027} |
| `initMode` | {'str': 5027} |
| `kind` | {'str': 5027} |
| `memAvailableKb` | {'int': 5027} |
| `memTotalKb` | {'int': 5027} |
| `memoryTuning` | {'bool': 5027} |
| `otherPssKb` | {'int': 5027} |
| `processes` | {'int': 5027} |
| `pssFallbackProcesses` | {'int': 5027} |
| `pssShmemKb` | {'int': 5027} |
| `shmemKb` | {'int': 5027} |
| `systemdProcesses` | {'int': 5027} |
| `systemdPssKb` | {'int': 5027} |
| `tmpfsDevShmKb` | {'int': 5027} |
| `tmpfsOtherKb` | {'int': 5027} |
| `tmpfsRunKb` | {'int': 5027} |
| `tmpfsRunUserKb` | {'int': 5027} |
| `tmpfsTailnetKb` | {'int': 5027} |
| `tmpfsTotalUsedKb` | {'int': 5027} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5027} |
| `boundedLogPssKb` | {'int': 5027} |
| `boxNodeOtherPssKb` | {'int': 5027} |
| `boxSystemPssKb` | {'int': 5027} |
| `cookiePersistPssKb` | {'int': 5027} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5027} |
| `desktopOtherPssKb` | {'int': 5027} |
| `egressTunnelPssKb` | {'int': 5027} |
| `execDaemonPrimaryPssKb` | {'int': 5027} |
| `execDaemonWindowProcesses` | {'int': 5027} |
| `execDaemonWindowPssKb` | {'int': 5027} |
| `exitWatchPssKb` | {'int': 5027} |
| `kind` | {'str': 5027} |
| `memoryTuning` | {'bool': 5027} |
| `memoryWatchPssKb` | {'int': 5027} |
| `picomPssKb` | {'int': 5027} |
| `playwrightServerPssKb` | {'int': 5027} |
| `playwrightWorkerPssKb` | {'int': 5027} |
| `sandHostPssKb` | {'int': 5027} |
| `sessionSyncPssKb` | {'int': 5027} |
| `storeFusePssKb` | {'int': 5027} |
| `supervisorPssKb` | {'int': 5027} |
| `systemdJournaldPssKb` | {'int': 5027} |
| `systemdOtherPssKb` | {'int': 5027} |
| `trustAnchorsPssKb` | {'int': 5027} |
| `uaGovernorPssKb` | {'int': 5027} |
| `unrecognizedNodeProcesses` | {'int': 5027} |
| `unrecognizedNodePssKb` | {'int': 5027} |
| `unrecognizedOtherPssKb` | {'int': 5027} |
| `webBotAuthPssKb` | {'int': 5027} |
| `websockifyPssKb` | {'int': 5027} |
| `windowRouterPssKb` | {'int': 5027} |
| `x11vncPssKb` | {'int': 5027} |
| `xfcePanelPssKb` | {'int': 5027} |
| `xfwm4PssKb` | {'int': 5027} |
| `xvfbPssKb` | {'int': 5027} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1069} |
| `kind` | {'str': 1069} |
| `source` | {'str': 1069} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5027 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
