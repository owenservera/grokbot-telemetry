# sandbox_telemetry_parse — 2026-12-18 16:05:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5938698 lines=12884
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5792 |
| `process_role_sample` | 5792 |
| `store_fuse_start` | 1290 |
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
| `chromeBrowserPssKb` | {'int': 5792} |
| `chromeGpuPssKb` | {'int': 5792} |
| `chromeOtherPssKb` | {'int': 5792} |
| `chromeProcesses` | {'int': 5792} |
| `chromeProfiles` | {'int': 5792} |
| `chromeRendererMaxPssKb` | {'int': 5792} |
| `chromeRendererPssKb` | {'int': 5792} |
| `chromeRenderers` | {'int': 5792} |
| `chromeTabs` | {'int': 5792} |
| `chromeTabsProbedProfiles` | {'int': 5792} |
| `chromeUtilityPssKb` | {'int': 5792} |
| `desktopPssKb` | {'int': 5792} |
| `hostPssKb` | {'int': 5792} |
| `kind` | {'str': 5792} |
| `memAvailableKb` | {'int': 5792} |
| `memTotalKb` | {'int': 5792} |
| `otherPssKb` | {'int': 5792} |
| `processes` | {'int': 5792} |
| `pssFallbackProcesses` | {'int': 5792} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5792} |
| `boundedLogPssKb` | {'int': 5792} |
| `boxNodeOtherPssKb` | {'int': 5792} |
| `cookiePersistPssKb` | {'int': 5792} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5792} |
| `execDaemonWindowProcesses` | {'int': 5792} |
| `execDaemonWindowPssKb` | {'int': 5792} |
| `kind` | {'str': 5792} |
| `playwrightServerPssKb` | {'int': 5792} |
| `playwrightWorkerPssKb` | {'int': 5792} |
| `sandHostPssKb` | {'int': 5792} |
| `sessionSyncPssKb` | {'int': 5792} |
| `supervisorPssKb` | {'int': 5792} |
| `uaGovernorPssKb` | {'int': 5792} |
| `unrecognizedNodeProcesses` | {'int': 5792} |
| `unrecognizedNodePssKb` | {'int': 5792} |
| `webBotAuthPssKb` | {'int': 5792} |
| `windowRouterPssKb` | {'int': 5792} |
| `xfcePanelPssKb` | {'int': 5792} |
| `xvfbPssKb` | {'int': 5792} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1290} |
| `kind` | {'str': 1290} |
| `source` | {'str': 1290} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5792 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
