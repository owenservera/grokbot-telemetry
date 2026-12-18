# sandbox_telemetry_parse — 2026-12-18 13:18:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5829207 lines=12645
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5685 |
| `process_role_sample` | 5685 |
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
| `chromeBrowserPssKb` | {'int': 5685} |
| `chromeGpuPssKb` | {'int': 5685} |
| `chromeOtherPssKb` | {'int': 5685} |
| `chromeProcesses` | {'int': 5685} |
| `chromeProfiles` | {'int': 5685} |
| `chromeRendererMaxPssKb` | {'int': 5685} |
| `chromeRendererPssKb` | {'int': 5685} |
| `chromeRenderers` | {'int': 5685} |
| `chromeTabs` | {'int': 5685} |
| `chromeTabsProbedProfiles` | {'int': 5685} |
| `chromeUtilityPssKb` | {'int': 5685} |
| `desktopPssKb` | {'int': 5685} |
| `hostPssKb` | {'int': 5685} |
| `kind` | {'str': 5685} |
| `memAvailableKb` | {'int': 5685} |
| `memTotalKb` | {'int': 5685} |
| `otherPssKb` | {'int': 5685} |
| `processes` | {'int': 5685} |
| `pssFallbackProcesses` | {'int': 5685} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5685} |
| `boundedLogPssKb` | {'int': 5685} |
| `boxNodeOtherPssKb` | {'int': 5685} |
| `cookiePersistPssKb` | {'int': 5685} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5685} |
| `execDaemonWindowProcesses` | {'int': 5685} |
| `execDaemonWindowPssKb` | {'int': 5685} |
| `kind` | {'str': 5685} |
| `playwrightServerPssKb` | {'int': 5685} |
| `playwrightWorkerPssKb` | {'int': 5685} |
| `sandHostPssKb` | {'int': 5685} |
| `sessionSyncPssKb` | {'int': 5685} |
| `supervisorPssKb` | {'int': 5685} |
| `uaGovernorPssKb` | {'int': 5685} |
| `unrecognizedNodeProcesses` | {'int': 5685} |
| `unrecognizedNodePssKb` | {'int': 5685} |
| `webBotAuthPssKb` | {'int': 5685} |
| `windowRouterPssKb` | {'int': 5685} |
| `xfcePanelPssKb` | {'int': 5685} |
| `xvfbPssKb` | {'int': 5685} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1265} |
| `kind` | {'str': 1265} |
| `source` | {'str': 1265} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5685 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
