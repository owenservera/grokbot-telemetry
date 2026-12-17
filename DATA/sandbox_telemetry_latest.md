# sandbox_telemetry_parse — 2026-12-17 08:43:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4564285 lines=9923
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4450 |
| `process_role_sample` | 4450 |
| `store_fuse_start` | 1013 |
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
| `chromeBrowserPssKb` | {'int': 4450} |
| `chromeGpuPssKb` | {'int': 4450} |
| `chromeOtherPssKb` | {'int': 4450} |
| `chromeProcesses` | {'int': 4450} |
| `chromeProfiles` | {'int': 4450} |
| `chromeRendererMaxPssKb` | {'int': 4450} |
| `chromeRendererPssKb` | {'int': 4450} |
| `chromeRenderers` | {'int': 4450} |
| `chromeTabs` | {'int': 4450} |
| `chromeTabsProbedProfiles` | {'int': 4450} |
| `chromeUtilityPssKb` | {'int': 4450} |
| `desktopPssKb` | {'int': 4450} |
| `hostPssKb` | {'int': 4450} |
| `kind` | {'str': 4450} |
| `memAvailableKb` | {'int': 4450} |
| `memTotalKb` | {'int': 4450} |
| `otherPssKb` | {'int': 4450} |
| `processes` | {'int': 4450} |
| `pssFallbackProcesses` | {'int': 4450} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4450} |
| `boundedLogPssKb` | {'int': 4450} |
| `boxNodeOtherPssKb` | {'int': 4450} |
| `cookiePersistPssKb` | {'int': 4450} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4450} |
| `execDaemonWindowProcesses` | {'int': 4450} |
| `execDaemonWindowPssKb` | {'int': 4450} |
| `kind` | {'str': 4450} |
| `playwrightServerPssKb` | {'int': 4450} |
| `playwrightWorkerPssKb` | {'int': 4450} |
| `sandHostPssKb` | {'int': 4450} |
| `sessionSyncPssKb` | {'int': 4450} |
| `supervisorPssKb` | {'int': 4450} |
| `uaGovernorPssKb` | {'int': 4450} |
| `unrecognizedNodeProcesses` | {'int': 4450} |
| `unrecognizedNodePssKb` | {'int': 4450} |
| `webBotAuthPssKb` | {'int': 4450} |
| `windowRouterPssKb` | {'int': 4450} |
| `xfcePanelPssKb` | {'int': 4450} |
| `xvfbPssKb` | {'int': 4450} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1013} |
| `kind` | {'str': 1013} |
| `source` | {'str': 1013} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4450 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
