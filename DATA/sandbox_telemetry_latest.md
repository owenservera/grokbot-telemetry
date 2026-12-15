# sandbox_telemetry_parse — 2026-12-15 18:50:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2861985 lines=6277
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2791 |
| `process_role_sample` | 2791 |
| `store_fuse_start` | 685 |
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
| `chromeBrowserPssKb` | {'int': 2791} |
| `chromeGpuPssKb` | {'int': 2791} |
| `chromeOtherPssKb` | {'int': 2791} |
| `chromeProcesses` | {'int': 2791} |
| `chromeProfiles` | {'int': 2791} |
| `chromeRendererMaxPssKb` | {'int': 2791} |
| `chromeRendererPssKb` | {'int': 2791} |
| `chromeRenderers` | {'int': 2791} |
| `chromeTabs` | {'int': 2791} |
| `chromeTabsProbedProfiles` | {'int': 2791} |
| `chromeUtilityPssKb` | {'int': 2791} |
| `desktopPssKb` | {'int': 2791} |
| `hostPssKb` | {'int': 2791} |
| `kind` | {'str': 2791} |
| `memAvailableKb` | {'int': 2791} |
| `memTotalKb` | {'int': 2791} |
| `otherPssKb` | {'int': 2791} |
| `processes` | {'int': 2791} |
| `pssFallbackProcesses` | {'int': 2791} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2791} |
| `boundedLogPssKb` | {'int': 2791} |
| `boxNodeOtherPssKb` | {'int': 2791} |
| `cookiePersistPssKb` | {'int': 2791} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2791} |
| `execDaemonWindowProcesses` | {'int': 2791} |
| `execDaemonWindowPssKb` | {'int': 2791} |
| `kind` | {'str': 2791} |
| `playwrightServerPssKb` | {'int': 2791} |
| `playwrightWorkerPssKb` | {'int': 2791} |
| `sandHostPssKb` | {'int': 2791} |
| `sessionSyncPssKb` | {'int': 2791} |
| `supervisorPssKb` | {'int': 2791} |
| `uaGovernorPssKb` | {'int': 2791} |
| `unrecognizedNodeProcesses` | {'int': 2791} |
| `unrecognizedNodePssKb` | {'int': 2791} |
| `webBotAuthPssKb` | {'int': 2791} |
| `windowRouterPssKb` | {'int': 2791} |
| `xfcePanelPssKb` | {'int': 2791} |
| `xvfbPssKb` | {'int': 2791} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 685} |
| `kind` | {'str': 685} |
| `source` | {'str': 685} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2791 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
