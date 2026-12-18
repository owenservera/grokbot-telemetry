# sandbox_telemetry_parse — 2026-12-18 20:12:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6105817 lines=13251
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5955 |
| `process_role_sample` | 5955 |
| `store_fuse_start` | 1331 |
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
| `chromeBrowserPssKb` | {'int': 5955} |
| `chromeGpuPssKb` | {'int': 5955} |
| `chromeOtherPssKb` | {'int': 5955} |
| `chromeProcesses` | {'int': 5955} |
| `chromeProfiles` | {'int': 5955} |
| `chromeRendererMaxPssKb` | {'int': 5955} |
| `chromeRendererPssKb` | {'int': 5955} |
| `chromeRenderers` | {'int': 5955} |
| `chromeTabs` | {'int': 5955} |
| `chromeTabsProbedProfiles` | {'int': 5955} |
| `chromeUtilityPssKb` | {'int': 5955} |
| `desktopPssKb` | {'int': 5955} |
| `hostPssKb` | {'int': 5955} |
| `kind` | {'str': 5955} |
| `memAvailableKb` | {'int': 5955} |
| `memTotalKb` | {'int': 5955} |
| `otherPssKb` | {'int': 5955} |
| `processes` | {'int': 5955} |
| `pssFallbackProcesses` | {'int': 5955} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5955} |
| `boundedLogPssKb` | {'int': 5955} |
| `boxNodeOtherPssKb` | {'int': 5955} |
| `cookiePersistPssKb` | {'int': 5955} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5955} |
| `execDaemonWindowProcesses` | {'int': 5955} |
| `execDaemonWindowPssKb` | {'int': 5955} |
| `kind` | {'str': 5955} |
| `playwrightServerPssKb` | {'int': 5955} |
| `playwrightWorkerPssKb` | {'int': 5955} |
| `sandHostPssKb` | {'int': 5955} |
| `sessionSyncPssKb` | {'int': 5955} |
| `supervisorPssKb` | {'int': 5955} |
| `uaGovernorPssKb` | {'int': 5955} |
| `unrecognizedNodeProcesses` | {'int': 5955} |
| `unrecognizedNodePssKb` | {'int': 5955} |
| `webBotAuthPssKb` | {'int': 5955} |
| `windowRouterPssKb` | {'int': 5955} |
| `xfcePanelPssKb` | {'int': 5955} |
| `xvfbPssKb` | {'int': 5955} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1331} |
| `kind` | {'str': 1331} |
| `source` | {'str': 1331} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5955 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
