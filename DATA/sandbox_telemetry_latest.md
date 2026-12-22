# sandbox_telemetry_parse — 2026-12-22 16:58:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7735568 lines=16781
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7547 |
| `process_role_sample` | 7547 |
| `store_fuse_start` | 1675 |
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
| `chromeBrowserPssKb` | {'int': 7547} |
| `chromeGpuPssKb` | {'int': 7547} |
| `chromeOtherPssKb` | {'int': 7547} |
| `chromeProcesses` | {'int': 7547} |
| `chromeProfiles` | {'int': 7547} |
| `chromeRendererMaxPssKb` | {'int': 7547} |
| `chromeRendererPssKb` | {'int': 7547} |
| `chromeRenderers` | {'int': 7547} |
| `chromeTabs` | {'int': 7547} |
| `chromeTabsProbedProfiles` | {'int': 7547} |
| `chromeUtilityPssKb` | {'int': 7547} |
| `desktopPssKb` | {'int': 7547} |
| `hostPssKb` | {'int': 7547} |
| `kind` | {'str': 7547} |
| `memAvailableKb` | {'int': 7547} |
| `memTotalKb` | {'int': 7547} |
| `otherPssKb` | {'int': 7547} |
| `processes` | {'int': 7547} |
| `pssFallbackProcesses` | {'int': 7547} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7547} |
| `boundedLogPssKb` | {'int': 7547} |
| `boxNodeOtherPssKb` | {'int': 7547} |
| `cookiePersistPssKb` | {'int': 7547} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7547} |
| `execDaemonWindowProcesses` | {'int': 7547} |
| `execDaemonWindowPssKb` | {'int': 7547} |
| `kind` | {'str': 7547} |
| `playwrightServerPssKb` | {'int': 7547} |
| `playwrightWorkerPssKb` | {'int': 7547} |
| `sandHostPssKb` | {'int': 7547} |
| `sessionSyncPssKb` | {'int': 7547} |
| `supervisorPssKb` | {'int': 7547} |
| `uaGovernorPssKb` | {'int': 7547} |
| `unrecognizedNodeProcesses` | {'int': 7547} |
| `unrecognizedNodePssKb` | {'int': 7547} |
| `webBotAuthPssKb` | {'int': 7547} |
| `windowRouterPssKb` | {'int': 7547} |
| `xfcePanelPssKb` | {'int': 7547} |
| `xvfbPssKb` | {'int': 7547} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1675} |
| `kind` | {'str': 1675} |
| `source` | {'str': 1675} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7547 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
