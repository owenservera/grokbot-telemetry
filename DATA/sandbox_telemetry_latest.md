# sandbox_telemetry_parse — 2026-12-16 03:14:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3227821 lines=7067
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3147 |
| `process_role_sample` | 3147 |
| `store_fuse_start` | 763 |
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
| `chromeBrowserPssKb` | {'int': 3147} |
| `chromeGpuPssKb` | {'int': 3147} |
| `chromeOtherPssKb` | {'int': 3147} |
| `chromeProcesses` | {'int': 3147} |
| `chromeProfiles` | {'int': 3147} |
| `chromeRendererMaxPssKb` | {'int': 3147} |
| `chromeRendererPssKb` | {'int': 3147} |
| `chromeRenderers` | {'int': 3147} |
| `chromeTabs` | {'int': 3147} |
| `chromeTabsProbedProfiles` | {'int': 3147} |
| `chromeUtilityPssKb` | {'int': 3147} |
| `desktopPssKb` | {'int': 3147} |
| `hostPssKb` | {'int': 3147} |
| `kind` | {'str': 3147} |
| `memAvailableKb` | {'int': 3147} |
| `memTotalKb` | {'int': 3147} |
| `otherPssKb` | {'int': 3147} |
| `processes` | {'int': 3147} |
| `pssFallbackProcesses` | {'int': 3147} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3147} |
| `boundedLogPssKb` | {'int': 3147} |
| `boxNodeOtherPssKb` | {'int': 3147} |
| `cookiePersistPssKb` | {'int': 3147} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3147} |
| `execDaemonWindowProcesses` | {'int': 3147} |
| `execDaemonWindowPssKb` | {'int': 3147} |
| `kind` | {'str': 3147} |
| `playwrightServerPssKb` | {'int': 3147} |
| `playwrightWorkerPssKb` | {'int': 3147} |
| `sandHostPssKb` | {'int': 3147} |
| `sessionSyncPssKb` | {'int': 3147} |
| `supervisorPssKb` | {'int': 3147} |
| `uaGovernorPssKb` | {'int': 3147} |
| `unrecognizedNodeProcesses` | {'int': 3147} |
| `unrecognizedNodePssKb` | {'int': 3147} |
| `webBotAuthPssKb` | {'int': 3147} |
| `windowRouterPssKb` | {'int': 3147} |
| `xfcePanelPssKb` | {'int': 3147} |
| `xvfbPssKb` | {'int': 3147} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 763} |
| `kind` | {'str': 763} |
| `source` | {'str': 763} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3147 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
