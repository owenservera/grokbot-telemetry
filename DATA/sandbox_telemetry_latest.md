# sandbox_telemetry_parse — 2026-12-18 11:40:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5769454 lines=12510
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5627 |
| `process_role_sample` | 5627 |
| `store_fuse_start` | 1246 |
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
| `chromeBrowserPssKb` | {'int': 5627} |
| `chromeGpuPssKb` | {'int': 5627} |
| `chromeOtherPssKb` | {'int': 5627} |
| `chromeProcesses` | {'int': 5627} |
| `chromeProfiles` | {'int': 5627} |
| `chromeRendererMaxPssKb` | {'int': 5627} |
| `chromeRendererPssKb` | {'int': 5627} |
| `chromeRenderers` | {'int': 5627} |
| `chromeTabs` | {'int': 5627} |
| `chromeTabsProbedProfiles` | {'int': 5627} |
| `chromeUtilityPssKb` | {'int': 5627} |
| `desktopPssKb` | {'int': 5627} |
| `hostPssKb` | {'int': 5627} |
| `kind` | {'str': 5627} |
| `memAvailableKb` | {'int': 5627} |
| `memTotalKb` | {'int': 5627} |
| `otherPssKb` | {'int': 5627} |
| `processes` | {'int': 5627} |
| `pssFallbackProcesses` | {'int': 5627} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5627} |
| `boundedLogPssKb` | {'int': 5627} |
| `boxNodeOtherPssKb` | {'int': 5627} |
| `cookiePersistPssKb` | {'int': 5627} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5627} |
| `execDaemonWindowProcesses` | {'int': 5627} |
| `execDaemonWindowPssKb` | {'int': 5627} |
| `kind` | {'str': 5627} |
| `playwrightServerPssKb` | {'int': 5627} |
| `playwrightWorkerPssKb` | {'int': 5627} |
| `sandHostPssKb` | {'int': 5627} |
| `sessionSyncPssKb` | {'int': 5627} |
| `supervisorPssKb` | {'int': 5627} |
| `uaGovernorPssKb` | {'int': 5627} |
| `unrecognizedNodeProcesses` | {'int': 5627} |
| `unrecognizedNodePssKb` | {'int': 5627} |
| `webBotAuthPssKb` | {'int': 5627} |
| `windowRouterPssKb` | {'int': 5627} |
| `xfcePanelPssKb` | {'int': 5627} |
| `xvfbPssKb` | {'int': 5627} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1246} |
| `kind` | {'str': 1246} |
| `source` | {'str': 1246} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5627 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
