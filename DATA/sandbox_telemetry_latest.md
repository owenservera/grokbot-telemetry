# sandbox_telemetry_parse — 2026-12-17 00:27:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4178295 lines=9094
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4074 |
| `process_role_sample` | 4074 |
| `store_fuse_start` | 936 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 4074} |
| `chromeGpuPssKb` | {'int': 4074} |
| `chromeOtherPssKb` | {'int': 4074} |
| `chromeProcesses` | {'int': 4074} |
| `chromeProfiles` | {'int': 4074} |
| `chromeRendererMaxPssKb` | {'int': 4074} |
| `chromeRendererPssKb` | {'int': 4074} |
| `chromeRenderers` | {'int': 4074} |
| `chromeTabs` | {'int': 4074} |
| `chromeTabsProbedProfiles` | {'int': 4074} |
| `chromeUtilityPssKb` | {'int': 4074} |
| `desktopPssKb` | {'int': 4074} |
| `hostPssKb` | {'int': 4074} |
| `kind` | {'str': 4074} |
| `memAvailableKb` | {'int': 4074} |
| `memTotalKb` | {'int': 4074} |
| `otherPssKb` | {'int': 4074} |
| `processes` | {'int': 4074} |
| `pssFallbackProcesses` | {'int': 4074} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4074} |
| `boundedLogPssKb` | {'int': 4074} |
| `boxNodeOtherPssKb` | {'int': 4074} |
| `cookiePersistPssKb` | {'int': 4074} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4074} |
| `execDaemonWindowProcesses` | {'int': 4074} |
| `execDaemonWindowPssKb` | {'int': 4074} |
| `kind` | {'str': 4074} |
| `playwrightServerPssKb` | {'int': 4074} |
| `playwrightWorkerPssKb` | {'int': 4074} |
| `sandHostPssKb` | {'int': 4074} |
| `sessionSyncPssKb` | {'int': 4074} |
| `supervisorPssKb` | {'int': 4074} |
| `uaGovernorPssKb` | {'int': 4074} |
| `unrecognizedNodeProcesses` | {'int': 4074} |
| `unrecognizedNodePssKb` | {'int': 4074} |
| `webBotAuthPssKb` | {'int': 4074} |
| `windowRouterPssKb` | {'int': 4074} |
| `xfcePanelPssKb` | {'int': 4074} |
| `xvfbPssKb` | {'int': 4074} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 936} |
| `kind` | {'str': 936} |
| `source` | {'str': 936} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4074 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
