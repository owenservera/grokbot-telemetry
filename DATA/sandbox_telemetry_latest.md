# sandbox_telemetry_parse — 2026-12-15 12:31:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2587396 lines=5680
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2524 |
| `process_role_sample` | 2524 |
| `store_fuse_start` | 624 |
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
| `chromeBrowserPssKb` | {'int': 2524} |
| `chromeGpuPssKb` | {'int': 2524} |
| `chromeOtherPssKb` | {'int': 2524} |
| `chromeProcesses` | {'int': 2524} |
| `chromeProfiles` | {'int': 2524} |
| `chromeRendererMaxPssKb` | {'int': 2524} |
| `chromeRendererPssKb` | {'int': 2524} |
| `chromeRenderers` | {'int': 2524} |
| `chromeTabs` | {'int': 2524} |
| `chromeTabsProbedProfiles` | {'int': 2524} |
| `chromeUtilityPssKb` | {'int': 2524} |
| `desktopPssKb` | {'int': 2524} |
| `hostPssKb` | {'int': 2524} |
| `kind` | {'str': 2524} |
| `memAvailableKb` | {'int': 2524} |
| `memTotalKb` | {'int': 2524} |
| `otherPssKb` | {'int': 2524} |
| `processes` | {'int': 2524} |
| `pssFallbackProcesses` | {'int': 2524} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2524} |
| `boundedLogPssKb` | {'int': 2524} |
| `boxNodeOtherPssKb` | {'int': 2524} |
| `cookiePersistPssKb` | {'int': 2524} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2524} |
| `execDaemonWindowProcesses` | {'int': 2524} |
| `execDaemonWindowPssKb` | {'int': 2524} |
| `kind` | {'str': 2524} |
| `playwrightServerPssKb` | {'int': 2524} |
| `playwrightWorkerPssKb` | {'int': 2524} |
| `sandHostPssKb` | {'int': 2524} |
| `sessionSyncPssKb` | {'int': 2524} |
| `supervisorPssKb` | {'int': 2524} |
| `uaGovernorPssKb` | {'int': 2524} |
| `unrecognizedNodeProcesses` | {'int': 2524} |
| `unrecognizedNodePssKb` | {'int': 2524} |
| `webBotAuthPssKb` | {'int': 2524} |
| `windowRouterPssKb` | {'int': 2524} |
| `xfcePanelPssKb` | {'int': 2524} |
| `xvfbPssKb` | {'int': 2524} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 624} |
| `kind` | {'str': 624} |
| `source` | {'str': 624} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2524 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
