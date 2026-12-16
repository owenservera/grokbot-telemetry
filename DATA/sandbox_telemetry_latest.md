# sandbox_telemetry_parse — 2026-12-16 06:45:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3375948 lines=7388
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3291 |
| `process_role_sample` | 3291 |
| `store_fuse_start` | 796 |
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
| `chromeBrowserPssKb` | {'int': 3291} |
| `chromeGpuPssKb` | {'int': 3291} |
| `chromeOtherPssKb` | {'int': 3291} |
| `chromeProcesses` | {'int': 3291} |
| `chromeProfiles` | {'int': 3291} |
| `chromeRendererMaxPssKb` | {'int': 3291} |
| `chromeRendererPssKb` | {'int': 3291} |
| `chromeRenderers` | {'int': 3291} |
| `chromeTabs` | {'int': 3291} |
| `chromeTabsProbedProfiles` | {'int': 3291} |
| `chromeUtilityPssKb` | {'int': 3291} |
| `desktopPssKb` | {'int': 3291} |
| `hostPssKb` | {'int': 3291} |
| `kind` | {'str': 3291} |
| `memAvailableKb` | {'int': 3291} |
| `memTotalKb` | {'int': 3291} |
| `otherPssKb` | {'int': 3291} |
| `processes` | {'int': 3291} |
| `pssFallbackProcesses` | {'int': 3291} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3291} |
| `boundedLogPssKb` | {'int': 3291} |
| `boxNodeOtherPssKb` | {'int': 3291} |
| `cookiePersistPssKb` | {'int': 3291} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3291} |
| `execDaemonWindowProcesses` | {'int': 3291} |
| `execDaemonWindowPssKb` | {'int': 3291} |
| `kind` | {'str': 3291} |
| `playwrightServerPssKb` | {'int': 3291} |
| `playwrightWorkerPssKb` | {'int': 3291} |
| `sandHostPssKb` | {'int': 3291} |
| `sessionSyncPssKb` | {'int': 3291} |
| `supervisorPssKb` | {'int': 3291} |
| `uaGovernorPssKb` | {'int': 3291} |
| `unrecognizedNodeProcesses` | {'int': 3291} |
| `unrecognizedNodePssKb` | {'int': 3291} |
| `webBotAuthPssKb` | {'int': 3291} |
| `windowRouterPssKb` | {'int': 3291} |
| `xfcePanelPssKb` | {'int': 3291} |
| `xvfbPssKb` | {'int': 3291} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 796} |
| `kind` | {'str': 796} |
| `source` | {'str': 796} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3291 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
