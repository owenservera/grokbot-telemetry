# sandbox_telemetry_parse — 2026-12-22 08:40:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7407252 lines=16066
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7228 |
| `process_role_sample` | 7228 |
| `store_fuse_start` | 1598 |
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
| `chromeBrowserPssKb` | {'int': 7228} |
| `chromeGpuPssKb` | {'int': 7228} |
| `chromeOtherPssKb` | {'int': 7228} |
| `chromeProcesses` | {'int': 7228} |
| `chromeProfiles` | {'int': 7228} |
| `chromeRendererMaxPssKb` | {'int': 7228} |
| `chromeRendererPssKb` | {'int': 7228} |
| `chromeRenderers` | {'int': 7228} |
| `chromeTabs` | {'int': 7228} |
| `chromeTabsProbedProfiles` | {'int': 7228} |
| `chromeUtilityPssKb` | {'int': 7228} |
| `desktopPssKb` | {'int': 7228} |
| `hostPssKb` | {'int': 7228} |
| `kind` | {'str': 7228} |
| `memAvailableKb` | {'int': 7228} |
| `memTotalKb` | {'int': 7228} |
| `otherPssKb` | {'int': 7228} |
| `processes` | {'int': 7228} |
| `pssFallbackProcesses` | {'int': 7228} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7228} |
| `boundedLogPssKb` | {'int': 7228} |
| `boxNodeOtherPssKb` | {'int': 7228} |
| `cookiePersistPssKb` | {'int': 7228} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7228} |
| `execDaemonWindowProcesses` | {'int': 7228} |
| `execDaemonWindowPssKb` | {'int': 7228} |
| `kind` | {'str': 7228} |
| `playwrightServerPssKb` | {'int': 7228} |
| `playwrightWorkerPssKb` | {'int': 7228} |
| `sandHostPssKb` | {'int': 7228} |
| `sessionSyncPssKb` | {'int': 7228} |
| `supervisorPssKb` | {'int': 7228} |
| `uaGovernorPssKb` | {'int': 7228} |
| `unrecognizedNodeProcesses` | {'int': 7228} |
| `unrecognizedNodePssKb` | {'int': 7228} |
| `webBotAuthPssKb` | {'int': 7228} |
| `windowRouterPssKb` | {'int': 7228} |
| `xfcePanelPssKb` | {'int': 7228} |
| `xvfbPssKb` | {'int': 7228} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1598} |
| `kind` | {'str': 1598} |
| `source` | {'str': 1598} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7228 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
