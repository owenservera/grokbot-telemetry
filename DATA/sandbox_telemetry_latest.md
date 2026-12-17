# sandbox_telemetry_parse — 2026-12-17 14:02:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4812187 lines=10450
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4692 |
| `process_role_sample` | 4692 |
| `store_fuse_start` | 1056 |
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
| `chromeBrowserPssKb` | {'int': 4692} |
| `chromeGpuPssKb` | {'int': 4692} |
| `chromeOtherPssKb` | {'int': 4692} |
| `chromeProcesses` | {'int': 4692} |
| `chromeProfiles` | {'int': 4692} |
| `chromeRendererMaxPssKb` | {'int': 4692} |
| `chromeRendererPssKb` | {'int': 4692} |
| `chromeRenderers` | {'int': 4692} |
| `chromeTabs` | {'int': 4692} |
| `chromeTabsProbedProfiles` | {'int': 4692} |
| `chromeUtilityPssKb` | {'int': 4692} |
| `desktopPssKb` | {'int': 4692} |
| `hostPssKb` | {'int': 4692} |
| `kind` | {'str': 4692} |
| `memAvailableKb` | {'int': 4692} |
| `memTotalKb` | {'int': 4692} |
| `otherPssKb` | {'int': 4692} |
| `processes` | {'int': 4692} |
| `pssFallbackProcesses` | {'int': 4692} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4692} |
| `boundedLogPssKb` | {'int': 4692} |
| `boxNodeOtherPssKb` | {'int': 4692} |
| `cookiePersistPssKb` | {'int': 4692} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4692} |
| `execDaemonWindowProcesses` | {'int': 4692} |
| `execDaemonWindowPssKb` | {'int': 4692} |
| `kind` | {'str': 4692} |
| `playwrightServerPssKb` | {'int': 4692} |
| `playwrightWorkerPssKb` | {'int': 4692} |
| `sandHostPssKb` | {'int': 4692} |
| `sessionSyncPssKb` | {'int': 4692} |
| `supervisorPssKb` | {'int': 4692} |
| `uaGovernorPssKb` | {'int': 4692} |
| `unrecognizedNodeProcesses` | {'int': 4692} |
| `unrecognizedNodePssKb` | {'int': 4692} |
| `webBotAuthPssKb` | {'int': 4692} |
| `windowRouterPssKb` | {'int': 4692} |
| `xfcePanelPssKb` | {'int': 4692} |
| `xvfbPssKb` | {'int': 4692} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1056} |
| `kind` | {'str': 1056} |
| `source` | {'str': 1056} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4692 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
