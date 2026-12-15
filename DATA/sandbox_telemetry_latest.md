# sandbox_telemetry_parse — 2026-12-15 08:55:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2432008 lines=5340
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2373 |
| `process_role_sample` | 2373 |
| `store_fuse_start` | 586 |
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
| `chromeBrowserPssKb` | {'int': 2373} |
| `chromeGpuPssKb` | {'int': 2373} |
| `chromeOtherPssKb` | {'int': 2373} |
| `chromeProcesses` | {'int': 2373} |
| `chromeProfiles` | {'int': 2373} |
| `chromeRendererMaxPssKb` | {'int': 2373} |
| `chromeRendererPssKb` | {'int': 2373} |
| `chromeRenderers` | {'int': 2373} |
| `chromeTabs` | {'int': 2373} |
| `chromeTabsProbedProfiles` | {'int': 2373} |
| `chromeUtilityPssKb` | {'int': 2373} |
| `desktopPssKb` | {'int': 2373} |
| `hostPssKb` | {'int': 2373} |
| `kind` | {'str': 2373} |
| `memAvailableKb` | {'int': 2373} |
| `memTotalKb` | {'int': 2373} |
| `otherPssKb` | {'int': 2373} |
| `processes` | {'int': 2373} |
| `pssFallbackProcesses` | {'int': 2373} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2373} |
| `boundedLogPssKb` | {'int': 2373} |
| `boxNodeOtherPssKb` | {'int': 2373} |
| `cookiePersistPssKb` | {'int': 2373} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2373} |
| `execDaemonWindowProcesses` | {'int': 2373} |
| `execDaemonWindowPssKb` | {'int': 2373} |
| `kind` | {'str': 2373} |
| `playwrightServerPssKb` | {'int': 2373} |
| `playwrightWorkerPssKb` | {'int': 2373} |
| `sandHostPssKb` | {'int': 2373} |
| `sessionSyncPssKb` | {'int': 2373} |
| `supervisorPssKb` | {'int': 2373} |
| `uaGovernorPssKb` | {'int': 2373} |
| `unrecognizedNodeProcesses` | {'int': 2373} |
| `unrecognizedNodePssKb` | {'int': 2373} |
| `webBotAuthPssKb` | {'int': 2373} |
| `windowRouterPssKb` | {'int': 2373} |
| `xfcePanelPssKb` | {'int': 2373} |
| `xvfbPssKb` | {'int': 2373} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 586} |
| `kind` | {'str': 586} |
| `source` | {'str': 586} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2373 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
