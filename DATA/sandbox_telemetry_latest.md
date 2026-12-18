# sandbox_telemetry_parse — 2026-12-18 05:52:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5513149 lines=11958
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5376 |
| `process_role_sample` | 5376 |
| `store_fuse_start` | 1196 |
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
| `chromeBrowserPssKb` | {'int': 5376} |
| `chromeGpuPssKb` | {'int': 5376} |
| `chromeOtherPssKb` | {'int': 5376} |
| `chromeProcesses` | {'int': 5376} |
| `chromeProfiles` | {'int': 5376} |
| `chromeRendererMaxPssKb` | {'int': 5376} |
| `chromeRendererPssKb` | {'int': 5376} |
| `chromeRenderers` | {'int': 5376} |
| `chromeTabs` | {'int': 5376} |
| `chromeTabsProbedProfiles` | {'int': 5376} |
| `chromeUtilityPssKb` | {'int': 5376} |
| `desktopPssKb` | {'int': 5376} |
| `hostPssKb` | {'int': 5376} |
| `kind` | {'str': 5376} |
| `memAvailableKb` | {'int': 5376} |
| `memTotalKb` | {'int': 5376} |
| `otherPssKb` | {'int': 5376} |
| `processes` | {'int': 5376} |
| `pssFallbackProcesses` | {'int': 5376} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5376} |
| `boundedLogPssKb` | {'int': 5376} |
| `boxNodeOtherPssKb` | {'int': 5376} |
| `cookiePersistPssKb` | {'int': 5376} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5376} |
| `execDaemonWindowProcesses` | {'int': 5376} |
| `execDaemonWindowPssKb` | {'int': 5376} |
| `kind` | {'str': 5376} |
| `playwrightServerPssKb` | {'int': 5376} |
| `playwrightWorkerPssKb` | {'int': 5376} |
| `sandHostPssKb` | {'int': 5376} |
| `sessionSyncPssKb` | {'int': 5376} |
| `supervisorPssKb` | {'int': 5376} |
| `uaGovernorPssKb` | {'int': 5376} |
| `unrecognizedNodeProcesses` | {'int': 5376} |
| `unrecognizedNodePssKb` | {'int': 5376} |
| `webBotAuthPssKb` | {'int': 5376} |
| `windowRouterPssKb` | {'int': 5376} |
| `xfcePanelPssKb` | {'int': 5376} |
| `xvfbPssKb` | {'int': 5376} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1196} |
| `kind` | {'str': 1196} |
| `source` | {'str': 1196} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5376 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
