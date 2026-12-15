# sandbox_telemetry_parse — 2026-12-15 15:37:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2720900 lines=5969
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2654 |
| `process_role_sample` | 2654 |
| `store_fuse_start` | 653 |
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
| `chromeBrowserPssKb` | {'int': 2654} |
| `chromeGpuPssKb` | {'int': 2654} |
| `chromeOtherPssKb` | {'int': 2654} |
| `chromeProcesses` | {'int': 2654} |
| `chromeProfiles` | {'int': 2654} |
| `chromeRendererMaxPssKb` | {'int': 2654} |
| `chromeRendererPssKb` | {'int': 2654} |
| `chromeRenderers` | {'int': 2654} |
| `chromeTabs` | {'int': 2654} |
| `chromeTabsProbedProfiles` | {'int': 2654} |
| `chromeUtilityPssKb` | {'int': 2654} |
| `desktopPssKb` | {'int': 2654} |
| `hostPssKb` | {'int': 2654} |
| `kind` | {'str': 2654} |
| `memAvailableKb` | {'int': 2654} |
| `memTotalKb` | {'int': 2654} |
| `otherPssKb` | {'int': 2654} |
| `processes` | {'int': 2654} |
| `pssFallbackProcesses` | {'int': 2654} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2654} |
| `boundedLogPssKb` | {'int': 2654} |
| `boxNodeOtherPssKb` | {'int': 2654} |
| `cookiePersistPssKb` | {'int': 2654} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2654} |
| `execDaemonWindowProcesses` | {'int': 2654} |
| `execDaemonWindowPssKb` | {'int': 2654} |
| `kind` | {'str': 2654} |
| `playwrightServerPssKb` | {'int': 2654} |
| `playwrightWorkerPssKb` | {'int': 2654} |
| `sandHostPssKb` | {'int': 2654} |
| `sessionSyncPssKb` | {'int': 2654} |
| `supervisorPssKb` | {'int': 2654} |
| `uaGovernorPssKb` | {'int': 2654} |
| `unrecognizedNodeProcesses` | {'int': 2654} |
| `unrecognizedNodePssKb` | {'int': 2654} |
| `webBotAuthPssKb` | {'int': 2654} |
| `windowRouterPssKb` | {'int': 2654} |
| `xfcePanelPssKb` | {'int': 2654} |
| `xvfbPssKb` | {'int': 2654} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 653} |
| `kind` | {'str': 653} |
| `source` | {'str': 653} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2654 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
