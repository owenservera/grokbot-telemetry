# sandbox_telemetry_parse — 2026-12-15 21:02:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2960331 lines=6486
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2887 |
| `process_role_sample` | 2887 |
| `store_fuse_start` | 702 |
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
| `chromeBrowserPssKb` | {'int': 2887} |
| `chromeGpuPssKb` | {'int': 2887} |
| `chromeOtherPssKb` | {'int': 2887} |
| `chromeProcesses` | {'int': 2887} |
| `chromeProfiles` | {'int': 2887} |
| `chromeRendererMaxPssKb` | {'int': 2887} |
| `chromeRendererPssKb` | {'int': 2887} |
| `chromeRenderers` | {'int': 2887} |
| `chromeTabs` | {'int': 2887} |
| `chromeTabsProbedProfiles` | {'int': 2887} |
| `chromeUtilityPssKb` | {'int': 2887} |
| `desktopPssKb` | {'int': 2887} |
| `hostPssKb` | {'int': 2887} |
| `kind` | {'str': 2887} |
| `memAvailableKb` | {'int': 2887} |
| `memTotalKb` | {'int': 2887} |
| `otherPssKb` | {'int': 2887} |
| `processes` | {'int': 2887} |
| `pssFallbackProcesses` | {'int': 2887} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2887} |
| `boundedLogPssKb` | {'int': 2887} |
| `boxNodeOtherPssKb` | {'int': 2887} |
| `cookiePersistPssKb` | {'int': 2887} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2887} |
| `execDaemonWindowProcesses` | {'int': 2887} |
| `execDaemonWindowPssKb` | {'int': 2887} |
| `kind` | {'str': 2887} |
| `playwrightServerPssKb` | {'int': 2887} |
| `playwrightWorkerPssKb` | {'int': 2887} |
| `sandHostPssKb` | {'int': 2887} |
| `sessionSyncPssKb` | {'int': 2887} |
| `supervisorPssKb` | {'int': 2887} |
| `uaGovernorPssKb` | {'int': 2887} |
| `unrecognizedNodeProcesses` | {'int': 2887} |
| `unrecognizedNodePssKb` | {'int': 2887} |
| `webBotAuthPssKb` | {'int': 2887} |
| `windowRouterPssKb` | {'int': 2887} |
| `xfcePanelPssKb` | {'int': 2887} |
| `xvfbPssKb` | {'int': 2887} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 702} |
| `kind` | {'str': 702} |
| `source` | {'str': 702} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2887 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
