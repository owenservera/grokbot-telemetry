# sandbox_telemetry_parse — 2026-12-22 06:11:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7307269 lines=15845
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7131 |
| `process_role_sample` | 7131 |
| `store_fuse_start` | 1571 |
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
| `chromeBrowserPssKb` | {'int': 7131} |
| `chromeGpuPssKb` | {'int': 7131} |
| `chromeOtherPssKb` | {'int': 7131} |
| `chromeProcesses` | {'int': 7131} |
| `chromeProfiles` | {'int': 7131} |
| `chromeRendererMaxPssKb` | {'int': 7131} |
| `chromeRendererPssKb` | {'int': 7131} |
| `chromeRenderers` | {'int': 7131} |
| `chromeTabs` | {'int': 7131} |
| `chromeTabsProbedProfiles` | {'int': 7131} |
| `chromeUtilityPssKb` | {'int': 7131} |
| `desktopPssKb` | {'int': 7131} |
| `hostPssKb` | {'int': 7131} |
| `kind` | {'str': 7131} |
| `memAvailableKb` | {'int': 7131} |
| `memTotalKb` | {'int': 7131} |
| `otherPssKb` | {'int': 7131} |
| `processes` | {'int': 7131} |
| `pssFallbackProcesses` | {'int': 7131} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7131} |
| `boundedLogPssKb` | {'int': 7131} |
| `boxNodeOtherPssKb` | {'int': 7131} |
| `cookiePersistPssKb` | {'int': 7131} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7131} |
| `execDaemonWindowProcesses` | {'int': 7131} |
| `execDaemonWindowPssKb` | {'int': 7131} |
| `kind` | {'str': 7131} |
| `playwrightServerPssKb` | {'int': 7131} |
| `playwrightWorkerPssKb` | {'int': 7131} |
| `sandHostPssKb` | {'int': 7131} |
| `sessionSyncPssKb` | {'int': 7131} |
| `supervisorPssKb` | {'int': 7131} |
| `uaGovernorPssKb` | {'int': 7131} |
| `unrecognizedNodeProcesses` | {'int': 7131} |
| `unrecognizedNodePssKb` | {'int': 7131} |
| `webBotAuthPssKb` | {'int': 7131} |
| `windowRouterPssKb` | {'int': 7131} |
| `xfcePanelPssKb` | {'int': 7131} |
| `xvfbPssKb` | {'int': 7131} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1571} |
| `kind` | {'str': 1571} |
| `source` | {'str': 1571} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7131 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
