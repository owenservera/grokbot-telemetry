# sandbox_telemetry_parse — 2026-12-16 11:22:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3572818 lines=7808
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3483 |
| `process_role_sample` | 3483 |
| `store_fuse_start` | 832 |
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
| `chromeBrowserPssKb` | {'int': 3483} |
| `chromeGpuPssKb` | {'int': 3483} |
| `chromeOtherPssKb` | {'int': 3483} |
| `chromeProcesses` | {'int': 3483} |
| `chromeProfiles` | {'int': 3483} |
| `chromeRendererMaxPssKb` | {'int': 3483} |
| `chromeRendererPssKb` | {'int': 3483} |
| `chromeRenderers` | {'int': 3483} |
| `chromeTabs` | {'int': 3483} |
| `chromeTabsProbedProfiles` | {'int': 3483} |
| `chromeUtilityPssKb` | {'int': 3483} |
| `desktopPssKb` | {'int': 3483} |
| `hostPssKb` | {'int': 3483} |
| `kind` | {'str': 3483} |
| `memAvailableKb` | {'int': 3483} |
| `memTotalKb` | {'int': 3483} |
| `otherPssKb` | {'int': 3483} |
| `processes` | {'int': 3483} |
| `pssFallbackProcesses` | {'int': 3483} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3483} |
| `boundedLogPssKb` | {'int': 3483} |
| `boxNodeOtherPssKb` | {'int': 3483} |
| `cookiePersistPssKb` | {'int': 3483} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3483} |
| `execDaemonWindowProcesses` | {'int': 3483} |
| `execDaemonWindowPssKb` | {'int': 3483} |
| `kind` | {'str': 3483} |
| `playwrightServerPssKb` | {'int': 3483} |
| `playwrightWorkerPssKb` | {'int': 3483} |
| `sandHostPssKb` | {'int': 3483} |
| `sessionSyncPssKb` | {'int': 3483} |
| `supervisorPssKb` | {'int': 3483} |
| `uaGovernorPssKb` | {'int': 3483} |
| `unrecognizedNodeProcesses` | {'int': 3483} |
| `unrecognizedNodePssKb` | {'int': 3483} |
| `webBotAuthPssKb` | {'int': 3483} |
| `windowRouterPssKb` | {'int': 3483} |
| `xfcePanelPssKb` | {'int': 3483} |
| `xvfbPssKb` | {'int': 3483} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 832} |
| `kind` | {'str': 832} |
| `source` | {'str': 832} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3483 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
