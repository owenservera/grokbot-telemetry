# sandbox_telemetry_parse — 2026-12-21 17:09:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6744528 lines=14630
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6580 |
| `process_role_sample` | 6580 |
| `store_fuse_start` | 1458 |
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
| `chromeBrowserPssKb` | {'int': 6580} |
| `chromeGpuPssKb` | {'int': 6580} |
| `chromeOtherPssKb` | {'int': 6580} |
| `chromeProcesses` | {'int': 6580} |
| `chromeProfiles` | {'int': 6580} |
| `chromeRendererMaxPssKb` | {'int': 6580} |
| `chromeRendererPssKb` | {'int': 6580} |
| `chromeRenderers` | {'int': 6580} |
| `chromeTabs` | {'int': 6580} |
| `chromeTabsProbedProfiles` | {'int': 6580} |
| `chromeUtilityPssKb` | {'int': 6580} |
| `desktopPssKb` | {'int': 6580} |
| `hostPssKb` | {'int': 6580} |
| `kind` | {'str': 6580} |
| `memAvailableKb` | {'int': 6580} |
| `memTotalKb` | {'int': 6580} |
| `otherPssKb` | {'int': 6580} |
| `processes` | {'int': 6580} |
| `pssFallbackProcesses` | {'int': 6580} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6580} |
| `boundedLogPssKb` | {'int': 6580} |
| `boxNodeOtherPssKb` | {'int': 6580} |
| `cookiePersistPssKb` | {'int': 6580} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6580} |
| `execDaemonWindowProcesses` | {'int': 6580} |
| `execDaemonWindowPssKb` | {'int': 6580} |
| `kind` | {'str': 6580} |
| `playwrightServerPssKb` | {'int': 6580} |
| `playwrightWorkerPssKb` | {'int': 6580} |
| `sandHostPssKb` | {'int': 6580} |
| `sessionSyncPssKb` | {'int': 6580} |
| `supervisorPssKb` | {'int': 6580} |
| `uaGovernorPssKb` | {'int': 6580} |
| `unrecognizedNodeProcesses` | {'int': 6580} |
| `unrecognizedNodePssKb` | {'int': 6580} |
| `webBotAuthPssKb` | {'int': 6580} |
| `windowRouterPssKb` | {'int': 6580} |
| `xfcePanelPssKb` | {'int': 6580} |
| `xvfbPssKb` | {'int': 6580} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1458} |
| `kind` | {'str': 1458} |
| `source` | {'str': 1458} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6580 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
