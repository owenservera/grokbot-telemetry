# sandbox_telemetry_parse — 2026-12-22 21:08:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7907390 lines=17154
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7714 |
| `process_role_sample` | 7714 |
| `store_fuse_start` | 1714 |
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
| `chromeBrowserPssKb` | {'int': 7714} |
| `chromeGpuPssKb` | {'int': 7714} |
| `chromeOtherPssKb` | {'int': 7714} |
| `chromeProcesses` | {'int': 7714} |
| `chromeProfiles` | {'int': 7714} |
| `chromeRendererMaxPssKb` | {'int': 7714} |
| `chromeRendererPssKb` | {'int': 7714} |
| `chromeRenderers` | {'int': 7714} |
| `chromeTabs` | {'int': 7714} |
| `chromeTabsProbedProfiles` | {'int': 7714} |
| `chromeUtilityPssKb` | {'int': 7714} |
| `desktopPssKb` | {'int': 7714} |
| `hostPssKb` | {'int': 7714} |
| `kind` | {'str': 7714} |
| `memAvailableKb` | {'int': 7714} |
| `memTotalKb` | {'int': 7714} |
| `otherPssKb` | {'int': 7714} |
| `processes` | {'int': 7714} |
| `pssFallbackProcesses` | {'int': 7714} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7714} |
| `boundedLogPssKb` | {'int': 7714} |
| `boxNodeOtherPssKb` | {'int': 7714} |
| `cookiePersistPssKb` | {'int': 7714} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7714} |
| `execDaemonWindowProcesses` | {'int': 7714} |
| `execDaemonWindowPssKb` | {'int': 7714} |
| `kind` | {'str': 7714} |
| `playwrightServerPssKb` | {'int': 7714} |
| `playwrightWorkerPssKb` | {'int': 7714} |
| `sandHostPssKb` | {'int': 7714} |
| `sessionSyncPssKb` | {'int': 7714} |
| `supervisorPssKb` | {'int': 7714} |
| `uaGovernorPssKb` | {'int': 7714} |
| `unrecognizedNodeProcesses` | {'int': 7714} |
| `unrecognizedNodePssKb` | {'int': 7714} |
| `webBotAuthPssKb` | {'int': 7714} |
| `windowRouterPssKb` | {'int': 7714} |
| `xfcePanelPssKb` | {'int': 7714} |
| `xvfbPssKb` | {'int': 7714} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1714} |
| `kind` | {'str': 1714} |
| `source` | {'str': 1714} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7714 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
