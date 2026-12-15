# sandbox_telemetry_parse — 2026-12-15 01:34:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2124536 lines=4670
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2074 |
| `process_role_sample` | 2074 |
| `store_fuse_start` | 514 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 2074} |
| `chromeGpuPssKb` | {'int': 2074} |
| `chromeOtherPssKb` | {'int': 2074} |
| `chromeProcesses` | {'int': 2074} |
| `chromeProfiles` | {'int': 2074} |
| `chromeRendererMaxPssKb` | {'int': 2074} |
| `chromeRendererPssKb` | {'int': 2074} |
| `chromeRenderers` | {'int': 2074} |
| `chromeTabs` | {'int': 2074} |
| `chromeTabsProbedProfiles` | {'int': 2074} |
| `chromeUtilityPssKb` | {'int': 2074} |
| `desktopPssKb` | {'int': 2074} |
| `hostPssKb` | {'int': 2074} |
| `kind` | {'str': 2074} |
| `memAvailableKb` | {'int': 2074} |
| `memTotalKb` | {'int': 2074} |
| `otherPssKb` | {'int': 2074} |
| `processes` | {'int': 2074} |
| `pssFallbackProcesses` | {'int': 2074} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2074} |
| `boundedLogPssKb` | {'int': 2074} |
| `boxNodeOtherPssKb` | {'int': 2074} |
| `cookiePersistPssKb` | {'int': 2074} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2074} |
| `execDaemonWindowProcesses` | {'int': 2074} |
| `execDaemonWindowPssKb` | {'int': 2074} |
| `kind` | {'str': 2074} |
| `playwrightServerPssKb` | {'int': 2074} |
| `playwrightWorkerPssKb` | {'int': 2074} |
| `sandHostPssKb` | {'int': 2074} |
| `sessionSyncPssKb` | {'int': 2074} |
| `supervisorPssKb` | {'int': 2074} |
| `uaGovernorPssKb` | {'int': 2074} |
| `unrecognizedNodeProcesses` | {'int': 2074} |
| `unrecognizedNodePssKb` | {'int': 2074} |
| `webBotAuthPssKb` | {'int': 2074} |
| `windowRouterPssKb` | {'int': 2074} |
| `xfcePanelPssKb` | {'int': 2074} |
| `xvfbPssKb` | {'int': 2074} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 514} |
| `kind` | {'str': 514} |
| `source` | {'str': 514} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2074 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
