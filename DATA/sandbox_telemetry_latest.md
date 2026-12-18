# sandbox_telemetry_parse — 2026-12-18 03:25:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5399148 lines=11716
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5264 |
| `process_role_sample` | 5264 |
| `store_fuse_start` | 1178 |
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
| `chromeBrowserPssKb` | {'int': 5264} |
| `chromeGpuPssKb` | {'int': 5264} |
| `chromeOtherPssKb` | {'int': 5264} |
| `chromeProcesses` | {'int': 5264} |
| `chromeProfiles` | {'int': 5264} |
| `chromeRendererMaxPssKb` | {'int': 5264} |
| `chromeRendererPssKb` | {'int': 5264} |
| `chromeRenderers` | {'int': 5264} |
| `chromeTabs` | {'int': 5264} |
| `chromeTabsProbedProfiles` | {'int': 5264} |
| `chromeUtilityPssKb` | {'int': 5264} |
| `desktopPssKb` | {'int': 5264} |
| `hostPssKb` | {'int': 5264} |
| `kind` | {'str': 5264} |
| `memAvailableKb` | {'int': 5264} |
| `memTotalKb` | {'int': 5264} |
| `otherPssKb` | {'int': 5264} |
| `processes` | {'int': 5264} |
| `pssFallbackProcesses` | {'int': 5264} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5264} |
| `boundedLogPssKb` | {'int': 5264} |
| `boxNodeOtherPssKb` | {'int': 5264} |
| `cookiePersistPssKb` | {'int': 5264} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5264} |
| `execDaemonWindowProcesses` | {'int': 5264} |
| `execDaemonWindowPssKb` | {'int': 5264} |
| `kind` | {'str': 5264} |
| `playwrightServerPssKb` | {'int': 5264} |
| `playwrightWorkerPssKb` | {'int': 5264} |
| `sandHostPssKb` | {'int': 5264} |
| `sessionSyncPssKb` | {'int': 5264} |
| `supervisorPssKb` | {'int': 5264} |
| `uaGovernorPssKb` | {'int': 5264} |
| `unrecognizedNodeProcesses` | {'int': 5264} |
| `unrecognizedNodePssKb` | {'int': 5264} |
| `webBotAuthPssKb` | {'int': 5264} |
| `windowRouterPssKb` | {'int': 5264} |
| `xfcePanelPssKb` | {'int': 5264} |
| `xvfbPssKb` | {'int': 5264} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1178} |
| `kind` | {'str': 1178} |
| `source` | {'str': 1178} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5264 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
