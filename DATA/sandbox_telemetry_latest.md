# sandbox_telemetry_parse — 2026-12-15 11:12:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2530711 lines=5555
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2469 |
| `process_role_sample` | 2469 |
| `store_fuse_start` | 609 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 2469} |
| `chromeGpuPssKb` | {'int': 2469} |
| `chromeOtherPssKb` | {'int': 2469} |
| `chromeProcesses` | {'int': 2469} |
| `chromeProfiles` | {'int': 2469} |
| `chromeRendererMaxPssKb` | {'int': 2469} |
| `chromeRendererPssKb` | {'int': 2469} |
| `chromeRenderers` | {'int': 2469} |
| `chromeTabs` | {'int': 2469} |
| `chromeTabsProbedProfiles` | {'int': 2469} |
| `chromeUtilityPssKb` | {'int': 2469} |
| `desktopPssKb` | {'int': 2469} |
| `hostPssKb` | {'int': 2469} |
| `kind` | {'str': 2469} |
| `memAvailableKb` | {'int': 2469} |
| `memTotalKb` | {'int': 2469} |
| `otherPssKb` | {'int': 2469} |
| `processes` | {'int': 2469} |
| `pssFallbackProcesses` | {'int': 2469} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2469} |
| `boundedLogPssKb` | {'int': 2469} |
| `boxNodeOtherPssKb` | {'int': 2469} |
| `cookiePersistPssKb` | {'int': 2469} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2469} |
| `execDaemonWindowProcesses` | {'int': 2469} |
| `execDaemonWindowPssKb` | {'int': 2469} |
| `kind` | {'str': 2469} |
| `playwrightServerPssKb` | {'int': 2469} |
| `playwrightWorkerPssKb` | {'int': 2469} |
| `sandHostPssKb` | {'int': 2469} |
| `sessionSyncPssKb` | {'int': 2469} |
| `supervisorPssKb` | {'int': 2469} |
| `uaGovernorPssKb` | {'int': 2469} |
| `unrecognizedNodeProcesses` | {'int': 2469} |
| `unrecognizedNodePssKb` | {'int': 2469} |
| `webBotAuthPssKb` | {'int': 2469} |
| `windowRouterPssKb` | {'int': 2469} |
| `xfcePanelPssKb` | {'int': 2469} |
| `xvfbPssKb` | {'int': 2469} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 609} |
| `kind` | {'str': 609} |
| `source` | {'str': 609} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2469 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
