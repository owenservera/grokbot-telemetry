# sandbox_telemetry_parse — 2026-12-22 09:10:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7428705 lines=16111
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7249 |
| `process_role_sample` | 7249 |
| `store_fuse_start` | 1601 |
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
| `chromeBrowserPssKb` | {'int': 7249} |
| `chromeGpuPssKb` | {'int': 7249} |
| `chromeOtherPssKb` | {'int': 7249} |
| `chromeProcesses` | {'int': 7249} |
| `chromeProfiles` | {'int': 7249} |
| `chromeRendererMaxPssKb` | {'int': 7249} |
| `chromeRendererPssKb` | {'int': 7249} |
| `chromeRenderers` | {'int': 7249} |
| `chromeTabs` | {'int': 7249} |
| `chromeTabsProbedProfiles` | {'int': 7249} |
| `chromeUtilityPssKb` | {'int': 7249} |
| `desktopPssKb` | {'int': 7249} |
| `hostPssKb` | {'int': 7249} |
| `kind` | {'str': 7249} |
| `memAvailableKb` | {'int': 7249} |
| `memTotalKb` | {'int': 7249} |
| `otherPssKb` | {'int': 7249} |
| `processes` | {'int': 7249} |
| `pssFallbackProcesses` | {'int': 7249} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7249} |
| `boundedLogPssKb` | {'int': 7249} |
| `boxNodeOtherPssKb` | {'int': 7249} |
| `cookiePersistPssKb` | {'int': 7249} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7249} |
| `execDaemonWindowProcesses` | {'int': 7249} |
| `execDaemonWindowPssKb` | {'int': 7249} |
| `kind` | {'str': 7249} |
| `playwrightServerPssKb` | {'int': 7249} |
| `playwrightWorkerPssKb` | {'int': 7249} |
| `sandHostPssKb` | {'int': 7249} |
| `sessionSyncPssKb` | {'int': 7249} |
| `supervisorPssKb` | {'int': 7249} |
| `uaGovernorPssKb` | {'int': 7249} |
| `unrecognizedNodeProcesses` | {'int': 7249} |
| `unrecognizedNodePssKb` | {'int': 7249} |
| `webBotAuthPssKb` | {'int': 7249} |
| `windowRouterPssKb` | {'int': 7249} |
| `xfcePanelPssKb` | {'int': 7249} |
| `xvfbPssKb` | {'int': 7249} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1601} |
| `kind` | {'str': 1601} |
| `source` | {'str': 1601} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7249 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
