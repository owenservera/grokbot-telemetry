# sandbox_telemetry_parse — 2026-12-18 16:45:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5966373 lines=12945
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5819 |
| `process_role_sample` | 5819 |
| `store_fuse_start` | 1297 |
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
| `chromeBrowserPssKb` | {'int': 5819} |
| `chromeGpuPssKb` | {'int': 5819} |
| `chromeOtherPssKb` | {'int': 5819} |
| `chromeProcesses` | {'int': 5819} |
| `chromeProfiles` | {'int': 5819} |
| `chromeRendererMaxPssKb` | {'int': 5819} |
| `chromeRendererPssKb` | {'int': 5819} |
| `chromeRenderers` | {'int': 5819} |
| `chromeTabs` | {'int': 5819} |
| `chromeTabsProbedProfiles` | {'int': 5819} |
| `chromeUtilityPssKb` | {'int': 5819} |
| `desktopPssKb` | {'int': 5819} |
| `hostPssKb` | {'int': 5819} |
| `kind` | {'str': 5819} |
| `memAvailableKb` | {'int': 5819} |
| `memTotalKb` | {'int': 5819} |
| `otherPssKb` | {'int': 5819} |
| `processes` | {'int': 5819} |
| `pssFallbackProcesses` | {'int': 5819} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5819} |
| `boundedLogPssKb` | {'int': 5819} |
| `boxNodeOtherPssKb` | {'int': 5819} |
| `cookiePersistPssKb` | {'int': 5819} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5819} |
| `execDaemonWindowProcesses` | {'int': 5819} |
| `execDaemonWindowPssKb` | {'int': 5819} |
| `kind` | {'str': 5819} |
| `playwrightServerPssKb` | {'int': 5819} |
| `playwrightWorkerPssKb` | {'int': 5819} |
| `sandHostPssKb` | {'int': 5819} |
| `sessionSyncPssKb` | {'int': 5819} |
| `supervisorPssKb` | {'int': 5819} |
| `uaGovernorPssKb` | {'int': 5819} |
| `unrecognizedNodeProcesses` | {'int': 5819} |
| `unrecognizedNodePssKb` | {'int': 5819} |
| `webBotAuthPssKb` | {'int': 5819} |
| `windowRouterPssKb` | {'int': 5819} |
| `xfcePanelPssKb` | {'int': 5819} |
| `xvfbPssKb` | {'int': 5819} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1297} |
| `kind` | {'str': 1297} |
| `source` | {'str': 1297} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5819 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
