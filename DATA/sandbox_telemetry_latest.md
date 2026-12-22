# sandbox_telemetry_parse — 2026-12-22 14:54:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7653187 lines=16601
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7467 |
| `process_role_sample` | 7467 |
| `store_fuse_start` | 1655 |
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
| `chromeBrowserPssKb` | {'int': 7467} |
| `chromeGpuPssKb` | {'int': 7467} |
| `chromeOtherPssKb` | {'int': 7467} |
| `chromeProcesses` | {'int': 7467} |
| `chromeProfiles` | {'int': 7467} |
| `chromeRendererMaxPssKb` | {'int': 7467} |
| `chromeRendererPssKb` | {'int': 7467} |
| `chromeRenderers` | {'int': 7467} |
| `chromeTabs` | {'int': 7467} |
| `chromeTabsProbedProfiles` | {'int': 7467} |
| `chromeUtilityPssKb` | {'int': 7467} |
| `desktopPssKb` | {'int': 7467} |
| `hostPssKb` | {'int': 7467} |
| `kind` | {'str': 7467} |
| `memAvailableKb` | {'int': 7467} |
| `memTotalKb` | {'int': 7467} |
| `otherPssKb` | {'int': 7467} |
| `processes` | {'int': 7467} |
| `pssFallbackProcesses` | {'int': 7467} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7467} |
| `boundedLogPssKb` | {'int': 7467} |
| `boxNodeOtherPssKb` | {'int': 7467} |
| `cookiePersistPssKb` | {'int': 7467} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7467} |
| `execDaemonWindowProcesses` | {'int': 7467} |
| `execDaemonWindowPssKb` | {'int': 7467} |
| `kind` | {'str': 7467} |
| `playwrightServerPssKb` | {'int': 7467} |
| `playwrightWorkerPssKb` | {'int': 7467} |
| `sandHostPssKb` | {'int': 7467} |
| `sessionSyncPssKb` | {'int': 7467} |
| `supervisorPssKb` | {'int': 7467} |
| `uaGovernorPssKb` | {'int': 7467} |
| `unrecognizedNodeProcesses` | {'int': 7467} |
| `unrecognizedNodePssKb` | {'int': 7467} |
| `webBotAuthPssKb` | {'int': 7467} |
| `windowRouterPssKb` | {'int': 7467} |
| `xfcePanelPssKb` | {'int': 7467} |
| `xvfbPssKb` | {'int': 7467} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1655} |
| `kind` | {'str': 1655} |
| `source` | {'str': 1655} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7467 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
