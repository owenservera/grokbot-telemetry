# sandbox_telemetry_parse — 2026-12-22 08:37:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7405154 lines=16061
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7226 |
| `process_role_sample` | 7226 |
| `store_fuse_start` | 1597 |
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
| `chromeBrowserPssKb` | {'int': 7226} |
| `chromeGpuPssKb` | {'int': 7226} |
| `chromeOtherPssKb` | {'int': 7226} |
| `chromeProcesses` | {'int': 7226} |
| `chromeProfiles` | {'int': 7226} |
| `chromeRendererMaxPssKb` | {'int': 7226} |
| `chromeRendererPssKb` | {'int': 7226} |
| `chromeRenderers` | {'int': 7226} |
| `chromeTabs` | {'int': 7226} |
| `chromeTabsProbedProfiles` | {'int': 7226} |
| `chromeUtilityPssKb` | {'int': 7226} |
| `desktopPssKb` | {'int': 7226} |
| `hostPssKb` | {'int': 7226} |
| `kind` | {'str': 7226} |
| `memAvailableKb` | {'int': 7226} |
| `memTotalKb` | {'int': 7226} |
| `otherPssKb` | {'int': 7226} |
| `processes` | {'int': 7226} |
| `pssFallbackProcesses` | {'int': 7226} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7226} |
| `boundedLogPssKb` | {'int': 7226} |
| `boxNodeOtherPssKb` | {'int': 7226} |
| `cookiePersistPssKb` | {'int': 7226} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7226} |
| `execDaemonWindowProcesses` | {'int': 7226} |
| `execDaemonWindowPssKb` | {'int': 7226} |
| `kind` | {'str': 7226} |
| `playwrightServerPssKb` | {'int': 7226} |
| `playwrightWorkerPssKb` | {'int': 7226} |
| `sandHostPssKb` | {'int': 7226} |
| `sessionSyncPssKb` | {'int': 7226} |
| `supervisorPssKb` | {'int': 7226} |
| `uaGovernorPssKb` | {'int': 7226} |
| `unrecognizedNodeProcesses` | {'int': 7226} |
| `unrecognizedNodePssKb` | {'int': 7226} |
| `webBotAuthPssKb` | {'int': 7226} |
| `windowRouterPssKb` | {'int': 7226} |
| `xfcePanelPssKb` | {'int': 7226} |
| `xvfbPssKb` | {'int': 7226} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1597} |
| `kind` | {'str': 1597} |
| `source` | {'str': 1597} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7226 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
