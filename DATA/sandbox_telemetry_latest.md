# sandbox_telemetry_parse — 2026-12-21 19:18:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6833496 lines=14822
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6667 |
| `process_role_sample` | 6667 |
| `store_fuse_start` | 1476 |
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
| `chromeBrowserPssKb` | {'int': 6667} |
| `chromeGpuPssKb` | {'int': 6667} |
| `chromeOtherPssKb` | {'int': 6667} |
| `chromeProcesses` | {'int': 6667} |
| `chromeProfiles` | {'int': 6667} |
| `chromeRendererMaxPssKb` | {'int': 6667} |
| `chromeRendererPssKb` | {'int': 6667} |
| `chromeRenderers` | {'int': 6667} |
| `chromeTabs` | {'int': 6667} |
| `chromeTabsProbedProfiles` | {'int': 6667} |
| `chromeUtilityPssKb` | {'int': 6667} |
| `desktopPssKb` | {'int': 6667} |
| `hostPssKb` | {'int': 6667} |
| `kind` | {'str': 6667} |
| `memAvailableKb` | {'int': 6667} |
| `memTotalKb` | {'int': 6667} |
| `otherPssKb` | {'int': 6667} |
| `processes` | {'int': 6667} |
| `pssFallbackProcesses` | {'int': 6667} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6667} |
| `boundedLogPssKb` | {'int': 6667} |
| `boxNodeOtherPssKb` | {'int': 6667} |
| `cookiePersistPssKb` | {'int': 6667} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6667} |
| `execDaemonWindowProcesses` | {'int': 6667} |
| `execDaemonWindowPssKb` | {'int': 6667} |
| `kind` | {'str': 6667} |
| `playwrightServerPssKb` | {'int': 6667} |
| `playwrightWorkerPssKb` | {'int': 6667} |
| `sandHostPssKb` | {'int': 6667} |
| `sessionSyncPssKb` | {'int': 6667} |
| `supervisorPssKb` | {'int': 6667} |
| `uaGovernorPssKb` | {'int': 6667} |
| `unrecognizedNodeProcesses` | {'int': 6667} |
| `unrecognizedNodePssKb` | {'int': 6667} |
| `webBotAuthPssKb` | {'int': 6667} |
| `windowRouterPssKb` | {'int': 6667} |
| `xfcePanelPssKb` | {'int': 6667} |
| `xvfbPssKb` | {'int': 6667} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1476} |
| `kind` | {'str': 1476} |
| `source` | {'str': 1476} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6667 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
