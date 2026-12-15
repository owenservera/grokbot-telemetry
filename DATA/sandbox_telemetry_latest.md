# sandbox_telemetry_parse — 2026-12-15 13:01:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2609991 lines=5729
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2546 |
| `process_role_sample` | 2546 |
| `store_fuse_start` | 629 |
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
| `chromeBrowserPssKb` | {'int': 2546} |
| `chromeGpuPssKb` | {'int': 2546} |
| `chromeOtherPssKb` | {'int': 2546} |
| `chromeProcesses` | {'int': 2546} |
| `chromeProfiles` | {'int': 2546} |
| `chromeRendererMaxPssKb` | {'int': 2546} |
| `chromeRendererPssKb` | {'int': 2546} |
| `chromeRenderers` | {'int': 2546} |
| `chromeTabs` | {'int': 2546} |
| `chromeTabsProbedProfiles` | {'int': 2546} |
| `chromeUtilityPssKb` | {'int': 2546} |
| `desktopPssKb` | {'int': 2546} |
| `hostPssKb` | {'int': 2546} |
| `kind` | {'str': 2546} |
| `memAvailableKb` | {'int': 2546} |
| `memTotalKb` | {'int': 2546} |
| `otherPssKb` | {'int': 2546} |
| `processes` | {'int': 2546} |
| `pssFallbackProcesses` | {'int': 2546} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2546} |
| `boundedLogPssKb` | {'int': 2546} |
| `boxNodeOtherPssKb` | {'int': 2546} |
| `cookiePersistPssKb` | {'int': 2546} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2546} |
| `execDaemonWindowProcesses` | {'int': 2546} |
| `execDaemonWindowPssKb` | {'int': 2546} |
| `kind` | {'str': 2546} |
| `playwrightServerPssKb` | {'int': 2546} |
| `playwrightWorkerPssKb` | {'int': 2546} |
| `sandHostPssKb` | {'int': 2546} |
| `sessionSyncPssKb` | {'int': 2546} |
| `supervisorPssKb` | {'int': 2546} |
| `uaGovernorPssKb` | {'int': 2546} |
| `unrecognizedNodeProcesses` | {'int': 2546} |
| `unrecognizedNodePssKb` | {'int': 2546} |
| `webBotAuthPssKb` | {'int': 2546} |
| `windowRouterPssKb` | {'int': 2546} |
| `xfcePanelPssKb` | {'int': 2546} |
| `xvfbPssKb` | {'int': 2546} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 629} |
| `kind` | {'str': 629} |
| `source` | {'str': 629} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2546 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
