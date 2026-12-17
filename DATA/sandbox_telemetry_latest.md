# sandbox_telemetry_parse — 2026-12-17 14:17:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4822518 lines=10473
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4702 |
| `process_role_sample` | 4702 |
| `store_fuse_start` | 1059 |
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
| `chromeBrowserPssKb` | {'int': 4702} |
| `chromeGpuPssKb` | {'int': 4702} |
| `chromeOtherPssKb` | {'int': 4702} |
| `chromeProcesses` | {'int': 4702} |
| `chromeProfiles` | {'int': 4702} |
| `chromeRendererMaxPssKb` | {'int': 4702} |
| `chromeRendererPssKb` | {'int': 4702} |
| `chromeRenderers` | {'int': 4702} |
| `chromeTabs` | {'int': 4702} |
| `chromeTabsProbedProfiles` | {'int': 4702} |
| `chromeUtilityPssKb` | {'int': 4702} |
| `desktopPssKb` | {'int': 4702} |
| `hostPssKb` | {'int': 4702} |
| `kind` | {'str': 4702} |
| `memAvailableKb` | {'int': 4702} |
| `memTotalKb` | {'int': 4702} |
| `otherPssKb` | {'int': 4702} |
| `processes` | {'int': 4702} |
| `pssFallbackProcesses` | {'int': 4702} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4702} |
| `boundedLogPssKb` | {'int': 4702} |
| `boxNodeOtherPssKb` | {'int': 4702} |
| `cookiePersistPssKb` | {'int': 4702} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4702} |
| `execDaemonWindowProcesses` | {'int': 4702} |
| `execDaemonWindowPssKb` | {'int': 4702} |
| `kind` | {'str': 4702} |
| `playwrightServerPssKb` | {'int': 4702} |
| `playwrightWorkerPssKb` | {'int': 4702} |
| `sandHostPssKb` | {'int': 4702} |
| `sessionSyncPssKb` | {'int': 4702} |
| `supervisorPssKb` | {'int': 4702} |
| `uaGovernorPssKb` | {'int': 4702} |
| `unrecognizedNodeProcesses` | {'int': 4702} |
| `unrecognizedNodePssKb` | {'int': 4702} |
| `webBotAuthPssKb` | {'int': 4702} |
| `windowRouterPssKb` | {'int': 4702} |
| `xfcePanelPssKb` | {'int': 4702} |
| `xvfbPssKb` | {'int': 4702} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1059} |
| `kind` | {'str': 1059} |
| `source` | {'str': 1059} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4702 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
