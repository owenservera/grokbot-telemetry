# sandbox_telemetry_parse — 2026-12-17 02:07:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4256212 lines=9260
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4150 |
| `process_role_sample` | 4150 |
| `store_fuse_start` | 950 |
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
| `chromeBrowserPssKb` | {'int': 4150} |
| `chromeGpuPssKb` | {'int': 4150} |
| `chromeOtherPssKb` | {'int': 4150} |
| `chromeProcesses` | {'int': 4150} |
| `chromeProfiles` | {'int': 4150} |
| `chromeRendererMaxPssKb` | {'int': 4150} |
| `chromeRendererPssKb` | {'int': 4150} |
| `chromeRenderers` | {'int': 4150} |
| `chromeTabs` | {'int': 4150} |
| `chromeTabsProbedProfiles` | {'int': 4150} |
| `chromeUtilityPssKb` | {'int': 4150} |
| `desktopPssKb` | {'int': 4150} |
| `hostPssKb` | {'int': 4150} |
| `kind` | {'str': 4150} |
| `memAvailableKb` | {'int': 4150} |
| `memTotalKb` | {'int': 4150} |
| `otherPssKb` | {'int': 4150} |
| `processes` | {'int': 4150} |
| `pssFallbackProcesses` | {'int': 4150} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4150} |
| `boundedLogPssKb` | {'int': 4150} |
| `boxNodeOtherPssKb` | {'int': 4150} |
| `cookiePersistPssKb` | {'int': 4150} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4150} |
| `execDaemonWindowProcesses` | {'int': 4150} |
| `execDaemonWindowPssKb` | {'int': 4150} |
| `kind` | {'str': 4150} |
| `playwrightServerPssKb` | {'int': 4150} |
| `playwrightWorkerPssKb` | {'int': 4150} |
| `sandHostPssKb` | {'int': 4150} |
| `sessionSyncPssKb` | {'int': 4150} |
| `supervisorPssKb` | {'int': 4150} |
| `uaGovernorPssKb` | {'int': 4150} |
| `unrecognizedNodeProcesses` | {'int': 4150} |
| `unrecognizedNodePssKb` | {'int': 4150} |
| `webBotAuthPssKb` | {'int': 4150} |
| `windowRouterPssKb` | {'int': 4150} |
| `xfcePanelPssKb` | {'int': 4150} |
| `xvfbPssKb` | {'int': 4150} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 950} |
| `kind` | {'str': 950} |
| `source` | {'str': 950} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4150 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
