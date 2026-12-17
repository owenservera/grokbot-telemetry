# sandbox_telemetry_parse — 2026-12-17 02:05:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4254190 lines=9256
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4148 |
| `process_role_sample` | 4148 |
| `store_fuse_start` | 950 |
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
| `chromeBrowserPssKb` | {'int': 4148} |
| `chromeGpuPssKb` | {'int': 4148} |
| `chromeOtherPssKb` | {'int': 4148} |
| `chromeProcesses` | {'int': 4148} |
| `chromeProfiles` | {'int': 4148} |
| `chromeRendererMaxPssKb` | {'int': 4148} |
| `chromeRendererPssKb` | {'int': 4148} |
| `chromeRenderers` | {'int': 4148} |
| `chromeTabs` | {'int': 4148} |
| `chromeTabsProbedProfiles` | {'int': 4148} |
| `chromeUtilityPssKb` | {'int': 4148} |
| `desktopPssKb` | {'int': 4148} |
| `hostPssKb` | {'int': 4148} |
| `kind` | {'str': 4148} |
| `memAvailableKb` | {'int': 4148} |
| `memTotalKb` | {'int': 4148} |
| `otherPssKb` | {'int': 4148} |
| `processes` | {'int': 4148} |
| `pssFallbackProcesses` | {'int': 4148} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4148} |
| `boundedLogPssKb` | {'int': 4148} |
| `boxNodeOtherPssKb` | {'int': 4148} |
| `cookiePersistPssKb` | {'int': 4148} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4148} |
| `execDaemonWindowProcesses` | {'int': 4148} |
| `execDaemonWindowPssKb` | {'int': 4148} |
| `kind` | {'str': 4148} |
| `playwrightServerPssKb` | {'int': 4148} |
| `playwrightWorkerPssKb` | {'int': 4148} |
| `sandHostPssKb` | {'int': 4148} |
| `sessionSyncPssKb` | {'int': 4148} |
| `supervisorPssKb` | {'int': 4148} |
| `uaGovernorPssKb` | {'int': 4148} |
| `unrecognizedNodeProcesses` | {'int': 4148} |
| `unrecognizedNodePssKb` | {'int': 4148} |
| `webBotAuthPssKb` | {'int': 4148} |
| `windowRouterPssKb` | {'int': 4148} |
| `xfcePanelPssKb` | {'int': 4148} |
| `xvfbPssKb` | {'int': 4148} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 950} |
| `kind` | {'str': 950} |
| `source` | {'str': 950} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4148 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
