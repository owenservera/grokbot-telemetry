# sandbox_telemetry_parse — 2026-12-23 06:27:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8295707 lines=17991
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8092 |
| `process_role_sample` | 8092 |
| `store_fuse_start` | 1795 |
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
| `chromeBrowserPssKb` | {'int': 8092} |
| `chromeGpuPssKb` | {'int': 8092} |
| `chromeOtherPssKb` | {'int': 8092} |
| `chromeProcesses` | {'int': 8092} |
| `chromeProfiles` | {'int': 8092} |
| `chromeRendererMaxPssKb` | {'int': 8092} |
| `chromeRendererPssKb` | {'int': 8092} |
| `chromeRenderers` | {'int': 8092} |
| `chromeTabs` | {'int': 8092} |
| `chromeTabsProbedProfiles` | {'int': 8092} |
| `chromeUtilityPssKb` | {'int': 8092} |
| `desktopPssKb` | {'int': 8092} |
| `hostPssKb` | {'int': 8092} |
| `kind` | {'str': 8092} |
| `memAvailableKb` | {'int': 8092} |
| `memTotalKb` | {'int': 8092} |
| `otherPssKb` | {'int': 8092} |
| `processes` | {'int': 8092} |
| `pssFallbackProcesses` | {'int': 8092} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 8092} |
| `boundedLogPssKb` | {'int': 8092} |
| `boxNodeOtherPssKb` | {'int': 8092} |
| `cookiePersistPssKb` | {'int': 8092} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 8092} |
| `execDaemonWindowProcesses` | {'int': 8092} |
| `execDaemonWindowPssKb` | {'int': 8092} |
| `kind` | {'str': 8092} |
| `playwrightServerPssKb` | {'int': 8092} |
| `playwrightWorkerPssKb` | {'int': 8092} |
| `sandHostPssKb` | {'int': 8092} |
| `sessionSyncPssKb` | {'int': 8092} |
| `supervisorPssKb` | {'int': 8092} |
| `uaGovernorPssKb` | {'int': 8092} |
| `unrecognizedNodeProcesses` | {'int': 8092} |
| `unrecognizedNodePssKb` | {'int': 8092} |
| `webBotAuthPssKb` | {'int': 8092} |
| `windowRouterPssKb` | {'int': 8092} |
| `xfcePanelPssKb` | {'int': 8092} |
| `xvfbPssKb` | {'int': 8092} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1795} |
| `kind` | {'str': 1795} |
| `source` | {'str': 1795} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=8092 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
