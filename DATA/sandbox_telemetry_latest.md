# sandbox_telemetry_parse — 2026-12-22 23:10:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7979896 lines=17317
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7784 |
| `process_role_sample` | 7784 |
| `store_fuse_start` | 1737 |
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
| `chromeBrowserPssKb` | {'int': 7784} |
| `chromeGpuPssKb` | {'int': 7784} |
| `chromeOtherPssKb` | {'int': 7784} |
| `chromeProcesses` | {'int': 7784} |
| `chromeProfiles` | {'int': 7784} |
| `chromeRendererMaxPssKb` | {'int': 7784} |
| `chromeRendererPssKb` | {'int': 7784} |
| `chromeRenderers` | {'int': 7784} |
| `chromeTabs` | {'int': 7784} |
| `chromeTabsProbedProfiles` | {'int': 7784} |
| `chromeUtilityPssKb` | {'int': 7784} |
| `desktopPssKb` | {'int': 7784} |
| `hostPssKb` | {'int': 7784} |
| `kind` | {'str': 7784} |
| `memAvailableKb` | {'int': 7784} |
| `memTotalKb` | {'int': 7784} |
| `otherPssKb` | {'int': 7784} |
| `processes` | {'int': 7784} |
| `pssFallbackProcesses` | {'int': 7784} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7784} |
| `boundedLogPssKb` | {'int': 7784} |
| `boxNodeOtherPssKb` | {'int': 7784} |
| `cookiePersistPssKb` | {'int': 7784} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7784} |
| `execDaemonWindowProcesses` | {'int': 7784} |
| `execDaemonWindowPssKb` | {'int': 7784} |
| `kind` | {'str': 7784} |
| `playwrightServerPssKb` | {'int': 7784} |
| `playwrightWorkerPssKb` | {'int': 7784} |
| `sandHostPssKb` | {'int': 7784} |
| `sessionSyncPssKb` | {'int': 7784} |
| `supervisorPssKb` | {'int': 7784} |
| `uaGovernorPssKb` | {'int': 7784} |
| `unrecognizedNodeProcesses` | {'int': 7784} |
| `unrecognizedNodePssKb` | {'int': 7784} |
| `webBotAuthPssKb` | {'int': 7784} |
| `windowRouterPssKb` | {'int': 7784} |
| `xfcePanelPssKb` | {'int': 7784} |
| `xvfbPssKb` | {'int': 7784} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1737} |
| `kind` | {'str': 1737} |
| `source` | {'str': 1737} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7784 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
