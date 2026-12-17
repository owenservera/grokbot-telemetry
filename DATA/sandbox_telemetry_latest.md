# sandbox_telemetry_parse — 2026-12-17 21:45:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5153388 lines=11189
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5024 |
| `process_role_sample` | 5024 |
| `store_fuse_start` | 1131 |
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
| `chromeBrowserPssKb` | {'int': 5024} |
| `chromeGpuPssKb` | {'int': 5024} |
| `chromeOtherPssKb` | {'int': 5024} |
| `chromeProcesses` | {'int': 5024} |
| `chromeProfiles` | {'int': 5024} |
| `chromeRendererMaxPssKb` | {'int': 5024} |
| `chromeRendererPssKb` | {'int': 5024} |
| `chromeRenderers` | {'int': 5024} |
| `chromeTabs` | {'int': 5024} |
| `chromeTabsProbedProfiles` | {'int': 5024} |
| `chromeUtilityPssKb` | {'int': 5024} |
| `desktopPssKb` | {'int': 5024} |
| `hostPssKb` | {'int': 5024} |
| `kind` | {'str': 5024} |
| `memAvailableKb` | {'int': 5024} |
| `memTotalKb` | {'int': 5024} |
| `otherPssKb` | {'int': 5024} |
| `processes` | {'int': 5024} |
| `pssFallbackProcesses` | {'int': 5024} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5024} |
| `boundedLogPssKb` | {'int': 5024} |
| `boxNodeOtherPssKb` | {'int': 5024} |
| `cookiePersistPssKb` | {'int': 5024} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5024} |
| `execDaemonWindowProcesses` | {'int': 5024} |
| `execDaemonWindowPssKb` | {'int': 5024} |
| `kind` | {'str': 5024} |
| `playwrightServerPssKb` | {'int': 5024} |
| `playwrightWorkerPssKb` | {'int': 5024} |
| `sandHostPssKb` | {'int': 5024} |
| `sessionSyncPssKb` | {'int': 5024} |
| `supervisorPssKb` | {'int': 5024} |
| `uaGovernorPssKb` | {'int': 5024} |
| `unrecognizedNodeProcesses` | {'int': 5024} |
| `unrecognizedNodePssKb` | {'int': 5024} |
| `webBotAuthPssKb` | {'int': 5024} |
| `windowRouterPssKb` | {'int': 5024} |
| `xfcePanelPssKb` | {'int': 5024} |
| `xvfbPssKb` | {'int': 5024} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1131} |
| `kind` | {'str': 1131} |
| `source` | {'str': 1131} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5024 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
