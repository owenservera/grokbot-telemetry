# sandbox_telemetry_parse — 2026-12-22 00:39:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7072071 lines=15333
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6901 |
| `process_role_sample` | 6901 |
| `store_fuse_start` | 1519 |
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
| `chromeBrowserPssKb` | {'int': 6901} |
| `chromeGpuPssKb` | {'int': 6901} |
| `chromeOtherPssKb` | {'int': 6901} |
| `chromeProcesses` | {'int': 6901} |
| `chromeProfiles` | {'int': 6901} |
| `chromeRendererMaxPssKb` | {'int': 6901} |
| `chromeRendererPssKb` | {'int': 6901} |
| `chromeRenderers` | {'int': 6901} |
| `chromeTabs` | {'int': 6901} |
| `chromeTabsProbedProfiles` | {'int': 6901} |
| `chromeUtilityPssKb` | {'int': 6901} |
| `desktopPssKb` | {'int': 6901} |
| `hostPssKb` | {'int': 6901} |
| `kind` | {'str': 6901} |
| `memAvailableKb` | {'int': 6901} |
| `memTotalKb` | {'int': 6901} |
| `otherPssKb` | {'int': 6901} |
| `processes` | {'int': 6901} |
| `pssFallbackProcesses` | {'int': 6901} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6901} |
| `boundedLogPssKb` | {'int': 6901} |
| `boxNodeOtherPssKb` | {'int': 6901} |
| `cookiePersistPssKb` | {'int': 6901} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6901} |
| `execDaemonWindowProcesses` | {'int': 6901} |
| `execDaemonWindowPssKb` | {'int': 6901} |
| `kind` | {'str': 6901} |
| `playwrightServerPssKb` | {'int': 6901} |
| `playwrightWorkerPssKb` | {'int': 6901} |
| `sandHostPssKb` | {'int': 6901} |
| `sessionSyncPssKb` | {'int': 6901} |
| `supervisorPssKb` | {'int': 6901} |
| `uaGovernorPssKb` | {'int': 6901} |
| `unrecognizedNodeProcesses` | {'int': 6901} |
| `unrecognizedNodePssKb` | {'int': 6901} |
| `webBotAuthPssKb` | {'int': 6901} |
| `windowRouterPssKb` | {'int': 6901} |
| `xfcePanelPssKb` | {'int': 6901} |
| `xvfbPssKb` | {'int': 6901} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1519} |
| `kind` | {'str': 1519} |
| `source` | {'str': 1519} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6901 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
