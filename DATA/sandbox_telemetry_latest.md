# sandbox_telemetry_parse — 2026-12-21 23:21:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7016940 lines=15214
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6847 |
| `process_role_sample` | 6847 |
| `store_fuse_start` | 1508 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 6847} |
| `chromeGpuPssKb` | {'int': 6847} |
| `chromeOtherPssKb` | {'int': 6847} |
| `chromeProcesses` | {'int': 6847} |
| `chromeProfiles` | {'int': 6847} |
| `chromeRendererMaxPssKb` | {'int': 6847} |
| `chromeRendererPssKb` | {'int': 6847} |
| `chromeRenderers` | {'int': 6847} |
| `chromeTabs` | {'int': 6847} |
| `chromeTabsProbedProfiles` | {'int': 6847} |
| `chromeUtilityPssKb` | {'int': 6847} |
| `desktopPssKb` | {'int': 6847} |
| `hostPssKb` | {'int': 6847} |
| `kind` | {'str': 6847} |
| `memAvailableKb` | {'int': 6847} |
| `memTotalKb` | {'int': 6847} |
| `otherPssKb` | {'int': 6847} |
| `processes` | {'int': 6847} |
| `pssFallbackProcesses` | {'int': 6847} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6847} |
| `boundedLogPssKb` | {'int': 6847} |
| `boxNodeOtherPssKb` | {'int': 6847} |
| `cookiePersistPssKb` | {'int': 6847} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6847} |
| `execDaemonWindowProcesses` | {'int': 6847} |
| `execDaemonWindowPssKb` | {'int': 6847} |
| `kind` | {'str': 6847} |
| `playwrightServerPssKb` | {'int': 6847} |
| `playwrightWorkerPssKb` | {'int': 6847} |
| `sandHostPssKb` | {'int': 6847} |
| `sessionSyncPssKb` | {'int': 6847} |
| `supervisorPssKb` | {'int': 6847} |
| `uaGovernorPssKb` | {'int': 6847} |
| `unrecognizedNodeProcesses` | {'int': 6847} |
| `unrecognizedNodePssKb` | {'int': 6847} |
| `webBotAuthPssKb` | {'int': 6847} |
| `windowRouterPssKb` | {'int': 6847} |
| `xfcePanelPssKb` | {'int': 6847} |
| `xvfbPssKb` | {'int': 6847} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1508} |
| `kind` | {'str': 1508} |
| `source` | {'str': 1508} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6847 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
