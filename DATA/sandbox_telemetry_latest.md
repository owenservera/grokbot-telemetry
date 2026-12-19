# sandbox_telemetry_parse — 2026-12-19 05:16:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6497000 lines=14097
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6338 |
| `process_role_sample` | 6338 |
| `store_fuse_start` | 1411 |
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
| `chromeBrowserPssKb` | {'int': 6338} |
| `chromeGpuPssKb` | {'int': 6338} |
| `chromeOtherPssKb` | {'int': 6338} |
| `chromeProcesses` | {'int': 6338} |
| `chromeProfiles` | {'int': 6338} |
| `chromeRendererMaxPssKb` | {'int': 6338} |
| `chromeRendererPssKb` | {'int': 6338} |
| `chromeRenderers` | {'int': 6338} |
| `chromeTabs` | {'int': 6338} |
| `chromeTabsProbedProfiles` | {'int': 6338} |
| `chromeUtilityPssKb` | {'int': 6338} |
| `desktopPssKb` | {'int': 6338} |
| `hostPssKb` | {'int': 6338} |
| `kind` | {'str': 6338} |
| `memAvailableKb` | {'int': 6338} |
| `memTotalKb` | {'int': 6338} |
| `otherPssKb` | {'int': 6338} |
| `processes` | {'int': 6338} |
| `pssFallbackProcesses` | {'int': 6338} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6338} |
| `boundedLogPssKb` | {'int': 6338} |
| `boxNodeOtherPssKb` | {'int': 6338} |
| `cookiePersistPssKb` | {'int': 6338} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6338} |
| `execDaemonWindowProcesses` | {'int': 6338} |
| `execDaemonWindowPssKb` | {'int': 6338} |
| `kind` | {'str': 6338} |
| `playwrightServerPssKb` | {'int': 6338} |
| `playwrightWorkerPssKb` | {'int': 6338} |
| `sandHostPssKb` | {'int': 6338} |
| `sessionSyncPssKb` | {'int': 6338} |
| `supervisorPssKb` | {'int': 6338} |
| `uaGovernorPssKb` | {'int': 6338} |
| `unrecognizedNodeProcesses` | {'int': 6338} |
| `unrecognizedNodePssKb` | {'int': 6338} |
| `webBotAuthPssKb` | {'int': 6338} |
| `windowRouterPssKb` | {'int': 6338} |
| `xfcePanelPssKb` | {'int': 6338} |
| `xvfbPssKb` | {'int': 6338} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1411} |
| `kind` | {'str': 1411} |
| `source` | {'str': 1411} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6338 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
