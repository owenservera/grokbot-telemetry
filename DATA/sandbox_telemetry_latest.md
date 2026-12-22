# sandbox_telemetry_parse — 2026-12-22 01:50:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7120310 lines=15440
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6948 |
| `process_role_sample` | 6948 |
| `store_fuse_start` | 1532 |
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
| `chromeBrowserPssKb` | {'int': 6948} |
| `chromeGpuPssKb` | {'int': 6948} |
| `chromeOtherPssKb` | {'int': 6948} |
| `chromeProcesses` | {'int': 6948} |
| `chromeProfiles` | {'int': 6948} |
| `chromeRendererMaxPssKb` | {'int': 6948} |
| `chromeRendererPssKb` | {'int': 6948} |
| `chromeRenderers` | {'int': 6948} |
| `chromeTabs` | {'int': 6948} |
| `chromeTabsProbedProfiles` | {'int': 6948} |
| `chromeUtilityPssKb` | {'int': 6948} |
| `desktopPssKb` | {'int': 6948} |
| `hostPssKb` | {'int': 6948} |
| `kind` | {'str': 6948} |
| `memAvailableKb` | {'int': 6948} |
| `memTotalKb` | {'int': 6948} |
| `otherPssKb` | {'int': 6948} |
| `processes` | {'int': 6948} |
| `pssFallbackProcesses` | {'int': 6948} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6948} |
| `boundedLogPssKb` | {'int': 6948} |
| `boxNodeOtherPssKb` | {'int': 6948} |
| `cookiePersistPssKb` | {'int': 6948} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6948} |
| `execDaemonWindowProcesses` | {'int': 6948} |
| `execDaemonWindowPssKb` | {'int': 6948} |
| `kind` | {'str': 6948} |
| `playwrightServerPssKb` | {'int': 6948} |
| `playwrightWorkerPssKb` | {'int': 6948} |
| `sandHostPssKb` | {'int': 6948} |
| `sessionSyncPssKb` | {'int': 6948} |
| `supervisorPssKb` | {'int': 6948} |
| `uaGovernorPssKb` | {'int': 6948} |
| `unrecognizedNodeProcesses` | {'int': 6948} |
| `unrecognizedNodePssKb` | {'int': 6948} |
| `webBotAuthPssKb` | {'int': 6948} |
| `windowRouterPssKb` | {'int': 6948} |
| `xfcePanelPssKb` | {'int': 6948} |
| `xvfbPssKb` | {'int': 6948} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1532} |
| `kind` | {'str': 1532} |
| `source` | {'str': 1532} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6948 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
