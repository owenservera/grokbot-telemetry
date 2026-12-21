# sandbox_telemetry_parse — 2026-12-21 16:52:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6730354 lines=14601
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6566 |
| `process_role_sample` | 6566 |
| `store_fuse_start` | 1457 |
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
| `chromeBrowserPssKb` | {'int': 6566} |
| `chromeGpuPssKb` | {'int': 6566} |
| `chromeOtherPssKb` | {'int': 6566} |
| `chromeProcesses` | {'int': 6566} |
| `chromeProfiles` | {'int': 6566} |
| `chromeRendererMaxPssKb` | {'int': 6566} |
| `chromeRendererPssKb` | {'int': 6566} |
| `chromeRenderers` | {'int': 6566} |
| `chromeTabs` | {'int': 6566} |
| `chromeTabsProbedProfiles` | {'int': 6566} |
| `chromeUtilityPssKb` | {'int': 6566} |
| `desktopPssKb` | {'int': 6566} |
| `hostPssKb` | {'int': 6566} |
| `kind` | {'str': 6566} |
| `memAvailableKb` | {'int': 6566} |
| `memTotalKb` | {'int': 6566} |
| `otherPssKb` | {'int': 6566} |
| `processes` | {'int': 6566} |
| `pssFallbackProcesses` | {'int': 6566} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6566} |
| `boundedLogPssKb` | {'int': 6566} |
| `boxNodeOtherPssKb` | {'int': 6566} |
| `cookiePersistPssKb` | {'int': 6566} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6566} |
| `execDaemonWindowProcesses` | {'int': 6566} |
| `execDaemonWindowPssKb` | {'int': 6566} |
| `kind` | {'str': 6566} |
| `playwrightServerPssKb` | {'int': 6566} |
| `playwrightWorkerPssKb` | {'int': 6566} |
| `sandHostPssKb` | {'int': 6566} |
| `sessionSyncPssKb` | {'int': 6566} |
| `supervisorPssKb` | {'int': 6566} |
| `uaGovernorPssKb` | {'int': 6566} |
| `unrecognizedNodeProcesses` | {'int': 6566} |
| `unrecognizedNodePssKb` | {'int': 6566} |
| `webBotAuthPssKb` | {'int': 6566} |
| `windowRouterPssKb` | {'int': 6566} |
| `xfcePanelPssKb` | {'int': 6566} |
| `xvfbPssKb` | {'int': 6566} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1457} |
| `kind` | {'str': 1457} |
| `source` | {'str': 1457} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6566 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
