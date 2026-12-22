# sandbox_telemetry_parse — 2026-12-22 21:42:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7929078 lines=17202
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7735 |
| `process_role_sample` | 7735 |
| `store_fuse_start` | 1720 |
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
| `chromeBrowserPssKb` | {'int': 7735} |
| `chromeGpuPssKb` | {'int': 7735} |
| `chromeOtherPssKb` | {'int': 7735} |
| `chromeProcesses` | {'int': 7735} |
| `chromeProfiles` | {'int': 7735} |
| `chromeRendererMaxPssKb` | {'int': 7735} |
| `chromeRendererPssKb` | {'int': 7735} |
| `chromeRenderers` | {'int': 7735} |
| `chromeTabs` | {'int': 7735} |
| `chromeTabsProbedProfiles` | {'int': 7735} |
| `chromeUtilityPssKb` | {'int': 7735} |
| `desktopPssKb` | {'int': 7735} |
| `hostPssKb` | {'int': 7735} |
| `kind` | {'str': 7735} |
| `memAvailableKb` | {'int': 7735} |
| `memTotalKb` | {'int': 7735} |
| `otherPssKb` | {'int': 7735} |
| `processes` | {'int': 7735} |
| `pssFallbackProcesses` | {'int': 7735} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7735} |
| `boundedLogPssKb` | {'int': 7735} |
| `boxNodeOtherPssKb` | {'int': 7735} |
| `cookiePersistPssKb` | {'int': 7735} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7735} |
| `execDaemonWindowProcesses` | {'int': 7735} |
| `execDaemonWindowPssKb` | {'int': 7735} |
| `kind` | {'str': 7735} |
| `playwrightServerPssKb` | {'int': 7735} |
| `playwrightWorkerPssKb` | {'int': 7735} |
| `sandHostPssKb` | {'int': 7735} |
| `sessionSyncPssKb` | {'int': 7735} |
| `supervisorPssKb` | {'int': 7735} |
| `uaGovernorPssKb` | {'int': 7735} |
| `unrecognizedNodeProcesses` | {'int': 7735} |
| `unrecognizedNodePssKb` | {'int': 7735} |
| `webBotAuthPssKb` | {'int': 7735} |
| `windowRouterPssKb` | {'int': 7735} |
| `xfcePanelPssKb` | {'int': 7735} |
| `xvfbPssKb` | {'int': 7735} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1720} |
| `kind` | {'str': 1720} |
| `source` | {'str': 1720} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7735 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
