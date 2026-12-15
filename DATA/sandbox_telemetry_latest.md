# sandbox_telemetry_parse — 2026-12-15 14:52:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2687115 lines=5897
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2621 |
| `process_role_sample` | 2621 |
| `store_fuse_start` | 647 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 2621} |
| `chromeGpuPssKb` | {'int': 2621} |
| `chromeOtherPssKb` | {'int': 2621} |
| `chromeProcesses` | {'int': 2621} |
| `chromeProfiles` | {'int': 2621} |
| `chromeRendererMaxPssKb` | {'int': 2621} |
| `chromeRendererPssKb` | {'int': 2621} |
| `chromeRenderers` | {'int': 2621} |
| `chromeTabs` | {'int': 2621} |
| `chromeTabsProbedProfiles` | {'int': 2621} |
| `chromeUtilityPssKb` | {'int': 2621} |
| `desktopPssKb` | {'int': 2621} |
| `hostPssKb` | {'int': 2621} |
| `kind` | {'str': 2621} |
| `memAvailableKb` | {'int': 2621} |
| `memTotalKb` | {'int': 2621} |
| `otherPssKb` | {'int': 2621} |
| `processes` | {'int': 2621} |
| `pssFallbackProcesses` | {'int': 2621} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2621} |
| `boundedLogPssKb` | {'int': 2621} |
| `boxNodeOtherPssKb` | {'int': 2621} |
| `cookiePersistPssKb` | {'int': 2621} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2621} |
| `execDaemonWindowProcesses` | {'int': 2621} |
| `execDaemonWindowPssKb` | {'int': 2621} |
| `kind` | {'str': 2621} |
| `playwrightServerPssKb` | {'int': 2621} |
| `playwrightWorkerPssKb` | {'int': 2621} |
| `sandHostPssKb` | {'int': 2621} |
| `sessionSyncPssKb` | {'int': 2621} |
| `supervisorPssKb` | {'int': 2621} |
| `uaGovernorPssKb` | {'int': 2621} |
| `unrecognizedNodeProcesses` | {'int': 2621} |
| `unrecognizedNodePssKb` | {'int': 2621} |
| `webBotAuthPssKb` | {'int': 2621} |
| `windowRouterPssKb` | {'int': 2621} |
| `xfcePanelPssKb` | {'int': 2621} |
| `xvfbPssKb` | {'int': 2621} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 647} |
| `kind` | {'str': 647} |
| `source` | {'str': 647} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2621 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
