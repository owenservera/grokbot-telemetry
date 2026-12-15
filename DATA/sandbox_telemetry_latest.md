# sandbox_telemetry_parse — 2026-12-15 23:37:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3077270 lines=6736
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3001 |
| `process_role_sample` | 3001 |
| `store_fuse_start` | 724 |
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
| `chromeBrowserPssKb` | {'int': 3001} |
| `chromeGpuPssKb` | {'int': 3001} |
| `chromeOtherPssKb` | {'int': 3001} |
| `chromeProcesses` | {'int': 3001} |
| `chromeProfiles` | {'int': 3001} |
| `chromeRendererMaxPssKb` | {'int': 3001} |
| `chromeRendererPssKb` | {'int': 3001} |
| `chromeRenderers` | {'int': 3001} |
| `chromeTabs` | {'int': 3001} |
| `chromeTabsProbedProfiles` | {'int': 3001} |
| `chromeUtilityPssKb` | {'int': 3001} |
| `desktopPssKb` | {'int': 3001} |
| `hostPssKb` | {'int': 3001} |
| `kind` | {'str': 3001} |
| `memAvailableKb` | {'int': 3001} |
| `memTotalKb` | {'int': 3001} |
| `otherPssKb` | {'int': 3001} |
| `processes` | {'int': 3001} |
| `pssFallbackProcesses` | {'int': 3001} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3001} |
| `boundedLogPssKb` | {'int': 3001} |
| `boxNodeOtherPssKb` | {'int': 3001} |
| `cookiePersistPssKb` | {'int': 3001} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3001} |
| `execDaemonWindowProcesses` | {'int': 3001} |
| `execDaemonWindowPssKb` | {'int': 3001} |
| `kind` | {'str': 3001} |
| `playwrightServerPssKb` | {'int': 3001} |
| `playwrightWorkerPssKb` | {'int': 3001} |
| `sandHostPssKb` | {'int': 3001} |
| `sessionSyncPssKb` | {'int': 3001} |
| `supervisorPssKb` | {'int': 3001} |
| `uaGovernorPssKb` | {'int': 3001} |
| `unrecognizedNodeProcesses` | {'int': 3001} |
| `unrecognizedNodePssKb` | {'int': 3001} |
| `webBotAuthPssKb` | {'int': 3001} |
| `windowRouterPssKb` | {'int': 3001} |
| `xfcePanelPssKb` | {'int': 3001} |
| `xvfbPssKb` | {'int': 3001} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 724} |
| `kind` | {'str': 724} |
| `source` | {'str': 724} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3001 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
