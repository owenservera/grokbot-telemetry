# sandbox_telemetry_parse — 2026-12-15 05:10:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2276458 lines=4998
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2222 |
| `process_role_sample` | 2222 |
| `store_fuse_start` | 546 |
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
| `chromeBrowserPssKb` | {'int': 2222} |
| `chromeGpuPssKb` | {'int': 2222} |
| `chromeOtherPssKb` | {'int': 2222} |
| `chromeProcesses` | {'int': 2222} |
| `chromeProfiles` | {'int': 2222} |
| `chromeRendererMaxPssKb` | {'int': 2222} |
| `chromeRendererPssKb` | {'int': 2222} |
| `chromeRenderers` | {'int': 2222} |
| `chromeTabs` | {'int': 2222} |
| `chromeTabsProbedProfiles` | {'int': 2222} |
| `chromeUtilityPssKb` | {'int': 2222} |
| `desktopPssKb` | {'int': 2222} |
| `hostPssKb` | {'int': 2222} |
| `kind` | {'str': 2222} |
| `memAvailableKb` | {'int': 2222} |
| `memTotalKb` | {'int': 2222} |
| `otherPssKb` | {'int': 2222} |
| `processes` | {'int': 2222} |
| `pssFallbackProcesses` | {'int': 2222} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2222} |
| `boundedLogPssKb` | {'int': 2222} |
| `boxNodeOtherPssKb` | {'int': 2222} |
| `cookiePersistPssKb` | {'int': 2222} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2222} |
| `execDaemonWindowProcesses` | {'int': 2222} |
| `execDaemonWindowPssKb` | {'int': 2222} |
| `kind` | {'str': 2222} |
| `playwrightServerPssKb` | {'int': 2222} |
| `playwrightWorkerPssKb` | {'int': 2222} |
| `sandHostPssKb` | {'int': 2222} |
| `sessionSyncPssKb` | {'int': 2222} |
| `supervisorPssKb` | {'int': 2222} |
| `uaGovernorPssKb` | {'int': 2222} |
| `unrecognizedNodeProcesses` | {'int': 2222} |
| `unrecognizedNodePssKb` | {'int': 2222} |
| `webBotAuthPssKb` | {'int': 2222} |
| `windowRouterPssKb` | {'int': 2222} |
| `xfcePanelPssKb` | {'int': 2222} |
| `xvfbPssKb` | {'int': 2222} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 546} |
| `kind` | {'str': 546} |
| `source` | {'str': 546} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2222 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
