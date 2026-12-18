# sandbox_telemetry_parse — 2026-12-18 13:17:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5828201 lines=12643
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5684 |
| `process_role_sample` | 5684 |
| `store_fuse_start` | 1265 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 5684} |
| `chromeGpuPssKb` | {'int': 5684} |
| `chromeOtherPssKb` | {'int': 5684} |
| `chromeProcesses` | {'int': 5684} |
| `chromeProfiles` | {'int': 5684} |
| `chromeRendererMaxPssKb` | {'int': 5684} |
| `chromeRendererPssKb` | {'int': 5684} |
| `chromeRenderers` | {'int': 5684} |
| `chromeTabs` | {'int': 5684} |
| `chromeTabsProbedProfiles` | {'int': 5684} |
| `chromeUtilityPssKb` | {'int': 5684} |
| `desktopPssKb` | {'int': 5684} |
| `hostPssKb` | {'int': 5684} |
| `kind` | {'str': 5684} |
| `memAvailableKb` | {'int': 5684} |
| `memTotalKb` | {'int': 5684} |
| `otherPssKb` | {'int': 5684} |
| `processes` | {'int': 5684} |
| `pssFallbackProcesses` | {'int': 5684} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5684} |
| `boundedLogPssKb` | {'int': 5684} |
| `boxNodeOtherPssKb` | {'int': 5684} |
| `cookiePersistPssKb` | {'int': 5684} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5684} |
| `execDaemonWindowProcesses` | {'int': 5684} |
| `execDaemonWindowPssKb` | {'int': 5684} |
| `kind` | {'str': 5684} |
| `playwrightServerPssKb` | {'int': 5684} |
| `playwrightWorkerPssKb` | {'int': 5684} |
| `sandHostPssKb` | {'int': 5684} |
| `sessionSyncPssKb` | {'int': 5684} |
| `supervisorPssKb` | {'int': 5684} |
| `uaGovernorPssKb` | {'int': 5684} |
| `unrecognizedNodeProcesses` | {'int': 5684} |
| `unrecognizedNodePssKb` | {'int': 5684} |
| `webBotAuthPssKb` | {'int': 5684} |
| `windowRouterPssKb` | {'int': 5684} |
| `xfcePanelPssKb` | {'int': 5684} |
| `xvfbPssKb` | {'int': 5684} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1265} |
| `kind` | {'str': 1265} |
| `source` | {'str': 1265} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5684 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
