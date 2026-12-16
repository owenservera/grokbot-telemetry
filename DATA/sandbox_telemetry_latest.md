# sandbox_telemetry_parse — 2026-12-16 02:30:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3196886 lines=6999
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3117 |
| `process_role_sample` | 3117 |
| `store_fuse_start` | 755 |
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
| `chromeBrowserPssKb` | {'int': 3117} |
| `chromeGpuPssKb` | {'int': 3117} |
| `chromeOtherPssKb` | {'int': 3117} |
| `chromeProcesses` | {'int': 3117} |
| `chromeProfiles` | {'int': 3117} |
| `chromeRendererMaxPssKb` | {'int': 3117} |
| `chromeRendererPssKb` | {'int': 3117} |
| `chromeRenderers` | {'int': 3117} |
| `chromeTabs` | {'int': 3117} |
| `chromeTabsProbedProfiles` | {'int': 3117} |
| `chromeUtilityPssKb` | {'int': 3117} |
| `desktopPssKb` | {'int': 3117} |
| `hostPssKb` | {'int': 3117} |
| `kind` | {'str': 3117} |
| `memAvailableKb` | {'int': 3117} |
| `memTotalKb` | {'int': 3117} |
| `otherPssKb` | {'int': 3117} |
| `processes` | {'int': 3117} |
| `pssFallbackProcesses` | {'int': 3117} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3117} |
| `boundedLogPssKb` | {'int': 3117} |
| `boxNodeOtherPssKb` | {'int': 3117} |
| `cookiePersistPssKb` | {'int': 3117} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3117} |
| `execDaemonWindowProcesses` | {'int': 3117} |
| `execDaemonWindowPssKb` | {'int': 3117} |
| `kind` | {'str': 3117} |
| `playwrightServerPssKb` | {'int': 3117} |
| `playwrightWorkerPssKb` | {'int': 3117} |
| `sandHostPssKb` | {'int': 3117} |
| `sessionSyncPssKb` | {'int': 3117} |
| `supervisorPssKb` | {'int': 3117} |
| `uaGovernorPssKb` | {'int': 3117} |
| `unrecognizedNodeProcesses` | {'int': 3117} |
| `unrecognizedNodePssKb` | {'int': 3117} |
| `webBotAuthPssKb` | {'int': 3117} |
| `windowRouterPssKb` | {'int': 3117} |
| `xfcePanelPssKb` | {'int': 3117} |
| `xvfbPssKb` | {'int': 3117} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 755} |
| `kind` | {'str': 755} |
| `source` | {'str': 755} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3117 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
