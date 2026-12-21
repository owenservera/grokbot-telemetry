# sandbox_telemetry_parse — 2026-12-21 17:31:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6763886 lines=14670
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6599 |
| `process_role_sample` | 6599 |
| `store_fuse_start` | 1460 |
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
| `chromeBrowserPssKb` | {'int': 6599} |
| `chromeGpuPssKb` | {'int': 6599} |
| `chromeOtherPssKb` | {'int': 6599} |
| `chromeProcesses` | {'int': 6599} |
| `chromeProfiles` | {'int': 6599} |
| `chromeRendererMaxPssKb` | {'int': 6599} |
| `chromeRendererPssKb` | {'int': 6599} |
| `chromeRenderers` | {'int': 6599} |
| `chromeTabs` | {'int': 6599} |
| `chromeTabsProbedProfiles` | {'int': 6599} |
| `chromeUtilityPssKb` | {'int': 6599} |
| `desktopPssKb` | {'int': 6599} |
| `hostPssKb` | {'int': 6599} |
| `kind` | {'str': 6599} |
| `memAvailableKb` | {'int': 6599} |
| `memTotalKb` | {'int': 6599} |
| `otherPssKb` | {'int': 6599} |
| `processes` | {'int': 6599} |
| `pssFallbackProcesses` | {'int': 6599} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6599} |
| `boundedLogPssKb` | {'int': 6599} |
| `boxNodeOtherPssKb` | {'int': 6599} |
| `cookiePersistPssKb` | {'int': 6599} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6599} |
| `execDaemonWindowProcesses` | {'int': 6599} |
| `execDaemonWindowPssKb` | {'int': 6599} |
| `kind` | {'str': 6599} |
| `playwrightServerPssKb` | {'int': 6599} |
| `playwrightWorkerPssKb` | {'int': 6599} |
| `sandHostPssKb` | {'int': 6599} |
| `sessionSyncPssKb` | {'int': 6599} |
| `supervisorPssKb` | {'int': 6599} |
| `uaGovernorPssKb` | {'int': 6599} |
| `unrecognizedNodeProcesses` | {'int': 6599} |
| `unrecognizedNodePssKb` | {'int': 6599} |
| `webBotAuthPssKb` | {'int': 6599} |
| `windowRouterPssKb` | {'int': 6599} |
| `xfcePanelPssKb` | {'int': 6599} |
| `xvfbPssKb` | {'int': 6599} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1460} |
| `kind` | {'str': 1460} |
| `source` | {'str': 1460} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6599 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
