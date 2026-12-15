# sandbox_telemetry_parse — 2026-12-15 10:25:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2493816 lines=5476
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2433 |
| `process_role_sample` | 2433 |
| `store_fuse_start` | 602 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 2433} |
| `chromeGpuPssKb` | {'int': 2433} |
| `chromeOtherPssKb` | {'int': 2433} |
| `chromeProcesses` | {'int': 2433} |
| `chromeProfiles` | {'int': 2433} |
| `chromeRendererMaxPssKb` | {'int': 2433} |
| `chromeRendererPssKb` | {'int': 2433} |
| `chromeRenderers` | {'int': 2433} |
| `chromeTabs` | {'int': 2433} |
| `chromeTabsProbedProfiles` | {'int': 2433} |
| `chromeUtilityPssKb` | {'int': 2433} |
| `desktopPssKb` | {'int': 2433} |
| `hostPssKb` | {'int': 2433} |
| `kind` | {'str': 2433} |
| `memAvailableKb` | {'int': 2433} |
| `memTotalKb` | {'int': 2433} |
| `otherPssKb` | {'int': 2433} |
| `processes` | {'int': 2433} |
| `pssFallbackProcesses` | {'int': 2433} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2433} |
| `boundedLogPssKb` | {'int': 2433} |
| `boxNodeOtherPssKb` | {'int': 2433} |
| `cookiePersistPssKb` | {'int': 2433} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2433} |
| `execDaemonWindowProcesses` | {'int': 2433} |
| `execDaemonWindowPssKb` | {'int': 2433} |
| `kind` | {'str': 2433} |
| `playwrightServerPssKb` | {'int': 2433} |
| `playwrightWorkerPssKb` | {'int': 2433} |
| `sandHostPssKb` | {'int': 2433} |
| `sessionSyncPssKb` | {'int': 2433} |
| `supervisorPssKb` | {'int': 2433} |
| `uaGovernorPssKb` | {'int': 2433} |
| `unrecognizedNodeProcesses` | {'int': 2433} |
| `unrecognizedNodePssKb` | {'int': 2433} |
| `webBotAuthPssKb` | {'int': 2433} |
| `windowRouterPssKb` | {'int': 2433} |
| `xfcePanelPssKb` | {'int': 2433} |
| `xvfbPssKb` | {'int': 2433} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 602} |
| `kind` | {'str': 602} |
| `source` | {'str': 602} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2433 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
