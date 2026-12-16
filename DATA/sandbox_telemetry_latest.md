# sandbox_telemetry_parse — 2026-12-16 10:35:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3544059 lines=7746
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3455 |
| `process_role_sample` | 3455 |
| `store_fuse_start` | 826 |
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
| `chromeBrowserPssKb` | {'int': 3455} |
| `chromeGpuPssKb` | {'int': 3455} |
| `chromeOtherPssKb` | {'int': 3455} |
| `chromeProcesses` | {'int': 3455} |
| `chromeProfiles` | {'int': 3455} |
| `chromeRendererMaxPssKb` | {'int': 3455} |
| `chromeRendererPssKb` | {'int': 3455} |
| `chromeRenderers` | {'int': 3455} |
| `chromeTabs` | {'int': 3455} |
| `chromeTabsProbedProfiles` | {'int': 3455} |
| `chromeUtilityPssKb` | {'int': 3455} |
| `desktopPssKb` | {'int': 3455} |
| `hostPssKb` | {'int': 3455} |
| `kind` | {'str': 3455} |
| `memAvailableKb` | {'int': 3455} |
| `memTotalKb` | {'int': 3455} |
| `otherPssKb` | {'int': 3455} |
| `processes` | {'int': 3455} |
| `pssFallbackProcesses` | {'int': 3455} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3455} |
| `boundedLogPssKb` | {'int': 3455} |
| `boxNodeOtherPssKb` | {'int': 3455} |
| `cookiePersistPssKb` | {'int': 3455} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3455} |
| `execDaemonWindowProcesses` | {'int': 3455} |
| `execDaemonWindowPssKb` | {'int': 3455} |
| `kind` | {'str': 3455} |
| `playwrightServerPssKb` | {'int': 3455} |
| `playwrightWorkerPssKb` | {'int': 3455} |
| `sandHostPssKb` | {'int': 3455} |
| `sessionSyncPssKb` | {'int': 3455} |
| `supervisorPssKb` | {'int': 3455} |
| `uaGovernorPssKb` | {'int': 3455} |
| `unrecognizedNodeProcesses` | {'int': 3455} |
| `unrecognizedNodePssKb` | {'int': 3455} |
| `webBotAuthPssKb` | {'int': 3455} |
| `windowRouterPssKb` | {'int': 3455} |
| `xfcePanelPssKb` | {'int': 3455} |
| `xvfbPssKb` | {'int': 3455} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 826} |
| `kind` | {'str': 826} |
| `source` | {'str': 826} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3455 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
