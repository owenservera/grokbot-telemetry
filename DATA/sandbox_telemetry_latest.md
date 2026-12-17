# sandbox_telemetry_parse — 2026-12-17 18:34:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5017494 lines=10891
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4892 |
| `process_role_sample` | 4892 |
| `store_fuse_start` | 1097 |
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
| `chromeBrowserPssKb` | {'int': 4892} |
| `chromeGpuPssKb` | {'int': 4892} |
| `chromeOtherPssKb` | {'int': 4892} |
| `chromeProcesses` | {'int': 4892} |
| `chromeProfiles` | {'int': 4892} |
| `chromeRendererMaxPssKb` | {'int': 4892} |
| `chromeRendererPssKb` | {'int': 4892} |
| `chromeRenderers` | {'int': 4892} |
| `chromeTabs` | {'int': 4892} |
| `chromeTabsProbedProfiles` | {'int': 4892} |
| `chromeUtilityPssKb` | {'int': 4892} |
| `desktopPssKb` | {'int': 4892} |
| `hostPssKb` | {'int': 4892} |
| `kind` | {'str': 4892} |
| `memAvailableKb` | {'int': 4892} |
| `memTotalKb` | {'int': 4892} |
| `otherPssKb` | {'int': 4892} |
| `processes` | {'int': 4892} |
| `pssFallbackProcesses` | {'int': 4892} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4892} |
| `boundedLogPssKb` | {'int': 4892} |
| `boxNodeOtherPssKb` | {'int': 4892} |
| `cookiePersistPssKb` | {'int': 4892} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4892} |
| `execDaemonWindowProcesses` | {'int': 4892} |
| `execDaemonWindowPssKb` | {'int': 4892} |
| `kind` | {'str': 4892} |
| `playwrightServerPssKb` | {'int': 4892} |
| `playwrightWorkerPssKb` | {'int': 4892} |
| `sandHostPssKb` | {'int': 4892} |
| `sessionSyncPssKb` | {'int': 4892} |
| `supervisorPssKb` | {'int': 4892} |
| `uaGovernorPssKb` | {'int': 4892} |
| `unrecognizedNodeProcesses` | {'int': 4892} |
| `unrecognizedNodePssKb` | {'int': 4892} |
| `webBotAuthPssKb` | {'int': 4892} |
| `windowRouterPssKb` | {'int': 4892} |
| `xfcePanelPssKb` | {'int': 4892} |
| `xvfbPssKb` | {'int': 4892} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1097} |
| `kind` | {'str': 1097} |
| `source` | {'str': 1097} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4892 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
