# sandbox_telemetry_parse — 2026-12-18 20:44:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6125225 lines=13293
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5974 |
| `process_role_sample` | 5974 |
| `store_fuse_start` | 1335 |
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
| `chromeBrowserPssKb` | {'int': 5974} |
| `chromeGpuPssKb` | {'int': 5974} |
| `chromeOtherPssKb` | {'int': 5974} |
| `chromeProcesses` | {'int': 5974} |
| `chromeProfiles` | {'int': 5974} |
| `chromeRendererMaxPssKb` | {'int': 5974} |
| `chromeRendererPssKb` | {'int': 5974} |
| `chromeRenderers` | {'int': 5974} |
| `chromeTabs` | {'int': 5974} |
| `chromeTabsProbedProfiles` | {'int': 5974} |
| `chromeUtilityPssKb` | {'int': 5974} |
| `desktopPssKb` | {'int': 5974} |
| `hostPssKb` | {'int': 5974} |
| `kind` | {'str': 5974} |
| `memAvailableKb` | {'int': 5974} |
| `memTotalKb` | {'int': 5974} |
| `otherPssKb` | {'int': 5974} |
| `processes` | {'int': 5974} |
| `pssFallbackProcesses` | {'int': 5974} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5974} |
| `boundedLogPssKb` | {'int': 5974} |
| `boxNodeOtherPssKb` | {'int': 5974} |
| `cookiePersistPssKb` | {'int': 5974} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5974} |
| `execDaemonWindowProcesses` | {'int': 5974} |
| `execDaemonWindowPssKb` | {'int': 5974} |
| `kind` | {'str': 5974} |
| `playwrightServerPssKb` | {'int': 5974} |
| `playwrightWorkerPssKb` | {'int': 5974} |
| `sandHostPssKb` | {'int': 5974} |
| `sessionSyncPssKb` | {'int': 5974} |
| `supervisorPssKb` | {'int': 5974} |
| `uaGovernorPssKb` | {'int': 5974} |
| `unrecognizedNodeProcesses` | {'int': 5974} |
| `unrecognizedNodePssKb` | {'int': 5974} |
| `webBotAuthPssKb` | {'int': 5974} |
| `windowRouterPssKb` | {'int': 5974} |
| `xfcePanelPssKb` | {'int': 5974} |
| `xvfbPssKb` | {'int': 5974} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1335} |
| `kind` | {'str': 1335} |
| `source` | {'str': 1335} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5974 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
