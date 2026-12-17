# sandbox_telemetry_parse — 2026-12-17 03:19:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4307670 lines=9372
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4200 |
| `process_role_sample` | 4200 |
| `store_fuse_start` | 962 |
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
| `chromeBrowserPssKb` | {'int': 4200} |
| `chromeGpuPssKb` | {'int': 4200} |
| `chromeOtherPssKb` | {'int': 4200} |
| `chromeProcesses` | {'int': 4200} |
| `chromeProfiles` | {'int': 4200} |
| `chromeRendererMaxPssKb` | {'int': 4200} |
| `chromeRendererPssKb` | {'int': 4200} |
| `chromeRenderers` | {'int': 4200} |
| `chromeTabs` | {'int': 4200} |
| `chromeTabsProbedProfiles` | {'int': 4200} |
| `chromeUtilityPssKb` | {'int': 4200} |
| `desktopPssKb` | {'int': 4200} |
| `hostPssKb` | {'int': 4200} |
| `kind` | {'str': 4200} |
| `memAvailableKb` | {'int': 4200} |
| `memTotalKb` | {'int': 4200} |
| `otherPssKb` | {'int': 4200} |
| `processes` | {'int': 4200} |
| `pssFallbackProcesses` | {'int': 4200} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4200} |
| `boundedLogPssKb` | {'int': 4200} |
| `boxNodeOtherPssKb` | {'int': 4200} |
| `cookiePersistPssKb` | {'int': 4200} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4200} |
| `execDaemonWindowProcesses` | {'int': 4200} |
| `execDaemonWindowPssKb` | {'int': 4200} |
| `kind` | {'str': 4200} |
| `playwrightServerPssKb` | {'int': 4200} |
| `playwrightWorkerPssKb` | {'int': 4200} |
| `sandHostPssKb` | {'int': 4200} |
| `sessionSyncPssKb` | {'int': 4200} |
| `supervisorPssKb` | {'int': 4200} |
| `uaGovernorPssKb` | {'int': 4200} |
| `unrecognizedNodeProcesses` | {'int': 4200} |
| `unrecognizedNodePssKb` | {'int': 4200} |
| `webBotAuthPssKb` | {'int': 4200} |
| `windowRouterPssKb` | {'int': 4200} |
| `xfcePanelPssKb` | {'int': 4200} |
| `xvfbPssKb` | {'int': 4200} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 962} |
| `kind` | {'str': 962} |
| `source` | {'str': 962} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4200 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
