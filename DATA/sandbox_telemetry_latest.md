# sandbox_telemetry_parse — 2026-12-16 07:07:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3388379 lines=7416
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3303 |
| `process_role_sample` | 3303 |
| `store_fuse_start` | 800 |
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
| `chromeBrowserPssKb` | {'int': 3303} |
| `chromeGpuPssKb` | {'int': 3303} |
| `chromeOtherPssKb` | {'int': 3303} |
| `chromeProcesses` | {'int': 3303} |
| `chromeProfiles` | {'int': 3303} |
| `chromeRendererMaxPssKb` | {'int': 3303} |
| `chromeRendererPssKb` | {'int': 3303} |
| `chromeRenderers` | {'int': 3303} |
| `chromeTabs` | {'int': 3303} |
| `chromeTabsProbedProfiles` | {'int': 3303} |
| `chromeUtilityPssKb` | {'int': 3303} |
| `desktopPssKb` | {'int': 3303} |
| `hostPssKb` | {'int': 3303} |
| `kind` | {'str': 3303} |
| `memAvailableKb` | {'int': 3303} |
| `memTotalKb` | {'int': 3303} |
| `otherPssKb` | {'int': 3303} |
| `processes` | {'int': 3303} |
| `pssFallbackProcesses` | {'int': 3303} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3303} |
| `boundedLogPssKb` | {'int': 3303} |
| `boxNodeOtherPssKb` | {'int': 3303} |
| `cookiePersistPssKb` | {'int': 3303} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3303} |
| `execDaemonWindowProcesses` | {'int': 3303} |
| `execDaemonWindowPssKb` | {'int': 3303} |
| `kind` | {'str': 3303} |
| `playwrightServerPssKb` | {'int': 3303} |
| `playwrightWorkerPssKb` | {'int': 3303} |
| `sandHostPssKb` | {'int': 3303} |
| `sessionSyncPssKb` | {'int': 3303} |
| `supervisorPssKb` | {'int': 3303} |
| `uaGovernorPssKb` | {'int': 3303} |
| `unrecognizedNodeProcesses` | {'int': 3303} |
| `unrecognizedNodePssKb` | {'int': 3303} |
| `webBotAuthPssKb` | {'int': 3303} |
| `windowRouterPssKb` | {'int': 3303} |
| `xfcePanelPssKb` | {'int': 3303} |
| `xvfbPssKb` | {'int': 3303} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 800} |
| `kind` | {'str': 800} |
| `source` | {'str': 800} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3303 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
