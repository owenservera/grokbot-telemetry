# sandbox_telemetry_parse — 2026-12-16 00:22:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3111305 lines=6811
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3034 |
| `process_role_sample` | 3034 |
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
| `chromeBrowserPssKb` | {'int': 3034} |
| `chromeGpuPssKb` | {'int': 3034} |
| `chromeOtherPssKb` | {'int': 3034} |
| `chromeProcesses` | {'int': 3034} |
| `chromeProfiles` | {'int': 3034} |
| `chromeRendererMaxPssKb` | {'int': 3034} |
| `chromeRendererPssKb` | {'int': 3034} |
| `chromeRenderers` | {'int': 3034} |
| `chromeTabs` | {'int': 3034} |
| `chromeTabsProbedProfiles` | {'int': 3034} |
| `chromeUtilityPssKb` | {'int': 3034} |
| `desktopPssKb` | {'int': 3034} |
| `hostPssKb` | {'int': 3034} |
| `kind` | {'str': 3034} |
| `memAvailableKb` | {'int': 3034} |
| `memTotalKb` | {'int': 3034} |
| `otherPssKb` | {'int': 3034} |
| `processes` | {'int': 3034} |
| `pssFallbackProcesses` | {'int': 3034} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3034} |
| `boundedLogPssKb` | {'int': 3034} |
| `boxNodeOtherPssKb` | {'int': 3034} |
| `cookiePersistPssKb` | {'int': 3034} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3034} |
| `execDaemonWindowProcesses` | {'int': 3034} |
| `execDaemonWindowPssKb` | {'int': 3034} |
| `kind` | {'str': 3034} |
| `playwrightServerPssKb` | {'int': 3034} |
| `playwrightWorkerPssKb` | {'int': 3034} |
| `sandHostPssKb` | {'int': 3034} |
| `sessionSyncPssKb` | {'int': 3034} |
| `supervisorPssKb` | {'int': 3034} |
| `uaGovernorPssKb` | {'int': 3034} |
| `unrecognizedNodeProcesses` | {'int': 3034} |
| `unrecognizedNodePssKb` | {'int': 3034} |
| `webBotAuthPssKb` | {'int': 3034} |
| `windowRouterPssKb` | {'int': 3034} |
| `xfcePanelPssKb` | {'int': 3034} |
| `xvfbPssKb` | {'int': 3034} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 733} |
| `kind` | {'str': 733} |
| `source` | {'str': 733} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3034 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
