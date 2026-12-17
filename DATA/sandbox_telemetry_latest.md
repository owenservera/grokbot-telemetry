# sandbox_telemetry_parse — 2026-12-17 18:04:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4991932 lines=10837
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4867 |
| `process_role_sample` | 4867 |
| `store_fuse_start` | 1093 |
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
| `chromeBrowserPssKb` | {'int': 4867} |
| `chromeGpuPssKb` | {'int': 4867} |
| `chromeOtherPssKb` | {'int': 4867} |
| `chromeProcesses` | {'int': 4867} |
| `chromeProfiles` | {'int': 4867} |
| `chromeRendererMaxPssKb` | {'int': 4867} |
| `chromeRendererPssKb` | {'int': 4867} |
| `chromeRenderers` | {'int': 4867} |
| `chromeTabs` | {'int': 4867} |
| `chromeTabsProbedProfiles` | {'int': 4867} |
| `chromeUtilityPssKb` | {'int': 4867} |
| `desktopPssKb` | {'int': 4867} |
| `hostPssKb` | {'int': 4867} |
| `kind` | {'str': 4867} |
| `memAvailableKb` | {'int': 4867} |
| `memTotalKb` | {'int': 4867} |
| `otherPssKb` | {'int': 4867} |
| `processes` | {'int': 4867} |
| `pssFallbackProcesses` | {'int': 4867} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4867} |
| `boundedLogPssKb` | {'int': 4867} |
| `boxNodeOtherPssKb` | {'int': 4867} |
| `cookiePersistPssKb` | {'int': 4867} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4867} |
| `execDaemonWindowProcesses` | {'int': 4867} |
| `execDaemonWindowPssKb` | {'int': 4867} |
| `kind` | {'str': 4867} |
| `playwrightServerPssKb` | {'int': 4867} |
| `playwrightWorkerPssKb` | {'int': 4867} |
| `sandHostPssKb` | {'int': 4867} |
| `sessionSyncPssKb` | {'int': 4867} |
| `supervisorPssKb` | {'int': 4867} |
| `uaGovernorPssKb` | {'int': 4867} |
| `unrecognizedNodeProcesses` | {'int': 4867} |
| `unrecognizedNodePssKb` | {'int': 4867} |
| `webBotAuthPssKb` | {'int': 4867} |
| `windowRouterPssKb` | {'int': 4867} |
| `xfcePanelPssKb` | {'int': 4867} |
| `xvfbPssKb` | {'int': 4867} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1093} |
| `kind` | {'str': 1093} |
| `source` | {'str': 1093} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4867 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
