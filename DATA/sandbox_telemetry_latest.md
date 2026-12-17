# sandbox_telemetry_parse — 2026-12-17 04:17:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4353841 lines=9471
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4245 |
| `process_role_sample` | 4245 |
| `store_fuse_start` | 971 |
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
| `chromeBrowserPssKb` | {'int': 4245} |
| `chromeGpuPssKb` | {'int': 4245} |
| `chromeOtherPssKb` | {'int': 4245} |
| `chromeProcesses` | {'int': 4245} |
| `chromeProfiles` | {'int': 4245} |
| `chromeRendererMaxPssKb` | {'int': 4245} |
| `chromeRendererPssKb` | {'int': 4245} |
| `chromeRenderers` | {'int': 4245} |
| `chromeTabs` | {'int': 4245} |
| `chromeTabsProbedProfiles` | {'int': 4245} |
| `chromeUtilityPssKb` | {'int': 4245} |
| `desktopPssKb` | {'int': 4245} |
| `hostPssKb` | {'int': 4245} |
| `kind` | {'str': 4245} |
| `memAvailableKb` | {'int': 4245} |
| `memTotalKb` | {'int': 4245} |
| `otherPssKb` | {'int': 4245} |
| `processes` | {'int': 4245} |
| `pssFallbackProcesses` | {'int': 4245} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4245} |
| `boundedLogPssKb` | {'int': 4245} |
| `boxNodeOtherPssKb` | {'int': 4245} |
| `cookiePersistPssKb` | {'int': 4245} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4245} |
| `execDaemonWindowProcesses` | {'int': 4245} |
| `execDaemonWindowPssKb` | {'int': 4245} |
| `kind` | {'str': 4245} |
| `playwrightServerPssKb` | {'int': 4245} |
| `playwrightWorkerPssKb` | {'int': 4245} |
| `sandHostPssKb` | {'int': 4245} |
| `sessionSyncPssKb` | {'int': 4245} |
| `supervisorPssKb` | {'int': 4245} |
| `uaGovernorPssKb` | {'int': 4245} |
| `unrecognizedNodeProcesses` | {'int': 4245} |
| `unrecognizedNodePssKb` | {'int': 4245} |
| `webBotAuthPssKb` | {'int': 4245} |
| `windowRouterPssKb` | {'int': 4245} |
| `xfcePanelPssKb` | {'int': 4245} |
| `xvfbPssKb` | {'int': 4245} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 971} |
| `kind` | {'str': 971} |
| `source` | {'str': 971} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4245 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
