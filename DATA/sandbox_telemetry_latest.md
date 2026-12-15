# sandbox_telemetry_parse — 2026-12-15 11:20:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2536919 lines=5569
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2475 |
| `process_role_sample` | 2475 |
| `store_fuse_start` | 611 |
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
| `chromeBrowserPssKb` | {'int': 2475} |
| `chromeGpuPssKb` | {'int': 2475} |
| `chromeOtherPssKb` | {'int': 2475} |
| `chromeProcesses` | {'int': 2475} |
| `chromeProfiles` | {'int': 2475} |
| `chromeRendererMaxPssKb` | {'int': 2475} |
| `chromeRendererPssKb` | {'int': 2475} |
| `chromeRenderers` | {'int': 2475} |
| `chromeTabs` | {'int': 2475} |
| `chromeTabsProbedProfiles` | {'int': 2475} |
| `chromeUtilityPssKb` | {'int': 2475} |
| `desktopPssKb` | {'int': 2475} |
| `hostPssKb` | {'int': 2475} |
| `kind` | {'str': 2475} |
| `memAvailableKb` | {'int': 2475} |
| `memTotalKb` | {'int': 2475} |
| `otherPssKb` | {'int': 2475} |
| `processes` | {'int': 2475} |
| `pssFallbackProcesses` | {'int': 2475} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2475} |
| `boundedLogPssKb` | {'int': 2475} |
| `boxNodeOtherPssKb` | {'int': 2475} |
| `cookiePersistPssKb` | {'int': 2475} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2475} |
| `execDaemonWindowProcesses` | {'int': 2475} |
| `execDaemonWindowPssKb` | {'int': 2475} |
| `kind` | {'str': 2475} |
| `playwrightServerPssKb` | {'int': 2475} |
| `playwrightWorkerPssKb` | {'int': 2475} |
| `sandHostPssKb` | {'int': 2475} |
| `sessionSyncPssKb` | {'int': 2475} |
| `supervisorPssKb` | {'int': 2475} |
| `uaGovernorPssKb` | {'int': 2475} |
| `unrecognizedNodeProcesses` | {'int': 2475} |
| `unrecognizedNodePssKb` | {'int': 2475} |
| `webBotAuthPssKb` | {'int': 2475} |
| `windowRouterPssKb` | {'int': 2475} |
| `xfcePanelPssKb` | {'int': 2475} |
| `xvfbPssKb` | {'int': 2475} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 611} |
| `kind` | {'str': 611} |
| `source` | {'str': 611} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2475 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
