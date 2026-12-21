# sandbox_telemetry_parse — 2026-12-21 17:38:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6769012 lines=14681
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6604 |
| `process_role_sample` | 6604 |
| `store_fuse_start` | 1461 |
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
| `chromeBrowserPssKb` | {'int': 6604} |
| `chromeGpuPssKb` | {'int': 6604} |
| `chromeOtherPssKb` | {'int': 6604} |
| `chromeProcesses` | {'int': 6604} |
| `chromeProfiles` | {'int': 6604} |
| `chromeRendererMaxPssKb` | {'int': 6604} |
| `chromeRendererPssKb` | {'int': 6604} |
| `chromeRenderers` | {'int': 6604} |
| `chromeTabs` | {'int': 6604} |
| `chromeTabsProbedProfiles` | {'int': 6604} |
| `chromeUtilityPssKb` | {'int': 6604} |
| `desktopPssKb` | {'int': 6604} |
| `hostPssKb` | {'int': 6604} |
| `kind` | {'str': 6604} |
| `memAvailableKb` | {'int': 6604} |
| `memTotalKb` | {'int': 6604} |
| `otherPssKb` | {'int': 6604} |
| `processes` | {'int': 6604} |
| `pssFallbackProcesses` | {'int': 6604} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6604} |
| `boundedLogPssKb` | {'int': 6604} |
| `boxNodeOtherPssKb` | {'int': 6604} |
| `cookiePersistPssKb` | {'int': 6604} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6604} |
| `execDaemonWindowProcesses` | {'int': 6604} |
| `execDaemonWindowPssKb` | {'int': 6604} |
| `kind` | {'str': 6604} |
| `playwrightServerPssKb` | {'int': 6604} |
| `playwrightWorkerPssKb` | {'int': 6604} |
| `sandHostPssKb` | {'int': 6604} |
| `sessionSyncPssKb` | {'int': 6604} |
| `supervisorPssKb` | {'int': 6604} |
| `uaGovernorPssKb` | {'int': 6604} |
| `unrecognizedNodeProcesses` | {'int': 6604} |
| `unrecognizedNodePssKb` | {'int': 6604} |
| `webBotAuthPssKb` | {'int': 6604} |
| `windowRouterPssKb` | {'int': 6604} |
| `xfcePanelPssKb` | {'int': 6604} |
| `xvfbPssKb` | {'int': 6604} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1461} |
| `kind` | {'str': 1461} |
| `source` | {'str': 1461} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6604 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
