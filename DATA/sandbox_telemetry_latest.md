# sandbox_telemetry_parse — 2026-12-16 03:33:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3244159 lines=7101
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3163 |
| `process_role_sample` | 3163 |
| `store_fuse_start` | 765 |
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
| `chromeBrowserPssKb` | {'int': 3163} |
| `chromeGpuPssKb` | {'int': 3163} |
| `chromeOtherPssKb` | {'int': 3163} |
| `chromeProcesses` | {'int': 3163} |
| `chromeProfiles` | {'int': 3163} |
| `chromeRendererMaxPssKb` | {'int': 3163} |
| `chromeRendererPssKb` | {'int': 3163} |
| `chromeRenderers` | {'int': 3163} |
| `chromeTabs` | {'int': 3163} |
| `chromeTabsProbedProfiles` | {'int': 3163} |
| `chromeUtilityPssKb` | {'int': 3163} |
| `desktopPssKb` | {'int': 3163} |
| `hostPssKb` | {'int': 3163} |
| `kind` | {'str': 3163} |
| `memAvailableKb` | {'int': 3163} |
| `memTotalKb` | {'int': 3163} |
| `otherPssKb` | {'int': 3163} |
| `processes` | {'int': 3163} |
| `pssFallbackProcesses` | {'int': 3163} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3163} |
| `boundedLogPssKb` | {'int': 3163} |
| `boxNodeOtherPssKb` | {'int': 3163} |
| `cookiePersistPssKb` | {'int': 3163} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3163} |
| `execDaemonWindowProcesses` | {'int': 3163} |
| `execDaemonWindowPssKb` | {'int': 3163} |
| `kind` | {'str': 3163} |
| `playwrightServerPssKb` | {'int': 3163} |
| `playwrightWorkerPssKb` | {'int': 3163} |
| `sandHostPssKb` | {'int': 3163} |
| `sessionSyncPssKb` | {'int': 3163} |
| `supervisorPssKb` | {'int': 3163} |
| `uaGovernorPssKb` | {'int': 3163} |
| `unrecognizedNodeProcesses` | {'int': 3163} |
| `unrecognizedNodePssKb` | {'int': 3163} |
| `webBotAuthPssKb` | {'int': 3163} |
| `windowRouterPssKb` | {'int': 3163} |
| `xfcePanelPssKb` | {'int': 3163} |
| `xvfbPssKb` | {'int': 3163} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 765} |
| `kind` | {'str': 765} |
| `source` | {'str': 765} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3163 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
