# sandbox_telemetry_parse — 2026-12-23 07:50:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8369054 lines=18142
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8164 |
| `process_role_sample` | 8164 |
| `store_fuse_start` | 1802 |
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
| `chromeBrowserPssKb` | {'int': 8164} |
| `chromeGpuPssKb` | {'int': 8164} |
| `chromeOtherPssKb` | {'int': 8164} |
| `chromeProcesses` | {'int': 8164} |
| `chromeProfiles` | {'int': 8164} |
| `chromeRendererMaxPssKb` | {'int': 8164} |
| `chromeRendererPssKb` | {'int': 8164} |
| `chromeRenderers` | {'int': 8164} |
| `chromeTabs` | {'int': 8164} |
| `chromeTabsProbedProfiles` | {'int': 8164} |
| `chromeUtilityPssKb` | {'int': 8164} |
| `desktopPssKb` | {'int': 8164} |
| `hostPssKb` | {'int': 8164} |
| `kind` | {'str': 8164} |
| `memAvailableKb` | {'int': 8164} |
| `memTotalKb` | {'int': 8164} |
| `otherPssKb` | {'int': 8164} |
| `processes` | {'int': 8164} |
| `pssFallbackProcesses` | {'int': 8164} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 8164} |
| `boundedLogPssKb` | {'int': 8164} |
| `boxNodeOtherPssKb` | {'int': 8164} |
| `cookiePersistPssKb` | {'int': 8164} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 8164} |
| `execDaemonWindowProcesses` | {'int': 8164} |
| `execDaemonWindowPssKb` | {'int': 8164} |
| `kind` | {'str': 8164} |
| `playwrightServerPssKb` | {'int': 8164} |
| `playwrightWorkerPssKb` | {'int': 8164} |
| `sandHostPssKb` | {'int': 8164} |
| `sessionSyncPssKb` | {'int': 8164} |
| `supervisorPssKb` | {'int': 8164} |
| `uaGovernorPssKb` | {'int': 8164} |
| `unrecognizedNodeProcesses` | {'int': 8164} |
| `unrecognizedNodePssKb` | {'int': 8164} |
| `webBotAuthPssKb` | {'int': 8164} |
| `windowRouterPssKb` | {'int': 8164} |
| `xfcePanelPssKb` | {'int': 8164} |
| `xvfbPssKb` | {'int': 8164} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1802} |
| `kind` | {'str': 1802} |
| `source` | {'str': 1802} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=8164 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
