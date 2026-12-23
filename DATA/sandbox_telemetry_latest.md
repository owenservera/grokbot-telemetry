# sandbox_telemetry_parse — 2026-12-23 04:25:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8201685 lines=17794
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8000 |
| `process_role_sample` | 8000 |
| `store_fuse_start` | 1782 |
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
| `chromeBrowserPssKb` | {'int': 8000} |
| `chromeGpuPssKb` | {'int': 8000} |
| `chromeOtherPssKb` | {'int': 8000} |
| `chromeProcesses` | {'int': 8000} |
| `chromeProfiles` | {'int': 8000} |
| `chromeRendererMaxPssKb` | {'int': 8000} |
| `chromeRendererPssKb` | {'int': 8000} |
| `chromeRenderers` | {'int': 8000} |
| `chromeTabs` | {'int': 8000} |
| `chromeTabsProbedProfiles` | {'int': 8000} |
| `chromeUtilityPssKb` | {'int': 8000} |
| `desktopPssKb` | {'int': 8000} |
| `hostPssKb` | {'int': 8000} |
| `kind` | {'str': 8000} |
| `memAvailableKb` | {'int': 8000} |
| `memTotalKb` | {'int': 8000} |
| `otherPssKb` | {'int': 8000} |
| `processes` | {'int': 8000} |
| `pssFallbackProcesses` | {'int': 8000} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 8000} |
| `boundedLogPssKb` | {'int': 8000} |
| `boxNodeOtherPssKb` | {'int': 8000} |
| `cookiePersistPssKb` | {'int': 8000} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 8000} |
| `execDaemonWindowProcesses` | {'int': 8000} |
| `execDaemonWindowPssKb` | {'int': 8000} |
| `kind` | {'str': 8000} |
| `playwrightServerPssKb` | {'int': 8000} |
| `playwrightWorkerPssKb` | {'int': 8000} |
| `sandHostPssKb` | {'int': 8000} |
| `sessionSyncPssKb` | {'int': 8000} |
| `supervisorPssKb` | {'int': 8000} |
| `uaGovernorPssKb` | {'int': 8000} |
| `unrecognizedNodeProcesses` | {'int': 8000} |
| `unrecognizedNodePssKb` | {'int': 8000} |
| `webBotAuthPssKb` | {'int': 8000} |
| `windowRouterPssKb` | {'int': 8000} |
| `xfcePanelPssKb` | {'int': 8000} |
| `xvfbPssKb` | {'int': 8000} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1782} |
| `kind` | {'str': 1782} |
| `source` | {'str': 1782} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=8000 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
