# sandbox_telemetry_parse — 2026-12-18 15:27:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5909086 lines=12820
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5763 |
| `process_role_sample` | 5763 |
| `store_fuse_start` | 1284 |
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
| `chromeBrowserPssKb` | {'int': 5763} |
| `chromeGpuPssKb` | {'int': 5763} |
| `chromeOtherPssKb` | {'int': 5763} |
| `chromeProcesses` | {'int': 5763} |
| `chromeProfiles` | {'int': 5763} |
| `chromeRendererMaxPssKb` | {'int': 5763} |
| `chromeRendererPssKb` | {'int': 5763} |
| `chromeRenderers` | {'int': 5763} |
| `chromeTabs` | {'int': 5763} |
| `chromeTabsProbedProfiles` | {'int': 5763} |
| `chromeUtilityPssKb` | {'int': 5763} |
| `desktopPssKb` | {'int': 5763} |
| `hostPssKb` | {'int': 5763} |
| `kind` | {'str': 5763} |
| `memAvailableKb` | {'int': 5763} |
| `memTotalKb` | {'int': 5763} |
| `otherPssKb` | {'int': 5763} |
| `processes` | {'int': 5763} |
| `pssFallbackProcesses` | {'int': 5763} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5763} |
| `boundedLogPssKb` | {'int': 5763} |
| `boxNodeOtherPssKb` | {'int': 5763} |
| `cookiePersistPssKb` | {'int': 5763} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5763} |
| `execDaemonWindowProcesses` | {'int': 5763} |
| `execDaemonWindowPssKb` | {'int': 5763} |
| `kind` | {'str': 5763} |
| `playwrightServerPssKb` | {'int': 5763} |
| `playwrightWorkerPssKb` | {'int': 5763} |
| `sandHostPssKb` | {'int': 5763} |
| `sessionSyncPssKb` | {'int': 5763} |
| `supervisorPssKb` | {'int': 5763} |
| `uaGovernorPssKb` | {'int': 5763} |
| `unrecognizedNodeProcesses` | {'int': 5763} |
| `unrecognizedNodePssKb` | {'int': 5763} |
| `webBotAuthPssKb` | {'int': 5763} |
| `windowRouterPssKb` | {'int': 5763} |
| `xfcePanelPssKb` | {'int': 5763} |
| `xvfbPssKb` | {'int': 5763} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1284} |
| `kind` | {'str': 1284} |
| `source` | {'str': 1284} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5763 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
