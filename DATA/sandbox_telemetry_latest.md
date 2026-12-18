# sandbox_telemetry_parse — 2026-12-18 13:26:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5836323 lines=12660
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5692 |
| `process_role_sample` | 5692 |
| `store_fuse_start` | 1266 |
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
| `chromeBrowserPssKb` | {'int': 5692} |
| `chromeGpuPssKb` | {'int': 5692} |
| `chromeOtherPssKb` | {'int': 5692} |
| `chromeProcesses` | {'int': 5692} |
| `chromeProfiles` | {'int': 5692} |
| `chromeRendererMaxPssKb` | {'int': 5692} |
| `chromeRendererPssKb` | {'int': 5692} |
| `chromeRenderers` | {'int': 5692} |
| `chromeTabs` | {'int': 5692} |
| `chromeTabsProbedProfiles` | {'int': 5692} |
| `chromeUtilityPssKb` | {'int': 5692} |
| `desktopPssKb` | {'int': 5692} |
| `hostPssKb` | {'int': 5692} |
| `kind` | {'str': 5692} |
| `memAvailableKb` | {'int': 5692} |
| `memTotalKb` | {'int': 5692} |
| `otherPssKb` | {'int': 5692} |
| `processes` | {'int': 5692} |
| `pssFallbackProcesses` | {'int': 5692} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5692} |
| `boundedLogPssKb` | {'int': 5692} |
| `boxNodeOtherPssKb` | {'int': 5692} |
| `cookiePersistPssKb` | {'int': 5692} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5692} |
| `execDaemonWindowProcesses` | {'int': 5692} |
| `execDaemonWindowPssKb` | {'int': 5692} |
| `kind` | {'str': 5692} |
| `playwrightServerPssKb` | {'int': 5692} |
| `playwrightWorkerPssKb` | {'int': 5692} |
| `sandHostPssKb` | {'int': 5692} |
| `sessionSyncPssKb` | {'int': 5692} |
| `supervisorPssKb` | {'int': 5692} |
| `uaGovernorPssKb` | {'int': 5692} |
| `unrecognizedNodeProcesses` | {'int': 5692} |
| `unrecognizedNodePssKb` | {'int': 5692} |
| `webBotAuthPssKb` | {'int': 5692} |
| `windowRouterPssKb` | {'int': 5692} |
| `xfcePanelPssKb` | {'int': 5692} |
| `xvfbPssKb` | {'int': 5692} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1266} |
| `kind` | {'str': 1266} |
| `source` | {'str': 1266} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5692 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
