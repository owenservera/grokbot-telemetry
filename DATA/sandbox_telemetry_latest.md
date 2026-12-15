# sandbox_telemetry_parse — 2026-12-16 00:27:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3116365 lines=6821
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3039 |
| `process_role_sample` | 3039 |
| `store_fuse_start` | 733 |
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
| `chromeBrowserPssKb` | {'int': 3039} |
| `chromeGpuPssKb` | {'int': 3039} |
| `chromeOtherPssKb` | {'int': 3039} |
| `chromeProcesses` | {'int': 3039} |
| `chromeProfiles` | {'int': 3039} |
| `chromeRendererMaxPssKb` | {'int': 3039} |
| `chromeRendererPssKb` | {'int': 3039} |
| `chromeRenderers` | {'int': 3039} |
| `chromeTabs` | {'int': 3039} |
| `chromeTabsProbedProfiles` | {'int': 3039} |
| `chromeUtilityPssKb` | {'int': 3039} |
| `desktopPssKb` | {'int': 3039} |
| `hostPssKb` | {'int': 3039} |
| `kind` | {'str': 3039} |
| `memAvailableKb` | {'int': 3039} |
| `memTotalKb` | {'int': 3039} |
| `otherPssKb` | {'int': 3039} |
| `processes` | {'int': 3039} |
| `pssFallbackProcesses` | {'int': 3039} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3039} |
| `boundedLogPssKb` | {'int': 3039} |
| `boxNodeOtherPssKb` | {'int': 3039} |
| `cookiePersistPssKb` | {'int': 3039} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3039} |
| `execDaemonWindowProcesses` | {'int': 3039} |
| `execDaemonWindowPssKb` | {'int': 3039} |
| `kind` | {'str': 3039} |
| `playwrightServerPssKb` | {'int': 3039} |
| `playwrightWorkerPssKb` | {'int': 3039} |
| `sandHostPssKb` | {'int': 3039} |
| `sessionSyncPssKb` | {'int': 3039} |
| `supervisorPssKb` | {'int': 3039} |
| `uaGovernorPssKb` | {'int': 3039} |
| `unrecognizedNodeProcesses` | {'int': 3039} |
| `unrecognizedNodePssKb` | {'int': 3039} |
| `webBotAuthPssKb` | {'int': 3039} |
| `windowRouterPssKb` | {'int': 3039} |
| `xfcePanelPssKb` | {'int': 3039} |
| `xvfbPssKb` | {'int': 3039} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 733} |
| `kind` | {'str': 733} |
| `source` | {'str': 733} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3039 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
