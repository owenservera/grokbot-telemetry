# sandbox_telemetry_parse — 2026-12-21 15:13:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6655954 lines=14442
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6493 |
| `process_role_sample` | 6493 |
| `store_fuse_start` | 1444 |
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
| `chromeBrowserPssKb` | {'int': 6493} |
| `chromeGpuPssKb` | {'int': 6493} |
| `chromeOtherPssKb` | {'int': 6493} |
| `chromeProcesses` | {'int': 6493} |
| `chromeProfiles` | {'int': 6493} |
| `chromeRendererMaxPssKb` | {'int': 6493} |
| `chromeRendererPssKb` | {'int': 6493} |
| `chromeRenderers` | {'int': 6493} |
| `chromeTabs` | {'int': 6493} |
| `chromeTabsProbedProfiles` | {'int': 6493} |
| `chromeUtilityPssKb` | {'int': 6493} |
| `desktopPssKb` | {'int': 6493} |
| `hostPssKb` | {'int': 6493} |
| `kind` | {'str': 6493} |
| `memAvailableKb` | {'int': 6493} |
| `memTotalKb` | {'int': 6493} |
| `otherPssKb` | {'int': 6493} |
| `processes` | {'int': 6493} |
| `pssFallbackProcesses` | {'int': 6493} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6493} |
| `boundedLogPssKb` | {'int': 6493} |
| `boxNodeOtherPssKb` | {'int': 6493} |
| `cookiePersistPssKb` | {'int': 6493} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6493} |
| `execDaemonWindowProcesses` | {'int': 6493} |
| `execDaemonWindowPssKb` | {'int': 6493} |
| `kind` | {'str': 6493} |
| `playwrightServerPssKb` | {'int': 6493} |
| `playwrightWorkerPssKb` | {'int': 6493} |
| `sandHostPssKb` | {'int': 6493} |
| `sessionSyncPssKb` | {'int': 6493} |
| `supervisorPssKb` | {'int': 6493} |
| `uaGovernorPssKb` | {'int': 6493} |
| `unrecognizedNodeProcesses` | {'int': 6493} |
| `unrecognizedNodePssKb` | {'int': 6493} |
| `webBotAuthPssKb` | {'int': 6493} |
| `windowRouterPssKb` | {'int': 6493} |
| `xfcePanelPssKb` | {'int': 6493} |
| `xvfbPssKb` | {'int': 6493} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1444} |
| `kind` | {'str': 1444} |
| `source` | {'str': 1444} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6493 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
