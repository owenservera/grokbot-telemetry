# sandbox_telemetry_parse — 2026-12-17 13:25:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4786469 lines=10394
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4667 |
| `process_role_sample` | 4667 |
| `store_fuse_start` | 1050 |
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
| `chromeBrowserPssKb` | {'int': 4667} |
| `chromeGpuPssKb` | {'int': 4667} |
| `chromeOtherPssKb` | {'int': 4667} |
| `chromeProcesses` | {'int': 4667} |
| `chromeProfiles` | {'int': 4667} |
| `chromeRendererMaxPssKb` | {'int': 4667} |
| `chromeRendererPssKb` | {'int': 4667} |
| `chromeRenderers` | {'int': 4667} |
| `chromeTabs` | {'int': 4667} |
| `chromeTabsProbedProfiles` | {'int': 4667} |
| `chromeUtilityPssKb` | {'int': 4667} |
| `desktopPssKb` | {'int': 4667} |
| `hostPssKb` | {'int': 4667} |
| `kind` | {'str': 4667} |
| `memAvailableKb` | {'int': 4667} |
| `memTotalKb` | {'int': 4667} |
| `otherPssKb` | {'int': 4667} |
| `processes` | {'int': 4667} |
| `pssFallbackProcesses` | {'int': 4667} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4667} |
| `boundedLogPssKb` | {'int': 4667} |
| `boxNodeOtherPssKb` | {'int': 4667} |
| `cookiePersistPssKb` | {'int': 4667} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4667} |
| `execDaemonWindowProcesses` | {'int': 4667} |
| `execDaemonWindowPssKb` | {'int': 4667} |
| `kind` | {'str': 4667} |
| `playwrightServerPssKb` | {'int': 4667} |
| `playwrightWorkerPssKb` | {'int': 4667} |
| `sandHostPssKb` | {'int': 4667} |
| `sessionSyncPssKb` | {'int': 4667} |
| `supervisorPssKb` | {'int': 4667} |
| `uaGovernorPssKb` | {'int': 4667} |
| `unrecognizedNodeProcesses` | {'int': 4667} |
| `unrecognizedNodePssKb` | {'int': 4667} |
| `webBotAuthPssKb` | {'int': 4667} |
| `windowRouterPssKb` | {'int': 4667} |
| `xfcePanelPssKb` | {'int': 4667} |
| `xvfbPssKb` | {'int': 4667} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1050} |
| `kind` | {'str': 1050} |
| `source` | {'str': 1050} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4667 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
